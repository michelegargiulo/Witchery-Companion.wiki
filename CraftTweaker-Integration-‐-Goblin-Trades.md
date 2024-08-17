# Introduction
The Crafttweaker integration for the Hobgoblin Trades allows modpack makers to specify the trades each Hobgoblin can have, based on their profession. It allows to specify new professions, and sets its trades, the chance that each trade has to appear, and a fallback trade in case no default trades are selected when generating the trades list.

# Requisites
This features requires the config option _Goblin - Tweak Custom Trades_ set to true (disabled by default)

# Important Notes
- Enabling Goblin Custom Trades *will remove* all Witchery trades and professions from goblins.
- API and syntax changed starting from version 0.30.0-beta. In this page documentation is reported for both

# Latest version (0.30.0-beta to current)
## Import
```
# Main
import mods.smokeythebandicoot.witcherycompanion.GoblinTrading;
# Optional imports
import mods.smokeythebandicoot.witcherycompanion.GoblinProfession;
import mods.smokeythebandicoot.witcherycompanion.GoblinTrade;
```

## Registration and Retrieval
```
# Registers a profession with the given name. The name acts as an identifier. 
# Returns a GoblinProfession object. Returns null if the registration was unsuccessful
GoblinProfession GoblinTrading.registerProfession(string name);

# Retrieve a previously-registered profession. 
# Returns a GoblinProfession object, or null if the profession does not exist
GoblinProfession GoblinTrading.getProfession(string name);

# Unregisters a previously-registered profession. 
# Returns a GoblinProfession object representing the removed profession, or null if the profession did not exist
GoblinProfession GoblinTrading.unregisterProfession(string name);

# Lists all currently registered profession names. 
# Returns an array of strings
string[] GoblinTrading.listProfessionNames();

# Lists all currently registered professions. 
# Returns an array of GoblinProfession objects
GoblinProfession[] GoblinTrading.listProfessions();
```


## GoblinProfession type
The GoblinProfession object represents a Goblin Profession and has properties like name, fallback trade and obviously all the stored trades.
Trades have a chance associated to them, that represent the probability for that trade to be selected among the pool of trades (repetitions are allowed, so a trade can be selected infinitely many times, but only once per level). If no trades are generated, the fallback trade will be used instead. The fallback trade and the trades are of type GoblinTrade (see below for details). There can be only one fallback trade per profession and its chance is always 1.0 (100%)
GoblinProfession objects cannot be created, but are returned and/or retrieved by functions.

### Name
```
# Returns the profession name. Returns a String
string GoblinProfession.getName();
```

### Fallback trade
```
# Returns an object of type GoblinTrade. Represents the fallback trade of this profession
GoblinTrade GoblinProfession.getFallbackTrade();

# Sets the Fallback trade of the profession. Takes an object of type GoblinTrade and returns it as it is, or null if operation was unsuccessful
GoblinTrade GoblinProfession.setFallbackTrade(GoblinTrade trade)

# Implicitly creates a GoblinTrade object from parameters and sets it as fallback trade.
# Returns the implicitly created GoblinTrade object
GoblinTrade GoblinProfession.setFallbackTrade(IItemStack buy1, IItemStack buy2, IItemStack sell);
```

### Trades
```
# Adds the specified GoblinTrade object as a valid trade for this profession.
# Returns the input trade as it is, or null if the operation was unsuccessful
GoblinTrade GoblinProfession.addTrade(GoblinTrade trade);

# Implicitly creates a GoblinTrade object from parameters and sets it as valid trade for this profession. Chance is 1.0 (100%)
# Returns the implicitly created GoblinTrade object
GoblinTrade GoblinProfession.addTrade(IItemStack buy1, IItemStack buy2, IItemStack sell);

# Implicitly creates a GoblinTrade object from parameters and sets it as valid trade for this profession.
# Returns the implicitly created GoblinTrade object
GoblinTrade GoblinProfession.addTrade(IItemStack buy1, IItemStack buy2, IItemStack sell, float chance);

# Removes the specified GoblinTrade object.
# Returns the removed trade, or null if the operation was unsuccessful
GoblinTrade GoblinProfession.removeTrade(GoblinTrade trade);

# Removes from the profession all trades that have the have the two input item matching both of the input IIngredients. 
# Order matters, and null can be used as a wildcard.
# The trade must also match the output IIngredient, and null can be used as a wildcard.
# Chance is ignored
GoblinTrade[] GolbinProfession.removeMatchingTrades(IIngredient buy1, IIngredient buy2, IIngredient sell);

# Removes from the profession all trades that have the have the two input item matching both of the input IIngredients. 
# Order matters, and null can be used as a wildcard.
# The trade must also match the output IIngredient, and null can be used as a wildcard.
# Chance has to match
GoblinTrade[] GolbinProfession.removeMatchingTrades(IIngredient buy1, IIngredient buy2, IIngredient sell, float chance);
```
Important note: the `removeMatchingTrades` function only considers item type and metadata, NBT is ignored


## GoblinTrade type
The GoblinTrade type represents a GoblinTrade object, that has two items to buy, one to sell and a chance.
Just like GoblinProfession objects, GoblinTrade object cannot be created, but are returned and/or retrieved by functions.
```
# Returns the first item to buy
IItemStack GoblinTrade.getFirstItem();

# Returns the second item to buy
IItemStack GoblinTrade.getSecondItem();

# Returns the item to sell
IItemStack GoblinTrade.getSellItem();

# Returns the chance to have this trade selected each time the Goblin levels up
float GoblinTrade.getChance();
```


# Previous version (initial to 0.29.1-beta)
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