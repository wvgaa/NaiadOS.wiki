# Package repository

NaiadOS uses the normal Arch repositories (`core`, `extra`, and `multilib` if you enable it) for everything, plus one small repository of its own: **naiados-repo**. It holds only what NaiadOS builds itself.

| Package | What |
|---|---|
| `linux-naiados` | NaiadOS kernel, latest stable series |
| `linux-naiados-lts` | NaiadOS kernel, LTS series |
| `linux-naiados-headers`, `linux-naiados-lts-headers` | headers for DKMS modules (NVIDIA and others) |
| `naiados-keyring` | the NaiadOS signing key |
| `naiados-base` | for manual installs: repository entry, NaiadOS name and logo, LTS kernel fix |
| `naiadcheck` | a system health check (updates, disk health, failed services, orphan packages) |

The packages are hosted as a [GitHub release](https://github.com/wvgaa/naiados-repo/releases/tag/x86_64). The kernel build files (PKGBUILD, config, hooks) are in the [repository itself](https://github.com/wvgaa/naiados-repo).

## Updating

One command updates everything, Arch packages and NaiadOS packages alike:

```
sudo pacman -Syu
```

Update regularly, and read the [Arch news](https://archlinux.org/news/) before big updates: sometimes a manual step is needed. Never run `pacman -Sy <package>` without the `u`. A partial upgrade can break the system.

## pacman.conf

Installed systems already have this at the end of `/etc/pacman.conf`:

```
[naiados-repo]
SigLevel = Required DatabaseOptional
Server = https://github.com/wvgaa/naiados-repo/releases/download/x86_64
```

If it is missing (for example after a [[manual installation|Manual-installation]] that skipped the step), add it, then run `sudo pacman -Syu`.

## The signing key

Every package is signed. pacman refuses a package that is not signed by the NaiadOS key.

- Name: `NaiadOS Package Signing`
- Fingerprint: `85C1 075A 9955 9532 0633 8018 6492 6126 08BD 3F01`

The key comes with the `naiados-keyring` package, so later key changes arrive as normal updates. Check that it is trusted:

```
pacman-key --list-keys 85C1075A99559532063380186492612608BD3F01
```

## Using the repository on plain Arch

The NaiadOS kernels and naiadcheck also work on a normal Arch install. Add the [pacman.conf block](#pacmanconf), then trust the key and install the keyring:

```
curl -LO https://raw.githubusercontent.com/wvgaa/NaiadOS/main/keyring/naiados-keyring/naiados.gpg
sudo pacman-key --add naiados.gpg
sudo pacman-key --lsign-key 85C1075A99559532063380186492612608BD3F01
sudo pacman -Sy naiados-keyring
```

Then install a kernel as described in [[Kernels|Kernels#add-or-switch-a-kernel-after-the-install]].

## naiadcheck

```
sudo pacman -S naiadcheck
naiadcheck
```

It reports pending updates (and AUR updates if `yay` or `paru` is installed), the SMART health of your disks, failed systemd services, orphan packages, the size of the pacman cache and free disk space. It only reads and reports, it changes nothing. It asks for your password once, because reading disk health needs root.

Pending updates are compared with the package lists from your last `pacman -Syu`.

## AUR

The AUR works as on Arch. Install an AUR helper like `yay` or `paru` by hand once:

```
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay-bin.git
cd yay-bin
makepkg -si
```

AUR packages are written by users, not checked by Arch or NaiadOS. Read the PKGBUILD before you install.
