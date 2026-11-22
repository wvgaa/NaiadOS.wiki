# NaiadOS Wiki

NaiadOS is an Arch Linux based distribution: Arch's control and simplicity, a debloated kernel, a guided TUI installer, and the rest left to you. *A guide, not a gatekeeper.*

Everything that works on Arch works on NaiadOS. It uses the Arch repositories, pacman and the AUR, so the [Arch Wiki](https://wiki.archlinux.org) applies to almost everything after the install. This wiki covers the parts that are specific to NaiadOS.

## Start here

1. [[Installation guide|Installation-guide]]: download, write the USB stick, boot, connect to the internet.
2. Then install, one of two ways:
   - [[naiadinstall|naiadinstall]]: the guided installer, every screen explained.
   - [[Manual installation|Manual-installation]]: the Arch way, by hand, plus the NaiadOS parts.
3. [[Post-installation|Post-installation]]: first steps on the new system.

## Reference

- [[Custom kernel|Custom-kernel]]: compile your own kernel during the install.
- [[Kernels|Kernels]]: linux-naiados and linux-naiados-lts, what is different from Arch's kernels.
- [[Package repository|Package-repository]]: naiados-repo, the signing key, updates.
- [[Troubleshooting|Troubleshooting]]: boot, network, installer and desktop problems.
- [[FAQ|FAQ]]

## Requirements

| | |
|---|---|
| CPU | x86-64 (64-bit Intel or AMD) |
| Firmware | UEFI. BIOS/legacy boot is not supported. |
| Secure Boot | must be turned off |
| Disk | 8 GB minimum, 20 GB or more recommended. 15 GB free if you compile your own kernel. |
| Internet | required during the install (wired or Wi-Fi) |

## Links

- Downloads: [GitHub Releases](https://github.com/wvgaa/NaiadOS/releases)
- Source code: [wvgaa/NaiadOS](https://github.com/wvgaa/NaiadOS)
- Package repository: [wvgaa/naiados-repo](https://github.com/wvgaa/naiados-repo)
- Bug reports: [Issues](https://github.com/wvgaa/NaiadOS/issues)
- Website: [naiados.org](https://naiados.org)

NaiadOS is still in beta. Test it in a VM or on a spare machine, and back up your data before installing next to another system.
