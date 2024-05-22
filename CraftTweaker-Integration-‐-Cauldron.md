## Introduction
The CraftTweaker integration for the Witch's Cauldron allows modpack makers to specify blockstates that act as a heat source for the Witch's Cauldron.
By default, the only block that acts as a Heat source is FIRE


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Cauldron;

# Methods
# Registers a new blockstate as a Cauldron heat source
void Cauldron.registerHeatSourceBlockstate(crafttweaker.api.block.IBlockState blockstate)

# Registers a new block as a Cauldron heat source
void Cauldron.registerHeatSourceBlock(crafttweaker.api.block.IBlock block)

# Removes a blockstate as a Cauldron heat source
void Cauldron.removeHeatSourceBlockstate(crafttweaker.api.block.IBlockState blockstate)

# Removes a block as a Cauldron heat source
void Cauldron.removeHeatSourceBlock(crafttweaker.api.block.IBlock block)

# Returns true if the "state" blockstate is a valid heat source for the cauldron
boolean Cauldron.isHeatSource(IBlockState state)
```

## Examples
### Unregister fire as a heat source, and register Lava Source blocks as a valid one
```
import mods.smokeythebandicoot.witcherycompanion.Cauldron;

# Fire can no longer be used as a heat source
Cauldron.removeHeatSourceBlock(<minecraft:fire>);

# Lava source block is now a valid heat source
Cauldron.registerHeatSourceBlock(<minecraft:lava_still>);
```