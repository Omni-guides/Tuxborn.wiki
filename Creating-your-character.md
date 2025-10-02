This page covers several recommendations for creating your character in Tuxborn.

## RaceMenu suggestions

### Loading provided presets

<details>
<summary><i>Instructions on how to load provided presets in RaceMenu...</i></summary>
<br>

Tuxborn's load order includes three different sets of pre-made presets. You should be able to get at these by using RaceMenu's UI to get to the Presets tab.

If you are a Steam Deck (or Ally or other handheld) player, or playing with a controller on PC, you should then be able to use your left stick to load the dialogue for finding the provided presets.

PC keyboard players, you should use your F5 key.

By default, the UI should take you to the correct directory immediately. You should see subdirectories that contain all three of the sets of provided presets, from Foamimi, Lamenthia, and Zooey. There are a large number of presets in each directory, so feel free to browse all of them and see if any of them are to your liking.
</details>

### Loading your own presets

If you have your own previously made preset files you'd like to use, _or_ presets acquired from other creators, this is also an option. As long as the preset file is in .jslot format, you should be able to include it in your Tuxborn files.

You will need to manually place any such files you want to use in the following path in the Tuxborn install, once it's completed:

`/mods/[NoDelete] Custom Presets Go in Here/SKSE/Plugins/CharGen/Presets`

You should place such files _before_ starting the game, so that RaceMenu will actually see them.

#### Suggested external preset packs

The following is a list of preset packs confirmed by Tuxborn players as working out of the box with the modpack. Pick and choose from these at your discretion. Tuxborn may or may not have all mods necessary in its load order to achieve the same results portrayed by the screenshots on these pages, but if it's linked here, you can assume it'll deliver at least playable results.

* [Duneborne](https://www.nexusmods.com/skyrimspecialedition/mods/92750) - An assortment of male Redguard presets
* [Duncan De la Fonte](https://www.nexusmods.com/skyrimspecialedition/mods/19946) - A Breton male preset

### Saving a new preset

Once you get your character design the way you want it, if you want to do so, you can save out a new preset with that design for later use.

Deck/Handheld/Controller players, you can do that on the RaceMenu Presets tab with your right stick.

Keyboard players should use F9 to save a new preset.

Look in this location for your newly saved preset file:

`/overwrite/SKSE/Plugins/CharGen/Presets`

It is recommended that you move or at least copy the file out of that location, to whatever other directory you like, so that you have a backup copy if you need one.

### Using Presets in RaceMenu if you want to run a BFCO profile on Deck, other handheld, or playing with controller

Players have reported issues to the Tuxborn team with the BFCO profiles behaving oddly if you want to load or save a character preset. We do not have a real fix at this time, but we _do_ have a workaround. If you're playing on a Steam Deck, try the following steps:

1. Follow the same instructions given to keyboard players in the official Readme about turning on Combat Keyboard Keys, and turning off Tuxborn Combat Controller, in the Optionals section of MO2
2. Launch the BFCO profile you want
3. Once you're in RaceMenu, you should see the same input options available to non-BFCO players for dealing with Presets, specifically:
    1. Left Stick click to load a preset
    2. Right Stick click to save a preset
4. Make whatever changes you want to your character, then proceed out of RaceMenu to the starting cell
5. As per standard instructions, wait for museum list building to complete
6. At this point, make a new save and exit the game
7. Reverse what you did in step 1, turn Combat Keyboard Keys back off, and turn Tuxborn Combat Controller back on
8. Load up your new save, and now you should be clear to enter the world

Note: at this time, to the best of our knowledge, this issue seems to be specific to the Steam Deck. PC players using keyboard or controller do not appear to be impacted. If you _are_ a PC player though and can see this issue, let us know and we'll update this info accordingly. Also let us know if you're reproing this issue, and you're on a non-Deck device such as the ROG Ally.

### Finishing and naming your character

Our main install guide already warns you about additional steps you should take to make RaceMenu work correctly if you're going to run a BFCO profile. Be sure to follow the guide's recommendations on that.

But if you're specifically playing on a Deck or other handheld, or playing with a controller on PC, please see previous section for a workaround you may need to follow to make it through RaceMenu correctly.

#### How to avoid issue with getting stuck in RaceMenu after naming your character

We've had semi-regular issues with players trying to name their characters and not actually exiting RaceMenu as expected.

At least on Deck, a way to avoid this problem is as follows:

1. When you get the input box to enter your name, you should also see the Deck's on-screen keyboard load
2. Enter your desired character name
3. Do _not_ dismiss the on-screen keyboard
4. Instead. either click on the Submit button on the on-screen keyboard, _or_ hit your right trigger button, either of these should count to submit your character name properly
5. You should then proceed out of RaceMenu and see the Pronouns dialog appear.

While you should in theory be able to dismiss the on-screen keyboard and then click on the Submit button on the dialog where you enter your character name, in actual practice, this seems to be the cause of Deck players getting stuck.

We will update this section of the page if we confirm this workaround applies on other devices, as well.

## Suggestions for character race selection

In-depth advice on what race you should play is outside the scope of this doc, but I _will_ note that the Tuxborn load order includes mods which influence racial buffs, so this may play into your build choices. Players may wish to do a little preliminary research on the following mods, to see what these buffs are:

* [Freyr - Integrated Standing Stones of Skyrim](https://www.nexusmods.com/skyrimspecialedition/mods/88043)
* [Mannaz - Integrated Races of Skyrim](https://www.nexusmods.com/skyrimspecialedition/mods/87219)

## Which combat system to use

There are two loose groups of profiles in Tuxborn's install: the profiles that use the BFCO combat system, and the profiles that do not. In the latter set, the combat system provided is Blade and Blunt.

Players not familiar with either combat system might wish to play with both sets of profiles to see which one you prefer. However, follow the recommendations on the [Save-safe](https://github.com/Omni-guides/Tuxborn/wiki/Save%E2%80%90safe) page if you want to do such testing. As that page advises, you cannot safely switch between BFCO and not-BFCO on the same save file.

Doing at least a little bit of research and/or testing of the available profiles is recommended, as this, too, may influence your build choices.

Note that BFCO is not recommended for players who prefer first-person play, and Skyrim's AI may sometimes have issues with its provided set of moves. However, if you prefer third-person play or if you are familiar with and like the combat system in Elden Ring, BFCO may appeal to you.

If you want more in-depth detail on how both systems work, here are the mods to look up on Nexus:

* [Blade and Blunt - A Combat Overhaul](https://www.nexusmods.com/skyrimspecialedition/mods/34549)
* [BFCO - Attack Behavior Framework](https://www.nexusmods.com/skyrimspecialedition/mods/117052)

## Beginning Alternate Start

Once you get out of RaceMenu, as per how Alternate Start works, you will then find yourself in a prison cell that contains a statue of Mara. You should interact with that statue to choose the start method you want.

Please note that Tuxborn's selection of Alternate Start options is smaller than the standard set. We have limited the number of available options for performance and stability reasons. What options we do include are:

### Escape My Cell

This one lets you proceed to break out of the cell you're in. Why you're in that prison to begin with could be an intriguing question to consider for your character's backstory and RP choices.

<details>
<summary><i>Strategy and spoilers for how to handle this option...</i></summary>
<br>

***

<ol>
<li>You will find yourself in the <a href="https://en.uesp.net/wiki/Skyrim:Abandoned_Prison">Abandoned Prison</a> near Fort Amol.
<li>This prison is haunted and contains several angry ghosts. They <i>will</i> kill you if they see you, and as a starting character, you will die very quickly. So your best strategy is to sneak past these ghosts.
<li>Once you lockpick your way out of your cell, you will see a short corridor that leads forward to six cells. Creep carefully forward, and grab a few potentially useful items off the nearby table.
<li>On the UESP link given here, you can find details about the layout of the place. Paragraphs four and five of the "Abandoned Prison" section of that page will give you some details on routes you can take to sneak out of the prison. Keep in mind that they're written from the standpoint of you coming into the area from the opposite direction, so take a few moments to account for that when deciding your escape route!
</ol>

***

</details>

### Arrived By Ship

This is the option you should use if you want to do the Relic Hunter start with Legacy of the Dragonborn, in which case you should choose Solitude as your destination. You can take any other option as well, if you do not want to do the Relic Hunter start.

If you choose Solitude, once you land on the docks, you should get an additional prompt asking you if you want to be the museum relic hunter. Choose whichever option you prefer.

### Patron At An Inn

This is a very easy one to take. It's a useful one to consider if you want immediate access to:

* Falkreath, to find Lucien, Auri, or Gore as followers
* Markarth, if you want to recruit Remiel
* Riften, if you want to join the Thieves Guild, or be in range of finding Xelzaz
* Riverwood, for a close-to-vanilla start
* Solitude, for quick access to the museum (maybe for a non-Relic Hunter start), if you want to do the Bards College very early, or if you want to join the Imperial Legion
* Whiterun for a close-to-vanilla start, or if you want to join the Companions
* Windhelm, if you want to join the Stormcloaks
* Winterhold, if you want to join the mage college

Keep in mind that starting in locations along the northern half of the map, or in Markarth, will put you up against opponents more likely to be challenging for starting characters. You may need extra time to equip and train your character up a bit, before trying to fight anything. Plan wisely.

It's worth considering this option if you want to do Survival Mode, just to put yourself somewhere reasonably easy to start with, and to stock up on supplies before you begin adventuring.

### Camping In the Woods

This one is good for an easy way to get near Helgen for purposes of launching the main quest. May also be appropriate if you want to play a hunter type character, or perhaps a Bosmer.

This could be a start choice for a Survival Mode run, too. You'll have a starting camp, a campfire if the weather is poor, and enough gear on you that you should be able to hunt for food.

### Shipwrecked Off the Coast

This one can be challenging. If you choose this start, you will spawn in the Wreck of the Skinny Horker, which went down in the Sea of Ghosts roughly at the center of the very top of the map. You will need to find your way out of the shipwreck, and this will require you to dive a time or two before you can finally find a hole in the hull large enough to escape through. Be sure to take any items you can find as you flee.

Once free of the wreck, you will be in visual range of the ruin Yngvild. Depending on which direction you decide to take to get back to shore, you may also be within range of the island where Warden of the Coast takes place. If you go ashore onto that island, though, you most likely will not be able to do anything of interest--that mod requires you to play up through The Way of the Voice before its quest will launch.

If you take this start, and you intend to use Starfrost to play Survival Mode, you might wish to adjust its settings to your liking before you leave the chargen cell, to reduce the risk of hypothermia as you try to swim to safety!

<details>
<summary><i>Strategy suggestions for if you take this start...</i></summary>
<br>

***

<p>Depending on which direction you swim, you may also come ashore near a spot of vanilla content: <a href="https://en.uesp.net/wiki/Skyrim:Hela%27s_Folly">Hela's Folly</a>. This is a spot you'd only normally need to visit if you get the Dark Brotherhood quest to assassinate Deekus, or in some cases, to find the Helm of Winterhold for Jarl Korir. Deekus is only level 4, so if you're feeling particularly hostile, you might consider taking him out as a source of immediately accessible gear. But he will be higher level than you still, so he may be a little hard for you to kill.</p>
</details>

***

### Attacked and Left for Dead

This one is likewise challenging. You can spawn in a large variety of places all over the map, including Solstheim. So you may need to run at top speed for the nearest known settlement!

But this one, and the previous, are potentially fun to consider for inventing a backstory for your character.

<details>
<summary><i>Strategy and spoilers for if you spawn near Steamcrag Camp in Eastmarch...</i></summary>
<br>

***

<ol>
<li>You'll be very near the wrecked wagon that normally appears in vanilla Skyrim at this location. In Tuxborn's load order, since we're running Interesting NPCs, there will be a seemingly wounded Khajiit by that wagon.
<li>I say seemingly, because she is of course setting a trap for unwary travelers, and she <i>will</i> attack you. And she is likely to kill you very quickly, since you're a starting character.
<li>However, you are also very near to the giant camp. So a handy way to deal with this Khajiit is to run over near the giant camp and get the giant's attention! Then turn around and run in <i>any other direction</i>, to get out of the giant's way.
<li>Let the giant kill the Khajiit <i>for you</i>. Then wait for the giant to stomp off about his business, loot the Khajiit's body, and voila, you have gear.
</ol>

***

</details>

<details>
<summary><i>Strategy for if you spawn on Solstheim...</i></summary>
<br>

***

<ol>
<li>Depending on where you are on on the island, make a mad dash for Raven Rock or the Skaal village, whichever one is closer.
<li>It is very likely you'll get killed by something, bears or nix-hounds or even ash spawn. If you haven't turned off Shades of Mortality, this will also mean you'll take the nerf off that mod's death mechanic, and you'll need to either get potions of Cure Disease to fix it, or else find somewhere safe to sleep it off.
<li>Do anything in your power to get gear ASAP, as you won't have much on you.
<li>If you have the coin for it, consider recruiting Teldryn Sero as a follower at the Retching Netch, because he <i>will</i> help keep you from getting killed. He'll be the fastest follower you can acquire on Solstheim.
<li>Do any favor quests you can find to raise coin. Also, hunt around the shore for any black pearls you can find, because those are expensive and easy to sell to get coin fast!
<li>Get back to the Skyrim mainland ASAP, once you have enough coin to pay for passage back to Windhelm.
</ol>

***

</details>

## How long you should wait in the starting cell

We mention this on the main starting guide, but I'm going to call it out again here because it's important.

Initial startup of the game needs to take several extra minutes to generate a bunch of lists used by Legacy of the Dragonborn. We strongly recommend that you hang out in the starting cell until you receive the alert that the list generation is complete. The alert you're looking for will read:

`Museum list building complete.`

And you actually do need to dismiss this alert, so you can't miss it. So hang out in the starting cell until you can see and dismiss this alert. Then you should be able to use the bed in the cell to proceed with your chosen start option, or, lockpick your way out of the cell if you want to go that route.

## Credits

Thanks to the following players on #txbn-general:

* TSP, for commentary on BFCO
* LilBeee, for corrections on how the Shipwrecked Off the Coast Alternate Start works
* HardenedSteel, for recommending the Duneborne preset pack
* F0R35TS, for confirming functionality of the Duncan De la Fonte preset