_Various Oddities_ includes its own magic system, to help bridge the gap between vanilla combat and the more powerful oddities, as well as to diversify player options in both combat and general play.

# Inscribing
Inscribing is the process of writing a given spell onto a piece of paper so that it can be cast. Each spell is given a randomised combination of the four (4) colours of Inscribing Ink when a world is first generated, and this combination must be entered into an inscribing window (either by right-clicking vanilla paper with one or more inks in your inventory, or by using an Inscribing Table) in order to obtain that spell.

Additionally, some spells require additional reagents (which are displayed in the inscribing window when their combination has been entered) and all spells require a certain volume of experience to inscribe (with more powerful spells requiring progressively more levels).

A distinguishing feature between inscribing by hand and using an Inscribing Table is that the table possesses a reference slot. This slot can contain any spell-containing item and will automatically display the combination of the currently-selected spell.

## Inscribing Ink
Inscribing Ink is crafted from Bottles o' Experience, a Gold Nugget, and a corresponding dye. It comes in four (4) colours: red, green, blue, and white. In addition to its use in inscribing, it can be placed on the ground similar to redstone.

# Spell Containers
Using NBT data, spells can be added to any item, but the items currently able to actually cast those spells are scrolls, wands, and spellbooks. All spells can be obtained in scroll form through inscribing, though higher power spells require an Inscribing Table and cannot be inscribed by hand.

An item containing a spell may appear to have a small red 'X' over its icon, this indicates that the contained spell cannot presently be cast for one reason or another. In many cases, this is due to a lack of valid target(s), but further detail can be obtained by reviewing its tooltip (in the case of scrolls, spellbooks, and wands).

Using NBT data to attach a spell to an item not able to cast them (for instance, a Nether Star) can be done to indicate important locations in adventure maps and the like, by restricting the contexts in which the contained spell may be cast.

## Scrolls
Scrolls are the most basic form of spellcasting. They usually contain a single spell (though compound scrolls can occur as loot and function like single-use spellbooks) and are single-use, breaking after a single casting. Scrolls can be created through inscribing (see above).

## Spellbooks
Spellbooks are a means of containing multiple scrolls in a single item. Two kinds of spellbooks exist: the mundane spellbook which has 100 pages and can be crafted, and the Blessed Book magical item which has 1000 pages. Unlike scrolls, spellbooks do not break upon casting, but simply remove the cast spell from their contents.

To add a spell to a spellbook, place the book into a crafting window and add a scroll of the spell to be added. To remove the currently-selected spell from the spellbook, place the book into a crafting window alone. To change the currently-selected spell, right-click without sneaking to open the selection window.

Each spellbook requires at least one (1) page to add a given spell, with more powerful spells requiring additional pages. As such, a mundane spellbook can only hold eleven (11) top-tier spells whereas the Blessed Book can hold one-hundred and eleven (111).

## Wands
Wands are a more durable form of spellcasting than scrolls, being able to cast their contained spells fifty (50) times before breaking. However, they can only ever contain a single spell and its power is limited to lower-tiers (unless NBT data is used to modify their contents). Wands cannot currently be crafted, but can occur as loot.

# Schools of Magic
Each spell has a school which roughly defines its effect. For instance, Evocation spells typically create something from nothing that doesn't last very long, Conjuration spells create a more long-lasting result, and Transmutation spells change one thing into another. Additionally, spells may have descriptors that further refine the general description of their effects.

Different mob types can be resistant or vulnerable to spells of a certain descriptor or entire schools.

## Abjuration
Abjuration is the magic of law and order, frequently preventing effects from functioning, spells from being cast, and creating imposing barriers.
## Conjuration
Conjuration is the magic of lasting creation, frequently providing healing effects and producing mobs and items.
## Divination
Divination is the magic of observation, frequently allowing insight into events and piercing defenses against spying.
## Enchantment
Enchantment is the magic of compulsion, frequently causing creatures to act against their own will.
## Evocation
Evocation is the magic of brief creation, frequently providing instantaneous or short-lived effects and summoning temporary projectiles.
## Illusion
Illusion is the magic of deception, frequently creating half-real sounds and imagery to fool observers.
## Necromancy
Necromancy is the magic of the dead, frequently interacting with and bolstering undead mobs.
## Transmutation
Transmutation is the magic of change, frequently altering the nature of a target from one substance to another.

# Spells
* **Bull's Strength**
* * Transmutation
* * Provides the target with the Strength effect for 3 minutes.
* **Circle Against Evil**
* * Abjuration (Good)
* * Creates a wide circular region that prevents or traps EVIL creatures, lasting 50 minutes.
* **Circle Against Holy**
* * Abjuration (Evil)
* * Creates a wide circular region that prevents or traps HOLY creatures, lasting 50 minutes.
* **Cure Minor Wounds**
* * Conjuration (Healing)
* * Heals the target for 1 point of damage.
* **Cure Light Wounds**
* * Conjuration (Healing)
* * Heals the target for 2-9 points of damage.
* **Cure Moderate Wounds**
* * Conjuration (Healing)
* * Heals the target for 5-19 points of damage.
* **Cure Serious Wounds**
* * Conjuration (Healing)
* * Heals the target for 8-29 points of damage.
* **Hold Monster**
* * Enchantment (Mind-Affecting)
* * Paralyses the target with Slowness 5 for 54 seconds.
* **Hold Person**
* * Enchantment (Mind-Affecting)
* * Paralyses the target HUMANOID with Slowness 5 for 24 seconds.
* **Invisibility**
* * Illusion
* * Provides the target with the Invisibility effect for 3 minutes.
* **Ray of Enfeeblement**
* * Necromancy
* * Provides the target with the Weakness effect for 60 seconds.