# Installation
 
## Requirements
 
| Requirement | Version |
|---|---|
| Minecraft | 1.21.x |
| Fabric Loader | ≥ 0.18.1 |
| Fabric API | Any |
| Java | ≥ 21 |
 
## Steps
 
1. **Install Fabric Loader** for Minecraft 1.21 from [fabricmc.net](https://fabricmc.net/use/installer/).
 
2. **Download Fabric API** from [Modrinth](https://modrinth.com/mod/fabric-api) or [CurseForge](https://www.curseforge.com/minecraft/mc-mods/fabric-api). This is a required dependency.
 
3. **Download Fire's Reflamed** from the [Modrinth page](https://modrinth.com/user/Fire_Brantley). Make sure you get the version matching your Minecraft version (e.g. `FiresReflamed-fabric-mc1_21-1_2_2.jar`).
 
4. **Place both `.jar` files** into your Minecraft `mods` folder:
   - Windows: `%AppData%\.minecraft\mods`
   - macOS: `~/Library/Application Support/minecraft/mods`
   - Linux: `~/.minecraft/mods`
 
5. **Launch Minecraft** using the Fabric profile in the Minecraft Launcher.
 
## Verifying Installation
 
Once in-game, open your inventory and look for the **"Fire's Reflamed"** item group/tab in the creative menu. If it appears, the mod is working correctly.
 
## Troubleshooting
 
**Game crashes on launch**
- Double-check that Fabric API is installed and is the right version.
- Ensure you are using Java 21 or higher.
- Check the crash log at `.minecraft/crash-reports/` for more details.
 
**Items not appearing**
- Make sure you are on Minecraft 1.21.x (not 1.20 or 1.21.1+).
- Confirm both the mod and Fabric API `.jar` files are in the `mods` folder, not in a subfolder.
 
**Need more help?**
Open an issue on the [GitHub issue tracker](https://github.com/FireBrantley/Fabric-Fires-Reflamed-1.21.X/issues).
 