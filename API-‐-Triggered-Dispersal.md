## Introduction
Witchery and Witchery:Resurrected introduce a game mechanic called brewing. Players can create their brews with different effects, from potions to curses. Depending on the (final) ingredient(s) used, such brews can be applied in different ways. For example, they can be drank or splashed. Those are called dispersals. One such dispersal, is triggered dispersal. It allows the player to throw the brew on some specific blocks, such as doors, trapdoors, fence gates, buttons, levers and pressure plates. On impact, those blocks will store the brew's effects and when an entity interacts with it, the entity receives the effect. So the effect is dormant until the block activation triggers it upon the activator entity.

**This feature is EXPERIMENTAL. I did not find any instability, but more testing is needed. Report bugs**

## Problem
In W:R, this dispersal is fundamentally broken:
1. It does not work and leads to crashes when the trigger activates. 
2. It breaks rendering on affected blocks, effectively making the trigger unusable
3. It replaces the trigger block with its own version. Intention was to mimic the block's appearance and functionality, attaching the trigger behaviour to them. But this approach causes mods like WAILA or The One Probe to show that the block, despite its appearance and display name being exactly the same, belonged to Witchery, revealing the presence of a trigger
4. It works on a very limited set of Vanilla and Witchery blocks (Wooden and Stone pressure plates, wooden doors, wooden and stone buttons)

## Solution
Witchery:Companion hooks into Witchery and replaces the entire Triggered Dispersal system with its own. The new system dynamically attaches the Trigger behaviour to suitable (but still code-defined) blocks. This approach is much more expandable and maintainable, and opens to third-party developers the possibility to add their own triggers

## For modpack makers
While the current state of Triggered Dispersal in W:R is pretty much an early WIP, Witchery: Companion gives the possibility to disable this addition in the config file, under the Brews section. Behaviour with this patch disabled has not been tested extensively, but, as said, W:R behaviour already leads to crashes anyway. Recommended to keep this patch on.

## For modders
Witchery: Companion exposes as API that allows modders to introduce Triggered Dispersal behaviour on their blocks.
It is not necessary to use the API on blocks that inherit from Vanilla triggers (BlockBasePressurePlate, BlockDoor, BlockLever, BlockButton, etc..) as they are automatically recognized as valid triggers.
Such cases will work automatically, *unless they change activation behavior* (override functions like onBlockActivated without calling super). In this case, the block is still recognized as a valid trigger, but the brew won't ever be triggered.

### Pre-requisites
Your block must not already contain a TileEntity at the `getEffectivePos` location, as Companion tries to place a TileEntity there. More info about `getEffectivePos` later.

### If your block does not inherit from vanilla triggers
Simply implement the `ICursableTrigger` interface. Default implementation of its methods is fine, no need to override, unless your block is composed of multiple blocks, like Doors or Beds. In that case, `@Override` the `BlockPos getEffectivePos(World world, BlockPos pos)` and point to the block that should effectively hold the information about the curses (the TileEntity will be created and checked for in the BlockPos returned by this function). For example, a typical implementation for doors is to first retrieve the `IBlockState` of the door using the provided World and BlockPos objects, then check if the hit `BlockDoor` is the top half or the bottom half. Similar to how Vanilla handles this, Companion redirects door interactions to the bottom block. So the function returns `pos.down()` if the IBlockstate is the top half of the door, or `pos` otherwise

### If your block inherits from Vanilla
No need to do anything, as Vanilla triggers already implement the `ICursableDispersal` interface through `@Mixins` in their superclasses, and `BlockDoor`s already redirect the hit to the bottom block. You only have to change your block's code if you change activation behaviour and do not call `super.onBlockActivated`. For example, if you inherit from `BlockButton` and `@Override` the `onBlockActivated` function because you don't want to play the click sound when your button is pressed, then the trigger will never be performed.
To actually implement the Triggered Dispersal behaviour, implement the `ICursableDispersal` interface on your block and call `onTrigger` as appropriate, as if your block is not inheriting from Vanilla classes, or cast your block to `ICursableTrigger` (recommended). Even if you are not implementing the interface, it will work as Mixins will inject it at runtime

### If you do not have direct access to the target block's code
So you're writing Mixins, right? Well, not much changes, except that instead of writing code in your block class you'll write Mixins to inject it!
Create a new Mixin class, targeting the target class. Make sure your Mixin class:
1) is abstract
2) only contains a private constructor matching super
3) extends from the same class as your target class
4) implements the ICursableDispersal interface

Decide where to place the trigger (up to you to decide) and create a new Mixin to inject the trigger. This is usually done using an `@Inject` somewhere in the code that activates the block in some way. Better if you use `RETURN` or `TAIL` injection points. Remember that you can use multiple Mixins to achieve this, it does not matter, and you can use `ordinal` to be more specific with the Mixin injection point.
Keep in mind that this scenario is exactly what I had to do to implement this behaviour on Vanilla triggers, so for examples just take a look at the package where I effectively implemented those: https://github.com/michelegargiulo/Witchery-Companion/tree/master/src/main/java/com/smokeythebandicoot/witcherycompanion/mixins_early/minecraft/block

### For all implementations
The `TileEntityCursedTrigger` should be destroyed when the block is destroyed. This means that you should write/override/mixin into code to check for when the block has been broken and remove the attached `TileEntityCursedTrigger`. Usually, writing/overriding/mixin' the `breakBlock` function is enough. Again, check my implementations

## Behind the scenes: technical details
Finally, let's talk a bit about this implementation of ICursableTrigger and why and how it works.
In this system, there are mainly 4 actors in play:
- `TriggeredDispersalMixin`: A Mixin'd class that is responsible to convert the splash potion impact to a Cursed block
- `TileEntityCursedTrigger`: A brand new class of Companion that replaces the Witchery `TileEntityCursedBlock` class
- `ICursableTrigger`: An interface that acts mostly as a marker interface to mark which blocks can be cursed. Its methods can be overrode to customize the triggering process
- The Trigger Block class: Any class that inherits from `Block` and implements the `ICursableTrigger` interface

When the player throws a splash potion with Triggered dispersal on any block, the TriggeredDispersal class intervenes and checks for impact location. If the brew impacted a triggerable block (read: the block at impact BlockPos location is an instance of `ICursableTrigger`) it will try to create a `TileEntityCursedTrigger` at that location (or the location returned by the `getEffectivePos` call on the block).
If at that pos a `TileEntity` does not exist, it creates a new `TileEntityCursedTrigger` there and writes necessary data to it.
If at that pos a `TileEntityCursedTrigger` already exists, it updates its curses (increases the count if the block has been hit multiple times with the same brew, or changes the effect if hit with a different brew)
If at that pos another `TileEntity` already exists, then we can't do nothing. So for now, no triggered inventories, batteries, furnaces, etc
When the victim triggers the block, it retrieves the attached `TileEntity` and calls the onTrigger function, applying the effect to the victim

### Limitations
As said before, the only limitation is that the block that can trigger the brew must not already contain a `TileEntity`. 
Sure, there are ways around that, for example exploiting the `getEffectivePos` function to place the TileEntity elsewhere, or store the TileEntities in another world and override the `ICursableTrigger` functions to account for that, but is not recommended. Also keep in mind that:
- 1) This limitation was more severe in both original Witchery and W:R
- 2) In the future I might think of a way around that and make it possible, probably by using another interface to inject into the target `TileEntity`

### Misc
- How performant is this?
Pretty much there's no overhead. Very little code is executed after the `TileEntityCursedTrigger` is created, and (differently from W:R) it is non-ticking! This means that the TileEntity is not updated each Tick and has no CPU overhead unless it is triggered. Once triggered, the TE applies the effects, updates its state and returns dormant. Memory footprint is also tiny.
Also, the TileEntity automatically removes itself when it runs out of curses to apply, so not even that small memory footprint will be there after the trigger has done the deed.

## Conclusions
Enjoy the return of Triggered Dispersal on 1.12, as it was one of the most fun and sneaky mechanics of Witchery.