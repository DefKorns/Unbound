# Contributing to Unbound

Unbound is in testing and its source code is not in this repository yet. For now, the most useful contribution is a clear report of what went wrong.

## Reporting a problem

Open an issue with:

- the console and its region (for example Mega Drive Mini, Europe);
- what you did, and what the app or the console showed;
- the text from **Copy details**, when the app offers it.

Read what you paste before you send it, and remove names, folder paths, network names and addresses that you do not want to publish.

## Never send or commit

- Firmware, ROMs, disc images, BIOS files, cover art or game texts, from Sega or anyone else.
- Console backups, eMMC or NAND images, or files extracted from them.
- Passwords, tokens, keys or Wi-Fi settings.
- Private messages or exports of community chats.

## Code, once it is here

- Unbound is GPL-3.0-or-later. Say where any copied code comes from and under which licence.
- Sign off every commit (`git commit -s`), as in the [Developer Certificate of Origin](https://developercertificate.org/).
- Test data must be made up, never taken from a console or a game.

## Build telemetry

The user interface library, Avalonia, sends anonymous data when the project is **built**: among other things a hashed project name, the Avalonia version, the operating system, the IDE and a machine identifier. The app you run sends none of it.

To opt out, set the environment variable `AVALONIA_TELEMETRY_OPTOUT=1` before building. Avalonia ignores it on a machine that holds a Community or trial licence.
