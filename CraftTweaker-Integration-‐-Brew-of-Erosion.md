The Brew of Erosion CraftTweaker integration allows modpack makers to specify which blocks can be mined, destroyed or ignored by the brew. This can be used to make the BoE more useful by mining ores instead of destroying them, or to stop progression exploits for expert packs, for example ignoring obsidian instead of harvesting it.

## Introduction
The Brew performs an operation on a sphere of blocks centered on the impact. It scans nearby blocks, gets their blockstates and decides what to do. It performs the following checks, in this specific order:
- If the block is mineable, it mines it (mines the block, spawning its drops as item entities)
- Otherwise, if the block is destroyable, it replaces it with air (no drops are spawned)
- Otherwise, the block is ignored
This means that the list of mineable blocks takes precedence over destroyable blocks, and if a block is in both mineable list and destroyable list it will be mined, not destroyed
NOTE: by default destroyList is a BLACKLIST containing only BEDROCK and WITCHERY BARRIER, while mineList is a WHITELIST contanining only OBSIDIAN.
This is to mimic default Witchery behavior, where all blocks except bedrock and barrier are destroyed, except obsidian that is mined.


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.BrewOfErosion

# Methods
# Returns true if the current list of mineable blocks is a Whitelist 
boolean BrewOfErosion.isMineWhiteList()

# Used to invert the condition of the mineable blocks list. true = whitelist, false = blacklist
void BrewOfErosion.setMineWhiteList(boolean isWhitelist)

# Returns true if the current list of destroyable blocks is a Whitelist
boolean BrewOfErosion.isDestroyWhitelist()

# Used to invert the condition of the destroyable blocks list. true = whitelist, false = blacklist
void BrewOfErosion.setDestroyWhitelist(boolean isWhitelist)

# Sets a maximum harvest level that the brew can mine/destroy. Returns the previous max harvest level value
int BrewOfErosion.setMaxHarvestLevel(int newLevel)

# Returns the maximum harvest level that the brew can mine/destroy
int BrewOfErosion.getMaximumHarvestLevel()

# Returns true if the target blockstate can either be destroyed or mined
boolean BrewOfErosion.canAffect(IBlockState iBlockState)

# Returns true if the blockstate can be destroyed by the brew
boolean BrewOfErosion.canMine(IBlockState iBlockState)

# Returns true if the blockstate can be destroyed by the brew
boolean BrewOfErosion.canDestroy(IBlockState iBlockState)

# Registers a new blockstate into the mineable blockstate list. Returns false if blockstate was already there
boolean BrewOfErosion.registerMineable(IBlockState iBlockState)

# Un-registers a new blockstate from the mineable blocks list. Returns false if blockstate was not there
boolean BrewOfErosion.unregisterMineable(IBlockState iBlockState)

# Registers a new blockstate into the mineable blockstate list. Returns false if blockstate was already there
boolean BrewOfErosion.registerDestroyable(IBlockState iBlockState)

# Un-registers a new blockstate from the mineable blocks list. Returns false if blockstate was not there
boolean BrewOfErosion.unregisterDestroyable(IBlockState iBlockState)
```


## Examples
### Make the brew destroy obsidian instead of mining it
```
import crafttweaker.block.IBlockState;
import mods.smokeythebandicoot.witcherycompanion.BrewOfErosion;

val obsidian as IBlockState = <blockstate:minecraft:obsidian>;
# Since the brew of erosion can mine obsidian by default, this condition is true
if (BrewOfErosion.canMine(obsidian)) {
    # Obsidian is no longer affected
    print("Obsidian is mineable!");

    BrewOfErosion.unregisterMineable(obsidian);
    print("Obsidian is no longer affected by the bew!");
}

BrewOfErosion.setMaxHarvestLevel(3);
BrewOfErosion.registerDestroyable(obsidian);
print("Obsidian will be destroyed by the brew");
```

### Make the brew mine ores instead of destroying them
```
import mods.smokeythebandicoot.witcherycompanion.BrewOfErosion

val ores as IBlockState[] = [
  <blockstate:minecraft:iron_ore>,
  <blockstate:minecraft:gold_ore>,
  <blockstate:minecraft:diamond_ore>,
  <blockstate:minecraft:lapis_ore>,
  <blockstate:minecraft:coal_ore>,
  <blockstate:minecraft:emerald_ore>,
  <blockstate:minecraft:quartz_ore>,
] as IBlockState[];

# Destroyable list is by default an EMPTY BLACKLIST, so in order to mine ores, we
# actually need to ADD them to the blacklist
for (ore in ores) {
  BrewOfErosion.registerDestroyable(ore);
  BrewOfErosion.registerMineable(ore);
}
```