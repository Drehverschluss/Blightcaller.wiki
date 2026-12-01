# Spells

Blightcaller has 8 soul spells: one for the wand (tier 0), one for the grimoire (tier 1) and six in the **Tome of Blight** (tiers 2 to 4, two each). All of them deal damage of the school `spell_power:soul`, which scales with **Soul Spell Power**. Six of them put a **curse** on their targets; how curses tick, stack and spread is on the page [[Curses]].

## Overview

Damage is a factor of your Soul Spell Power (0.53 = 53 % of it). Curse damage is per second, the duration is the base duration before Curse Duration.

| Spell | Tier | Source | Cast | Cooldown | Range | Direct damage | Curse | Special |
|---|---|---|---|---|---|---|---|---|
| Hex Bolt | 0 | All wands | 1 s | – | 48 | 0.53 | Soulburn: 0.12 per second, 4 s | +15 % damage per curse level of the target |
| Blight Burst | 1 | All grimoires | 1.1 s | – | 48 | up to 0.54 (less towards the edge) | Soulburn: 0.15 per second, 4 s | Bursts on impact, every enemy within 3 blocks |
| Soul Rot | 2 | Tome | 0.5 s | – | 24 | – | Soul Rot: 0.16 per second, 10 s | The long curse with damage |
| Enfeeble | 2 | Tome | 0.5 s | 15 s | 24 | – | Enfeeble: 8 s, +10 % damage taken from all sources (bosses +5 %) | No damage of its own |
| Gravebind | 3 | Tome | 0.5 s | 15 s | radius 5 around you | 0.6 to every enemy | Gravebind: 6 s, 60 % slower (bosses 30 %) | No knockback |
| Drain Soul | 3 | Tome | channel 4 s | 8 s, shorter if you stop early | 16 | 0.875 per second | Soul Rend: lasts 8 s after the last pulse | Heals you 0.25 per second; +15 % per curse level |
| Pestilence | 4 | Tome | 0.8 s | 8 s | 24 | – | Pestilence: 0.4 per second, 10 s | Spreads to up to 4 carriers per cast |
| Last Rites | 4 | Tome | instant | 15 s | radius 8 around you | 4.0 to the enemy with the most of your curses | – | Detonates your curses: damage of their next 4 s × 1.5 at once; +15 % per curse level |

The spell tooltips show these numbers with your own Soul Spell Power and Curse Duration, for example "Soulburn: 1.8 soul damage per second for 4 s (7.2 in total)".

Every spell has its own sounds while it is cast and when it is released, and small particles rise from the tip of your wand or grimoire while you cast. See [Visuals and sounds](Visuals-and-Sounds).

![Tome of Blight](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/03-zauberbuch.png)

## Costs

- **Without RunelessRPG** every spell costs one **Soul Rune** (`runes:soul_stone`), like the Wizards spells cost their runes. See [Getting started](Getting-Started#soul-runes) for the rune recipes.
- **With [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg)** they cost mana instead. No rune is needed and none is used; the tooltip shows the mana cost instead of the rune. The costs come from the file `data/blightcaller/runelessrpg/spell_costs/blightcaller.json` (factors on RunelessRPG's tier table, see [Changing spell values](Changing-Spell-Values#mana-costs)).

| Spell | Mana (RunelessRPG defaults, measured with RunelessRPG 0.4.1) |
|---|---|
| Hex Bolt | 3.5 |
| Blight Burst | 4 |
| Soul Rot | 4 |
| Enfeeble | 5 |
| Gravebind | 10 |
| Drain Soul | 20 for the full channel, paid in 8 steps of 2.5 while you channel |
| Pestilence | 10 |
| Last Rites | 10 |

![Mana in the tooltip](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/tooltip-blightcaller-wand-mana.png)

Everything else costs nothing: the Blight Orb, the passives of the relics (Grave Candle, Wailing Skull) and of the unique weapons (Bone Spike, Grave Mould), all skill tree passives and the curse ticks.

## Hex Bolt (tier 0)

Cast with every Blightcaller wand. A homing bolt (a small curse skull with a soul flame trail) that deals 0.53 × Soul Spell Power and puts **Soulburn** on the target (0.12 per second for 4 s). It deals **+15 % damage per curse level** of the target, so +45 % on a target with 3 different curses. With the wand choice of the Weapon Skills tab (Hex Resonance) it is +25 % per curse level. The Soulburn a bolt puts on counts for the next bolt, not for the bolt that puts it on.

![Hex Bolt](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/05-fluchbolzen.png)

## Blight Burst (tier 1)

Cast with every Blightcaller grimoire. A ball of slime that bursts on impact: every enemy within 3 blocks takes up to 0.54 × Soul Spell Power (full in the center, less towards the edge) and gets **Soulburn** (0.15 per second for 4 s, the same on every target). With the grimoire choice of the Weapon Skills tab (Bursting Blight) the radius is 4.5 blocks and the damage 11 % higher.

![Blight Burst](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.2.0/04-faeulnisstoss.png)

## Soul Rot (tier 2)

The core curse: a short cast that puts **Soul Rot** on the target, 0.16 × Soul Spell Power per second for 10 s. No cooldown, so you can keep it on several targets. Improved Soul Rot in the skill tree adds 55 % damage.

![Soul Rot](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/spell-soul-rot.jpg)

## Enfeeble (tier 2)

A curse without damage: the target takes **10 % more damage from all sources** for 8 s (bosses 5 %), also from other players. It counts for the curse level. Only one Enfeeble is on a target, so several casters do not stack it. Cooldown 15 s.

## Gravebind (tier 3)

Ghostly chains burst from the ground around you: every enemy within 5 blocks takes 0.6 × Soul Spell Power (no knockback) and is bound by **Gravebind** for 6 s: it moves **60 % slower** (bosses 30 %), also in the air. Gravebind is a curse without damage and counts for the curse level. Good to slow a group down and to get out of a tight spot. Cooldown 15 s.

![Gravebind](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/06-grabesfessel.png)

## Drain Soul (tier 3)

A channel of 4 s with 8 pulses against one target within 16 blocks: 0.875 × Soul Spell Power per second, **+15 % per curse level**, and it heals you by 0.25 × Soul Spell Power per second (the heal gets no curse level bonus). While you channel, the target carries **Soul Rend**, a curse without damage that lasts 8 s after the last pulse, so Drain Soul adds to the curse level itself. Strands of soul smoke pull a see-through copy of the target's soul towards you (client option `torn_soul`). Cooldown 8 s, shorter if you stop early.

![Drain Soul](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/spell-drain-soul.jpg)

## Pestilence (tier 4)

A contagious curse: 0.4 × Soul Spell Power per second for 10 s. After 1 s, and then every 2 s, every carrier infects one enemy within 5 blocks (with a line of sight) that has no Pestilence yet. One cast reaches at most **4 carriers**, the first target included. The copies keep the remaining time and the damage of the cast and all end together with the first one. Places in the chain are not freed when a carrier dies. Monsters are picked first; players, tamed pets and the caster are never infected. Every jump sends a swarm of spores from the old carrier to the new one. Cooldown 8 s.

![Pestilence](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.2.0/07-seuche.png)

## Last Rites (tier 4)

Speaks the last rites over all enemies within 8 blocks around you. First it deals **4 × Soul Spell Power** to the enemy with the most of your curses (on a tie, the nearest one). Then it **detonates your own curses with damage** on every enemy in range: the damage they would deal in the next 4 s, times 1.5, at once. The detonated curses are gone. Curses of other players and curses without damage (Enfeeble, Gravebind, Soul Rend) stay. Both parts get **+15 % per curse level** of the target. It always counts the full 4 s, also when a curse has less time left, so it pays off to detonate shortly before your curses run out. Instant cast, cooldown 15 s. The curses sink into the targets and burst out with their signs, with a deep bell and a ritual circle of hex embers under the main target.

![Last Rites](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.2.0/08-letzte-riten.png)

## Other spells

| Spell | What it is |
|---|---|
| Blightspore Pestilence (`blightspore_pestilence`) | 4-piece bonus of the Blightspore Robe, see [[Equipment]] |
| Hexbinder Last Rites (`hexbinder_last_rites`) | 4-piece bonus of the Hexbinder Robe |
| Bone Spike (`bone_spike`) | Passive of Gravemother's Fingerbone |
| Grave Mould (`grave_mould`) | Passive of Gravemother's Herbarium |
| Grave Ember (`grave_ember`), Blight Surge (`blight_surge`), Wailing Scream (`wailing_scream`) | Relics, see [Jewelry and relics](Jewelry-and-Relics) |
| Skill tree nodes (`soul_migration`, `improved_soul_rot` …) and weapon nodes (`weapon_blight_root`, `weapon_blight_wand`, `weapon_blight_grimoire`) | See [Skill tree](Skill-Tree) |

Blightcaller has 42 spell files in total, all in `data/blightcaller/spell/`.
