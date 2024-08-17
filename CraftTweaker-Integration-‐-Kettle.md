## Introduction
The CraftTweaker integration for the Kettle allows modpack makers to specify blockstates that act as a heat source for the Kettle.
By default, the only blocks that acts as a Heat source are block whose material is Material.FIRE

## Requirements
This features requires `"Tweak Enable Crafttweaker Integration"=true` in config file to be enabled. This config defaults to true, as enabling it without using does not alter Kettle behaviour in any way


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Kettle;

# Methods
# [void] Registers an heat source specified as an IBlockState. Must be placed immediately below the kettle
Kettle.registerHeatSourceBlockstate(IBlockState blockstate)

# [void] Registers an heat source specified as a Block. Must be placed immediately below the kettle
Kettle.registerHeatSourceBlock(IBlock block)

# [void] Removes an heat source specified as a Block
Kettle.removeHeatSourceBlockstate(IBlockState blockstate)

# [void] Removes an heat source specified as a Block
Kettle.removeHeatSourceBlock(IBlock block)

# [boolean] Returns true if the specified IBlockState is a valid Cauldron Heat Source
Kettle.isHeatSource(IBlockState state)
```

## Examples
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Kettle;
import crafttweaker.block.IBlock;
import crafttweaker.item.IItemStack;

# All Thaumcraft Nitor variants are valid heat blocks
for nitorItem in <ore:nitor>.items {
  Kettle.registerHeatSourceBlock(nitorItem as IBlock);
}

```