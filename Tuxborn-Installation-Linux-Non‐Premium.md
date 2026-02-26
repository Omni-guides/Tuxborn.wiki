![Tuxborn Banner](https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/Tuxborn_Banner.png)

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/D1D8H8WBD)

---
<div align="center">
<a href="https://discord.gg/xRrHRsb5e9">Discord</a> | <a href="https://github.com/Omni-guides/Tuxborn/blob/main/Changelog.md">Changelog</a> | <a href="https://loadorderlibrary.com/lists/tuxborn">Mod List & Load Order</a> | <a href="https://www.nexusmods.com/skyrimspecialedition/mods/114206">Nexus</a>
</div>

## Install Tuxborn on Linux/Steam Deck with Wabbajack (Nexus Non-Premium)

This guide is for Linux/Steam Deck users **without** Nexus Premium. It uses Jackify's Wabbajack Install workflow to set up Wabbajack via Proton, then manual installation of Tuxborn through Wabbajack, followed by automated post-install configuration with Jackify. Once Jackify supports Non-Premium Nexus accounts, this guide will be removed in favour of using Jackify for the fully process.

**Note:** This method requires more manual steps than the Premium method. Consider upgrading to Nexus Premium for a much smoother, fully automated experience. See the [Jackify Premium guide](Tuxborn-Installation-Linux-Jackify-Premium) for the recommended method.

### Prerequisites

- **Linux system or Steam Deck** (SteamOS, Fedora, Arch, Ubuntu, etc.)
- **Nexus Mods account** (Premium not required, but strongly recommended)
- **Skyrim Anniversary Edition** on Steam (other platforms and Family Sharing are not supported) installed and launched at least once (to download all Creation Club content)
- **~344GB** of free disk space (includes both installation and downloads - downloads can be deleted after installation)
- **Jackify application** installed ([Download from Nexus Mods](https://www.nexusmods.com/site/mods/1427))
- **Steam installed and configured**
- **Proton** available in Steam (Proton GE 10-14 recommended)


---

### Steam Deck Only - Set VRAM to 4GB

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

Tuxborn requires all Creation Club content downloaded through the **in-game Creations menu** — not the Steam-distributed version. This step must be completed before running Wabbajack.

1. Launch **Skyrim Special Edition** from Steam
2. If prompted to download Creation Club content on first launch, allow it to proceed
3. If no prompt is shown, from the main menu select **Creations**, then **"Download All"** to download any remaining content, waiting for each item to show as **Installed**
4. Exit Skyrim

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-creations-download.png" width="800">

*Screenshot: Skyrim Creations menu with Creation Club content installed*

**The Rare Curios version issue:** Bethesda distributes Rare Curios through Steam (uppercase filenames: `ccbgssse037-Curios.bsa`) and through the in-game Creations menu (lowercase: `ccbgssse037-curios.bsa`). Wabbajack requires the lowercase version. If you have uppercase files in your Skyrim `Data` folder, delete them and re-download from the Creations menu before proceeding.

---

### STEP 1 - Install Jackify

#### 1.1 - Download Jackify - This will be used to install Wabbajack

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

---

### STEP 2 - Install Wabbajack via Jackify

#### 2.1 - Navigate to Wabbajack Installer

1. Launch Jackify (GUI mode is recommended)
2. From the main menu, click **"Additional Tasks"** (or navigate to Additional Tasks menu)

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-menu-additional-tasks.png" width="800">

*Screenshot: Jackify main menu showing Additional Tasks option*

3. Click **"Install Wabbajack"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-additional-tasks-wabbajack.png" width="800">

*Screenshot: Additional Tasks menu showing Install Wabbajack option*

#### 2.2 - Configure Wabbajack Installation

1. In the Wabbajack Installer screen, you can optionally change the **Shortcut Name** (default: "Wabbajack")
2. Set the **Installation Directory** where Wabbajack should be installed (default: `$HOME/Games/Wabbajack` or similar)
3. Click **"Browse"** to select a different location if desired

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-wj-installer-config.png" width="800">

*Screenshot: Wabbajack Installer screen showing configuration options*

**Recommended Installation Directory:**
```
/home/deck/Games/Wabbajack
```

#### 2.3 - Start Wabbajack Installation

1. Review your settings
2. Click **"Start Installation"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-wj-installer-start.png" width="800">

*Screenshot: Wabbajack Installer with Start Installation button*

Jackify will now automatically:
- Download Wabbajack.exe from GitHub
- Create .NET cache directory
- Stop Steam (required to modify shortcuts)
- Add Wabbajack to Steam shortcuts
- Initialize Wine prefix with Proton
- Install WebView2 runtime (for Nexus login)
- Apply Proton specific fixes
- Set Proton Experimental compatibility
- Start Steam

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-wj-installer-progress.png" width="800">

*Screenshot: Wabbajack installation in progress showing status updates*

**Installation Time:** This process typically takes 5-10 minutes.

#### 2.4 - Installation Complete

Once installation completes, you'll see a success message. Wabbajack is now installed and ready to use.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-wj-installer-complete.png" width="800">

*Screenshot: Installation complete success dialog*

---

### STEP 3 - Launch and Configure Wabbajack

#### 3.1 - Launch Wabbajack from Steam

1. Open Steam
2. Find **"Wabbajack"** in your library
3. Click **"Play"** to launch Wabbajack

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/steam-library-wabbajack.png" width="800">

*Screenshot: Steam library with Wabbajack ready to launch*

**Note:** On first launch, Wabbajack will download and install the latest version. This may take a few minutes.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-first-launch.png" width="800">

*Screenshot: Wabbajack downloading and installing on first launch*

#### 3.2 - Login to Nexus Mods

1. Once Wabbajack opens, click the **settings/gear icon** in the bottom left

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-settings-button.png" width="800">

*Screenshot: Wabbajack main screen — settings button location*

2. Click **"Login"** to authenticate with Nexus Mods
3. Complete the login process

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-settings-login.png" width="800">

*Screenshot: Wabbajack settings menu showing Login button*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/nexus-wabbajack-oauth-login.png" width="800">

*Screenshot: Nexus Mods OAuth login page*

**Important Note:** The Nexus Login function can be unreliable on Linux/SteamOS. If the login screen remains black:
- Close Wabbajack
- Remove the Wabbajack entry from Steam
- Re-run the Wabbajack Install workflow in Jackify
- Try launching Wabbajack again

If you continue to have issues, please reach out on Discord for assistance.

---

### STEP 4 - Install Tuxborn with Wabbajack

#### 4.1 - Create Installation Directories

Before installing Tuxborn, create directories for the installation and downloads:

1. Open a terminal/konsole
2. Create the installation directory:
   ```bash
   mkdir -p $HOME/Games/Tuxborn
   ```
3. Create the downloads directory:
   ```bash
   mkdir -p $HOME/Games/Downloads/Tuxborn
   ```

**Recommended Paths:**
```
Installation: /home/deck/Games/Tuxborn
Downloads: /home/deck/Games/Downloads/Skyrim
```

**SD Card Users:** If installing to an SD card, you first need to find your SD card's mount name. Open a terminal and run:
```bash
ls /run/media/deck/
```
This will show the name(s) of any mounted SD cards (e.g., `MySdCard`). Your full SD card path is `/run/media/deck/MySdCard`.

When entering this path in Wabbajack (which runs inside Proton), convert it to Z: drive format:
- `/run/media/deck/MySdCard/Games/Tuxborn` → `Z:\run\media\deck\MySdCard\Games\Tuxborn`

#### 4.2 - Select Tuxborn

1. In Wabbajack, navigate to the **Modlist Gallery**
2. Tick the **"Non-Featured"** checkbox to see Tuxborn in the gallery
3. Search for "Tuxborn" or browse to find it
4. Click on Tuxborn to view details, then click **"Download and Install"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-gallery-tuxborn-windows.png" width="800">

*Screenshot: Wabbajack Modlist Gallery with Non-Featured ticked and Tuxborn visible*

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-gallery-tuxborn-details.png" width="800">

*Screenshot: Tuxborn details card with Download and Install button*

#### 4.3 - Configure Installation Paths

1. Set the **Installation Directory** to your Tuxborn folder using the Z:\ drive path format:
   - For `/home/deck/Games/Tuxborn`, use: `Z:\home\deck\Games\Tuxborn`
   - For SD card: `Z:\run\media\deck\MySdCard\Games\Tuxborn`

2. Set the **Downloads Directory** to your downloads folder:
   - For `/home/deck/Games/Modlist_Downloads/Tuxborn`, use: `Z:\home\deck\Games\Modlist_Downloads\Tuxborn`

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/wj-paths-linux-zdrive.png" width="800">

*Screenshot: Wabbajack installation screen with Z: drive paths configured*

> [!IMPORTANT]
Wabbajack running via Proton sees Linux paths as Z: drive paths. Always use the Z:\ format when entering paths in Wabbajack.

#### 4.4 - Start Installation

1. Review your paths to ensure they are correct
2. Click the **"Install"** button to begin
3. Wabbajack will begin downloading and installing all required mods (Non-Premium users must select Slow Download)

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/wj-install-progress.png" width="800">

*Screenshot: Wabbajack installation in progress showing download/install status*

**Installation Time:** The installation process can take several hours depending on:
- Your internet connection speed
- Your system's processing power
- Whether you have Nexus Premium (faster downloads)

**What Happens During Installation:**
- Mods are downloaded from Nexus Mods
- Archives are extracted
- Files are organised and installed
- Textures are converted (if needed)
- BSAs are built
- Configuration files are set up

#### 4.5 - Handle Errors and Retries

If you encounter errors during installation:

- **Failed Downloads**: If a download fails, try restarting the installation. Wabbajack will resume from where it left off. If a specific mod continues to fail, you can manually download the mod archive from Nexus Mods and place it in your downloads directory, then restart the installation.
- **7z.exe Errors**: These are common and usually resolve with retries. Restart the installation if needed.
- **Crashes**: Restart Wabbajack and it will resume from where it left off
- **Incomplete Installations**: If the installation fails to complete, first try restarting the installation. If it still fails, delete the **installation directory only** (NOT the downloads directory) and start the installation again. The downloads will be reused, saving time.
- **Curios Mod Issue**: If you encounter errors related to `ccbgssse037-curios`, you have the wrong version of Rare Curios. See the **Prepare Skyrim** section above for how to resolve this.

---

### STEP 5 - Post-Installation Configuration

#### 5.1 - Run Post-Install Configuration

Once Wabbajack installation completes, run Jackify's post-install configuration. This handles Steam shortcut creation, Proton setup, and launch options automatically.

1. Launch Jackify
2. From the main menu, click **"Modlist Tasks"**
3. Click **"Configure New Modlist (Post-Download)"**

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-modlist-tasks-configure.png" width="800">

*Screenshot: Modlist Tasks menu showing Configure New Modlist option*

4. In the configuration screen:
   - **Name**: Enter "Tuxborn" (or your preferred name)
   - **ModOrganizer.exe Path**: Browse to and select your ModOrganizer.exe file
   - **Resolution**: Select your desired resolution (1280x800 for Steam Deck)

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-configure-new-modlist.png" width="800">

*Screenshot: Configure New Modlist screen with paths and settings configured*

5. Click **"Start Configuration"**

Jackify will now:
- Add Tuxborn to your Steam library
- Configure Proton settings
- Set up launch options (including SD card mount paths if applicable)
- Install any missing compatibility components
- Configure resolution settings

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/LinuxWabbajack/jackify-configure-progress.png" width="800">

*Screenshot: Configuration in progress*

#### 5.2 - Reboot (Steam Deck Users)

**Steam Deck users:** After configuration completes, **REBOOT YOUR STEAM DECK**, then switch back to Desktop Mode for the final steps.

---

### STEP 6 - Launch and Play

#### 6.1 - Launch Mod Organizer 2

1. Open Steam
2. Find **"Tuxborn"** in your library
3. Click **"Play"** to launch Mod Organizer 2

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/steam-library-tuxborn-premium.png" width="800">

*Screenshot: Steam library with Tuxborn shortcut ready*

> [!IMPORTANT]
Steam Deck users - DO NOT use the touch screen to interact with MO2 in Desktop Mode. Hold the STEAM button and use the trackpad to control the mouse pointer.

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

#### 6.3 - Launch Skyrim

1. Ensure your desired profile is selected in Mod Organizer 2
2. Click the **"Run"** button (or press F5)
3. Skyrim will launch with Tuxborn loaded

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-run-button.png" width="800">

*Screenshot: Mod Organizer 2 with Run button ready*

> [!WARNING]
> **UNDER NO CIRCUMSTANCES CLICK THE "UNLOCK" BUTTON.**
> Shortly after clicking Run, an Unlock button will appear in Mod Organizer 2. Clicking it will break your modlist installation. Do not click it.

#### 6.4 - First Launch Expectations

**Initial Launch Notes:**

- **Long Load Time**: On Steam Deck, launches can take 7-8 minutes. This is normal and not just for the first launch.
- **Shader Compilation**: The game will compile shaders on first launch (one-off process that takes time)
- **Possible Crashes**: You may experience 1-2 crashes during the first few launches. This is normal and should resolve after shader cache is built.
- **Weird Colours**: The main menu background may show strange colours during initial shader building. This will resolve when the game fully loads.

#### 6.4.1 - Creations Download Prompt

On Linux, Tuxborn may not recognise that you have already downloaded the Creation Club content, and will prompt you to download it again on first launch. **You do not need to re-download anything.** Dismiss the prompt using the following:

- **Desktop/Keyboard:** Press `Escape` or `Enter` to dismiss the prompt
- **Steam Deck/Gamepad:** [TBD — button combination to be confirmed]

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/tuxborn-creations-download.png" width="800">

*Screenshot: Creations download prompt that may appear on first launch — dismiss without downloading*

#### 6.5 - The Main Menu

Once loading completes and any prompts are dismissed, the Tuxborn main menu will appear. If you see this, the installation was successful and you are ready to play.

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/skyrim-main-menu-tuxborn.png" width="800">

*Screenshot: Tuxborn main menu — a successful launch*

#### 6.6 - Character Creation

1. Start a new game
2. Create your character
3. **Important:** If you cannot type in the "Name Character" box, restart the game one last time
4. Then test that you can type in the "Name Character" box
5. If character naming appears to be working, you can continue with character creation
6. If you still can't type after restarting, you may need to map the 'R' key to a controller back paddle temporarily

**Note:** This difficulty with character naming is due to Bethesda's attempt to achieve "Verified" status on Steam Deck, which affects keyboard input during character creation.

#### 6.7 - Steam Deck Users - Game Mode

Once you are happy that everything works, Steam Deck Users should switch back to Game Mode on their deck, and launch Tuxborn from the Tuxborn Steam shortcut, not the vanilla Skyrim option.

---

### STEP 7 - Post-Installation (Optional)

#### 7.1 - Clean Up Downloads

> [!IMPORTANT]
Only delete the downloads directory **IF TUXBORN WORKS CORRECTLY**. Test the game thoroughly - launch it, create a character, play for a bit - before deleting anything.

After confirming Tuxborn works correctly, you can delete the downloads directory to free up space:

```bash
rm -rf /home/deck/Games/WabbajackDownloads/Skyrim
```

**Warning:** Only delete downloads after confirming everything works. You'll need to re-download if you need to reinstall.

#### 7.2 - Adjust Resolution (If Needed)

If you need to change resolution or frame rate limits:

1. In Mod Organizer 2, find **"Tuxborn - Settings"** in the mod list
2. Double-click it to open
3. Go to the **INI Files** tab
4. Select `SSEDisplayTweaks.ini`
5. Edit the `Resolution` and `FramerateLimit` values as needed
6. Save and close

<img src="https://github.com/Omni-guides/Tuxborn/blob/main/images/ModlistGuides/Tuxborn/Shared/mo2-ini-editor-ssedisplaytweaks.png" width="800">

*Screenshot: INI editor with resolution and framerate settings*

#### 7.3 - Launch Straight into the game - moshortcut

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

**Wabbajack won't launch:**
- Ensure Proton Experimental is installed in Steam
- Try removing and re-adding Wabbajack to Steam
- Re-run Jackify's Wabbajack Install workflow

**Nexus login fails:**
- The login screen may appear black - this is a known issue
- Try closing Wabbajack, removing from Steam, and re-running the install workflow
- WebView2 may need to be reinstalled manually

**Wabbajack crashes during installation:**
- This is normal - Wabbajack is not officially supported on Linux
- Restart Wabbajack and it will resume
- Be patient, especially during BSA building

**Installation hangs:**
- During "Building BSAs" phase, it can take hours on Steam Deck
- This is normal - do not interrupt the process
- Check disk space and system resources

**Mod Organizer 2 won't launch:**
- Ensure you ran the post-install configuration in Jackify
- Check that Proton is set in Steam Properties (version can be selected in Jackify settings)
- Verify the ModOrganizer.exe path is correct

#### Getting Help

- **Tuxborn Discord**: [Join for support](https://discord.gg/xRrHRsb5e9)
- **Jackify Issues**: [GitHub Issues](https://github.com/Omni-guides/Jackify/issues)
- **Jackify GitHub**: [Jackify Repository](https://github.com/Omni-guides/Jackify)
- **Wabbajack Discord**: [Wabbajack Support](https://discord.gg/wabbajack)

---

### Additional Notes

#### System Requirements

- **Minimum:** 16GB RAM, SSD recommended
- **Recommended:** 32GB RAM, NVMe SSD
- **Storage:** ~344GB free space during installation (can reduce after deleting downloads)

#### Performance Tips

- Install on SSD for faster load times
- Use internal storage for installation directory if possible (faster than SD card)
- Downloads can be on SD card to save internal storage space
- Close unnecessary applications during installation

#### Install Times (Reference)

Installation times vary significantly, but here are some reference times from Steam Deck testing:

```
Internal Storage Install + Downloads: ~4 hours
Internal Storage Install + SD Card Downloads: ~2.5 hours
SD Card Install + Downloads: ~10.5 hours
```

*Times do not include download time, which depends on internet speed. Without Nexus Premium, downloads will be slower.*

#### Why Upgrade to Premium?

If you found this process complex, consider upgrading to Nexus Premium:
- **Fully automated installation** with Jackify (no Wabbajack setup needed)
- **Faster downloads** (no download speed limits)
- **More reliable** (fewer failed downloads)
- **Less manual work** (Jackify handles everything)

See the [Jackify Premium guide](Tuxborn-Installation-Linux-Jackify-Premium) for the easier method.

---

*Last Updated: February 2026*
