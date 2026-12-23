# Post-installation

First steps after the first boot. NaiadOS is Arch underneath, so the Arch Wiki's [General recommendations](https://wiki.archlinux.org/title/General_recommendations) apply too.

## Log in

Log in with the user you created. If you only see a text console (no desktop installed, or the login screen failed), log in there and see [Install a desktop](#install-a-desktop) or [[Troubleshooting|Troubleshooting#black-screen-or-console-instead-of-the-desktop]].

## Connect to Wi-Fi

In a desktop, use its network icon. In a console:

```
nmtui
```

or

```
nmcli device wifi connect "Network name" password "password"
```

## Update

```
sudo pacman -Syu
```

## Microcode

CPU microcode fixes bugs and security issues in the processor. The installer adds the right one for your CPU (`intel-ucode` or `amd-ucode`). On systems installed with 1.0.5 beta or older, install it by hand:

```
sudo pacman -S intel-ucode      # Intel
sudo pacman -S amd-ucode        # AMD
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

## Install a desktop

If you installed without a desktop, or want another one, install it with its login screen and enable that. Examples:

```
sudo pacman -S plasma sddm konsole dolphin
sudo systemctl enable sddm
```

```
sudo pacman -S gnome gdm
sudo systemctl enable gdm
```

```
sudo pacman -S xfce4 xfce4-goodies lightdm lightdm-gtk-greeter
sudo systemctl enable lightdm
```

Only one login screen may be enabled. `systemctl disable` the old one first. Reboot afterwards.

## Graphics drivers

- **Intel and AMD:** work out of the box. For video acceleration and Vulkan, install `mesa` (usually already there) and `vulkan-intel` or `vulkan-radeon`.
- **NVIDIA:** the open-source nouveau driver works out of the box. For the NVIDIA driver, see [[Kernels|Kernels#nvidia]].
- **32-bit games (Steam, Wine):** enable `multilib` in `/etc/pacman.conf` by removing the `#` in front of `[multilib]` and the `Include` line below it, then `sudo pacman -Syu`.

## Keyboard layout on the desktop

The installer sets the layout for the console, the desktop and the login screen. If one of them is still wrong, see [[Troubleshooting|Troubleshooting#wrong-keyboard-layout-on-the-desktop]].

## Useful packages

| For | Packages |
|---|---|
| Firewall | `ufw` (`sudo systemctl enable --now ufw`, then `sudo ufw enable`) |
| Bluetooth | `bluez bluez-utils` (`sudo systemctl enable --now bluetooth`) |
| Printing | `cups` (`sudo systemctl enable --now cups`) |
| Laptop battery | `power-profiles-daemon` or `tlp` (not both) |
| SSD trim | `sudo systemctl enable --now fstrim.timer` |
| Fonts with emoji and Asian scripts | `noto-fonts noto-fonts-emoji noto-fonts-cjk` |
| Flatpak apps | `flatpak` |
| System info | `fastfetch` (already installed, shows the NaiadOS logo) |
| Health check | `naiadcheck`, see [[Package repository|Package-repository#naiadcheck]] |

## btrfs and snapshots

If you chose btrfs, the root uses subvolumes, compressed with zstd:

| Subvolume | Mounted at |
|---|---|
| `@` | `/` |
| `@home` | `/home` |
| `@log` | `/var/log` |
| `@pkg` | `/var/cache/pacman/pkg` |
| `@snapshots` | `/.snapshots` |
| `@swap` | `/swap` |

**Snapshots happen by themselves:** every `pacman` install, update or removal takes a snapshot before and after (snap-pac). The last 10 are kept. The first one is the system exactly as installed. Your files in `/home` are not part of them: a rollback never touches your documents.

List them:

```
snapper list
```

Take one by hand, for example before an experiment:

```
sudo snapper create -d "before trying X"
```

See what changed between two snapshots:

```
snapper status 12..13
```

### Rolling back

If an update breaks the system:

1. Reboot. In GRUB, open **NaiadOS snapshots** and pick the snapshot from before the update (the `pre` one). It boots normally; changes you make there are lost at the next reboot.
2. Check that everything works.
3. Make it permanent. Find your root partition with `findmnt -no SOURCE /` (for example `/dev/nvme0n1p2`, ignore the `[/...]` part), and the snapshot number with `snapper list`. Then:

   ```
   sudo mount -o subvolid=5 /dev/nvme0n1p2 /mnt
   sudo mv /mnt/@ /mnt/@broken
   sudo btrfs subvolume snapshot /mnt/@snapshots/NUMBER/snapshot /mnt/@
   sudo umount /mnt
   reboot
   ```

4. When the system runs well again, delete the broken one:

   ```
   sudo mount -o subvolid=5 /dev/nvme0n1p2 /mnt
   sudo btrfs subvolume delete /mnt/@broken
   sudo umount /mnt
   ```

The kernel in `/boot` is part of `@`, so it rolls back together with the rest of the system.

**Note:** `snapper rollback` is not used on NaiadOS: the system mounts `@` by name, so the manual steps above are the way to roll back.

## Swapfile

If you created a swapfile during the install, it is `/swapfile` (on btrfs `/swap/swapfile`) and listed in `/etc/fstab`. Check active swap with `swapon --show`.
