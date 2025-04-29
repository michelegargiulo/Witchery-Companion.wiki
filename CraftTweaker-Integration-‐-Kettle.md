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

# [void] Registers a new recipe with the following parameters:
# result: result of the recipe
# requiredPower: altar power required to perform the recipe
# hatBonus: how many additional brews to give to a player that has is wearing a Babas' hat or Witch hat 
# familiarPower: string representing the required familiar power. Refer to "List of Familiar Powers" list below. If null, no familair is required
# dimension: dimension id. If null, the recipe is valid in any dimension. Otherwise, the recipe can be performed only in the specified dimension. Use the command `/forge dimensions` for a list of your registered dimensions and their IDs
# isSpecial: if true, adds a paragraph in the Brews and Infusions book for a small description, editable with lang files. Set to false if you do not intend to add a description or if you're using Patchouli documentation shipped with Witchery: Companion
# inputs: inputs of the recipes. If the list is longer than 6 elements, only the first six will be considered. An array can be passed as well
registerRecipe(IItemStack result, float requiredPower, int hatBonus, String familiarPower, Integer dimension, boolean isSpecial, IIngredient... inputs)

# [void] Removes a Kettle recipe by recipe ID
# resourceLocation: ID of the recipe to remove
# removeRecipe(String resourceLocation)
```

## Examples
### Manage Heat Sources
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

### Manage recipes
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Kettle;

# Registers a new recipe that gives an Apple, requires 550 Altar power, has 0 chance of bonus, does not require familiar power or dimension and takes a bunch of ingredients as input
Kettle.registerRecipe("witcherycompanion:yummy_apples", <minecraft:apple>, 550, 0, null, null, false,
<minecraft:iron_ingot>, <minecraft:sapling:0>, <ore:logWood>, <ore:dustRedstone>,
<minecraft:emerald>, <minecraft:diamond>);

# Same as above, but this recipe requires "brew_matery" familiar power (given by toads) and requires Nether dimension (ID -1)
Kettle.registerRecipe("witcherycompanion:what_wheat", <minecraft:wheat>, 1, 0, "brew_mastery", -1, false,
<minecraft:iron_ingot>, <minecraft:dye:4>, <ore:logWood>, <ore:dustRedstone>,
<minecraft:emerald>, <minecraft:diamond>);

# Removes the Mystic Unguent Kettle recipe
Kettle.removeRecipe("witchery:kettle/mystic_unguent");
```

## List of Familiar Powers
```
Owl familiar: "broom_mastery"
Cat familiar: "curse_mastery"
Toad familiar: "brew_mastery"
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