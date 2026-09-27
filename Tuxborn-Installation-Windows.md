![Tuxborn Banner](https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/Tuxborn_Banner.png)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

---
<div align="center">
<a href="https://discord.gg/xRrHRsb5e9">Discord</a> | <a href="https://github.com/Omni-guides/Tuxborn/blob/main/Changelog.md">Changelog</a> | <a href="https://loadorderlibrary.com/lists/tuxborn">Mod List & Load Order</a> | <a href="https://loadorderlibrary.com/lists/tuxborn-bfco">Mod List & Load Order (MCO)</a> | <a href="https://www.nexusmods.com/skyrimspecialedition/mods/114206">Nexus</a> | <a href="https://tuxborn.org/">Wiki</a> | <a href="https://github.com/Omni-guides/Tuxborn/blob/main/afterinstall.md">Post-install Info and FAQ</a>
</div>

## Install Tuxborn on Windows with Wabbajack

This guide covers installing Tuxborn on Windows using the standard Wabbajack application.

### Prerequisites

There are two versions of the list you can install, both versions can be found in the Gallery of Wabbajack/Jackify: 

* The Full Tuxborn package - this comes with every profile that Tuxborn offers. 
* A "Deck/Low only" package - A much smaller install size, this version only includes the mods required for the Deck profiles (e.g does not include the large textures mods that are not used for these profiles).

**There is no difference in terms of game content between the two.**

### Prerequisites

Before you begin, ensure you have:

- **Windows 10/11**
- **Skyrim Anniversary Edition** on Steam (other platforms and Family Sharing are not supported) installed and launched at least once (to download all Creation Club content)
- **Full Package ~450GB** of free disk space (includes both installation and downloads - downloads can be deleted after installation)
- **Low/Deck-only package ~340GB** of free disk space (includes both installation and downloads - downloads can be deleted after installation)
- **Nexus Mods account** (Premium strongly recommended for automated downloads)
- Install [Visual C++ x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) & [.Net Runtime v5desktop x64](https://dotnet.microsoft.com/download/dotnet/5.0/runtime) – these are required to run Wabbajack.

---

### Prepare Skyrim - Download Creation Club Content

Tuxborn requires all Creation Club content downloaded through the **in-game Creations menu**. This step must be completed before running Wabbajack.

1. Launch **Skyrim Special Edition** from Steam
2. If prompted to download Creation Club content on first launch, allow it to proceed
3. If no prompt is shown, from the main menu select **Creations**, then **"Download All"** to download any remaining content, waiting for each item to show as **Installed**
4. Exit Skyrim

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-creations-download.png" width="800">

*Screenshot: Skyrim Creations menu with Creation Club content installed*

**The Rare Curios version issue:** Bethesda distributes Rare Curios through Steam (uppercase filenames: `ccbgssse037-Curios.bsa`) and through the in-game Creations menu (lowercase: `ccbgssse037-curios.bsa`). Pretty much all Wabbajack modlists that require Creations content need the lowercase version. If you have uppercase files in your Skyrim `Data` folder, delete them and re-download from the Creations menu before proceeding.

---

### STEP 1 - Download and Install Wabbajack

#### 1.1 - Download Wabbajack

1. Visit [wabbajack.org](https://www.wabbajack.org/)
2. Download the latest Wabbajack.exe

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Windows/wj-website-download.png" width="800">

*Screenshot: Wabbajack.org homepage with download button highlighted*

#### 1.2 - Run Wabbajack for First Time

1. Extract or run Wabbajack.exe from your download location
2. On first launch, Wabbajack will download and install the latest version
3. Wait for the installation to complete

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-first-launch.png" width="800">

*Screenshot: Wabbajack downloading and installing on first launch*

---

### STEP 2 - Configure Wabbajack and Login to Nexus

#### 2.1 - Nexus Mods Login

1. Launch Wabbajack
2. Click the settings/gear icon in the bottom left

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-settings-button.png" width="800">

*Screenshot: Wabbajack main screen - settings button location*

3. Click "Login" to authenticate with Nexus Mods
4. Complete the login process

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-settings-login.png" width="800">

*Screenshot: Wabbajack settings menu showing Login button*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/nexus-wabbajack-oauth-login.png" width="800">

*Screenshot: Nexus Mods OAuth login page*

**Note:** Nexus Premium is strongly recommended for faster downloads and automated installation.

#### 2.2 - Create Installation Directories

Before installing Tuxborn, create directories for the installation and downloads:

1. Create a directory for Tuxborn installation (e.g., `C:\Games\Tuxborn`)
2. Create a separate directory for downloads (e.g., `C:\Games\Downloads\Tuxborn`)

**Recommended Paths:**
```
Installation: C:\Games\Tuxborn
Downloads: C:\Games\Downloads\Tuxborn
```

**Important:** Wabbajack recommends installing to a directory near the root of your drive (like `C:\Wabbajack` for the application itself, or `C:\Games\...` for modlists). **Do NOT** install to:
- Program Files or Program Files (x86)
- My Documents, Downloads, Desktop
- OneDrive, Videos, Pictures
- The root level of any drive (e.g., `C:\Wabbajack.exe` directly)

These Windows OS-managed folders have protection restrictions that interfere with Wabbajack's operation. Keeping installation and download directories separate is recommended and allows you to delete the downloads folder after installation to free up space.

---

### STEP 3 - Install Tuxborn

#### 3.1 - Select Tuxborn from Gallery

1. In Wabbajack, navigate to the Modlist Gallery
2. **Important:** Tick the **"Non-Featured"** checkbox to see Tuxborn in the gallery
3. Search for "Tuxborn" or browse to find it
4. Click on Tuxborn to view details, then click **"Download and Install"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-gallery-tuxborn-windows.png" width="800">

*Screenshot: Wabbajack Modlist Gallery with Non-Featured checkbox ticked, showing Tuxborn*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-gallery-tuxborn-details.png" width="800">

*Screenshot: Tuxborn details card with Download and Install button*

#### 3.2 - Configure Installation Paths

1. Set the **Installation Directory** to your Tuxborn folder (e.g., `C:\Games\Tuxborn`)
2. Set the **Downloads Directory** to your downloads folder (e.g., `C:\Games\Downloads\Tuxborn`)

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Windows/wj-paths-windows.png" width="800">

*Screenshot: Wabbajack installation screen with paths configured*

#### 3.3 - Start Installation

1. Review your paths to ensure they are correct
2. Click the "Install" button to begin
3. Wabbajack will begin downloading and installing all required mods (Non-Premium users must select Slow Download)

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-install-progress.png" width="800">

*Screenshot: Wabbajack installation in progress showing download/install status*

**Installation Time:** Installation time varies significantly depending on your hardware - on a fast desktop it may complete in under an hour, while slower systems may take several hours. Download time is separate and depends on your internet connection and whether you have Nexus Premium.

**What Happens During Installation:**
- Mods are downloaded from Nexus Mods
- Archives are extracted
- Files are organised and installed
- Textures are converted (if needed)
- BSAs are built
- Configuration files are set up

#### 3.4 - Handle Errors and Retries

If you encounter errors during installation:

- **Failed Downloads**: If a download fails, try restarting the installation. Wabbajack will resume from where it left off. If a specific mod continues to fail, you can manually download the mod archive from Nexus Mods and place it in your downloads directory, then restart the installation.
- **7z.exe Errors**: These are common and usually resolve with retries. Restart the installation if needed.
- **Crashes**: Restart Wabbajack and it will resume from where it left off
- **Incomplete Installations**: If the installation fails to complete, first try restarting the installation. If it still fails, delete the **installation directory only** (NOT the downloads directory) and start the installation again. The downloads will be reused, saving time.
- **Curios Mod Issue**: If you encounter errors related to `ccbgssse037-curios`, you have the wrong version of Rare Curios. See the **Prepare Skyrim** section above for how to resolve this.

---

### STEP 4 - Launch and Play

#### 4.1 - Launch Mod Organizer 2

Once installation completes:

1. Navigate to your Tuxborn installation directory
2. Launch `ModOrganizer.exe`
3. Mod Organizer 2 will open with Tuxborn configured

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-main-window-tuxborn.png" width="800">

*Screenshot: Mod Organizer 2 showing Tuxborn installation*

#### 4.2 - Select Profile

Tuxborn includes multiple profiles optimised for different hardware:

- **Tuxborn - Low-Deck:** 40FPS experience on Steam Deck
- **Tuxborn - Medium-Handheld:** Additional visual quality, higher RAM/VRAM usage. Works on Deck but may have performance dips
- **Tuxborn - High-Desktop:** Expanded Community Shaders suite, higher INI settings for more powerful PCs
- **Tuxborn MCO - Low-Deck:** 40FPS experience on Steam Deck, includes MCO Combat Animation Framework
- **Tuxborn MCO - Medium-Handheld:** Additional visual quality, higher RAM/VRAM usage. Works on Deck but may have performance dips, includes MCO Combat Animation Framework
- **Tuxborn MCO - High-Desktop:** Expanded Community Shaders suite, higher INI settings, includes MCO Combat Animation Framework

Select your desired profile from the dropdown in the top-left of Mod Organizer 2.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-profile-dropdown.png" width="800">

*Screenshot: Profile selection dropdown in Mod Organizer 2*

#### 4.3 - Launch Skyrim

1. Ensure your desired profile is selected
2. Click the "Run" button in Mod Organizer 2
3. Skyrim will launch with Tuxborn loaded

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-run-button.png" width="800">

*Screenshot: Mod Organizer 2 with Run button ready*

> [!WARNING]
> **UNDER NO CIRCUMSTANCES CLICK THE "UNLOCK" BUTTON.**
> Shortly after clicking Run, an Unlock button will appear in Mod Organizer 2. Clicking it will break your modlist installation. Do not click it.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Windows/mo2-unlock-button-warning.png" width="800">

*Screenshot: The Unlock button in Mod Organizer 2 - do NOT click this*

#### 4.4 - First Launch Expectations

**Initial Launch Notes:**

- **Shader Compilation**: The game will compile shaders on first launch (one-off process that takes time)

#### 4.5 - The Main Menu

Once loading completes, the Tuxborn main menu will appear. If you see this, the installation was successful and you are ready to play.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-main-menu-tuxborn.png" width="800">

*Screenshot: Tuxborn main menu - a successful launch*

---

### STEP 5 - Post-Installation (Optional)

#### 5.1 - Clean Up Downloads

**IMPORTANT:** Only delete the downloads directory **IF TUXBORN WORKS CORRECTLY**. Test the game thoroughly - launch it, create a character, play for a bit - before deleting anything.

After confirming Tuxborn works correctly, you can delete the downloads directory to free up space:

```
C:\Games\Downloads\Tuxborn
```

**Warning:** Once deleted, you may need to re-download if you need to reinstall. Only delete after you're certain everything is working properly.

#### 5.2 - Adjust Settings (If Needed)

If you need to change resolution or frame rate limits, these settings are located in `skyrimprefs.ini`.

---

### Windows Handhelds - Additional Information

To start you need to open your vendor software (e.g. armoury crate, legion space or msi center) and make sure you have it set to the native resolution, this to prevent any issues with wabbajack. After this you will need to exit Full screen experience and go into full windows, to do this hold down the key you use to open the xbox overlay. The click on the windows desktop option at the bottom of the bottom of the multitask bar.

Follow the rest of the [Windows Install Guide](https://github.com/Omni-guides/Tuxborn/wiki/Tuxborn-Installation-Windows/_edit#install-tuxborn-on-windows-with-wabbajack) as normal.

Now that you have the list installed we need a shortcut for it that you can use from within the Full screen experience, this can be done one of two ways. You can either add on to the XBOX app or to Steam.

XBOX: Open the XBOX app and go to the library tab, on the right you will find a plus - click on that. Choose the browse option, go to your Tuxborn install and select the ModOrganizer.exe. If you want to add a custom icon you can do so, right click on Tuxborn shortcut in your xbox library and go down to edit. In the SteamIcons directory that is a part of your Tuxborn install you can find a icon for it called grid-square.

Steam: Open Steam on go to your library, in the bottom left the is a plus - click on that. Add a non-steam game -> choose the browse option, go to your Tuxborn install and select the ModOrganizer.exe. If you want to add a custom icon you can do so, right click on Tuxborn shortcut in your library and go down to properties. In the menu that opens go to customize, you can find images for it SteamIcons folder that is a part of your Tuxborn install.

If everything went well you should now have a completed install of Tuxborn, but before you start your play through you should go [here for some additional Post-Install details](https://github.com/Omni-guides/Tuxborn/blob/main/afterinstall.md).  Users of non-Deck handheld devices should go here for our [handheld performance guide](https://github.com/Omni-guides/Tuxborn/wiki/Other-PC-Handhelds).

---

### Troubleshooting

#### Common Issues

**Wabbajack won't start:**
- Ensure you have .NET runtime installed
- Check Windows Defender/antivirus isn't blocking it
- **Do not run as administrator** - this can cause issues

**Downloads failing:**
- Check your internet connection
- Verify Nexus Mods login is still active (or perhaps log out/in)

**Installation errors:**
- Ensure you have enough disk space
- Check that paths don't contain special characters
- Ensure installation paths are outside Program Files and My Documents

**Mod Organizer 2 won't launch:**
- Ensure all files were installed correctly
- Check Windows Defender isn't blocking it
- **Do not run as administrator** - this can cause issues

#### Getting Help

- **Tuxborn Discord**: [Join for support](https://discord.gg/xRrHRsb5e9)
- **Wabbajack Discord**: [Wabbajack Support](https://discord.gg/wabbajack)
- **Nexus Mods**: [Tuxborn Mod Page](https://www.nexusmods.com/skyrimspecialedition/mods/114206)

---

### Additional Notes

#### System Requirements

*System requirements vary significantly depending on which Tuxborn profile you choose. This section will be updated with specific requirements for each profile.*

#### Performance Tips

- Install on an SSD for faster load times
- Close unnecessary applications during installation
- Use Nexus Premium for faster, more reliable downloads
- Ensure Windows is up to date

---

