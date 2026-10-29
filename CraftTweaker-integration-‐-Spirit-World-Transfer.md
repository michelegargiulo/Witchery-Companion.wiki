## Introduction
The Crafttweaker integration the Spirit World transfer let's modpack makers use CraftTweaker scripts to select which items are able to be retained when the player teleports to and from the Spirit World using W:R means (Brew of Sleeping, the Apple, Spirit Portal, etc.). It does not effect external teleportations like /cofh tpx {dim}.
This feature is available since Witchery: Companion 0.37.0-beta


## Default-allowed items
Witchery adds by itself a few items that can be retained. The list differs depending if the player goes from Overworld to Spirit World or vice versa.

### Overworld -> Spirit World
* Icy Needle
* Mutandis

### Spirit World -> Overworld
* Wispy Cotton
* Disturbed Cotton
* Mellifluous Hunger
* Flowing Spirit
* Subdued Spirit
* Icy Needle


## Usage
Use `<item:*>` to specify all metadata for that item.
Methods only accept itemstacks, see examples below to know how to add Oredicts
```
# Import
import mods.smokeythebandicoot.witcherycompanion.SpiritWorld;

# Methods
# [boolean] Items that can be carried from the Overworld into the Spirit World
# Returns false if the item was already in the list
SpiritWorld.addEnteringItem(IItemStack stack)

# [boolean] The item will not be carried into the Spirit World anymore
# Returns false if the item was not in the list
SpiritWorld.removeEnteringItem(IItemStack stack)

# [boolean] Items that can be carried from the Spirit World to the Overworld
# Returns false if the item was already there
SpiritWorld.addExitingItem(IItemStack stack)

# [boolean] The item will not be carried out of the Spirit World anymore
# Returns false if the item was not in the list
SpiritWorld.removeExitingItem(IItemStack stack)

# [void] The item will be carried both into and out of the Spirit World (like the Icy Needle)
SpiritWorld.addTransferableItem(IItemStack stack)

# [void] The item will be carried neither into nor out of the Spirit World
SpiritWorld.removeTransferableItem(IItemStack stack)

# [void] Removes every item from the list of items carried into the Spirit World, defaults included
SpiritWorld.clearEnteringItems()

# [void] Removes every item from the list of items carried out of the Spirit World, defaults included
SpiritWorld.clearExitingItems()

# [boolean] Returns true if the item is carried from the Overworld into the Spirit World
SpiritWorld.canEnter(IItemStack stack)

# [boolean] Returns true if the item is carried from the Spirit World to the Overworld
SpiritWorld.canExit(IItemStack stack)
```

## Examples
```
import mods.smokeythebandicoot.witcherycompanion.SpiritWorld;

# Apples can be brought into the spirit world
SpiritWorld.addEnteringItem(<minecraft:apple>);

# Mutandis can no longer be transfered into the Spirit World
SpiritWorld.removeEnteringItem(<witchery:mutandis>);

# Iron ingots can be brought back to the Overworld
SpiritWorld.addExitingItem(<minecraft:iron_ingot>);

# Icy Needles won't be retained when going from Spirit World to the Overworld
SpiritWorld.removeExitingItem(<witchery:icy_needle>);

# All wool types can be transferred both ways
SpiritWorld.addTransferableItem(<minecraft:wool:*>);

# All oreCopper can be transferred both ways
for item in <ore:oreCopper>.items {
    SpiritWorld.addTransferableItem(item);
}
```