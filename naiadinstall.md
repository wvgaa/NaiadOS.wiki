# naiadinstall

`naiadinstall` is the NaiadOS installer: a text menu in the live console. It does what the [[manual installation|Manual-installation]] does, with checks that stop the common mistakes.

Start it from the live system, after you are [connected to the internet](Installation-guide#5-connect-to-the-internet):

```
naiadinstall
```

## Using the menu

| Key | Action |
|---|---|
| Up / Down | move |
| Enter | open or choose |
| Esc | go back without changing anything |
| / | search, in the long lists (keyboard layout, locale, timezone) |

The left side lists the steps. A configured step is marked, the right side shows its current value. You can do the steps in any order and change them again before you choose **Install**, with one exception: **Filesystem comes before Disk Configuration**, because the disk setup formats right away.

Nothing touches your disks until a screen asks you to **type `YES`**. Every screen before that can be left with Esc.

## The steps

### Keyboard Layout

The console keyboard layout of the installed system, for example `us`, `de-latin1`, `fr`, `uk`. Press `/` and type to search.

It is used for the console, the desktop and the login screen. Hyprland, Niri and other window managers read their own config: set `kb_layout` there.

### Locale

The system language and formats, for example `en_US.UTF-8` or `de_DE.UTF-8`. Pick a `.UTF-8` one. Press `/` to search.

### Filesystem

The filesystem for the root partition (and for `/home`, if you format a separate one). The EFI partition is always FAT32.

| Choice | Pick it if |
|---|---|
| **ext4** (default) | you are not sure. Mature, fast, easy to repair. |
| **btrfs** | you want automatic snapshots: every update can be undone from the GRUB menu. See [[btrfs and snapshots|Post-installation#btrfs-and-snapshots]]. |
| **xfs** | you work with large files on big disks. An XFS partition cannot be shrunk later. |
| **f2fs** | flash storage (SSD, NVMe, SD card), mostly for small or slow flash. |

If you change the filesystem after Disk Configuration, the disk setup is undone and you run Disk Configuration again.

### Disk Configuration

Where NaiadOS goes. Four ways:

#### Use entire disk (erase everything)

For an empty disk or one you want to wipe completely.

- Creates a new GPT partition table, a 512 MiB EFI partition and one root partition with the rest of the disk.
- **Everything on the disk is deleted**, including other operating systems. The confirmation screen lists every partition that will be destroyed and warns you if it finds Windows or Linux.
- Then it asks whether to **create a swapfile**. Say yes with 8 GB of RAM or less. The size is chosen for you: 8 GB with up to 4 GB of RAM, 4 GB with up to 16 GB, 2 GB above that.

#### Use free space

For installing **next to Windows or another Linux** when you already made room (unallocated space) for NaiadOS.

- The disk must use GPT and already have an EFI partition (any disk with a UEFI Windows or Linux has one).
- Only free regions of **8 GB or more** are shown.
- NaiadOS creates one root partition in the free space and **reuses the existing EFI partition** without formatting it. Other systems' boot files stay untouched.
- No swap is created here.

To make room from Windows: open **Disk Management**, right-click the Windows partition (C:), **Shrink Volume**, and leave the space unallocated. Do not create a new partition in it.

#### Use an existing partition

For a partition that already exists and can be erased, for example an old Linux install or a data partition you no longer need.

- The chosen partition is **formatted**. Everything on it is lost, the rest of the disk is not touched.
- Not offered: the live USB, partitions that are in use (mounted) and EFI partitions.
- The disk needs an EFI partition. It is reused, never formatted.
- No swap is created here.

#### Manual partitioning (cfdisk)

Full control. `cfdisk` opens on the disk you pick. Nothing is written until you choose **Write** inside cfdisk and type `yes`.

NaiadOS needs:
- one partition for root, type **Linux filesystem**
- one **EFI System** partition of 300 MB or more. You can reuse an existing one, it is then only mounted.

Optional:
- a **Linux swap** partition
- a partition for a separate **/home**

After cfdisk closes, the installer asks which partition is which: root, EFI (if there are several), swap (a partition, a swapfile on root, or none) and /home. An existing /home can be **kept with its files** or formatted. The summary shows exactly what will be formatted before you type `YES`.

**Tip:** a separate /home that you keep lets you reinstall later without losing your files.

### Hostname

The computer's name on the network, for example `naiad-laptop`. Letters, digits and hyphens, up to 63 characters, not starting or ending with a hyphen.

### User Account

Your login user. The username must start with a letter or `_`, and may contain letters, digits, `_` and `-`. Use lowercase: Linux usernames are case-sensitive.

You are asked for a password (twice) and whether the user gets **sudo** rights. Say yes for your own account: it adds the user to the `wheel` group, which may use `sudo`. You can add more users, and leave the name empty to finish.

**Note:** the passwords are typed blind (shown as `*`). The keyboard layout during the install is the live system's (US unless you ran `loadkeys`), so be careful with special characters.

### Root Password

The password of the `root` account. Asked twice. Use a different one than your user's.

### Profile

**UI:** the desktop environment or window manager, with a login screen.

| UI | Login screen |
|---|---|
| GNOME, Budgie | GDM |
| KDE Plasma | SDDM |
| Xfce, Cinnamon, MATE, LXDE | LightDM |
| COSMIC | cosmic-greeter |
| Hyprland, Sway, Niri, Wayfire | SDDM |
| i3, bspwm, Qtile | LightDM |

The window managers come with a minimal setup (a bar, a launcher and a terminal) and their default config. They are a starting point to build on, not a finished desktop. If you have never used one, pick a desktop environment.

The login screen gets the NaiadOS background. GNOME, Budgie, Cinnamon, MATE, KDE Plasma, Xfce, Sway and COSMIC start with the NaiadOS wallpaper. All NaiadOS wallpapers are in `/usr/share/backgrounds/naiados/`.

**Audio:** `pipewire` (recommended), `pulseaudio` or `none`.

### Kernel

| Choice | What you get |
|---|---|
| **LTS** (default) | `linux-naiados-lts`, the long-term support series. The safe choice. |
| **Stable** | `linux-naiados`, the latest stable series. Newer hardware support. |
| **Both** | both kernels. Stable boots by default, LTS stays in the boot menu as a fallback. |
| **Compile** | your own kernel, built during the install. See [[Custom kernel|Custom-kernel]]. |

More about the kernels: [[Kernels|Kernels]].

### Bootloader

| Choice | What it does |
|---|---|
| **NaiadOS GRUB** (default) | installs GRUB into its own folder `EFI/NaiadOS` on the EFI partition. Windows and other Linux installs are found and appear in its menu (os-prober). NaiadOS boots first. |
| **Keep existing** | installs no bootloader. You add NaiadOS to the bootloader of your other Linux afterwards. The steps are printed at the end of the install. |

The screen lists the boot entries already on the machine. Other bootloaders are never deleted: they stay reachable in the firmware boot menu.

Keep existing is refused when the disk setup created a new, empty EFI partition, or when no other bootloader exists. Without a bootloader NaiadOS would not boot.

### Timezone

For example `Europe/Berlin` or `America/New_York`. Press `/` to search by city.

### Network Configuration

- **NetworkManager (default backend)**: recommended.
- **NetworkManager (iwd backend)**: uses iwd for Wi-Fi. Only pick it if you know you want iwd.

Either way you manage connections with `nmtui`, `nmcli` or your desktop's network applet.

### Install

Shows a summary of every choice. Press `Y` to start. If something is not set, the installer lists it and asks again.

The install then:
1. checks the internet connection, refreshes the mirror list and the pacman keyring
2. installs the base system, the kernel, the desktop and the drivers (most of the install time)
3. compiles your kernel, if you chose Compile
4. writes fstab, hostname, locale, timezone, users, passwords and services
5. offers to remove Windows leftovers, if this install replaced the last Windows partition (see below)
6. installs the bootloader

Everything that is printed is also saved in `/var/log/naiadinstall.log`, on the new system as well. Attach it to bug reports.

At the end you can **reboot**, **stay in the live system**, or **chroot** into the new system to change more things by hand (type `exit` when done). Remove the USB stick when the machine restarts.

#### Windows leftovers

If the install replaced the last Windows partition, the installer offers to remove what Windows left behind: its boot entries and the `EFI/Microsoft` folder, and then the Windows-only partitions (reserved and recovery). Each question defaults to **no**. It is never offered while any Windows partition is still on the machine.

### Abort

Leaves the installer without installing. You are asked whether to **save your choices**. They are saved in `/root/.naiadinstall.conf` (on the live system, so only until reboot) and offered again the next time you start `naiadinstall`. Disk setup, users and passwords are never saved.
