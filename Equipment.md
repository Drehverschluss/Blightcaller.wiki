# Equipment

![Equipment of all tiers](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/11-ausruestung-alle-stufen.png)

## Robes

| Tier | Robe | Armor (hat / top / bottom / boots) | Soul Spell Power per piece | Curse Duration per piece | Made by |
|---|---|---|---|---|---|
| 1 | Blightcaller Robe | 1 / 3 / 2 / 1 | +20 % | +2.5 % | Crafting: Wool and Amethyst Shards |
| 2 | Blight Robe | 1 / 3 / 2 / 1 | +25 % | +5 % | Crafting: Wool and Soul Sand or Soul Soil |
| 3 | Netherite Blight Robe | 1 / 3 / 2 / 1 | +30 % | +7.5 % | Smithing: Netherite Upgrade + tier 2 piece + Netherite Ingot |
| 4 | Blightspore Robe | 1 / 3 / 2 / 1 | +35 % | +10 % | Smithing: Gravemother Upgrade + tier 2 or 3 piece + Gravemother's Spore Crystal |
| 4 | Hexbinder Robe | 1 / 3 / 2 / 1 | +35 % | +10 % | Smithing: Gravemother Upgrade + tier 2 or 3 piece + Gravemother's Bone Crystal |

- Pieces:

  | Robe | Hat | Top | Bottom | Boots |
  |---|---|---|---|---|
  | Blightcaller Robe | Blightcaller Hat | Blightcaller Robe Top | Blightcaller Robe Bottom | Blightcaller Boots |
  | Blight Robe | Blight Hat | Blight Robe Top | Blight Robe Bottom | Blight Boots |
  | Netherite Blight Robe | Netherite Blight Hat | Netherite Blight Robe Top | Netherite Blight Robe Bottom | Netherite Blight Boots |
  | Blightspore Robe | Blightspore Hat | Blightspore Robe Top | Blightspore Robe Bottom | Blightspore Boots |
  | Hexbinder Robe | Hexbinder Hat | Hexbinder Robe Top | Hexbinder Robe Bottom | Hexbinder Boots |

- A full set gives +80 % (tier 1), +100 % (tier 2), +120 % (tier 3) or +140 % (tier 4) Soul Spell Power and 10 / 20 / 30 / 40 % Curse Duration. The armor values are those of the Wizards robes. All values can be changed in `config/blightcaller/equipment.json` (see [[Configuration]]).
- The robes carry their Soul Spell Power as a normal item modifier, so enchantments that need it (like Soulfrost of Spell Power) can be put on them.
- Each robe has its own model and texture; from tier 2 on, parts of it glow in the dark. The robes have their own equip sounds (cloth, with moss for Blightspore and with a quiet rattle of bones for Hexbinder).
- Repair material: Amethyst Shard (tier 1), Soul Sand or Soul Soil (tier 2), Netherite Ingot (tier 3 and 4). The tier 4 robes are rare and do not burn.

![All robes on armor stands](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/robes-all-tiers.jpg)

### Tier 4 sets

| Set | 2 pieces | 4 pieces |
|---|---|---|
| Blightspore Robe (plague and spores, for side A) | +5 % Curse Duration | Pestilence reaches 1 more carrier per cast and deals 10 % more damage |
| Hexbinder Robe (bone and ritual, for side B) | +10 % Soul Spell Power | Last Rites deal 10 % more damage and their cooldown is 3 s shorter |

- The 10 % of the 4-piece bonuses add to the other bonuses of the spell (for Last Rites at curse level 3: +45 % becomes +55 %).
- The set bonuses are datapack files (`data/blightcaller/equipment_set/blightspore.json` and `hexbinder.json`) that point to the modifier spells `blightspore_pestilence` and `hexbinder_last_rites`.

### Effects of the tier 4 robes

The two tier 4 robes have quiet effects of their own (since 0.2.0). They change no value and only show on the one who wears them.

| Robe | Effect |
|---|---|
| Hexbinder Robe (hat) | The brow eye glows brighter while **your own** curses lie on enemies within 24 blocks, more with every cursed enemy: one enemy gives a little more glow, ten almost the full glow. It fades in within about a second and out within two. Curses of other players do not count |
| Blightspore Robe (top) | Now and then a few matte spores in the pale green of the robe fall from the spore clusters on the shoulders, sink slowly and sway |
| Blightspore Robe (bottom) | The same from the hem of the robe |

- Each piece shows its own part; no full set is needed. In a fight there are as many spores as outside of it.
- Never in your own first person view; every other player sees them. No sound.
- Client options `robes.hexbinder_eye` and `robes.blightspore_spores` (both on by default), see [[Configuration]].

![The brow eye of the Hexbinder Robe glows while the enemies behind carry its curses](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/hexbinder-eye.jpg)

![Spores at the shoulder of the Blightspore Robe](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/blightspore-spores.jpg)

![The two tier 4 sets](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/10-ausruestung-stufe4.png)

![Blightspore and Hexbinder](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/robes-tier4.jpg)

![Blightspore Robe Top](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/tooltip-blightspore-robe-top.png)

![Hexbinder Robe Top](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/tooltip-hexbinder-robe-top.png)

### Making the tier 4 robes

1. **Gravemother Upgrade** (Smithing Template), found as loot. It can be copied at the Crafting Table: template, Bone Block and 7 Diamonds give 2 templates.
2. **Gravemother's Spore Crystal** (for the Blightspore Robe) or **Gravemother's Bone Crystal** (for the Hexbinder Robe), found as loot.
3. At the Smithing Table: template + a Blight Robe or Netherite Blight Robe piece + crystal. A tier 4 piece cannot be turned into the other set.

![Smithing a Blightspore piece](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/smithing-blightspore.png)
![Smithing a Hexbinder piece](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/smithing-hexbinder.png)

Template and crystals are in the loot tag `#rpg_series:loot_tier/tier_5_armors`, so they drop where the tier 4 robe materials of the RPG Series drop. See [Loot, trades and advancements](Loot-Trades-and-Advancements).

## Weapons

The Blightcaller has no two-handed staff. Its weapons are one-handed **wands** (Hex Bolt) and **grimoires** (Blight Burst) with the Soul Spell Power of the staves of other classes.

| Weapon | Tier | Soul Spell Power | Spell | Made by |
|---|---|---|---|---|
| Blightcaller Wand | 1 | +5 | Hex Bolt | Crafting: Amethyst Shard, Bone |
| Blight Wand | 2 | +6 | Hex Bolt | Crafting: Soul Torch, Iron Ingot |
| Netherite Blight Wand | 3 | +7 | Hex Bolt | Smithing: Netherite Upgrade + Blight Wand + Netherite Ingot |
| Dragonbone Blight Wand | 4 | +8 | Hex Bolt | Crafting, needs BetterEnd: New Dawn |
| Gravemother's Fingerbone | 5 (unique) | +10 | Hex Bolt + passive Bone Spike | Loot only |
| Blightcaller Grimoire | 1 | +5 | Blight Burst | Crafting: Book, Spider Eye, Bone |
| Blight Grimoire | 2 | +6 | Blight Burst | Crafting: Book, Fermented Spider Eye, Soul Sand or Soul Soil |
| Netherite Blight Grimoire | 3 | +7 | Blight Burst | Smithing: Netherite Upgrade + Blight Grimoire + Netherite Ingot |
| Dragonbone Blight Grimoire | 4 | +8 | Blight Burst | Crafting, needs BetterEnd: New Dawn |
| Gravemother's Herbarium | 5 (unique) | +10 | Blight Burst + passive Grave Mould | Loot only |

- All of them: 3 attack damage, 1.6 attack speed, one-handed, in `#rpg_series:weapon_type/damage_wand` (same enchantments as the wands of the RPG Series). With Better Combat the wands stab like the wands of the RPG Series (`bettercombat:wand`); the grimoires have no Better Combat file and hit with the vanilla arm swing.
- Weapon values are in `config/blightcaller/equipment.json`.

![Blight Wand](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/tooltip-blight-wand.png)

![The weapons](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/weapons.jpg)

### Dragonbone Blight Wand and Grimoire (tier 4, with BetterEnd: New Dawn)

Like the tier 4 staves of Wizards, they are made from BetterEnd: New Dawn materials:

| Weapon | Recipe |
|---|---|
| Dragonbone Blight Wand | Fermented Spider Eye top right; Dragon Bone Block in the center with an Aeternium Ingot right of it; Aeternium Ingot bottom left and Dragon Bone Block bottom middle |
| Dragonbone Blight Grimoire | Fermented Spider Eye on top, Dragon Bone Block – Book – Dragon Bone Block in the middle, two Aeternium Ingots in the bottom corners |

- Without BetterEnd: New Dawn they do not exist (not in the creative tab, not in JEI) and their recipes are skipped. A pack without BetterEnd: New Dawn can register them anyway with `ignore_items_required_mods` in `config/blightcaller/tweaks.json` (server and client the same, restart). They can then come from tier 4 loot.
- Repair with Aeternium Ingots (with Netherite Ingots without BetterEnd: New Dawn). They do not burn.

### Gravemother's Fingerbone and Herbarium (unique)

Two rare weapons that only drop as loot (`#rpg_series:loot_tier/tier_5_weapons`). Their passive only works while the weapon is in the main hand.

| Weapon | Passive |
|---|---|
| Gravemother's Fingerbone | **Bone Spike:** Hex Bolt hits on an enemy with curse level 3 have a 35 % chance to make a bone spike burst from the ground under it, dealing 0.65 × Soul Spell Power to that enemy only. Cooldown 4 s (not shortened by Spell Haste) |
| Gravemother's Herbarium | **Grave Mould:** where Blight Burst bursts, a patch of grave mould stays on the ground for 4 s. Enemies within 2.5 blocks of it get Soulburn every second (0.15 × Soul Spell Power per second for 4 s, Curse Duration adds to that), and your curses tick 15 % stronger on them while they stand in it. At most 2 patches per player at a time (`[grave_mould] max_patches`); a new one makes the oldest wither away |

![Gravemother's Fingerbone](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/tooltip-gravemothers-fingerbone.png)

![Gravemother's Herbarium](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/tooltip-gravemothers-herbarium.png)

![Grave Mould](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/grave-mould.jpg)

## Other items

| Item | What it is |
|---|---|
| Tome of Blight | The spell book of the class (an item of Spell Engine), see [Getting started](Getting-Started#tome-of-blight) |
| Blight Spell Scroll | A scroll with one spell of the tome, from loot |
| Gravemother Upgrade, Gravemother's Spore Crystal, Gravemother's Bone Crystal | Tier 4 robes, see above |
| Soul Rune | From the Runes mod, see [Getting started](Getting-Started#soul-runes) |
| Rings, amulets, relics | See [Jewelry and relics](Jewelry-and-Relics) |
