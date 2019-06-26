* [biomequery](https://github.com/Lyinginbedmon/VariousOddities/wiki/Commands#biomequery)
* [caster](https://github.com/Lyinginbedmon/VariousOddities/wiki/Commands#caster)
* [journal](https://github.com/Lyinginbedmon/VariousOddities/wiki/Commands#journal)
* [types](https://github.com/Lyinginbedmon/VariousOddities/wiki/Commands#types)

# Commands
## /biomequery
* `/biomequery <biomes> <count/here/source namespace>`
* `/biomequery <spawns> <biome namespace>`

The biomequery command is a utility command used when setting up natural spawn config settings.

**Examples:**
* /biomequery biomes count
* * Returns the number of biomes in your client
* /biomequery biomes here
* * Returns the namespace ID of the biome you are currently standing in
* /biomequery biomes minecraft
* * Returns a list of biomes in your client added by "minecraft"
* /biomequery spawns biomesoplenty:bayou
* * Returns a list of mobs, grouped by their creature type, that will spawn in the Biomes O' Plenty bayou biome (provided Biomes O' Plenty is installed), along with their individual spawn weights

## /caster
* `/caster <add> [username or selector] <value>`
* `/caster <read> [username or selector]`
* `/caster <remove> [username or selector] <value>`
* `/caster <reset> [username or selector]`
* `/caster <set> [username or selector] <value>`

Used to adjust the caster level of a given player. By default this level is set to the initialCasterLevel gamerule (-1 by default), values of 0 or higher will affect the highest level of spell that the associated player can cast. The remove variant cannot reduce caster level below 0, but reset returns it to the initialCasterLevel setting.

**Examples:**
* /caster read
* * Returns the caster level of the command sender.
* /caster set @a[m=0] 4
* * Sets the caster level of all Survival-mode players to 4.
* /caster add Lyinginbedmon 1
* * Increments the caster level of Lyinginbedmon by 1.
* /caster remove Grum 36
* * Decrements the caster level of Grum by 36, to a minimum of 0.
* /caster reset @a
* * Resets the caster level of all players to the initialCasterLevel setting.

## /journal
* `/journal <add> [username] <entry>`
* `/journal <clear> [username]`
* `/journal <list> [username]`
* `/journal <remove> [username] <entry>`

The journal command is used to alter and view a player's Adventurer's Journal data.

**Examples:**
* /journal add Lyinginbedmon minecraft:spider
* * Adds the vanilla Spider's entry to Lyinginbedmon's journal
* /journal clear
* * Clears all entries from your own journal
* /journal list Dinnerbone
* * Lists all entries in Dinnerbone's journal, if any
* /journal remove varodd:kobold
* * Removes the Kobold's entry from your own journal

## /types
* `/types <add> <username or mob namespace> <mob type>`
* `/types <clear> <username or mob namespace>`
* `/types <define> <mob type>`
* `/types <list> <username or mob namespace>`
* `/types <remove> <username or mob namespace> <mob type>`
* `/types <set> <username or mob namespace> <one or more mob types>`
* `/types <view> <username or mob namespace>`

The types command is used to manipulate and review the types config in-game.

**Examples:**
* /types add jeb_ HOLY
* * Adds the HOLY mob type to the player "jeb_", unless they already have it
* /types clear minecraft:zombie
* * Removes all currently-assigned mob types from vanilla Zombies
* /types define UNDEAD
* * Returns a brief description of the UNDEAD mob type
* /types list SLIME
* * Returns a list of players and mobs (grouped) with the SLIME mob type
* /types remove Dinnerbone OUTSIDER
* * Removes the OUTSIDER mob type from the player "Dinnerbone", if they have it
* /types set Grum UNDEAD FEY
* * Assigns the mob types UNDEAD and FEY to the player "Grum", erasing any existing types
* /types view Lyinginbedmon
* * Returns the mob types currently associated with the player "Lyinginbedmon", if any