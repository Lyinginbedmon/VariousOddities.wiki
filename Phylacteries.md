A phylactery is a magical effect similar to (but distinct from) an enchantment which allows a creature to cheat death by respawning from the affected item. In effect, the phylactery system of *Various Oddities* allows any item to be used as a portable monster spawner by altering its NBT data.

There is no means of creating a phylactery in Survival mode, it is intended as a map-making tool.

# NBT Tags
A phylactery is defined as any item with the Phylactery compound tag in its NBT data. For instance, the following command would produce an apple that spawns an Evoker every 20 minutes until there are at least 3 in the vicinity of the item.

`/give @p minecraft:apple 1 0 {Phylactery:{}}`

Whereas the following command would produce a nether star that spawns a Creeper named "Raelor the Blossoming" within 5 minutes of failing to find a similar Creeper, appearing within 16 blocks of the phylactery.

`/give @p minecraft:nether_star 1 0 {Phylactery:{Unique:1b, Range:16, Duration:6000, SpawnData:{id:"minecraft:creeper",CustomName:"Raelor the Blossoming"}}`

The behaviour of a phylactery can be further refined by adding additional tags within the Phylactery compound tag. A phylactery can any combination of these tags or none of them, as demonstrated above.
* **SpawnData** (compound)
* * Functions identically to the SpawnData tag of monster spawners, allowing you to customise the creatures spawned by the phylactery.
* * By default, phylacteries without this tag will spawn Evokers.
* **Duration** (integer)
* * Alters the amount of time between the phylactery being able to spawn and actually spawning.
* * By default, phylacteries without this tag wait 20 minutes to spawn.
* **Unique** (boolean)
* * If true, prevents the phylactery from spawning any new creatures if one or more identical creatures already exist. For boss mobs, this is always considered to be true regardless of its actual setting.
* * Uniqueness is treated differently depending on whether the phylactery spawns a boss mob; boss mobs of the same type are always treated as identical, non-boss mobs are identical only if they are the same type and have the same custom name. Unlike the population density limit of the Range tag, the Unique tag checks all loaded entities in the world.
* **Range** (integer)
* * How many blocks from the phylactery a creature may be spawned. If there are 3 or more creatures of the same type spawned by this phylactery within this range, the phylactery will not spawn more.
* * By default, phylacteries without this tag affect a 3 block radius.
* **LastSpawn** (long)
* * The point in time when the phylactery most recently became able to spawn more creatures. This is usually set and updated automatically by the system, but freshly spawned-in phylacteries have this set to the current world time.
* * Because this value is based on the total ticks in the world, instead of using an internal timer, phylacteries that are unable to update for protracted periods of time are still aware of how long it has been once they are able to update again (meaning a phylactery that spends an hour in unloaded chunks still counts that time towards its spawning duration).

# Updating

As they exist purely in NBT data without an actual item to operate from, phylacteries are updated remotely by the server according to their context and the settings in the config. Each context can be disabled in the config to refine phylactery behaviour and reduce server load.
* **Players**
* * Phylacteries within a player's immediate inventory (hotbar, main inventory, offhand, and armour slots) are updated every tick, as well as whilst in their ender chest inventory or any carried satchels.
* **Item entities**
* * Phylacteries (and container items holding phylacteries) on the ground will never despawn and are immune to most forms of destruction save for lava and falling into the void. Phylacteries also update normally whilst placed in item frames, though they do not share their invulnerability with the frame. They update every tick, as with players.
* **Containers**
* * Phylacteries in most inventories will update irregularly. Every few minutes (the precise rate is configurable in the config), the system scans all loaded tile entities for phylacteries and notes all those that exist. It then proceeds to update those phylacteries every tick until it fails to find them or the next scan occurs. Additionally, phylacteries inside containers opened by players and in chunks as they are loaded are also added to the list for updating.