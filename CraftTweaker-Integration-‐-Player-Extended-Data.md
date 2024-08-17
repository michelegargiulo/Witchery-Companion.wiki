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
```
# Import
import mods.smokeythebandicoot.witcherycompanion.playerex.Curse;

# [string] Returns the name of the curse
Curse.getName();
```

## FamiliarInfo
The SymbolEffect type holds information about a player's familiar
```
# Import
import mods.smokeythebandicoot.witcherycompanion.playerex.Familiar;

# [IEntity] Returns the familiar entity
Familiar.getEntity();

# [string] Returns the familiar type (owl, toad, cat, etc)
Familiar.getFamiliarType();

# [string] Returns the familiar name
Familiar.getName();

# [int] Returns the familiar color
Familiar.getColor();

# [boolean] Returns if the familiar is summoned or not
Familiar.isSummoned();
```

## InfusionPower
The InfusionPowertype holds information about a player's Infusion
```
# Import
import mods.smokeythebandicoot.witcherycompanion.playerex.InfusionPower;

# [float] Returns the infusion current power at the moment of the object's creation
InfusionPower.getCurrentPower();

# [float] Returns the infusion max power
InfusionPower.getMaxPower();

# [string] Returns the infusion type (for example, "witchery:otherwhere")
InfusionPower.getName();
```

## CreatureForm
The CreatureForm holds information about a player's Infusion
```
# Import
import mods.smokeythebandicoot.witcherycompanion.playerex.CreatureForm;

# [string] Returns the creature form name (for example, "witchery:wolf")
CreatureForm.getName();

# [float] Returns the width of the creature form
CreatureForm.getWidth();

# [float] Returns the height of the creature form
CreatureForm.getHeight();

# [float] Returns the eye height of the creature form
CreatureForm.getEyeHeight();

# [float] Returns the step height of the creature form
CreatureForm.getStepHeight();

# [float] Returns true if the player can fly in this form (for example, bat)
CreatureForm.canFly();

# [float] Returns true if the player can howl in this form (for example, wolf)
CreatureForm.canHowl();

# [IIngredient] Returns the creature form holdable item (not sure for what its used for)
CreatureForm.getHoldableItem();

# [boolean] Returns true if the creature can wear armor (for example, wolf-related forms cannot)
CreatureForm.wearsArmor();

# [double] Returns the damage that the form reflects on the attacker
CreatureForm.getReflectionDamage();

# [string] Returns the creature trait name of the form
CreatureForm.getCreatureTraitName();

# [int] Returns creature form max level (for example, for Werewolf and Vampire it's 10)
CreatureForm.getMaxLevel();
```

## Examples
```
import mods.smokeythebandicoot.witcherycompanion.ExtendedPlayer;
import crafttweaker.player.IPlayer;

# The recipe takes any liquid container containing at least 1000 mB of "xpjuice" (Thermal Expansion liquid XP) and a glass bottle, and outputs a different amount of XP bottles depending on player's Bottling Skill level. The XP bottles output is player bottling skill + 1
recipes.addShapeless("bottling_skill_test", <minecraft:experience_bottle>,
    [<liquid:xpjuice> * 1000, <minecraft:glass_bottle>],
    function(out, ins, cInfo) {
        val player as IPlayer = cInfo.player;
        return out * (ExtendedPlayer.getBottlingSkill(player) + 1);
    }, null);
```