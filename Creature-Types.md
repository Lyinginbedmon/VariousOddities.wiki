The creature types system allows different mobs and players to be given specific creature types either simply for flavour in roleplaying or for actual gameplay benefit. The current server-side types of a given mob or player can be viewed through the /types list command.

# Index
* [The Types](https://github.com/Lyinginbedmon/VariousOddities/wiki/Creature-Types#the-types)
* * [Supertypes](https://github.com/Lyinginbedmon/VariousOddities/wiki/Creature-Types#supertypes)
* * [Subtypes](https://github.com/Lyinginbedmon/VariousOddities/wiki/Creature-Types#subtypes)
* [Common properties](https://github.com/Lyinginbedmon/VariousOddities/wiki/Creature-Types#common-properties)
* [Customising](https://github.com/Lyinginbedmon/VariousOddities/wiki/Creature-Types#customising)
* * [Default types of vanilla mobs](https://github.com/Lyinginbedmon/VariousOddities/wiki/Creature-Types#default-types-of-vanilla-mobs)

# The Types
Types are broken down into supertypes and subtypes and many provide gameplay benefits (if enabled to do so in the config).
## Supertypes
Supertypes describe the greatest properties of a creature and are frequently the most powerful among types. Typically creatures have only one supertype.
### Aberration
Aberrations are strange and otherworldly, often seeming nonsensical under our current understanding of biology, anatomy, and even physics.
### Animal
Animals are commonplace pets and livestock, usually with very limited intelligence.
### Construct
Construct are inert matter that has been shaped, assembled, and given life through magical or technological means.
+ +5 player health
+ Immune to critical hits, drowning, falling, poison, and paralysis
+ Do not need to eat, sleep, or breathe
- Cannot regain health naturally
### Dragon
Dragons are ancient and powerful reptilian creatures, often with strong magical abilities.
+ +10 player health
+ Immune to paralysis
### Elemental
Elementals are creatures composed in part or in all of the primordial elements.
+ Immune to critical hits, poison, and paralysis
+ Do not need to eat, sleep, or breathe
### Fey
Fey are whimsical and unnerving spirits of the world.
- -5 player health
- Vulnerable to damage from silver and iron weaponry
### Giant
Giants are typically humanoid in shape but of drastically greater scale.
### Humanoid
Humanoids are our baseline, a rectangular torso with a pair of legs, a pair of arms, and a head that does most of the work on top.
### Magical Beast
Magical beasts are similar in many respects to animals, but are often more intelligent and may have one or more magical abilities.
+ +5 player heath
### Monstrous Humanoid
Monstrous humanoids largely resemble humanoids, but are larger or possessing of special abilities.
### Ooze
Oozes are gelatinous and slimy, often seeming to be a primordial form of life that has, nonetheless, persisted to the present day. They tend to lack most recognisable forms of anatomy.
+ +5 player health
+ Blindsight
+ Immune to critical hits, poison, and paralysis
+ Do not need to sleep
- Blind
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
+ +10 player health
+ Immune to critical hits, poison, and paralysis
+ Do not need to eat, sleep or breathe
- Cannot regain health naturally
- Vulnerable to holy damage
### Vermin
Vermin are often much like beasts and animals but are frequently smaller and more hostile, including most insects and rodents.
## Subtypes
Subtypes represent smaller properties and details about creatures, usually offering one or more small changes. Creatures can have any number of subtypes, though it is unusual to have more than 3 at most.
### Air
Air creatures have a deep association with the atmosphere around them, often to a physical degree.
### Amphibious
Amphibious creatures are a subset of Aquatic creatures able to breathe normally on dry land.
+ Can breathe air
### Aquatic
Aquatic creatures are usually encountered in water, rarely venturing outside of it for long.
+ Can breathe underwater
+ Conduit Power status effect whilst in water
- Cannot breathe air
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
### Incorporeal
Incorporeal creatures are spectral and insubstantive, often seeming to be ghosts, apparitions, or clouds of vapour.
+ Immune to fall damage
+ Able to pass through any block open to the air on at least one side, as well as through other entities
- Cannot affect blocks by landing or walking on them, such as pressure plates or crops
### Native
Creatures are considered to be native if encountered in their home plane of existence. Typically this subtype is only present on some Outsiders.
+ Need to sleep and eat
### Reptile
Reptiles are often scaled, usually cold-blooded, and frequently carnivorous.
### Shapechanger
Shapechangers are able to alter their appearance to some degree, sometimes appearing as someone else or as an entirely different species. This gives them a reputation for trickery and deception that is sometimes as accurate as their own self portraits.
### Water
Water creatures are at home in large bodies of water, but are not restricted to like most Aquatic creatures.
+ Can breathe underwater
+ Conduit Power status effect when in water

# Common properties
Several properties recur throughout the types, here is a more elaborate explanation of what they mean

## Vulnerability/Resistance/Immunity to damage
If a creature type conveys immunity to a given form of damage, they will never take damage from that type. Resistance and vulnerability convey a 50% adjustment in the appropriate direction (-50% for resistance, +50% for vulnerability) against the specified damage type.

A creature with multiple applicable resistances to the same damage type will apply the resistance only once, not once per instance. Hence, a creature with types granting them Resistance to Fire multiple times will only receive the standard benefit of resistance, rather than reducing the damage further or attaining wholesale Immunity to Fire. Conflicting resistances cancel out unless one side outnumbers the other, hence a creature with Resistance to Drowning and Vulnerability to Drowning will take normal damage instead, unless it had a second instance of either.

## Immunity to effects
Some specific effects, such as paralysis and poison, are ineffectual against unusual or especially-powerful anatomies. "Paralysis" is here defined as any status effect that would reduce the victim's speed attribute to 0, such as especially strong Slowness effects.

## Eating/Sleeping/Breathing
Different creatures need to perform different basic common actions. A creature that does not need to breathe cannot be suffocated or drowned, a creature that does not need to eat cannot starve, and a creature that does not need to sleep cannot use a bed and does not create phantoms as a result.

Some creatures can breathe underwater but not in open air, and will begin to suffer drowning damage after a short time. This can be mitigated through the use of Water Breathing potions and the Respiration enchantment, which extends their breathing time on land just as it extends the water breathing time for other creatures.

What actions a creature can perform is drawn from the aggregate of their supertypes (actions that all their supertypes possess) and modified by their subtypes (such as an Outsider being unable to sleep, but an Outsider (Native) being able to).

## Natural health regeneration
Most artificial creatures (ie. constructs and undead) do not possess the capacity to regenerate health naturally. They are still able to consume food, but will not regain health from a full hunger bar. This is not true of food that provides status effects, such as golden apples.

# Customising
Mob types are enabled by default but can be rendered purely cosmetic by disabling their benefits and drawbacks in the varodd config.

Both for mobs and players, there is no limitation on which types can be held simultaneously and how many a mob or player can have. Should it be desired, a player can have every single type at once, though this is not recommended and it is typically advised to have 1 supertype and 3 or fewer subtypes.

Types listed in the config are true of all worlds immediately after generation. The /types command can modify the types of all creatures ingame without affecting the config or other world saves.

## Players
Unless specific types are assigned to them, players are considered to be the types for which "minecraft:player" has been assigned in the mob groups. By default, this is set to Humanoid.

Specific players can be manipulated according to gameplay and roleplay preferences in the same way by adding types to them using the /types command or appropriately modifying the config. As an example, "_Lying" is classed as Fey (Holy) by default in the config file.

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