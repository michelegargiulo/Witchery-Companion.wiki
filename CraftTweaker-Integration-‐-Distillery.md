## Introduction
The CraftTweaker integration for the Distillery allows modpack makers to manage recipes for the Distillery

## Requirements
- Compatibility mode in Witchery: Resurrected config must be enabled


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Distillery;

# Methods
# [void] Registers a new recipe. The reqired ingredients will be the 'inputs', in any order, plus a trigger ingredient
Cauldron.registerRecipe(IItemStack result, IIngredient trigger, int power, IIngredient[] inputs)

# [void] Removes an existing recipe. For better efficiency and precision, a string representing a resource location needs to be provided. The format should be <modid:path>, for example: "witchery:kettle/brew_sleep".
A list of all default witchery recipes' resource locations can be found below
Cauldron.removeRecipe(String resourceLocation)
```

## Examples
```
import mods.smokeythebandicoot.witcherycompanion.Distillery;

# Fire can no longer be used as a heat source
Cauldron.removeHeatSourceBlock(<blockstate:minecraft:fire>.getBlock());

# Lava source block is now a valid heat source
Cauldron.registerHeatSourceBlock(<minecraft:lava_still>);
```

## List of Witchery recipe resource location
```
witchery:distillery/ender_dew
witchery:distillery/focused_will
witchery:distillery/goddess_tear
witchery:distillery/diamong_vapor
witchery:distillery/purity_odour
witchery:distillery/diamond_vapor_infenal_blood
witchery:distillery/gypsum
witchery:distillery/netherrack_infenal_blood
witchery:distillery/glowstone_dust
```