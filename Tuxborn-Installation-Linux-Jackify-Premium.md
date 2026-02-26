![Tuxborn Banner](https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/Tuxborn_Banner.png)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

---
<div align="center">
<a href="https://discord.gg/xRrHRsb5e9">Discord</a> | <a href="https://github.com/Omni-guides/Tuxborn/blob/main/Changelog.md">Changelog</a> | <a href="https://loadorderlibrary.com/lists/tuxborn">Mod List & Load Order</a> | <a href="https://www.nexusmods.com/skyrimspecialedition/mods/114206">Nexus</a>
</div>

## Install Tuxborn on Linux/Steam Deck with Jackify (Nexus Premium Only)

**This is the recommended method for Linux/Steam Deck users with Nexus Premium.** Jackify provides fully automated installation from start to finish, with native Linux performance and automatic Steam integration.

### Prerequisites

- **Linux system or Steam Deck** (SteamOS, Fedora, Arch, Ubuntu, etc.)
- **Nexus Premium subscription** (required for automated downloads - **FOR NOW**. Non-Premium support in Jackify is coming soon.)
- **Skyrim Anniversary Edition** on Steam (other platforms and Family Sharing are not supported) installed and launched at least once (to download all Creation Club content)
- **~344GB** of free disk space (includes both installation and downloads - downloads can be deleted after installation)
- **Steam installed and configured**
- **Proton** available in Steam (version can be selected in Jackify settings)

---

### Steam Deck - Set VRAM to 4GB

> [!NOTE]
> **Steam Deck only.** Desktop Linux users can skip this section.

By default, the Steam Deck allocates a starting 1GB of VRAM to the GPU. Increasing this to 4GB improves performance and stability in graphically demanding modlists like Tuxborn. This setting is changed in the Steam Deck BIOS (UEFI) and takes about two minutes.

1. Power off your Steam Deck completely
2. Hold **Volume Up (+)** and press the **Power** button simultaneously — keep holding Volume Up until the UEFI loads
3. On the boot screen, click **"Setup Utility"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/steamdeck-bios-setup-utility.png" width="800">

*Screenshot: Steam Deck UEFI boot screen showing Setup Utility option*

4. Navigate to the **"Advanced"** tab
5. Scroll down to **"UMA Frame buffer Size"** and select it
6. Change the value to **"4G"**
7. Select **"Exit"** → **"Save Changes and Reset"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/steamdeck-bios-uma-4g.png" width="800">

*Screenshot: BIOS Advanced tab with UMA Frame buffer Size set to 4G*

> [!WARNING]
> This setting resets to default after Steam Deck firmware updates. If performance drops after a system update, repeat these steps.

---

### Prepare Skyrim - Download Creation Club Content

Tuxborn requires all Creation Club content downloaded through the **in-game Creations menu** — not the Steam-distributed version. This step must be completed before running Jackify.

1. Launch **Skyrim Special Edition** from Steam
2. If prompted to download Creation Club content on first launch, allow it to proceed
3. If no prompt is shown, from the main menu select **Creations**, then **"Download All"** to download any remaining content, waiting for each item to show as **Installed**
4. Exit Skyrim

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-creations-download.png" width="800">

*Screenshot: Skyrim Creations menu with Creation Club content installed*

**The Rare Curios version issue:** Bethesda distributes Rare Curios through Steam (uppercase filenames: `ccbgssse037-Curios.bsa`) and through the in-game Creations menu (lowercase: `ccbgssse037-curios.bsa`). Jackify's engine requires the lowercase version. If you have uppercase files in your Skyrim `Data` folder, delete them and re-download from the Creations menu before proceeding.

---

### STEP 1 - Install Jackify

#### 1.1 - Download Jackify

1. Visit the [Jackify Nexus Mods page](https://www.nexusmods.com/site/mods/1427)
2. Download the latest Jackify 7z archive from the Files tab

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/nexus-jackify-download-page.png" width="800">

*Screenshot: Nexus Mods page showing Jackify with download button highlighted*

#### 1.2 - Extract and Make Executable

1. Extract the Jackify.AppImage from the 7z archive
2. Make it executable:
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

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-main-window.png" width="800">

*Screenshot: Jackify main window — the starting point for all operations*

2. From the main menu, click **"Modlist Tasks"**
3. Click **"Install a Modlist (Automated)"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-menu-modlist-tasks.png" width="800">

*Screenshot: Jackify main menu showing Modlist Tasks option*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-modlist-tasks-install.png" width="800">

*Screenshot: Modlist Tasks menu showing Install a Modlist option*

---

### STEP 3 - Configure Installation Settings

#### 3.1 - Select Game Type

1. In the installation screen, click **"Select Game Type"**
2. Choose **"Skyrim"** from the list

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-game-type-skyrim.png" width="800">

*Screenshot: Game type selection with Skyrim selected*

#### 3.2 - Select Tuxborn Modlist

1. Click the **"Select Modlist"** button to open the Gallery
2. The modlist browser will load available Skyrim modlists
3. Search for "Tuxborn" in the search box, or scroll to find it
4. Click on **Tuxborn** in the list to select it
5. Click the **"Install"** button to confirm your selection

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-modlist-browser-tuxborn.png" width="800">

*Screenshot: Modlist browser with Tuxborn selected and Install button visible*

#### 3.3 - Configure Installation and Download Directories

1. Click **"Browse"** next to **Installation Directory**
2. Navigate to or create your desired installation location
3. Click **"Browse"** next to **Download Directory**
4. Navigate to or create your desired download location

**Example Paths for Steam Deck:**
```
Installation: /home/deck/Games/Skyrim/Tuxborn
Downloads: /home/deck/Games/WabbajackDownloads/Skyrim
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

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-install-directories.png" width="800">

*Screenshot: Installation screen with directories configured*

**Tips:**
- It is recommended to keep installation and download directories separate
- Installation directory should be on fast storage (NVMe/SSD) if possible
- Download directory can be on slower storage (HDD/SD card) and can be deleted after installation

#### 3.4 - Authorise with Nexus Mods

If you haven't already authorized Jackify with your Nexus Mods account:

1. Click the **"Authorise"** button in Jackify
2. This will open your browser to complete the OAuth authentication with Nexus Mods
3. Log in to your Nexus Mods account if prompted
4. Authorise Jackify to access your account
5. You will be redirected back to Jackify automatically

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-authorise-nexus.png" width="800">

*Screenshot: Jackify installation screen with Authorise button*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/nexus-jackify-oauth-login.png" width="800">

*Screenshot: Nexus Mods OAuth authorization page*

**Note:** If you've already authorized Jackify with Nexus Mods in a previous session, you won't need to do this again.

**Important:** **FOR NOW**, you must have **Nexus Premium** for this automated installation method. Non-Premium support in Jackify is coming soon. Non-Premium users should use the [Wabbajack Non-Premium guide](Tuxborn-Installation-Linux-Wabbajack-NonPremium).

#### 3.5 - Set Resolution

1. Select your desired resolution from the **Resolution** dropdown
2. For Steam Deck, select **1280x800** (default)
3. For desktop Linux systems, select your monitor's resolution (e.g., 1920x1080)

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-resolution-1280x800.png" width="800">

*Screenshot: Resolution selection dropdown*

**Note:** Resolution can be changed later in Mod Organizer 2 if needed.

---

### STEP 4 - Start Installation

#### 4.1 - Review and Begin

1. Review all your settings:
   - Game Type: Skyrim
   - Modlist: Tuxborn
   - Installation Directory: (your chosen path)
   - Download Directory: (your chosen path)
   - Nexus Mods: (authorized)
   - Resolution: (your chosen resolution)

2. Click **"Start Installation"** to begin

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-install-ready.png" width="800">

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

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-install-progress.png" width="800">

*Screenshot: Installation in progress showing real-time status updates*

**Installation Time:** The process can take several hours depending on:
- Your internet connection speed
- Your system's processing power
- Disk speed (NVMe vs SSD vs HDD)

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

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxPremium/jackify-install-complete.png" width="800">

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

**Steam Deck users:** Do not use the touch screen to interact with MO2 in Desktop Mode. Hold the STEAM button and use the trackpad as a mouse pointer.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-main-window-tuxborn.png" width="800">

*Screenshot: Mod Organizer 2 showing Tuxborn installation*

#### 6.2 - Select Profile

Tuxborn includes multiple profiles optimized for different hardware:

- **Tuxborn – Deck:** Locked 40FPS experience (Steam Deck optimized)
- **Tuxborn - Handheld:** Additional visual quality, higher RAM/VRAM usage
- **Tuxborn – Desktop:** Expanded Community Shaders suite, higher INI settings
- **Tuxborn MCO – Deck:** Deck profile with MCO Combat Animation Framework
- **Tuxborn MCO - Handheld:** Handheld profile with MCO Combat Animation Framework
- **Tuxborn MCO – Desktop:** Desktop profile with MCO Combat Animation Framework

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
> Shortly after clicking Run, an Unlock button will appear in Mod Organizer 2. Clicking it will cause the modlist to not load correctly. Do not click it.

#### 7.2 - First Launch Expectations

**Initial Launch Notes:**

- **Long Load Time**: Via Proton, initial loading times can be longer than on Windows. On Steam Deck, launches can take 7-8 minutes. This is normal and sadly not just for the first launch.
- **Shader Compilation**: The game will compile shaders on first launch (one-off process that takes time)
- **Possible Crashes**: You may experience 1-2 crashes during the first few launches. This is normal and should resolve after shader cache is built.
- **Weird Colours**: The main menu background may show strange colours during initial shader building. This will resolve when the game fully loads.

#### 7.2.1 - Creations Download Prompt

On Linux, Tuxborn may not recognise that you have already downloaded the Creation Club content, and will prompt you to download it again on first launch. **You do not need to re-download anything.** Dismiss the prompt using the following:

- **Desktop/Keyboard:** Press `Escape` or `Enter` to dismiss the prompt
- **Steam Deck/Gamepad:** [TBD — button combination to be confirmed]

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/tuxborn-creations-download.png" width="800">

*Screenshot: Creations download prompt that may appear on first launch — dismiss without downloading*

#### 7.3 - The Main Menu

Once loading completes and any prompts are dismissed, the Tuxborn main menu will appear. If you see this, the installation was successful and you are ready to play.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-main-menu-tuxborn.png" width="800">

*Screenshot: Tuxborn main menu — a successful launch*

#### 7.4 - Character Creation

1. Start a new game
2. Create your character
3. **Important:** If you cannot type in the "Name Character" box, restart the game one last time
4. Then test that you can type in the "Name Character" box
5. If character naming appears to be working, you can continue with character creation
6. If you still can't type after restarting, you may need to map the 'R' key to a controller back paddle temporarily

**Note:** This difficulty with character naming is due to Bethesda's attempt to achieve "Verified" status on Steam Deck, which affects keyboard input during character creation.

---

### STEP 8 - Post-Installation (Optional)

#### 8.1 - Clean Up Downloads

**IMPORTANT:** Only delete the downloads directory **IF TUXBORN WORKS CORRECTLY**. Test the game thoroughly - launch it, create a character, play for a bit - before deleting anything.

After confirming Tuxborn works correctly, you can delete the downloads directory to free up space:

```bash
rm -rf /home/deck/Games/WabbajackDownloads/Skyrim
```

**Warning:** Once deleted, you'll need to re-download everything if you need to reinstall. Only delete after you're certain everything is working properly.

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

Once you are 100% happy that everything is working as intended and you have no changes to make in MO2, you can use a Steam Launch Option to launch straight into the game, skipping having to first load MO2, and then clicking Play in MO2. This doesn't speed up the loading process any, just avoids having to click play yourself.

1. Open the Properties of Tuxborn in Steam
2. Add the following to the END of your Launch Options list, after the `%command%` (leave anything before the %command% alone)

```
moshortcut://Tuxborn
```

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-skip-moshortcut.png" width="800">

*Screenshot: Steam Launch Options with moshortcut entry added after %command%*

---

### Troubleshooting

#### Common Issues

**Jackify won't start:**
- Ensure FUSE is installed: `sudo apt install fuse` (or equivalent for your distro)
- Check file permissions: `chmod +x Jackify.AppImage`
- Try running from terminal to see error messages

**Installation fails:**
- Verify Nexus Premium is active on your account
- Ensure you have re-authorized with Nexus Mods if needed (click "Authorise" button)
- Ensure you have enough disk space
- Check internet connection

#### Getting Help

- **Tuxborn Discord**: [Join for support](https://discord.gg/xRrHRsb5e9)
- **Jackify Issues**: [GitHub Issues](https://github.com/Omni-guides/Jackify/issues)
- **Jackify Wiki**: [Wiki Documentation](https://github.com/Omni-guides/Jackify/wiki)
- **Jackify GitHub**: [Jackify Repository](https://github.com/Omni-guides/Jackify)

---

### Additional Notes

#### System Requirements

*System requirements vary significantly depending on which Tuxborn profile you choose. This section will be updated with specific requirements for each profile.*

#### Performance Tips

- Install on NVMe/SSD for faster load times
- Use internal storage for installation directory if possible (faster than SD card)
- Downloads can be on SD card to save internal storage space

#### Install Times (Reference)

Installation times vary significantly, but here are some reference times from Steam Deck testing:

```
Internal Storage Install + Downloads: TBD
Internal Storage Install + SD Card Downloads: TBD
SD Card Install + Downloads: TBD
```

*Times do not include download time, which depends on internet speed.*

---

*Last Updated: February 2026*
