## Purpose

An enchantment or curse is typically an effect that can be applied to an entity, where an enchantment is beneficial, and a curse is detrimental, and that may have:

- **A duration**: How long the effect will last before it is automatically removed.
  - An effect without a duration will last until it is removed by some other means.
- **An on-apply effect**: Something that happens to the target entity when it is applied to them.
  - e.g. Gain HP when effect is applied, damage all nearby enemies when effect ends.
- **An on-remove effect**: Something that happens to the entity it is applied to when it is removed from them.
  - e.g. Take damage when effect ends, heal all nearby allies when effect ends.
- **An on-action effect**: Something that happens to the entity it is applied to when they perform a specific action as defined by the effect.
  - e.g. Entity deals more damage with their next attack, entity takes damage every time they move.
- **A periodic effect**: Something that happens to the entity it is applied to at a regular interval.
  - e.g. Gain HP every few seconds
- **A passive effect**: Something that changes about the entity's state while it is applied to them.
  - e.g. Reduced damage taken, faster movement speed

## Enchantments

An entity can only have one enchantment applied at a time.

Applying a new enchantment of a higher level than an existing enchantment overwrites that enchantment, and causes any on-remove effect to activate.

If an enchantment is applied that is of a lower or equal level than an existing enchantment, the target gains the spell level multiplied by some factor as healing instead of receiving the enchantment.

For example, if a target has a level 5 enchantment, and a level 2 enchantment is then applied to them, the target keeps the existing level 5 enchantment, and is healed for 20 HP (incoming level 2 x 10 (or whatever the healing factor is)).

Applying an enchantment to yourself always takes priority over any existing enchantment, regardless of the spell level of the existing enchantment. In this case, no HP is gained from any difference in levels.

Governed by the [Enchanting attribute](https://github.com/Arcanorum/rogueworld/wiki/Attributes#enchanting).


## Curses

An entity can only have one curse applied at a time.

Applying a new curse of a higher level than an existing curse overwrites that curse, and causes any on-remove effect to activate.

If a curse is applied that is of a lower or equal level than an existing curse, the target takes the spell level multiplied by some factor as damage instead of receiving the enchantment.

For example, if a target has a level 5 curse, and a level 2 curse is then applied to them, the target keeps the existing level 5 curse, and is damaged for 20 HP (incoming level 2 x 10 (or whatever the damage factor is)).

Governed by the [Cursing attribute](https://github.com/Arcanorum/rogueworld/wiki/Attributes#cursing).

## _"Why only one of each?"_

These kinds of complex abilities can have a wide range of passive and active effects.

When allowing multiple of them to be stacked on the same entity at the same time, they can potentially interact with each other in certain combinations that may be detrimental to the game (from simply being overpowered leading to them becoming meta, to being buggy and potentially abusable).

Due to development constraints (i.e. not being a large team of full-time experienced RPG designers), the project doesn't want to have to deal with the design and implementation complications associated with allowing stacking effects and having to balance and bug-fix around them constantly as new weird interactions are discovered.

By keeping it simple by only allowing a single enchantment and a single curse to be applied at once, and adding a bit more optional depth to them based on how they are used, the development overhead of supporting these features can be kept manageable.