---
title: Anbernic H700 — choose the device tree
description: One REG Linux image serves every Anbernic H700 handheld; pick the device tree for your model.
---

# Anbernic H700: choose the device tree

REG Linux publishes **one image for every Anbernic H700 handheld**
(`h700-anbernic-h700` on the [download page](https://reglinux.org/download/)).
The models differ in screen, buttons and sticks, so the image carries one device
tree (`.dtb` file) per model, and you tell it which one to use.

Out of the box the image starts with the **RG35XX Plus** device tree. On any other
model, change it before the first boot.

## Change the device tree

1. Write the image to the microSD card (see [Install](../../installation.md)).
2. Put the card back in your computer and open the `REGLINUX` partition (FAT,
   readable on Windows, macOS and Linux).
3. Open `extlinux/extlinux.conf` with a plain-text editor.
4. Find the line that starts with `FDT` :

        FDT /boot/sun50i-h700-anbernic-rg35xx-plus.dtb

    and replace the file name with the one for your model from the table below.
    The file must exist in the `boot` folder of the same partition.
5. Save the file, eject the card, put it in the handheld and power it on.

REG Linux updates keep your choice: when an update brings a new `extlinux.conf`, the
`FDT` line you set is carried over as long as the update still ships that file.

## Device tree per model

| Model | Device tree file |
|---|---|
| RG28XX | `sun50i-h700-anbernic-rg28xx.dtb` |
| RG34XX | `sun50i-h700-anbernic-rg34xx.dtb` |
| RG34XX SP | `sun50i-h700-anbernic-rg34xx-sp.dtb` |
| RG35XX 2024 | `sun50i-h700-anbernic-rg35xx-2024.dtb` |
| RG35XX 2024, newer panel | `sun50i-h700-anbernic-rg35xx-2024-rev6-panel.dtb` |
| RG35XX H | `sun50i-h700-anbernic-rg35xx-h.dtb` |
| RG35XX H, newer panel | `sun50i-h700-anbernic-rg35xx-h-rev6-panel.dtb` |
| RG35XX Plus (default) | `sun50i-h700-anbernic-rg35xx-plus.dtb` |
| RG35XX Plus, newer panel | `sun50i-h700-anbernic-rg35xx-plus-rev6-panel.dtb` |
| RG35XX Pro | `sun50i-h700-anbernic-rg35xx-pro.dtb` |
| RG35XX SP | `sun50i-h700-anbernic-rg35xx-sp.dtb` |
| RG35XX SP, newer panel | `sun50i-h700-anbernic-rg35xx-sp-v2-panel.dtb` |
| RG40XX H | `sun50i-h700-anbernic-rg40xx-h.dtb` |
| RG40XX V | `sun50i-h700-anbernic-rg40xx-v.dtb` |
| RG CubeXX | `sun50i-h700-anbernic-rgcubexx.dtb` |

Some units of the RG35XX 2024, H, Plus and SP were made with a different screen
panel. If the screen stays black or the picture is wrong with the normal file, try
the "newer panel" file for your model.

## Known limits in 26.12

- Support for the H700 family is **experimental** in REG Linux 26.12.
- Units built with **DDR3 memory** do not start REG Linux 26.12: the bootloader in
  the image supports LPDDR4 memory only.
