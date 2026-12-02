# Loot, trades and advancements

![Loot and trades](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.2.1/14-loot-haendler.png)

## Loot

Blightcaller has no loot tables of its own. Its items are in the **loot tier tags of the RPG Series**, and the loot config of the RPG Series (`config/rpg_series/loot_equipment_v2.json`, part of Spell Engine) decides which chests and bosses drop which tier. So Blightcaller items drop wherever the gear of the other classes of that tier drops.

| Loot tag | Blightcaller items |
|---|---|
| `#rpg_series:loot_tier/tier_1_weapons` | Blightcaller Wand, Blightcaller Grimoire |
| `#rpg_series:loot_tier/tier_1_armors` | Blightcaller Robe (4 pieces) |
| `#rpg_series:loot_tier/tier_2_weapons` | Blight Wand, Blight Grimoire |
| `#rpg_series:loot_tier/tier_2_armors` | Blight Robe (4 pieces) |
| `#rpg_series:loot_tier/tier_3_weapons` | Netherite Blight Wand, Netherite Blight Grimoire |
| `#rpg_series:loot_tier/tier_3_armors` | Netherite Blight Robe (4 pieces) |
| `#rpg_series:loot_tier/tier_4_weapons` | Dragonbone Blight Wand and Grimoire (with BetterEnd: New Dawn) |
| `#rpg_series:loot_tier/tier_5_weapons` | Gravemother's Fingerbone, Gravemother's Herbarium |
| `#rpg_series:loot_tier/tier_5_armors` | Gravemother Upgrade, Gravemother's Spore Crystal, Gravemother's Bone Crystal |
| `#rpg_series:loot_tier/tier_4_accessories` | Rotheart Signet and Amulet, Witchbone Band and Pendant (Curios) |
| `#rpg_series:loot_tier/tier_1_relics` | Grave Candle (Curios) |
| `#rpg_series:loot_tier/tier_2_relics` | Blight Orb (Curios) |
| `#rpg_series:loot_tier/tier_3_relics` | Wailing Skull (Curios) |
| `#rpg_series:loot_theme/generic` | Gravemother's Fingerbone and Herbarium, Grave Candle, Blight Orb, Wailing Skull |

The tier 4 robes themselves are not loot; they are made from the template and the crystals (see [[Equipment]]).

Some vanilla examples with the default loot config:

| Tier | For example |
|---|---|
| Tier 1 weapons and robes | desert and jungle temples, pillager outposts, woodland mansions, common trial chamber rewards |
| Tier 2 robes | ancient city, bastion treasure, stronghold, rare trial chamber rewards, Warden |
| Tier 2 weapons | nether fortress, stronghold, rare trial chamber rewards, Warden |
| Tier 3 weapons | bastion treasure, unique trial chamber rewards, Wither |
| Tier 3 robes | Wither |
| Tier 4 weapons (Dragonbone) | end city treasure, Ender Dragon |
| Tier 5 (uniques, template, crystals) | end city treasure, Ender Dragon, Wither, Warden |

Many structure and boss mods are in that config too, and packs often change it.

![Loot chest](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/loot-chest.jpg)

### Spell scrolls

**Blight Spell Scrolls** are in the spell tag `#spell_engine:treasure`, so they drop as often as the scrolls of the other classes (the scroll loot of the RPG Series picks from that pool, in `config/rpg_series/loot_scrolls_v2.json`). The tier of the scroll matches the chest: Soul Rot and Enfeeble in desert temples, up to Pestilence and Last Rites in bastion treasure.

### More Blightcaller loot for Blightcallers

The RPG Series gives players more loot of their own class (option `class_affiliation_enabled` in the loot config). The tag `#blightcaller:loot_affiliation/blightcaller` tells it which items belong to the Blightcaller: wands, grimoires, robes, the tier 4 materials, jewelry and relics. A player with a **Tome of Blight** in the off hand gets them more often (by the weight in the loot config).

### Other tags

| Tag | Content |
|---|---|
| `#blightcaller:wands`, `#blightcaller:grimoires` | The Blightcaller wands and grimoires |
| `#blightcaller:armor_type/blight_robes` | All 20 robe pieces |
| `#rpg_series:armor_type/magic` | All Blightcaller robes |
| `#rpg_series:weapon_type/damage_wand` | All wands and grimoires |
| `#spell_engine:spell_ring`, `spell_necklace`, `spell_trinket` | Rings, amulets, relics |
| `#curios:ring`, `#curios:necklace` | Rings, amulets |
| `#wizards:wizard_runes` | Soul Rune |

New tag entries take effect from the **second start**: the RPG Series caches the loot tags in `config/rpg_series/tag_cache.json`.

## Wizard Merchant

Blightcaller does not need Wizards. **With Wizards installed**, its Wizard Merchant (in the wizard towers of villages) also offers Blightcaller items, made like the frost offers:

| Level | Offer |
|---|---|
| 1 (Novice) | 8 Soul Runes for 2 Emeralds |
| 2 (Apprentice) | Blight Wand for 18 Emeralds |
| 5 (Master) | Enchanted Blight Grimoire for about 45 to 59 Emeralds |

![Wizard Merchant](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/wizard-merchant.png)

- Like Wizards, there are no robes for sale.
- A merchant picks 2 offers per level from all schools, so each school's offers become a bit rarer.
- Switch: `wizard_merchant` in `blightcaller-server.toml`, section `[trades]`. It applies to offers rolled from then on; merchants keep the offers they already have.

## Advancements

A chain like the one of each Wizards school, in the "Spells" tab of Spell Engine under its classes advancement (also without Wizards):

| Advancement | How |
|---|---|
| Path of Curses | Create a Tome of Blight |
| A First Hex | Bind your first spell to a Tome of Blight |
| Marked for Rot | Cast Hex Bolt or Blight Burst |
| Spreading Blight | Cast a spell from the Tome of Blight |
| Blightcaller (challenge) | Fill a Tome of Blight (one spell per tier) |

There are no rewards. Every recipe also has a hidden advancement that unlocks it in the recipe book.
