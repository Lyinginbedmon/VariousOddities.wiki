# Index
* [Anatomy of a Spell](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#anatomy-of-a-spell)
* [Caster Level](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#anatomy-of-a-spell)
* [Spells by Level](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#spells-by-level)
* * [Level 0 (aka cantrips)](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-0)
* * [Level 1](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-1)
* * [Level 2](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-2)
* * [Level 3](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-3)
* * [Level 4](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-4)
* * [Level 5](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-5)
* * [Level 6](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-6)
* * [Level 7](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-7)
* * [Level 8](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-8)
* * [Level 9](https://github.com/Lyinginbedmon/VariousOddities/wiki/Spells#level-9)

# Anatomy of a Spell
Spells are distinguished by a variety of properties besides their actual effect. These properties include range, duration, whether they are dismissible or not, if they have an alternate effect, and their casting time.
* **Level:** A spell's level gives a rough measurement of how powerful it is. A player must have a caster level of -1 or at least (spell level x 2) - 1 to be able to cast a spell of that level.
* **Casting Time:** How long a spell takes to be activated ("cast"), usually measured in seconds. This value is hidden on container items when the spell cannot presently be cast for whatever reason.
* **Range:** How far from the caster the spell will target, typically ranging from several blocks to only the caster ("personal") to unlimited.
* **Duration:** How long a spell will last once it is cast. Some spells are only active for an instant ("instantaneous"), others last for several seconds or minutes, some spells last indefinitely.
* **Dismissible:** Dismissible spells can be cancelled before their duration expires ("dismissed").
* **Alternate Effect:** If the spell has an alternate effect available, often meaning changing from a ranged effect to a localised effect near the caster. Standard or alternate effect is selected via the spell GUI opened by right-clicking the container item.
* **Components:** All spells have a number of requirements to cast them, these are called "components". Components may be the capacity to speak, to make gestures, certain ingredient items in your inventory, or a specific focus item on your hotbar.

Most details of a given spell are displayed in their description as well as their item tooltip.

## Caster Level
Caster level affects many variables of different spells, ranging from their range, number of targets, to the severity of their effect. A player's caster level is typically between 0 and 20, with a caster level of 1 being require to cast any spell at all (spells require a caster level of at least twice their spell level minus 1 to be castable).

The initialCasterLevel gamerule can be changed to alter the starting caster level of all players (-1 by default). A caster level of -1 is treated as 20.

### Progression
By default, caster level does not change, however config options exist to enable it to increase over time. It will never exceed the caster level required to cast the highest level of spell enabled.

As the player casts spells, their caster XP increases by an amount equal to the level of spell cast divided by their highest possible spell level. If the spell cast is more than 3 levels lower than their highest possible spell, it doesn't give any caster XP at all. Caster level increases by 1 whenever the player's caster XP reaches their current highest possible spell level times 10, then resets to 0.

When this increase occurs is dependent upon config settings. It can occur shortly after a period without combat, when the player next sleeps, or instantly.

Lastly, players can increase their caster level by 1 instantly by consuming a Mote of Magic (this item does not drop naturally and is intended for adventure settings).

# Spells by Level
## Level 0
### Cure Minor Wounds
* Conjuration (Healing)
* **Duration:** Instantaneous

Heals the target (or yourself, alternatively) for 1 point of damage. As this is a healing effect, it can be used to damage UNDEAD creatures.
## Ray of Frost
* Evocation (Cold)
* **Duration:** Instantaneous

Fires a ray of Cold that deals 1-3 damage to a struck creature and lightly freezes the struck position.
## Level 1
### Cure Light Wounds
* Conjuration (Healing)
* **Duration:** Instantaneous

Heals the target (or yourself, alternatively) for 2-9 points of damage. As this is a healing effect, it can be used to damage UNDEAD creatures.
### Magic Missile
* Evocation (Force)
* **Duration:** Instantaneous

Launches 2-5 intangible projectiles that travel directly towards the target entity, ignoring any intervening terrain and dealing 1 damage each.
### Ray of Enfeeblement
* Necromancy
* **Duration:** Instantaneous

Provides the target with the Weakness effect for 1 minute.
## Level 2
### Acid Arrow
* Conjuration (Acid)
* **Duration:** Instantaneous

Produces a sickly green projectile that travels in a straight line until it impacts something, dealing acid damage to creatures and potentially leaving behind a temporary puddle of acid.
### Bull's Strength
* Transmutation
* **Duration:** 3 minutes

Provides the target (or yourself, alternatively) with the Strength effect for 3 minutes.
### Cure Moderate Wounds
* Conjuration (Healing)
* **Duration:** Instantaneous

Heals the target (or yourself, alternatively) for 5-19 points of damage. As this is a healing effect, it can be used to damage UNDEAD creatures.
### Darkness
* Evocation (Darkness)
* **Duration:** 30 minutes (Dismissible)

Creates a 6 block radius sphere of darkness within which creatures are afflicted with Blindness.
### Hold Person
* Enchantment (Mind-Affecting)
* **Duration:** Instantaneous

Paralyses the target HUMANOID creature with Slowness 5 for 24 seconds.
### Invisibility
* Illusion
* **Duration:** Instantaneous

Provides the target (or yourself, alternatively) with the Invisibility effect for 3 minutes.
### Knock
* Transmutation
* **Duration:** Instantaneous or 10 minutes (see text)

Immediately opens the target lock. If said lock is affected by one or more *Lock* spells, overrides them for the next 10 minutes.
### Lock
* Abjuration
* **Duration:** Permanent

Prevents any attempts to remove the target lock by force. Does not prevent interaction by the lock's owner.
### Scorching Ray
* Evocation (Fire)
* **Duration:** Instantaneous

Fires a ray of Fire energy that deals 4-24 damage to a struck creature.
### Silence
* Illusion
* **Duration:** 30 minutes (Dismissible)

Creates a 6 block radius spherical region in which creatures are afflicted with the Deafened status effect.
### Web
* Conjuration
* **Duration:** 30 minutes (Dismissible)

Fills a wide area with temporary Conjured Web, making passage through significantly more difficult.
## Level 3
### Arcane Sight
* Divination
* **Duration:** Instantaneous

Provides the caster with the Arcane Sight status effect for 5 minutes. This allows them to identify ongoing spell objects.
### Circle Against Evil/Holy
* Abjuration (Good)
* **Duration:** 50 minutes

Creates a 3 block radius circular region that prevents EVIL/HOLY creatures from entering. Alternatively, prevents the first such creature that enters from leaving for the duration of the spell. If such an ensnared creature manages to escape by at least 16 blocks, the spell immediately ends.

**Note:** This spell requires a pair of two appropriately-coloured inscribing ink circles, one inset into the other. These circles must be size 3x3 and 7x7 respectively.
### Cure Serious Wounds
* Conjuration (Healing)
* **Duration:** Instantaneous

Heals the target (or yourself, alternatively) for 8-29 points of damage. As this is a healing effect, it can be used to damage UNDEAD creatures.
### Deeper Darkness
* Evocation (Darkness)
* **Duration:** 100 minutes (Dismissible)

An improved version of *Darkness*, with three times the affected area and a significantly greater duration.
### Dispel Magic
* Abjuration
* **Duration:** Instantaneous

Destroys the target ongoing spell, but with decreasing success odds of success against higher level spells.
### Fireball
* Evocation (Fire)
* **Duration:** Instantaneous

Produces a small fireball which detonates violently on impact with a creature or surface, dealing 5-30 fire damage but causing no other terrain damage.
### Lesser Living Terrain
* Enchantment
* **Duration:** 20 minutes (Dismissible)

Loads the target position's chunk regardless of player presence.
### Searing Light
* Evocation
* **Duration:** Instantaneous

Fires a ray of divine energy that affects struck creatures differently depending on their type. Undead receive 5-30 damage, golems receive 2-12 damage, all other creature types receive 2-16 damage.
### Slow
* Transmutation
* **Duration:** Instantaneous

Afflicts the target creature with the Slowness status effect for 18 seconds.
## Level 4
### Dimensional Anchor
* Abjuration
* **Duration:** Instantaneous

Afflicts the target creature with the Anchored status effect, preventing teleportation and the use of portals for 7 minutes.
### Wall of Fire
* Evocation (Fire)
* **Duration:** 5 minutes (Dismissible)

Creates a powerful wall (or ring, alternatively) of fire focused on the target position. Sections of this wall deal fire damage to any creature or item passing through or standing in them, and cannot be extinguished by mundane means.
### Wall of Ice
* Evocation (Cold)
* **Duration:** 7 minutes

Creates a resilient wall (or hemisphere, alternatively) of Conjured Ice blocks focused on the target position. These blocks, if not broken, vanish when the spell expires.
## Level 5
### Hold Monster
* Enchantment (Mind-Affecting)
* **Duration:** Instantaneous

Paralyses any target creature with Slowness 5 for 54 seconds.
### Teleport
* Conjuration
* **Duration:** Instantaneous

Teleports the caster and all allies within arm's reach to wherever the caster is looking up to 64 blocks away. Alternatively, teleports them to the precise co-ordinates given up to 900 miles away. There is a small chance of landing off-target, and an even smaller chance of taking damage during the teleport process. Attempts to teleport into solid matter will randomly shift the destination point until it finds a safe landing zone nearby, but this is not guaranteed to succeed.
### Wall of Force
* Evocation (Force)
* **Duration:** 54 seconds (Dismissible)

Creates an impenetrable wall of pure force. This wall has the same properties as vanilla barrier blocks, but can be destroyed by *Disintegrate*.
### Wall of Stone
* Conjuration (Earth)
* **Duration:** Instantaneous

Creates a wall (or ring, alternatively) of mundane stone blocks. These blocks do not vanish but can be mined as normal.
## Level 6
### Disintegrate
* Transmutation
* **Duration:** Instantaneous

Fires a beam that destroys up to 27 blocks upon contact with solid matter, or deals between 22-132 damage to the first creature it strikes. Creatures killed by this spell leave behind a small pile of dust, but no loot drops.
### Flesh to Stone
* Transmutation
* **Duration:** 15 minutes

Petrifies a target creature.
### Greater Dispel Magic
* Abjuration
* **Duration:** Instantaneous

As *Dispel Magic*, but with much greater odds of success.
### Living Terrain
* Enchantment
* **Duration:** 1 hour (Dismissible)

Loads all chunks in a 3x3 area around the target position regardless of player presence.
### Stone to Flesh
* Transmutation
* **Duration:** Instantaneous

Reverts a petrified creature to their natural state.
### Wall of Iron
* Conjuration
* **Duration:** Instantaneous

Creates a resilient wall of Conjured Iron blocks focused on the target position. These blocks do not vanish but can be mined.
## Level 7
### Finger of Death
* Necromancy (Death)
* **Duration:** Instantaneous

Instantly slays the target creature, with a 5% chance that they instead take 16-31 damage.
### Forcecage
* Evocation (Force)
* **Duration:** 23 hours (Dismissable)

Creates a nigh-indestructible enclosure with bars of pure force around the target point. Optionally, the size of the enclosure can be drastically reduced in exchange for rendering its walls completely solid.
### Greater Arcane Sight
* Divination
* **Duration:** Instantaneous

Provides the caster with the Arcane Sight II status effect for 13 minutes. This allows them to identify ongoing spell objects, as well as the active spell within them.
### Greater Teleport
* Conjuration
* **Duration:** Instantaneous

As *teleport*, but there is no chance of landing off-target or taking damage. Additionally, the standard mode travels up to 128 blocks, and the alternate mode travels up to 1300 miles.
### Repulsion
* Abjuration
* **Duration:** 78 seconds (Dismissable)

Creates a broad field that prevents creatures from approaching closer to you.
### Statue
* Transmutation
* **Duration:** 13 hours (Dismissable)

Converts the target or caster into a highly durable statue whenever they are not sneaking.
### Teleport Object
* Conjuration
* **Duration:** Instantaneous

Similar to *teleport* except that it teleports a single block the caster is looking at instead of any entities, up to 1300 miles away. Alternatively, shunts the target block to a different plane of existence where it cannot be accessed by any means, and where it remains until the spell is dispelled.
### Word of Blindness
* Enchantment (Mind-Affecting)
* **Duration:** Instantaneous

You utter a single word of mystic power that blinds a nearby creature that hears it, potentially permanently.
## Level 8
### Dimensional Lock
* Abjuration
* **Duration:** 5 hours

Afflicts the target region with the Anchored status effect, preventing teleportation or portal use out of the area. If the affected region is loaded while the spell is active, also prevents teleportation or portal usage that would cause creatures to enter it.

**Note:** In the case of portals (such as Nether portals), this is calculated based on where the portal would place the creature, not necessarily where they actually appear. Nether portals target a position and then route to a portal in the vicinity of that position, so placing a *dimensional lock* directly infront of a given portal may not prevent its usage as one might expect.
### Polar Ray
* Evocation (Cold)
* **Duration:** Instantaneous

Fires a ray of intense Cold that deals 15-90 damage to a struck creature and freezes terrain around a struck position.
### Word of Stunning
* Enchantment (Mind-Affecting)
* **Duration:** Instantaneous

You utter a single word of mystic power that temporarily stuns a creature that hears it, causing them to drop their held items.
## Level 9
### Greater Living Terrain
* Enchantment
* **Duration:** 24 hours (Dismissible)

Loads all chunks in a 5x5 area around the target position regardless of player presence.
### Word of Death
* Enchantment (Mind-Affecting)
* **Duration:** Instantaneous

You utter a single word of mystic power that snuffs out the life of a single creature that hears it.