## Purpose

Attributes form the basis of how to limit player characters in certain ways so that everyone can't just do everything as well as each other, which would defeat much of the need to work together.

Acts as a way to group certain game mechanics around a particular theme, and provides a framework to build specialisations around. Based on how attribute points are distributed, this determines the strengths and weaknesses of a character.

### Mastery bonus

When looking at the AP requirements of a spell or item, it is common for a character to have more than that requirement in APs.

> Spell A may have a requirement of 2 APs in Summoning, and a character may have 5 APs in Summoning, so the 3 extra points are of no use to this spell (even if those 3 extra points may make other spells available to be unlocked later).

For spells and items, each additional point in an attribute beyond what the requirement in that attribute is for a spell/item are turned into a bonus that is applied to that spell/item, in the form of a reduction in activation time, where a greater difference between the required APs and APs a character has results in a greater reduction.

> For example, if the bonus per point difference is 10%, then for a spell/item with an AP requirement of 2 (in any attribute, or combination of), if the character has 5 points in that attribute, then the difference is 3, so they would gain a 30% reduction (3 x 10%), or that spell/item activates in 70% of the normal time. This bonus can be configured per spell/item, to combat instances where the reduction in activation rate for certain spells/items needs to be able to be adjusted/limited for balance reasons.

> A spell or item with no AP requirements is not affected by this system. The lack of AP requirements is not considered as 0/zero, but instead as null.

This creates an interesting dilemma for the player, where they can continue to use a weaker spell/item that they can spam due to the activation time reduction, or a more powerful spell/item with higher AP requirements that therefore takes longer to use due to it being closer to their character's own APs, reducing the difference between the APs and thus a lower/no reduction.

Consider the following chart, that demonstrates an example range of spells/items with different requirements in any given attribute, and the bonus for each of those spells/items when used by a range of characters with different amounts of points in that given attribute:

<img width='50%' src="https://github.com/Arcanorum/rogueworld/assets/9785268/c3d4e418-7363-4ba8-b380-5b09f96e2832" />

// TODO what about multiple attribute requirements? provide more concrete examples, in particular with items

## Strength

<img src='https://github.com/Arcanorum/rogueworld/assets/9785268/2f1f737b-b136-46d2-8a58-3bf95b697170' height='64px' style="image-rendering: pixelated;">

Melee items.

## Dexterity

<img src='https://github.com/Arcanorum/rogueworld/assets/9785268/3fecd56c-0dde-4b99-b550-82f8308c334b' height='64px' style="image-rendering: pixelated;">

Ranged items.

Detection/damage avoidance.

Traps & sneak attack items (_**Tactics over twitch**_).

## Aurology

<img src='https://github.com/Arcanorum/rogueworld/assets/9785268/b89e3c36-b278-4711-a320-34e32b97b622' height='64px' style="image-rendering: pixelated;">

Area based passive effects that can be either beneficial or detrimental.

Usefulness scales with the amount of players in the area. Can get a lot more value out of an aura when more players are within range, as it is simply providing it's effect to more players. (_**Tactics over twitch**_)

Auras that include some aspect of the Enchanting attribute typically offer a offensive or defensive buff to allies in the area (sometimes called "wards").

Auras that include some aspect of the Cursing attribute typically cause an offensive or defensive debuff to enemies in the area (sometimes called "pits").

Governs most [auras](https://github.com/Arcanorum/rogueworld/wiki/Spells#aura).

## Summoning

<img src='https://github.com/Arcanorum/rogueworld/assets/9785268/5abcda37-3582-403b-b659-31bebe489333' height='64px' style="image-rendering: pixelated;">

Spawning additional entities into the game world. The term "summon" refers to the thing that is spawned.

Summons that are able to either move around and/or have their own mechanics and AI script are sometimes called "minions". i.e. Imp, Spirit Wolf

Summons that are stationary and act as a temporary environmental benefit or hazard are sometimes called "constructs". i.e. Thorns, Healing Spring

Summons should offer some extra opportunity to players, not take it away from them. Should allow teammates to work together easier, instead of making other players redundant.

Summoning spells that are targetable can be cast on allies, to make the summoned entity follow and protect that ally as if they had summoned it themselves, essentially turning summons from just being something that you can use just to make yourself more powerful, into something that can be extended to the whole team.

For example, the classes that have some melee focus of warrior and paladin (and hunter to an extent) are likely to be at the front and attracting the most attention from enemies and taking the most incoming attacks, but the classes with a focus on ranged attacks that also have access to summoning spells of hunter, druid and occultist can spawn summons and bind them to the melee class characters so they will stay near them to give them assistance, especially if these summons would otherwise be underutilised by hanging back doing nothing at the safe range the summoner may be at.

Summons have their own autonomy as defined by their AI scripts, which is intended to allow the summoner to have an impact outside of their own direct actions, so they don't requiring a lot of extra cognitive effort to micromanage, making them easier to get started with and a good option for new players (available even to the second class available, the Hunter). (_**Pick up and play**_)

If the same summon spell is cast again, the existing minion is destroyed and replaced by the new one.

Governs most [summons](https://github.com/Arcanorum/rogueworld/wiki/Spells#summon).

## Enchanting

<img src='https://github.com/Arcanorum/rogueworld/assets/9785268/07940b54-72a8-451e-a142-afa8ccd07a0c' height='64px' style="image-rendering: pixelated;">

Long duration single-target beneficial effects.

Activates when some condition is met, or an action happens, on the affected entity.

Can be thought of as a loose way to express whether a spell should be considered to have a "morally good" or "holy" alignment in its effects. For example, a summoning spell that also incorporates some element of the enchanting attribute may be like summoning a fairy or beneficial spirit.

Enchanting is also more generally about enchantment manipulation, not just application, so may include things like altering existing enchantments in some way, or removing enchantments on enemies.

Governs most [enchantments](https://github.com/Arcanorum/rogueworld/wiki/Enchantments-&-Curses#enchantments).

## Cursing

<img src='https://github.com/Arcanorum/rogueworld/assets/9785268/a651aa02-aa2f-40fa-a300-06c763f0e408' height='64px' style="image-rendering: pixelated;">

Long duration single-target detrimental effects.

Activates when some condition is met, or an action happens, on the affected entity.

Can be thought of as a loose way to express whether a spell should be considered to have a "morally evil" or "unholy" alignment in its effects. For example, a summoning spell that also incorporates some element of the cursing attribute may be like summoning a skeleton or demon.

Cursing is also more generally about curse manipulation, not just application, so may include things like altering existing curses in some way, or removing curses on allies.

Governs most [curses](https://github.com/Arcanorum/rogueworld/wiki/Enchantments-&-Curses#curses).