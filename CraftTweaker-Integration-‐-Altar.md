## Introduction
The Crafttweaker integration for the Altar allows modpack makers to specify which blocks contribute to Altar Power, by how much and their limit.

## Important Notes
Witchery Altar scans for surrounding blocks, looking for ones that are specified as Power Source. The Altar **does not** differentiate between the blockstates of each block. This means that all the blocks that have the same registry name but different meta, will count towards the same limit.
For example, the altar cannot distinguish the various colors of wool, and will be considered the same block.

## Pre-added blocks
Witchery adds by itself a few blocks or oredicts that give Altar power. 
Altar integration proceeds to alter the list of blocks in the following order:
1. Adding custom blocks first
2. Adding Witchery pre-added blocks
3. Applying removals
Below a list of pre-added blocks in the format <block>, <factor>, <limit>
```
# Oredicts
treeSapling, 4, 20
logWood, 2, 50
treeLeaves, 3, 100

# Minecraft
Grass, 2, 80
Dirt, 1, 80
Farmland, 1, 100
Tall Grass, 3, 50
Yellow Flower, 4, 30
Red Flower, 4, 30
Wheat, 4, 20
Water, 1, 50
Red shroom, 3, 20
Brown shroom, 3, 20
Cactus, 3, 50
Reeds, 3, 50
Pumpkin, 4, 20
Pumpkin stem, 3, 20
Brown shroom block, 3, 20
Red shroom block, 3, 20
Melon, 4, 20
Melon stem, 3, 20
Vine, 2, 50
Mycelium, 1, 80
Dragon Egg, 250, 1
Cocoa, 3, 20
Carrots, 4, 20
Potatoes, 4, 20

# Witchery
Demon Heart, 40, 2
Belladonna Seeds, 4, 20
Mandrake Seeds, 4, 20
Artichoke Seeds, 4, 20
Snowbell Seeds, 4, 20
Ember Moss, 4, 20
Glint Weed, 2, 20
Empty Critter Snare, 2, 10
Blood Poppy, 2, 10
Grassper, 2, 10
Wispy Cotton, 3, 20
Infinity Egg, 1000, 1
Spanish Moss, 3, 20
Rowan Leaves, 4, 50
Alder Leaves, 4, 50
Hawthorn Leaves, 4, 50
Rowan Log, 3, 100
Alder Log, 3, 100
Hawthorn Log, 3, 100

# Generic
Any block that inherits from BlockCrop, 2, 4
Any block that inherits from BlockFlower, 2, 4
```

## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Altar;

# Methods
# [Void] Registers a new custom Power Source
Altar.registerPowerSource(IBlock iBlock, int factor, int limit)

# [Void] Registers a new custom Power Source by oreDict")
Altar.registerPowerSource(IOreDictEntry oreDictEntry, int factor, int limit)

# [Void] Unregisters a previously-registered custom Power Source")
void Altar.unregisterPowerSource(IBlock iBlock)

# [Void] Unregisters a previously-registered custom Power Source by oreDict")
Altar.unregisterPowerSource(IOreDictEntry oreDictEntry)

# [Void] Unregisters a default Witchery Power Source. Since this is applied at the end, always wins on custom power sources") Altar.unregisterWitcheryPowerSource(IBlock iBlock)

# [Void] Unregisters a default Witchery Power Source by oreDict. Since this is applied at the end, always wins on custom power sources")
Altar.unregisterWitcheryPowerSource(IOreDictEntry oreDictEntry)
```

## Examples
```
import mods.smokeythebandicoot.witcherycompanion.Altar;

# Adds all blocks that have a corresponding <ore:oreAmber> ItemStack as a power source with Factor 100 and limit of 2
# This means all amber ores from all mods (Thaumcraft, Biomes O Plenty, ecc)
Altar.registerPowerSource(<ore:oreAmber>, 100, 2);

# Removes only the Thaumcraft version of Amber Ore 
Altar.unregisterPowerSource(<thaumcraft:ore_amber>);

# Removes dirt as a power-source providing block
# Since dirt is added by Witchery, Altar.unregisterPowerSource won't work, this method must be used instead
Altar.unregisterWitcheryPowerSource(<minecraft:dirt>);
```