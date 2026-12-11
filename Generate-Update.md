With the launcher you can fully update the game with console connected to the internet. Here is how you can generate an update.

***

### Creating Update Patches

Use the [PatchGenerator](https://github.com/iGlitch/BrawlModLauncher/releases/) tool (Windows) to create update patches. It uses xdelta3 compression to generate small patch files.

**Automated Build Script:**

The included run.bat script automates the entire update creation process.

**Run run.bat** - it will:
- Prompt for build abbreviation (e.g. pm, te, xp)
- Prompt for old build file path (e.g. apps Project+ private)
- Prompt for old version (e.g. 1.0)
- Prompt for new build file path (e.g. apps Project+ private)
- Prompt for new version (e.g. 1.1)
- Prompt for url (e.g. https://projectplusgame.com/launcher/)
- Execute Patcher.exe to generate xdelta3 patches
- Create a 7z archive: `{abbr}update-{old}-{new}.7z`
- Calculate file size and MD5 checksum
- Generate `update.xml` with all values filled in
- Open update.xml in notepad for review

**Requirements:**
- 7-Zip must be installed (script will prompt to download if missing)
- Windows OS

**Manual Usage:**
If you prefer manual control, run `Patcher.exe paths.txt` directly, then manually create the 7z archive and update.xml.

### Update XML Structure

The script generates `update.xml` automatically. Here's the structure:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<root>
    <game>
        <update updateVersion="1.1" length="9876543" md5="0123456789abcdef0123456789abcdef">
            <baseVersionsSupported>
                <baseVersion>1.0</baseVersion>
            </baseVersionsSupported>
            <url>https://yourserver.com/pmupdate-1.0-1.1.7z</url>
			<updateNews>Your Mod version 1.1 is available! Update today!</updateNews>
        </update>
	</game>
    <launcher>
        <update updateVersion="1.1" length="1234567" md5="abcdef1234567890abcdef1234567890">
            <baseVersionsSupported>
                <baseVersion>1.0</baseVersion>
            </baseVersionsSupported>
            <url>https://yourserver.com/launcher-1.1.7z</url>
        </update>
    </launcher>
	<news>You are up to date. No news at this time</news>
</root>
```
- **updateNews**: Scrolling ticker for update message only
- **news**: Scrolling ticker when you are up to date
- **updateVersion**: Target version
- **length**: File size in bytes (auto-calculated by script)
- **md5**: 32-character MD5 hash (auto-calculated by script)
- **baseVersion**: Version this update applies from (use `*` for any)
- **url**: Download link

### Offline Updates

For offline distribution, place `.7z` files in `yourmod/launcher/updates/`:
- Launcher: `launcher-{version}.7z`
- Game: `{abbr}update-{old}-{new}.7z`

These are checked before online updates.