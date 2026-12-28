<p align="center">
  <img src="docs/images/logo.png" width="96" alt="">
</p>

<h1 align="center">SoundShift</h1>

<p align="center">Switch FiveM sound packs in one click, and always get your original sounds back.</p>

![SoundShift showing the pack in use and a library of five sample packs](docs/images/library.png)

Changing gun sounds usually means copying files into your game folder by hand, and hoping you kept the originals. SoundShift keeps your packs in one library and does the swapping for you. It's a Windows app, it works offline, and it doesn't need an account.

## Download

Get SoundShift from the [latest release](https://github.com/PxalFPS/SoundShift/releases/latest). It needs 64-bit Windows 10 or 11.

- **SoundShift-Setup** installs it with shortcuts and opens `.soundshift` files.
- **SoundShift-Portable** runs without installing. It keeps its library and backups in a `SoundShift Data` folder next to it, so keep the two together.

The app isn't code-signed, so Windows may show *Windows protected your PC*. Choose **More info**, then **Run anyway**.

## Use it

1. **Add a pack.** Drop in a `.zip`, `.rar`, `.7z`, `.rpf` or folder. SoundShift keeps its own copy, so you can delete the download.
2. **Preview it.** Listen to the pack's audio or watch its video, if it has one.
3. **Press Use this pack.** Close GTA V and FiveM first. SoundShift won't change files while they're running.

To go back, press **Restore original sounds**.

<p align="center">
  <img src="docs/images/preview.png" width="560" alt="The preview player, with a gunshot waveform and volume control">
</p>

## How it protects your game

- **Originals are backed up first.** Packs never overwrite those backups.
- **Every file is checked.** SoundShift compares hashes before and after it installs a pack.
- **It's all or nothing.** If something fails or you cancel, the whole change is undone.
- **It survives a crash.** Each step is written down before it happens. If your PC shuts down halfway, SoundShift undoes the unfinished change next time it starts.
- **Packs don't mix.** The last pack's files are taken out before the new ones go in.
- **It notices outside changes.** If another tool changes the installed files, SoundShift tells you and offers a repair.
- **Pack files are treated with care.** Unsafe paths and oversized archives are blocked, and programs or scripts inside a pack are never run.

If your sounds ever break, **Settings → Emergency recovery** puts back every original SoundShift has saved.

## Where files go

SoundShift works out where a pack belongs from its folders:

| In the pack | Installed to |
| --- | --- |
| `mods/` | `FiveM.app\mods` |
| `citizen/` | `FiveM.app\citizen` |
| `x64/` or `update/` | Your GTA V folder |
| `RESIDENT.rpf` or `WEAPONS_PLAYER.rpf` on its own | `x64\audio\sfx` in your GTA V folder |
| Any other `.rpf` on its own | `FiveM.app\mods` |

Your library and backups are in `%APPDATA%\SoundShift`. Uninstalling leaves them there, so your originals stay safe.

## About the sounds

SoundShift doesn't come with any sound packs. Packs belong to the people who made them, so check their terms before you share one. The packs in the screenshots are made-up samples.

## Licence

Copyright © 2026 PxalFPS. All rights reserved. SoundShift is free to download and use. Please don't change it or share it elsewhere without permission; link to this page instead. The open-source parts it's built with keep their own licences.

SoundShift is a fan-made tool. It isn't affiliated with Rockstar Games, Take-Two or FiveM.
