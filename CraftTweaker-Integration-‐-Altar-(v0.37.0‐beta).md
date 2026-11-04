## Introduction
The Crafttweaker integration for the Altar allows modpack makers to add, remove or modify the effects of both Altar Boosters and Altar Power Sources.
See The API - Altar Wiki page for more information about what they are and what they do.

## Important Note
Witchery Altar scans for surrounding blocks, looking for ones that are specified as Power Source. The Altar **does not** differentiate between the blockstates of each block. This means that all the blocks that have the same registry name but different meta, will count towards the same limit.
For example, the altar cannot distinguish the various colors of wool, and will be considered the same block.

## Pre-added blocks
Witchery adds by itself a few blocks or oredicts that give Altar power. 
Altar integration proceeds to alter the list of blocks in the following order:
1. Adding custom blocks first
2. Adding Witchery pre-added blocks
3. Applying removals
Below a list of pre-added blocks in the format <block>, <factor>, <limit>
```
# Oredicts
treeSapling, 4, 20
logWood, 2, 50
treeLeaves, 3, 100

# Minecraft
Grass, 2, 80
Dirt, 1, 80
Farmland, 1, 100
Tall Grass, 3, 50
Yellow Flower, 4, 30
Red Flower, 4, 30
Wheat, 4, 20
Water, 1, 50
Red shroom, 3, 20
Brown shroom, 3, 20
Cactus, 3, 50
Reeds, 3, 50
Pumpkin, 4, 20
Pumpkin stem, 3, 20
Brown shroom block, 3, 20
Red shroom block, 3, 20
Melon, 4, 20
Melon stem, 3, 20
Vine, 2, 50
Mycelium, 1, 80
Dragon Egg, 250, 1
Cocoa, 3, 20
Carrots, 4, 20
Potatoes, 4, 20

# Witchery
Demon Heart, 40, 2
Belladonna Seeds, 4, 20
Mandrake Seeds, 4, 20
Artichoke Seeds, 4, 20
Snowbell Seeds, 4, 20
Ember Moss, 4, 20
Glint Weed, 2, 20
Empty Critter Snare, 2, 10
Blood Poppy, 2, 10
Grassper, 2, 10
Wispy Cotton, 3, 20
Infinity Egg, 1000, 1
Spanish Moss, 3, 20
Rowan Leaves, 4, 50
Alder Leaves, 4, 50
Hawthorn Leaves, 4, 50
Rowan Log, 3, 100
Alder Log, 3, 100
Hawthorn Log, 3, 100

# Generic
Any block that inherits from BlockCrop, 2, 4
Any block that inherits from BlockFlower, 2, 4
```

## Altar Power Sources
### Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Altar;

# Methods
# [void] Registers a new custom Power Source
Altar.registerPowerSource(IBlock iBlock, int factor, int limit)

# Methods
# [void] Registers a new custom Power Source
Altar.registerPowerSource(IBlock iBlock, int factor, int limit, IIngredient representativeItem)

# [void] Registers a new custom Power Source by oreDict
Altar.registerPowerSource(IOreDictEntry oreDictEntry, int factor, int limit)

# [void] Registers a new custom Power Source by oreDict
Altar.registerPowerSource(IOreDictEntry oreDictEntry, int factor, int limit, IIngredient representativeItem)

# [void] Unregisters a previously-registered custom Power Source
void Altar.unregisterPowerSource(IBlock iBlock)

# [void] Unregisters a previously-registered custom Power Source by oreDict
Altar.unregisterPowerSource(IOreDictEntry oreDictEntry)

# [void] Unregisters a default Witchery Power Source. Since this is applied at the end, always wins on custom power sources") 
Altar.unregisterWitcheryPowerSource(IBlock iBlock)

# [void] Unregisters a default Witchery Power Source by oreDict. Since this is applied at the end, always wins on custom power sources")
Altar.unregisterWitcheryPowerSource(IOreDictEntry oreDictEntry)
```


## Altar Boosters
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Altar;

# [void] Registers a new IBlockState as an Altar Booster of the specified type and Altar boosting increments. Valid boosterTypes: SKULL, CANDLE, CHALICE, EGG
# NOTE: The increments are additive, so if you want that your booster has no effect on a particular feature (es. Range), set the increment (es. rangeIncrement) to 0
Altar.registerAltarBooster(IBlockState state, int priority, String boosterType, int rechargeIncrement, int powerIncrement, int rangeIncrement, int enhancementIncrement)

# [void] Registers all the valid IBlockStates of a block as an Altar Booster of the specified type. Valid boosterTypes: SKULL, CANDLE, CHALICE, EGG
# NOTE: The increments are additive, so if you want that your booster has no effect on a particular feature (es. Range), set the increment (es. rangeIncrement) to 0
Altar.registerAltarBooster(IBlock block, int priority, String boosterType, int rechargeIncrement, int powerIncrement, int rangeIncrement, int enhancementIncrement)

# [void] Registers a new IBlockState as an Altar Booster of the specified type, with increments and multipliers for recharge rate, max power, range and enhancement level. All increments are summed first, then multipliers are applied. Only the booster with the highest priority of each type counts. Valid boosterTypes: SKULL, CANDLE, CHALICE, EGG
Altar.registerAltarBooster(IBlockState state, int priority, String boosterType, 
                           int rechargeIncrement, int powerIncrement, int rangeIncrement, int enhancementIncrement,
                           int rechargeMultiplier, int powerMultiplier, int rangeMultiplier, int enhancementMultiplier)

# [void] Registers all the valid IBlockStates of a block as an Altar Booster of the specified type, with increments and multipliers for recharge rate, max power, range and enhancement level. All increments are summed first, then multipliers are applied. Only the booster with the highest priority of each type counts. Valid boosterTypes: SKULL, CANDLE, CHALICE, EGG
Altar.registerAltarBooster(IBlock block, int priority, String boosterType, 
                           int rechargeIncrement, int powerIncrement, int rangeIncrement, int enhancementIncrement,
                           int rechargeMultiplier, int powerMultiplier, int rangeMultiplier, int enhancementMultiplier)

# [void] Unregisters the specified IBlockState as Altar Booster of the specified type. Valid boosterTypes: SKULL, CANDLE, CHALICE, EGG
Altar.unregisterAltarBooster(IBlockState state, String boosterType)

# [void] Unregisters all valid IBlockStates of the Block as Altar Booster of the specified type. Valid boosterTypes: SKULL, CANDLE, CHALICE, EGG
Altar.unregisterAltarBooster(IBlock block, String boosterType)
```

## Placed Items
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Altar;

# [boolean] Allows the items to be placed on top of the Altar, like the Arthana. By default only Arthana, Mystic Branch and Kobolite Pentacle can be placed. NOTE: only those three have an effect on the Altar, any other placed item is just decoration. Matching ignores NBT, and ignores the metadata of items that do not have subtypes (and of damageable items); use a wildcard metadata (<item:*>) to match every metadata. Returns true if at least one item was added
Altar.addPlacedItem(IIngredient ingredient)

# [boolean] The items can not be placed on top of the Altar anymore. Works on the default ones too (Arthana, Mystic Branch, Kobolite Pentacle). Returns true if at least one item was removed
Altar.removePlacedItem(IIngredient ingredient)

# [void] Removes every item from the list of items that can be placed on top of the Altar, defaults included
Altar.clearPlacedItems()

# [void] Makes the items Altar boosters when placed on top of the Altar (and makes them placeable). Increments for recharge rate, max power, range and enhancement level are summed with those of every other booster. Each booster counts only once per Altar, however many items trigger it. Defaults: Arthana range +1, Mystic Branch enhancement +1. Registering an item again replaces its booster
Altar.registerPlacedItemBooster(IIngredient ingredient, int rechargeIncrement, int powerIncrement, int rangeIncrement, int enhancementIncrement)

# [void] Makes the items Altar boosters when placed on top of the Altar (and makes them placeable), with increments and multipliers for recharge rate, max power, range and enhancement level. All increments of all boosters are summed first, then multipliers are applied. Each booster counts only once per Altar. Defaults: Arthana range +1, Mystic Branch enhancement +1, Kobolite Pentacle recharge x2. Registering an item again replaces its booster
Altar.registerPlacedItemBooster(IIngredient ingredient,
                                int rechargeIncrement, int powerIncrement, int rangeIncrement, int enhancementIncrement,
                                int rechargeMultiplier, int powerMultiplier, int rangeMultiplier, int enhancementMultiplier)

# [boolean] The items do not boost the Altar anymore when placed (they stay placeable, use removePlacedItem to change that). Works on the default ones too. Returns true if at least one item was a booster
Altar.unregisterPlacedItemBooster(IIngredient ingredient)

# [void] Removes every placed item booster, defaults included: no placed item boosts the Altar anymore
Altar.clearPlacedItemBoosters()

# [boolean] Returns true if the item can be placed on top of the Altar
Altar.canPlaceItem(IItemStack stack)
```
