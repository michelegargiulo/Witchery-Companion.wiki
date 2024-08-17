# Introduction
The CraftTweaker integration for Bark Belt allows modpack makers to specify blocks and blockstates that can recharge the Bark Belt item when worn. By default, only vanilla Grass and Mycelium blocks recharge it.

# Requirements
This features requires "Bark Belt - Tweak Enable Crafttweaker Integration"=true in config file to be enabled. This config defaults to true, as enabling it without using does not alter Bark Belt behaviour in any way

# Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.BarkBelt;

# Methods
# [boolean] Registers a new ingredient as a valid block that recharges Bark Belt. Returns true if at least one non-air block has been added
BarkBelt.registerBlock(IIngredient ingredient);

# [boolean] Registers a new Block as a valid block that recharges Bark Belt
BarkBelt.registerBlock(IBlock block);

# [boolean] Registers a new Blockstate as a valid block that recharges Bark Belt
BarkBelt.registerBlockstate(IBlockState state)

# [boolean] Un-registers a new Block as a valid block that recharges Bark Belt
BarkBelt.removeBlock(IBlock block);

# [boolean] Un-registers a Blockstate as a valid block that recharges Bark Belt
BarkBelt.removeBlockstate(IBlockState state);

# [boolean] Returns true if the block recharges Bark Belt
BarkBelt.canRechargeBarkBelt(IBlock block)

# [boolean] Returns true if the blockstate recharges Bark Belt
BarkBelt.canRechargeBarkBelt(IBlockStateblock)
```