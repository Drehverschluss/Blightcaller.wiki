# FAQ

**My spells cost Soul Runes. Where do I get them?**
Without RunelessRPG every Blightcaller spell costs one Soul Rune, like the Wizards spells cost theirs. Blightcaller adds the recipes the Runes mod is missing: Cobblestone (or another stone base) + Soul Sand or Soul Soil gives 2 runes, + Soul Lantern or Soul Campfire gives 4, more at the Rune Crafting Altar. With Wizards, the Wizard Merchant sells 8 runes for 2 Emeralds. Or install [RunelessRPG](https://www.curseforge.com/minecraft/mc-mods/runelessrpg): then the spells cost mana and no runes at all. See [Getting started](Getting-Started#soul-runes).

**Do I need Wizards?**
No. Blightcaller is a class of its own with its own tier 1 gear. With Wizards installed, its Wizard Merchant also sells Blightcaller items.

**My curse does nothing on a boss.**
The damage of curses works fully on bosses, also on those that refuse effects like the Wither or the Ender Dragon (they don't show the effect icon, but the curse ticks). Weakening curses work at half strength on bosses: Enfeeble +5 % instead of +10 %, Gravebind 30 % instead of 60 % slower. If a mob gets no curse at all, a pack may have put it into `#blightcaller:curse_immune`. See [Curses](Curses#bosses).

**I don't see the curse icons above the head.**
Check the client option `icons` (default: the mob you look at and every mob with one of your curses within 16 blocks). With Jade and without Health Bars, the priority `AUTO` lets Jade show the curses instead, and the mob in Jade's crosshair gets no icons; set `priority = "ICONS"` to keep them. Minecraft also hides them while the HUD is hidden (F1). See [Curses](Curses#how-you-see-curses) and [[Configuration]].

**Mobs flash red and make hurt sounds all the time.**
Every curse tick is a hit. Each player can turn the flash and the sound off for themself: client options `flash` and `hurt_sound` in `[curse_ticks]`, also in the mod's config screen. Real hits always flash and sound.

**I have no rings, amulets or relics.**
They only exist with [Curios API](https://www.curseforge.com/minecraft/mc-mods/curios). They have no recipes; they drop from loot of the RPG Series tiers (rings and amulets in tier 4 accessories, relics in tier 1 to 3 relics). See [Jewelry and relics](Jewelry-and-Relics).

**I can't pick a node on the other side of the skill tree.**
On every tier you choose one side: the passive of side A excludes the passive of side B, the spell upgrade of side A the one of side B, and each upgrade lets you choose one of its two modifiers. You can still mix the sides from tier to tier. If the Blightcaller **root** is locked, you are in the separate Blightcaller tab and already have another class (or the other way round); use a respec of Skill Tree, or turn off `class_lock`. See [Skill tree](Skill-Tree).

**Where are the Dragonbone weapons?**
The Dragonbone Blight Wand and Grimoire need [BetterEnd: New Dawn](https://www.curseforge.com/minecraft/mc-mods/betterend-neoforge), like the tier 4 staves of Wizards. Without BetterEnd: New Dawn they do not exist (not in the creative tab, not in JEI). With BetterEnd: New Dawn they are crafted from Dragon Bone Blocks, Aeternium Ingots and a Fermented Spider Eye, or found in tier 4 loot. A pack without BetterEnd: New Dawn can register them anyway with `ignore_items_required_mods` in `config/blightcaller/tweaks.json`. See [[Equipment]].

**Where are Gravemother's Fingerbone and Herbarium?**
Only in loot of tier 5 (with the default loot config: end city treasure, Ender Dragon, Wither, Warden). They have no recipe.

**Why does Hex Bolt not get its bonus on a fresh target?**
The bonus counts the curses on the target when the bolt hits. The Soulburn of a bolt counts for the next bolt, not for itself. Put on other curses first (Soul Rot or Enfeeble, Gravebind, Drain Soul) to start at a higher curse level.

**Why did my curse not last longer with more Curse Duration?**
Curse Duration counts when a curse is put on, up to +60 %. Curses that moved on (Soul Migration, Pestilence, Infectious Curses) keep their remaining time and are not extended again. The Grave Ember of the Grave Candle only extends curses put on while it is active.

**Does Blightcaller work without Skill Tree?**
Yes, the book spells, weapons, robes and curses work fully. Only the skill nodes are missing. Packs can give every Blightcaller Soul Migration with `[soul_migration] always_on = true`.

**I changed a spell file and nothing happened.**
Spells are only loaded when the world is joined or the server starts; `/reload` does not reload them. See [Changing spell values](Changing-Spell-Values).

**How do I turn off the effects of the robes?**
Each player can do it for themself in `blightcaller-client.toml` or in the mod's config screen (Mods → Blightcaller → Config → Tier 4 Robes): `robes.hexbinder_eye = false` keeps the brow eye of the Hexbinder Robe at its normal glow, `robes.blightspore_spores = false` stops the spores of the Blightspore Robe. Neither is ever drawn in your own first person view. See [[Configuration]].

**Why does my friend not hear the sound at curse level 3?**
The dark chime at curse level 3 is only for players who have one of their own curses on that target, at most once per second. A friend whose curses are not on it sees the ring of hex embers but hears nothing, so a group fight does not ring all the time. The very quiet sound when a cursed enemy dies follows the same rule. See [Visuals and sounds](Visuals-and-Sounds).

**Which curse is on that mob?**
Every curse has its own sign: sculk souls for Soulburn, drips and rot smoke for Soul Rot, runes around the head for Enfeeble, chains for Gravebind, pale shreds for Soul Rend, spores at the legs for Pestilence. See [Curses](Curses#sign-per-curse).

**There are too many particles in big fights.**
All Blightcaller particles follow Minecraft's particle setting (Decreased or Minimal), and the signs get thinner on packs anyway. Each player can also turn off the cast particles (`casting.weapon_particles`), the death moment (`moments.death_rot`) and the curse tick flash (`flash`). See [[Configuration]].

**Can I change the sounds or use the particles in my pack?**
Yes. The particles can be used in spell files and with `/particle`, the sounds can be changed with a resource pack (`sounds.json`, `sound_layers.json`). See [Particles and sounds](Particles-and-Sounds).

**How do I report a bug or give feedback?**
On the [issue tracker](https://github.com/Drehverschluss/Blightcaller/issues). Please add the Blightcaller version, your mod list or modpack, what you did and what happened, and for crashes or errors the `latest.log` (or the crash report). For balance feedback, tell me which spells, gear and skill tree nodes you used and against what. Screenshots help, especially for problems with shaders.
