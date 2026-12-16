## Intro
Witchery: Companion adds a few new Creature Powers, the powers you get by sacrifing an entity when the player is infused with Infernal Infusion.
Witchery: Resurrected adds powers for most of the entities, but there are some still uncovered. Witchery: Companion adds a few missing entities, while leaving others intentionally without any. Companion also modifies a few powers for some existing creatures, and are listed in the Changes section of this wiki page.


## Enabling Custom Powers
As the philosophy of Companion is to not alter Witchery behaviour by default, all custom creature powers and changes to existing ones have to be enabled. They can be found in `Patches > Infusion Tweaks > Infernal Infusion Tweaks > Creature Powers Tweaks`<br>
For new custom powers to work the `Creature Powers - Tweak Enable API` has to be enabled, as Companion will register the new custom powers through the API that it provides.


## New Creature Powers
### LLama
Can now be sacrificed to gain the same power as Horses

### Mule
Can now be sacrificed to gain the same power as Horses

### Donkey
Can now be sacrificed to gain the same power as Horses

### Vindicator
Can now be sacrificed to gain the same power as Zombies, but without the inverted healing/poison (See Zombie in Changes to Existing Powers section)

### Skeleton Horse
Can now be sacrificed to gain the same power as Horses, plus a lesser underwater respiration (same power that Witchery: Resurrected gives to the Skeleton, but slightly less powerful. Passive power, always enabled)

### Hobgoblin
Upon activation it will give Haste. Amplifier and Duration are configurable

### Polar Bear
Upon activation it will give Water Breathing and Strength. Duration and Amplifiers are configurable. Also gains a passive swim boost ability (around 30% faster, configurable)

### Parrot
Player gains the passive ability to fly (same power as the Bat) and upon activation it plays a random sound between Creeper Fuse, Spider Noise and Zombie Noise

### Evoker
Gives the same power as the Zombie. In addition, when the player attacks an entity a Vex is summoned to help them against the attacked creature. Consumes great amount of power, and Vexes have a limited (configurable) lifespan

### Guardian
Gains the passive power of saving the player from drowning. When the player runs out of air underwater, a charge and some infusion energy (configurable) are spent to fully replenish the air-meter and prevent drowning

### Husk
Gives the same powers as Zombie. Also gains immunity to hunger. Upon activation, fully replenishes the hunger bar at the cost of infusion energy

### Stray
Gives the same powers as Zombie and Guardian, but has much less charges upon sacrificing (configurable)

### Shulker
Gives the passive power of being immune to levitation, and allows the player to levitate while simply holding the Witch's Hand

### Endermite
Gives the passive power of having no Endermites spawn when using an enderpeal (Vanilla chance: 5%). If the player attacks an Enderman, 2-3 Endermites are summoned to help

### Vex
Gains a passive ability of dealing and taking double the damage (configurable). Upon activation, the player becomes intangible and can phase through blocks. Duration can be configured, and there's the possibility of forcing the player to always return to the activation position. If the player lands inside of a block or in the void, it is always returned to the activation position.



## Changes to Existing Powers
All the changes are disabled by default

### Undead
Common to all undead creature powers: players will burn in the sun. Burn interval and fire duration are configurable. Player have to go out at night, seek shelter underground or wear an helmet (configurable)

### Enderman
Gain a passive ability (debuff) that damages players that are under the rain or are touching water. Seek shelter! They are also damaged by snow. Rainless biomes/dimensions like deserts and the Nether are safe places

### Zombie
Zombies have inverted healing from the regeneration/poison status effects. Regeneration will drain player's HP, while poison will replenish it. Both consume infusion energy for each HP moved.

### Cave Spider
In addition to the Spiders power that W:R gives to the Cave Spider, the player also gains a passive resistance to poison and a chance to poison any attacked entity

