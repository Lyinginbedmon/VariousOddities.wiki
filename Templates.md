Templates are a way of altering a creature's species by applying a set of actions to them in order, changing their creature types and abilities accordingly. Just like species, templates can be added or altered using datapacks.

They can currently only be applied through the /species templates command. Unlike species, of which a creature can only have one, creatures can have multiple templates applied at once.

## Properties
Templates consist solely of a series of "operations", which can add, remove, remove_all, or set properties of the creature depending on their settings and type. There is no limit to how many operations a template can have, but they are applied in sequence first to last.

There are two main types of operation:
* Ability operations, which can add new abilities, remove existing abilities, or remove_all abilities of a certain type
* Type operations, which can add new creature types, remove creature types, remove_all creature types of super- or sub-class, or set creature types entirely. Type operations uniquely can be given a "condition", only applying if the creature's types are amenable.

Additionally, there is the replace_supertypes operation which replaces the creature's supertypes with a defined creature type, functioning as a combined remove_all and add type operation.

## Default templates
### Celestial
Animal or Vermin creatures become Magical Beasts, creature becomes Extraplanar, becomes hardier against magic, cold, acid, and lightning damage, and can smite Evil creatures once per day.
### Fiendish
Animal or Vermin creatures become Magical Beasts, creature becomes Extraplanar, becomes hardier against magic, cold, acid, and lightning damage, and can smite Holy creatures once per day.
### Lich
Creature becomes Undead, loses all health abilities, but gains significant natural defenses against most damage, resistance to mind-affecting spells, and their melee attacks have a chance to momentarily paralyse enemies.
### Zombie
Creature becomes Undead, loses all health abilities, as well as all spell-like or supernatural abilities, but becomes more dangerous in combat.