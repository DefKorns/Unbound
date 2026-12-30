# Installing and using Unbound

## What you need

- A Mega Drive Mini or a Mega Drive Mini 2 (or their Genesis versions).
- A USB cable that carries data. The cable that comes with the console won't work. The Mini 2 needs a USB A to A cable, plugged into the player 2 controller port, not the micro-USB port.
- A 64-bit Windows PC, or Linux (not tried yet).
- Free disk space: about 19 GB for a Mini 2 backup, plus about 11 GB while its factory games are unpacked; much less for a Mini 1. The app shows the backup figure before it starts.
- Your own games. Unbound ships no ROMs, no firmware, no BIOS files and no cover art.

## Download and install

Get the file for your system from the [release page](https://github.com/DefKorns/Unbound/releases/tag/v0.1.4-alpha):

| File | For |
| --- | --- |
| `Unbound-0.1.4-alpha-win-x64.zip` | Windows, 64-bit |
| `Unbound-0.1.4-alpha-linux-x64.tar.gz` | Linux, 64-bit |

There is no installer and you don't need .NET: unpack it into a folder you can write to and run `Unbound.exe` (Windows) or `Unbound` (Linux). RetroArch is included.

- Windows: the console in FEL mode needs a WinUSB driver, for example installed with [Zadig](https://zadig.akeo.ie/).
- Linux: `libusb-1.0` and permission to open the USB device (a udev rule, or root).

From 0.1.4-alpha the app can check for new versions and update itself. To update from 0.1.3 or earlier, close Unbound and copy the contents of the new folder over your current one. Do not delete the old folder: your console backup is in it.

## First run

1. **Before you start.** Press **Set up my console**. The app keeps its `Backups` folder next to the executable. If you already have a backup of a Mini 1 (Unbound's or a Project Lunar folder), you can point the app at it. For a Mini 2, choose its Unbound backup file.
2. **Connect the console in FEL mode.** The app shows the steps and finds the console by itself:
   - Mini 1: turn the console off and unplug its USB cable, move the power switch to ON, then hold **Reset** while you plug in the USB data cable. Let go once the console is found.
   - Mini 2: turn the console off and unplug its USB cable, move the power switch to ON and hold **Reset**, plug the micro-USB power cable into the rear port, plug the USB A to A cable (already in the PC) into port 2, then let go of **Reset**.
3. **Check and back up.** The app checks that it knows the console and its firmware, and reads a backup of it.
4. **Install.** It starts by itself after the backup. The progress shows on the TV too. Do not unplug the console or close the app until it says it is done. If the console does not restart by itself, turn it off and on.

If the app cannot talk to the console, it says why. On Windows, a missing USB driver is the most common cause.

## Your games

- Drag a ROM into the app window, or use **Add game**. The app reads the ROM, looks it up (a bundled database first, then ScreenScraper or TheGamesDB) and fills in the form. You can enter your own ScreenScraper account in Settings; the password is kept in your system's credential store (the Windows Credential Manager, or the Linux Secret Service).
- Sega CD and some other systems need BIOS files that the app cannot provide. Put them in the `Bios` folder next to the executable; at the next Sync the app offers to copy them to the console.
- Your dumps are never modified. The app keeps its own copies next to the executable.

## Going back

Choose **Uninstall Unbound** for your console in the app. The console returns to the factory state recorded in the backup, and the backup stays where it is.

For now, a console can only be managed from the PC that installed it.

Keep the `Backups` folder: it is the only copy of your console's original data, and it is how the app knows your consoles. If you move the app to another folder, move its `Backups` and `Collections` folders with it.
