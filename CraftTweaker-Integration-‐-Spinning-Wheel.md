## Introduction
The CraftTweaker integration for the Spinning Wheel allows modpack makers to add and remove recipes for the Spinning Wheel

## Requirements
- Compatibility mode in Witchery: Resurrected config must be set to true for adding/removing recipes


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.SpinningWheel;

# Methods
# [void] Registers a new recipe with the following parameters:
# result: the result of the recipe
# fibre: main input ingredient
# fibreCount: amount of main input ingredient required
# modifier1: first additional ingredient
# modifier2: second additional ingredient
# modifier3: third additional ingredient
SpinningWheel.registerRecipe(IItemStack result, IIngredient fibre, int fibreCount, IIngredient modifier1, IIngredient modifier2, IIngredient modifier3)

# [void] Removes a registered Spinning Wheel recipe with the specified resourceLocation
SpinningWheel.removeRecipe(String resourceLocation)
```

## List of Witchery recipes' resource location
```
witchery:spinning_wheel/web
witchery:spinning_wheel/golden_thread
witchery:spinning_wheel/tormented_twine
witchery:spinning_wheel/fanciful_thread
```