# Introduction - as of 0.33.0-beta
While Witchery in-game books are a very good starting point, they might be lacking some crucial information that still has to be looked-up on the Wiki, breaking the immersion. Witchery: Companion revamps this in-game documentation by providing a single book, with feature-parity with Witchery book in terms of content, but with a new look and with many, many more options and customizations.

Note: Patchouli integration, despite being quite stable, is currently WIP, and contains lots of missing links and unfinished content.

# Current Integration
## Witches' Brews - 100%

### Additions
- [Configurable] Option to describe more in detail what the "Bottling Skill" is and how to increase it

### Changes
- Some more brews appear in the book, such as Blight, Weaken Vampires

### Secrets
- Contains secrets. Unlocked when you create a brew with the secret ingredient



## Collecting Fumes - 100%
### Additions
- Small note on the last page stating that most items will produce Foul Fume

### Changes
- Recipes are not split on 6 different pages, but grouped together
- Items are shown in the page instead of text



## Distilling - 100%
### Changes
- Items are shown in the page instead of text



## Circle Magic - 100%
### Missing
~Indication that blinking items are optional~ Optional items are now marked as optional with both a tooltip in their display name and a transparency when they render. The transparency might break in the presence of other mods that chance ItemStack rendering. While Companion retains compatibility with CodeChickenLib, other mods might still break this (Optifine, probably)

### Additions
- Much longer introduction, detailing Altar requirements, Grasspers usage, Redstone interaction, Coven requirements, Arthanas, Charged attuned stones, combining and redirecting rites.
- [Configurable] Page that displays the Foci available for the Rite of the Shifting Seasons

### Changes
- Circle Size is no longer displayed below the circles
- Some rite details are moved from the description to a small note on the footpage
- Optional items will blink in the book. In the future they might be implemented as semi-transparent items and an indication in the item tooltip
- Rituals are grouped a little differently
- Some rituals have a very slightly different name, to distinguish similar rites and for text length constraints


## Brews and Infusions - 100%
### Additions
- Description for crafting ingredients and their effects if drunk
- More detailed instructions for both Kettle brews and Infusions

### Changes
- Kettle recipes are separated into two sections: Brews and Infusions

### Addition
- Introduction to Infusions, how they work, requirements, power requirements and recharge


## Herbology - 100%
### Missing:
- Progress unlock trigger for Disturbed Cotton page

### Additions:
- Page for Disturbed Cotton and Minedrake bulb

### Secrets:
- Disturbed Cotton is considered secret and will be revealed when the player visits the Spirit World



## Symbology - 100%
### Additions
- More detailed introduction
- Details about Boosting symbol magic with Hobgoblins and spells that require knowledge (such as Torment)
- [Configurable] Symbol patterns are also drawn on the page
- [Configurable] Small note on the bottom of the page for spells that require knowledge

### Secrets
- Unlocked when you successfully draw a secret symbol



## Conjuration and Fetishes - 100%
### Additions
- Small introduction for using water to extinguish brazier fires
- Fetish recipes
- Introduction about fetishes

### Secrets
- Unlocked when you successfully perform a brazier recipe or rite of (fetish) binding



## Book of Biomes - 0%
- Out of scope, won't be replaced



## Observations of an Immortal - 100%
### Changes
- [Configurable] Knowledge is obtained by right-clicking Torn Pages, rather than crafting them together with the book. Stated in the tooltip



## In addition to Witchery
### Altar - 100%
Details about Altars, how to build them, how their power works, info about range, max power, recharge rate and Altar boosters

### Mutations - 100%
How to use the mutating sprig, also shows how to perform mutations (both block pattern and required entities)

### ~Constructs~ now renamed Artifacts - 50%
Generic sections that contains info about other notable devices in Witchery, such as Charms, Dream Weavers, Poppets, Taglocks, Spinning Wheel, Traps, etc. Now also includes Chants, Familiars, Covens (including quests)

### Creatures - 40%
Section that contains detailed information about each Entity added by witchery. Includes Imps, Goblins, Nightmares, etc. Contains secrets unlocked in different ways

### Resources - 30%
Generic section that contains Witchery ingredient items and how to obtain them

### ~Dimensions~ now named Dimensions and Structures - 100%
Section that contains information about Dimensions and Structures added by Witchery. Contains all added dimensions and structures like Wicker Man, Coven circles, goblin huts, Spirit portal, etc

### Observations - 100%
Section that contains lore for the Lycanthropy, similar to what Witchery does for "Observations of an Immortal". No Torn pages, just some basic lore to guide the player into building a Wolf Altar and following its instructions




# Updating / Integrating Documentation
WIP

# Known issues
Slow performance when reloading book (it reloads everytime the player unlocks a secret, and it takes around 200-300ms. Will be greatly improved in the future)