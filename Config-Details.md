Some configs require some more explanation, details and/or warnings that are too long or too complex to write in a config file comment.
The wiki fills the purpose of providing such information for the config values. Look up the config entry and search in this page to check if the entry has more details.

## Common - Enable Trigger Dispersal Rework
* true -> enables the rework, with the use of the Triggered Dispersal API and the compat that Witchery: Companion provides
  - More details here https://github.com/michelegargiulo/Witchery-Companion/wiki/API-%E2%80%90-Triggered-Dispersal
* false -> (not recommended) rework is not enabled, Witchery: Resurrected Triggered Dispersal will be used instead
  - will lead to bugs and crashes


## Infusion - Earth Infusion - Tweak Attract Extra Items (from 0.34.1)
In order to work, requires 'Earth Infusion - Tweak Enable Crafttweaker Compat' to be enabled
* false -> only items registered by Witchery:
  * Iron and Gold tools
  * Chainmail, Iron and Gold armor
  * Iron and Gold swords
* true -> enables more items that can be attracted using Earth Infusion powers:
  * Shears, Shields, Buckets, Flint and Steel, Compass, Clock, Iron and Gold Horse Armor
  * Minecarts
  * Iron and Gold Blocks, Ingots and Nuggets
  * Iron bars, Trap door, Door, Anvil, Hopper, Cauldron
  * Boline, Huntsman Spear, Crossbow Pistol, Cane sword, Circle Talisman, Moon Charm, Death's Hand (only when deployed), Vampire heavy armor, Arthana
  * Kettle, Brazier, Witches oven, Fume funnel (also filtered), Cauldron, Silver vat, Bear trap, Sun collector, Blood crucible