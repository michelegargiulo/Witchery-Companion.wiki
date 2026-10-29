## Introduction
The Crafttweaker integration the Spirit World transfer let's modpack makers use CraftTweaker scripts to select which items are able to be retained when the player teleports to and from the Spirit World using W:R means (Brew of Sleeping, the Apple, Spirit Portal, etc.). It does not effect external teleportations like /cofh tpx {dim}.
This feature is available since Witchery: Companion 0.37.0-beta

WIP

## Default-allowed items
Witchery adds by itself a few items that can be retained. The list differs depending if the player goes from Overworld to Spirit World or vice versa.

### Overworld -> Spirit World
* 

### Spirit World -> Overworld
*


## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.;

# Methods
# [void] Doc
Altar.registerPowerSource
```

## Examples
```
import mods.smokeythebandicoot.witcherycompanion.;

```