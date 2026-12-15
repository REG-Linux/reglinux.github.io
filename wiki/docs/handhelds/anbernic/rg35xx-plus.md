---
title: Anbernic RG35XX Plus
description: REG Linux on Anbernic RG35XX Plus powered by Allwinner H700.
manufacturer: Anbernic
slug: anbernic/rg35xx-plus
generated: 2026-12-15 16:29:40
---

# Anbernic RG35XX Plus

!!! warning "Experimental in REG Linux 26.12"
    An image for this device is part of the REG Linux 26.12 release, as experimental. One image for every Anbernic H700 handheld; pick the device tree for your model, see [Anbernic H700 device trees](https://reglinux.org/wiki/handhelds/anbernic/h700-device-trees/).


## Hardware & Compatibility

<div data-reg-compat="anbernic-rg35xx-plus:specs"></div>
<script src="https://compat.reglinux.org/widget.js"></script>

## Install REG Linux

1. Download the image for this device, a `reglinux-<target>-<board>-<version>.img.gz`
   file, from the [download page](https://reglinux.org/download/). REG Linux is in
   pre-release: images are not published for every device yet.
2. Write the image to a microSD card with balenaEtcher or Raspberry Pi Imager, or from
   a Linux shell: check with `lsblk` which device is the card, then
   `gunzip -c reglinux-*.img.gz | sudo dd of=/dev/sdX bs=4M conv=fsync`.
   Writing the image erases the card.
3. Insert the card and power the device on. On the first boot REG Linux grows its data
   partition to the size of the card, then reboots once.

REG Linux runs from the card and leaves the device's internal storage alone.

## Files and settings

The card has two partitions:

| Partition | Format | Contents |
|---|---|---|
| `REGLINUX` | FAT | boot files and `system-boot.conf` |
| `SHARE` | ext4, mounted at `/userdata` | games in `/userdata/roms/<system>/`, BIOS files in `/userdata/bios/`, settings in `/userdata/system/system.conf` |

The `SHARE` partition is also reachable over the network through Samba when the
service is enabled.

## Notes

No device-specific notes yet.
