## Introduction
The CraftTweaker integration for the Spectral Familiar allows modpack makers to define custom groups of blocks that the Familiar searches after sniffing a specific item. The integration defines the item <-> group of blocks (Block states, to be specific), and can be used to make the Familiar search for ores added by other mods, for instance

## Requirements
- This features requires `"Spectral Familiar - Tweak Enable Crafttweaker Compat"=true` in config file to be enabled. This config defaults to true, as enabling it without using does not alter Spectral Familiar behaviour in any way


## Default Behavior
The following is a comprehensive list of items <--> ores associations that is included by Witchery: Resurrected
```
Coal -> Coal Ore, Diamond Ore, Emerald Ore
Iron Ingot -> Iron Ore, Diamond Ore, Emerald Ore
Gold Ingot -> Gold Ore, Diamond Ore, Emerald Ore
Redstone Dust -> Redstone Ore, Diamond Ore, Emerald Ore
Lapis Ore -> Lapis Ore, Diamond Ore, Emerald Ore
Diamond -> Diamond Ore, Emerald Ore
Emerald -> Diamond Ore, Emerald Ore
```


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.SpectralFamiliar;

# Methods
# [void] Adds a sniffable item that will trigger a search for any of the specified blockstates
SpectralFamiliar.addOreToSniff(IItemStack sniff, IBlockState... states)

# [void] Removes a block from all groups containing that block
SpectralFamiliar.removeOreToSniff(IBlockState state);

# [void] Removes a blocks from the set of blocks that the familiar looks for when sniffing the item
SpectralFamiliarApi.removeOreToSniff(IItemStack sniffable, IBlockState state);

# [void] Removes a sniffable and all the associated blocks
SpectralFamiliar.removeOreToSniff(IItemStack sniffable);

```

## Examples
```
# Import
import mods.smokeythebandicoot.witcherycompanion.SpectralFamiliar;

# Spectral familiar will look for Diamond blocks and Gold blocks when it sniffs an Apple
SpectralFamiliar.addOreToSniff(<minecraft:apple>, <blockstate:minecraft:diamond_block>, <blockstate:minecraft:gold_block>);

# The Spectral Familiar won't ever look for diamonds
# NOTE: By default, the 'Diamond' group is made up of Emerald Ore and Diamond Ore. This means that giving the 
# Spectral familiar a Diamond, will make it look only for Emerald Ores
SpectralFamiliar.removeOreToSniff(<blockstate:minecraft:diamond_ore>);

# The Spectral Familiar will only look for Coal Ore and Diamond Ore, if given Coal. Other groups will be unchanged
SpectralFamiliar.removeOreToSniff(<minecraft:coal>, <blockstate:minecraft:emerald_ore>);

# The Spectral Familiar won't accept Gold Ingots
SpectralFamiliar.removeOreToSniff(<minecraft:gold_ingot>);
```
