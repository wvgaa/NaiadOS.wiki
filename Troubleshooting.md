# Troubleshooting

Look for your problem below. If it is not here, see [Reporting a bug](#reporting-a-bug).

## Booting the USB stick

### The stick does not show up in the boot menu

- Write it again with `dd`, balenaEtcher or Rufus in **DD image mode** (see [[Installation guide|Installation-guide#2-write-the-usb-stick]]). Copying the ISO file onto the stick does not work.
- Turn off CSM / Legacy boot. Only the **UEFI:** entry can boot NaiadOS.
- Try another USB port, preferably directly on the computer, not a hub.

### "Secure Boot violation" or nothing happens after choosing the stick

Turn off Secure Boot in the firmware setup. NaiadOS is not signed for Secure Boot.

### The live system freezes or shows a black screen during boot

Some graphics cards (mostly NVIDIA) fail with the default driver. In the boot menu of the stick, press `e` (or Tab) on the first entry, add `nomodeset` at the end of the line that starts with `linux` (or the options line), and boot with Ctrl+X or Enter. Use the same trick for the first boot of the installed system.

## Network in the live system

### No Wi-Fi networks in nmtui

```
rfkill unblock wifi
nmcli radio wifi on
```

If the card still does not show up in `ip link`, it needs a driver the live system does not have. Use a cable or USB tethering from your phone.

### "No internet connection detected" in the installer

The installer checks with a ping to `8.8.8.8`. Check yourself:

```
ping -c 3 8.8.8.8
ping -c 3 archlinux.org
```

- First fails: no connection. Connect with `nmtui` again.
- Only the second fails: DNS problem. Reconnect, or try another network.
- Networks that block ping (some company or school networks) also fail the check. Use another network.

## Installer

### The disk I want is not listed

- The live USB is never listed.
- **Intel RST / RAID mode** hides NVMe disks from Linux. Switch the SATA/storage mode to **AHCI** in the firmware. If Windows is installed on that disk, first look up how to switch without breaking Windows (boot Windows into safe mode once after the switch).
- Check with `lsblk` whether Linux sees the disk at all.

### "Use free space" says no GPT, no EFI partition or no free space

- **No GPT:** the disk uses an old MBR partition table, which means its other system boots in BIOS mode. NaiadOS cannot boot from it next to that system. Use another disk or convert it (back up first).
- **No EFI system partition:** use **Manual partitioning (cfdisk)** and create one (300 MB or more, type "EFI System").
- **No free space of 8 GB or more:** shrink a partition first, in Windows with Disk Management > Shrink Volume. Leave the space **unallocated**.

### Windows partitions cannot be used or shrunk

Windows Fast Startup or hibernation leaves the partition locked. In Windows, turn off Fast Startup (Control Panel > Power Options > "Choose what the power buttons do"), then **shut down** while holding Shift. If BitLocker is on, have your recovery key ready, or turn BitLocker off before changing the partitions.

### The install fails while installing packages

- `invalid or corrupted package (PGP signature)` or `unknown trust`: the keyring is outdated. Run `pacman -Sy archlinux-keyring` and start the install again.
- `failed retrieving file` or timeouts: a mirror is slow or down. Run the install again, or refresh the mirrors with `reflector --latest 10 --protocol https --sort rate --save /etc/pacman.d/mirrorlist`.
- `not enough free disk space`: the root partition is too small for the desktop you chose. Use a bigger partition. KDE Plasma and GNOME with their apps need about 10 GB.

The full output is in `/var/log/naiadinstall.log`.

### The kernel compile fails

See `/var/log/naiadinstall.log`, near the end. The most common causes are too little space (15 GB needed), a broken internet connection during the download, or an option turned off in menuconfig that the build needs. With the LTS fallback, the system is installed anyway. See [[Custom kernel|Custom-kernel]].

## First boot

### The computer boots straight into Windows (or the old system)

The firmware did not take NaiadOS as the first boot entry. Some (HP, some Lenovo and Acer) ignore new entries.

1. Open the firmware boot menu (F12, F9, Esc) and choose **NaiadOS**. If it is not listed, choose the disk itself: NaiadOS installs a fallback loader that the firmware finds there.
2. To make it permanent, move NaiadOS to the top of the boot order in the firmware setup, or from NaiadOS:

   ```
   sudo efibootmgr
   sudo efibootmgr -o XXXX,YYYY
   ```

   where `XXXX` is the NaiadOS entry number and `YYYY` the others.

### Windows or my other Linux is missing in the GRUB menu

Boot NaiadOS and run:

```
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

It must print `Found Windows Boot Manager` (or the other system). If it does not:
- check that `GRUB_DISABLE_OS_PROBER=false` is in `/etc/default/grub`
- Windows: turn off Fast Startup and BitLocker as above
- other Linux on an unusual filesystem: install its tools (`btrfs-progs`, `xfsprogs`, ...) and try again

### "Dependency failed for Kernel Core Pattern Register"

Only on `linux-naiados-lts` after a manual install without `naiados-base`. Harmless. To get rid of it:

```
sudo pacman -S naiados-base
```

### Black screen or console instead of the desktop

1. Switch to a text console with Ctrl+Alt+F3 and log in.
2. Check the login screen service, for example `systemctl status sddm` (or `gdm`, `lightdm`, `cosmic-greeter`).
3. NVIDIA: see [[Kernels|Kernels#dkms-and-nvidia]]. As a quick test, boot with `nomodeset` (see above).
4. Window managers (Hyprland, Sway, Niri, ...) in a VM need 3D acceleration turned on in the VM settings.

### Wrong keyboard layout on the desktop

Systems installed with 1.0.5 beta or older only have the console layout. Set the desktop and login screen layout too, for example German:

```
sudo localectl set-x11-keymap de
```

GNOME, KDE and Hyprland also have their own setting (Settings > Keyboard, or `input { kb_layout = de }` in the Hyprland config).

### No sound

```
systemctl --user status pipewire wireplumber
```

If you chose `none` for audio during the install:

```
sudo pacman -S pipewire pipewire-pulse wireplumber
```

then log out and back in. Some newer laptops also need `sof-firmware`:

```
sudo pacman -S sof-firmware
```

and a reboot.

### Wi-Fi unstable or not connecting with the iwd backend

Only on systems installed with 1.0.5 beta or older: if you chose **NetworkManager (iwd backend)**, tell NetworkManager to use iwd, so it does not run wpa_supplicant next to it:

```
sudo tee /etc/NetworkManager/conf.d/wifi_backend.conf <<'END'
[device]
wifi.backend=iwd
END
sudo systemctl restart NetworkManager
```


## An update broke the system (btrfs)

On a btrfs install, boot the snapshot from before the update: GRUB > **NaiadOS snapshots**. Then follow [[Rolling back|Post-installation#rolling-back]].

## Repair from the live stick

If the installed system does not boot at all, boot the live stick, then mount and chroot into it. Example with root on `/dev/nvme0n1p2` and EFI on `/dev/nvme0n1p1`:

```
mount /dev/nvme0n1p2 /mnt
mount /dev/nvme0n1p1 /mnt/boot/efi
arch-chroot /mnt
```

Inside you can repair it, for example:

```
pacman -Syu                                  # finish a broken update
mkinitcpio -P                                # rebuild the initramfs
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=NaiadOS
grub-mkconfig -o /boot/grub/grub.cfg         # reinstall GRUB
```

Then `exit`, `umount -R /mnt` and reboot.

## Reporting a bug

Open an [issue](https://github.com/wvgaa/NaiadOS/issues) with:
- the NaiadOS version (`grep VERSION /etc/os-release`, or the ISO name)
- your computer model, and graphics card if the problem is graphical
- what you did, what you expected, and what happened instead
- for install problems: `/var/log/naiadinstall.log` (on the installed system, or in the live system if you did not reboot yet)
- for boot problems: `journalctl -b -1 -p 3` (errors of the previous boot)

To get a log off the live system before rebooting, copy it to a second USB stick. Check the log for anything private before posting it.

## "signature is unknown trust" or "invalid or corrupted package (PGP signature)" for naiados-repo

NaiadOS 1.0 signs its packages with a new key. Systems installed with 1.0.5 beta or older still trust only the old one. Import the new key once, then update:

```
curl -LO https://raw.githubusercontent.com/wvgaa/NaiadOS/main/keyring/naiados-keyring/naiados.gpg
sudo pacman-key --add naiados.gpg
sudo pacman-key --lsign-key 85C1075A99559532063380186492612608BD3F01
sudo pacman -Syu
```
