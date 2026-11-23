# Jewelry and relics

![Jewelry and relics](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/12-schmuck-relikte.png)

- These items **only exist with [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios)**. Without it they are not registered, and everything else works as usual.
- Rings go into the `ring` slot, amulets into `necklace`, relics into the trinket slot of Spell Engine (`spell_trinket`). Blightcaller adds the `ring` and `necklace` slots to players.
- They have **no recipes**; they drop as loot (see [below](#where-to-find-them)).
- Jewelry (RPG Series) is not needed. Its Tanzanite jewelry also gives soul power and works next to these items.

## Rings and amulets

Two unique pairs, one for each side of the class. Ring and amulet of a pair have the same values.

| Item | Slot | Soul Spell Power | Curse Duration | Third value |
|---|---|---|---|---|
| Rotheart Signet | ring | +12 % | +3 % | +6 % Spell Critical Chance, +10 % Spell Critical Damage |
| Rotheart Amulet | necklace | +12 % | +3 % | +6 % Spell Critical Chance, +10 % Spell Critical Damage |
| Witchbone Band | ring | +12 % | +3 % | +5 % Spell Haste |
| Witchbone Pendant | necklace | +12 % | +3 % | +5 % Spell Haste |

- **Rotheart** helps side A: a critical curse ticks critical until it ends, and Pestilence passes it on to its carriers.
- **Witchbone** helps side B: shorter casts and a faster Drain Soul.
- They are rare and do not burn. All values are in `config/blightcaller/trinkets.json` (see [[Configuration]]).

![Rotheart Signet](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/tooltip-rotheart-signet.png)

## Relics

| Relic | Tier | Trigger | Effect | Cooldown |
|---|---|---|---|---|
| Grave Candle | 1 | 5 % chance on every hit of an active soul spell on an enemy | **Grave Ember** for 6 s: +15 % Soul Spell Power and +5 % Curse Duration (only curses put on during that time last longer) | 45 s |
| Blight Orb | 2 | Use (it is in your spell bar while worn) | **Blight Surge** for 10 s: +20 % Soul Spell Power | 60 s |
| Wailing Skull | 3 | 10 % chance on every hit of a curse spell on an enemy | **Wailing Scream:** every enemy within 5 blocks is enfeebled for 4 s (+10 % damage taken, bosses +5 %) and deals 10 % less damage for 4 s (bosses 5 %) | 20 s |

- Only the direct hits of active spells trigger the Grave Candle and the Wailing Skull: each target of an area hit and each pulse of Drain Soul rolls once. Curse ticks, passives and the Enfeeble of the skull itself do not trigger them. The Wailing Skull counts the seven curse spells in `#blightcaller:curse_spells` (all spells except Last Rites).
- The Enfeeble of the Wailing Skull counts for the curse level. Curse Duration does not extend it or its strength sap, and the skill tree nodes of Enfeeble do not apply to it. The strength sap does not count for the curse level and does not stack with Enervation (the stronger one counts).
- The Wailing Scream hits animals as well (like Gravebind and every area spell of the RPG Series), but not villagers, golems, your own pets or players.
- All relics cost nothing, also with RunelessRPG. A relic can't be taken off while it is cooling down (like the relics of Relics (RPG Series)).
- Values of the effects are in `config/blightcaller/trinkets.json`; chance, duration, range and cooldown are in the spell files `grave_ember.json`, `blight_surge.json` and `wailing_scream.json` (see [Changing spell values](Changing-Spell-Values)).

![Wailing Skull](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/tooltip-wailing-skull.png)

## Where to find them

| Item | Loot tag |
|---|---|
| Rotheart Signet, Rotheart Amulet, Witchbone Band, Witchbone Pendant | `#rpg_series:loot_tier/tier_4_accessories` |
| Grave Candle | `#rpg_series:loot_tier/tier_1_relics` |
| Blight Orb | `#rpg_series:loot_tier/tier_2_relics` |
| Wailing Skull | `#rpg_series:loot_tier/tier_3_relics` |

With the default loot config of the RPG Series, for example: the Grave Candle in desert and jungle temples, pillager outposts, woodland mansions and the common trial chamber rewards, and from evokers; the Blight Orb in bastion treasure, the rare trial chamber rewards and from the Warden; the Wailing Skull in the unique trial chamber rewards and from the Ender Dragon and the Wither; the rings and amulets in end city treasure, the unique trial chamber rewards and from the Warden. See [Loot, trades and advancements](Loot-Trades-and-Advancements).
