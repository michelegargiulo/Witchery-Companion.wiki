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
CraftTweaker integration for Overworld Infusion is able to modify which items have to be considered metallic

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

NOTE: Companion will also adds Compatibility with Tinkers Construct / Constructs Armory for metal items. If enabled, any weapon/tool/armor that is composed by a part made out of metal will be considered metallic. TiC support will come in the next versions

```
# Methods
# Adds the specified ItemStack as metal item
OverworldInfusion.addMetalItem(IItemStack stack)

# Removes the specified ItemStack as metal item
OverworldInfusion.removeMetalItem(IItemStack stack)
```


## Throwable Blocks
Throwable blocks are BlockStates that are considered to be made out of Rocky or Dirt material, and the Infusion can launch them as rocks.
CraftTweaker integration for Overworld Infusion is able to add and remove which Blocks and BlockStates can be thrown as rocks.

### Witchery Throwable Blocks
Witchery considers out of the box the following items as "throwable":
* Stone (all variants, also stairs and slabs)
* Grass, Dirt, Mycelium and Podzol
* Cobblestone and Mossy Cobblestone (also stairs and slabs)
* Sand and Red sand (also stairs and slabs)
* Gravel
* Sandstone and Red sandstone (also stairs and slabs, except red sandstone slab and stairs)
* Brick Blocks
* Clay
* Netherrack
* Soul Sand
* Stone Bricks (also stairs and slabs)
* Nether Bricks (also stairs and slabs)
* Hardened Clay
* Coal Block

NOTE: Witchery-added blocks are added as Blocks, not IBlockStates. The `removeThrowable(IBlockState state)` method won't work, use the `removeThrowable(IBlock block)` instead

### Companion Throwable Blocks
As with Metal Items, if the config option is enabled, Companion adds a lot more blocks as throwable
* Red sandstone stairs and slabs
* Double slabs
* All ores
* Terracotta (all colors)
* Concrete and Concrete Powder (all colors)
* Prismarine
* Red Nether Bricks
* Cobblestone and Mossy Cobblestone walls
* Purpur Blocks, Pillars, slabs and double slabs
* End Stone and End Bricks

```
# Methods
# The specified blockstate will be able to be launched as a rock
OverworldInfusion.addThrowable(IBlockState state)

# The specified block will be able to be launched as a rock
OverworldInfusion.addThrowable(IBlock block)

# The specified blockstate will not be able to be launched as a rock
OverworldInfusion.removeThrowable(IBlockState state)

# The specified block will not be able to be launched as a rock
OverworldInfusion.removeThrowable(IBlock block)
```

## Ore Transformations
The Overworld Infusion can extract ingots from metallic ores, leaving Stone behind.
CraftTweaker integration for Overworld Infusion is able to specify which ingot (or item in general) can be pulled from which ore (or any block in general) and what is left behind (usually, stone).

NOTE: Witchery provides a pretty solid fallback option. In case it does not have an explicit conversion (like Iron Ore -> 2x Iron Ingot) it will try to look into the OreDictionary to check if the Ore Block has an "oreSomething" oredict and if an equivalent "ingotSomething" exists in the oredict registry. If it does, it spits out one of the ItemStacks that has the "ingotSomething" oredict.
This functionality can be customized with the `Overworld Infusion - Tweak Ore To Ingot Fallbacks` config option. An array of strings that by default only contains "ingot". You can specify more fallback conversion adding more strings, like "gem" or "dust", and the Infusion would transform things like Redstone Ore into 2x Redstone Dust, or Diamond Ore into 2x Diamond.
Leave the config option empty to remove fallbacks. Every fallback conversion will always convert the Ore Block into Stone.

### Witchery Ore Transformations and Fallbacks
NOTE: Ore transformations added by Witchery are block-based. If you want to remove them use the OverworldInfusion.removeOreTransformation(IBlock block) method

```
# Methods
# The infusion will transform the specified state into leftover, while spitting result as Item Entity
OverworldInfusion.addOreTransformation(IBlockState state, IItemStack result, IBlockState leftover)

# The infusion will transform the specified state into Stone, while spitting result as Item Entity
OverworldInfusion.addOreTransformation(IBlockState state, IItemStack result)

# The infusion will no longer have any effect on the specified state
OverworldInfusion.removeOreTransformation(IBlockState state)
```


## Metal Entities
Metal Entities is a feature entirely by Companion. Since the Infusion can knockback entities wearing metal armor, it makes sense to also knockback entities made entirely out of metal. The `Overworld Infusion - Tweak Knockback Metal Entities` enables this feature

### Companion Metal Entities
* Iron Golem

```
# Methods
# The infusion will knockback the specified entity as if it was wearing metal armor
OverworldInfusion.addMetalEntity(IEntityDefinition entity)

# The infusion will not knockback the specified entity as if it was wearing metal armor
OverworldInfusion.removeMetalEntity(IEntityDefinition entity)
```

## Examples
```
# Import
import mods.smokeythebandicoot.witcherycompanion.OverworldInfusion;

# Apples will be considered metal items, while iron ingots will no longer
OverworldInfusion.addMetalItem(<minecraft:apple>);
OverworldInfusion.removeMetalItem(<minecraft:iron_ingot>);

# Iron blocks and wool of any color are considered throwable, while dirt will no longer be throwable
OverworldInfusion.addThrowable(<blockstate:minecraft:iron_block>);
OverworldInfusion.addThrowable(<minecraft:wool>.asBlock());
OverworldInfusion.removeThrowable(<minecraft:dirt>.asBlock());

# Adds an ore transformation that extracts 1 Flint from 1 block of Gravel, leaving Sand behind
OverworldInfusion.addOreTransformation(<blockstate:minecraft:gravel>, <minecraft:flint>, <blockstate:minecraft:sand>);

# Adds an ore transformation that extracts 3 Bricks from a Brick Block, leaving Stone behind
OverworldInfusion.addOreTransformation(<blockstate:minecraft:brick_block>, <minecraft:brick> * 3);

# Iron Ore won't be transformed by the Infusion
OverworldInfusion.removeOreTransformation(<blockstate:minecraft:iron_ore>);

# The Infusion will extract 1 Gold Block from a Gold Ore, instead of 2x Gold Ingots
OverworldInfusion.removeOreTransformation(<blockstate:minecraft:gold_ore>);
OverworldInfusion.addOreTransformation(<blockstate:minecraft:gold_ore>, <minecraft:gold_block>);

# Golems won't be considered to be made out of metal, while Zombie will
OverworldInfusion.removeMetalEntity(<entity:minecraft:villager_golem>);
OverworldInfusion.addMetalEntity(<entity:minecraft:zombie>);
```

