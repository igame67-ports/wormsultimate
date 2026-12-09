# Worms Ultimate Mayhem — Android

[Русский](README.md) | **English** | [Español](README.es.md)

An Android port of Worms Ultimate Mayhem based on the Worms4NX project. Launch the game on your phone, customize the controls and get ready for worm battles.

## Features

- Launcher with game and settings access.
- Touch controls with a layout editor; a physical gamepad mode is implemented.
- Graphics, audio and language settings.
- Prepare and import game data from your own copy of the game.

The port is under development. The campaign, local matches, saves and behavior across devices still need full verification. Graphics issues and performance drops may occur.

## Quick start

1. Download the APK from [Releases](https://github.com/igame67-ports/wormsultimate/releases), install it and confirm installation in Android.
2. Prepare the game cache from your own Steam copy of Worms Ultimate Mayhem. You need a specially prepared ZIP containing the port data; a standard Steam folder or an arbitrary ZIP will not work. Copy it to your phone. Import requires about 1.5 GB of free space.
3. Open the launcher, tap **Play**, then **Select ZIP from phone** and choose the prepared file. Wait for the import to finish and return to the launcher.
4. Tap **Play**. Language, audio, graphics and controls can be adjusted in the launcher.

A 64-bit ARM Android phone is required. Game assets are obtained separately and are not included in this repository.

## Gamepad

The input code supports physical gamepad buttons and sticks. Connect an Android-compatible gamepad, open **Settings → Controls** in the launcher, select **Gamepad**, and tap **Save**.

Support is implemented, but individual controller models and all in-game buttons still need testing on Android. If your gamepad is not detected, try touch controls.

## Roadmap

- [x] Android launcher and game data import
- [x] Touch controls and layout settings
- [ ] Test the campaign, local matches and saves
- [ ] Improve map geometry, materials, lighting and effects
- [ ] Optimize performance on Android devices
- [ ] Improve stability and device compatibility
- [ ] Explore Vulkan after stabilizing the OpenGL ES version

Future updates and their order may change.

## Frequently asked questions

**Do I need the original game?** Yes. You need game data from your own Steam copy of Worms Ultimate Mayhem. The APK does not include the prepared game cache.

**Can I select the Steam folder or any ZIP?** No. The launcher requires a specially prepared ZIP containing the port data. Wait for the import to finish after selecting the file.

**Does it support a gamepad?** The input code supports buttons and sticks. Select Gamepad in the controls settings; compatibility with individual Android controllers still needs testing.

**Can I play online?** Stable network play is not yet claimed; mode and compatibility testing continues.

**The game fails to start or looks wrong. What should I do?** Check that the import completed, the device has enough space and the APK is up to date. If the issue remains, share the build version, device model, Android version and reproduction steps on [Telegram](https://t.me/shredder_port). Do not post game data or saves publicly.

## News and contact

Telegram: [Shredder Port](https://t.me/shredder_port)
