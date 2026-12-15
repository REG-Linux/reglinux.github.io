---
title: MagicX Zero 28
description: REG Linux on MagicX Zero 28 powered by Allwinner A133.
manufacturer: MagicX
slug: magicx/zero-28
generated: 2026-12-15 17:04:42
search:
  exclude: true
---

# MagicX Zero 28


## Hardware & Compatibility

<div data-reg-compat="magicx-zero-28:specs"></div>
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

- Put the microSD card in the **TF1** slot. The internal storage is not touched.
- Wi-Fi and Bluetooth (XR829): 2.4 GHz only, and downloads are slow (a few Mbit/s).
- Sleep is not supported yet: the power key turns the device off.
