![Tuxborn Banner](https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/Tuxborn_Banner.png)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

---
<div align="center">
<a href="https://discord.gg/xRrHRsb5e9">Discord</a> | <a href="https://github.com/Omni-guides/Tuxborn/blob/main/Changelog.md">Changelog</a> | <a href="https://loadorderlibrary.com/lists/tuxborn">Mod List & Load Order</a> | <a href="https://loadorderlibrary.com/lists/tuxborn-bfco">Mod List & Load Order (MCO)</a> | <a href="https://www.nexusmods.com/skyrimspecialedition/mods/114206">Nexus</a> | <a href="https://tuxborn.org/">Wiki</a> | <a href="https://github.com/Omni-guides/Tuxborn/blob/main/afterinstall.md">Post-install Info and FAQ</a>
</div>

## Install Tuxborn on Linux/Steam Deck with Jackify (Nexus Non-Premium)

This guide covers installing Tuxborn on Linux and Steam Deck without Nexus Premium. Unlike Nexus Premium, which allows Jackify to download everything automatically, Non-Premium users must manually click to download each mod archive. Jackify opens browser tabs to the correct Nexus page for each file - you click "Manual Download", and Jackify watches for completed downloads, validates them, and automatically opens the next set of tabs to download the next mods. Once all downloads are complete, Jackify continues the rest of the install automatically.

There are two versions of the list you can install, both versions can be found in the Gallery of Wabbajack/Jackify: 

* The Full Tuxborn package - this comes with every profile that Tuxborn offers. 
* A "Deck/Low only" package - A much smaller install size, this version only includes the mods required for the Deck profiles (e.g does not include the large textures mods that are not used for these profiles).

**There is no difference in terms of game content between the two.**

> [!NOTE]
> **Have Nexus Premium?** See the [Premium guide](Tuxborn-Installation-Linux-Jackify-Premium) for a fully automated, hands-off installation.

### Prerequisites

- **Linux system or Steam Deck** (SteamOS, Fedora, Arch, Ubuntu, etc.)
- **Nexus Mods account** (non-premium is fully supported)
- **Skyrim Special Edition** installed in Steam and launched at least once (to download all Creation Club content)
- **Full Package ~450GB** of free disk space (includes both installation and downloads - downloads can be deleted after installation)
- **Low/Deck-only package ~340GB** of free disk space (includes both installation and downloads - downloads can be deleted after installation)
- Downloads can be stored on a different drive/SDCard than Tuxborn is being installed to
- **Jackify application** installed ([Download from Nexus Mods](https://www.nexusmods.com/site/mods/1427))
- **Protontricks** installed - see [Installing Additional Tools](Installing-Additional-Tools#installing-protontricks)
- **Proton** available in Steam (version can be selected in Jackify settings. GE Proton 10-14 recommended)(Installing-Additional-Tools#installing-ge-proton)
- **Steam installed and configured**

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

### STEP 2 - Configure and Start the Tuxborn Installation

#### 2.1 - Navigate to Install a Modlist

1. From the main screen, click the **"+"** card
2. Click **"Install a New Modlist"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-main-window.png" width="800">

*Screenshot: Jackify main window*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-menu-modlist-tasks.png" width="800">

*Screenshot: Jackify main menu with Modlist Tasks highlighted*

3. Select **Skyrim** as the game type

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-game-type-skyrim.png" width="800">

*Screenshot: Game type selection with Skyrim highlighted*

#### 2.2 - Authorise with Nexus Mods

If you haven't already authorised Jackify with your Nexus Mods account:

1. Click the **"Authorise"** button in Jackify
2. This will open your browser to complete the OAuth authentication with Nexus Mods
3. Log in to your Nexus Mods account if prompted
4. Authorise Jackify to access your account
5. You will be redirected back to Jackify automatically

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-authorise-nexus.png" width="800">

*Screenshot: Jackify installation screen showing the Authorise button*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/nexus-jackify-oauth-login.png" width="800">

*Screenshot: Nexus Mods OAuth login page in browser*

**Note:** If you've already authorised Jackify with Nexus Mods in a previous session, you won't need to do this again.

#### 2.3 - Select Tuxborn

1. Click the **"Select Modlist"** button to open the Gallery
2. The modlist browser will load available Skyrim modlists
3. Search for "Tuxborn" in the search box, or scroll to find it
4. Click on **Tuxborn** in the list to select it
5. Click the **"Install"** button to confirm your selection

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-modlist-browser-tuxborn.png" width="800">

*Screenshot: Jackify modlist gallery with Tuxborn visible*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-modlist-browser-tuxborn-card.png" width="800">

*Screenshot: Tuxborn modlist card with Install button*

#### 2.4 - Set Installation and Download Directories

Set your Installation and Download directories. Keep them separate so the Downloads directory can be deleted after installation to free up space. Avoid spaces in directory names.

**SD Card Users:** If installing to an SD card, first find your SD card's mount name by opening a terminal and running:
```bash
ls /run/media/deck/
```
This shows the name of any mounted SD cards (e.g., `MySdCard`). Your full path would then be `/run/media/deck/MySdCard/Games/Skyrim/Tuxborn`.

Recommended paths:
```
Installation: /home/deck/Games/Tuxborn
Downloads:    /home/deck/Games/Modlist_Downloads/Tuxborn
```

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-install-directories.png" width="800">

*Screenshot: Jackify directory configuration with both paths filled in*

#### 2.5 - Set Resolution

Select **1280x800** for Steam Deck handheld play. If you plan to play docked at a higher resolution, select your monitor's native resolution here, or change it later via MO2 (see [Additional Notes](#additional-notes)).

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-resolution-1280x800.png" width="800">

*Screenshot: Resolution dropdown with 1280x800 selected*

#### 2.6 - Start the Installation

Review your settings, then click **"Start Installation"**.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-install-ready.png" width="800">

*Screenshot: Installation screen with all fields filled and Start Installation ready*

---

### STEP 3 - Manual Downloads

Because you do not have Nexus Premium, Jackify cannot download mod files automatically. If Jackify detects your Nexus account as Non-Premium, you will first see an information dialog explaining the process:

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxNonPremium/jackify-manual-download-dialog.png" width="800">

*Screenshot: Non-Premium Manual Downloads information dialog*

After acknowledging this, the **Jackify Download Manager** will open showing all files that need to be downloaded:

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxNonPremium/jackify-manual-download-list.png" width="800">

*Screenshot: Jackify Download Manager showing the full queue of pending files*

Click **Start** to begin. Jackify automatically opens browser tabs (two at a time by default) to the correct Nexus download page for each file. **For each tab that opens:**

1. Click the **"Download"** button on the Nexus page

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxNonPremium/nexus-manual-download-page.png" width="800">

*Screenshot: Nexus Mods file page with Download button highlighted*

2. When your browser prompts for a save location, save the file to your Tuxborn **Downloads directory** (e.g. `/home/deck/Games/Modlist_Downloads/Tuxborn`)
3. Let the download complete

Jackify watches your Downloads directory. As each file arrives and passes validation, its row in the dialog turns green and shows "Complete":

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxNonPremium/jackify-manual-download-progress.png" width="800">

*Screenshot: Manual Downloads dialog with some files completed and others still pending*

Once all files in the current batch are validated, Jackify continues the installation automatically and opens the next batch of tabs. Repeat until all downloads are done.

**Tips:**
- If a file fails validation, its row shows "Error"  -  click the row to retry, which reopens the browser tab for that file.
- Do not close the Manual Downloads dialog while downloads are in progress.
- If you need to pause, use the Pause button in the dialog  -  Jackify will not open new tabs until you resume.

> [!NOTE]
> Tuxborn is a large modlist. Expect a significant number of manual downloads. This is the main trade-off of non-premium  -  the install will take considerably longer, but Jackify manages the entire queue and resumes automatically after each batch.

---

### STEP 4 - Wait for Jackify to Complete

Once all mod archives are downloaded and validated, Jackify runs the installation and configuration automatically. You do not need to do anything during this phase.

**Installation Phase:**
- Extracts and organises all mod files
- Converts textures
- Builds BSAs

This phase is the main time cost on Steam Deck hardware. On a Steam Deck, expect this to take several hours depending on your storage setup - SD card installs take significantly longer than internal storage. On a more powerful desktop or laptop it will be considerably faster.

**Configuration Phase (fully automatic):**
- Creates the Tuxborn Steam shortcut
- Installs required Wine components (vcrun2022, dotnet, etc.)
- Applies Skyrim-specific registry fixes
- Configures Proton, launch options, SD card mount paths (if applicable), and display resolution
- Restarts Steam to apply changes

When Jackify shows the success screen, everything is ready to go.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/jackify-install-complete.png" width="800">

*Screenshot: Jackify installation complete screen*

---

### STEP 5 - Launch and Play

#### 5.1 - Launch Mod Organizer 2

1. Open Steam
2. Find **"Tuxborn"** in your library
3. Click **"Play"** to launch Mod Organizer 2

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/steam-library-tuxborn-premium.png" width="800">

*Screenshot: Steam library with Tuxborn shortcut ready*

**Steam Deck users:** DO NOT use the touch screen to interact with MO2 in Desktop Mode. Hold the STEAM button and use the trackpad to control the mouse pointer.

#### 5.2 - Select Profile

Tuxborn includes multiple profiles optimised for different hardware. Select your desired profile from the dropdown in the top-left of Mod Organizer 2.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-profile-dropdown.png" width="800">

*Screenshot: Profile selection dropdown in Mod Organizer 2*

- **Tuxborn - Low-Deck:** 40FPS experience on Steam Deck
- **Tuxborn - Medium-Handheld:** Additional visual quality, higher RAM/VRAM usage. Works on Deck but may have performance dips
- **Tuxborn - High-Desktop:** Expanded Community Shaders suite, higher INI settings for more powerful PCs

- **Tuxborn MCO - Low-Deck:** 40FPS experience on Steam Deck, includes MCO Combat Animation Framework
- **Tuxborn MCO - Medium-Handheld:** Additional visual quality, higher RAM/VRAM usage. Works on Deck but may have performance dips, includes MCO Combat Animation Framework
- **Tuxborn MCO - High-Desktop:** Expanded Community Shaders suite, higher INI settings, includes MCO Combat Animation Framework

#### 5.3 - Launch Skyrim

With your profile selected, click the **Run** button in Mod Organizer 2.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-run-button.png" width="800">

*Screenshot: Mod Organizer 2 Run button*

> [!WARNING]
> **UNDER NO CIRCUMSTANCES CLICK THE "UNLOCK" BUTTON.**
> Shortly after clicking Run, an Unlock button appears in Mod Organizer 2. Clicking it will break your modlist installation. Do not click it.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Windows/mo2-unlock-button-warning.png" width="800">

#### 5.4 - First Launch Expectations

The first few launches will behave differently from subsequent ones:

- **Long load times:** Via Proton, initial loading times can be longer than on Windows. On Steam Deck, launches can take 4-5 minutes. This is normal and sadly not just for the first launch. This is due to an efficiency issue with Proton.
- **Shader compilation:** The game compiles shaders on first launch. This is a one-off process that takes additional time.
- **Possible crashes:** You may experience 1-2 crashes during the first few launches. This is normal and should resolve after shader cache is built.
- **Unusual main menu colours:** The main menu background may show incorrect colours during initial shader building. This resolves once the game fully loads and stops happening after the first few launches.

#### 5.5 - The Main Menu

Once loading completes and prompts are dismissed, the Tuxborn main menu will appear. If you see this, the installation was successful and you are ready to play.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-main-menu-tuxborn.png" width="800">

*Screenshot: Tuxborn main menu  -  a successful install*

#### 5.6 - Character Creation

1. Start a new game and create your character
2. Before committing to your final look, test that you can type in the **"Name Character"** box
3. If you cannot type, restart the game once more and try again
4. If character naming appears to be working, you can continue with character creation
5. If typing still does not work after a restart, map the 'R' key to a back paddle temporarily 

**Note:** This difficulty with character naming is due to Bethesda's attempt to achieve "Verified" status on Steam Deck, which affects keyboard input during character creation.

#### 5.7 - Steam Deck - Switch to Game Mode

Once you have confirmed everything works in Desktop Mode, switch back to Game Mode and launch Tuxborn from the Steam library. Do not launch the vanilla Skyrim entry.

---

### STEP 6 - Post-Installation (Optional)

#### 6.1 - Clean Up Downloads

After confirming Tuxborn works correctly, you can delete the downloads directory to free up space:

```bash
rm -rf /home/deck/Games/Modlist_Downloads/Tuxborn
```

Only delete downloads after confirming everything works. You may need to re-download if you need to re-run the install process.

#### 6.2 - Adjust Resolution or Frame Rate

If you need to change resolution or the FPS cap after installation:

1. In Mod Organizer 2, find **"Tuxborn - Settings"** in the mod list and double-click it
2. Go to the **INI Files** tab and select `SSEDisplayTweaks.ini`
3. Find the `Resolution` line and ensure it does **NOT** have a `#` comment symbol at the start
4. Edit the `Resolution` and `FramerateLimit` values as needed
5. Save and close

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-ini-editor-ssedisplaytweaks.png" width="800">

*Screenshot: Mod Organizer 2 INI editor showing SSEDisplayTweaks.ini with Resolution and FramerateLimit*

#### 6.3 - Skip the MO2 Screen on Launch (moshortcut)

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

**Installation fails or stalls:**
- If a specific mod keeps failing validation, close the Manual Downloads dialog, recheck that the file landed in your Downloads directory, and re-open Jackify to resume.
- Verify you have sufficient free disk space
- Re-authorise with Nexus Mods if your session has expired

**Mod Organizer 2 won't open:**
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

#### Install Times

On a Steam Deck, the extraction and BSA-building phase can take several hours depending on your storage setup - having the install directory on SD card takes significantly longer than internal storage. On a more powerful desktop or laptop it will be considerably faster. This does not include download time, which depends on your internet connection speed.

#### Why Upgrade to Premium?

If this process felt like a lot of work, Nexus Premium removes all the manual clicking:
- Jackify downloads every file automatically, no intervention needed.
- Faster download speeds with no throttling
- The entire process runs unattended

See the [Jackify Premium guide](Tuxborn-Installation-Linux-Jackify-Premium) for the fully automated method.
