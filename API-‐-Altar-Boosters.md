# Introduction
Altar boosters are special type of blocks or items that can be placed on top of an Altar to enhance some of its properties.
Witchery: Resurrected scans the blocks on top of the Altar and applies the boosts accordingly, keeping in mind that they are grouped under certain **types**, and the Altar can only receive a boost from each type. 
There are a total of 5 Altar Booster types:
- SKULLS
- CANDLES (Torch and Candelabra)
- CHALICE (Filled and Empty chalice)
- INFINITY (Infinity Egg)
- PLACED ITEMS (Arthana, Pentacle, etc) are handled a tad bit differently and are currently outside the scope of this API. This means that things like Pentacles, Arthana, etc. cannot be modified in any way (for now).
The API only allows changing SKULLS, CANDLE and CHALICE types.

## Altar Booster priority
As just said, W:R only considers one booster per type (the best one that is placed on the Altar). While this priority is handled by W:R in-code, Companion API tries to make this more configurable, assigning a priority to each Altar Booster.
Infinity Egg is always applied at the end (hard-coded)

# Default Altar capabilities
An umpowered Altar has the following stats:
- Power scale: 1 (max power multiplier, how much power the Altar can hold)
- Recharge scale: 1 (power speed multiplier, how fast the Altar replenishes depleted power)
- Range scale: 1 (range multiplier, how far the Altar powers things)
- Enhancement Level: 0 (increases by 18% the limit of each power source)

# Default Altar boosters (excluding Placed Items)
* Skull (SKULL type) - Priority: 100
  - Mob: +1 recharge scale, +1 power scale
  - Wither Skeleton: +2 recharge scale, +2 power scale
  - Player head: +3 recharge scale, +2 power scale
* Torch (CANDLE type) - Priority: 100
  - +1 recharge scale
* Candelabra (CANDLE type) - Priority: 200
  - +2 recharge scale
* Chalice (CHALICE type) - Priority: 100
  - Empty: +1 power scale
  - Full: +2 power scale
* Infinity Egg (INFINITY type)
  - x10 recharge scale, x10 power scale (creative-only)

## Pre-requisites
Requires `"Altar - Tweak Enable Crafttweaker Compat"=true`

## Features
The `AltarApi` for Altar Boosters allows dynamic (un)registration of Altar Boosters. While Boosters can be registered and unregistered at any time, even after world load, it is a good idea to not modify them on the fly, and usually during late `PostInit`
```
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
