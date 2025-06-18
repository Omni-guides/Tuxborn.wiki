## How to launch Survival Mode

Our load order does not prompt you at the beginning of your game about whether you want to turn on Survival Mode, but that doesn't mean it's not available! The option to turn it on is still available in the main game settings, the same as in the vanilla Anniversary Edition.

If you forget to turn on Survival Mode immediately as soon as you launch your playthrough, it should be safe for you to do so at any time. Take note, depending on what Alternate Start option you choose in chargen, it might be specifically wise to not turn on Survival Mode immediately! See the [Shipwrecked Off the Coast](https://github.com/Omni-guides/Tuxborn/wiki/Starting-recommendations-for-character-generation#shipwrecked-off-the-coast) section of the [[Starting recommendations for character generation]] page for details.

## What mods we use that impact Survival Mode

The following mods are the ones of most interest in our load order for a Survival Mode run:

* [Starfrost](https://www.nexusmods.com/skyrimspecialedition/mods/97536)
* [Survival Mode Improved](https://www.nexusmods.com/skyrimspecialedition/mods/78244), which Starfrost is based off of
* [Gourmet](https://www.nexusmods.com/skyrimspecialedition/mods/96876), the cooking overhaul, since food is of much greater importance in Survival Mode
* [Blade and Blunt](https://www.nexusmods.com/skyrimspecialedition/mods/34549), because if you're running Survival Mode, Blade and Blunt's injury system will turn on

Read up on these if you want some information in advance to plan your Survival Mode run.

## ‼️ IMPORTANT WARNING ABOUT FAST TRAVEL ‼️

Fast travel is not turned off by default in Survival Mode in our load order. It _is_ possible to turn it off, in the appropriate INI file.

However, we very strongly recommend you do _not_ turn off fast travel. If you do, it will break the Dev Aveza in Legacy of the Dragonborn, which relies on fast travel being active in order to work.

If and *only if* you don't actually care about running LOTD in general or getting the Dev Aveza in particular, and you _do_ care about having fast travel explicitly disabled, then the INI file you want is SurvivalModeImproved.ini under "Tuxborn - Settings". You can edit it in MO2 directly, or, edit it from your command line or file explorer at the following path:

`/mods/Tuxborn - Settings/SKSE/Plugins/SurvivalModeImproved.ini`

Inside that file, the very first option is the one that toggles fast travel:

`bDisableFastTravel=0`

But again: **DO NOT TOUCH THIS SETTING IF YOU WANT THE DEV AVEZA TO WORK.**

