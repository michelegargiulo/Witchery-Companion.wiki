## Introduction
The Crafttweaker integration for the Hobgoblin Trades allows modpack makers to specify the trades each Hobgoblin can have, based on their profession. It allows to specify new professions, and sets its trades, the chance that each trade has to appear, and a fallback trade in case no default trades are selected when generating the trades list.

## Requisites
This features requires the config option _Goblin - Tweak Custom Trades_ set to true (disabled by default)

## Important Notes
Enabling Goblin Custom Trades *will remove* all Witchery trades and professions from goblins.

## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.GoblinTrade;

# === Professions ===
# [boolean] Registers a new profession. At least on profession must exist in order for Hobgoblins to have trades. Takes in the name of the profession, returns true if the registration was successful
GoblinTrade.registerProfession(string name)

# [boolean] Un-registers a profession. Takes a profession name and returns true if the profession was removed correctly. If the profession did not exist, returns false
GoblinTrade.unregisterProfession(string name)

# === Fallback Trades ===
# [boolean] Sets the specified profession's fallback trade. The fallback trade is a trade that the profession gives when no trades have been generated for the goblin. This ensures that the Goblin has at least one valid trade
GoblinTrade.setProfessionFallbackTrade(string profession, IItemStack buy1, IItemStack buy2, IItemStack sell)

# [boolean] Removes the specified profession's fallback trade, meaning that the Hobgoblin won't have any trade if no trades are generated for its profession. Returns true on success
GoblinTrade.removeProfessionFallbackTrade(string profession)

# === Trades ===
# [boolean] Adds a trade to the specified profession. Multiple duplicate trades can be added, but they cannot be distinguished for successive removal. Returns true if the trade was added successfully. First item and sell item cannot be empty
GoblinTrade.addTrade(string profession, IItemStack buy1, IItemStack buy2, IItemStack sell)

# [boolean] Adds a trade to the specified profession. Multiple duplicate trades can be added, but they cannot be distinguished for successive removal. Returns true if the trade was added successfully. First item and sell item cannot be empty
GoblinTrade.addTrade(string profession, IItemStack buy1, IItemStack buy2, IItemStack sell, Float chance)

# [boolean] Removes a trade that has the exact inputs, outputs and chance
GoblinTrade.removeTrade(String profession, IIngredient buy1, IIngredient buy2, IIngredient sell, Float chance)

# [boolean] Removes any trade that has the specified ingredient as input, either as first or second item
GoblinTrade.removeTradesByInput(string profession, IIngredient buy)

# [boolean] Removes any trade that has the specified ingredient as input, either as first or second item and the exact chance
GoblinTrade.removeTradesByInput(string profession, IIngredient buy, float chance)

# [boolean] Removes any trade that has the specified ingredients as input
GoblinTrade.removeTradesByInputs(string profession, IIngredient buy1, IIngredient buy2)

# [boolean] Removes any trade that has the specified ingredients as input and the specified chance
GoblinTrade.removeTradesByInputs(string profession, IIngredient buy1, IIngredient buy2, float chance)

# [boolean] Removes any trade that has the specified ingredients as output
GoblinTrade.removeTradesByOutput(string profession, IIngredient sell)

# [boolean] Removes any trade that has the specified ingredients as output and the specified chance
GoblinTrade.removeTradesByOutput(string profession, IIngredient sell, float chance)
```