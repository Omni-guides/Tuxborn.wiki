This page is to cover an assortment of known issues that can block various quests in Tuxborn. Some of these will be vanilla/AE Skyrim content, and some will be related to mods. The vanilla/AE ones we can't do a whole lot about. Mod ones may be fixable, and we'll call out where we can which ones are getting active attention from our devs.

Here's the running list of issues we know about so far.

## Vanilla and AE content

### Bandit leader doesn't spawn for radiant Companions quests

There are two different radiant quests for the Companions that have known issues with a target you have to kill not actually spawning. The core problem is, 

### Bards College Burning of King Olaf Festival doesn't stop

This is a known issue on PC builds of Skyrim, as documented on the UESP. What happens with this is that when you run the Bards College, and successfully help Viarmo present King Olaf's Verse to Elisif, you can then proceed to the Burning of King Olaf's Festival, where you are officially proclaimed a bard. The bug kicks in with how this festival never actually stops, and NPCs will stand around in festival mode.

This includes NPCs you have to talk to in order to pick up the quests for fetching instruments, which you need to do if you want to get the three Bards College teachers to bump your skills for you.

The known workaround for this problem is to open up the console and enter the following command:

`setstage MS05KingOlafsFestival 200`

### Arena Fan's body doesn't spawn if you're trying to find the Dwarven Mail

This is for the AE quest that lets you get the Dwarven Mail, and this is another one that's known to happen in vanilla AE, not just in Tuxborn. The issue is that if you want to get the Dwarven Mail as part of the AE content, the body of the NPC you're supposed to find often just does not spawn.

In our particular load order, you don't actually _have_ to find the Arena Fan's body, you can go straight to Bthalft and kill the Orc there instead if you want to get this armor.

See the [[How to start various quests in Tuxborn]] page for a bit more detail on this.

### Dead guard's body doesn't spawn outside Dragon Bridge

If you're trying to run the AE quest Over the Edge to get the enchanted set of Steel Soldier Armor, our load order may have an issue with the body of the dead guard you have to find not spawning by the river. If you can't find that dead guard's body, this will block you from continuing the quest.

If this issue triggers for you, you should be able to get past it with this console command:

`setstage ccBGSSSE058_MiscQuest 40`

## There Is No Umbra

We have a known issue with the There Is No Umbra quest, where you must merge the sword with a dagger, in the box at the Atronach Forge, and then pulling the lever. The lever is not actually visibly present, which blocks you being able to do this.

There are two possible workarounds for this problem until we deploy a real fix in a future Tuxborn update:

1. Use the `tcl` command in the console to temporarily turn off collision, so that you can sink a bit into the box and get to that lever so you can use it. The lever is currently located _inside_ the box. Then move back out and use the same command to turn collision back on again.
2. Or, use the console command `setstage 0_FloatingSwordQuest03 30` to progress past that part of the quest.

This issue does appear to be specific to running the Daumbra mod. Regular vanilla functionality of the Atronach Forge is not impacted.

## Credits
Thanks to the following players on #txbn-general:

* TSP for reporting the issue with the lever on the Atronach Forge during the Daumbra mod
* locoron for additional detective work on the Daumbra mod problem