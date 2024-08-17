## Introduction
Witchery: Resurrected attaches a few data to track players' progress throughout the mod. Witchery: Companion exposes such data to an API and adds a CraftTweaker handler to retrieve such data from Zenscript. This allows modpack makers to write logic inside their scripts depending on the exposed data.

## Requirements
None. This tweak is enabled by default, as Extended Player Data does not require any Mixin to be enabled.


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.ExtendedPlayer;

# Methods
# [boolean] Returns true if the player can manifest
ExtendedPlayer.canManifest(IPlayer player)

# [int] Returns the coven size of the player
ExtendedPlayer.getCovenSize(IPlayer player)

# [int] Returns current player bottling skill
ExtendedPlayer.getBottlingSkill(IPlayer player)

# [SymbolEffect[]] Returns an array of learnt Symbol Effects
ExtendedPlayer.getLearntSymbols(IPlayer player)

# [Curse[]] Returns the list of currently applied curses
ExtendedPlayer.getAppliedCurses(IPlayer player)

# [FamiliarInfo] Returns the info about the player's familiar
ExtendedPlayer.getFamiliarInfo(IPlayer player)

# [InfusionPower] Returns the current infusion power. 
# Infusion Power contains Infusion Type [DEFUSED, INFERNAL, OTHERWHERE], currentPower and maxPower
ExtendedPlayer.getCovenSize(IPlayer player)

# [CreatureForm] Returns the current form of the player
ExtendedPlayer.getCurrentForm(IPlayer player)

# [CreatureForm] Returns the effective form of the player
ExtendedPlayer.getEffectiveForm(IPlayer player)

# [float] Returns the coven size of the player
ExtendedPlayer.getResizingPotionScale(IPlayer player)

# [int] Returns the current size set by Potion of Resizing
ExtendedPlayer.getResizingPotionScale(IPlayer player)
```

## SymbolEffect
The SymbolEffect type represents a Symbol Effect in the game (a thrown spell)
```
# Import
import mods.smokeythebandicoot.witcherycompanion.playerex.SymbolEffect;

# [int] Returns the charge cost of the spell
SymbolEffect.getChargeCost(IPlayer player, int level);

# [boolean] Returns whether the spell effect is a curse or not
SymbolEffect.isCurse();

# [boolean] Returns true if the spell is affected by gravity
SymbolEffect.fallsToEarth();

# [boolean] Returns true if the spell needs knowledge to be unlocked
SymbolEffect.hasKnowledge();

# [long] Returns the cooldown in ticks for the specified player
SymbolEffect.getCooldownTicks(IPlayer player);

# [boolean] Returns true if the spell is visible
SymbolEffect.isVisible();

# [string] Returns the spell name
SymbolEffect.getName();

# [string] Returns the spell description
SymbolEffect.getDescription();
```

## Curse
The SymbolEffect type represents a Curse (usually a Rite that curses a player)