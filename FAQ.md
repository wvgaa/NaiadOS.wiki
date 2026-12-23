# FAQ

### Is NaiadOS just Arch?

Mostly, on purpose. It uses the Arch repositories, pacman and the AUR, and the Arch Wiki applies. NaiadOS adds a guided installer, its own debloated kernels (and the option to compile your own during the install), a small signed repository and its branding. You get the control of Arch without having to do the whole install by hand, and you can still do it by hand if you want: see [[Manual installation|Manual-installation]].

### Is it stable?

Yes, since 1.0 (31 December 2026). It is a rolling release like Arch, so keep backups, and use btrfs if you want snapshots to roll back a bad update.

### Can I use it next to Windows?

Yes. Make room in Windows first (Disk Management > Shrink Volume), then use **Use free space** in [[naiadinstall|naiadinstall#use-free-space]]. GRUB will show both systems. Turn off Windows Fast Startup.

### Does it work on BIOS / legacy computers?

No. NaiadOS is UEFI only. Almost every computer from 2012 on has UEFI.

### Why does Secure Boot have to be off?

The NaiadOS bootloader and kernels are not signed with a key that the firmware trusts. NaiadOS 1.0 does not support Secure Boot.

### Does it work in a virtual machine?

Yes, with EFI turned on in the VM settings (VirtualBox: Settings > System > Enable EFI; virt-manager: firmware UEFI). For Wayland window managers, turn on 3D acceleration.

### Do NVIDIA graphics cards work?

Yes. nouveau works out of the box, and the NVIDIA driver installs with the kernel headers, see [[Kernels|Kernels#dkms-and-nvidia]].

### Which kernel should I choose?

LTS if you are not sure. Stable for very new hardware. Both for the safety of a fallback. See [[Kernels|Kernels#lts-or-stable]].

### Do I need to compile my own kernel?

No. The prebuilt kernels are the same config. Compiling makes the kernel slightly faster on your CPU and lets you change what is inside. It takes about an hour. See [[Custom kernel|Custom-kernel]].

### How do I update?

`sudo pacman -Syu`. This updates Arch packages and the NaiadOS kernels.

### Can I use the AUR, Flatpak, yay, paru?

Yes, all of them. See [[Package repository|Package-repository#aur]].

### I forgot my password

Boot the live stick, mount the root partition and chroot (see [[Troubleshooting|Troubleshooting#repair-from-the-live-stick]]), then:

```
passwd yourname
```

### How do I uninstall NaiadOS?

From the other system: delete the NaiadOS partitions (Windows: Disk Management) and the `EFI/NaiadOS` folder on the EFI partition. The NaiadOS entry in the firmware boot menu then leads nowhere: remove it in the firmware setup, or from Linux with `sudo efibootmgr` (find the number) and `sudo efibootmgr -b XXXX -B`. On a disk that only had NaiadOS, just install something else over it.

### Where do I report bugs or ask questions?

[GitHub Issues](https://github.com/wvgaa/NaiadOS/issues). Read [[Troubleshooting|Troubleshooting#reporting-a-bug]] first for what to include.
