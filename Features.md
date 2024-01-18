## Problem
As part of the design process, when coming up with new ideas for additions to the game, there is a problem of the human-error aspect of design where a designer needs to keep a working memory of all existing features and a mental model of how they all interact (or don't) with each other, due to the complex nature of games and the myriad of often unintuitive and unpredictable ways that various systems and mechanics can interact with each other.

This is easily fallible and introduces delivery risks when unforeseen side-effects of decisions appear out of nowhere, and lacks consistency in the approach to design taken by different people, and potentially turns individuals into knowledge silos or "gurus".

Ideally every designer should have a system of methodically going through and pre-empting possible interactions and their side-effects.

## Feature interaction matrix

To work around this, Rogueworld's main feature list is organised as a "feature interaction matrix", where each feature is ideally a distinct, self-contained part of the game that can potentially interact with any other feature.

Using this, we can chart these features against each other to create a system where interactions can be easily identified, and new additions can be checked against existing features to reduce the chance of forgetting about something.

[https://docs.google.com/spreadsheets/d/1EA5FYPszOUZ4BeJnwwSdCBoW07LfOq2uroentpBYOVE](https://docs.google.com/spreadsheets/d/1EA5FYPszOUZ4BeJnwwSdCBoW07LfOq2uroentpBYOVE)

---- 

### Biomes

## Items

### Spells

#### Spell slots

### Resources
These are items with little to no purpose of their own, and whose primary purpose is to be crafted into other items.
These kinds of items act as increments of a goal for players working towards gaining other items.

### Item attribute scaling
How much more effective this item becomes when used by a player with points in a certain attribute (or set of attributes).

## Inventory

## Crafting

### Recipes

## Races

### Racial traits

## Classes

### Class perks

## Attributes

## Accounts

### Skins

## Base building

## Wards

## Enchantments

Can only have one enchantment applied at a time.

Applying a new enchantment of a higher level than an existing enchantment overwrites that enchantment, and causes any on-end effect to activate.

If an enchantment is applied that is of a lower or equal level than an existing enchantment, the target gains the spell level multiplied by some factor as healing instead of receiving the enchantment.

For example, if a target has a level 5 enchantment, and a level 2 enchantment is then applied to them, the target keeps the existing level 5 enchantment, and is healed for 20 HP (incoming level 2 x 10 (or whatever the healing factor is)).

Applying an enchantment to yourself always takes priority over any existing enchantment, regardless of the spell level of the existing enchantment. In this case, no HP is gained from any difference in levels.

## Curses

Can only have one curse applied at a time.

Applying a new curse of a higher level than an existing curse overwrites that curse, and causes any on-end effect to activate.

If a curse is applied that is of a lower or equal level than an existing curse, the target takes the spell level multiplied by some factor as damage instead of receiving the enchantment.

For example, if a target has a level 5 curse, and a level 2 curse is then applied to them, the target keeps the existing level 5 curse, and is damaged for 20 HP (incoming level 2 x 10 (or whatever the damage factor is)).

## Minions

## Status effects