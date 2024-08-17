## Introduction
CraftTweaker integration for Infernal Imps allows modpack makers to specify custom Shinies and Gifts for Infernal Imp trading.
Shinies are items that the Imp considers valuable. Each shiny can have a different value, called "affection boost". Once enough value is given to the Imp, it will give the player a Gift.
Imps will always accept the same items, in no particular order and regardless of which or how many gifts they handed to the player. Gifts order on the other hand, is fixed. Each gift can be set as a random gift (randomly selected from `witchery/loot_tables/entities/imp_gift.json`) or a pre-set gift. Once all gifts are given to the player, the Imp will give random gifts from the same loot table. Vanilla Witchery gives the player four fixed gifts and them random (hardcoded) gifts.

## More details on Imp gifting
Witchery:Companion makes quite a few changes to Imp gifting.
Witcehry:Resurrected logic is simple and hardcoded. Companion expands it at the cost of more complexity.

Witchery: Resurrected behaviour:
Imp receives shiny -> Imp gives gift
Once the Imp run out of gifts, random gifts (hardcoded) will be given

Witchery: Companion behaviour:
Imp receives shiny -> Imp gives gifts
If a gift is set and `"Flame Imp - Tweak Custom Extra Items"=true` -> selects a gift from the `imp_gift.json` loot table. Otherwise, Companion gives one of the Witchery hard-coded items
If the loot table does not generate any item, if `"Flame Imp - Tweak Custom Gifts Fallback"=true` Companion gives one of the Witchery hard-coded items. If false, and Companion is not allowed to fallback to Witchery items, no items will be gifted, despite the fact that a success message will be printed in the chat

## Requisites
This features requires `"Flame Imp - Tweak Custom Shinies"=true` and `"Flame Imp - Tweak Custom Gifts"=true` in config file to be enabled. This config defaults to true, as enabling it without using does not alter Flame Imp behaviour in any way

## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.InfernalImp;

# [boolean] Adds a new shiny with the defined affection boost. Affection boost must be positive or item won't be registered. Returns true on success
InfernalImp.addShiny(IItemStack shiny, int affectionBoost);

# [boolean] Removes a shiny from the shiny list. Imp won't consider the item valuable anymore
InfernalImp.removeShiny(IItemStack shiny)

# [boolean] Returns true if the given item is a shiny
InfernalImp.isShiny(IItemStack shiny)

# [int] Returns the given item affection boost. Returns 0 if the item is not a shiny
InfernalImp.getAffectionBoost(IItemStack shiny)

# [IItemStack] Returns the set gift that has been set for the specified index. Returns null if no fixed gift is set for the index
InfernalImp.getGift(int index)

# [void] Sets the provided IItemStack as the given item for the index
setGift(IItemStack gift, int index)
```