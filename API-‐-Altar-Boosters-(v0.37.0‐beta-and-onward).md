# Introduction
Altar API allows modders to add, remove or change the properties of anything related to Altars, including:
* Altar Power Sources: special blocks that increase the amount of maximum power when they are in a certain range of the Altar
* Altar Boosters: special blocks and items that modify the altar properties when they are placed on top of it

## Pre-requisites
Requires `"Altar - Tweak Enable Crafttweaker Compat"=true`

# Altar Power Sources
## Default Boosters
Witchery adds some blocks by default. Each power source has a 3 parameters:
* The `Factor` that is how much it increases the maximum power of the altar
* The `Limit` that is the maximum amount of instances of the same booster that actually provide an increase in power
* An optional `Representative Item` that is used for things like JEI, and represents the booster (for example What to represent the Wheat Crop). By default, the API tries to get the item version of the block
Those blocks can be removed with the Api

| Block | Factor | Limit | Representative Item |
|-------|--------|-------|---------------------|
| Grass | 2 | 80 ||
| Dirt | 1 | 80 ||
| Farmland | 1 | 100 ||
| Tall Grass | 3 | 50 ||
| Yellow Flower | 4 | 30 ||
| Red Flower | 4 | 30 ||
| Wheat Crop | 4 | 20 | Wheat Seeds |
| Water | 1 | 50 | Water Bucket |
| Red Mushroom | 3 | 20 ||
| Brown Mushroom | 3 | 20 ||
| Cactus | 3 | 50 ||
| Sugar Cane | 3 | 50 ||
| Pumpkin | 4 | 20 ||
| Pumpkin Stem | 3 | 20 | Pumpkin Seeds |
| Brown Mushroom Block | 3 | 20 ||
| Red Mushroom Block | 3 | 20 ||
| Melon Block | 4 | 20 ||
| Melon Stem | 3 | 20 | Melon Seeds |
| Vine | 2 | 50 ||
| Mycelium | 1 | 80 ||
| Cocoa | 3 | 20 ||
| Carrots | 4 | 20 ||
| Potatoes | 4 | 20 ||
| Dragon Egg | 250 | 1 ||
| Demon Heart | 40 | 2 ||
| Belladonna Seeds | 4 | 20 ||
| Mandrake Seeds | 4 | 20 ||
| Artichoke Seeds | 4 | 20 ||
| Snowbell Seeds | 4 | 20 ||
| Spanish Moss | 3 | 20 ||
| Glint Weed | 2 | 20 ||
| Empty Critter Snare | 2 | 10 ||
| Blood Poppy | 2 | 10 ||
| Grassper | 2 | 10 ||
| Wispy Cotton | 3 | 20 ||
| Infinity Egg | 1000 | 1 ||
| Ember Moss | 4 | 20 ||
| Rowan Leaves | 4 | 50 ||
| Alder Leaves | 4 | 50 ||
| Hawthorn Leaves | 4 | 50 ||
| Rowan Wood| 3 | 100 ||
| Alder Wood| 3 | 100 ||
| Hawthorn Wood| 3 | 100 ||


# Altar Boosters
Altar Boosters are blocks or items that, once placed on the altar, enhance its properties, for example increasing the recharge rate, range or maximum power multiplier. They are split in multiple categories: only one per category will have an effect on the altar. 
There are two kinds of altar boosters:
* Blocks: Blocks that are placed directly on top of the Altar. W:R already provides some examples, as Candelabra or Torch
* Placed Items: Items that are placed in-world when the top face of an Altar is right-clicked. Examples are Arthana or Pentacle.
The Altar Api allows to add, remove, modify all Altar Boosters, add or remove categories, including both Blocks and Placed Items
NOTE: In W:R items are added so that the one with the strongest effect "wins" over the others. Companion offers a way to decide which boosters take precedence using a Priority value. Higher priorities win over other boosters of the same category, even with lesser effects

## Blocks
W:R only considers one booster per type (the best one that is placed on the Altar).
While this priority is handled by W:R in-code, Companion API tries to make this more configurable, assigning a priority to each Altar Booster.
Infinity Egg is always applied at the end (hard-coded)

| Booster | Category | Max Power Multiplier Increase | Recharge Rate Multiplier Increase | Range | Enchantment Level | Priority |
|---------|----------|-------------------------------|-----------------------------------|-------|-------------------|----------|
| Skeleton Skull | SKULL | +1 | +1 | -- | -- | 100 |
| Wither Skull | SKULL | +2 | +2 | -- | -- | 100 |
| Player Skull | SKULL | +3 | +3 | -- | -- | 100 |
| Torch | CANDLE | -- | +1 | -- | -- | 100 |
| Candelabra | CANDLE | -- | +2 | -- | -- | 200 |
| Chalice | CHALICE | +1 | -- | -- | -- | 100 |
| Chalice (Filled) | CHALICE | +2 | -- | -- | -- | 200 |
| Infinity Egg | EGG | +10 | +10 | -- | -- | -- |

## Placed Items
Placed items are blocks or items that can be placed on top of the Altar. Blocks will be placed as items, meaning that they will not render as full blocks, but like blocks in Item Frames. They also do not have a priority, each of them will do its own effect
| Booster | Category | Max Power Multiplier Increase | Recharge Rate Multiplier Increase | Range | Enchantment Level |
|---------|----------|-------------------------------|-----------------------------------|-------|-------------------|
| Pentacle | -- | -- | -- | 2x | -- | 
| Arthana | -- | -- | -- | 2x | -- |
| Mystic Branch | -- | -- | -- | -- | +1 |


## Features
The `AltarApi` for Altar Boosters allows dynamic (un)registration of Altar Boosters. While Boosters can be registered and unregistered at any time, even after world load, it is a good idea to not modify them on the fly, and usually during late `PostInit`
```

-- WIP --

# Registers a new IBlockState as an Altar Booster of the specified type
void registerAltarBooster(IBlockState state, EAltarBoosterType type, AltarBoosterFunc booster)

# Registers all the valid IBlockStates of a block as an Altar Booster of the specified type
void registerAltarBooster(Block block, EAltarBoosterType type, AltarBoosterFunc booster)

# Unregisters the specified IBlockState as Altar Booster of the specified type
void unregisterAltarBooster(IBlockState state, EAltarBoosterType type)

# Unregisters all valid IBlockStates of the Block as Altar Booster of the specified type
void unregisterAltarBooster(Block block, EAltarBoosterType type)

# Returns true if the BlockState is a booster of the specified type
boolean isAltarBooster(IBlockState state, EAltarBoosterType type)

# Returns true if the specified blockstate is an Altar Booster
AltarBoosterFunc getBooster(IBlockState state, EAltarBoosterType type)
```

# AltarBoosterFunc
`AltarBoosterFunc` is a class that holds information about an Altar Booster:
- [priority] Its priority (so it takes precedence on other boosters of the same type)
- [consumer] How it boosts the Altar

Priority is an `int`. Higher priority means precedence
The Consumer is of AltarBoosterConsumer type, a @FunctionalInterface that:
- Takes 3 arguments as input (IBlockState, TileEntity, AltarBoosterInfo)
- Returns nothing

## Example
```
AltarApi.registerAltarBooster(
    Blocks.OAK_FENCE_GATE,      // The block in question: the OAK FENCE GATE
    EAltarBoosterType.SKULL,    // The booster type
    new AltarBoosterFunc(
        10,                     // the priority of the booster. Higher than the skulls'

        // The booster function. A lambda that takes in a triplet (state, tile, info)
        (state, tile, info) -> {

            // If the fence is OPEN, the altar recharge scale is multiplied by 2, otherwise incremented by 2
            if (state.getValue(BlockFenceGate.OPEN)) {
                info.newRechargeScale *= 2;
            }
            else {
                info.newRechargeScale += 2;
            }
        }
    )
);
```

# AltarBoosterInfo
`AltarBoosterInfo` is just a data class that holds information the Altar boost:
- recharge scale
- power scale
- range scale
- enhancement level

An `AltarBoosterInfo` is passed to the `AltarBoosterConsumer` by the API.
Only the booster with the highest priority of each group will be called
