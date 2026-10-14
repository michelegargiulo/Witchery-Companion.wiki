## Introduction
The CraftTweaker integration for the Witch's Cauldron allows modpack makers to manage cauldron recipes and specify blockstates that act as a heat source for the Witch's Cauldron. By default, the only block that acts as a Heat source is FIRE.
For now, it is not possible to specify new rituals or change existing ones.

## Requirements
- This features requires `"Witch's Cauldron - Tweak Enable Crafttweaker Integration"=true` in config file to be enabled. This config defaults to true, as enabling it without using does not alter Witch Cauldron behaviour in any way
- This features requires `Witch's Cauldron - Fix Custom Recipe Ingredients` in the config file to be enabled (enabled by default). This config fixes an critical bug that prevents ingredients that have no effect in a brew to be accepted by the Witch's Cauldron. Disabling it while using CrT integration might result in inability to craft the custom recipes, unexpected effects and crashes in some cases.
- Compatibility mode in Witchery: Resurrected config must be enabled for adding/removing recipes


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Cauldron;

# Methods
# [void] Registers a new blockstate as a Cauldron heat source
Cauldron.registerHeatSourceBlockstate(IBlockState blockstate)

# [void] Registers a new block as a Cauldron heat source
Cauldron.registerHeatSourceBlock(IBlock block)

# [void] Removes a blockstate as a Cauldron heat source
Cauldron.removeHeatSourceBlockstate(IBlockState blockstate)

# [void] Removes a block as a Cauldron heat source
Cauldron.removeHeatSourceBlock(IBlock block)

# [boolean] Returns true if the "state" blockstate is a valid heat source for the cauldron
Cauldron.isHeatSource(IBlockState state)

# [void] Registers a new recipe. The reqired ingredients will be the 'inputs', in any order, plus a trigger ingredient
Cauldron.registerRecipe(IItemStack result, IIngredient trigger, int power, IIngredient[] inputs)

# [void] Removes an existing recipe. For better efficiency and precision, a string representing a resource location needs to be provided. The format should be <modid:path>, for example: "witchery:kettle/brew_sleep".
A list of all default witchery recipes' resource locations can be found below
Cauldron.removeRecipe(String resourceLocation)
```

## Examples
### Managing Heat sources
```
# Unregister fire as a heat source, and register Lava Source blocks as a valid one

import mods.smokeythebandicoot.witcherycompanion.Cauldron;

# Fire can no longer be used as a heat source
Cauldron.removeHeatSourceBlock(<blockstate:minecraft:fire>.getBlock());

# Lava source block is now a valid heat source
Cauldron.registerHeatSourceBlock(<minecraft:lava_still>);
```

### Managing recipes
```
# Adds a new recipe that takes any dustRedstone, a Blue Orchid and a Sponge (needs to be last) and with 1000 altar power gives the player a potion of water breathing

import mods.smokeythebandicoot.witcherycompanion.Cauldron;
import crafttweaker.item.IIngredient;
import crafttweaker.item.IItemStack;

val water_breathing_potion as IItemStack = <minecraft:potion>.withTag({Potion: "minecraft:water_breathing"});

Cauldron.registerRecipe(water_breathing_potion, <minecraft:sponge>, 1000, [<ore:dustRedstone>, <minecraft:red_flower:1>] as IIngredient[]);

Cauldron.removeRecipe("witchery:cauldron/mutandis");
```

## List of Witchery recipe resource location
```
witchery:cauldron/nether_wart
witchery:cauldron/pit_traps/pit_grass
witchery:cauldron/boiled_meat/cooked_porkchop
witchery:cauldron/boiled_meat/cooked_chicken
witchery:cauldron/rotten_flesh
witchery:cauldron/mutating_sprig
witchery:cauldron/luck_drop
witchery:cauldron/boiled_meat/cooked_odd_porkchop
witchery:cauldron/chalk/heart_circle_glyph
witchery:cauldron/chalk/infernal_circle_glyph
witchery:cauldron/pit_traps/pit_dirt
witchery:cauldron/boiled_meat/cooked_sheep_liver
witchery:cauldron/mutandis_extremis
witchery:cauldron/boiled_meat/cooked_beef
witchery:cauldron/mutandis
witchery:cauldron/chalk/otherwhere_circle_glyph
witchery:cauldron/boiled_meat/cooked_mutton
witchery:cauldron/end_stone
witchery:cauldron/player_compass
```