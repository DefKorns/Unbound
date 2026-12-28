<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img alt="Unbound" src="assets/logo-light.svg" width="420">
  </picture>
</p>

# Unbound

A desktop app that puts your own games, more systems and a few console settings on the Sega Mega Drive Mini and Mega Drive Mini 2, without the Project Lunar tools and without hakchi.

> **Status: in testing.** There is no public download yet. The work covers the Mega Drive Mini (the 2019 console, "Mini 1") and the Mega Drive Mini 2, from a Windows PC. Other operating systems come later.

## Why Unbound exists

Project Lunar gave the Mega Drive Mini its first real way to run your own games, but the team behind it dissolved and development stopped with a lot left open. Then a data loss took the payloads and the RetroArch build that Project Lunar needs to install, so a console can no longer be reinstalled from it. Most people now use Hakchi CE, which was built for the Nintendo minis and later adapted to the Sega consoles.

Unbound starts from that gap. The aim is to fix what stayed broken and to improve on what the community has, taking the best ideas from Project Lunar and from hakchi on the minis, in one app that anyone can use without a command line. It is written in the open, under a free licence, so that it does not stop when one person does.

## What it does

- **Install once, then use the app.** The first run backs up your console, installs a small base system next to the stock one, and keeps the console bootable.
- **Your library on the console.** Add your own ROMs (cover, title, region and language versions), tick the ones you want, and a Sync puts exactly that on the console. Stock games can be kept, hidden or removed. Saves are mirrored to your PC.
- **More systems.** Master System, Game Gear and 32X run through RetroArch cores, next to the Mega Drive games that the console's own emulator runs.
- **Sega CD.** On the Mini 2, cue sheets and ISO images are converted for the console's own emulator. CHD images run through RetroArch. On the Mini 1, Sega CD runs only through RetroArch: use a CHD or ISO image.
- **Sync over USB or Wi-Fi.** The console can use a USB drive as game storage.
- **Display and speed options.** Scanline strength per game and an optional, temperature-guarded overclock.
- **A way back.** Uninstall puts the console back to the factory state from the backup the app made.

## What you need

- A Mega Drive Mini or a Mega Drive Mini 2 (or their Genesis versions).
- A USB cable that carries data. The cable that comes with the console won't work. The Mini 2 needs a USB A to A cable, plugged into the player 2 controller port, not the micro-USB port.
- A Windows PC. Unbound is portable: unzip it and run it, there is no installer.
- Free disk space for the console backup: about 19 GB for a Mini 2, much less for a Mini 1. The app shows the exact figure before it starts.
- Your own games. Unbound ships no ROMs, no firmware, no BIOS files and no cover art.

## First run

1. **Before you start.** The app keeps its `Backups` folder next to the executable. If you already have a backup of a Mini 1 (Unbound's or a Project Lunar folder), you can point the app at it. For a Mini 2, choose its Unbound backup file.
2. **Connect the console in FEL mode.** The app tells you how, and detects the console by itself.
3. **Check and back up.** The app checks that it knows the console and its firmware, and reads a full backup of it.
4. **Install.** It starts by itself after the backup. The progress shows on the TV too. Do not unplug the console from the moment it is found until the app says it is done.

If the app cannot talk to the console, it says why. A missing USB driver on Windows is the most common cause.

## Your games

- Drag a ROM into the app window, or use **Add game**. The app reads the ROM, looks it up (a bundled database first, then ScreenScraper or TheGamesDB) and fills in the form. You can enter your own ScreenScraper account in Settings; the password is kept in the Windows Credential Manager.
- Sega CD and some other systems need BIOS files that the app cannot provide. Put them in the `Bios` folder next to the executable; at the next Sync the app offers to copy them to the console.
- Your dumps are never modified. The app keeps its own copies next to the executable.

## Going back

Choose **Uninstall Unbound** for your console in the app. The console returns to the factory state recorded in the backup, and the backup stays where it is.

Keep the `Backups` folder: it is the only copy of your console's original data, and it is how the app knows your consoles. If you move the app to another folder, move its `Backups` and `Collections` folders with it.

## Source code

The source code is not in this repository yet.

## Licence

Unbound is free software under the [GNU General Public License v3.0 or later](LICENSE). The console kernel and U-Boot keep their own GPL-2.0 licence as separate components.

Unbound is an independent project. It is not affiliated with or endorsed by Sega. Sega, Mega Drive, Genesis and related names are trademarks of their owners.
