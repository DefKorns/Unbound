<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img alt="Unbound" src="assets/logo-light.svg" width="420">
  </picture>
</p>

# Unbound

A desktop app that puts your own games, more systems and a few console settings on the Sega Mega Drive Mini, without the Project Lunar tools and without hakchi.

> **Status: beta in development.** There is no release yet. The first beta targets the Mega Drive Mini (the 2019 console, "Mini 1") on Windows. Other consoles and operating systems come later.

## Why Unbound exists

Project Lunar gave the Mega Drive Mini its first real way to run your own games, but the team behind it dissolved and development stopped with a lot left open. Then a data loss took the payloads and the RetroArch build that Project Lunar needs to install, so a console can no longer be reinstalled from it. Most people now use Hakchi CE, which was built for the Nintendo minis and later adapted to the Sega consoles.

Unbound starts from that gap. The aim is to fix what stayed broken and to improve on what the community has, taking the best ideas from Project Lunar and from hakchi on the minis, in one app that anyone can use without a command line. It is written in the open, under a free licence, so that it does not stop when one person does.

## What it does

- **Install once, then use the app.** The first run backs up your console, installs a small base system next to the stock one, and keeps the console bootable.
- **Your library on the console.** Add your own ROMs (cover, title, region and language versions), tick the ones you want, and a Sync puts exactly that on the console. Stock games can be kept, hidden or removed. Saves are mirrored to your PC.
- **More systems.** Master System, Game Gear, 32X and Sega CD run through RetroArch cores, next to the Mega Drive games that the console's own emulator runs.
- **Sync over USB or Wi-Fi.** The console can use a USB drive as game storage.
- **Display and speed options.** Scanline strength per game and an optional, temperature-guarded overclock.
- **A way back.** Uninstall puts the console back to the factory state from the backup the app made.

## What you need

- A Mega Drive Mini (Mini 1) and a USB cable that carries data. The cable that comes with the console won't work.
- A Windows PC. Unbound is portable: unzip it and run it, there is no installer.
- Your own games. Unbound ships no ROMs, no firmware, no BIOS files and no cover art.

## First run

1. **Before you start.** The app keeps its `Backups` folder next to the executable and tells you the free space needed. If you already have a backup of this console (Unbound's or a Project Lunar folder), you can point the app at it.
2. **Connect the console in FEL mode.** The app tells you how, and detects the console by itself.
3. **Check and back up.** The app checks that this is a Mini 1 with a known firmware and reads a full backup of it.
4. **Install.** It starts by itself after the backup. The progress shows on the TV too. Do not unplug the console from the moment it is found until the app says it is done.

If the app cannot talk to the console, it says why. A missing USB driver on Windows is the most common cause.

## Your games

- Drag a ROM into the app window, or use **Add game**. The app reads the ROM, looks it up (a bundled database, then ScreenScraper if you enter your own account in Settings) and fills in the form.
- Sega CD and some other systems need BIOS files that the app cannot provide. Put them in the `Bios` folder next to the executable; at the next Sync the app offers to copy them to the console.
- Dumps are never modified on your disk. The app keeps its own copy in the `Library` folder.

## Going back

Open **Backups** in the app and choose Uninstall. The console returns to the factory state recorded in the backup, and the backup stays where it is. Keep the `Backups` folder: it is the only copy of your console's original data.

## Building from source

You need the .NET 10 SDK. Open the solution, build and run the `Anvil.App` project.

Building sends Avalonia's anonymous build-time telemetry (project name hash, versions, operating system). It happens at compile time only; the built app sends nothing. Set `AVALONIA_TELEMETRY_OPTOUT=1` to opt out; it may be ignored when an Avalonia Community licence ticket is present on the machine.

## Licence

Unbound is free software under the [GNU General Public License v3.0 or later](LICENSE). The console kernel and U-Boot keep their own GPL-2.0 licence as separate components.

Unbound is an independent project. It is not affiliated with or endorsed by Sega. Sega, Mega Drive, Genesis and related names are trademarks of their owners.
