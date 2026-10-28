## Introduction
The Crafttweaker integration for Circle Magic allows player to remove existing rites and create brand new ones with custom effects.

## Important Note
Add rites with caution, as some rite configuration might conflict with existing rites. Avoid registering different rites with the same items, circle and requirements, as priority of which rite gets performed is not guaranteed.

## Requirements
In order for custom rites to be registered, the option "CraftTweaker Integration - Enable Custom Rites" in the config must be set to true

## Usage
```
# Import
import mods.smokeythebandicoot.witcherycompanion.CustomRite;
import mods.smokeythebandicoot.witcherycompanion.RiteContext

# Methods
# [CustomRiteBuilder] Creates a Custom Rite Builder object, that is used to define and register the rite
CustomRite.create(string id)

# [CustomRiteBuilder] Sets the name of the Rite, as it appears in the Circle Magic book. A translation key can be provided for localization
CustomRiteBuilder.setName(String name)

# [CustomRiteBuilder] Description of the rite, as shown in the books. If your rite requires a coven, it's good practice to specify the required size here
CustomRiteBuilder.setDescription(String description)


# =========================== Sacrifices ===========================

# [CustomRiteBuilder] Adds an item that must be thrown into the circle. Each call requires one item.
# Matching is the one of CraftTweaker ingredients: items, ore dictionary entries, anyDamage(), 
# withTag(tag, true) for an exact NBT match, only(function) for any condition. 
# Note that withTag(tag) alone does NOT filter by NBT in CraftTweaker: use requireTag() for a 
# partial NBT match. Amounts and transformers are ignored (one unit is consumed)
CustomRiteBuilder.addItem(IIngredient ingredient)

# [CustomRiteBuilder] The last added item must contain at least these NBT entries (partial match: it may have more).
# Lists match if each element of the required list is found in the item's list. 
# Example: addItem(<minecraft:potion>).requireTag({Potion: "minecraft:healing"})
CustomRiteBuilder.requireTag(IData tag)

# [CustomRiteBuilder] Gives the last added item an identifier, used by RiteContext.getSacrifice(identifier) to find it.
# Items without identifier can only be read from RiteContext.sacrifices
CustomRiteBuilder.identified(String identifier)

# [CustomRiteBuilder] The last added item is optional: the rite works without it
# Note: the context can still see if the item was sacrificed, so different effects can be performed
# whether the optional item was provided or not
CustomRiteBuilder.optional()

# [CustomRiteBuilder] The last added item is not consumed: it is given back
CustomRiteBuilder.returned()

# [CustomRiteBuilder] The last added item is consumed and replaced with this item, which receives the data (NBT) of the
# sacrificed one (witchery:copy_data). Like W:R does with the Charged Attuned Stone -> Attuned Stone
CustomRiteBuilder.returnedAs(IItemStack replacement)

# [CustomRiteBuilder] Action performed on the last added item: 'witchery:set_location' (the item sets the location of the 
# rite, like a Bound Waystone) or 'witchery:keep'
# Valid actions:
# - 
CustomRiteBuilder.action(String action)

# [CustomRiteBuilder] Altar power consumed by the rite
CustomRiteBuilder.setPower(float power)

# [CustomRiteBuilder] Adds a living creature that is sacrificed: it must stand inside the circle. 
# Entity registry name, for example minecraft:zombie 
CustomRiteBuilder.addEntity(String entityId)


# =========================== Requirements ===========================

# [CustomRiteBuilder] Adds a circle that must be drawn around the golden chalk. 
# Glyph can be: ritual, infernal, otherwhere (or a block id). 
# Size: 1 (small), 2 (medium) or 3 (large). Call it more than once to require several circles
CustomRiteBuilder.addCircle(String glyph, int size)

# [CustomRiteBuilder] Minimum number of witches in the coven of the player that starts the rite. 0 = no coven
CustomRiteBuilder.setCovenSize(int size)

# [CustomRiteBuilder] Adds a condition of W:R that must be true: night, thunder or overworld (or a condition id)
# Valid conditions:
# - 
CustomRiteBuilder.addCondition(String condition)

# [CustomRiteBuilder] Adds a condition of W:R that must be false: night, thunder or overworld (or a condition id)
CustomRiteBuilder.addNegatedCondition(String condition)

# [CustomRiteBuilder] If true the rite is not listed in the W:R Rites book
CustomRiteBuilder.setHidden(boolean hidden)


# =========================== Effects ===========================

# [CustomRiteBuilder] The effect of the rite: a function that receives a RiteContext. 
It runs on the server, once, after the coven check passed and the sacrifices have been consumed
CustomRiteBuilder.setEffect(IEventHandler<RiteContext> effect)


# =========================== Registration ===========================

# [CustomRiteBuilder] Validates the rite and adds it. Errors are written in the CraftTweaker log
CustomRiteBuilder.register()


# =========================== Book Placement ===========================

# [CustomRiteBuilder] Places the rite right after another rite in the books of W:R, in the same section. 
# The rite is a W:R or a custom rite, for example \"witchery:light_infusion\" (\"witchery:\" can be omitted). 
# Without insertAfter and setSection, the rite is added at the end of all the rites, in its own section
# NOTE: it is adviced to avoid adding custom sections, as it slightly breaks the UI of the Circle Magic book
CustomRiteBuilder.insertAfter(String riteId)

# [CustomRiteBuilder] Lists the rite in a section of the books of W:R, after the last rite of that section.
# Built-in sections, provided by W:R: curse, infusion, nature, protection, setup, summons or transposition 
# (\"witchery:\" can be omitted). With insertAfter, the rite is placed after that rite and this section 
# replaces the one of that rite
CustomRiteBuilder.setSection(String section)
```

## Examples
```
import mods.smokeythebandicoot.witcherycompanion.CustomRite;
import mods.smokeythebandicoot.witcherycompanion.RiteContext;

// Sends a chat line to the player that started the rite (the player can be null if offline)
function say(ctx as RiteContext, msg as string) {
    if (!isNull(ctx.player)) {
        ctx.player.sendChat(msg);
    }
}

// Basic rite + name/description texts (a '%' and a line break) + effect that gives an item
// Circle: ritual 1 | Item: diamond
CustomRite.create("wctest:basic")
    .setName("WC Test: Basic (100%)")
    .setDescription("Line one of the description.\nLine two, with a percent sign: 100%.")
    .addCircle("ritual", 1)
    .addItem(<minecraft:diamond>)
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[basic] the rite fired");
        if (!isNull(ctx.player)) {
            ctx.player.give(<minecraft:gold_ingot>);
        }
    })
    .register();


// Partial NBT: the stick must CONTAIN {WCTest:1b}; extra tags are fine
// Circle: infernal 1 | Item: stick
CustomRite.create("wctest:nbt_partial")
    .setName("WC Test: NBT partial")
    .setDescription("A stick that contains the NBT {WCTest:1b}.")
    .addCircle("infernal", 1)
    .addItem(<minecraft:stick>).requireTag({WCTest: 1 as byte})
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[nbt_partial] accepted the stick");
    })
    .register();


// Exact NBT: CraftTweaker's withTag(tag, true). Extra tags are NOT accepted
// Circle: infernal 1 | Item: blaze rod
CustomRite.create("wctest:nbt_exact")
    .setName("WC Test: NBT exact")
    .setDescription("A blaze rod whose NBT is exactly {WCExact:1b}.")
    .addCircle("infernal", 1)
    .addItem(<minecraft:blaze_rod>.withTag({WCExact: 1 as byte}, true))
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[nbt_exact] accepted the blaze rod");
    })
    .register();


// Any damage + script condition on the item (only damaged swords)
// Circle: infernal 1 | Item: iron sword with damage >= 100
CustomRite.create("wctest:only_condition")
    .setName("WC Test: Item condition")
    .setDescription("An iron sword with at least 100 damage.")
    .addCircle("infernal", 1)
    .addItem(<minecraft:iron_sword>.anyDamage().only(function(item) {
        return item.damage >= 100;
    }))
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[only_condition] accepted the sword");
    })
    .register();


// Ore dictionary
// Circle: infernal 1 | Item: any log (oak, spruce, birch...)
CustomRite.create("wctest:oredict")
    .setName("WC Test: Ore dictionary")
    .setDescription("Any log.")
    .addCircle("infernal", 1)
    .addItem(<ore:logWood>)
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[oredict] accepted " + ctx.sacrifices[0].item.displayName);
    })
    .register();


// Exact metadata
// Circle: infernal 1 | Item: red wool (meta 14)
CustomRite.create("wctest:metadata")
    .setName("WC Test: Metadata")
    .setDescription("Red wool only.")
    .addCircle("infernal", 1)
    .addItem(<minecraft:wool:14>)
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[metadata] accepted red wool");
    })
    .register();


// Returned items: the iron ingot is given back, the bone is replaced by an arrow
// Circle: otherwhere 1 | Items: iron ingot + bone
CustomRite.create("wctest:returns")
    .setName("WC Test: Returned items")
    .setDescription("The iron ingot comes back. The bone becomes an arrow.")
    .addCircle("otherwhere", 1)
    .addItem(<minecraft:iron_ingot>).returned()
    .addItem(<minecraft:bone>).returnedAs(<minecraft:arrow>)
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[returns] fired: look for the returned items around the circle");
    })
    .register();


// Optional item with an action: a bound waystone that sets the location of the rite
// Circle: otherwhere 1 | Items: ender pearl (+ optionally a Bound Waystone)
CustomRite.create("wctest:optional_location")
    .setName("WC Test: Optional waystone")
    .setDescription("An ender pearl. A Bound Waystone is optional and sets the location of the rite.")
    .addCircle("otherwhere", 1)
    .addItem(<minecraft:ender_pearl>)
    .addItem(<witchery:bound_waystone>).identified("way").optional().action("witchery:set_location")
    .setEffect(function(ctx as RiteContext) {
        if (isNull(ctx.location)) {
            say(ctx, "[optional_location] location = null");
        } else {
            say(ctx, "[optional_location] location = " + ctx.location.x + "," + ctx.location.y + "," + ctx.location.z);
        }
        say(ctx, "[optional_location] waystone sacrificed: " + (isNull(ctx.getSacrifice("way")) ? "no" : "yes"));
    })
    .register();


// Creature sacrifice (the creature is removed from the world)
// Circle: otherwhere 1 | Items: rotten flesh + a zombie standing in the circle
CustomRite.create("wctest:entity")
    .setName("WC Test: Creature sacrifice")
    .setDescription("Rotten flesh and a zombie.")
    .addCircle("otherwhere", 1)
    .addItem(<minecraft:rotten_flesh>)
    .addEntity("minecraft:zombie")
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[entity] the zombie was sacrificed");
    })
    .register();


// Altar power
// Circle: otherwhere 1 | Item: coal | needs an altar with at least 300 power
CustomRite.create("wctest:power")
    .setName("WC Test: Altar power")
    .setDescription("Coal and 300 altar power.")
    .addCircle("otherwhere", 1)
    .addItem(<minecraft:coal>)
    .setPower(300)
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[power] fired: the altar should have lost 300 power");
    })
    .register();


// Coven of at least 2 witches
// Circle: otherwhere 1 | Item: sugar
CustomRite.create("wctest:coven")
    .setName("WC Test: Coven")
    .setDescription("Sugar. Needs a coven of at least 2 witches.")
    .addCircle("otherwhere", 1)
    .addItem(<minecraft:sugar>)
    .setCovenSize(2)
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[coven] fired with a coven of " + ctx.covenSize);
    })
    .register();


// Conditions: only at night, and not during a thunderstorm
// Circle: otherwhere 1 | Item: gunpowder
CustomRite.create("wctest:conditions")
    .setName("WC Test: Conditions")
    .setDescription("Gunpowder. Only at night and not while it thunders.")
    .addCircle("otherwhere", 1)
    .addItem(<minecraft:gunpowder>)
    .addCondition("night")
    .addNegatedCondition("thunder")
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[conditions] fired");
    })
    .register();


// Abort: sacrifices are lost
// Circle: infernal 2 | Item: gold nugget
CustomRite.create("wctest:abort_lose")
    .setName("WC Test: Abort (items lost)")
    .setDescription("Always aborts. The gold nugget is lost.")
    .addCircle("infernal", 2)
    .addItem(<minecraft:gold_nugget>)
    .setEffect(function(ctx as RiteContext) {
        ctx.abort("Aborted: the sacrifices are lost");
    })
    .register();


// Abort with refund: sacrifices are dropped back
// Circle: infernal 2 | Item: iron nugget
CustomRite.create("wctest:abort_refund")
    .setName("WC Test: Abort (refund)")
    .setDescription("Always aborts. The iron nugget is given back.")
    .addCircle("infernal", 2)
    .addItem(<minecraft:iron_nugget>)
    .setEffect(function(ctx as RiteContext) {
        ctx.abortAndRefund("Aborted: the sacrifices are refunded");
    })
    .register();


// A script that throws (null string -> NullPointerException): must be logged, must NOT crash the game
// Circle: infernal 2 | Item: flint
CustomRite.create("wctest:script_error")
    .setName("WC Test: Script error")
    .setDescription("The effect throws an exception.")
    .addCircle("infernal", 2)
    .addItem(<minecraft:flint>)
    .setEffect(function(ctx as RiteContext) {
        val broken as string = null;
        say(ctx, "this is never printed " + broken.length);
    })
    .register();


// An item condition that throws: logged once, the item simply does not match
// Circle: infernal 2 | Item: clay ball
CustomRite.create("wctest:condition_error")
    .setName("WC Test: Condition error")
    .setDescription("The item condition throws an exception.")
    .addCircle("infernal", 2)
    .addItem(<minecraft:clay_ball>.only(function(item) {
        val broken as string = null;
        return broken.length > 0;
    }))
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[condition_error] this should never fire");
    })
    .register();


// Hidden rite: works, but is not listed in the W:R Rites book
// Circle: ritual 1 | Item: snowball
CustomRite.create("wctest:hidden")
    .setName("WC Test: Hidden")
    .setDescription("You should not see this rite in the book.")
    .addCircle("ritual", 1)
    .addItem(<minecraft:snowball>)
    .setHidden(true)
    .setEffect(function(ctx as RiteContext) {
        say(ctx, "[hidden] fired");
    })
    .register();


// Two circles at once
// Circles: infernal 1 (inner) + ritual 2 (outer) | Item: quartz
CustomRite.create("wctest:multi_circle")
    .setName("WC Test: Two circles")
    .setDescription("Quartz, with an infernal small circle inside a ritual medium circle.")
    .addCircle("infernal", 1)
    .addCircle("ritual", 2)
    .addItem(<minecraft:quartz>)
    .setEffect(function(ctx as RiteContext) {
        for c in ctx.circles {
            say(ctx, "[multi_circle] circle " + c.glyph + " size " + c.size);
        }
    })
    .register();


// Placed after an existing rite, in its section
CustomRite.create("wctest:place_after")
    .setName("WC Test: After Light Infusion")
    .setDescription("Listed right after Light Infusion.")
    .insertAfter("witchery:light_infusion")
    .addCircle("ritual", 1)
    .addItem(<minecraft:prismarine_shard>)
    .setEffect(function(ctx as RiteContext) { say(ctx, "[place_after] fired"); })
    .register();


// Placed at the end of a section
CustomRite.create("wctest:place_section")
    .setName("WC Test: End of Curses")
    .setDescription("Last rite of the curse section.")
    .setSection("curse")
    .addCircle("ritual", 1)
    .addItem(<minecraft:prismarine_crystals>)
    .setEffect(function(ctx as RiteContext) { say(ctx, "[place_section] fired"); })
    .register();
```

## RiteContext
RiteContext is a ZenClass that carries meaningful context that can be useful to perform context-aware effects.
How would you do something to the player if you don't know which player started the rite? RiteContext carries this information.
A complete list of the context carried by the rite is shown below:

```
# [String] Returns the internal ID of the rite
RiteContext.getRiteId()

# [IWorld] The world where the rite is performed
RiteContext.getWorld()

# [IBlockPos] Position of the circle (the golden chalk in the center)
RiteContext.getPosition()

# [IBlockPos] Location of the ritual, which a sacrifice can change (for example a Bound Waystone). Null if not set
RiteContext.getLocation()

# [IPlayer] The player that started the rite. Null if the player is offline
RiteContext.getPlayer()

# [String] UUID of the player that started the rite
RiteContext.getPlayerUuid()

# [int] Number of witches in the coven of the player that started the rite
RiteContext.getCovenSize()

# [int] Tick counter of the circle, as W:R passes to the effects of its own rites
RiteContext.getTicks()

# [long] Unique id of this ritual
RiteContext.getRitualId()

# [double[]] Area of the rite as [minX, minY, minZ, maxX, maxY, maxZ]
RiteContext.getBounds()

# [RiteCircle[]] The circles drawn for the rite: glyph block id and size
RiteContext.getCircles()

# [RiteSacrificedItem[]] The items that were sacrificed, with the position where each was consumed
RiteContext.getSacrifices()

# [RiteSacrificedItem] The sacrificed item that was given the identifier with identified(...). 
Null if it was not sacrificed (for example an optional item)
RiteContext.getSacrifice(String identifier)
```

## RiteCircle
You might have notices that some RiteContext methods return RiteCircle objects. Here's what they can provide
```
# [String] Registry name of the glyph block, for example witchery:ritual_circle_glyph
RiteCircle.getGlyph()

# [int] Size of the circle: 1, 2 or 3 (small, medium or large)
RiteCircle.getSize()
```


## RiteSacrificedItem
Represents a sacrificed item in RiteContext. Here's what they can provide
```
# [IItemStack] The sacrificed item (one unit)
RiteSacrificedITem.getItem()

# [IBlockPos] Position where the item was consumed
RiteSacrificedITem.getPosition()

# [long] Numeric key that W:R uses for the item (derived from the identifier string)
RiteSacrificedITem.getIdentifier()
```