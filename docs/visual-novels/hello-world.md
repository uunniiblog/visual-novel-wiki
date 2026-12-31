---
title: "Hello;World"
---

<script setup>
import DownloadButton from '@components/DownloadButton.vue'
</script>

# Hello;World (Nitroplus)

## Installation

### Linux

The game has some bugs under Wine and Proton
 - Crash when a movie plays to the end (skipping them is fine).
 - Text and animations are laggy.
 - Wayland mode right click menu doesn't work.

Fixes:

### 1. Movie crash: patch `hw.exe` (5 bytes)
```sh
cd /path/to/HelloWorld
cp hw.exe hw.exe.orig
printf '\x6a\x00\x90\x90\x90' | dd of=hw.exe bs=1 seek=$((0x6bb44)) conv=notrunc
```
Make sure to update the game to version 1.15 before patching.

### 2 + 3. Laggy text and Wayland menu: launcher + hook DLL

1. Copy both files `hwflush.exe` `menufix.dll` from the zip into the game folder, next to `hw.exe`.
2. Run the game with hwflush.exe instead of hw.exe. use LANG=ja_JP.UTF-8

<DownloadButton filePath="dlls/hwflush HelloWorld Fix.zip" />

> [!info] Information
> Tested with Proton-ge 11-12.

> [!warning] Warning
> The game uses a multi disc installer, so you may need to install it in Windows or use [CDEmu](/linux/cdemu). This guide assumes the game is already installed.


Check the Readme inside the zip for the technical details and source code of the fixes.

## Links

- [VNDB](https://vndb.org/v431)
