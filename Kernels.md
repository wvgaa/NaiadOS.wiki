# Kernels

NaiadOS ships two kernels, built from the official kernel.org source with a debloated configuration. They come from the [[NaiadOS repository|Package-repository]] and update with `pacman -Syu` like any other package.

| Package | Series | Files in /boot |
|---|---|---|
| `linux-naiados-lts` | long-term support (6.18) | `vmlinuz-linux-naiados-lts`, `initramfs-linux-naiados-lts.img` |
| `linux-naiados` | latest stable (7.3) | `vmlinuz-linux-naiados`, `initramfs-linux-naiados.img` |
| `linux-naiados-custom` | the one you [[compiled yourself|Custom-kernel]] | `vmlinuz-linux-naiados-custom`, `initramfs-linux-naiados-custom.img` |

Each kernel has a `-headers` package (`linux-naiados-lts-headers`, ...) for building extra modules.

**Note:** systems installed with NaiadOS 1.0.5 beta or older keep the old names (`vmlinuz-naiados-lts`, ...). Updates keep working with them.

Check which one is running:

```
uname -r
```

## What is different from Arch's kernels

- **Removed:** debug tracers, latency and scheduler statistics, kexec/kdump, Xen guest support, datacenter network cards, InfiniBand, embedded and industrial buses, old filesystems, and other features only servers or kernel developers use.
- **Smaller:** modules are compressed with zstd level 19, like Arch. Installed size is about 118 MB (Stable) and 124 MB (LTS).
- **Kept:** everything a desktop or laptop needs: Intel, AMD and NVIDIA (nouveau) graphics, Wi-Fi and Bluetooth, sound, KVM, NTFS and exFAT, AppArmor, and sched_ext (for `scx` schedulers).
- **Headers packages** for DKMS and the NVIDIA driver. See [DKMS and NVIDIA](#dkms-and-nvidia).

## LTS or Stable?

- **LTS** gets only bug and security fixes for years. Choose it if you want things to just work.
- **Stable** supports the newest hardware (new GPUs, new Wi-Fi cards, new laptops). Choose it if your hardware is from the last year or something does not work on LTS.
- **Both:** Stable boots by default, LTS is in the GRUB menu as a fallback if an update breaks something.

## Add or switch a kernel after the install

Install the other kernel and update GRUB. The package creates its initramfs by itself:

```
sudo pacman -S linux-naiados
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

GRUB boots the newest-sorted kernel first, which is usually the LTS. To boot `linux-naiados` by default, add this to `/etc/default/grub` and run `grub-mkconfig` again:

```
GRUB_TOP_LEVEL="/boot/vmlinuz-linux-naiados"
```

Other kernels are in **Advanced options for NaiadOS** in the GRUB menu.

Remove a kernel only after you booted into the other one:

```
sudo pacman -Rns linux-naiados-lts
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

## Using Arch's kernels

The Arch kernels work on NaiadOS and come with their own presets:

```
sudo pacman -S linux linux-headers
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

Keep a NaiadOS kernel installed as a fallback, or remove it as shown above.

## DKMS and NVIDIA

DKMS modules are built against the kernel headers. Install the headers for every kernel you use:

```
sudo pacman -S linux-naiados-lts-headers      # and/or linux-naiados-headers
```

### NVIDIA

The open-source nouveau driver is included and works out of the box, but is slow on modern cards. For the NVIDIA driver:

```
sudo pacman -S linux-naiados-lts-headers nvidia-open-dkms nvidia-utils
```

Use `nvidia-open-dkms` for GeForce RTX 20xx (Turing) and newer. Older cards need a driver from the AUR, see [NVIDIA on the Arch Wiki](https://wiki.archlinux.org/title/NVIDIA). Reboot afterwards.

Tools that set up NVIDIA for you, like HyDE's installer, find the right headers package by themselves.

### Other DKMS modules

VirtualBox host modules (`virtualbox-host-dkms`), `v4l2loopback-dkms` and Wi-Fi drivers from the AUR work the same way: install the headers first.
