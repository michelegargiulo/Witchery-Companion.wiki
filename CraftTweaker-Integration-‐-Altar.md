# Altar Integration
Altar CraftTweaker integration allows modpack makers to specify which blocks contribute to Altar Power, by how much and their limit.
```
# Import
import mods.smokeythebandicoot.witcherycompanion.Altar;

# Methods
# Registers a new custom Power Source
void Altar.registerPowerSource(IBlock iBlock, int factor, int limit)

# Registers a new custom Power Source by oreDict")
void Altar.registerPowerSource(IOreDictEntry oreDictEntry, int factor, int limit)

# Unregisters a previously-registered custom Power Source")
void Altar.unregisterPowerSource(IBlock iBlock)

# Unregisters a previously-registered custom Power Source by oreDict")
void Altar.unregisterPowerSource(IOreDictEntry oreDictEntry)

# Unregisters a default Witchery Power Source. Since this is applied at the end, always wins on custom power sources") void Altar.unregisterWitcheryPowerSource(IBlock iBlock)

# Unregisters a default Witchery Power Source by oreDict. Since this is applied at the end, always wins on custom power sources")
void Altar.unregisterWitcheryPowerSource(IOreDictEntry oreDictEntry)
```

## Script Examples
```
```