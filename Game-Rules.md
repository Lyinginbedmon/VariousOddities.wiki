Game rules are similar to config settings, but can be adjusted in-game using the /gamerule command as necessary, including by command blocks.
# initialCasterLevel
**Default:** -1

The starting caster level of all players, as well as the value that /caster reset sets players to. Values other than -1 affect the highest level of spell that a player can cast.
# corpseSpawn
**Default:** False

Causes corpses to spawn from entities regardless of whether they have any drops. This can potentially result in a large number of entities in some contexts (such as mob grinders), so is disabled by default.
# corpseLoot
**Default:** True

Causes corpses to spawn from entities when their death results in item drops (including players), capturing up to 45 stacks of items and storing them inside the resulting corpse.
# corpseLootTable
**Default:** Blank

Adds loot from the given table to the contents of all corpses, regardless of source or type.