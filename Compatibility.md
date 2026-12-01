# Compatibility

## Required

| Mod | Version | Note |
|---|---|---|
| NeoForge | 21.1.265 or newer | Minecraft 1.21.1 |
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) | 1.10.9 or newer | Spells, spell book, binding, loot of spell scrolls; brings Cloth Config and playerAnimator |
| [Spell Power Attributes](https://www.curseforge.com/minecraft/mc-mods/spell-power) | 1.6.0 or newer | The soul school (`spell_power:soul`), its attribute and damage type |
| [Runes](https://www.curseforge.com/minecraft/mc-mods/rune-crafting) | 1.3.2 or newer | The Soul Rune, the spell cost without RunelessRPG. Without Runes the spells could not be cast |
| [Armor Model API](https://www.curseforge.com/minecraft/mc-mods/armor-model-api) | 1.1.0 or newer | Models of the robes |

The versions are the ones I tested with; they are the lower limits in the mod file.

**Client and server need the same Blightcaller version.** Install it on the server and on every client.

## Optional

| Mod | Tested version | What it adds |
|---|---|---|
| [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) | 0.4.1 (0.3.0 for 0.1.0) | Mana instead of Soul Runes (recommended), see [Spells](Spells#costs) |
| [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus) | 2.4.0 | One-handed attacks with the wands (recommended) |
| [Skill Tree (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/skill-tree) with Pufferfish's Skills | 1.6.1, 0.19.2 | The Blightcaller branch in the Class Skills tab and the weapon nodes, see [Skill tree](Skill-Tree). Skill Tree itself also needs Ranged Weapon API |
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) | 9.5.1 | Rings, amulets and relics, see [Jewelry and relics](Jewelry-and-Relics) |
| [Jade](https://www.curseforge.com/minecraft/mc-mods/jade) | 15.10.6 | Curse level and every curse with its remaining time in the Jade tooltip |
| [Health Bars](https://www.curseforge.com/minecraft/mc-mods/health-bars) | 21.1.1 | A row of curses with their seconds at its health bar box (client only) |
| [BetterEnd: New Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-neoforge) | 21.0.39 | The Dragonbone Blight Wand and Grimoire and their recipes |
| [Wizards (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/wizards) | 3.1.3 | Blightcaller offers at the Wizard Merchant. Blightcaller is no Wizards addon and runs without it |
| [Stormcaller (RPG Series Plus)](https://www.curseforge.com/minecraft/mc-mods/stormcaller-rpg-series-plus) | 0.4.1 | Both branches in the Class Skills tab and both weapon groups, side by side |
| [Sodium](https://www.curseforge.com/minecraft/mc-mods/sodium) and [Iris Shaders](https://www.curseforge.com/minecraft/mc-mods/irisshaders) | 0.8.13, 1.8.14 | Client only. All particles, signs, moments, robe effects and cast particles work with them |

Mods that are not installed are simply skipped: tag entries are optional, the jewelry only exists with Curios, the skill nodes only load with Skill Tree, the Dragonbone weapons only with BetterEnd: New Dawn and the merchant offers only with Wizards.

## Other mods

- **More RPG Classes – Skill Tree** (tested 1.3.1): by default Blightcaller joins its class circle and its Weapon Skills tab. With `mode = "auto"` or `"own_tab"` Blightcaller keeps its separate tab, locked against the class tabs. See [Skill tree](Skill-Tree).
- **Accessories** with its Curios compatibility layer: the jewelry and relics are Curios items, so they should work through the layer as well. I have not tested that yet.
- **Jewelry (RPG Series), Relics (RPG Series)**: Blightcaller's rings and relics fill the soul gaps next to theirs. Neither is needed.
- **Other Spell Engine classes:** Soul Spell Power from other mods strengthens the Blightcaller spells too, and the Blightcaller gear strengthens soul spells of other mods (for example Wither Pulse of Forcemaster).
- **Mods that react to soul damage:** curse ticks have their own damage type `blightcaller:curse` (in `#spell_power:all`), so effects of other mods that only look for the exact type `spell_power:soul` do not see them. That is on purpose: ticks should trigger nothing.
- **Bosses of other mods** that refuse effects are cursed anyway (see [Curses](Curses#bosses)). Bosses in `#c:bosses` or `#spell_engine:bosses` take half from weakening curses.
- **Spell Engine** rules decide who is an enemy for area spells, Pestilence and Soul Migration (`player_relations` in `config/spell_engine/server.json5`): animals are hit with the default `player_relation_to_passives`, villagers, golems, allies and pets are not.

## Shaders

All effects (the signs of the curses, the moments, the cast particles at the weapon, the slime ball of Blight Burst, the skull of Hex Bolt, the chains of Gravebind, the strands of Drain Soul, the glowing parts of the robes and the brow eye of the Hexbinder Robe) are made to look right with shader packs. Tested on Sodium and Iris with **Complementary Unbound** and **Euphoria Patches**; other shader packs are not tested. With a shader, glowing parts bloom more, and very quiet effects (the Blightspore spores, the faint haze of Grave Mould) are hard to see at night. Please report problems with a screenshot on the [issue tracker](https://github.com/Drehverschluss/Blightcaller/issues).

## Multiplayer and servers

- Tested on a dedicated server with two players: curses, curse icons, signs, chains, strands, cast particles and the robe effects are visible to everyone, two Blightcallers on one target tick separately. The moments and their sounds are drawn and played by every client itself; Last Rites and the Pestilence jump each add one small packet.
- The server sends its `blightcaller-server.toml` and the spell files to the clients. The JSON configs in `config/blightcaller/` are not sent; keep them equal on server and clients (see [[Configuration]]).
- Curses keep ticking when the caster logs out (without kill credit) and are saved with the world.
- Health Bars is client only; the other optional mods belong on server and client.
