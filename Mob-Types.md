The mob types system allows different mobs and players to be given specific creature types either simply for flavour in roleplaying or for actual gameplay benefit. The current server-side types of a given mob or player can be viewed in the Adventurer's Journal after gleaning them either through inspection with a Magnifying Glass or through combat, or through the /types command.

# The Types
Types are broken down into supertypes and subtypes and many provide gameplay benefits (if enabled in the config).
## Supertypes
Supertypes describe the greatest properties of a creature and are frequently the most powerful among types. A mob can have more than one supertype, but this is relatively unusual. Certain properties, such as eating, sleeping, or breathing, are additive between supertypes. Hence, if a creature possesses any one supertype that needs to breathe, no amount of types that don't will allow them to avoid suffocation.
### Aberration
Abberrations are strange and otherworldly, often seeming nonsensical under our current understanding of biology, anatomy, and even physics.
### Animal
Animals are commonplace pets and livestock, usually with very limited intelligence.
### Construct
Construct are inert matter that has been shaped, assembled, and given life through magical or technological means.
+ Immune to critical hits, drowning, falling, poison, and paralysis
+ Do not need to eat, sleep, or breathe
- Cannot regain health naturally
### Dragon
Dragons are ancient and powerful reptilian creatures, often with strong magical abilities.
+ Immune to paralysis
### Elemental
Elementals are creatures composed in part or in all of the primordial elements.
+ Immune to critical hits, poison, and paralysis
+ Do not need to eat, sleep, or breathe
### Fey
Fey are whimsical and unnerving spirits of the world.
- Vulnerable to damage from silver and iron weaponry
### Giant
Giants are typically humanoid in shape but of drastically greater scale.
### Humanoid
Humanoids are our baseline, a rectangular torso with a pair of legs, a pair of arms, and a head that does most of the work on top.
### Magical Beast
Magical beasts are similar in many respects to animals, but are often more intelligent and may have one or more magical abilities.
### Monstrous Humanoid
Monstrous humanoids largely resemble humanoids, but are larger or possessing of special abilities.
### Ooze
Oozes are gelatinous and slimy, often seeming to be a primordial form of life that has, nonetheless, persisted to the present day. They tend to lack most recognisable forms of anatomy.
+ Immune to critical hits, poison, and paralysis
+ Do not need to sleep
### Outsider
Outsiders are a rare breed, following most of our normal expectations for a living creature but with the slight adjustments expected of something from another dimension, such as the Nether or the End.
+ Do not need to eat or sleep
### Plant
Plants are nature run amok, often some form of mundane flower that has been exposed to strange alchemy or magic.
+ Immune to critical hits, poison, and paralysis
+ Do not need to sleep
- Vulnerable to fire damage
### Undead
Undead are what once was alive and now is forced to be again by supernatural means.
+ Immune to critical hits, poison, and paralysis
+ Do not need to eat, sleep or breathe
- Cannot regain health naturally
- Vulnerable to holy damage
### Vermin
Vermin are often much like beasts and animals but are frequently smaller and more hostile, including most insects and rodents.
## Subtypes
Subtypes represent smaller properties and details about creatures, usually offering one or more small changes.
### Air
Air creatures have a deep association with the atmosphere around them, often to a physical degree.
### Aquatic
Aquatic creatures are usually encountered in water.
+ Immune to drowning
+ Conduit Power status effect whilst in water
### Augmented
Augmented creatures have been altered from their original state, typically by magical effects.
### Cold
Cold creatures are usually found in icy regions and may even be partially composed of ice.
+ Immune to cold damage
- Vulnerable to fire damage
### Earth
Earth creatures are attuned to the landscape and may be partially made of rock.
+ Mine stone and dirt blocks 30% faster
### Extraplanar
Creatures are considered to be extraplanar when not encountered on their home plane of existence.
### Evil
Evil creatures often spring from the Nether or some form of demonic influence.
+ Immune to evil damage
- Vulnerable to holy damage
### Fire
Fire creatures frequently originate in volcanic areas or the flames of the Nether.
+ Immune to fire damage
- Vulnerable to cold damage
### Goblin
Goblinoids are humanoid creatures notorious for being mischievous or cruel, whether this is deserved or not.
### Holy
Holy creatures are divine and splendid, rarely gracing the mortal world except to battle with their evil counterparts.
+ Immune to holy damage
- Vulnerable to evil damage
### Native
Creatures are considered to be native if encountered in their home plane of existence.
### Reptile
Reptiles are often scaled, usually cold-blooded, and frequently carnivorous.
### Shapechanger
Shapechangers are able to alter their appearance to some degree, sometimes appearing as someone else or as an entirely different species. This gives them a reputation for trickery and deception that is sometimes as accurate as their own self portraits.
### Water
Water creatures are at home in large bodies of water, often never setting foot on dry land.
+ Immune to drowning
+ Conduit Power status effect when in water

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
* **Bat** - Animal
* **Bee** - Vermin
* **Blaze** - Elemental (Fire)
* **Cat** - Animal
* **Cave Spider** - Vermin
* **Chicken** - Animal
* **Cow** - Animal
* **Creeper** - Plant (Evil)
* **Dolphin** - Animal (Aquatic)
* **Donkey** - Animal
* **Drowned** - Undead
* **Elder Guardian** - Aberration (Aquatic)
* **Enderdragon** - Dragon (Extraplanar)
* **Enderman** - Outsider (Extraplanar)
* **Endermite** - Vermin (Extraplanar)
* **Evoker** - Humanoid
* **Fox** - Animal
* **Ghast** - Outsider (Extraplanar)
* **Guardian** - Aberration (Aquatic)
* **Hoglin** - Animal (Extraplanar)
* **Horse** - Animal
* **Husk** - Undead
* **Illusionist** - Humanoid
* **Iron Golem** - Construct
* **Llama** - Animal
* **Magma Cube** - Ooze (Extraplanar, Fire)
* **Ocelot** - Animal
* **Panda** - Animal
* **Parrot** - Animal
* **Phantom** - Undead (Evil)
* **Pig** - Animal
* **Piglin** - Humanoid (Extraplanar)
* **Piglin Brute** - Humanoid (Extraplanar)
* **Pillager** - Humanoid
* **Player** - Humanoid
* **Polar Bear** - Animal
* **Rabbit** - Animal
* **Ravager** - Magical Beast
* **Sheep** - Animal
* **Shulker** - Construct (Extraplanar)
* **Silverfish** - Vermin
* **Skeleton** - Undead
* **Skeleton Horse** - Undead
* **Slime** - Ooze
* **Snow Golem** - Construct (Cold)
* **Spider** - Vermin
* **Squid** - Animal (Aquatic)
* **Stray** - Undead
* **Strider** - Magical Beast (Extraplanar, Fire)
* **Turtle** - Animal
* **Vex** - Fey
* **Villager** - Humanoid
* **Vindicator** - Humanoid
* **Wandering Trader** - Humanoid
* **Witch** - Humanoid
* **Wither** - Undead
* **Wither Skeleton** - Undead
* **Wolf** - Animal
* **Zoglin** - Undead
* **Zombie** - Undead
* **Zombie Horse** - Undead
* **Zombified Piglin** - Undead
* **Zombie Villager** - Undead