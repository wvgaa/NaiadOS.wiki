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

CPU microcode fixes bugs and security issues in the processor. The installer does not install it yet. Install the one for your CPU:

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
- **NVIDIA:** the open-source nouveau driver works out of the box. For the NVIDIA driver, see [[Kernels|Kernels#dkms-and-nvidia]].
- **32-bit games (Steam, Wine):** enable `multilib` in `/etc/pacman.conf` by removing the `#` in front of `[multilib]` and the `Include` line below it, then `sudo pacman -Syu`.

## Keyboard layout on the desktop

The installer sets the console layout. If the desktop or login screen uses the wrong one, see [[Troubleshooting|Troubleshooting#wrong-keyboard-layout-on-the-desktop]].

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

## btrfs

If you chose btrfs, NaiadOS creates a plain btrfs root without subvolumes. Snapshots and subvolumes can be added by hand, see [btrfs on the Arch Wiki](https://wiki.archlinux.org/title/Btrfs). Automatic snapshots are planned for a later NaiadOS version.

## Swapfile

If you created a swapfile during the install, it is `/swapfile` and listed in `/etc/fstab`. Check active swap with `swapon --show`.
