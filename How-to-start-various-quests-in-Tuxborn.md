This page covers how to start various important quests available in the Tuxborn modpack.

Some of this information duplicates what's on the [[Vanilla player homes available in Tuxborn]] and [[Mod player homes available in Tuxborn]] pages, but since those cases are relevant here, I've called them out here as well.

For content that's part of the base game, including Anniversary Edition content, have a look at [[Base game content in Tuxborn]] to get an idea of how that is impacted by our load order (including the Thieves Guild, the College of Winterhold, Goldenhills Plantation, etc.).

Several of the larger quest mods in our load order have their own overview pages, so we will not cover them there. The individual overviews can be found linked at [[Quest mod overviews]]. Here, we'll cover shorter blurbs about smaller quest mods.

Quests covered on this page include:

* Anniversary Edition quests for armor, homes, or weapons
* Beyond Reach
* Beyond Skyrim: Bruma
* Depths of the Reach
* Falskaar
* Fan Favorite (Dwarven Mail AE armor)
* The Gray Cowl of Nocturnal
* Midwood Isle
* The Unquiet Dead (Goldenhills Plantation quest)
* Undeath
* Warden of the Coast

## Anniversary Edition quests for armor, homes, or weapons

Tuxborn is running Rebalancing Anniversary Edition, which bumps up the level requirements for just about all the homes and armor sets in the AE. So if you're expecting an AE quest to kick off and you haven't seen it do so yet, this is probably why (exception: the quest to get Goldenhills Plantation, see below for more on that).

Also, be aware that some of the very best AE armor sets have had their level requirements bumped up significantly. Example: you will not get the Studded Dragonscale Armor to spawn at Yorgrim Overlook until you're at least level 50. 

Check the MCM for this mod and adjust any level requirements you feel appropriate.

## Beyond Reach

Beyond Reach is one of the mods that will auto-start on you as soon as you reach level 25.

The opening encounter for this will be a priestess of Mara and her bodyguard finding you as soon as you enter any major city in Skyrim. The priestess will react very strongly to you, and will be possessed by Mara herself, who will deliver you an objective to go solve a dire problem "in the west". The priestess' bodyguard will then talk to you, and give you a bit more information, as well as the objective to go find a merchant near Markarth who can take you to the Reach.

## Beyond Skyrim: Bruma

There's no quest to auto-start this, you basically just need to go to Bruma and start looking for stuff to do. You'll find the main Bruma quest in fairly short order once you actually reach the city.

In order to get down into Cyrodiil, you have a few options:

1. Go to Pale Pass and convince Legate Centos Durius to let you through.
2. Take the smuggler route through Serpent's Trail, which straddles the border between Skyrim and Cyrodiil. This entrance is not too far from Pale Pass, if you decide for whatever reason you don't want to go through the guarded gate.
3. There's a secret passage to Cyrodiil inside Gromm's Pass, added in by a synergy patch for Bruma and the AE. You may stumble across this by accident if you're running the quest Blue in the Face! But it's an option if you want to get into Cyrodiil and aren't near either of the previous two options.

Once you're actually in Cyrodiil, then you need to go to Bruma itself to begin the main plot. You'll want to talk to the captain of the city guards, Adius Vilius. 

This is one of the few mods that actually has a bit of info about it up on the UESP wiki, so you can use that as a reference source for basic facts about the worldspace.

Be advised that Beyond Skyrim: Bruma is a working prototype for the eventual release of Beyond Skyrim: Cyrodiil. As such, certain things that happen in Bruma's main plotline, depending on your choices, may or may not actually have proper resolutions. One very major plot point does _not_ have a resolution in Bruma, but _will_ once BS: Cyrodiil finally drops, according to their devs.

It is possible that Auryen might send you to Bruma to get random relics for the museum, if you need an in-character excuse to go down there. 

## Depths of the Reach

This quest does not auto-start. To trigger it, you will need to visit Deep Folk Crossing. For planning purposes, you might consider running Project AHO first, _or_ the Lost to the Ages quest, since either of these will specifically give you reasons to go find Deep Folk Crossing. Note that AHO will give you an actual quest marker, which could be helpful if you don't already have it on your map. Lost to the Ages will not.

When you reach Deep Folk Crossing, you will find a couple of dead bodies, as well as green swirling smoke along the bridge there. You'll also be attacked by a wraith-like creature.

After you kill it, search the two bodies, and you should find a journal that'll kick off the quest. You may wish to take your time proceeding through this one, as its final boss encounter will be challenging for low-level characters.
 
## Falskaar

The standard way to launch this quest involves talking to an NPC named Jalamar, who you should see talking to a guard the first time you enter Riften. 

If for some reason you cannot find Jalamar, you can also launch the quest by visiting Echo Deep Mine and picking up a lexicon there.

Falskaar has no known hard level requirement, and its mod page on Nexus says its content should scale with you. Plan accordingly.

## Fan Favorite (Dwarven Mail AE armor)

"Fan Favorite" is an Anniversary Edition quest that's supposed let you get an enchanted set of Dwarven Mail armor. However, this quest is known to be buggy, even in the vanilla AE. So you will probably also see it being buggy in Tuxborn. Further complicating the matter, this quest is impacted by On a Crimson Trail, the mod in the Tuxborn load order in charge of coordinating the various Crimson Dirks armor quests.

The way this plot is intended to work is this: just south of Ivarstead, there's a camp with a dead Wood Elf identified as "Arena Fan". He's supposed to have a note on him that will direct you to Bthalft, a bit further south. There, you'll find an Orc you need to kill, from whom you can get the armor.

Thanks to the On a Crimson Trail changes, you can basically go straight to Bthalft and kill the Orc without ever having to find the dead Arena Fan.

However, if you want to stick closer to the original intended flow of this quest and you want to look for Arena Fan's body, be aware that it has issues spawning correctly. If you get to his camp and his body is actually there, he may or may not actually have the necessary note on him. Or, the body may not spawn at all. The UESP wiki page for this quest suggests you try to re-enable the Arena Fan's body by its refID, but so far, no Tuxborn player has reported getting this to work.

Some known console solutions you can try instead are:

1. If you really want to see the Arena Fan's Note, you can use the console to spawn yourself a copy of it into your inventory. Its refID will most likely be FE02D81B. Then you can read the note and proceed to the same quest stage as in option 1. The console command would be `player.additem FE02D81B 1`.
2. If the body hasn't spawned, it's possible it's actually clipped somewhere beneath the ground. So you can try using the `tcl` command in the console to disable collision, so that you can move beneath the ground to look for him. Once you're done with that, make sure you're placed aboveground again, and then turn collision back on using the same command.

Final note: the enchanted items worn by the Orc you kill as part of this quest are _not_ displayable at the LOTD museum. So this quest is mostly useful if you're a completist, _or_ if you want the enchanted armor pieces for yourself or a light-armor-using follower. You should be able to just straight up craft Dwarven Mail armor yourself, for purposes of museum display.

## The Gray Cowl of Nocturnal

The following requirements must be met to launch The Gray Cowl of Nocturnal:

* You must complete The Way of the Voice in the main quest
* You must be at least level 10
* You must steal or pickpocket something

Once all of these requirements are met, you should get a vision of a place you need to go to.

This mod may or may not interest you depending on whether you plan to play a thief. If you _are_ planning to play a thief, then you will meet the requirements to start this mod anyway, as you need to do some preliminary theft in order to get Brynjolf to pay attention to you and launch the Thieves Guild main quest.

If you are _not_ planning on running the Thieves Guild but want to run Gray Cowl of Nocturnal anyway, you might want to put a bit of thought into appropriate circumstances under which an otherwise law-abiding Dragonborn might steal something. (My personal fave for this: stealing things as a moral imperative while running Project AHO.)

## Helgen Reborn

You don't need to take any action to launch this plot other than get to level 20. Once you do, you'll receive a message that someone is very anxious to talk to you in Whiterun. That'll kick off the Helgen Reborn plot.

## Midwood Isle

Midwood is another quest that'll require you to finish The Way of the Voice. Once you do that, you should get a courier with a letter from an unidentified sender, who'll ask you to come to the Frozen Hearth in Winterhold.

Go do that, and you'll kick off Midwood's main quest.

## The Unquiet Dead (Goldenhills Plantation)

The Goldenhills Plantation farm, which is part of the AE, is modified in Tuxborn. Normally you show up on this farm and find it haunted, and you have to find out what happened to it.

We're running a mod called CC Farming, which makes some significant changes to that plot. Initially, you will find the family _alive_. Be aware that you can sell crops to the husband if you want, and the wife is actually an Alchemy trainer! So if either of these is useful to you, choose wisely as to when you want to launch the plot.

Kicking off the plot requires:

1. You have to be at least level 15, although this is customizable if you want.
2. Speak to the innkeeper in either Rorikstead or Whiterun, and ask them if if there any problems around town that need handling. This will then give you the pointer to proceed to the farm, and you'll find the family dead as per the vanilla start of the plot.

Be aware also that the end of the plot is tweaked a bit, you will have different requirements to track down the remains of the son. Expect to be pointed at Rannveig's Fast, rather than just finding the skeleton at the well.

Lastly, to take control of the farm, you have to buy the land from Proventus in Dragonsreach. 

## Undeath

You need to fulfill these requirements to be able to launch Undeath:

* Level 30 or above
* Enchanting at 50 or above
* Conjuration at 75 or above

If you meet these requirements, then a note should spawn in the Silver-Blood Inn that you can read to kick off the Undeath questline. You'll need to look in the room immediately to the left of the inn's entrance, the one you sleep in when you rent a room for the night.

(If the note is not immediately obvious, search the room thoroughly. At least one Tuxborn player has reported the note clipping into the floor of the room, as of Tuxborn build 1.1.3.)

## Warden of the Coast

This one will auto-start when you reach level 25, and enter any major city. You will be attacked by three hired thugs. Their leader will accuse you of crimes against the people of the Pale, and dismiss any of your protests that you didn't do any of those things, as he's there to collect a bounty and not to hear excuses.

Dispatch these thugs, and read the leader's orders. You'll get an objective to go find the alleged "Dragonborn" and see what's going on.

(Note: annoyingly, the orders carried by the leader of the thugs will refer to the "Dragonborn" they're seeking with male pronouns. Which does break immersion if you are playing a female character, or if you chose non-binary or feminine pronouns for your male Dragonborn.)

## Credits

Thank you to the following players on #txbn-general:

* Arlemy, for bringing to my attention that the Thieves Guild Requirements mod wants you to steal one thing worth 250 septims, not 250 things
* Kok0, for pointing out that you need to launch Way of the Voice in order to be able to run The Gray Cowl of Nocturnal
* Cal, for asking about how to start Undeath, and reporting the issue with the necessary note clipping into the floor