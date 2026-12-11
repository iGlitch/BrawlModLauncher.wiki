# Brawl Mod Launcher

**Brawl Mod Launcher** is a Wii homebrew application designed to patch and launch Super Smash Bros. Brawl mods. It provides a user-friendly interface for managing mods, applying patches, and launching modified versions of Brawl from SD or USB storage.

# Features
- **Auto Boot**: Automatically boot from USB or disc, with settings to force load from either source
- **USB Loader GX Integration**: NTSC support on all region Wiis
- **Updates**: Working update system to download and install the latest app/mod versions
- **Addon System**: Fully functional addon management for extending functionality
- **Settings**: Comprehensive settings editor including video options, deflicker filter for improved visuals, and forced video modes
- **Customization**: Easy customization with external images, build names, selection colors, URLs, and autoboot options
- **NAND Emulation**: Full support for NAND emulation
- **Wiimfi**: Wiimfi patching enabled by default for online play for **mods that support it**
- **480p Fix**: 480p pixel fix applied by default for better video quality
- **Debug Support**: Debug logging to file for troubleshooting and support
- **PAL/NTSC Support**: Full PAL and NTSC video mode support
- **Dual Launch**: Support for launching from Homebrew Channel or SmashStack exploit

## Architecture

The project is split into four components:

### [Launcher](https://github.com/iGlitch/BrawlModLauncher)
Handles UI, networking, addons, settings, patch preparation, etc

### [Loader](https://github.com/Kirbeast/BrawlModLoader)
A separate executable that handles, loading, patching, IOS, video, nand, etc

### Custom SmashStack exploit
Custom path to `priavate/wii/app/RSBE/hackless.elf`to remove duplicate `boot.elf` from sd root

### Custom FIX94 v14 forwarder
`priavate/wii/app/RSBE/hackless.elf` and `apps/yourmod/boot.dol`
both executables reference txt file name in `priavate/wii/app/RSBE/` for `apps/yourmod/boot.elf` file path. Priiloader uses the `boot.dol` for autoboot. Loading straight to the launcher on boot.
Homebrew Channel loads elf before dol. Priiloader loads dol before elf. I use that difference as a clean solution for a hidden built in Priiloader forwarder that doesn't require reinstall with every launcher update.

## Building

```bash
# Using Docker
docker build -o . .
```
