# Armada Installer Decky

**English** | [简体中文](README.zh-CN.md)

This is the Decky plugin for [ArmadaOS Installer](https://github.com/mydanyi/ArmadaOS-Installer). Boot a supported ARM64 Android handheld from an Armada OS installer SD card and open **Armada Installer** in Decky. You can install the OS to internal storage or add a microSD (TF) card to your Steam game library. Neither operation requires a Steam sign-in or an existing game library.

**[Download the latest plugin ZIP](https://github.com/mydanyi/Armada-Installer-Decky/releases/latest)** · [Report a plugin issue](https://github.com/mydanyi/Armada-Installer-Decky/issues)

Choose `armada-installer-<version>.zip` on the release page, not GitHub's automatically generated `Source code (zip)`. This download is for the handheld. For PC-based installation, system backups or same-device restore, see the [Windows guide in the main project](https://github.com/mydanyi/ArmadaOS-Installer/blob/main/windows/docs/README.md) (Chinese). For OS images and supported handhelds, see [Armada OS](https://github.com/armada-os/armada).

## Install from SD to internal storage

1. Boot the installer SD card, connect the charger, then press **Detect disk** in **System installation**. The panel shows the target disk, partition layout, capacity and power source. Opening the panel or reviewing a plan does not write to disk.
2. Check what will be erased for the detected layout:

   | Detected layout | What you can choose | What gets erased |
   | --- | --- | --- |
   | Fresh (`fresh`) | Set the space to keep for Android and check what remains for Armada. The slider appears only when charger power is confirmed. | Android is factory-reset. **All Android user data is erased.** Copy photos, game saves and app data elsewhere first. |
   | Existing (`occupied`) | Reuse the partitions without resizing. | The Armada target partitions listed in the plan are erased. Android and its data are kept. |

3. Check the disk and sizes in the confirmation dialog. Cancel or press B to leave without starting. After confirmation, closing the panel does not stop the installation. On success, follow the prompt to shut down, remove the SD card and boot from internal storage. If installation fails, select the SD card in the boot menu and rerun the installer; **UNINSTALL CFW** is not a retry step.

## Add a TF card to the game library

1. **Allocate space on Android first.** Use [Smart TF Card Allocator](https://github.com/ArmadaOS-Freedom/smart-tf-allocator) ([APK download](https://github.com/ArmadaOS-Freedom/smart-tf-allocator/releases/latest)) to prepare Android storage and a Linux reserve partition. **Fresh allocation erases the whole card.** Back up any files you want to keep.
2. **Connect the library on the handheld.** Insert the card, open **TF card game library**, rescan and select it. If you confirm formatting, the plugin formats only the Linux reserve (`p1`) as ext4. Android partitions `p2` and `p3` and their data are preserved. Rescanning and reviewing do not write to the card.
3. **Reconnect without formatting.** A card that already holds an Armada game library is simply remounted. If the panel says **mounted, waiting for Steam**, retry the connection later; retrying never formats. An existing ext4 partition is not automatically reformatted either.

The panel has three tabs: system installation, TF card game library and settings. It follows the Steam/Decky language by default; use Settings to switch between English and Simplified Chinese.

## Development and license

From the repository root:

```sh
npm ci
npm test
npm run typecheck
npm run build
```

The [UI](src/) calls the [Python backend](py_modules/armada_installer/) for disk inspection, plan confirmation and job status. Rollup builds the plugin into `dist/`; the OS image's `decky-build` stage installs it alongside the other bundled plugins. See the [TF card handoff protocol](docs/tf-handoff.md) for how Android and Linux identify the same card.

The plugin source is licensed under [GPL-3.0-or-later](LICENSE). Armada OS and its bundled components have [their own licenses](https://github.com/armada-os/armada/blob/main/LICENSE.md). Thanks to **深圳市退格科技有限公司** for supporting plugin development, testing and maintenance.

[Afdian](https://afdian.com/a/meetmiku) · QQ fan group: 487945399 · QQ chat group: 477426414
