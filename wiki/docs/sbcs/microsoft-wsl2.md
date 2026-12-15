---
title: Microsoft
description: Microsoft pairs the Microsoft WSL2 (x86_64) SoC with the REG Linux stack for a polished retro console.
generated: 2026-12-15 16:53:29
search:
  exclude: true
---

# Microsoft

Microsoft pairs the Microsoft WSL2 (x86_64) SoC with the REG Linux stack for a polished retro console.


## Hardware & Compatibility

<div data-reg-compat="microsoft-wsl2:specs"></div>
<script src="https://compat.reglinux.org/widget.js"></script>

## Installation notes

1. Grab the image. Download the latest Microsoft build from the downloads page.

2. Flash to storage. Use balenaEtcher, Raspberry Pi Imager, or `dd` to write the image to an SD card or eMMC. Make sure to verify the checksum before booting.

3. First boot setup. Insert the media into your Microsoft, power on, and let REG Linux expand the filesystem. Pair controllers inside EmulationStation once prompted.

## Resources

- REG Linux download page: https://reglinux.org/download/microsoft-wsl2/
