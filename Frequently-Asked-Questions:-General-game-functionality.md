## "I get a mangled quest journal when I try to open the journal with the J key! What's happening?"

We use the [Quest Journal Overhaul](https://www.nexusmods.com/skyrimspecialedition/mods/141295) mod, which has a known issue with the vanilla journal trying to load if you use the J key while _also_ playing with a controller. This is called out as a New Issue on that mod's [bugs page](https://www.nexusmods.com/skyrimspecialedition/mods/141295?tab=bugs). Look for the issue reported on March 29th 2025, subject line "can't go back to the other tabs when pressing Rt (gamepad) and it is completly bugged when opening the journal by pressing J".

This issue is most likely to reproduce for PC players who are playing with a controller, since that set of players is most likely to also periodically hit keyboard keys. Handheld devices players are not likely to see this issue, unless you have a Bluetooth keyboard available and decide to hit J to load your journal. Or, in the case of the Steam Deck, if you map J to one of your back buttons. In which case, you can in fact reproduce the bug.

Since this is reported on the mod's own bugs page, it's not a Tuxborn-specific issue. Until the mod delivers a fix, we recommend that all Tuxborn players who play on PC with a controller, or who play on handhelds with a keyboard available for use when needed, avoid using the J key to launch the journal. Use your available controller buttons instead.

## "My save load times are getting longer! What's going on?"

We have a known issue with save load times getting progressively longer, between when you hit Continue on the main menu, and when your save finally loads in. This issue has reproduced on all supported platforms and profiles. But it is limited only to players running Legacy of the Dragonborn, and who specifically have started adding displays to their museums. Players who haven't launched Legacy, or who have launched Legacy but not yet added displays to the museum, should not see this issue.

The cause of this is a mod called Legacy of the Dragonborn Achievements. We confirmed that removal of this mod from the load order eliminates the problem, and also, importantly, that removal of it from the load order should not impact your save. 

Therefore, if you see this issue happening in your playthrough, the solution is to disable the mod in your MO2 prior to clicking the Run button to launch the game. You should find it in the Achievements category of the mod list. Simply uncheck the checkbox next to it, to disable it. Then load your game as normal.

We'll be removing this mod from the load order in the next Tuxborn release.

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
4. Last but not least, The Curator's Companion can has an option you can turn on which will allow you to receive perk points when unlocking achievements in Legacy of the Dragonborn. Obviously, to take advantage of this, you would in fact need to run LOTD. See the [[Frequently Asked Questions: Legacy of the Dragonborn]] page for further details on this.

## "How can I change between first and third person view?"

If you are playing on a non-BFCO profile, standard Skyrim functionality should work for this. If you are playing on a PC and using a keyboard and mouse, that means your F key. If you play with a controller on PC, or are playing on a Steam Deck or any other handheld device, click your right thumbstick.

If you are playing on a BFCO profile, the same methods should work, but you have to hold down on the key or thumbstick, rather than just clicking them. A short press will lock onto a target, a longer press will change your camera view.

## "How can I get a horse?"

The best and fastest way to get a horse quickly in the early game is to go buy a Wild Horses map from any stable master. This will cost you 250 gold. Once you have that map, then you'll get seven miscellaneous objectives to find and tame seven Wild Horses. Getting one of these is definitely better than just buying a horse directly from a stable, because all the Wild Horses are set Essential and cannot be killed.

To tame any of the Wild Horses, you simply need to try to ride them. This will usually take 2-3 tries, during which the horse will throw you off its back. Expect to see animations of your Dragonborn landing in various uncomfortable ways! Eventually, though, the horse will accept you as its rider.

The two easiest ones to find are the Red Horse just west of Whiterun, and the Dappled Brown Horse, a little ways northwest-ish from Meeko's Shack, south of Solitude. If you do a close to vanilla start, look for the Red Horse. If you do a Solitude-based start, look for the Dappled Brown Horse.

Look on the [UESP page for Wild Horses](https://en.uesp.net/wiki/Skyrim:Wild_Horse) for further info on how to find the rest of them. As that page recommends, consider using the Detect Life spell or the Aura Whisper Shout as aids to help you track down those horses.

Note that while you only need _one_ horse, if you're running Legacy of the Dragonborn, you will get an additional display in your museum for each Wild Horse you tame. And the Wild Horses map is itself a displayable artifact, as well!

It will cost you a bit of additional money if you want to register and rename your horse at a stable, or put a saddle or armor on it. But these things are optional, and can wait until you get enough extra coin.

## "Does my horse actually _need_ armor?"

If you're riding one of the Wild Horses, not really! See previous commentary re: the Wild Horses being set Essential. So armor for them would be purely cosmetic.

Note however that the two types of horse armor, Steel and Elven, _are_ displayable artifacts for the Legacy of the Dragonborn museum. So you may want to pony (aheh) up the septims for each of them, even though your horse won't actually need them.

## "How do I get my horse to stop following me everywhere? Or summon it?"

We use the Simplest Horses mod to let you manage your horse, and it has a hotkey that controls several basic functions for it. This hotkey is set to H by default.

If you use the hotkey while you are _not_ looking at your horse, it will toggle the horse between Wait and Follow. If your horse is not actually near you at the time, and you are toggling to the Follow state, this doubles as a way to summon it to you. It will run to come find you.

Note also that if you toggle to the Wait state, your horse will stay in that exact location until you either mount up and ride someplace else, or toggle it back to Follow. So if you happen to fast travel someplace else and then realize you've misplaced your horse, it might be because you told it to wait somewhere and it's still waiting. Try to toggle back to Follow to get it to come back to you. To get your horse back to you more quickly, try holding down on the H key for an immediate teleport.

If you play on a Steam Deck or other handheld, we recommend you map H to one of your available buttons. If your device is capable of letting you do so, we also recommend setting up a custom menu that you can use to include such hotkeys. Steam Deck players may wish to set up a menu to be triggered off one or the other of the Deck's two trackpads.

The hotkey can be set to something else if you prefer, on the MCM for Simplest Horses.

## "How do I dismount from my horse?"

The same way you would normally do so in vanilla Skyrim, but _hold down_ on the button or key, rather than just clicking it.

If you're on a PC and playing with keyboard and mouse, this means your E key. If you're playing with a controller or on a handheld device, this means your A button.

## "I have several horses now because I tamed all the Wild Horses! Can I manage them all?"

Simplest Horses doesn't have functionality for you to manage more than one horse at once. So if you want to tame all seven of the Wild Horses for Legacy of the Dragonborn purposes, you'll need to do a bit of housekeeping to park whichever horse you're not actively using in an easy to reach location.

See above for info about the H key. You can use that for this purpose. If you know you're going to want to switch horses, then take whatever horse you're currently using to a known location, like a stable or one of your houses. Use the H key to put that horse into a Wait state. It'll stay there until you come back and get it.

Then go find whatever horse you want to ride next, or tame the next Wild Horse if that's your objective.

If you don't take this step, then whatever horse you last rode, when you switch horses, will bugger back off to wherever it originally spawned. And if you want to switch back to that horse later, that would make it a bit of a chore to retrieve it.

## "Is there a way in Tuxborn to keep smaller sized souls from filling larger sized soul gems?"

This is standard Skyrim functionality, and not something Tuxborn is doing on its own. We don't currently have anything in our load order that would prevent a smaller sized soul from filling a larger sized soul gem, unfortunately.

Within Tuxborn's current selection of mods, you have two options for dealing with this:

1. Be selective about when you soul trap. This would require you to pay active attention to which size soul gems you're carrying. And you'd also need to only use a Soul Trap spell, or wield a weapon with a Soul Trap enchantment, when you're sure you have the necessary size soul gem to contain the soul of your target.
2. If you're willing to run the Project AHO plot, there is a side quest involved with that content that can get you access to a Dwemer automaton that has a built-in ability to charge soul gems, including ones already filled with smaller souls, up to full capacity. Information about that specific side quest can be found on [the TES Mods wiki page for Crack'n'Chirp](https://tes-mods.fandom.com/wiki/Crack%27n%27Chirp), and [the TES Mods wiki page for Project AHO](https://tes-mods.fandom.com/wiki/Project_AHO).

## "I prefer the vanilla Skyrim menu. Is there any way I can get it back?"

Yes. In the Optionals section of MO2, you should see "Main Menu" listed as the first mod there. Since it is classed as an optional mod in the load order, that means it's okay to turn it off if you so choose. Doing so will not invoke Rule 11 and void your access to Tuxborn support.

Turning that mod off will revert to the vanilla Skyrim menu on startup.