# Getting started

![Getting started](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/02-erste-schritte.png)

## Tier 1: Blightcaller Robe, Wand and Grimoire

Blightcaller does not need Wizards; it brings its own tier 1 gear, made from vanilla items.

| Item | Recipe | Values |
|---|---|---|
| Blightcaller Wand | Amethyst Shard top right, Bone bottom left | +5 Soul Spell Power, casts **Hex Bolt** |
| Blightcaller Grimoire | Book + Spider Eye + Bone (shapeless) | +5 Soul Spell Power, casts **Blight Burst** |
| Blightcaller Robe (Hat, Robe Top, Robe Bottom, Boots) | Wool and Amethyst Shards in the shape of the armor piece | +20 % Soul Spell Power and +2.5 % Curse Duration per piece |

![Blightcaller Wand](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/recipe-wand-blightcaller.png)
![Blightcaller Grimoire](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/recipe-grimoire-blightcaller.png)

![Blightcaller Robe Top](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/recipe-blightcaller-robe-chest.png)

- Both weapons are one-handed. The **wand** is the single-target weapon (Hex Bolt hits harder the more curses its target has), the **grimoire** the group weapon (Blight Burst bursts on impact and curses every enemy around it). Pick the one that fits your side of the [skill tree](Skill-Tree), or switch as you like.
- The wand stabs with Better Combat (preset `bettercombat:wand`); the grimoire has no Better Combat file and hits with the normal vanilla arm swing.
- The Blightcaller Robe pieces and the Blightcaller Wand can be smelted back into an Amethyst Shard.

## Tier 2 and 3

| Item | Recipe |
|---|---|
| Blight Wand | Soul Torch top right, Iron Ingot bottom left |
| Blight Grimoire | Book + Fermented Spider Eye + Soul Sand or Soul Soil (shapeless) |
| Blight Robe | Wool and Soul Sand or Soul Soil in the shape of the armor piece |
| Netherite versions (tier 3) | Smithing Table: Netherite Upgrade + tier 2 piece + Netherite Ingot |

The Blight Wand smelts back into an Iron Nugget, the Netherite pieces into Netherite Scrap. Tier 4 is made at the Smithing Table, see [[Equipment]].

## Soul Runes

Without [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) every Blightcaller spell costs one **Soul Rune** (`runes:soul_stone`). The Runes mod has no recipe for it, so Blightcaller adds four:

| Recipe | Result |
|---|---|
| Stone base (any stone of `#runes:rune_crafting/base/stone`, for example Cobblestone) + Soul Sand or Soul Soil, by hand | 2 Soul Runes |
| Stone base + Soul Lantern or Soul Campfire, by hand | 4 Soul Runes |
| The same at the Rune Crafting Altar of Runes | 8 or 16 Soul Runes |

![Soul Rune](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/recipe-soul-rune-small.png)
![Soul Rune](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/recipe-soul-rune-medium.png)

With RunelessRPG the spells cost mana instead and need no runes, see [Spells](Spells#costs). With Wizards installed, the Wizard Merchant also sells Soul Runes.

## Tome of Blight

![A Hexbinder at the Spell Binding Table](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/spell-binding-table-scene.jpg)

Create a **Tome of Blight** at the **Spell Binding Table** of Spell Engine, just like the books of the other classes. Then bind its spells there, one at a time. Each spell needs levels and Lapis Lazuli; the higher the tier, the more.

![Spell Binding Table](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/spell-binding-table.png)

| Tier | Spells in the tome |
|---|---|
| 2 | Soul Rot, Enfeeble |
| 3 | Gravebind, Drain Soul |
| 4 | Pestilence, Last Rites |

- A tome holds **one spell per tier** (3 of 6), like the books of the other classes.
- Hold the tome in the **off hand** (or in its Curios slot) and a Blightcaller wand or grimoire in the main hand to cast its spells.
- **Blight Spell Scrolls** with the same spells drop as loot (see [Loot, trades and advancements](Loot-Trades-and-Advancements)).

![Tome of Blight](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/03-zauberbuch.png)

## Which weapon casts what

| In the main hand | Spell of the weapon | With the Tome of Blight |
|---|---|---|
| Any Blightcaller wand (tier 1 to 4) | Hex Bolt | plus the bound spells of the tome |
| Gravemother's Fingerbone | Hex Bolt, passive Bone Spike | plus the bound spells of the tome |
| Any Blightcaller grimoire (tier 1 to 4) | Blight Burst | plus the bound spells of the tome |
| Gravemother's Herbarium | Blight Burst, passive Grave Mould | plus the bound spells of the tome |

## Recipe book

Every Blightcaller recipe unlocks in the recipe book as soon as you pick up one of its ingredients. The rune recipes only exist with Runes (always the case, it is required), the Dragonbone recipes only with BetterEnd: New Dawn.

## Next steps

- [[Spells]]: what each spell does.
- [[Curses]]: curse level, Curse Duration and how curses tick.
- [[Equipment]]: robes and weapons of tier 2 to 4.
