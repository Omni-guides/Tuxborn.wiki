This page covers some questions we regularly get asked by players who'd like to make adjustments to the Tuxborn load order.

First and foremost: this is Rule 11 territory. Doing any of this will void your official dev support, and you'll be on your own if anything breaks. If you're okay with that, then proceed with the rest of this page.

Second: Ouroboros has some initial commentary on [[Modding Tuxborn and you]] that you should review. This page supplements what he wrote there.

## "Is it easy to add mod X to Tuxborn?"

We get asked this one a lot, and we usually can't give a definitive answer on this. There are a _lot_ of Skyrim mods, so it's impossible for the Tuxborn team to have a working knowledge of all of them. So in some cases, it may simply be a matter of "we don't know, because we're not familiar with that mod".

But more importantly, Tuxborn dev time is, and _should be_, oriented around making sure what mods are in the list work. This doesn't leave much room for experimentation with replacing those mods with other mods, and seeing what happens.

We can, however, give you some general guidelines to follow. How easy you'll find these guidelines is up to you and your personal level of comfort with MO2. These will require you to do a little homework on the mod you're interested in, to equip you to answer this question for yourself.

### Know how to add a mod to an MO2 load order in general

This is the easy part. MO2 makes it _very_ easy to install additional mods to an existing load order. It's the additional logistics that make matters more complicated. Such as...

### Doublecheck the mod you want isn't already in Tuxborn

Sometimes we're asked if a mod can be added, but it's a mod we actually already have. So make sure that the mod you want isn't already in the load order.

Use these Load Order Library links for reference:

* [Tuxborn](https://loadorderlibrary.com/lists/tuxborn)
* [Tuxborn BFCO](https://loadorderlibrary.com/lists/tuxborn-bfco)

### Does the mod have any known dependencies? Are those dependencies already in Tuxborn?

You should review the Nexus page for whatever mod you're interested in, and find out if it has any dependencies it absolutely requires to work. Then check those dependencies against the Tuxborn load order to confirm if we already have them. If we don't, you would also need to install those dependencies.

### Does the mod have any known conflicts?

You should also check on the mod's Nexus page to see if it lists any known conflicts or incompatibilities with other mods. If there are any listed, look to see what proposed actions exist to fix the problem. Do you need to make sure your mod is above or below the conflicting mod in the load order? Is there a patch you'd need to acquire to address the conflict? Etc.

And check any conflicting mods against Tuxborn's load order as well. 

### Do the mod's dependencies have any known conflicts?

Likewise, check the mod's dependencies for any known conflicts.

### What patches exist for the mod that you might also want?

Patches for a mod might be to fix conflicts with other mods as noted above, but they can also work to improve functionality with other mods. So look for _all_ related patches for your mod, and see which of them you might want, and which of them would be relevant to other content in Tuxborn's load order.

### Work from a copy of your intended Tuxborn profile

Before you do _anything_ in MO2, make a copy of whatever profile you want to play, and work with _that_. This will allow you to revert to the original Tuxborn profile if you run into issues. Search for tips and tutorials on how to do this if you don't know what to do.

## "Can I replace mod X in Tuxborn with mod Y?"

This is a variant of the above question, and while most of the above advice will apply here too, this scenario introduces additional complexity. Because not only would you have to include the new mod Y, you'd also have to take out the original mod X.

And if mod X has a bunch of patches in Tuxborn's load order to make it work well with other things in the load order, those patches would suddenly fail if the original mod is no longer present.

So in addition to the above guidelines, you would also need to review the mod X you want to remove, see what patches it has in Tuxborn's load order, and make sure you can safely remove those patches without impacting other mods.

You might also need to check whether the new mod Y has patches you'll want, especially any patches that provide equivalent functionality to any patches for mod X that you'll need to remove.

Some examples where this kind of replacement could be particularly chancy include, _but are not limited to_, the following:

* Replacing Pilgrim with Wintersun
* Replacing Adamant with Ordinator or Vokrii
* Replacing Freyr with Andromeda (or any other Standing Stones mod)

Generally speaking, the larger a mod is, or the greater impact it has on Skyrim functionality, the more likely it is that it'll be problematic for you to try to replace with something else. So attempt this _with care_.

## "Where should I ask questions if I run into trouble?"

The main #txbn-general channel should be used only for questions and discussion about unmodified Tuxborn playthroughs. If you want to modify the Tuxborn load order in any way, the correct channel to use on the server is #modlist-modifications. Tag your post with the Tuxborn tag there.

We do try to keep an eye on posts there, and some other Tuxborn players do as well. So we'll try to help you out as best we can. Use this page as a starting point, and let us known on that channel if you have further questions.