## Introduction
The CraftTweaker integration for the Brazier allows modpack makers to add _summoning_ and _effect_ recipes and remove _any type_ of Brazier recipe.<br>
Summoning recipes are recipes that burn ingredients for a certain amount of time and will summon one or two entities at the end.<br>
Effect recipes are recipes that burn ingredients for a certain amount of time, and for some time a Potion Effect will be applied in a radius surrounding the Brazier.

## Requirements
- Compatibility mode in Witchery: Resurrected config must be set to true for adding/removing recipes


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Brazier;

# Methods
# [void] Registers a new recipe with the following parameters:
# input1: first input
# input2: second input
# input3: third input
# burnTime: time that the recipe burns for. Summon happens after this amount of time
# needsPower: if true, consumes Altar Power continuously
# summon: creature to summon
# extra: extra creature to summon
Brazier.registerSummoningRecipe(IIngredient input1, IIngredient input2, IIngredient input3, int burnTime, boolean needsPower, IEntityCreature summon, IEntityCreature extra)

# [void] Registers a new recipe with the following parameters:
# input1: first input
# input2: second input
# input3: third input
# burnTime: time that the recipe burns for. Summon happens after this amount of time
# needsPower: if true, consumes Altar Power continuously
# potion: potion effect to apply
# radius: radius in blocks where the potion effect is applied to
Brazier.registerEffectRecipe(IIngredient input1, IIngredient input2, IIngredient input3, int burnTime, boolean needsPower, IPotion potion, int radius)

# [void] Removes a registered Brazier recipe with the specified resourceLocation
Brazier.removeRecipe(String resourceLocation)
```

## List of Witchery recipes' resource location
```
witchery:brazier/strength
witchery:brazier/poltergeist
witchery:brazier/graveyard_mist
witchery:brazier/resistance
witchery:brazier/banshee
witchery:brazier/invisibility
witchery:brazier/drain_growth
witchery:brazier/spectre
```