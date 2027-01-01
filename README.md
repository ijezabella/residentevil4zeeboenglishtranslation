# Resident Evil 4 – Zeebo English Translation

<p align="center">
  <img src="zeebo.png" width="100%">
</p>

An unofficial English translation patch for the Zeebo version of Resident Evil 4.

This project adapts the existing English translation by **KiddRwxSsj** for the Zeebo version of the game.

The translation has been tested and confirmed working using the ZeebX emulator.

## Features

- English translation of the majority of in-game text.
- Translated menus and dialogue where supported.
- Small patch files that modify the original game archives.

Some text may remain in Portuguese, particularly text embedded directly into graphics and textures.

## Installation

### Requirements

- Original Resident Evil 4 Zeebo game files.
- ZeebX emulator or similar (may work other ways, it is untested on anything other than ZeebX though)
- xdelta3 patching utility.

### Instructions

1. Back up your original `common.h2z` and `3d_base.h2z` files.
2. Download the two `.xdelta` files from the `patches` folder.
3. Download xdelta3.
4. Place the patch files, `xdelta3.exe`, and your original game archives in the same folder.
5. Open PowerShell in that folder.
6. Run these commands:

```powershell
.\YOUR_XDELTA3_EXE_FILENAME.exe -d -s common.h2z common.h2z.xdelta common_english.h2z

.\YOUR_XDELTA3_EXE_FILENAME.exe -d -s 3d_base.h2z 3d_base.h2z.xdelta 3d_base_english.h2z
```

7. Rename the generated English archives to their original filenames:
   - `common_english.h2z` → `common.h2z`
   - `3d_base_english.h2z` → `3d_base.h2z`
8. Replace the original archives in your game folder with the translated versions.
9. Launch the game in ZeebX.

**Important:** These patches require the exact original archive versions used to create them.

## Screenshots

### 01
![Screenshot 01](01.png)

### 02
![Screenshot 02](02.png)

### 03
![Screenshot 03](03.png)

### 04
![Screenshot 04](04.png)

## Credits

- Original translation project: [KiddRwxSsj – biohazard4ze-3ds](https://github.com/KiddRwxSsj/biohazard4ze-3ds)
- Zeebo adaptation, patch creation and testing: [Your GitHub username]

Permission to distribute the adapted translation was obtained from the original project designer.

## Disclaimer

This is an unofficial fan-made translation. It is not affiliated with or endorsed by Capcom or Zeebo.

You must provide your own original game files. No original game files are included in this project.
