---
title: Retroid Pocket Flip 2
description: REG Linux on Retroid Pocket Flip 2 powered by Qualcomm SD865 (SM8250).
manufacturer: Retroid
slug: retroid/pocket-flip2
generated: 2026-12-16 01:02:37
---

# Retroid Pocket Flip 2

!!! warning "Experimental in REG Linux 26.12"
    An image for this device is part of the REG Linux 26.12 release, as experimental. It has not been tested on this release yet.


## Hardware & Compatibility

<div data-reg-compat="retroid-pocket-flip2:specs"></div>
<script src="https://compat.reglinux.org/widget.js"></script>

## Install REG Linux

!!! note
    This device has a Qualcomm SoC. Its stock bootloader cannot start REG Linux from the card: REG Linux starts through OpenABL, a replacement bootloader, which has to be installed first. See [Install: Qualcomm devices](https://reglinux.org/wiki/installation/#qualcomm-devices).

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
