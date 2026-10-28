## Introduction
The Brew of Flowers CraftTweaker integration allows modpack makers to specify which blockstates are considered flowers by the Brew of Flowers (using the Flowers brew effect) and in which biome each of them can spawn.

## Requirements
This feature requires the config option _Brew of Flowers - Tweak Effect With Crafttweaker_ set to true (enabled by default)

## Important Note
The Brew performs an operation on a cylinder of blocks centered on the impact. It scans nearby blocks for valid flower spawning. Each flower performs a check to see if the block can be placed (for example, Dandelions cannot be placed on Sand). The integration technically can specify anything as "flower", even full blocks and probably fluids, but they must succeed the "can this block be placed here?" check. This check is done by the spawned flower.
NOTE: Witchery does not care about the biome flowers spawn in. To avoid altering Witchery behavior by default, Witchery Companion keeps a list of flowers that can spawn in any biome, but allows this integration to specify which flowers can only spawn in Biomes that have specific [Biome Types](https://mcreator.net/wiki/minecraft-forge-biome-dictionary-types-list). If a biome has at least one of the Types where a flower can spawn, such flower is considered for spawning.
NOTE 2: By default, Witchery: Resurrected the following flowers to be spawned: minecraft:yellow_flower and minecraft:red_flower with meta that goes from 0 to 8, so Dandelions, Poppies, Blue Orchids, Alliums, Azure Bluets, Red/Orange/White/Pink Tulips and Oxeye Daisies


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.BrewOfFlowers

# Methods
# [void] Adds a new flower that can spawn in all biomes
BrewOfFlowers.addFlower(IBlockState flower);

[void] Adds a new flower that can spawn in the specified biome types
BrewOfFlowers.addFlower(IBlockState flower, String... biomeTypes)

[void] Completely removes the flower from spawning
BrewOfFlowers.removeFlower(IBlockState flower)

[void] Prevents the flower from spawning in the specified biome types. pass null as biome types to refer to the 'any type' list
BrewOfFlowers.removeFlower(IBlockState flower, String... biomeTypes)
```


## Examples
```
import mods.smokeythebandicoot.witcherycompanion.FlowersBrew;

# Completely prevents Dandelions to ever be spawned as flowers
FlowersBrew.removeFlower(<blockstate:minecraft:yellow_flower>);

# Completely prevents Red Tulips to ever be spawned as flowers
FlowersBrew.removeFlower(<blockstate:minecraft:red_flower:type=red_tulip>);

# Removes Pink Tulips as valid flower spawning in any biome, while still keeping them for spawning in PLAINS biomes
# If the biome does not contain a PLAINS type, pink tulips won't spawn
FlowersBrew.addFlower(<blockstate:minecraft:red_flower:type=pink_tulip>, "PLAINS");
FlowersBrew.removeFlower(<blockstate:minecraft:red_flower:type=pink_tulip>, null);

# Add Gold blocks as spawn in HOT biomes and Diamond blocks in COLD ones
FlowersBrew.addFlower(<blockstate:minecraft:gold_block>, "HOT");
FlowersBrew.addFlower(<blockstate:minecraft:diamond_block>, "COLD");
```