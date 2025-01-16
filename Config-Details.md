Some configs require some more explanation, details and/or warnings that are too long or too complex to write in a config file comment.
The wiki fills the purpose of providing such information for the config values. Look up the config entry and search in this page to check if the entry has more details.

## Common - Enable Trigger Dispersal Rework
* true -> enables the rework, with the use of the Triggered Dispersal API and the compat that Witchery: Companion provides
  - More details here https://github.com/michelegargiulo/Witchery-Companion/wiki/API-%E2%80%90-Triggered-Dispersal
* false -> (not recommended) rework is not enabled, Witchery: Resurrected Triggered Dispersal will be used instead
  - will lead to bugs and crashes

## Crystal Ball - Tweak Rework With Spectator
* true -> enable the rework with spectator mode
  - If allows to divine players across the entire dimension and all loaded creatures (so the ones that are loaded by other players or chunk-loaders)
  - When divining, player will be set in Spectator Mode and will spectate the target entity
  - When divination ends, player will be teleported back in the original position, rotation and game-mode
  - If original game-mode was creative, flying will be activated
  - A sleeping body will be placed at the divination location. If sleeping body is killed or damaged, divination will end. Player won't ever die of this damage
  - The chunk in which the sleeping body is will be kept loaded using Forge Chunk-Loading system. If this fails, divination won't happen
* false -> everything is kept as-is
  - Will only be able to divinate players and entities in the render distance of the divining player
  - Weird behavior when target entity is on the border of the render distance (will not render further chunks, skybox is rendered solid black)
  - Nothing happens with no explanation for far away targets