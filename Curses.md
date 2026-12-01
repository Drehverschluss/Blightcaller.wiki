# Curses

Curses are the heart of the Blightcaller. They are no vanilla poison or wither: they are own effects that undead and bosses can't shrug off, and every caster keeps their own curses on a target.

![Curse level 3](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.2.0/09-fluchstufe.png)

## The six curses

| Curse | From | Damage | Counts for the curse level |
|---|---|---|---|
| Soulburn | Hex Bolt, Blight Burst, Grave Mould, Soulfire Chains, Blightbloom, Soul Echo | yes | yes |
| Soul Rot | Soul Rot | yes | yes |
| Pestilence | Pestilence | yes, and it spreads | yes |
| Enfeeble | Enfeeble, Vengeful Hex, Wailing Skull | no: the target takes more damage from all sources | yes |
| Gravebind | Gravebind | no: the target moves slower | yes |
| Soul Rend | Drain Soul | no | yes |

The six effects are in the mob effect tag `#blightcaller:curses`.

## Ticks

- A curse with damage ticks **every second** (option `curse_tick_interval`). The damage of a tick is fixed when the curse is put on: your Soul Spell Power at that moment with all modifiers, times the factor of the spell. A critical hit is rolled **once**, when the curse is put on, and then every tick of that curse is critical. The target's resistances are read again on every tick.
- **Broken last second:** if a curse ends between two ticks, it ticks once more at its end with the matching share of the damage (0.3 s left = 30 % of a tick). So every percent of Curse Duration adds exactly as much damage.
- Curse ticks are their own damage type `blightcaller:curse`: armor and shields do not stop them, magic resistances do. They give kill credit and experience to the caster, but they **trigger nothing**: no relics, no passives of Spell Engine, no mana leech, no knockback. Only the direct hit of a spell does that.
- The target flashes red and plays its hurt sound on every tick. Each player can turn both off for themself (client options `flash` and `hurt_sound`, see [[Configuration]]).
- If the caster logs out, their curses keep ticking without an attacker (no kill credit in that time). After death and respawn the caster is found again.

## Curse level

The **curse level** of a target is the number of **different** curses on it, **no matter from whom**, at most 3. Two Soulburns from two players count once. Curses without damage count too.

| Spell | Bonus |
|---|---|
| Hex Bolt | +15 % damage per curse level (+25 % with Hex Resonance) |
| Drain Soul | +15 % damage per curse level |
| Last Rites | +15 % per curse level on the base damage and the detonation (+25 % with Improved Last Rites) |
| Bone Spike (Gravemother's Fingerbone) | only at curse level 3 |

Both sides of the skill tree can reach curse level 3 alone, with one spell per tier in the tome: side A with Soulburn, Soul Rot and Gravebind, side B with Soulburn, Enfeeble and Soul Rend. In a group, every curse of another player counts as well.

## Several Blightcallers on one target

- If two players put the same curse on a target, **each one ticks separately** with their own damage and their own credit. The curse level counts the curse only once.
- If the same player puts the same curse on again, their entry is refreshed: new snapshot of the damage, new critical roll, and the later of the old and the new end.
- Last Rites only detonate **your own** curses. Those of other players stay.

## Curse Duration

**Curse Duration** (`blightcaller:curse_duration`) is the second attribute of the class, built like the Spell Critical Chance of Spell Power: items add to it as a multiplier (0.05 shows as "+5% Curse Duration").

- **Duration = (base duration + seconds from the skill tree) × (1 + Curse Duration).** Example: Soul Rot lasts 10 s; with a full tier 2 robe (+20 %) it lasts 12 s, so 12 ticks instead of 10.
- It counts when the curse is put on. Curses that move on (Soul Migration, Pestilence, Infectious Curses) keep their remaining time and are never extended again.
- **Cap:** +60 % (option `max_curse_duration_bonus`). More than that has no effect.

| Source | Curse Duration |
|---|---|
| Blightcaller Robe (tier 1), per piece | +2.5 % |
| Blight Robe (tier 2), per piece | +5 % |
| Netherite Blight Robe (tier 3), per piece | +7.5 % |
| Blightspore and Hexbinder Robe (tier 4), per piece | +10 % |
| Blightspore Robe, set bonus (2 pieces) | +5 % |
| Rotheart and Witchbone rings and amulets | +3 % each |
| Grave Ember (Grave Candle) | +5 % for 6 s |

A full Blightspore set gives +45 %, with an amulet and a ring +51 %, with the Grave Candle up to 56 %.

## Bosses

- **Damage over time works fully** on bosses. That is the role of the class.
- **Weakening works at half strength** on targets in the entity type tag `#blightcaller:curse_resistant`: Enfeeble +5 % instead of +10 %, Gravebind 30 % instead of 60 % slower, Deep Frailty 10 %, Enervation and the Wailing Skull 5 % less damage dealt. The tag contains `#c:bosses`, `#spell_engine:bosses`, the Warden and the Elder Guardian; packs can add more. Spell Engine normally skips slowing effects on bosses; Gravebind gives them the half slow instead.
- **Mobs that refuse effects** (the Wither in vanilla, the Ender Dragon, the bosses of some mods) are cursed anyway, automatically and without a list: ticks, curse level, Last Rites, Pestilence, particles, Jade and saving all work. Gravebind also slows flying enemies.
- `#blightcaller:curse_immune` (empty by default) makes a mob **immune on purpose**: it gets no curses at all.
- Removing the effect with milk, a Totem of Undying or `/effect clear` removes the curse as well.

## Soul Migration

When an enemy with your curses dies, your curses move on with their **remaining time** to enemies within 6 blocks (with a line of sight). Each curse goes to the nearest enemy for which it brings something (the curse is missing there or runs out sooner), so the curses of one dead enemy can spread over several others. Each curse moves on at most 3 times.

![Soul Migration](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/soul-migration.jpg)

- It is the first passive of side A in the [skill tree](Skill-Tree). For packs without Skill Tree, `[soul_migration] always_on = true` gives it to every Blightcaller.
- All of your curses move, also those without damage. Moved curses are never extended again by Curse Duration. Curses detonated by Last Rites are gone before the hit and do not move. Nothing moves while the caster is offline.
- A moving Pestilence takes no new place in its chain and only spreads on while the chain is not full.
- Range and the number of moves are in `[soul_migration]` of `blightcaller-server.toml`.

## Sign per curse

Every curse has its own sign on the mob, so you can tell the curses apart without the icons, also when three or four lie on one target.

| Curse | Sign on the mob |
|---|---|
| Soulburn | Turquoise sculk souls rise just outside the body |
| Soul Rot | Green rot drips and rot smoke at the trunk, short rot stains where the drips land |
| Enfeeble | Violet runes flicker in a circle around the head |
| Gravebind | Ghostly chains |
| Soul Rend | Pale shreds of soul tear loose and flutter away to the side |
| Pestilence | Matte yellow green spores around the legs |

![One sign per curse: Soulburn, Soul Rot, Enfeeble, Gravebind, Soul Rend, Pestilence](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/signs-per-curse.jpg)

The signs are drawn for every cursed mob within 32 blocks, also on bosses, a little thinner on packs. Deepening Rot makes the sign of your curses with damage denser. The short moments of the class (Last Rites, curse level 3, the spore swarm of Pestilence, the death of a cursed enemy) and the sounds are on [Visuals and sounds](Visuals-and-Sounds).

## How you see curses

| Where | What |
|---|---|
| Signs | One sign per curse on the target, see [Sign per curse](#sign-per-curse) |
| Curse level 3 | A ring of hex embers closes above the icons when a target reaches curse level 3, with a dark chime for players with an own curse on it |
| Curse icons above the head | One icon per curse with its remaining time: a tile that turns grey from the top as the curse runs out, with the seconds in the corner. Your own curses are bright with a violet frame, those of other players pale. By default for the mob you look at and every mob with one of your curses within 16 blocks |
| Curse veil | A faint violet veil over cursed mobs, stronger with every curse level. Off by default |
| [Health Bars](https://www.curseforge.com/minecraft/mc-mods/health-bars) | A row of curses with their seconds at the Health Bars box |
| [Jade](https://www.curseforge.com/minecraft/mc-mods/jade) | The curse level (with your Deepening Rot bonus) and, depending on the priority, every curse with its remaining time |

![Curse icons above the head](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/curse-icons.jpg)

- **Priority** (client option `priority`, only with Jade): `ICONS` keeps the icons above the head and Jade only shows the curse level; `JADE` lets Jade list every curse, and the mob in Jade's crosshair gets no icons; `AUTO` (default) picks `ICONS` with Health Bars and `JADE` without.
- Minecraft does not draw the icons while the HUD is hidden (F1), the same as name tags.
- All of this is client only and can be changed by every player, see [[Configuration]].

## Command

`/blightcaller curse` (permission level 2), for testing and for pack makers:

| Command | What it does |
|---|---|
| `/blightcaller curse apply <targets> <curse> <seconds> [power] [factor]` | Curses the targets like a spell would, with you as the caster. Without `power`: your current Soul Spell Power. Damage per tick = power × factor (default 0.25). Critical is rolled, Curse Duration applies |
| `/blightcaller curse info <targets>` | Curse level and every entry (curse, caster, damage per tick, time left) |
| `/blightcaller curse clear <targets> [curse]` | Removes all curses, or one |
