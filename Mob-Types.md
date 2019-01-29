The mob types system allows different mobs and players to be given specific creature types either simply for flavour in roleplaying or for actual gameplay benefit. The current server-side types of a given mob or player can be viewed in the Adventurer's Journal after gleaning them either through inspection with a Magnifying Glass or through combat, or through the /types command.

# The Types
Types are broken down into supertypes and subtypes and many provide gameplay benefits (if enabled in the config).
## Supertypes
Supertypes describe the greatest properties of a creature and are frequently the most powerful among types. A mob can have more than one supertype, but this is relatively unusual.
### ABERRATION
Abberrations are strange and otherworldly, often seeming nonsensical under our current understanding of biology, anatomy, and even physics.
### ARTHROPOD
Arthropods are typically insect-like and often have rigid segmented exoskeletons. They are affected by enchantments that strike against Spiders, Silverfish, and the like.
### BEAST
Beasts are animals of the wild and obey the standard model we recognise as "this probably just wandered out of the woods to eat your trash dude".
### DRAGON
Dragons are ancient and powerful reptilian creatures and are immune to paralysis status effects, including Slowness.
### FEY
Fey are whimsical and unnerving spirits of the world and take 20% more damage from silver and iron weaponry.
### GIANT
Giants are typically humanoid in shape but of drastically greater scale.
### GOLEM
Golems are inert matter that has been shaped, assembled, and given life through magical or technological means. They are immune to critical hits, cannot drown, suffer no damage from falling, and cannot be poisoned or paralysed (including Slowness). However, they cannot regain health naturally.
### HUMANOID
Humanoids are our baseline, a rectangular torso with a pair of legs, a pair of arms, and a head that does most of the work on top.
### OUTSIDER
Outsiders are a rare breed, following most of our normal expectations for a living creature but with the slight adjustments expected of something from another dimension, such as the Nether or the End.
### PLANT
Plants are nature run amok, often some form of mundane flower that has been exposed to strange alchemy or magic. They are immune to critical hits, paralysis of all kinds, and poison, but take 20% more damage from fire.
### SLIME
Slimes are gelatinous and oozing, often seeming to be a primordial form of life that has, nonetheless, persisted to the present day. Lacking most recognisable anatomy, they are immune to critical hits and cannot be poisoned or paralysed by any means.
### UNDEAD
Undead are what once was alive and now is forced to be again by supernatural means. They cannot be struck with critical hits, cannot drown, and cannot be paralysed or poisoned. However, they cannot regain health naturally, are vulnerable to Smite enchantments, and take 20% more damage from holy sources.
### VERMIN
Vermin are often much like beasts and animals but are frequently smaller and more hostile.
## Subtypes
Subtypes represent smaller properties and details about creatures, usually offering one or more small changes.
### AQUATIC
Aquatic creatures are usually encountered in water and cannot drown.
### COLD
Cold creatures are usually found in icy regions and may even be partially composed of ice. They take no damage from cold and 20% more damage from fire.
### EVIL
Evil creatures often spring from the Nether or some form of demonic influence. They are immune to evil damage and take 20% more damage from holy sources.
### FIRE
Fire creatures frequently originate in volcanic areas or the flames of the Nether. They take no damage from fire and 20% more damage from cold attacks.
### HOLY
Holy creatures are divine and splendid, rarely gracing the mortal world except to battle with their evil counterparts. They take no damage from holy sources and 20% more damage from evil.
### ILLAGER
Illagers are often humanoid creatures with personalities so foul they are driven from popular society. They are affected by enchantments that strike bane to Vindicators and the like.

# Customising
Mob types are enabled by default but can be rendered purely cosmetic by disabling their benefits and drawbacks in the varodd_groups config, under "Type Effects".

Both for mobs and players, there is no limitation on which types can be held simultaneously and how many a mob or player can have. Should it be desired, a player can have every single type at once.

In addition to altering the config file, types can also be viewed and altered using the /types command ingame.

## Mobs
The types of different mobs can be manipulated by adding/removing their namespace ID from the different entries in varodd_groups, under "mob groups". For instance, rabbits could be classed as ILLAGER ABERRATION by adding "minecraft:rabbit" under the ILLAGER and ABERRATION entries. It is not currently possible to assign specific types to specific mobs, only to all mobs of the same type.

If type effects are enabled, removing types from creatures can affect vanilla behaviours. For instance, removing UNDEAD from vanilla zombies will prevent them from being affected by the Smite enchantment.

## Players
Unless specific types are assigned to them, players are considered to be the types for which "minecraft:player" has been assigned in the mob groups. By default, this is set to HUMANOID.

Specific players can be manipulated according to gameplay and roleplay preferences in the same way by adding their case-sensitive username to the appropriate type entries in varodd_groups, under "player groups". As an example, here "Lyinginbedmon" is classed as HOLY FEY by default.

# Default types of vanilla mobs
* **Blaze** - FIRE GOLEM
* **Cave Spider** - ARTHROPOD
* **Creeper** - EVIL PLANT
* **Elder Guardian** - AQUATIC BEAST
* **Enderdragon** - OUTSIDER DRAGON
* **Enderman** - OUTSIDER
* **Evoker** - ILLAGER HUMANOID
* **Ghast** - EVIL
* **Guardian** - AQUATIC BEAST
* **Husk** - FIRE UNDEAD HUMANOID
* **Illusionist** - ILLAGER HUMANOID
* **Iron Golem** - GOLEM
* **Magma Cube** - EVIL SLIME
* **Shulker** - GOLEM
* **Silverfish** - ARTHROPOD VERMIN
* **Skeleton** - UNDEAD
* **Skeleton Horse** - UNDEAD
* **Slime** - SLIME
* **Snow Golem** - COLD GOLEM
* **Spider** - ARTHROPOD
* **Squid** - AQUATIC
* **Stray** - COLD UNDEAD
* **Vex** - FEY
* **Villager** - HUMANOID
* **Vindicator** - ILLAGER HUMANOID
* **Witch** - HUMANOID
* **Wither** - EVIL UNDEAD
* **Wither Skeleton** - UNDEAD
* **Zombie** - UNDEAD HUMANOID
* **Zombie Horse** - UNDEAD
* **Zombie Pigman** - UNDEAD HUMANOID
* **Zombie Villager** - UNDEAD HUMANOID