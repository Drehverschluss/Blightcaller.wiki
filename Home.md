![Blightcaller](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/00-banner.png)

# Blightcaller (RPG Series Plus)

Blightcaller is a **curse class of the soul school** for Spell Engine and the RPG Series: curses that eat away at enemies over time, weaken them and move on from enemy to enemy when they die. Its second attribute is **Curse Duration**: the longer your curses last, the more damage each one deals. It brings its own robes from tier 1 to 4, wands, grimoires, a spell book, jewelry, relics and a skill tree branch. Minecraft 1.21.1, NeoForge.

> **Version 0.2.0** is the first full release and gives the class its own look and sound: a sign for every curse, short moments, own sounds and quiet effects on the tier 4 robes. No values have changed since 0.1.0. Bug reports and feedback are welcome on the [issue tracker](https://github.com/Drehverschluss/Blightcaller/issues).

> Blightcaller is a standalone class mod for Spell Engine and the RPG Series by Daedelus. It is not an addon for Wizards and does not need it. It is not made by or affiliated with the original author.

## At a glance

- **8 soul spells**: Hex Bolt (wand), Blight Burst (grimoire) and six spells in the **Tome of Blight**. See [[Spells]].
- **Curses**: damage over time that ticks every second, also on undead and on bosses that refuse effects. The number of different curses on a target is its **curse level** (up to 3), and several spells deal more damage per curse level. See [[Curses]].
- **Curse Duration**: a new attribute that makes your curses last longer (up to +60 % by default).
- **Equipment**: the Blightcaller Robe (tier 1), Blight Robe (tier 2), Netherite Blight Robe (tier 3) and two tier 4 sets with set bonuses (Blightspore and Hexbinder), wands and grimoires of every tier, the Dragonbone weapons (with BetterEnd: New Dawn) and two unique weapons of the Gravemother. See [[Equipment]].
- **Jewelry and relics** (with Curios API): two unique ring and amulet pairs and three relics. See [Jewelry and relics](Jewelry-and-Relics).
- **Skill tree** (with Skill Tree (RPG Series)): a Blightcaller branch with 28 nodes in the Class Skills tab and three nodes in the Weapon Skills tab. See [Skill tree](Skill-Tree).
- **Looks and sound**: every curse has its own sign on the mob, Last Rites, curse level 3 and Pestilence have short moments, every spell has its own sounds. See [Visuals and sounds](Visuals-and-Sounds).
- **Loot, trades, advancements**: Blightcaller items drop through the RPG Series loot tiers, the Wizard Merchant sells Blightcaller offers (with Wizards), and a chain of advancements follows your path. See [Loot, trades and advancements](Loot-Trades-and-Advancements).

## Quick start

1. Install NeoForge for Minecraft 1.21.1 and the required mods below.
2. Put the Blightcaller jar into the `mods` folder of the **server and every client**.
3. Craft a Blightcaller Wand or a Blightcaller Grimoire and start cursing. See [Getting started](Getting-Started).

### Required

| Mod | Version |
|---|---|
| [Spell Engine](https://www.curseforge.com/minecraft/mc-mods/spell-engine) | 1.10.9 or newer |
| [Spell Power Attributes](https://www.curseforge.com/minecraft/mc-mods/spell-power) | 1.6.0 or newer (needed by Spell Engine anyway) |
| [Runes](https://www.curseforge.com/minecraft/mc-mods/rune-crafting) | 1.3.2 or newer |
| [Armor Model API](https://www.curseforge.com/minecraft/mc-mods/armor-model-api) | 1.1.0 or newer |

Without RunelessRPG every Blightcaller spell costs a Soul Rune; without Runes the spells could not be cast at all.

### Recommended

| Mod | What it adds |
|---|---|
| [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg) | Cast with mana instead of Soul Runes, see [Spells](Spells#costs) |
| [Better Combat](https://www.curseforge.com/minecraft/mc-mods/better-combat-by-daedelus) | Proper one-handed attacks with the wands |

### Optional

| Mod | What it adds | Without it |
|---|---|---|
| [Skill Tree (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/skill-tree) | The Blightcaller branch in the Class Skills tab and three nodes in the Weapon Skills tab | No skill nodes; Soul Migration can still be turned on in the config |
| [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios) | Rings, amulets and relics | The jewelry and relic items do not exist |
| [Jade](https://www.curseforge.com/minecraft/mc-mods/jade) | Curse level and every curse with its remaining time in the Jade tooltip | The curse icons above the head show the curses |
| [Health Bars](https://www.curseforge.com/minecraft/mc-mods/health-bars) | A row of curses with their seconds at the Health Bars box | – |
| [BetterEnd: New Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-neoforge) | The Dragonbone Blight Wand and Grimoire (tier 4) | They do not exist (unless a pack turns them on) |
| [Wizards (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/wizards) | Blightcaller offers at the Wizard Merchant | No merchant offers |

![Battle](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.2.0/01-kampfbild.png)

## Pages

| Page | Content |
|---|---|
| [Getting started](Getting-Started) | Tier 1 gear, first recipes, Soul Runes, Tome of Blight, recipe book |
| [[Spells]] | All 8 spells with their values and costs |
| [[Curses]] | Ticks, curse level, Curse Duration, bosses, Soul Migration, how you see curses |
| [Visuals and sounds](Visuals-and-Sounds) | The sign of every curse, the moments, the sounds, cast particles and robe effects |
| [[Equipment]] | Robes, set bonuses, weapons, smithing |
| [Jewelry and relics](Jewelry-and-Relics) | Rings, amulets and relics (Curios API) |
| [Skill tree](Skill-Tree) | The Blightcaller branch and the weapon nodes (Skill Tree) |
| [Loot, trades and advancements](Loot-Trades-and-Advancements) | Loot tiers and tags, Wizard Merchant, advancements |
| [[Configuration]] | Where every value is, all config files and options |
| [Changing spell values](Changing-Spell-Values) | Spell values with a datapack, markers, tooltips |
| [Particles and sounds](Particles-and-Sounds) | Blightcaller's own particles in spell files and with `/particle`, its sounds and `sound_layers.json` |
| [[Compatibility]] | Tested versions, other mods, shaders, servers |
| [[FAQ]] | Common questions |
| [[Credits]] | Dependencies and license |
