## "I get a mangled quest journal when I try to open the journal with the J key! What's happening?"

We use the [Quest Journal Overhaul](https://www.nexusmods.com/skyrimspecialedition/mods/141295) mod, which has a known issue with the vanilla journal trying to load if you use the J key while _also_ playing with a controller. This is called out as a New Issue on that mod's [bugs page](https://www.nexusmods.com/skyrimspecialedition/mods/141295?tab=bugs). Look for the issue reported on March 29th 2025, subject line "can't go back to the other tabs when pressing Rt (gamepad) and it is completly bugged when opening the journal by pressing J".

This issue is most likely to reproduce for PC players who are playing with a controller, since that set of players is most likely to also periodically hit keyboard keys. Handheld devices players are not likely to see this issue, unless you have a Bluetooth keyboard available and decide to hit J to load your journal. Or, in the case of the Steam Deck, if you map J to one of your back buttons. In which case, you can in fact reproduce the bug.

Since this is reported on the mod's own bugs page, it's not a Tuxborn-specific issue. Until the mod delivers a fix, we recommend that all Tuxborn players who play on PC with a controller, or who play on handhelds with a keyboard available for use when needed, avoid using the J key to launch the journal. Use your available controller buttons instead.

## "My save load times are getting longer! What's going on?"

We have a known issue with save load times getting progressively longer, between when you hit Continue on the main menu, and when your save finally loads in. This issue has reproduced on all supported platforms and profiles. But it is limited only to players running Legacy of the Dragonborn, and who specifically have started adding displays to their museums. Players who haven't launched Legacy, or who have launched Legacy but not yet added displays to the museum, should not see this issue.

The cause of this is a mod called Legacy of the Dragonborn Achievements. We confirmed that removal of this mod from the load order eliminates the problem, and also, importantly, that removal of it from the load order should not impact your save. 

Therefore, if you see this issue happening in your playthrough, the solution is to disable the mod in your MO2 prior to clicking the Run button to launch the game. You should find it in the Achievements category of the mod list. Simply uncheck the checkbox next to it, to disable it. Then load your game as normal.

**!!! This mod has been removed from version 1.1 of Tuxborn, so only players with active playthroughs on 1.0 or 1.0.1 need to worry about this. However, all players who intend to maintain playthroughs on those versions, even though 1.1 is now available, should disable Legacy of the Dragonborn Achievements in MO2 if you haven't already! !!!**

## "My game keeps crashing every time I use the console on the Steam Deck! What can I do about this?"

Unfortunately, this is a known issue with Skyrim in general on the Deck, and is not specific to Tuxborn. This is a thing that Bethesda will have to fix, there is very little Tuxborn can do about this.

This issue is known to happen regardless of how you actually interact with the console: whether by typing directly on the touchscreen, or by using your sticks and trigger button to select characters that way. Once you actually try to enter a console command, that's the point of failure that invokes the crash.

Some known workarounds are described in [this YouTube video](https://www.youtube.com/watch?v=Km5ZJ2fAzC8) and on [this Reddit thread](https://www.reddit.com/r/SteamDeck/comments/18cyrzt/skyrim_console_commands_steam_deck_keyboard/).

The Reddit thread also links to [this Steam Community post](https://steamcommunity.com/app/489830/discussions/0/4034726433734168392/) that describes an enchanter table workaround. This workaround has been confirmed as working by Tuxborn players, so try that one first. Note that you will need to do this at the start of every play session, because the workaround will _not_ persist across sessions! Or at the very least, you should do this workaround before trying to open your console.

But honestly, your best solution for this as of this time is going to be to get a keyboard for use with your Deck. You should be able to connect one via USB, _or_ via Bluetooth, whatever is most convenient for you.

If you're going to mod at all on a Deck, having an actual keyboard will make it much easier. Even if the console doesn't crash your game, it's really awkward to try to type things into it with the on-screen keyboard taking up half the screen. And never mind trying to use the additional console features to scroll back through long command output! If you have a physical keyboard, that will free up your entire screen for your review when doing console work.

Talk to Annathepiper if you'd like a recommendation for a keyboard to look for.

## "All of a sudden I can't activate anything! Can I fix this?"

This is a known issue, and can basically happen with anything you'd normally interact with by activating it: crafting stations, forges, carriages, etc. It appears to be an issue related to animations.

Fortunately, there is an easy workaround. Unsheathe your spells/weapons (whatever you have wielded), and then sheathe again. You may need to do this a couple of times, and you may find it works better if you temporarily look away from whatever you were trying to interact with.

## "What ways are available in Tuxborn to respec my character?"

### Ways to change your character's appearance

As of release 1.0.1 these methods of changing your appearance exist:

1. The Face Sculptor in the Ragged Flagon, in Riften, which will cost you gold. She is vanilla content, although we are running a mod that alters her a bit and lets you buy two tiers of overhaul from her.
2. There is a machine on board the AHO, the Dwemer airship you can get as a reward for running the Project AHO plot. This machine functions very similarly to the Face Sculptor, but would require you to run that plot to get it. On the upside, it's free.
3. The Abamath Residential District in the mod Carved Brink includes a Magic Mirror, which also functions very similarly to the Face Sculptor. In release 1.0.1 it is disabled, but we will re-enable it in a future release. See below for more info on this.
4. As a very last resort, the console command "showracemenu" will bring up the RaceMenu UI.

Lastly, note that using any of these methods to alter your character's appearance will _also_ re-launch the Pronouns mod, which normally only launches at character creation. Since Pronouns does allow you to change your pronouns mid-game in the MCM, doing so again here should _in theory_ not cause any issues. However, if you do change your pronouns at this point, please report any subsequent issues you see in #txbn-support.

#### !!! IMPORTANT WARNING RE: CHANGING YOUR CHARACTER'S APPEARANCE VIA ANY KNOWN MEANS !!!

The reason the Magic Mirror was disabled is because we discovered a bug that we thought _at first_ to be specific to that mod. We later discovered the same bug reproduces on board the AHO, and even with the Face Sculptor. So the bug actually rests with the UI of RaceMenu itself.

The bug is that even though the Race menu is _supposed_ to be disabled when you change your character's appearance at any time after game start, you can still see it when you cycle through the available tabs in the UI. Specifically, you will not see the Race tab header along the top of the UI; there will be a bit of a space where it normally appears during chargen on startup. But the actual menu is still accessible, and you can see it if you just tab through the various options in the UI!

We are investigating a fix for this for future releases, and this will hopefully involve properly disabling that menu. The Magic Mirror will be reactivated, which will restore it as an option for altering your appearance. But for now, we cannot state this strongly enough:

**!!! DO NOT TRY TO CHANGE YOUR CHARACTER'S RACE AFTER INITIAL STARTUP. THIS CAN HAVE GAME-BREAKING CONSEQUENCES. !!!**

We cannot fix your game for you if you try to set your race to something else, and anything goes haywire as a result. So _do not do this_.

### Ways to change your character's skills

There are three known ways to change your assigned perks on your skill trees in Tuxborn:

1. Running all of Dragonborn will give you access to a Black Book that will bring up your skill trees on demand, and let you reassign perks on them as you desire. However, getting access to this Black Book does require you to run all of Dragonborn. Note that as per standard Dragonborn functionality, you do have to spend dragon souls, one per skill tree, to be able to change perks.
2. Running Legacy of the Dragonborn in far enough will eventually get you to a point where you are asked to help build a planetarium in the museum. Once you get far enough in LOTD's plotline, you can acquire a control cube for this planetarium, which will give you access to your skill trees as well. Disadvantage: you do have to get fairly far in on LOTD's plotline before you can do this. Advantage: does not require you to be on Solstheim to work. You just have to visit your museum.
3. Depending on your plot choices in Vigilant, you may also trigger a third way to respec your character. We will _not_ go into detail on this, because spoilers. Suffice to say that since this depends upon your plot choices, it is not a guaranteed means to respec.

### Ways to get additional perk points

Tuxborn does not at this time include any standalone mod that allows you to gain extra perk points regularly, such as by trading in dragon souls. 

There are, however, a few ways through which you can acquire extra perk points as part of the functionality of other mods. These are:

1. The Artificer mod in our load order changes the Oghma Infinium to grant you two perk points. As per vanilla Skyrim behavior, you can get this benefit only once, as the book will disappear once you read it.
2. If you are playing a Redguard, then the Freyr mod allows you to take the power Jinniya of the Lamp at the Shadow Stone. This grants you the ability to make periodic wishes, which include the ability to pick up additional perk points.
3. If you are playing an Imperial, the Mannaz mod allows you to get two extra perk points to spend to start with.
4. If you complete the main quest for Midwood Isle, two perk points are included in your quest rewards for that.
5. Last but not least, The Curator's Companion can has an option you can turn on which will allow you to receive perk points when unlocking achievements in Legacy of the Dragonborn. Obviously, to take advantage of this, you would in fact need to run LOTD. See the [[Frequently Asked Questions: Legacy of the Dragonborn]] page for further details on this.

## "How can I change between first and third person view?"

If you are playing on a non-BFCO profile, standard Skyrim functionality should work for this. If you are playing on a PC and using a keyboard and mouse, that means your F key. If you play with a controller on PC, or are playing on a Steam Deck or any other handheld device, click your right thumbstick.

If you are playing on a BFCO profile, the same methods should work, but you have to hold down on the key or thumbstick, rather than just clicking them. A short press will lock onto a target, a longer press will change your camera view.

## "Is there a way in Tuxborn to keep smaller sized souls from filling larger sized soul gems?"

This is standard Skyrim functionality, and not something Tuxborn is doing on its own. We don't currently have anything in our load order that would prevent a smaller sized soul from filling a larger sized soul gem, unfortunately.

Within Tuxborn's current selection of mods, you have two options for dealing with this:

1. Be selective about when you soul trap. This would require you to pay active attention to which size soul gems you're carrying. And you'd also need to only use a Soul Trap spell, or wield a weapon with a Soul Trap enchantment, when you're sure you have the necessary size soul gem to contain the soul of your target.
2. If you're willing to run the Project AHO plot, there is a side quest involved with that content that can get you access to a Dwemer automaton that has a built-in ability to charge soul gems, including ones already filled with smaller souls, up to full capacity. Information about that specific side quest can be found on [the TES Mods wiki page for Crack'n'Chirp](https://tes-mods.fandom.com/wiki/Crack%27n%27Chirp), and [the TES Mods wiki page for Project AHO](https://tes-mods.fandom.com/wiki/Project_AHO).

## "I prefer the vanilla Skyrim menu. Is there any way I can get it back?"

Yes. In the Optionals section of MO2, you should see "Main Menu" listed as the first mod there. Since it is classed as an optional mod in the load order, that means it's okay to turn it off if you so choose. Doing so will not invoke Rule 11 and void your access to Tuxborn support.

Turning that mod off will revert to the vanilla Skyrim menu on startup.

## "I would like to play Tuxborn on two different devices! Can I use the same save?"

Yes, but you will have two major considerations:

1. Which profiles to use
2. How to move the save files back and forth

Consult the [[Save‐safe]] page for information on which profiles are compatible with each other, and which can therefore be used for the same save files. Pick whichever profiles work best for the devices you want to play on. This could mean using Desktop profiles on two different computers, or maybe Desktop + Handheld if one of your devices is a ROG Ally or other non-Steam Deck handheld.

Also, be aware that you will need to copy not only the .ess files generated by Skyrim, but _also_ the .skse files generated by the mods in Tuxborn's load order. If you don't copy the .skse files as well, you will be at risk of losing important data for the mods in Tuxborn's load order to work! This has been reported before as an issue with Static Skill Leveling in particular.

Copying files manually is certainly an option, and there's no reason not to do that if that's fastest and most convenient for you.

But if you would like to consider options to let you do this automatically rather than manually, Annathepiper has a couple of unofficial guides for methods you can try. Here are links to the relevant posts on Anna's blog:

* [HOWTO: Sync Skyrim saves between devices](https://skyrim.annathepiper.org/2025/03/14/howto-sync-skyrim-saves-between-devices/)
* [HOWTO: Use Syncthing to sync between devices](https://skyrim.annathepiper.org/2025/05/21/howto-use-syncthing-to-sync-between-devices/)

(DISCLAIMER: These two links are _not_ officially supported Tuxborn content, they are Anna-supported content. So if you have questions about the links, please talk to Annathepiper on the Discord, or drop comments on her blog.)

## "I'm playing a female character in first person, and her hands look really blocky at the wrists when I unsheathe a weapon or spell! Can I fix this?"

Known issue, and not one we can easily fix, unfortunately. We've had reports of this on multiple races, so it's not limited to female characters of any specific race.

Recommended way to deal with this is to get your character gloves, bracers, or gauntlets, which will at least hide the issue.
