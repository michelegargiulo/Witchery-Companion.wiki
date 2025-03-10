## Introduction
The CraftTweaker integration for the Overworld Infusion allows modpack makers to customize several behaviors of the Infusion. Since the Infusion mainly interacts with Items, Blocks or Entities related in some ways to rocks and metals, this integration allows to specify which Items, Blocks and Entities are considered made out of rock/metal.


## Requirements
- `Overworld Infusion - Tweak Enable Crafttweaker Compat` must be true for most of the features

## Import
`import mods.smokeythebandicoot.witcherycompanion.OverworldInfusion;`

## Metal Items
Metal Items are ItemStacks (only item + meta, count and NBT are ingored) that the Infusion should consider as made out of metal.
- Metal items inside Item Entities (items dropped on the ground) can be pulled from far away
- Infusion can knockback Entities that are wearing or holding metal items
- Infusion can disarm an Entity if it is holding a metal item

### Witchery Metal Items
Witchery considers out of the box the following items as "metal items":
* Iron and Golden swords
* Iron and Golden tools (pickaxes, axes, shovels and hoes)
* Chainmail, Iron and Gold armor pieces

### Companion Metal Items
If the `Overworld Infusion - Tweak Attract Extra Items` config option is true, Companion adds a ton more items, listed below:
* Shears
* Shields
* Buckets (empty, water, lava, milk)
* Flint and steel
* Compass and Clocks
* Iron and Golden Horse Armors
* Minecarts (empty, chest, TNT, hopper, furnace)
* Iron and Golden blocks, ingots and nuggets
* Iron Bars
* Iron Doors and Trapdoors
* Anvils
* Hoppers
* Cauldrons
* Rails (normal, booster, activator, detector)
* Boline
* Huntsman Spear
* Crossbow Pistol
* Cane Sword
* Circle Talisman
* Moon Charm
* Hand of Death (only when in scythe form)
* Vampire heavy armor
```


# Methods

#
OverworldInfusion.

#
OverworldInfusion.

#
OverworldInfusion.

#
OverworldInfusion.

```


## Throwable Blocks

```
# Methods

#
OverworldInfusion.

#
OverworldInfusion.

#
OverworldInfusion.

#
OverworldInfusion.

```

## Ore Transformations
NOTE: Ore transformations added by Witchery are block-based. If you want to remove them use the OverworldInfusion.removeOreTransformation(IBlock block) method
NOTE: Witchery provides a pretty solid fallback option. In case it does not have an explicit conversion (like Iron Ore -> 2x Iron Ingot) it will try to look into the OreDictionary to check if the Ore Block has an "oreSomething" oredict and if an equivalent "ingotSomething" exists in the oredict registry. If it does, it spits out one of the ItemStacks that has the "ingotSomething" oredict.
This functionality can be customized with the `Overworld Infusion - Tweak Ore To Ingot Fallbacks` config option. An array of strings that by default only contains "ingot". You can specify more fallback conversion adding more strings, like "gem" or "dust", and the Infusion would transform things like Redstone Ore into 2x Redstone Dust, or Diamond Ore into 2x Diamond.
Leave the config option empty to remove fallbacks. Every fallback conversion will always convert the Ore Block into Stone.
```

# Methods

#
OverworldInfusion.

#
OverworldInfusion.

#
OverworldInfusion.

#
OverworldInfusion.

```


## Metal Entities

```
# Methods

#
OverworldInfusion.

#
OverworldInfusion.

#
OverworldInfusion.

#
OverworldInfusion.

```

