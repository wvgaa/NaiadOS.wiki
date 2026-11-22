# Manual installation

This is the Arch way: you run every step yourself. It follows the [Arch installation guide](https://wiki.archlinux.org/title/Installation_guide), with the NaiadOS parts added: the NaiadOS repository and key, the NaiadOS kernels and their initramfs presets, and the NaiadOS branding.

Read each step before you type it. Lines starting with `#` run as root, which you already are in the live system. Lines starting with `(chroot) #` run inside the new system.

**Before you start:** boot the live system and connect to the internet, as in the [[Installation guide|Installation-guide]].

## 1. Check the live system

UEFI mode (the command must print `64`):

```
# cat /sys/firmware/efi/fw_platform_size
```

If the file does not exist, you booted in BIOS mode. Reboot and pick the **UEFI:** entry of the stick.

Internet and clock:

```
# ping -c 3 archlinux.org
# timedatectl
```

The NaiadOS key must be in the live keyring. It is added at boot. Check it:

```
# pacman-key --list-keys D1D54F405F3F8A4FD67A6BC8D7900ED576F6C787
```

If this prints an error, wait a few seconds and try again, or run `systemctl start naiadinstall-keyring.service`. Then update the Arch keyring:

```
# pacman -Sy archlinux-keyring
```

## 2. Partition the disk

List the disks:

```
# lsblk
```

Disks are named like `/dev/sda` or `/dev/nvme0n1`. Their partitions are `/dev/sda1` or `/dev/nvme0n1p1`. The examples below use `/dev/nvme0n1`. Replace it with your disk.

Open the disk in cfdisk:

```
# cfdisk /dev/nvme0n1
```

On an empty disk, choose **gpt** when cfdisk asks for the label type. You need:

| Partition | Size | cfdisk type |
|---|---|---|
| EFI | 512 MiB (300 MiB minimum) | EFI System |
| root | the rest, at least 8 GB | Linux filesystem |
| swap (optional) | for example 4 GiB | Linux swap |

**Next to Windows or another Linux:** do **not** create a second EFI partition. Reuse the existing one (usually the first partition, about 100 to 500 MB, type EFI System) and only create root in the free space.

Choose **Write**, type `yes`, then **Quit**.

## 3. Format

Root, with the filesystem you want (pick one):

```
# mkfs.ext4 /dev/nvme0n1p2
# mkfs.btrfs /dev/nvme0n1p2
# mkfs.xfs /dev/nvme0n1p2
# mkfs.f2fs /dev/nvme0n1p2
```

The EFI partition, **only if you just created it**:

```
# mkfs.fat -F 32 /dev/nvme0n1p1
```

**Warning:** never format an EFI partition that already holds Windows or another Linux's boot files. They would no longer boot.

Swap, if you made a partition for it:

```
# mkswap /dev/nvme0n1p3
```

## 4. Mount

NaiadOS mounts the EFI partition at `/boot/efi`. The kernels stay in `/boot` on the root partition.

```
# mount /dev/nvme0n1p2 /mnt
# mount --mkdir /dev/nvme0n1p1 /mnt/boot/efi
# swapon /dev/nvme0n1p3
```

Leave out `swapon` if you have no swap partition.

## 5. Install the packages

```
# pacstrap /mnt base linux-firmware naiados-keyring linux-naiados-lts mkinitcpio grub efibootmgr os-prober fuse3 networkmanager sudo nano
```

**Important:** run `pacstrap` **without `-K`**. Without it, the live system's keyring with the NaiadOS key is copied into the new system. With `-K` the new keyring does not know the NaiadOS key, and the NaiadOS kernel is refused as "unknown trust".

Add to the list as needed:

| You want | Add |
|---|---|
| the latest stable kernel instead of LTS | `linux-naiados` in place of `linux-naiados-lts` |
| both kernels | `linux-naiados linux-naiados-lts` |
| btrfs / XFS / F2FS root | `btrfs-progs` / `xfsprogs` / `f2fs-tools` |
| Intel or AMD CPU microcode | `intel-ucode` or `amd-ucode` |
| a desktop | see [[Post-installation|Post-installation#install-a-desktop]], or add it now |

## 6. Add the NaiadOS repository

`pacstrap` does not copy the live system's `pacman.conf`. Add the repository to the new system, or it will never get NaiadOS kernel updates:

```
# cat >> /mnt/etc/pacman.conf <<'END'

[naiados-repo]
SigLevel = Required DatabaseOptional
Server = https://github.com/wvgaa/naiados-repo/releases/download/x86_64
END
```

## 7. fstab

```
# genfstab -U /mnt >> /mnt/etc/fstab
# cat /mnt/etc/fstab
```

Check that root, `/boot/efi` and swap are listed.

## 8. NaiadOS files from the live system

Branding, the fastfetch logo and a fix for the LTS kernel. Copy them before you chroot:

```
# cp /etc/os-release /mnt/etc/os-release
# mkdir -p /mnt/etc/fastfetch /mnt/usr/share/pixmaps
# cp /etc/fastfetch/naiados.txt /etc/fastfetch/config.jsonc /mnt/etc/fastfetch/
# cp /usr/share/pixmaps/naiados.png /mnt/usr/share/pixmaps/
# cp -r /etc/systemd/system/systemd-coredumpd.service.d /etc/systemd/system/systemd-coredump-register.service.d /mnt/etc/systemd/system/
```

The last line matters with `linux-naiados-lts`: it skips two systemd coredump units that need Linux 6.19 or newer. Without it you get "Dependency failed for Kernel Core Pattern Register" at every boot.

## 9. Chroot

```
# arch-chroot /mnt
```

### Time

```
(chroot) # ln -sf /usr/share/zoneinfo/Europe/Berlin /etc/localtime
(chroot) # hwclock --systohc
```

`ls /usr/share/zoneinfo` shows the regions.

### Locale

Uncomment your locale in `/etc/locale.gen` (for example `en_US.UTF-8 UTF-8`), then:

```
(chroot) # nano /etc/locale.gen
(chroot) # locale-gen
(chroot) # echo 'LANG=en_US.UTF-8' > /etc/locale.conf
```

Console keyboard layout, if not US:

```
(chroot) # echo 'KEYMAP=de-latin1' > /etc/vconsole.conf
```

### Hostname

```
(chroot) # echo naiad-laptop > /etc/hostname
```

### Initramfs

**This step is NaiadOS-specific.** The NaiadOS kernels do not ship an mkinitcpio preset, so you write one per kernel. Without it no initramfs is built and the system does not boot.

For `linux-naiados-lts`:

```
(chroot) # mkdir -p /etc/mkinitcpio.d
(chroot) # cat > /etc/mkinitcpio.d/linux-naiados-lts.preset <<'END'
ALL_config="/etc/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-naiados-lts"
PRESETS=("default")
default_image="/boot/initramfs-naiados-lts.img"
END
```

For `linux-naiados`, the same with `naiados` in place of `naiados-lts`:

```
(chroot) # cat > /etc/mkinitcpio.d/linux-naiados.preset <<'END'
ALL_config="/etc/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-naiados"
PRESETS=("default")
default_image="/boot/initramfs-naiados.img"
END
```

On a btrfs root, add `btrfs` to the `BINARIES=()` line in `/etc/mkinitcpio.conf`. Then build:

```
(chroot) # mkinitcpio -P
(chroot) # ls /boot
```

`/boot` must contain `vmlinuz-naiados-lts` and `initramfs-naiados-lts.img` (or the `naiados` ones). From now on the kernel package rebuilds the initramfs by itself on every update.

### Users

```
(chroot) # passwd
(chroot) # useradd -m -G wheel yourname
(chroot) # passwd yourname
(chroot) # EDITOR=nano visudo
```

In visudo, remove the `#` in front of `%wheel ALL=(ALL:ALL) ALL`, save with Ctrl+O, quit with Ctrl+X.

### Services

```
(chroot) # systemctl enable NetworkManager systemd-timesyncd
```

### Bootloader (GRUB)

Let GRUB find other systems (Windows, other Linux) and call itself NaiadOS:

```
(chroot) # echo 'GRUB_DISABLE_OS_PROBER=false' >> /etc/default/grub
(chroot) # sed -i 's/^GRUB_DISTRIBUTOR=.*/GRUB_DISTRIBUTOR=NaiadOS/' /etc/default/grub
```

With **both** kernels, GRUB would boot the LTS by default. To boot the stable kernel first:

```
(chroot) # echo 'GRUB_TOP_LEVEL="/boot/vmlinuz-naiados"' >> /etc/default/grub
```

Install and generate the menu:

```
(chroot) # grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=NaiadOS
(chroot) # grub-mkconfig -o /boot/grub/grub.cfg
```

`grub-mkconfig` should list the NaiadOS kernel and its initramfs, plus any other system it found.

**Tip:** some firmware (HP, some Lenovo) ignores the boot entry `grub-install` creates. As a fallback, if `/boot/efi/EFI/BOOT/BOOTX64.EFI` **does not exist yet**, copy GRUB there:

```
(chroot) # ls /boot/efi/EFI/BOOT/BOOTX64.EFI
(chroot) # mkdir -p /boot/efi/EFI/BOOT && cp /boot/efi/EFI/NaiadOS/grubx64.efi /boot/efi/EFI/BOOT/BOOTX64.EFI
```

Do not overwrite it if it exists: it belongs to another system.

**Note:** GRUB does not see Windows or another Linux on the first `grub-mkconfig` inside the chroot in some setups. Run `sudo grub-mkconfig -o /boot/grub/grub.cfg` once more after the first boot.

## 10. Reboot

```
(chroot) # exit
# umount -R /mnt
# reboot
```

Remove the stick when the screen goes dark. Log in with your user and continue with [[Post-installation|Post-installation]].
