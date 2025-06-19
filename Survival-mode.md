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

However, we very strongly recommend you do _not_ turn off fast travel. If you do, it will break the Dev Aveza in Legacy of the Dragonborn, which relies on fast travel being active in order to work. This is not an issue Tuxborn can fix, since it's a conflict of functionality between how LOTD handles the airship, and how Survival Mode Improved handles turning off fast travel.

If and *only if* you don't actually care about running LOTD in general or getting the Dev Aveza in particular, and you _do_ care about having fast travel explicitly disabled, then the INI file you want is SurvivalModeImproved.ini under "Tuxborn - Settings". You can edit it in MO2 directly, or, edit it from your command line or file explorer at the following path:

`/mods/Tuxborn - Settings/SKSE/Plugins/SurvivalModeImproved.ini`

Inside that file, the very first option is the one that toggles fast travel:

`bDisableFastTravel=0`

But again: **DO NOT TOUCH THIS SETTING IF YOU WANT THE DEV AVEZA TO WORK.**

## How to handle your travel without disabling fast travel

Not disabling fast travel does present a problem for any players who might really want to run a no-fast-travel playthrough, we know! First and foremost, it does mean you'll need to simply develop the habit of not launching fast travel on your own.

But fortunately, our load order does include some additional options to travel around the map, and to make doing so in Survival Mode less onerous. These options include:

* Carriage drivers available in the smaller holds as well as the larger cities
* Ferryboat operators on the largest bodies of water (Lake Honrich, Lake Ilinalta, Sea of Ghosts, etc.)
* Gjalund Salt-Sage's ship the Northern Maiden is still available to take you to Solstheim
* The Dev Aveza and the AHO, both of which not only serve as in-character means of transport, but also as mobile player homes, which could be hugely beneficial in a Survival Mode run
* In Legacy of the Dragonborn, one of the customization options you can buy for the Safehouse is a [Teleporter](https://legacy-of-the-dragonborn.fandom.com/wiki/Safehouse_Teleporter) that will let you immediately teleport to any other city in Skyrim besides Solitude
* Major DLC-sized mods that take you out of the main Skyrim worldspace generally will have in-character means to reach them:
    * Ships at the Solitude Docks (Wyrmstooth, Midwood Isle)
    * Wagons you can take to get to your target location (Moonpath to Elsweyr, Beyond Reach)
    * Portal (such as with Gray Cowl of Nocturnal)
    * Transport machine to go back and forth between Clockwork Castle and major Skyrim locations, once you finish the Clockwork mod