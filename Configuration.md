# Configuration

Blightcaller has two TOML configs and three JSON configs in the `config` folder. Spell values (damage, curse damage, durations, cooldowns, radius …) are not in a config; they live in the spell files and are changed with a datapack, see [Changing spell values](Changing-Spell-Values).

## Where is what

| What you want to change | Where | How | When it applies |
|---|---|---|---|
| Damage, curse damage per second, curse duration, cast time, cooldown, range, radius, chance of a spell, relic or passive | `data/blightcaller/spell/<id>.json` | Datapack or `kubejs/data`, see [Changing spell values](Changing-Spell-Values) | Rejoin the world / restart the server |
| Values of the skill tree nodes and weapon nodes | `data/blightcaller/spell/<node>.json` (for example `improved_soul_rot.json`) | Datapack | Rejoin / restart |
| Set bonuses of Blightspore and Hexbinder | `data/blightcaller/equipment_set/blightspore.json`, `hexbinder.json` | Datapack | Rejoin / restart |
| Mana costs with RunelessRPG | `data/blightcaller/runelessrpg/spell_costs/blightcaller.json` | Datapack (replaces the whole file) | `/reload` (RunelessRPG reads its data on reload) |
| Curse tick interval, Curse Duration cap, Enfeeble and Gravebind strength | `blightcaller-server.toml`, `[curses]` | Config | While the game runs |
| How Pestilence spreads | `blightcaller-server.toml`, `[pestilence]` | Config | While the game runs |
| Soul Migration (also without Skill Tree), Blightbloom, Grave Mould patches | `blightcaller-server.toml`, `[soul_migration]`, `[blightbloom]`, `[grave_mould]` | Config | While the game runs |
| Wizard Merchant offers | `blightcaller-server.toml`, `[trades]` | Config | For offers rolled from then on |
| Where the skill tree branch goes, weapon nodes, class lock | `blightcaller-server.toml`, `[skill_tree]` | Config | `/reload` or restart |
| Place of the branch and of the weapon nodes | `data/blightcaller/blightcaller_skill_tree/class_branch.json`, `weapon_branch.json` | Datapack, see [Skill tree](Skill-Tree#for-pack-makers) | `/reload` |
| How you see curses, red flash and hurt sound of curse ticks, Drain Soul look, cast particles, death moment, effects of the tier 4 robes | `blightcaller-client.toml` | Config or the mod's config screen | As soon as it is saved |
| Particles of a spell (also Blightcaller's own particle types) | `data/blightcaller/spell/<id>.json`, `visuals` | Datapack, see [Particles and sounds](Particles-and-Sounds) | Rejoin / restart |
| Sounds and their layers | `assets/blightcaller/sounds.json`, `sound_layers.json` | Resource pack, see [Particles and sounds](Particles-and-Sounds) | Reload the resources (F3 + T) |
| Armor and Soul Spell Power of robes and weapons | `config/blightcaller/equipment.json` | Config | Restart |
| Rings, amulets, Grave Ember and Blight Surge | `config/blightcaller/trinkets.json` | Config | Restart |
| Dragonbone weapons without BetterEnd: New Dawn | `config/blightcaller/tweaks.json` | Config | Restart |
| Bosses, immune mobs | Tags `#blightcaller:curse_resistant`, `#blightcaller:curse_immune` | Datapack | `/reload` |

- The **server TOML** is sent to every client when it logs in, so tooltips on the client show the values the server uses. Players who are already online see a changed value in the tooltips after they log in again.
- The **JSON files are not sent** to the clients. They are read once at startup on each side. On a server, give the clients the same files, otherwise their tooltips show other numbers than the server uses (and with `tweaks.json` the item lists would not match).
- JSON has no comments, so all fields are explained below. A file that is missing is written again with the defaults.
- The **spell files** are sent by the server to every client when it joins.

## `blightcaller-server.toml`

### `[curses]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `max_curse_duration_bonus` | 0.6 | 0 – 9 | Highest bonus from Curse Duration (0.6 = curses last at most 60 % longer). Curses that moved to another target are never extended again |
| `curse_tick_interval` | 20 | 1 – 200 | Game ticks between two damage ticks of a curse (20 = once per second). A curse that ends between two ticks ticks once more at its end with the matching share |
| `enfeeble_bonus_per_level` | 0.05 | 0 – 1 | Extra damage taken per effect level of Enfeeble. The spell gives level 2, bosses (`#blightcaller:curse_resistant`) get half: 0.05 = +10 %, bosses +5 % |
| `gravebind_slow_per_level` | 0.3 | 0 – 0.95 | Movement speed lost per effect level of Gravebind. Level 2 for normal targets, level 1 for bosses: 0.3 = 60 % slower, bosses 30 % (at most 95 %) |

### `[pestilence]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `spread_interval` | 40 | 1 – 1200 | Game ticks between two spreading attempts of one carrier (40 = every 2 s) |
| `first_spread` | 20 | 1 – 1200 | Game ticks from the cast to the first spreading attempt (20 = after 1 s). Copies on new carriers wait one `spread_interval` |
| `spread_radius` | 5.0 | 0 – 32 | Blocks around a carrier in which Pestilence looks for a new carrier (needs a line of sight) |
| `max_carriers` | 4 | 1 – 64 | Carriers per cast, the first target included. Skill tree and set bonus add to it per player (`effect_amplifier_add` in their spell files) |

### `[soul_migration]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `always_on` | false | | true: every caster has Soul Migration, also without the skill tree (for packs without Skill Tree) |
| `max_migrations` | 3 | 0 – 64 | How often one curse may move on |
| `range` | 6.0 | 0 – 32 | Blocks around the dead target in which the new target is searched (line of sight) |

### `[blightbloom]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `max_per_tick` | 3 | 1 – 1000 | Most blooms in one server tick, against lag spikes in big hordes. Further blooms wait for the next tick, none is lost. Radius, duration and damage are in the spell `blightbloom.json` |

### `[grave_mould]`

| Option | Default | Range | Meaning |
|---|---|---|---|
| `max_patches` | 2 | 1 – 64 | Most Grave Mould patches of one player at a time; a new one makes the oldest wither away |

### `[trades]`

| Option | Default | Meaning |
|---|---|---|
| `wizard_merchant` | true | Only with Wizards: the Wizard Merchant also offers Soul Runes (level 1), the Blight Wand (level 2) and an enchanted Blight Grimoire (level 5). Applies to offers rolled from then on |

### `[skill_tree]`

Only with Skill Tree (RPG Series). See [Skill tree](Skill-Tree).

| Option | Default | Values | Meaning |
|---|---|---|---|
| `mode` | `"class_tree"` | `class_tree`, `auto`, `own_tab` | Where the branch goes: Class Skills tab (also with More RPG Classes), like that but a separate tab with More RPG Classes, or always the separate tab. Changing it moves the branch; nodes in the old place are reset and their points can be spent again |
| `weapon_skills` | true | | The three Hex Bolt and Blight Burst nodes in the Weapon Skills tab. With More RPG Classes only with `class_tree` |
| `class_tree_layout` | `"respace"` | `respace`, `gap` | Spread all branches evenly again, or leave them and put the Blightcaller branch further out between two of them |
| `class_lock` | true | | Separate tab only: a class in one of the `class_lock_tabs` and the Blightcaller root exclude each other |
| `class_lock_tabs` | `["skill_tree_rpgs:class_skills", "stormcaller:stormcaller", "blightcaller:blightcaller"]` | category ids | Skill tabs that count as a class for `class_lock` |

Example for a pack without Skill Tree:

```toml
[soul_migration]
	always_on = true
```

## `blightcaller-client.toml`

Only changes what this client shows; spells work the same either way. The options can also be changed in the mod's config screen (Mods → Blightcaller → Config).

| Option | Default | Values | Meaning |
|---|---|---|---|
| `[curse_ticks] flash` | true | | A cursed mob flashes red on every curse tick |
| `[curse_ticks] hurt_sound` | true | | A cursed mob plays its hurt sound on every curse tick |
| `[curse_display] veil` | false | | A faint violet veil over cursed mobs, stronger with every curse level (pulsing at 3) |
| `[curse_display] icons` | `"OWN_TARGETS"` | `OFF`, `LOOKED_AT`, `OWN_TARGETS` | Curse icons above the head: none, only for the mob you look at, or also for every mob with one of your curses in range |
| `[curse_display] icon_range` | 16 | 4 – 64 | Range of the curse icons in blocks |
| `[curse_display] icon_size` | 70 | 40 – 100 | Size of the icons in percent |
| `[curse_display] icon_style` | `"DETAILED"` | `SIMPLE`, `DETAILED` | `DETAILED`: tiles that turn grey from the top, with the seconds. `SIMPLE`: small symbols with a ring that runs down |
| `[curse_display] icon_seconds` | true | | Seconds in the corner of the tiles (`DETAILED`; hidden while a tile is too small on the screen) |
| `[curse_display] priority` | `"AUTO"` | `AUTO`, `ICONS`, `JADE` | Only with Jade: `ICONS` keeps the icons and Jade shows only the curse level; `JADE` lets Jade list every curse; `AUTO` = `ICONS` with Health Bars, `JADE` without |
| `[curse_display] hud_row` | `"AUTO"` | `AUTO`, `NAME`, `TEXT`, `ABOVE`, `BELOW`, `OFF` | Only with Health Bars: where the curse row goes at its box (above the name, below the health, outside above or below, off) |
| `[drain_soul] torn_soul` | true | | Drain Soul tears a see-through copy of the target out of its body at every pulse |
| `[casting] weapon_particles` | true | | Small particles at the tip of the wand or grimoire while a Blightcaller spell is cast, yours and those of other players. Off: no cast particles |
| `[moments] death_rot` | true | | A cursed enemy that dies sheds the signs of its curses besides the usual cloud of death, with a very quiet sound if it wore one of your curses. Off: only the usual cloud, no sound |
| `[robes] blightspore_spores` | true | | The Blightspore Robe sheds a few matte spores from the shoulders (top) and the hem (bottom), yours in third person and those of other players. Off: no spores |
| `[robes] hexbinder_eye` | true | | The brow eye of the Hexbinder Robe glows brighter while the wearer's curses lie on enemies within 24 blocks, more with every cursed enemy. Off: the eye always glows as without curses |

The sections `[casting]`, `[moments]` and `[robes]` are new in 0.2.0; an older client config gets them with their defaults on the first start. More about these effects on [Visuals and sounds](Visuals-and-Sounds).

Jade has its own two options for the Blightcaller lines (`Curses (Blightcaller)` and the list or compact style) in its plugin settings.

## `blightcaller/equipment.json`

Robes and weapons, in the same format as the equipment configs of Wizards (Spell Engine). Two sections:

**`weapons`**, keyed by item path: `wand_blightcaller`, `wand_blight`, `wand_netherite_blight`, `wand_gravemother`, `grimoire_blightcaller`, `grimoire_blight`, `grimoire_netherite_blight`, `grimoire_gravemother` (`wand_dragonbone_blight` and `grimoire_dragonbone_blight` only appear when they are registered).

| Field | Meaning |
|---|---|
| `attack_damage` | Attack damage added to the base of 1 (2.0 shows as "3 Attack Damage") |
| `attack_speed` | Added to the base of 4 (−2.4 shows as "1.6 Attack Speed") |
| `attributes` | List of attribute modifiers in the main hand: `attribute` (id), `value`, `operation` |

**`armor_sets`**, keyed by set: `blightcaller_robe`, `blight_robe`, `netherite_blight_robe`, `blightspore_robe`, `hexbinder_robe`.

| Field | Meaning |
|---|---|
| `armor_toughness` | Armor toughness of every piece |
| `knockback_resistance` | Knockback resistance of every piece |
| `head`, `chest`, `legs`, `feet` | Per piece: `armor` (armor points) and `attributes` (list like above) |

Operations: `ADD_VALUE` adds a flat amount (+5 Soul Spell Power), `ADD_MULTIPLIED_BASE` a share of the base (0.25 = +25 %), `ADD_MULTIPLIED_TOTAL` multiplies the total.

Example: the Blight Robe hat with mana from RunelessRPG added.

```json
"head": {
  "armor": 1,
  "attributes": [
    { "attribute": "spell_power:soul", "value": 0.25, "operation": "ADD_MULTIPLIED_BASE" },
    { "attribute": "blightcaller:curse_duration", "value": 0.05, "operation": "ADD_MULTIPLIED_BASE" },
    { "attribute": "runelessrpg:max_mana", "value": 8.0, "operation": "ADD_VALUE" }
  ]
}
```

The set bonuses of the tier 4 robes are not in this file; they are datapack files (`data/blightcaller/equipment_set/`).

## `blightcaller/trinkets.json`

Only matters with Curios API. Read once at startup, restart after a change. Keep the file of server and client equal (the tooltips read the client file).

| Field | Meaning |
|---|---|
| `_comment` | Explanation, ignored |
| `defaults_version` | Set by the mod (see below), leave it as it is |
| `items` | Keyed by item id (`blightcaller:rotheart_ring`, `rotheart_necklace`, `witchbone_ring`, `witchbone_necklace`): `attributes`, a list like in `equipment.json` (`ADD_MULTIPLIED_BASE`, 0.12 = +12 %) |
| `effects` | Keyed by effect id (`blightcaller:grave_ember` of the Grave Candle, `blightcaller:blight_surge` of the Blight Orb): `attributes` of the effect |

```json
"blightcaller:witchbone_ring": {
  "attributes": [
    { "attribute": "spell_power:soul", "value": 0.12, "operation": "ADD_MULTIPLIED_BASE" },
    { "attribute": "blightcaller:curse_duration", "value": 0.03, "operation": "ADD_MULTIPLIED_BASE" },
    { "attribute": "spell_power:haste", "value": 0.05, "operation": "ADD_MULTIPLIED_BASE" }
  ]
}
```

Chances, durations and cooldowns of the relics are in their spell files (`grave_ember.json`, `blight_surge.json`, `wailing_scream.json`).

## `blightcaller/tweaks.json`

| Field | Default | Meaning |
|---|---|---|
| `_comment` | | Explanation, ignored |
| `ignore_items_required_mods` | false | true: registers the Dragonbone Blight Wand and Grimoire also without BetterEnd: New Dawn (without their recipes; they can come from tier 4 loot). Server and client must use the same value. Restart |
| `equipment_defaults_version` | | Set by the mod for `equipment.json` (see below), leave it as it is |

```json
{
  "ignore_items_required_mods": true,
  "equipment_defaults_version": 1
}
```

## Defaults that change in updates

Spell Engine keeps every value that is already in a JSON config, so a changed default would never reach a world that has the file from an older version. Blightcaller therefore keeps a defaults version (`defaults_version` in `trinkets.json`, `equipment_defaults_version` in `tweaks.json`): when an update changes a default, entries that still have exactly the old default get the new one once, entries you changed are kept, and the log says so.

## Tags

| Tag | Type | Default | Meaning |
|---|---|---|---|
| `#blightcaller:curse_resistant` | entity type | `#c:bosses`, `#spell_engine:bosses`, Warden, Elder Guardian | Weakening curses work at half strength, see [Curses](Curses#bosses) |
| `#blightcaller:curse_immune` | entity type | empty | No curses at all |
| `#blightcaller:curses` | mob effect | the six curses | What counts as a curse (curse level, command) |
| `#blightcaller:curse_spells` | spell | the seven curse spells | Trigger of the Wailing Skull |
| `#blightcaller:spell_book/blightcaller`, `#blightcaller:spell_scroll/blightcaller` | spell | the six book spells | Spells of the Tome of Blight and the scrolls |
| `#blightcaller:rune_crafting/reagent/soul_small`, `#blightcaller:rune_crafting/reagent/soul_medium` | item | Soul Sand, Soul Soil / Soul Lantern, Soul Campfire | Ingredients of the Soul Rune recipes |
| `#blightcaller:wands`, `#blightcaller:grimoires`, `#blightcaller:armor_type/blight_robes`, `#blightcaller:loot_affiliation/blightcaller` | item | | See [Loot, trades and advancements](Loot-Trades-and-Advancements) |

Blightcaller also adds its items to tags of other mods (all entries optional, nothing is replaced): the RPG Series loot and type tags (`#rpg_series:loot_tier/*`, `#rpg_series:loot_theme/generic`, `#rpg_series:armor_type/magic`, `#rpg_series:weapon_type/damage_wand`), `#spell_engine:spell_ring`, `#spell_engine:spell_necklace`, `#spell_engine:spell_trinket`, `#spell_engine:treasure` (spell scrolls), `#curios:ring`, `#curios:necklace`, `#wizards:wizard_runes` (Soul Rune) and the vanilla armor tags `#minecraft:head_armor`, `#minecraft:chest_armor`, `#minecraft:leg_armor`, `#minecraft:foot_armor`.

The damage type `blightcaller:curse` (curse ticks) is in `#spell_power:all` and `#minecraft:no_knockback`, so armor does not stop it, resistances do, and it triggers nothing; it is also in `#apothic_attributes:cannot_critically_strike`, so Apotheosis does not roll a critical hit on a tick (the critical roll of a curse happens once, when it is put on).
