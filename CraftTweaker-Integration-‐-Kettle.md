## Introduction
The CraftTweaker integration for the Kettle allows modpack makers to specify blockstates that act as a heat source for the Kettle.
By default, the only blocks that acts as a Heat source are block whose material is Material.FIRE

## Requirements
- This features requires `"Tweak Enable Crafttweaker Integration"=true` in config file to be enabled. This config defaults to true, as enabling it without using does not alter Kettle behaviour in any way
- Compatibility mode in Witchery: Resurrected config must be set to true for adding/removing recipes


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

## List of Witchery recipes' resource location
```
witchery:kettle/brew_hitchcock
witchery:kettle/brew_sprouting
witchery:kettle/brew_infection
witchery:kettle/brew_solid_sandstone
witchery:kettle/brew_raising
witchery:kettle/brew_sleep
witchery:kettle/flowing_spirit_brew
witchery:kettle/thorns_brew
witchery:kettle/brew_cursed_leaping
witchery:kettle/webs_brew
witchery:kettle/infernal_animus
witchery:kettle/brew_bats
witchery:kettle/brew_ice
witchery:kettle/brew_solid_sand
witchery:kettle/flying_ointment
witchery:kettle/soul_of_the_world
witchery:kettle/ghost_of_the_light
witchery:kettle/vines_brew
witchery:kettle/brew_love
witchery:kettle/brew_erosion
witchery:kettle/infusion_base
witchery:kettle/happenstance_oil
witchery:kettle/brew_wasting
witchery:kettle/solid_dirt_brew
witchery:kettle/brew_revealing
witchery:kettle/brew_frogs_tongue
witchery:kettle/mystic_unguent
witchery:kettle/brew_congealed_spirit
witchery:kettle/brew_solid_erosion
witchery:kettle/brew_grotesque
witchery:kettle/brew_depths
witchery:kettle/brew_solid_stone
witchery:kettle/spirit_of_otherwhere
witchery:kettle/brew_substitution
witchery:kettle/redstone_soup
witchery:kettle/brew_ink
```