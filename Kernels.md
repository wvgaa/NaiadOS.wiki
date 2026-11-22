# Kernels

NaiadOS ships two kernels, built from the official kernel.org source with a debloated configuration. They come from the [[NaiadOS repository|Package-repository]] and update with `pacman -Syu` like any other package.

| Package | Series | Files in /boot |
|---|---|---|
| `linux-naiados-lts` | long-term support (6.18) | `vmlinuz-naiados-lts`, `initramfs-naiados-lts.img` |
| `linux-naiados` | latest stable (7.2) | `vmlinuz-naiados`, `initramfs-naiados.img` |
| `linux-naiados-custom` | the one you [[compiled yourself|Custom-kernel]] | `vmlinuz-naiados-custom`, `initramfs-naiados-custom.img` |

Check which one is running:

```
uname -r
```

## What is different from Arch's kernels

- **Removed:** debug tracers, latency and scheduler statistics, kexec/kdump, Xen guest support, and other features only servers or kernel developers use.
- **Smaller:** modules are compressed with zstd level 19, like Arch. Installed size is about 160 MB.
- **Kept:** everything a desktop or laptop needs: Intel, AMD and NVIDIA (nouveau) graphics, Wi-Fi and Bluetooth, sound, KVM, NTFS and exFAT, AppArmor, and sched_ext (for `scx` schedulers).
- **No headers package yet.** See [DKMS and NVIDIA](#dkms-and-nvidia).

## LTS or Stable?

- **LTS** gets only bug and security fixes for years. Choose it if you want things to just work.
- **Stable** supports the newest hardware (new GPUs, new Wi-Fi cards, new laptops). Choose it if your hardware is from the last year or something does not work on LTS.
- **Both:** Stable boots by default, LTS is in the GRUB menu as a fallback if an update breaks something.

## Add or switch a kernel after the install

Install the other kernel, write its initramfs preset, and update GRUB. Example for adding `linux-naiados`:

```
sudo pacman -S linux-naiados
sudo tee /etc/mkinitcpio.d/linux-naiados.preset <<'END'
ALL_config="/etc/mkinitcpio.conf"
ALL_kver="/boot/vmlinuz-naiados"
PRESETS=("default")
default_image="/boot/initramfs-naiados.img"
END
sudo mkinitcpio -p linux-naiados
sudo grub-mkconfig -o /boot/grub/grub.cfg
```

For `linux-naiados-lts`, replace every `naiados` with `naiados-lts`.

GRUB boots the newest-sorted kernel first, which is usually the LTS. To boot `linux-naiados` by default, add this to `/etc/default/grub` and run `grub-mkconfig` again:

```
GRUB_TOP_LEVEL="/boot/vmlinuz-naiados"
```

Other kernels are in **Advanced options for NaiadOS** in the GRUB menu.

Remove a kernel only after you booted into the other one:

```
sudo pacman -Rns linux-naiados-lts
sudo rm /etc/mkinitcpio.d/linux-naiados-lts.preset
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

DKMS modules are built against kernel headers. The NaiadOS kernels do not have a headers package yet, so **DKMS does not work on them**. This affects:

- the NVIDIA driver (`nvidia-open`, `nvidia-open-dkms`, `nvidia-dkms`)
- VirtualBox host modules, v4l2loopback, some Wi-Fi drivers from the AUR, and other `*-dkms` packages

What to do:
- **NVIDIA:** the open-source nouveau driver is included and works out of the box, but is slow on modern cards. For the NVIDIA driver, install Arch's kernel with headers and the DKMS driver, and boot that kernel:

  ```
  sudo pacman -S linux linux-headers nvidia-open-dkms
  sudo grub-mkconfig -o /boot/grub/grub.cfg
  ```

  Then follow [NVIDIA on the Arch Wiki](https://wiki.archlinux.org/title/NVIDIA).
- **Virtual machines:** use QEMU/KVM (virt-manager), which needs no extra modules.
