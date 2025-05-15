This page covers general Frequently Asked Questions not covered by other guides pages. A _lot_ of topics are covered on this page, so we've made the various sections collapsible to manage the length of the page. Scroll down the list of topics and click on the arrow by the one you're interested in to read more.

## Main quest
<details>
<summary>Frequently Asked Questions about Skyrim's main quest...</summary>
<h3>"Can I play Tuxborn without being the Dragonborn?"</h3>

<p>Technically, yes. But be aware that several of our mods actively expect you to be the Dragonborn. And at minimum, to play through the main quest up through finishing The Way of The Voice. So if you don't launch the main quest, you'll be blocked out of some content, and other content may make much less narrative sense even if you can launch it.</p>

<p>Thus, playing without ever launching the main quest is not recommended. For some additional recommendations on when to start the main quest, consult that section of the [[Starting recommendations for character generation and main quest]] page.</p>

<h3>"If I can't really avoid running the main quest, can I at least delay it?"</h3>

<p>Yes. Given that Tuxborn does raise the general difficulty level of the game, this might even be desirable. You might want to doublecheck what mods you're interested in require you to run through The Way of the Voice, and what their other requirements are, and take that into account as you plan your playthrough. See the [[Starting recommendations for character generation and main quest]] page for tips on levels for running Bleak Falls Barrow and fighting Mirmulnir, and also the [[How to start various quests in Tuxborn]] page, for further details.</p>
</details>

## Anniversary Edition content changes
<details>
<summary>Frequently Asked Questions about Anniversary Edition content...</summary>
<h3>"What mods are you running that change the Anniversary Edition/Creation Club content?"</h3>

<p>We're running a few mods that have a lot of impact on various parts of the Anniversary Edition. The most significant one of these is Rebalancing Anniversary Edition, which changes the level requirements for a <i>lot</i> of the AE content, and in a couple of cases adds other requirements as well. Anything that the RAE mod impacts can generally be adjusted in its MCM, on the Mod Configuration menu in your game. The overall goal of this mod is to do exactly what it says on the tin: add a bit of balance to the AE content, and spread it out some so that you don't front-load your playthrough with a lot of high-level stuff.</p>

<p>In short, if something you're familiar with in Anniversary Edition content isn't behaving the way you expect it to, the RAE mod is probably responsible. There <i>are</i> exceptions to this, though, as noted below.<p>

<h3>"But I <i>want</i> the high level stuff!"</h3>

<p>We hear you. It <i>is</i> shiny stuff. If you want to revert any part of RAE's changes back to original AE requirements, review its MCM and adjust settings accordingly.</p>

### "Why can't I run the plot to get Hendraheim yet? I wanted that for one of my first houses!"

Hendraheim's plot launch is delayed in our load order to level 25, due to RAE.

### "Why can't I get into Myrwatch? I have the Flames spell!"

RAE changes the access to Myrwatch. In addition to having the Flames spell, the seal on the entrance also now checks how much Magicka you have. It won't let you in unless your Magicka is at least 350.

### "Why is the family at Goldenhills Plantation still alive?"

We're running the CC Farming mod which significantly changes the plot surrounding Goldenhills Plantation. See the [[Player homes available in Tuxborn]] page and the [[How to start various quests in Tuxborn]] page for additional details.

### "I wanted to run the In the Shadows plot, but Proventus doesn't have a prompt for it!"

RAE makes two changes to this: it wants you to finish the Thieves Guild plotline first, _and_ it sets a level requirement. Either or both of these can be adjusted in the MCM.

### "I ran In the Shadows, but got a Bow of Obfuscation instead...?"

This is because of Legacy of the Dragonborn's patches. Legacy has its own version of the Bow of Shadows, so it swapped out the one given at the end of the AE plot for a renamed artifact. The Bow of Obfuscation will still function as per the AE version of the Bow of Shadows. But if you want the artifact actually named Bow of Shadows, you'll need to run LOTD and get fairly far into its plotline in order to get that version of the bow. Note also that LOTD's version of the Bow of Shadows does behave slightly differently than the AE bow, so even if you have both of them, they are not identical. Also, both should be displayable in the museum.

### "Why can't I find the Studded Dragonscale Armor at Yorgrim Overlook? I launched the plot!"

RAE makes it so that you have to be at least level 50, _and_ have Dragon smithing unlocked, in order for the armor to actually spawn.

### "I wanted to run the Sunder & Wraithguard quest, but can't find it."

That quest is disabled in our load order by Legacy of the Dragonborn patches, and because we have the Tools of Kagrenac mod in our load order as well. So if you want Sunder and Wraithguard, you'll need to run the Tools of Kagrenac mod.

### "I ran The Gray Cowl Returns, but didn't get the Gray Cowl of Nocturnal at the end, what happened?"

We have the 10th anniversary edition of the Gray Cowl of Nocturnal mod, and patches that make that version of the Gray Cowl take precedence over the one that appears at the end of the AE plot. Run the mod plot to get the Gray Cowl.
</details>

## What's in the load order for Tuxborn 1.0.1

All players should be advised that while there is [a page for Tuxborn](https://loadorderlibrary.com/lists/tuxborn) on loadorderlibrary.com, that link is for the 0.5.2 version of the load order, and is therefore out of date.

That site is broken for the moment and users cannot log into it, so Ouroboros and Omni have not been able to upload our listing there. The dev for the site is working on a complete rewrite, according to [this issue reported on Github](https://github.com/phinocio/loadorderlibrary-frontend/issues/23). When the site is available again, we'll be able to update our listing there.

In the meantime, the most definitive source of truth for what's in our load order is our [Changelog](https://github.com/Omni-guides/Tuxborn/blob/main/Changelog.md). You can still refer to the loadorderlibrary.com link for much of Tuxborn's content, but anything on it should be cross-checked against the Changelog to confirm if it's still in the list.

## Tuxborn content changes between 0.5.2 and 1.0.1

Tuxborn's current version is 1.0.1. If you last played Tuxborn on version 0.5.2, here's an overview of the content changes between the two versions.

<details>
<summary>Overview of changes between the two major public versions of Tuxborn...</summary>
<h3>Restructuring of the available setup profiles</h3>

Tuxborn 1.0.1 has a different arrangement of profiles available for players to choose from. There are still two major groups, one for the BFCO combat system and the other that uses Blade and Blunt. However, inside each of those groups, the previous CS profiles have been removed. Instead of a separate CS profile, the two groups now include a Desktop, a Handheld, and a Deck profile.

All profiles have Community Shaders.

See the [[Save‐safe]] page for further information on which of these profiles are save compatible with each other.

<h3>Performance improvements in Legacy of the Dragonborn museum for Steam Deck players</h3>

Solving this issue was the big motivator for rearranging the profiles in MO2. Steam Deck playes should explicitly use the Deck profiles, as those have a somewhat reduced load order to improve performance on that device, particularly when visiting the museum in Legacy of the Dragonborn. Players that use other handheld devices such as the ROG Ally can use the Handheld profile, which has the same mod set as Desktop.

Steam Deck players should not try to run the Handheld profile unless they are specifically wanting to use the same save file on a Tuxborn setup on a computer. If you <i>do</i> plan to do that, we recommend that you save all museum activity for your computer. Anything outside of the LOTD museum, and probably also out of Solitude in general, should be safe to play on the Deck even with the Handheld profile. But prior museum/Solitude performance issues will probably still happen on the Deck with the Handheld profile.

<h3>New quest content</h3>

The following new quest mods were added:

* Sleepwalking Into a Nightmare
* Final Farewell
* The Thrassian Scare
* 10th Anniversary edition of The Gray Cowl of Nocturnal

### Changes in followers

The following new followers were added:

* Katana, and her associated NPCs who can also follow you, Megara and Shale
* Melana
* Jesper the Whiterun guard

These followers were removed due to their mods being removed from Nexus:

* Eris
* Nessa

### Update of mod versions

All previously existing mods that were in 0.5.2 and have carried over to 1.0 should be updated to most recent versions.

### Changes in mods that alter Skyrim mechanics

* Honed Metal was removed
* Deadly Dragon was replaced by Dragon War
* Nether's Follower Framework was swapped out for Underwhelming Multiple Followers (UMF)
* Vokrii was replaced by Adamant
* Skyrim is Luminous was dropped
* Amethyst, Amethyst Plus, and KreatE were replaced by Azurite Weather and Seasons

### Removal of Alternate Start: Live Another Life Voice Pack

Since the ASLAL voice pack vanished off of Nexus, Tuxborn had to account for its absence in the release of a new test build. Alternate Start itself is still in place, it's just the additional voice pack that was missing.

The voice pack was adding voiced lines in two different situations:

1. If you talk to an innkeeper to get the pointer to go to Helgen to check out the Imperial activity there
2. If, after arriving in Helgen and seeing Alduin torch the place, you decide to go find Hadvar or Ralof in the cave

Without the voice pack, the NPC dialogue is silent, so you won't be able to see what the characters say unless you have subtitles turned on.

However, neither of these scenarios is actually critical, you can skip both of them and avoid the problem entirely. If you're playing Legacy of the Dragonborn and you do the Relic Hunter start, the initial fetch quest to bring Auryen some relics will give you an excuse to go to Helgen anyway. And, you also have the option of just going straight to Riverwood to warn them about the dragon attack, you don't actually have to go find Hadvar or Ralof.

(If you're playing LOTD and you do NOT do the Relic Hunter start, you'll still need to head to Helgen on your own to trigger Alduin's attack. Whether you bother to talk to an innkeeper to get the prompt about this is up to you.)

So basically you either a) need to have subtitles on, at least long enough to get through the bits without voiced lines, or b) just skip those bits. Do whichever you prefer.

### Wintersun replaced by Pilgrim

Tuxborn 0.5.2 and the first of the two public 1.0 test builds had Wintersun. However, we swapped to Pilgrim for the final release. So we're swapping from Enarim's religions mod over to Simonrim's, instead.

Players familiar with Wintersun and _not_ familiar with Pilgrim should now brush up on the latter.

The first main difference between Wintersun and Pilgrim is that Pilgrim doesn't require you to regularly pray in order to maintain favor with your god. Nor do you have to commit to following a specific god. Instead, blessings from shrines are powered by the Pilgrim perk in Restoration, or the Cultist perk in Conjuration. Choose wisely. Prayer _does_ still exist, but instead of bumping favor with a specific god, it refreshes the blessing you got from the last shrine you prayed at.

And a second, very important difference is, Pilgrim removes the ability of shrines to cure diseases! You _must_ seek out or make Potions of Cure Disease to handle your disease curing needs. The mod does, however, add additional priest vendors in the five major cities, to sell such items and other things useful for healing and restoration.

Anyone playing LOTD in this load order, take note that the switch to Pilgrim means we lose the displays added by Wintersun to the museum. There is apparently an equivalent patch for Pilgrim, but that's not currently in the Tuxborn load order. 

### QuickLoot

1.0's load order includes a mod called QuickLoot, which lets you, as you might expect from the name, loot stuff more quickly. This includes chests and other containers, as well as corpses. If you roll your crosshair over something lootable, you should see a little popup appear showing you all the various things you can loot. Note that if a chest is locked, you won't see this popup until you unlock the chest.

Steam Deck players or PC players who use a controller, you can use your DPad buttons to navigate up and down the list in the popup if you don't want to just take everything.

QuickLoot has been mostly stable in the test build, but I've reported one instance of it causing a crash when trying to loot a chest I'd tried to unlock in the worldspace for Carved Brink. So anyone running the test build is advised to be on the lookout for any similar issues, and report them to the support channel if you see them.

### Shades of Mortality

We added an optional death mechanics mod to the Tuxborn load order, called Shades of Mortality. Since this is a significant change to how death works for the player, Shades of Mortality has a section to itself on this page. Scroll down to that section for more details. 

### Hotfix for 1.0.1

Shortly after 1.0 was officially released, we had to put out a hotfix to fix a crash in the BFCO profiles that could reproduce when the player was fighting Falmer.
</details>

## Legacy of the Dragonborn 
<details>
<summary>Frequently Asked Questions about Legacy of the Dragonborn...</summary>
<h3>"I've never run Legacy of the Dragonborn before. What's this mod about?"</h3>

Legacy of the Dragonborn adds a museum to Solitude, and has the following notable features:

* A museum to Solitude that you can use to display your loot and artifacts acquired through the course of your playthrough, including places to display items from several of the other mods in our load order
* Its own multi-part questline, which proceeds as you fill your museum with displays
* Several NPCs you'll work with as the museum develops
* A player home attached to the museum, with a full suite of crafting stations, as well as its own custom storage system accessible from elsewhere in the game
* Bundling with Moonpath to Elsweyr
* An airship, the Dev Aveza, which you'll receive after running Moonpath to Elsweyr
* A wide variety of artifacts brought in from previous Elder Scrolls games

### "I want to run Legacy of the Dragonborn, but I'm concerned about its performance. How does it perform in Tuxborn?"

Legacy of the Dragonborn performance is a top goal of this modpack, and we have curated the load order with that goal explicitly in mind. It should perform well on all of our supported platforms, especially the Steam Deck. As part of our first formal release, we playtested LOTD up through 300 displays in the museum, and running the Night At the Museum quest. We're reasonably confident of its stability.

So don't be afraid to give it a try! But also, if you do run into performance issues, _please inform us_, so that we can work to address them for a future release.

For best Steam Deck performance, we recommend that Deck players choose the Tuxborn - Deck or TuxBFCO - Deck profiles.

### "Do I have to run Legacy of the Dragonborn in Tuxborn? What will I miss if I don't?"

LOTD is a core feature of our modpack, but it is _not_ required. If you don't take direct steps to launch Legacy of the Dragonborn yourself (such as via the Relic Hunter Alternate Start), Auryen, the museum curator, will send you a letter inviting you to contact him if you sell any item displayable at the museum to any merchant. You are, however, free to ignore this if you don't want to play the mod.

LOTD is almost entirely self-contained, aside from its support for many other mods to give them display space in the museum. So aside from the features listed above, the only other thing you'd miss out on by not running it is additional commentary available through two of the followers in our load order: the modded Lydia, and Remiel.

### "How do I start Legacy of the Dragonborn?"

We cover this on the [[How to start various quests in Tuxborn]] page.

### "How do I get the Safehouse?"

Consult the Safehouse section of the [[Player homes available in Tuxborn]] page.
</details>

## Carved Brink
<details>
<summary>Frequently Asked Questions about Carved Brink...</summary>
<h3>"Why don't the Blacksmith's and Enchanter's Powders actually fortify Smithing and Enchanting?"</h3>

Because of the Simonrim mods in our load order. The buffs granted by these powders have been patched to align with the removal of Smithing and Enchanting buffs from almost all sources. The patch just didn't happen to rename the powders in question.

### "Why isn't the Magic Mirror in the Abamath Residental District working?"

It is disabled in the Tuxborn load order on the grounds that it actually lets the player change their character's race, which can have game-breaking consequences. There are other less dangerous ways to alter your character.
</details>

## Other mods
<details>
<summary>Frequently Asked Questions about other mods...</summary>
<h3>"I don't see my favorite mod that does (fill in the blank) in your load order. Can I add it?"</h3>

Please be aware that if you make any of your own changes to the modpack, our devs' policy is that this will void your access to official support from them if you run into any trouble. Players who wish to make any of their own changes to the Tuxborn modpack are therefore asked to direct any questions about that to the #modlist-modifications channel on our Discord.

If you're okay with this, then sure, add whatever you like. This is not recommended, however, for players new to modding in general, or new to using Wabbajack and Mod Organizer 2 in particular.

### "What quest mods do you have in your load order?"

Quite a few. Legacy of the Dragonborn is our centerpiece, but we include several other quest mods both large and small. Our [Load Order Library](https://loadorderlibrary.com/lists/tuxborn) has not yet been fully updated to match our release version, but in terms of the large and small quest content mods, it is essentially accurate. Bookmark that page for later, so you'll see when it's updated to match our release build.

### "I want to play Moonpath to Elsweyr, but I don't see it in your load order...?"

Moonpath _is_ actually in our load order, but not as a standalone mod. It's included with Legacy of the Dragonborn, as noted above. You'll need to run LOTD if you want to run Moonpath.

### "I don't like the Clockwork mod in your load order. Do I have to play it?"

This mod auto-starts, and there's no way around that. You'll be attacked out of the blue by an NPC named Isidor at level 5. He'll have a note on him from another NPC named Camilla (not the one in Riverwood, an NPC unique to this mod).

You'll get an objective to read that note. If you do, you'll get the objective to go find the ruins that will lead you to the Clockwork worldspace.

But if you don't want to play the mod, you should either just not read the note, or disregard the objective to go find the ruins if you forget and read the note anyway. Unfortunately we do not have a way for you to cancel or hide either of those objectives once you have them, sorry.

### "I'm not a fan of some other mod in your load order. Do I have to play it?"

Some of our mods will not start automatically, and therefore they are easy to avoid if you don't want to run them. Mods known to be in this category are:

* Carved Brink
* Falskaar
* Project AHO
* The Wheel of Time

Others do have automatic starts (such as Clockwork, noted above). As with Clockwork, we do not have a way for you to avoid those starts. Our best recommendation for you at this time is to not play past the automatic start point. In some cases, this will simply mean ignoring a courier or other messenger that comes looking for you. In others, it may mean you'll have to play through an initial scene or confrontation.

Either way this will, unfortunately, mean you'd have a permanently unfinished objective in your journal, and we do not have a way for you to hide or remove an unfinished objective at this time.

Mods known to be in this category are:

* Beyond Reach
* Clockwork
* Glenmoril
* Legacy of the Dragonborn
* Meridia's Order
* Midwood Isle
* Moon and Star
* Vigilant
* Warden of the Coast
* Wheels of Lull
* Wyrmstooth
</details>

## Armor and weapons
<details>
<summary>Frequently Asked Questions on armor and weapons...</summary>

<h3>"What custom armor and weapons are available in Tuxborn?"</h3>

Have a look at the [[Armor and weapons available in Tuxborn]] page.

### "Is there a way to hide my helmet in Tuxborn?"

Not at this time.

### "Is there any way for me to get Katana's rifle to use as my own weapon?"

No, unfortunately. The author of Katana's mod calls this out explicitly on the [FAQ article](https://www.nexusmods.com/skyrimspecialedition/articles/5553) for the [mod page on Nexus](https://www.nexusmods.com/skyrimspecialedition/mods/69622). 

### "Are there any other types of gun available in Tuxborn?"

The only other known gun-type projectile weapons in the modpack are related to the Glenmoril mod. 

</details>

## Followers
<details>
<summary>Frequently Asked Questions on followers...</summary>

<h3>"What custom followers are available in Tuxborn?"</h3>

We have an overview of followers on the [[Followers available in Tuxborn]] page.

### "Auri's mod page says the marker for her pod should be on my map, but I don't see it. How can I find her pod?"

Our load order means that the marker for her pod will not be auto-discovered. For pointers as to how to find her, look at the Auri section of the Followers link given above.
</details>

## Player homes
<details>
<summary>Frequently Asked Questions on player homes...</summary>

<h3>"What player homes are available in Tuxborn?"</h3>

We have a running list on the [[Player homes available in Tuxborn]] page.
</details>

## Shades of Mortality
<details>
<summary>Frequently Asked Questions on why you turn into a ghost when you die, and the Shades of Mortality death mechanics mod...</summary>
<h3>"Why do I keep turning into a ghost every time something kills me?"</h3>

This is because Tuxborn includes a death mechanics mod called Shades of Mortality. Its main impact is that any time you receive a killing blow, instead of actually killing you, it will turn you ethereal for a few seconds and also drop a significant debuff on you that'll nerf your health, magicka, and stamina regeneration rates. It'll also cut down on the amount of damage you're able to do when you come back from being ethereal.

This mod is considered optional in the Tuxborn load order. So if you decide you don't like it, it's safe to disable it in MO2. Just make sure you don't have its effect active on you first. Doublecheck your list of active effects to be sure. If you don't see the "Death's Grip" effect, you're clear to disable the mod.

### "How can I get rid of the nerf from Shades of Mortality?"

The nerf from Shades of Mortality is _not_ permanent, but it won't go away on its own, you have to cure it. There are two ways to do this:

1. Quaff a Cure Disease potion. This must be a potion you buy, _not_ a potion you craft. The reason for this is that the debuff from the mod is technically a "disease" in the game code, even though you're not really diseased, you're seriously injured. So you need a Cure Disease potion to get rid of it. And it has to specifically be a purchased potion, because the mod assigns a keyword to the ID of that specific potion type to allow it to get rid of the debuff. Crafted potions won't work because they don't have the same ID.
2. Sleep it off. By default, you can sleep in any safe location for 8+ hours, and that should cure the debuff.

Because of this mod, it is _highly_ recommended that you stock up on as many Cure Disease potions as you have spare gold to buy.

### "I like the basic idea of Shades of Mortality, but I don't like some of what it does. Can I customize it?"

Yes. There is an INI file that controls several aspects of its features. Look at the [Shades of Mortality page on Nexus](https://www.nexusmods.com/skyrimspecialedition/mods/136825) for further details.

In particular, look for the options that control whether the mod will eat your gold whenever you "die", and also, how many times you can have a fake "death" before you die for real, and revert back to your last save file as per Skyrim's usual functionality.
</details>

## Other game functionality
<details>
<summary>Frequently Asked Questions on other general bits of game functionality...</summary>

<h3>"What ways are available in Tuxborn to respec my character?"</h3>

The known ways to do this are spoilers to varying degrees, so:

<details>
<summary>Ways to change your character's appearance...</summary>
<ol>
<li>The Face Sculptor in the Ragged Flagon, in Riften, which will cost you gold. She is vanilla content, although we are running a mod that alters her a bit and lets you buy two tiers of overhaul from her.
<li>There is a machine on board the AHO, the Dwemer airship you can get as a reward for running the Project AHO plot. This machine functions very similarly to the Face Sculptor, but would require you to run that plot to get it. On the upside, it's free.
<li>As a very last resort, the console command "showracemenu" will bring up the RaceMenu UI. Use this with extreme caution, as it will also trigger the Pronouns mod and may trigger other unexpected, game-breaking changes.
</ol>
</details>

<details>
<summary>Ways to change your character's skills...</summary>
<ol>
<li>Running all of Dragonborn will give you access to a Black Book that will bring up your skill trees on demand, and let you reassign perks on them as you desire. However, getting access to this Black Book does require you to run all of Dragonborn.
<li>Running Legacy of the Dragonborn in far enough will eventually get you to a point where you are asked to help build a planetarium in the museum. Once you get far enough in LOTD's plotline, you can acquire a control cube for this planetarium, which will give you access to your skill trees as well. Disadvantage: you do have to get fairly far in on LOTD's plotline before you can do this. Advantage: does not require you to be on Solstheim to work. You just have to visit your museum.
</ol>
</summary>
</details>

### "How can I change between first and third person view?"

If you are playing on a non-BFCO profile, standard Skyrim functionality should work for this. If you are playing on a PC and using a keyboard and mouse, that means your F key. If you play with a controller on PC, or are playing on a Steam Deck or any other handheld device, click your right thumbstick.

If you are playing on a BFCO profile, the same methods should work, but you have to hold down on the key or thumbstick, rather than just clicking them. A short press will lock onto a target, a longer press will change your camera view.

### "How do I get my horse to stop following me everywhere? Or summon it?"

We use the Simplest Horses mod to let you manage your horse, and it has a hotkey that controls several basic functions for it. This hotkey is set to H by default.

If you use the hotkey while you are _not_ looking at your horse, it will toggle the horse between Wait and Follow. If your horse is not actually near you at the time, and you are toggling to the Follow state, this doubles as a way to summon it to you. It will run to come find you.

Note also that if you toggle to the Wait state, your horse will stay in that exact location until you either mount up and ride someplace else, or toggle it back to Follow. So if you happen to fast travel someplace else and then realize you've misplaced your horse, it might be because you told it to wait somewhere and it's still waiting. Try to toggle back to Follow to get it to come back to you. To get your horse back to you more quickly, try holding down on the H key for an immediate teleport.

If you play on a Steam Deck or other handheld, we recommend you map H to one of your available buttons. If your device is capable of letting you do so, we also recommend setting up a custom menu that you can use to include such hotkeys. Steam Deck players may wish to set up a menu to be triggered off one or the other of the Deck's two trackpads.

The hotkey can be set to something else if you prefer, on the MCM for Simplest Horses.

### "How do I dismount from my horse?"

The same way you would normally do so in vanilla Skyrim, but _hold down_ on the button or key, rather than just clicking it.

If you're on a PC and playing with keyboard and mouse, this means your E key. If you're playing with a controller or on a handheld device, this means your A button.

### "Is there a way in Tuxborn to keep smaller sized souls from filling larger sized soul gems?"

This is standard Skyrim functionality, and not something Tuxborn is doing on its own. We don't currently have anything in our load order that would prevent a smaller sized soul from filling a larger sized soul gem, unfortunately.

Within Tuxborn's current selection of mods, you have two options for dealing with this:

1. Be selective about when you soul trap. This would require you to pay active attention to which size soul gems you're carrying. And you'd also need to only use a Soul Trap spell, or wield a weapon with a Soul Trap enchantment, when you're sure you have the necessary size soul gem to contain the soul of your target.
2. If you're willing to run the Project AHO plot, there is a side quest involved with that content that can get you access to a Dwemer automaton that has a built-in ability to charge soul gems, including ones already filled with smaller souls, up to full capacity. Information about that specific side quest can be found on [the TES Mods wiki page for Crack'n'Chirp](https://tes-mods.fandom.com/wiki/Crack%27n%27Chirp), and [the TES Mods wiki page for Project AHO](https://tes-mods.fandom.com/wiki/Project_AHO).
</details>

## Crafting
<details>
<summary>Frequently Asked Questions on crafting...</summary>
<h3>"Why can't I find or craft potions or create enchantments to fortify Blacksmithing, Alchemy, or Enchanting?"</h3>

<p>These are removed by the Simonrim mods we're running.</p>

<h3>"But I really like crafting! Are there any other ways to fortify my skill at that?"</h3>

<p>Two known ways that you can still use to fortify crafting skills are:</p>

<ul>
<li>The Deck of Builders in Legacy of the Dragonborn, which will give you +10 to Smithing, Alchemy, and Enchanting
<li>The Forgemaster's Fingers, which in many circumstances you'll need to retrieve in order to become Blood-Kin to the Orcs, and which will still work to fortify your smithing
</ul>
</details>

## Credits

Thanks to the following users on #txbn-general for suggestions as to what to add to this page:

* TSP, for the info about LOTD performance
* Arlemy, for suggesting expanding the data on how to avoid running Clockwork