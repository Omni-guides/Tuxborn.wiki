![Tuxborn Banner](https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/Tuxborn_Banner.png)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

---
<div align="center">
<a href="https://discord.gg/xRrHRsb5e9">Discord</a> | <a href="https://github.com/Omni-guides/Tuxborn/blob/main/Changelog.md">Changelog</a> | <a href="https://loadorderlibrary.com/lists/tuxborn">Mod List & Load Order</a> | <a href="https://loadorderlibrary.com/lists/tuxborn-bfco">Mod List & Load Order (MCO)</a> | <a href="https://www.nexusmods.com/skyrimspecialedition/mods/114206">Nexus</a> | <a href="https://tuxborn.org/">Wiki</a> | <a href="https://github.com/Omni-guides/Tuxborn/blob/main/afterinstall.md">Post-install Info and FAQ</a>
</div>

## Install Tuxborn on Linux/Steam Deck with Jackify (Nexus Premium)

**This is the recommended method for Linux/Steam Deck users with Nexus Premium.** Jackify provides fully automated installation from start to finish, with native Linux performance and automatic Steam integration.

There are two versions of the list you can install, both versions can be found in the Gallery of Wabbajack/Jackify: 

* The Full Tuxborn package - this comes with every profile that Tuxborn offers. 
* A "Deck/Low only" package - A much smaller install size, this version only includes the mods required for the Deck profiles (e.g does not include the large textures mods that are not used for these profiles).

**There is no difference in terms of game content between the two.**

> [!NOTE]
> **Don't have Nexus Premium?** See the [Non-Premium guide](Tuxborn-Installation-Linux-Jackify-NonPremium)  -  Jackify supports non-premium accounts, with a manual download step for each mod file.

### Prerequisites

- **Linux system or Steam Deck** (SteamOS, Fedora, Arch, Ubuntu, etc.)
- **Nexus Premium subscription** (required for fully automated downloads)
- **Skyrim Special Edition** installed in Steam and launched at least once (to download all Creation Club content)
- **Full Package ~450GB** of free disk space (includes both installation and downloads - downloads can be deleted after installation)
- **Low/Deck-only package ~340GB** of free disk space (includes both installation and downloads - downloads can be deleted after installation)
- Downloads can be stored on a different drive/SDCard than Tuxborn is being installed to
- **Steam installed and configured**
- **Proton** available in Steam (version can be selected in Jackify settings. GE Proton 10-14 recommended)
- **Protontricks** installed - see [Installing Additional Tools](Installing-Additional-Tools#installing-protontricks)

---

### Steam Deck Only - Set VRAM to 4GB

> [!NOTE]
> **Steam Deck only.** Desktop Linux users can skip this section.

By default, the Steam Deck allocates a starting 1GB of VRAM to the GPU. Increasing this to 4GB improves performance and stability in graphically demanding modlists like Tuxborn. This setting is changed in the Steam Deck BIOS (UEFI) and takes about two minutes.

1. Power off your Steam Deck completely
2. Hold **Volume Up (+)** and press the **Power** button simultaneously  -  keep holding Volume Up until the UEFI loads
3. On the boot screen, click **"Setup Utility"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/steamdeck-bios-setup-utility.png" width="800">

*Screenshot: Steam Deck UEFI boot screen showing Setup Utility option*

4. Navigate to the **"Advanced"** tab
5. Scroll down to **"UMA Frame buffer Size"** and select it
6. Change the value to **"4G"**
7. Select **"Exit"** then **"Save Changes and Reset"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/steamdeck-bios-uma-4g.png" width="800">

*Screenshot: BIOS Advanced tab with UMA Frame buffer Size set to 4G*

> [!WARNING]
> This setting resets to default after Steam Deck firmware updates. If performance drops after a system update, repeat these steps.

---

### Prepare Skyrim - Download Creation Club Content

Tuxborn requires all Creation Club content downloaded through the **in-game Creations menu**  -  not the Steam-distributed version. This step must be completed before running Jackify.

1. Launch **Skyrim Special Edition** from Steam
2. If prompted to download Creation Club content on first launch, allow it to proceed
3. If no prompt is shown, from the main menu select **Creations**, then **"Download All"** to download any remaining content, waiting for each item to show as **Installed**
4. Exit Skyrim

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-creations-download.png" width="800">

*Screenshot: Skyrim Creations menu with Creation Club content installed*

**The Rare Curios version issue:** Bethesda distributes Rare Curios through Steam (uppercase filenames: `ccbgssse037-Curios.bsa`) and through the in-game Creations menu (lowercase: `ccbgssse037-curios.bsa`). Pretty much all Wabbajack modlists that require Creations content need the lowercase version. If you have uppercase files in your Skyrim `Data` folder, delete them and re-download from the Creations menu before proceeding.

---

### STEP 1 - Download and Set Up Jackify

#### 1.1 - Download Jackify

1. Visit the [Jackify Nexus Mods page](https://www.nexusmods.com/site/mods/1427)
2. Download the latest Jackify 7z archive from the Files tab

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/nexus-jackify-download-page.png" width="800">

*Screenshot: Nexus Mods page showing Jackify with download button highlighted*

#### 1.2 - Extract and Make Executable

1. Extract the Jackify.AppImage from the 7z archive
2. Open a terminal/Konsole window and make it executable:
   ```bash
   chmod +x Jackify.AppImage
   ```
3. Run Jackify:
   ```bash
   ./Jackify.AppImage
   ```

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/terminal-jackify-chmod-run.png" width="800">

*Screenshot: Terminal showing extraction, chmod, and execution of Jackify.AppImage*

**If you encounter permission issues**, ensure FUSE is installed on your system (most modern Linux distributions and SteamOS include it by default).

For more detailed installation instructions and troubleshooting, see the [Jackify Installation Guide](https://github.com/Omni-guides/Jackify/wiki) on GitHub.

---

### STEP 2 - Launch Jackify and Start Installation

#### 2.1 - Open Jackify and Navigate to Installation

1. Launch Jackify (GUI mode is recommended)

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-main-window.png" width="800">

*Screenshot: Jackify main window  -  the starting point for all operations*

2. From the main screen, click the **"+"** card
3. Click **"Install a New Modlist"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-menu-modlist-tasks.png" width="800">

*Screenshot: Jackify main menu showing Modlist Tasks option*


---

### STEP 3 - Configure Installation Settings

#### 3.1 - Select Game Type

1. In the installation screen, click **"Select Game Type"**
2. Choose **"Skyrim"** from the list

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-game-type-skyrim.png" width="800">

*Screenshot: Game type selection with Skyrim selected*

#### 3.2 - Select Tuxborn Modlist

1. Click the **"Select Modlist"** button to open the Gallery
2. The modlist browser will load available Skyrim modlists
3. Search for "Tuxborn" in the search box, or scroll to find it
4. Click on **Tuxborn** in the list to select it
5. Click the **"Install"** button to confirm your selection

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-modlist-browser-tuxborn.png" width="800">

*Screenshot: Jackify modlist gallery with Tuxborn visible*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-modlist-browser-tuxborn-card.png" width="800">

*Screenshot: Tuxborn modlist card with Install button*

#### 3.3 - Authorise with Nexus Mods

If you haven't already authorised Jackify with your Nexus Mods account:

1. Click the **"Authorise"** button in Jackify
2. This will open your browser to complete the OAuth authentication with Nexus Mods
3. Log in to your Nexus Mods account if prompted
4. Authorise Jackify to access your account
5. You will be redirected back to Jackify automatically

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-authorise-nexus.png" width="800">

*Screenshot: Jackify installation screen with Authorise button*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/nexus-jackify-oauth-login.png" width="800">

*Screenshot: Nexus Mods OAuth authorisation page*

**Note:** If you've already authorised Jackify with Nexus Mods in a previous session, you won't need to do this again.

**Don't have Nexus Premium?** See the [Non-Premium guide](Tuxborn-Installation-Linux-Jackify-NonPremium) instead.

#### 3.4 - Configure Installation and Download Directories

1. Click **"Browse"** next to **Installation Directory**
2. Navigate to or create your desired installation location
3. Click **"Browse"** next to **Download Directory**
4. Navigate to or create your desired download location

**Example Paths for Steam Deck:**
```
Installation: /home/deck/Games/Tuxborn
Downloads:    /home/deck/Games/Modlist_Downloads/Tuxborn
```

**Example Paths for Desktop Linux:**
```
Installation: /home/username/Games/Skyrim/Tuxborn
Downloads: /home/username/Games/WabbajackDownloads/Skyrim
```

**SD Card Users:** If installing to an SD card, first find your SD card's mount name by opening a terminal and running:
```bash
ls /run/media/deck/
```
This shows the name of any mounted SD cards (e.g., `MySdCard`). Your full path would then be `/run/media/deck/MySdCard/Games/Skyrim/Tuxborn`.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-install-directories.png" width="800">

*Screenshot: Installation screen with directories configured*

**Tips:**
- It is recommended to keep installation and download directories separate
- Installation directory should be on fast storage (NVMe/SSD) if possible
- Download directory can be on slower storage (HDD/SD card) and can be deleted after installation

#### 3.5 - Set Resolution

Select **1280x800** for Steam Deck handheld play. If you plan to play docked at a higher resolution, select your monitor's native resolution here, or change it later via MO2 (see [Additional Notes](#additional-notes)).

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-resolution-1280x800.png" width="800">

*Screenshot: Resolution dropdown with 1280x800 selected*

---

### STEP 4 - Start Installation

#### 4.1 - Review and Begin

1. Review all your settings:
   - Game Type: Skyrim
   - Modlist: Tuxborn
   - Installation Directory: (your chosen path)
   - Download Directory: (your chosen path)
   - Nexus Mods: (authorised)
   - Resolution: (your chosen resolution)

2. Click **"Start Installation"** to begin

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-install-ready.png" width="800">

*Screenshot: Complete installation configuration ready to start*

#### 4.2 - Installation Progress

Jackify will now automatically:

1. **Download the modlist file**
2. **Download all required mods** from Nexus Mods using your Premium account
3. **Extract and organise** all mod files
4. **Install and configure** the modlist
5. **Convert textures**
6. **Build BSAs**
7. **Restart Steam** (required for shortcut creation)
8. **Create Steam shortcut** with proper Proton configuration
9. **Configure launch options** and compatibility settings
10. **Set up artwork**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-install-progress.png" width="800">

*Screenshot: Installation in progress showing real-time status updates*

**Installation Time:** On a Steam Deck, the process can take several hours depending on your storage setup - SD card installs take significantly longer than internal storage. On a more powerful desktop or laptop it could be done considerably faster. Download time is separate and depends entirely on your internet connection speed.

**What to Expect:**
- Progress indicators show download speed and file counts
- The process is resumable - if interrupted, restart with the same directories and it will continue
- You can monitor progress in real-time
- Detailed logs are available if you enable "Show details"

#### 4.3 - Handle Any Issues

If you encounter issues during installation:

- **Failed Downloads**: Jackify will automatically retry. Nexus Premium significantly improves reliability.
- **Interruptions**: Simply restart Jackify and use the same directories - installation will resume
- **Errors**: Check the detailed logs by enabling "Show details" checkbox
- **Curios Mod Issue**: If you encounter errors related to `ccbgssse037-curios`, you have the wrong version of Rare Curios. See the **Prepare Skyrim** section above for how to resolve this.

---

### STEP 5 - Installation Complete

#### 5.1 - Success Message

Once installation completes, Jackify will display a success message with next steps.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-install-complete.png" width="800">

*Screenshot: Installation complete dialog with success message*

#### 5.2 - Launch from Steam

1. Open Steam
2. Find **"Tuxborn"** in your library (or the name you configured - the default is "Tuxborn")
3. Click **"Play"** to launch Mod Organizer 2

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/steam-library-tuxborn-premium.png" width="800">

*Screenshot: Steam library with Tuxborn shortcut ready to launch*

**Steam Deck users:** Once Jackify has finished and Steam has restarted, reboot your Steam Deck and return to Desktop Mode for the remaining steps.

**Note:** Jackify has automatically configured:
- Proton compatibility (using the version you selected in Jackify settings, or default)
- Proper launch options
- SD card mount paths (if applicable)
- Steam artwork (if available)

---

### STEP 6 - First Launch and Profile Selection

#### 6.1 - Launch Mod Organizer 2

1. Click Play in Steam
2. Mod Organizer 2 will launch automatically
3. Wait for MO2 to fully load

**Steam Deck users:** DO NOT use the touch screen to interact with MO2 in Desktop Mode. Hold the STEAM button and use the trackpad to control the mouse pointer.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-main-window-tuxborn.png" width="800">

*Screenshot: Mod Organizer 2 showing Tuxborn installation*

#### 6.2 - Select Profile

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

---

### STEP 7 - Launch Skyrim

#### 7.1 - Launch the Game

1. Ensure your desired profile is selected in Mod Organizer 2
2. Click the **"Run"** button
3. Skyrim will launch with Tuxborn loaded

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-run-button.png" width="800">

*Screenshot: Mod Organizer 2 with Run button ready*

> [!WARNING]
> **UNDER NO CIRCUMSTANCES CLICK THE "UNLOCK" BUTTON.**
> Shortly after clicking Run, an Unlock button will appear in Mod Organizer 2. Clicking it will break your modlist installation. Do not click it.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Windows/mo2-unlock-button-warning.png" width="800">

#### 7.2 - First Launch Expectations

**Initial Launch Notes:**

- **Long load times:** Via Proton, initial loading times can be longer than on Windows. On Steam Deck, launches can take 4-5 minutes. This is normal and sadly not just for the first launch. This is due to an efficiency issue with Proton.
- **Shader compilation:** The game compiles shaders on first launch. This is a one-off process that takes additional time.
- **Possible crashes:** You may experience 1-2 crashes during the first few launches. This is normal and should resolve after shader cache is built.
- **Unusual main menu colours:** The main menu background may show incorrect colours during initial shader building. This resolves once the game fully loads and stops happening after the first few launches.

#### 7.3 - The Main Menu

Once loading completes and any prompts are dismissed, the Tuxborn main menu will appear. If you see this, the installation was successful and you are ready to play.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-main-menu-tuxborn.png" width="800">

*Screenshot: Tuxborn main menu  -  a successful launch*

#### 7.4 - Character Creation

1. Start a new game and create your character
2. Before committing to your final look, test that you can type in the **"Name Character"** box
3. If you cannot type, restart the game once more and try again
4. If character naming appears to be working, you can continue with character creation
5. If typing still does not work after a restart, map the 'R' key to a back paddle temporarily 

**Note:** This difficulty with character naming is due to Bethesda's attempt to achieve "Verified" status on Steam Deck, which affects keyboard input during character creation.

#### 7.5 - Steam Deck - Switch to Game Mode

Once you have confirmed everything works in Desktop Mode, switch back to Game Mode and launch Tuxborn from the Steam library. Do not launch the vanilla Skyrim entry.

---

### STEP 8 - Post-Installation (Optional)

#### 8.1 - Clean Up Downloads

After confirming Tuxborn works correctly, you can delete the downloads directory to free up space:

```bash
rm -rf /home/deck/Games/Modlist_Downloads/Tuxborn
```

Only delete downloads after confirming everything works. You may need to re-download if you reinstall.

#### 8.2 - Adjust Resolution (If Needed)

If you need to change resolution or frame rate limits:

1. In Mod Organizer 2, find **"Tuxborn - Settings"** in the mod list
2. Double-click it to open
3. Go to the **INI Files** tab
4. Select `SSEDisplayTweaks.ini`
5. Find the `Resolution` line and ensure it does **NOT** have a `#` comment symbol at the start
6. Edit the `Resolution` and `FramerateLimit` values as needed
7. Save and close

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-ini-editor-ssedisplaytweaks.png" width="800">

*Screenshot: INI editor with resolution and framerate settings*

#### 8.3 - Launch Straight into the Game (moshortcut)

Once you are 100% happy that everything is working as intended and you have no changes to make in MO2, you can use a Steam Launch Option to launch straight into the game, skipping having to first load MO2, and then clicking Play in MO2. This doesn't speed up the loading process any, just avoids having to click play yourself. The simplest way is by using the "Add MO2 Skip" option in Jackify.

1. Open Jackify, and click on the Tuxborn card to bring up its Properties
2. Click the "Add MO2 Skip" button. This will add the launch option, and restart Steam for you:

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-add-mo2-skip.png" width="800">

*Screenshot: Add an moshortcut:// for Tuxborn via Jackify*

If you want to make changes to the modlist or MO2, simply open Jackify again, and click the "Remove MO2 Skip" button in the same location.


---

### STEP 7 - Next Steps

If everything went well you should now have a completed install of Tuxborn, but before you start your play through you should go [here for some additional Post-Install details](https://github.com/Omni-guides/Tuxborn/blob/main/afterinstall.md).  Users of non-Deck handheld devices should go here for our [handheld performance guide](https://github.com/Omni-guides/Tuxborn/wiki/Other-PC-Handhelds).

---


### Troubleshooting

#### Common Issues

**Jackify won't start:**
- (NOT on Steam Deck) Ensure FUSE2 is installed: `sudo apt install fuse` (or equivalent for your distro)
- Check file permissions: `chmod +x Jackify.AppImage`
- Try running from terminal to see error messages

**Installation fails:**
- Verify Nexus Premium is active on your account
- Ensure you have re-authorised with Nexus Mods if needed (click "Authorise" button)
- Ensure you have enough disk space
- Check internet connection

**Mod Organizer 2 won't launch:**
- Ensure Jackify completed the configuration phase (the success screen must have appeared)
- Check Proton is set in the Tuxborn Steam Properties
- Check the Tuxborn entry in Steam has the correct launch options

**Game crashes repeatedly beyond the initial shader-build launches:**
- Check Discord for known issues with the current Tuxborn version

#### Getting Help

- **Tuxborn Discord**: [Join for support](https://discord.gg/xRrHRsb5e9)
- **Tuxborn Wiki**: [Wiki Documentation](https://tuxborn.org)
- **Jackify Issues**: [GitHub Issues](https://github.com/Omni-guides/Jackify/issues)
- **Jackify GitHub**: [Jackify Repository](https://github.com/Omni-guides/Jackify)

---

### Additional Notes

#### System Requirements

*System requirements vary significantly depending on which Tuxborn profile you choose. This section will be updated with specific requirements for each profile.*

#### Performance Tips

- Install on NVMe/SSD for faster load times
- Downloads can be on SD card to save internal storage space

#### Install Times

On a Steam Deck, the extraction and BSA-building phase can take several hours depending on your storage setup - having the install directory on SD card takes significantly longer than internal storage. On a more powerful desktop or laptop it will be considerably faster. This does not include download time, which depends on your internet connection speed.

---

