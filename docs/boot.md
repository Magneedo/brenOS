# Optional Framework boot setup

Partitioning and the Artix runit base install are your job. `brenOS` assumes
an already bootable system; it does not format disks, write fstab or register EFI.
This guide recommends an unencrypted GPT layout and optional direct-kernel boot.

## Layout

| Partition | Size | Use |
| --- | --- | --- |
| ESP | 512 MiB | FAT32, mounted at `/boot` |
| Root | Remaining space | Btrfs `@` at `/`, `@snapshots` at `/.snapshots` |
| Swap | 32 GiB or enough for hibernation | Dedicated swap partition |

During the Artix install, create `@` and `@snapshots` from the Btrfs top level.
Keep `/home` inside `@`; no separate `@home`. SINGLE data/DUP metadata is suitable.
The Framework `weekly-snapshot` job expects these mounts and 20 GiB free;
it keeps four weekly snapshots, including home and a copy of `/boot`.
Keep an independent backup; choose sizes for your disk.

Inspect `lsblk -f` and `doas blkid`. Edit `/etc/fstab` with your filesystem UUIDs;
these are examples to merge with existing entries, including the [Vault bind](secrets.md#vault-and-agents):

```fstab
UUID=ROOT_UUID / btrfs subvol=@,noatime,compress=zstd:1 0 0
UUID=ROOT_UUID /.snapshots btrfs subvol=@snapshots,noatime,compress=zstd:1 0 0
UUID=ESP_UUID /boot vfat defaults 0 2
UUID=SWAP_UUID none swap defaults,pri=100 0 0
tmpfs /tmp tmpfs rw,nosuid,nodev,mode=1777,size=50%,nr_inodes=1m 0 0
```

Run `doas findmnt --verify --verbose`, mount `/boot` and `/.snapshots`, then
`doas swapon -a`. `brenOS` regenerates Booster when Framework extras are selected.
Keep `/boot` mounted for kernel upgrades. Check the files before changing EFI:

```sh
ls -lh /boot/vmlinuz-linux /boot/intel-ucode.img /boot/booster-linux.img
doas booster ls /boot/booster-linux.img
```
## Direct-kernel EFI entry

Boot in UEFI mode. Use `doas efibootmgr -v` to check existing entries first.
Reuse a correct entry, or adapt this example to the actual disk and ESP number.
Replace ROOT_UUID and SWAP_UUID; microcode must precede Booster:

```sh
efi_disk=/dev/nvme0n1
efi_esp_part=1
cmdline='initrd=\intel-ucode.img initrd=\booster-linux.img root=UUID=ROOT_UUID rootflags=subvol=@ rootfstype=btrfs rw rootwait init=/sbin/init resume=UUID=SWAP_UUID quiet loglevel=4'
doas efibootmgr --create-only --disk "$efi_disk" --part "$efi_esp_part" \
    --label Artix --loader '\vmlinuz-linux' --unicode "$cmdline"
doas efibootmgr -v
```
Keep the working boot path. Test the new entry with `doas efibootmgr --bootnext NNNN`,
using its actual number. After a successful boot, set `--bootorder` with your
actual entry numbers and retain fallbacks. Do not create duplicates on reruns.

## Hibernation and recovery
Check `swapon --show`, `/proc/cmdline` and `/sys/power/resume` after reboot.
`resume=UUID=SWAP_UUID` uses the active swap partition; no swapfile offset is needed.
Size swap for the hibernation image. Test `swaylock` first, save work, then run
`hibernate` from the Wayland session. Test suspend and hibernate/resume separately.

For recovery, boot Artix live media in UEFI mode. Mount `@` at `/mnt`, the ESP at
`/mnt/boot` and `@snapshots` at `/mnt/.snapshots`, then run `artix-chroot /mnt`.
Check UUIDs and fstab; with the ESP mounted, repair the installed kernel/images:

```sh
pacman -S linux intel-ucode booster
/usr/lib/booster/regenerate_images
```
Repair EFI as above. For early boot errors, remove `quiet` and add
`booster.log=debug,console`; [Booster](https://github.com/anatol/booster) includes
Busybox recovery with this configuration. For resume errors, check swap UUID,
capacity and the resume device. Do not boot a snapshot without reviewing its
fstab, read-only status and matching kernel/image files.

## Keeping busy folders out of weekly snapshots

For the Framework layout above, put the VM, Steam and cache in siblings of
`@`. They will survive a rollback of `@`. Back up saves and VM data
separately first. NOCOW on the VM also gives up data checksums and compression.
Old snapshots keep their existing references until normal expiry.
Install the current `backupexternal` from dotfiles first: older ones save an
empty VM folder afterwards, without a word.

Shut down the guest cleanly. Boot rescue media and mount **only** the
Btrfs top level (`subvolid=5`) at `/mnt`. Never do this in a running desktop
or against a hibernated system. Allow a second full copy of the VM and at
least 20 GiB spare. Review the mount names, any nested mounts/subvolumes
and the existing fstab before proceeding. The following is for an unsplit
installation, using GNU tools (coreutils 9.5 or newer) and Bash as root. Install `qemu-img` on the live
system. Keep the outer parentheses: they make a failed check stop everything.

```bash
(
set -euo pipefail
cd /mnt
test "$(btrfs inspect-internal rootid .)" = 5
test "$(findmnt -nro FSROOT -M /mnt)" = /
test "$(findmnt -Rrn -o TARGET /mnt | wc -l)" -eq 1
uuid=$(findmnt -nro UUID -M /mnt)
test -n "$uuid"
root=@/home/bren
test "$(realpath "$root/.local/share")" = /mnt/@/home/bren/.local/share
test "$(realpath @/etc)" = /mnt/@/etc
test -f @/etc/fstab
test ! -L @/etc/fstab
for file in @/etc/fstab.split @/before-split; do
    test ! -e "$file"
    test ! -L "$file"
done
dirs=(VM .local/share/Steam .cache)
vols=(@vm @steam @cache)
for i in 0 1 2; do
    src=$root/${dirs[i]}
    dst=${vols[i]}
    test -d "$src"
    test ! -L "$src"
    test "$(btrfs inspect-internal rootid "$src")" = "$(btrfs inspect-internal rootid @)"
    nested=$(btrfs subvolume list -o "$src")
    test -z "$nested"
    test ! -e "$dst"
    test ! -L "$dst"
    awk -v dir="/home/bren/${dirs[i]}" -v vol="$dst" '
        $1 !~ /^#/ && ($2 == dir || index($4, vol)) { exit 1 }
    ' @/etc/fstab
done
disk=$root/VM/Windows/disk.qcow2
test "$(realpath "$disk")" = "/mnt/$disk"
qemu-img check -f qcow2 "$disk"
cp -a @/etc/fstab @/etc/fstab.split
sed -i '$a\' @/etc/fstab.split # ends in a line break
for i in 0 1 2; do
    src=$root/${dirs[i]}
    dst=${vols[i]}
    btrfs subvolume create "$dst"
    if [ "$dst" = @vm ]; then
        chattr +C "$dst"
        cp -a --reflink=never --sparse=always "$src/." "$dst/"
        qemu-img check -f qcow2 "$dst/Windows/disk.qcow2"
        lsattr "$dst/Windows/disk.qcow2" | grep '^[^ ]*C'
    else
        cp -a --reflink=auto "$src/." "$dst/"
    fi
    (cd "$src" && find . -type f -print0) |
        while IFS= read -r -d '' file; do cmp "$src/$file" "$dst/$file"; done
    printf 'UUID=%s /home/bren/%s btrfs subvol=%s,noatime 0 0\n' \
        "$uuid" "${dirs[i]}" "$dst" >> @/etc/fstab.split
done
sync
# The copies are complete. From here on they are mounted over the originals
# or an empty folder, so the system has all files wherever this stops.
mv -T @/etc/fstab.split @/etc/fstab
sync
# Outside /home, so that the USB backup does not take them. Each original
# trades places with an empty folder in one step.
mkdir -m 700 @/before-split
for i in 0 1 2; do
    mkdir -m 000 "@/before-split/${vols[i]}"
    mv -T --exchange "$root/${dirs[i]}" "@/before-split/${vols[i]}"
done
sync
)
```

Wherever it stops, the system boots with all files. Run the undo block below
before another try.

Before boot, check all three subvolume names, paths and UUIDs in fstab.
After boot verify each with `findmnt -M PATH -o TARGET,FSROOT,OPTIONS`.
Check the VM, Steam, a new weekly snapshot and that a USB backup holds
`~/VM/Windows/disk.qcow2`. Keep the originals in `/before-split` until
confirmed. New snapshots still include them until you delete that folder.

To undo from rescue media, after a success or a stop, first save any newer
files on the three subvolumes. With only the top level mounted at `/mnt`:

```bash
(
set -euo pipefail
cd /mnt
test "$(btrfs inspect-internal rootid .)" = 5
test "$(findmnt -Rrn -o TARGET /mnt | wc -l)" -eq 1
root=@/home/bren
dirs=(VM .local/share/Steam .cache)
vols=(@vm @steam @cache)
# The originals go back under the mounts first, then the mounts go.
for i in 0 1 2; do
    # The empty folder in an original's place is root's and closed to all.
    folder=$(stat -c '%u %a' "$root/${dirs[i]}")
    if [ "$folder" = '0 0' ]; then
        mv -T --exchange "@/before-split/${vols[i]}" "$root/${dirs[i]}"
    fi
done
sync
cp -a @/etc/fstab @/etc/fstab.split
sed -i -E '/ btrfs subvol=@(vm|steam|cache),noatime 0 0$/d' @/etc/fstab.split
sync
mv -T @/etc/fstab.split @/etc/fstab
sync
# Only the empty folders are left in there.
if [ -d @/before-split ]; then
    find @/before-split -maxdepth 1 -depth -type d -empty -delete
    test ! -e @/before-split
fi
)
```

It can run again if it stops. `@vm`, `@steam` and `@cache` stay for recovery;
delete them with `btrfs subvolume delete` before another split.
