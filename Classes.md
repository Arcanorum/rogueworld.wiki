# Classes

The playable classes in the game are primarily a way of grouping attributes that a player can gain points in around a particular theme or character archetype.

### Attribute scaling

_"Attribute scaling"_ refers to how many points in each attribute a character gains per character level.

Attribute points (APs) are applied to a character automatically based on this scaling. They don't need to be (and can't be) manually spent/assigned to a user's choice of attributes.

This is done to simplify the class attribute system for unfamiliar players and reduce the amount of decisions they need to make (**_K.I.S.S._**), instead of giving them some unspent/unassigned attribute points every level and leaving it up to them to pick which attributes to spend the points on, which they may not understand and get wrong if they aren't familiar with RPGs (**_Pick up and play_**). While this lacks the flexibility and depth that more invested RPG players may expect, it massively reduces the scope to design and balance around when it comes to ensuring that each class is viable, which helps keep development more manageable.

This system is also intended to allow low level characters to be more similar and flexible in their roles in the team early on, as there isn't as much need for role specialisation early on due to most players still being involved in gathering resources, exploring the map, and building a basic base.

The ability for anyone to use generic items roughly as well as each other regardless of class allows them to just use whatever they have available to them at the time, while the team is still gearing up and gradually acquiring class-specific items, that they can then start to redistribute among each other to better take advantage of their respective class attributes. As characters gain more levels, players are increasingly shepherded into conforming to the specialised role of their class, based on their accumulated attribute points (**_Specialisation_**).

A level 1 Witch Doctor may be able to wield a basic sword and use it almost as effectively as a level 1 Warrior, but if the power of the sword scales with the Strength attribute, as the Witch Doctor and the Warrior gain levels, the sword becomes relatively more effective when used by a Warrior, as they gain APs in Strength and the Witch Doctor doesn't, so they should give the sword (or whatever other items they have that another class would benefit more from) to them instead (and vice versa) (**_Reciprocity_**).

More specialised classes with different attribute scaling arrangements may be added in the future based on demand.

Additional options may be added for players seeking more depth in character customisability in the form of optional perks.

Each character starts at level 1, with 8 attribute points in total assigned to various attributes.

Every time they level up, they gain another 8 attribute points, assigned to those same attributes.

Each level 20 character should have a total of 160 attribute points across all of their attributes (20 levels x 8 attribute points per level).

### Limit initial class options
The new user experience for many RPGs can be very overwhelming for those not familiar with the genre, being bombarded by many options for character customisation (classes, races, perks, stats, appearance, etc.).

This fundamental decision about how the user wants to play the game comes right at the start of the game, before they have even had a chance to play a single second of the game and learn something about the world & mechanics, leading to a disorienting experience & potentially regretted decisions later on.

With these problems in mind, it is best to keep the range of customisation options extremely limited for brand new players, potentially to just a single class with the simplest mechanics.

For this, the bog standard [warrior](https://www.youtube.com/watch?v=fTiLb0yYxXU) archetype is ideal, with a clear way to be played, a low barrier for entry, and a low skill ceiling (encouraging players to branch out into more complex classes as they unlock them, and as they become more familiar with the game systems), with easy to obtain and self-explanatory equipment (swords).

This starter class essentially becomes part of the tutorial for the game, restricting more complex mechanics behind additional classes, so they are introduced gradually to the player at their own pace.

Not front-loading the tutorial of the game like this avoids the first few minutes of the game being a big info dump, and standardises the onboarding flow for all players. (_**Pick up and play**_)

## Warrior
![warrior](https://github.com/Arcanorum/rogueworld/assets/9785268/27b61ed5-18aa-4fad-9d25-3e747d4e69fc)

**Summary:** The most basic class (_**K.I.S.S.**_), that serves to familiarise players to the core elements of the game (_**Pick up and play**_), and act as a backbone to a team composition. Primarily uses melee weapons, though also dexterous enough to use a limited assortment of ranged weapons. Intended to always be a reliable class to fall back on for anyone in a team, and a team of only Warriors should still be able to perform reasonably well, though not as well as a team with more specialised roles assigned. Access to only very basic offensive magic through low level curses, primarily to supplement their physical damage output.

Attribute - Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Strength | 5 | 10 | 15 | 20 | 25 | 30 | 35 | 40 | 45 | 50 | 55 | 60 | 65 | 70 | 75 | 80 | 85 | 90 | 95 | 100
Dexterity | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Stealth |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Warding |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Summoning |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Enchanting |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Cursing | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20

**Spell slots:** 1

## Paladin
![paladin](https://github.com/Arcanorum/rogueworld/assets/9785268/5679147b-004c-4db2-af0b-51fea31bb565)

**Summary:** Hybrid melee-support, intended to be on the front lines where they can provide aid to other front line fighters (_**Reciprocity**_), both passively by deploying beneficial wards, and actively by enchanting allies, encouraging the rest of their team to move forward and get stuck into the fight. Access to a fair range of supportive wards and enchantments, which helps to keep them alive given their poor ranged offence options (_**Specialisation**_). Makes for a good meat-shield to benefit ranged damage dealer allies. (_**Purpose**_)

Attribute - Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Strength | 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 | 64 | 68 | 72 | 76 | 80
Dexterity |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Stealth |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Warding | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Summoning |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Enchanting | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Cursing |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  

**Spell slots:** 2

## Hunter
![hunter](https://github.com/Arcanorum/rogueworld/assets/9785268/b60adb13-e11d-4a11-ba1c-12402b674a99)

**Summary:** The main ranged damage dealer (_**Specialisation**_), providing additional damage from afar, especially useful for picking off weakened enemies to remove them from a fight before they can recover (_**Purpose**_), and can also fall back on a limited set of melee weapons in a pinch if caught in close-quarters. Particularly useful in deciding when to engage or disengage from an encounter through their use of stealth, able to conceal nearby allies from detection, or set them up for an ambush on enemies (_**Tactics over twitch**_).

Attribute - Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Strength | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Dexterity | 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 | 64 | 68 | 72 | 76 | 80
Stealth | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Warding |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Summoning |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Enchanting |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Cursing |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  

**Spell slots:** 1

## Druid
![druid](https://github.com/Arcanorum/rogueworld/assets/9785268/cff2a20d-fcd2-47bc-b334-d395f9eb39c3)

**Summary:** Hybrid ranged-support, capable of aiding in combat themselves to a limited degree from a safe distance, but most useful for sending summoned nature spirits into battle to soak up incoming damage (_**Purpose**_), taking pressure off of allies (_**Reciprocity**_), and deploying potent wards to boost their spirits and allies alike (_**Tactics over twitch**_).

Attribute - Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Strength |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Dexterity | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Stealth |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Warding | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 | 33 | 36 | 39 | 42 | 45 | 48 | 51 | 54 | 57 | 60
Summoning | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 | 33 | 36 | 39 | 42 | 45 | 48 | 51 | 54 | 57 | 60
Enchanting |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Cursing |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  

**Spell slots:** 2

## Witch Doctor
![witch-doctor](https://github.com/Arcanorum/rogueworld/assets/9785268/a78b4bbe-cf0e-43e3-bd72-9a6fe96dae53)

**Summary:** The closest thing to a pure support role, that focuses on conditions and status effects (_**Specialisation**_), excelling at manipulating any curses on themselves and their allies, inflicting curses on themselves to heal allies, converting curses on themselves and allies into enchantments (_**Reciprocity**_), consuming curses to heal themselves, and transferring curses to enemies. Also adept at other general support duties, such as enchanting (even without curses), and providing beneficial wards, but with the most limited offensive capabilities (_**Dependency**_).

Attribute - Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Strength |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Dexterity |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Stealth |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Warding | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20
Summoning |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Enchanting | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 27 | 30 | 33 | 36 | 39 | 42 | 45 | 48 | 51 | 54 | 57 | 60
Cursing | 4 | 8 | 12 | 16 | 20 | 24 | 28 | 32 | 36 | 40 | 44 | 48 | 52 | 56 | 60 | 64 | 68 | 72 | 76 | 80

**Spell slots:** 3

## Occultist
![occultist](https://github.com/Arcanorum/rogueworld/assets/9785268/aa305545-7891-47d5-8ec9-d0e4f4203ec1)

**Summary:** The closest thing to a traditional mage, they have access to the widest range of magical abilities (_**Replayability**_), but lacking any particular speciality, being something of a highly flexible magical jack of all trades, well suited to covering duties that aren't already covered by some other role in a given team composition (_**Reciprocity**_). Given how many options they have available to them, they have the most scope for trying out creative combinations of magical effects that wouldn't otherwise be possible or viable for any other class (_**Exploration**_), and as such suits a player who already has a firm grasp of how each type of magic is applied in other classes, and who can bring this knowledge together to greater effect. Being over-reliant on their magic comes at the cost of a lack of consistent damage dealing ability through advanced weapons, and can risk becoming a worse version of some other specialist class if they focus on doing one thing and don't make effective use of their flexibility.

Attribute - Level | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 | 20
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
Strength |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Dexterity |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Stealth |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |  
Warding | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Summoning | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Enchanting | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40
Cursing | 2 | 4 | 6 | 8 | 10 | 12 | 14 | 16 | 18 | 20 | 22 | 24 | 26 | 28 | 30 | 32 | 34 | 36 | 38 | 40

**Spell slots:** 3

## Considered classes

Classes that were thought of, but for whatever reason weren't deemed suitable to include in the playable class selection.

### Necromancer
Decided not to go with this archetype, at least in the typical "lich-lord" minion master sense, as it goes against The Tribe pillar of _**Dependency**_, in that they can become too useful by themselves.

In many online RPGs (EverQuest, Guild Wars, Path of Exile), the necromancer class (or whatever it is called) is often known for being a very good generalist and solo class, that can handle a wide variety of situations by themselves (as they can summon their own teammates, usually from a range of different minion types that they can create their ideal team composition out of), which reduces dependency on other players and doesn't offer a lot to the rest of a team.

Elements of this were incorporated into the Druid and Occultist, able to summon spirits with area effects, and suicide minions.

Potential candidate for enemy team if a competitive mode is added to the game, where some players can play on the evil faction.

### Assassin
Decided not to go with this archetype, as it goes against The Tribe pillar of _**Dependency**_, in that it is an inherently solitary playstyle, that doesn't work well with the chaos of multiple people running around in a combat encounter.

Assassin classes usually emphasise careful individual planning and precise execution against a single target at a time, which doesn't really have anything to do with any of the core design pillars, and just leads to people playing by themselves, which isn't what the game is about.

Elements of this were incorporated into the Hunter, such as providing group/area stealth to avoid damage, careful planning via traps for defensive encounters, and ranged damage support during combat.

Potential candidate for enemy team if a competitive mode is added to the game, where some players can play on the evil faction.

### Monk / Priest / Healer
I don't think a pure traditional healer class would be appropriate, given how they can make self-healing items redundant as a dedicated healer class is just a multi-purpose source of free infinite healing. Leads more into being more action oriented, vs more about planning encounters and the preparation and distribution of relevant healing items (_**Tactics over twitch**_). There should still be demand for producing and consuming healing items.

Elements of this were incorporated into the Witch Doctor in the form of removing curses and applying enchantments, but without the class just  turning into a _"Come here to have your HP bar refilled"_ gimmick.