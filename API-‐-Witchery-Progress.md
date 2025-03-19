# Introduction
Witchery is notoriously a very mysterious mod, and despite having built-in in-game documentation, still has plenty of intentionally-hidden content that the player has to explore, experiment or experience to find out.

# Problem
Witchery contains many secrets, and many of them are secret recipes, or very fine details that are hard to remember. In-game documentation would blatantly reveal those secrets to any newbie player that hasn't explored the mod deeply enough, but just pretending those secrets do not exist and not documenting them would hurt players that know those secrets exist but cannot remember the details

# Solution
Companion implements a small and easy-to-use API that keeps track of secrets in Witchery. The Witchery Progress API provides a way to both register secret content and notify parts of code that a certain secret has been discovered, and by which Player. This system has been also integrated into the Patchouli Integration module of Companion

# Patchouli Integration
The Patchouli Integration is a perfect example: The books provide the whole documentation, including the secrets. Secret pages, that may contain precious secret information, such as secret recipes, are obfuscated:
- Ingredients in recipes become "paper"
- Text becomes obfuscates (like using the §k text formatting)
- Some parts just become invisible (images, etc.)
When the player discovers a secret, a WitcheryProgressEvent is triggered, and stores the discovered information in the form of a (namespaced) identificative String. The event triggers a Patchouli book reload, and if a page is connected to the newly discovered secret, it will reveal itself, and that knowledge can be perpetually be reached on that page.
WitcheryProgress is per-player and is not shared across worlds / servers
![immagine](https://github.com/user-attachments/assets/e7d1668a-708c-4a32-90fd-9211414ec1cf)

_example of a Patchouli book page containing a Secret Brazier Recipe that has not been unlocked yet_

# Commands
Players that want to manipulate progress can use the following commands:
- `/witcheryprogress <player_name> <unlock|lock|has> <secret_id>`
  * `unlock`: unlocks the specified progress
  * `lock`: revokes a previously unlocked secret
  * `has`: returns true if the player has unlocked the specified secret, false otherwise
- `/witcheryprogress <player_name> <reset|list>`
  * `reset`: revokes all player progress
  * `list`: prints in chat all the progress unlocked by the player
- `/witcheryprogress help`: prints in chat instructions about how to use this command
All command arguments should be able to auto-complete using `TAB`

# Current progress implementations
Currently Witchery: Companion has hooks into Witchery: Resurrected for unlocking different secrets, and groups them into types
Those are the following secrets, their type is in [brakets], the secret id is in `this style`
- [Dimension Visit] Player visits Spirit World `witcherycompanion:dimensions/spirit_world`
- [Dimension Visit] Player visits The Torment `witcherycompanion:dimensions/torment`
- [Dimension Visit] Player visits Mirror Dimension `witcherycompanion:dimensions/mirror`
- [Mystic Branch] Player casts a secret spell using the Mystic Branch `witcherycompanion:<effect_id>`
- [Cauldron Brew] Player prepares a brew that contains a secret ingredient `witcherycompanion:brewing/items/<item>` [^1]

- [Vampire Page] Player uses a thorn page[^2] `witcherycompanion:observations/immortal/<level>`
[^1]: item is in the format of <namespace:registry_name:meta>. For example, <minecraft:wool:0> for white wool
[^2]: <level> refers to the cumulative number of Torn pages used, as more pages are unlocked the more torn pages are used. Only works if Patchouli replacement for Observations of an Immortal book is enabled in config

# Implementation
<WIP section>

# Usage
<WIP section>

# CraftTweaker Integration (NYI)
Crafttweaker integration will allow to call the progress commands from scripts

# GameStages Integration (NYI)
Will allow to unlock gamestages when certain progress is unlocked