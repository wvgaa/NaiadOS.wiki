# Installation guide

This page gets you from the download to a running live system with internet. From there you install with [[naiadinstall|naiadinstall]] or [[by hand|Manual-installation]].

**Before you start:**
- Back up everything you care about. Installing next to Windows or another Linux is supported, but a wrong choice in the disk setup erases data.
- Check the [requirements](Home#requirements): UEFI, Secure Boot off, 8 GB of disk, internet.

## 1. Download

Get the ISO and `sha256sum.txt` from the latest [release](https://github.com/wvgaa/NaiadOS/releases). Put both in the same folder and check the download:

```
sha256sum -c sha256sum.txt
```

It must print `OK`. If it does not, download the ISO again.

On Windows (PowerShell), compare the hash by eye with the one in `sha256sum.txt`:

```
Get-FileHash .\naiados-*-x86_64.iso -Algorithm SHA256
```

## 2. Write the USB stick

You need a USB stick of 2 GB or more. **Everything on it is erased.**

### Linux

Find the stick first:

```
lsblk
```

Look at the SIZE and MODEL columns. The stick is a whole disk like `/dev/sdb`, not a partition like `/dev/sdb1`. Then write the ISO:

```
sudo dd if=naiados-1.0.5-beta-x86_64.iso of=/dev/sdX bs=4M status=progress oflag=sync
```

Replace `/dev/sdX` with your stick. **Warning:** `dd` does not ask. If you give it your system disk, that disk is gone.

### Windows and macOS

Use [balenaEtcher](https://etcher.balena.io), or [Rufus](https://rufus.ie) on Windows. In Rufus, pick **DD image mode** when it asks.

**Note:** Ventoy is not tested. If it does not boot, write the stick with one of the tools above.

## 3. Firmware settings

Open the firmware setup (usually F2, F10, F12, Del or Esc right after power on, depending on the vendor) and check:

- **Secure Boot: off.** NaiadOS is not signed for Secure Boot. With it on, the stick is refused or nothing happens.
- **Boot mode: UEFI.** Turn off CSM / Legacy / "UEFI and Legacy". NaiadOS cannot boot or install in BIOS mode.
- **Windows Fast Startup** (if you keep Windows): turn it off in Windows (Control Panel > Power Options > "Choose what the power buttons do"). Otherwise Windows leaves its partitions locked.
- **Intel RST / RAID mode** (some laptops): if the installer shows no disks, switch the SATA mode to **AHCI**. Do this only after reading how to switch it without breaking an existing Windows.

## 4. Boot the live system

Plug in the stick and open the firmware boot menu (often F12, F9, F8 or Esc). Pick the entry that starts with **UEFI:** and names your stick.

The live system logs in as `root` on its own and shows the NaiadOS logo, the version and a short help text. You are now in a normal Arch-style console: every Arch tool is there.

**Tip:** the console keyboard is US by default. For another layout, for example German:

```
loadkeys de-latin1
```

`localectl list-keymaps` lists all layouts.

## 5. Connect to the internet

### Wired

Plug in the cable. It connects on its own.

### Wi-Fi

```
nmtui
```

Choose **Activate a connection**, pick your network, type the password, then **Back** and **Quit**.

**Note:** if no Wi-Fi networks show up, the card may be blocked:

```
rfkill unblock wifi
```

Some cards need firmware that only works after a reboot into the installed system, or are not supported in Linux at all. Use a cable or USB tethering from your phone in that case.

### Check it

```
ping -c 3 archlinux.org
```

You should get replies. Press Ctrl+C to stop if you left out `-c 3`.

## 6. Install

- **Guided:** type `naiadinstall` and follow [[naiadinstall|naiadinstall]].
- **By hand:** follow [[Manual installation|Manual-installation]].

After the install, see [[Post-installation|Post-installation]].
