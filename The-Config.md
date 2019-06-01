The *Various Oddities* config is broken into sections for ease of navigation.
* [General](https://github.com/Lyinginbedmon/VariousOddities/wiki/The-Config#general)
* [Client](https://github.com/Lyinginbedmon/VariousOddities/wiki/The-Config#client)
* [Creature types](https://github.com/Lyinginbedmon/VariousOddities/wiki/The-Config#creature-types)
* [Magic](https://github.com/Lyinginbedmon/VariousOddities/wiki/The-Config#magic)
* [Mobs](https://github.com/Lyinginbedmon/VariousOddities/wiki/The-Config#mobs)
* [Phylacteries](https://github.com/Lyinginbedmon/VariousOddities/wiki/The-Config#phylacteries)

# General
These settings relate to a few minor or utility functions, as well as specific options for blocks and items.
* Verbose logs - (default: false) Causes more log messages due to a variety of events, used for debugging problems
* Attribute modifier UUIDs - A series of unique ID values for attribute modifiers from items and status effects. These should almost never need to be changed, but are included as config values just in case.

## Item settings
* Eggs-only mode - (default: false) Removes the vast majority of items from the mod, excluding spawn eggs, coins, inscribing ink, and all blocks. This is intended for use when *Various Oddities* is used purely for mob cosmetics. Note that whilst this shouldn't cause errors in the mod itself, it will cause a large number of errors in the loot tables unless these are overridden with a data pack.
* Unlimited Ring of Invisibility - (default: false) Removes the time limit on the Ring of Invisibility, allowing it to be used indefinitely.
* Ring of Invisibility duration - (default: 180) Number of seconds the Ring of Invisibility can be used continuously. Overridden by the unlimited option.
* Unlimited Ring of Feather Falling - (default: false) Disables durability damage on the Ring of Feather Falling, allowing it to prevent all fall damage.
* Ring of Feather Falling durability - (default: 80) How much damage the Ring of Feather Falling can prevent before recharging. Overridden by the unlimited option.
* Ring of Regeneration heal rate - (default: 4) Number of seconds between healings by the Ring of Regeneration.
* Ring of Sustenance feeding rate - (default: 30) Number of seconds between feedings by the Ring of Sustenance.
* Tanglefoot Bag max size - (default: 4.8) The maximum height of a creature that can be affected by the Tanglefoot Bag.
* Dust of Dryness maximum volume - (default: 128) The maximum number of water blocks that the Dust of Dryness can remove in one operation.
* Scarab of Protection durability - (default: false) Hides the durability bar on the Scarab of Protection, preventing players from knowing its remaining durability.

## Block settings
* Lantern light blocks decay - (default: false) Causes light blocks placed by lanterns to randomly decay over time. Intended for extra certainty that they won't be left behind under high CPU events.
* Locks prevent block breaking - (default: true) Prevents players from breaking any block with at least one closed lock attached to them.
* Stone of Alarm alert visibility - (default: 1) Controls who sees the alerts created by the Stone of Alarm, where 2 is only the stone's owner, 1 is the owner and Creative players, and 0 is all players.
* Lim waystones minimum distance - (default: 128) The minimum distance two Lim waystones must be from one another to link together.
* Lim waystones maximum distance - (default: 256) The maximum distance two Lim waystones can be from one another to link together.

# Client
These settings affect several cosmetics on the client-side, with no impact to server behaviours.

* Render baubles - (default: true) Renders worn baubles on players wearing them.
* Display repair cost - (default: false) Adds an item's repair cost to the extra/advanced tooltips. Useful when using the Restorative Ointment.
* Holy Symbol highlight - (default: true) Displays a glowing skeleton skull above all nearby mobs/players affected by the current held holy symbol.
* Mage Hand transparency - (default: 0.25) Controls how see-through the Mage Hand entity is.
* Thunderstone sound - (default: true) Causes Thunderstones to emit a lightning strike sound when thrown.
* Deafened chat messages - (default: false) Prevents players receiving chat messages if they are currently Deafened.

# Creature Types
These settings relate to [the creature types system](https://github.com/Lyinginbedmon/VariousOddities/wiki/Mob-Types).

* Group Effects - (default: true) Allows a creature's assigned types to affect gameplay. Disabling this causes creature types to be purely roleplay.
* Mob groups - Contains a map of creature types to all the mobs within them. Altering these entries adds/removes the corresponding types from the affected mobs.
* Player groups - Contains a map of creature types to player usernames. Functions identically to mob groups, but specific to players.
* Zombie mobs - A list of mobs that are considered to be zombies. These creatures are made to attack non-Undead humanoids and golems.
* Zombie food - A list of mobs that zombie mobs will attack in addition to their usual targets. This is usually (but not always) mobs that can be converted into zombies.

# Magic
These settings control various aspects of [the magic system](https://github.com/Lyinginbedmon/VariousOddities/wiki/Magic).

* Enable Inscribing - (default: true) Allows players to inscribe scrolls by hand or via the inscribing table. Disabling this prevents players from obtaining scrolls except through loot, though it does not prevent crafting the inscribing table (only using it).
* Forbidden Spells - (default: blank) The names of specific spells can be added here to remove them from the registry and prevent their use.
* Maximum spell level - (default: 9) Defines the highest spell level that can be registered. Lowering this causes more powerful spells to be unavailable, setting it to -1 prevents any spells from registering.
* Minimum spell level - (default: 0) Defines the lowest spell level that can be registered. Raising this increases the average power of the spell system by removing weaker spells.

# Mobs
These settings include the optional AI of different oddities as well as their spawn settings.

# Phylacteries
These settings relate to [the phylactery system](https://github.com/Lyinginbedmon/VariousOddities/wiki/Phylacteries).

* Enabled - (default: true) Setting this to false completely disables the phylactery system
* Containers - (default: true) This option allows phylacteries to update inside of container blocks, like chests. Spawned mobs will spawn in the vicinity of the block the phylactery is in.
* Items - (default: true) This option allows phylacteries to update when on the ground or in item frames. Spawned mobs will spawn in the vicinity of the block the item or frame is in.
* Players - (default: true) This option allows phylacteries to update whilst carried in the player's inventory (main, armour, or ender chest). Spawned mobs will spawn in the vicinity of the block the player is in.
* Container update rate - (default: 3600) Controls how frequently the phylactery system will scan the world for loaded tile entities containing phylacteries.
* Prevent Eating - (default: true) Prevents players from eating phylactery items made from food, causing them to instead drop the item and experience several negative status effects.