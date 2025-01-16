# Introduction
Witchery and Witchery:Resurrected introduce a game mechanic called brewing. Players can create their brews with different effects, from potions to curses. Depending on the (final) ingredient(s) used, such brews can be applied in different ways. For example, they can be drank or splashed. Those are called dispersals. One such dispersal, is triggered dispersal. It allows the player to throw the brew on some specific blocks, such as doors, trapdoors, fence gates, buttons, levers and pressure plates. On impact, those blocks will store the brew's effects and when an entity interacts with it, the entity receives the effect. So the effect is dormant until the block activation triggers it upon the activator entity.

**This feature is EXPERIMENTAL. I did not find any instability, but more testing is needed. Report bugs**

# Problem
In W:R, this dispersal is fundamentally broken:
1. It does not work and leads to crashes when the trigger activates. 
2. It breaks rendering on affected blocks, effectively making the trigger unusable
3. It replaces the trigger block with its own version. Intention was to mimic the block's appearance and functionality, attaching the trigger behaviour to them. But this approach causes mods like WAILA or The One Probe to show that the block, despite its appearance and display name being exactly the same, belonged to Witchery, revealing the presence of a trigger
4. It works on a very limited set of Vanilla and Witchery blocks (Wooden and Stone pressure plates, wooden doors, wooden and stone buttons)

# Solution
Witchery:Companion hooks into Witchery and replaces the entire Triggered Dispersal system with its own. The new system dynamically attaches the Trigger behaviour to suitable (but still code-defined) blocks. This approach is much more expandable and maintainable, and opens to third-party developers the possibility to add their own triggers, even for blocks that have a TileEntity attached to them

# Features
Create a Triggered Dispersal Brew and throw it on a triggerable block. Splash multiple ones to trigger upon sequential activations (the brews must be exactly the same). List of Out-of-the-box cursable blocks with their (trigger actions):
- Pressure Plates (stepped on)
- Beds (slept on)
- Buttons (pressed)
- Chests & Ender Chests  (opened)
- Doors, Trapdoors & Fence Gates (opened or closed)
- Levers (triggered)
- Trip wire & Trip wire hooks (stepped on)
- Workbench (opened)
- Grasspers (interacted)

# For modpack makers
While the current state of Triggered Dispersal in W:R is pretty much an early WIP, Witchery: Companion gives the possibility to disable this addition in the config file, under the Brews section. Behaviour with this patch disabled has not been tested extensively, but, as said, W:R behaviour already leads to crashes anyway. Recommended to keep this patch on.

# For modders
Witchery: Companion exposes as API that allows modders to introduce Triggered Dispersal behaviour on their blocks.
It is not necessary to use the API on blocks that inherit from Vanilla triggers (BlockBasePressurePlate, BlockDoor, BlockLever, BlockButton, etc..) as they are automatically recognized as valid triggers.
Such cases will work automatically, *unless they change activation behavior* (override functions like onBlockActivated without calling super). In this case, the block is still recognized as a valid trigger, but the brew won't ever be triggered.

## Pre-requisites
~Your block must not already contain a TileEntity at the `getEffectivePos` location, as Companion tries to place a TileEntity there. More info about `getEffectivePos` later.~ - no longer a limitation. Se the TileEntity section for more details

## If your block does NOT contain a TileEntity
### If your block does not inherit from vanilla triggers
Simply implement the `ICursableTrigger` interface. Default implementation of most of its methods is fine, no need to override, unless your block is composed of multiple blocks, like Doors or Beds. 
1. Implement the `ICursableTrigger` interface
2. `@Override` the `isTriggerEnabled()` function. This function is useful if you provide configuration for your mod to enable or disable the compat for Triggered Dispersal for this block. If you don't, simply return `true`

-- OPTIONAL - Only if your block is composed of multiple blocks --

3. `@Override` the `BlockPos getEffectivePos(World world, BlockPos pos)` and point to the block that should effectively hold the information about the curses (the TileEntity will be created and checked for in the BlockPos returned by this function). For example, a typical implementation for doors is to first retrieve the `IBlockState` of the door using the provided World and BlockPos objects, then check if the hit `BlockDoor` is the top half or the bottom half. Similar to how Vanilla handles this, Companion redirects door interactions to the bottom block. So the function returns `pos.down()` if the IBlockstate is the top half of the door, or `pos` otherwise

-- OPTIONAL - Only if you want to customize particles --

4. `@Override` the `spawnParticles(World world, BlockPos impactPos, BlockPos effectivePos)` method. It is recommended to add custom particle behaviour for blocks like doors or beds that occupy more than one block, so that particles are spread across all the blocks composing it

### If your block inherits from Vanilla
No need to do anything, as Vanilla triggers already implement the `ICursableTrigger` interface through `@Mixins` in their superclasses, and `BlockDoor`s already redirect the hit to the bottom block. You only have to change your block's code if you change activation behaviour and do not call `super.onBlockActivated`. For example, if you inherit from `BlockButton` and `@Override` the `onBlockActivated` function because you don't want to play the click sound when your button is pressed, then the trigger will never be performed.
To actually implement the Triggered Dispersal behaviour, implement the `ICursableTrigger` interface on your block and call `onTrigger` as appropriate, as if your block is not inheriting from Vanilla classes, or cast your block to `ICursableTrigger` (recommended). Even if you are not implementing the interface, it will work as Mixins will inject it at runtime.
Optionally implement `ICursableTrigger` and `@Override` `isTriggerEnabled()` to provide configurability

### If you do not have direct access to the target block's code
So you're writing Mixins, right? Well, not much changes, except that instead of writing code in your block class you'll write Mixins to inject it!
Create a new Mixin class, targeting the target class. Make sure your Mixin class:
1. is abstract
2. only contains a private constructor matching super
3. extends from the same class as your target class
4. implements the ICursableDispersal interface

Decide where to place the trigger (up to you to decide) and create a new Mixin to inject the trigger. This is usually done using an `@Inject` somewhere in the code that activates the block in some way. Better if you use `RETURN` or `TAIL` injection points. Remember that you can use multiple Mixins to achieve this, it does not matter, and you can use `ordinal` to be more specific with the Mixin injection point.
Keep in mind that this scenario is exactly what I had to do to implement this behaviour on Vanilla triggers, so for examples just take a look at the package where I effectively implemented those: https://github.com/michelegargiulo/Witchery-Companion/tree/master/src/main/java/com/smokeythebandicoot/witcherycompanion/mixins_early/minecraft/block

### For all implementations
The `TileEntityCursedTrigger` should be destroyed when the block is destroyed. This means that you should write/override/mixin into code to check for when the block has been broken and remove the attached `TileEntityCursedTrigger`. Usually, writing/overriding/mixin' the `breakBlock` function is enough. Again, check my implementations

## If your block already contains a TileEntity
In this case, the existing `TileEntity` acts as a container around an instance of `TileEntityCursedTrigger`.
The `TileEntity` code has to be slightly modified to account for creation, retrieval and disposal of the inner `TileEntityCursedTrigger`

### Things to do on the Block
The block should still implement the `ICursableTrigger` interface, as it is recognized by the Triggered Dispersal as a valid target block. Normally, the latter would attach a `TileEntityCursedTrigger` to the block, but in this case the block already has a different TileEntity. The solution is adapting your `TileEntity` code

### Things to do on the TileEntity
The `TileEntity` should implement the `IProxedCursedTrigger` interface, that contains a few methods for creation, retrieval and disposal of the contained `TileEntityCursedTrigger` instance, and proxy methods to call functionality in it.
1. First of all, the TE should contain a field of `TileEntityCursedTrigger` type. No need to set initial value, leave it to `null`
2. `@Override` the `getInnerTrigger` method to return the aforementioned field. It is important that the instance `world` and `pos` fields are updated with the current TileEntity ones
3. `@Override` the `createInnerTrigger` method to create a new instance of `TileEntityCursedTrigger`. `world` and `pos` should also be init-ed here
4. `@Override` the `setInnerTrigger` method to set the value of the field to the passed value. This is needed to dispose the trigger when it runs out of applicable curses
5. Modify (or `@Inject`, if using Mixins) the `readFromNBT` function so that it calls at some point the `readTriggerFromNBT` function
6. Modify (or `@Inject`, if using Mixins) the `writeToNBT` function so that it calls at some point the `writeTriggerToNBT` function
An example of injecting such code in the `TileEntityChest` vanilla class is here: https://github.com/michelegargiulo/Witchery-Companion/blob/master/src/main/java/com/smokeythebandicoot/witcherycompanion/mixins_early/minecraft/tileentity/TileEntityChestMixin.java 

Well, that's all. Remember to return `true` in the `hasTileEntity(IBlockstate)` function in your block class.
Now, the Triggered Dispersal will see that there's an existing TileEntity in the block position, will check if it is an instance of `IProxedCursedTrigger` and will communicate with it accordingly, setting up or updating curses.
Your block should not call the `onTrigger(World, BlockPos, Entity)` function of the `ICursableTrigger` interface, but it should use the `World` and `BlockPos` objects to retrieve the TileEntity at `getEffectivePos`, cast it to `IProxedCursedTrigger` and call the `onTrigger(Entity)` function instead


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

## Misc
- How performant is this?
Pretty much there's no overhead. Very little code is executed after the `TileEntityCursedTrigger` is created, and (differently from W:R) it is non-ticking! This means that the TileEntity is not updated each Tick and has no CPU overhead unless it is triggered. Once triggered, the TE applies the effects, updates its state and returns dormant. Memory footprint is also tiny.
Also, the TileEntity automatically removes itself when it runs out of curses to apply, so not even that small memory footprint will be there after the trigger has done the deed.

## Conclusions
Enjoy the return of Triggered Dispersal on 1.12, as it was one of the most fun and sneaky mechanics of Witchery.