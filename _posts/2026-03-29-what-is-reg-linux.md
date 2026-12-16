---
layout: post
title: "REG Linux: A Retrogaming OS for Handhelds, SBCs and TV Boxes"
date: 2026-03-29
author: REG Linux Team
description: "REG Linux is a free retrogaming OS, built on open source, for handhelds, SBCs, and TV boxes. Buildroot-based, immutable, with RISC-V support and a live compatibility matrix."
tags: [retrogaming, introduction, open-source]
---

REG Linux is a free operating system, built on open-source components, made for one thing: playing retro games on real hardware. Flash it to an SD card, boot, and you're in a game within seconds. No desktop, no package manager, no configuration — just emulators, your ROMs, and a controller.

## What it runs on

REG Linux {{ site.data.release_devices.release }} supports [{{ site.data.release_devices.devices | size }} devices](/download/). That covers everything from budget Anbernic handhelds to Retroid and AYN Android-class handhelds, Orange Pi boards, and TV boxes.

If you bought a budget retro handheld in the last two years — an RG35XX, a Miyoo A30, a Retroid Pocket — there's a good chance it's supported. Check the [full device catalog](/download/) or the per-device [compatibility matrix](https://compat.reglinux.org) to see exactly what works.

## How it works

REG Linux is built on [Buildroot](https://buildroot.org/), the same framework used by many embedded Linux systems. The root filesystem is immutable — read-only at runtime, so a bad shutdown or power loss won't corrupt your OS. User data (ROMs, saves, configs) lives on a separate partition.

On boot, you land in REG-Station, our own game-console-style frontend. Browse your library by system, pick a game, and play. Controllers are auto-configured. WiFi, Bluetooth, and HDMI are set up at first boot.

Under the hood, REG Linux ships [RetroArch](https://retroarch.com/) plus standalone emulators for systems that benefit from them: Dolphin for GameCube/Wii, PPSSPP for PSP, Flycast for Dreamcast, and dozens more. The [full emulator list](/play/) covers arcade, consoles, handhelds, home computers, and game engines.

## What makes it different

**Device breadth.** REG Linux adds support for new hardware fast — sometimes within days of a device hitting the market. Budget handhelds get first-class treatment, not just the flagship boards.

**RISC-V.** REG Linux also builds for RISC-V hardware, which few retrogaming systems do: StarFive JH7110, T-Head TH1520 and SpacemiT boards are in the works. They are not part of the 26.12 release yet. Read more in our [RISC-V post](/blog/2026/03/29/risc-v-retro-gaming/).

**Live compatibility matrix.** At [compat.reglinux.org](https://compat.reglinux.org), every device has a feature-by-feature status page: boot, WiFi, Bluetooth, display, GPU acceleration, suspend, audio, USB. Real test data from real hardware, not guesswork. Devices can even self-report their compatibility status automatically.

**Minimal and fast.** No systemd, no bloat. Boot times are measured in seconds on most devices. An 8 GB SD card is enough for the system; add a bigger one for your games.

## Getting started

1. Find your device on the [download page](/download/)
2. Download the image (`.img.gz`)
3. Flash to an SD card with [balenaEtcher](https://etcher.balena.io/) or `dd`
4. Insert, power on, play

That's it. No installer, no configuration wizard. If something goes wrong, reboot into rescue mode.

Need help? Join the [Discord](https://discord.gg/a9HH4ZpVqp), check the [wiki](https://reglinux.org/wiki/), or open an issue on [GitHub](https://github.com/REG-Linux/REG-Linux).

## Free to use, built on open source

REG Linux is community-built and free to use. Most of the system is open source, with its source code on [GitHub](https://github.com/REG-Linux/REG-Linux); some components are distributed in binary form only. See the [Legal](/legal/) page for details. Bug reports and device testing are welcome.

If you want to see how your device performs before flashing, start with the [compatibility matrix](https://compat.reglinux.org). If your device is listed and the features you care about work — grab the image and try it.
