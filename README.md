<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img alt="Unbound" src="assets/logo-light.svg" width="420">
  </picture>
</p>

# Unbound - Sega Mega Drive Mini Homebrew Enabler

Your own games, more systems and a few console settings on the Mega Drive Mini and Mega Drive Mini 2, from a desktop app.

> **Status: alpha.** [Download Unbound 0.1.5-alpha.1](https://github.com/DefKorns/Unbound/releases/tag/v0.1.5-alpha.1), then read [INSTALL.md](INSTALL.md).

## Features

- One-time install, with a backup of the console first
- Your own ROMs, with cover, title, region and language versions
- One Sync puts exactly the games you ticked on the console
- Stock games can be kept, hidden or removed
- Master System, Game Gear and 32X through RetroArch
- Sega CD (cue and ISO on the Mini 2's own emulator, CHD through RetroArch; on the Mini 1, CHD or ISO through RetroArch)
- Sync over USB or Wi-Fi
- USB drive as game storage
- Saves mirrored to your PC
- Scanline strength per game
- Optional, temperature-guarded overclock
- Updates from inside the app
- Uninstall back to the factory state
- Windows 64-bit (a Linux build is included but has not been tried)

## Supported firmware

| Console | Region | Firmware version | Tried on a real console |
| --- | --- | --- | --- |
| Mega Drive Mini | Europe | `v0.8.3-1085EU` | yes |
| Genesis Mini | North America | `v0.8.3-1080US` | yes |
| Mega Drive Mini | Japan | `v0.8.3-1085JP` | not yet |
| Mega Drive Mini | Asia | `v0.8.3-1085AS` | not yet |
| Mega Drive Mini 2 | Europe | `0371EU` | yes |
| Genesis Mini 2 | North America | `0371US` | not yet |
| Mega Drive Mini 2 | Japan | `0371JP` | not yet |

For a first install the console has to be in its factory state. The app checks this and changes nothing if the check fails.

### :warning: Warnings

Unbound is alpha software that writes to your console. Expect problems and use it at your own risk. Keep the `Backups` folder: it is the only copy of your console's original data.

Unbound ships no ROMs, no firmware, no BIOS files and no cover art.

### :warning: Reporting problems

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you open an issue: it says what to include and what must never be sent.

### Credits

Coded by [DefKorns](https://github.com/DefKorns)

Built on:

- [RetroArch](https://www.retroarch.com/) and the [libretro](https://www.libretro.com/) cores
- [GMWare.M2.Pecd](https://gitlab.com/modmyclassic/pc-engine-mini/pecd-tool) by Yukai Li
- [CueSharp](https://gitlab.com/modmyclassic/pc-engine-mini/CueSharp) by mikekov
- [mdns](https://github.com/mjansson/mdns) by mjansson
- [Avalonia](https://avaloniaui.net/) and [Lucide](https://lucide.dev) icons
- Sega's published kernel and U-Boot sources

Game data from [No-Intro](https://no-intro.org/), [ScreenScraper](https://www.screenscraper.fr/) and [TheGamesDB](https://thegamesdb.net/).

Special thanks to [ModMyClassic](https://gitlab.com/modmyclassic) (Project Lunar) and [TeamShinkansen](https://github.com/TeamShinkansen/Hakchi2-CE) (Hakchi2-CE).

### Note

Project Lunar gave the Mega Drive Mini its first real way to run your own games, but the team behind it dissolved and development stopped with a lot left open. Then a data loss took the payloads and the RetroArch build that Project Lunar needs to install, so a console can no longer be reinstalled from it. Unbound starts from that gap: it aims to fix what stayed broken, in one app that anyone can use without a command line.

The source code is not in this repository yet.

Unbound is free software under the [GNU General Public License v3.0 or later](LICENSE). The console kernel and U-Boot keep their own GPL-2.0 licence as separate components.

Unbound is an independent project. It is not affiliated with or endorsed by Sega. Sega, Mega Drive, Genesis and related names are trademarks of their owners.

### Donations

Consider donating if you like Unbound and want to support my work.

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/defkorns)
