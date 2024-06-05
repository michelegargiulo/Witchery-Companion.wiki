## Introduction
The CraftTweaker integration for the Witch's Cauldron allows modpack makers to specify blockstates that act as a heat source for the Witch's Cauldron.
By default, the only block that acts as a Heat source is FIRE

## Requirements
This features requires `"Witch's Cauldron - Tweak Enable Crafttweaker Integration"=true` in config file to be enabled. This config defaults to true, as enabling it without using does not alter Witch Cauldron behaviour in any way


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Cauldron;

# Methods
# [void] Registers a new blockstate as a Cauldron heat source
Cauldron.registerHeatSourceBlockstate(crafttweaker.api.block.IBlockState blockstate)

# [void] Registers a new block as a Cauldron heat source
Cauldron.registerHeatSourceBlock(crafttweaker.api.block.IBlock block)

# [void] Removes a blockstate as a Cauldron heat source
Cauldron.removeHeatSourceBlockstate(crafttweaker.api.block.IBlockState blockstate)

# [void] Removes a block as a Cauldron heat source
Cauldron.removeHeatSourceBlock(crafttweaker.api.block.IBlock block)

# [boolean] Returns true if the "state" blockstate is a valid heat source for the cauldron
Cauldron.isHeatSource(IBlockState state)
```

## Examples
### Unregister fire as a heat source, and register Lava Source blocks as a valid one
```
import mods.smokeythebandicoot.witcherycompanion.Cauldron;

# Fire can no longer be used as a heat source
Cauldron.removeHeatSourceBlock(<blockstate:minecraft:fire>.getBlock());

# Lava source block is now a valid heat source
Cauldron.registerHeatSourceBlock(<minecraft:lava_still>);
```