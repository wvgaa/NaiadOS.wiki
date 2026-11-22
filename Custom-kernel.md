# Custom kernel

`naiadinstall` can compile your own kernel during the install: same source and same NaiadOS config as the prebuilt kernels, but optimized for your CPU, and optionally with your own changes in `menuconfig`.

## Requirements

- **15 GB free** on the root partition. The source and build files need 5 to 10 GB on top of the system. They are deleted after the build.
- **Time.** About 50 minutes on a laptop with 16 CPU threads. The installer shows an estimate for your CPU. Laptops are slower when they get hot, so plug in the power and do not close the lid.
- **Internet**, to download the kernel source from kernel.org.

## How to choose it

In `naiadinstall`, open **Kernel** and choose **Compile**. Three questions follow:

1. **Which kernel source?**
   - **LTS**: the same version as `linux-naiados-lts`.
   - **Latest stable**: the same version as `linux-naiados`.
2. **How?**
   - **Compile & use**: the NaiadOS config, built for your CPU. Nothing to decide.
   - **Decide what's inside & compile**: opens `menuconfig` before the build, so you can turn features on or off.
3. **Also install the prebuilt LTS kernel as a fallback?** Recommended: **Yes**. If your own kernel ever does not boot, you pick the LTS in the GRUB menu.

## What happens during the install

1. The base system is installed first.
2. The source is downloaded and **checked against the kernel.org signing keys** (Linus Torvalds, Greg Kroah-Hartman, Sasha Levin). A source that fails the check is not built.
3. With "Decide what's inside": `menuconfig` opens (see below).
4. The kernel is compiled with all CPU threads and installed as the package `linux-naiados-custom`.

If the build fails, the install does not stop with a broken system:
- with the fallback, it continues with the prebuilt LTS kernel
- without it, you are asked whether to install the prebuilt LTS instead

The reason for the failure is in `/var/log/naiadinstall.log`.

## Using menuconfig

`menuconfig` is the kernel's own configuration menu. The NaiadOS config is already loaded: you only change what you want different.

| Key | Action |
|---|---|
| Up / Down, Enter | move, open a submenu |
| Space | cycle an option: `[*]` built in, `[M]` module, `[ ]` off |
| / | search an option by name |
| ? | help for the selected option |
| Esc Esc | back, and at the top: exit |

When you exit, answer **Yes** to "save your new configuration". The build starts right away.

**Tips:**
- Change little at a time. Turning off the wrong driver can leave you without a disk, keyboard or display. Keep the LTS fallback.
- To name your kernel, set **General setup > Local version**. It is added to the version, for example `7.2.7-mykernel`, which you see with `uname -r`.
- Your configuration is saved as `/boot/config-naiados-custom`. On the running system, `zcat /proc/config.gz` shows it too.

## After the install

The custom kernel is the first entry in GRUB, and the default. The prebuilt LTS (if you chose it) is under **Advanced options for NaiadOS**.

**It is built for this machine's CPU.** Do not copy the disk or the kernel to another computer: on a different CPU it may not boot.

**It is not updated by pacman.** `linux-naiados-custom` is not in the NaiadOS repository, so `pacman -Syu` leaves it at the version you built. The prebuilt LTS fallback does get updates. To get a newer custom kernel, build it again from the PKGBUILDs in [naiados-repo](https://github.com/wvgaa/naiados-repo), or reinstall.

Like the prebuilt kernels, it has no headers package, so DKMS modules (NVIDIA driver and others) do not build. See [[Kernels|Kernels#dkms-and-nvidia]].
