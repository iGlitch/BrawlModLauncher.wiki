The launcher includes a comprehensive settings menu. Here's a breakdown of all available options:

***

### Load Method
Controls how the mod is loaded: 
- **Auto** - Automatically load with USB device or disc. USB first, disc second.
- **Disc** - Load with disc
- **USB** - Load with USB device

### Auto Boot
Controls startup behavior:
- **OFF** - Show launcher menu on startup
- **ON** - Skip launcher menu on startup (hold A during boot to access menu)

### Video Mode
Controls the video output format:
- **Auto (Disc Default)** - Use Wii system video setting with auto-region patch
- **Force PAL 480i** - Force PAL 60Hz interlaced
- **Force NTSC 480i** - Force NTSC interlaced
- **Force PAL 480p** - Force PAL progressive scan (requires component cables)
- **Force NTSC 480p** - Force NTSC progressive scan (requires component cables)

### [Deflicker Filter](https://youtu.be/tzJth1XFCBU?si=cq7JmjyoPqlMx2QV)
Control Wii flickering filter:
- **Auto** - Uses the game's default deflicker setting without any modification
- **OFF (Safe)** - No filtering (for progressive scan displays)
- **OFF (Extended)** - No filtering (may cause issues on some displays)
- **ON (Low)** - Slight flickering reduction
- **ON (Medium)** - Balanced flickering reduction
- **ON (High)** - Maximum flickering reduction for interlaced

### Aspect Ratio
Controls the screen shape:
- **Force 4:3** - Standard fullscreen
- **Force 16:9** - Widescreen
- **System** - Use Wii system setting

### Game Language
Sets the in-game language:
- **System** - Use Wii system setting
- **English, German, French, Spanish, Italian, Japanese, Korean**
If a region doesn't support the selected language, it will use the region's default language. 
Brawl region language support: RSBE (NTSC-U): English, Spanish, French
RSBP (PAL): English, German, French, Spanish, Italian
RSBJ (NTSC-J): Japanese
RSBK (NTSC-K): Korean

### Loader IOS
The IOS slot used for game loading (248, 249, 250, or 251). Default is 249. Required for USB loading.

### USB Port
Which USB port to use:
- **USB Port 0** - Bottom port
- **USB Port 1** - Top port
- **Both Ports** - Search both ports

### Multiple Partitions
- **OFF** - Only use the first partition
- **ON** - Search multiple partitions for games

### EmuNAND Save Mode
Controls NAND emulation for save files:
- **OFF** - Use real Wii NAND
- **Partial** - Emulate save files only (USB loading only)
- **Full** - Complete NAND redirect (USB loading only)

### EmuNAND Save Path
Storage location for emulated NAND:
- **SD** - sd:/nands/01/
- **USB** - usb:/nands/01/

### Debug
- **OFF** - No debug logging
- **ON** - Write debug information to sd:/debug.txt