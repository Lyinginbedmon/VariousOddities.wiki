Factions are a means of altering the behaviour of mobs towards specific players based on what those players do with members of that group.

## Factions
Factions are defined by a string either in the source code of a faction mob (such as goblins, kobolds or the Lim) or in their Faction NBT value. Reputation with a faction is stored inside of the player data, so different factions cannot presently be made hostile or friendly to one another.

### Default Factions
* Goblins: "goblin" with an initial reputation of -30
* Kobolds: "kobold" with an initial reputation of 0
* The Lim: "lim" with an initial reputation of 0

## Reputation
Reputation is an integer value ranging from 100 to -100, specific to a given faction. Players that perform harmful actions on faction members (such as attacking or hurting them) will gradually lower their reputation with that faction, whereas players that engage positively with those mobs (such as trading with or healing them) will increase their reputation.

Reputation values are player-specific and usually begin at 0, but specific initial reputation values can be set in the Mobs config.

### Attitudes
There are 5 different attitudes that a given faction can have towards a specific player, based on their reputation value, each occupying a 40-point range. From highest reputation to lowest, these attitudes are: 
* Helpful
* Friendly
* Indifferent
* Unfriendly
* Hostile

Specific kinds of interaction are tied to specific attitudes, so while Unfriendly or Indifferent mobs will only attack you in retaliation, Hostile mobs will attack you on sight.

When your reputation changes sufficiently to enter a new attitude with a given faction, an alert will appear on your action bar notifying you of your new standing. Your reputation will also change 5-15 points in the same direction, preventing you from shifting back soon after from a casual mishap.

## Sub-Factions
All Oddities have a Faction value in their NBT, which can be set using the /entitydata command or when using /summon. An Oddity with a custom faction will contribute (or detract) from a player's reputation with their custom faction, without changing that of their default faction (if any).

Non-faction mobs, such as Ogres or Mimics, can be given a faction allegiance by setting their Faction value, but they will not alter their behaviour in any way.