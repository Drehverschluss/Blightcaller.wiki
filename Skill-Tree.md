# Skill tree

With [Skill Tree (RPG Series)](https://www.curseforge.com/minecraft/mc-mods/skill-tree) (it brings Pufferfish's Skills), the Blightcaller is a **class in the Class Skills tab**, next to the classes of the RPG Series, and Hex Bolt and Blight Burst get **three nodes in the Weapon Skills tab**. Without Skill Tree there are no skill nodes; everything else works.

![Blightcaller branch](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/0.1.0/13-skilltree.png)

## Class Skills tab

- When the Class Skills tab loads, Blightcaller adds its branch to the circle of classes. By default all branches are spread out evenly again (`class_tree_layout = "respace"`); only positions change, no ids.
- **Place:** with Skill Tree alone between Frost and Priest. With More RPG Classes – Skill Tree it joins its larger circle, between Water and Bard.
- **With Stormcaller:** both branches are added. With Skill Tree alone Stormcaller sits between Archer and Arcane and Blightcaller between Frost and Priest; with More RPG Classes Stormcaller sits between Frost and Air and Blightcaller between Water and Bard. They never push each other out.
- You take one class in the Class Skills tab, like with the others, and use the points of that tab.

![The Blightcaller branch in the Class Skills tab](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/skill-tree-class.png)

## The Blightcaller branch

**28 nodes** of 1 point each. A full path takes **13 points**: the root, 3 boosts, 3 passives, 3 spell upgrades and 3 modifiers.

- **Root and boosts:** Path of Blight and 3 × Blight Attunement, each **+1 % Soul Spell Power**. The boosts lead from tier to tier.
- **Two sides:** side A makes your curses **wider** (groups, curses that spread), side B makes them **deeper** (single targets, bosses). On every tier you pick one side for the passive and one for the spell upgrade, and you can mix the sides from tier to tier.
- The grimoire fits side A, the wand fits side B, but every weapon works with every side.

### Passives

| Tier | Side A | Side B |
|---|---|---|
| 1 | **Soul Migration:** when an enemy with your curses dies, they move on with their remaining time to the nearest enemy within 6 blocks, each curse at most 3 times (see [Curses](Curses#soul-migration)) | **Deepening Rot:** your curses with damage tick 5 % harder with every tick on the same target, up to +50 % from the 10th tick on. Refreshing keeps the count, a curse that runs out starts again |
| 2 | **Blightbloom:** when an enemy with at least one of your curses dies, it bursts and puts Soulburn on every enemy within 3 blocks (0.1 × Soul Spell Power per second for 4 s). Enemies that die of it burst as well | **Vengeful Hex:** when an enemy hits you, it is enfeebled for 4 s (Curse Duration adds to that). Cooldown 8 s. The Enfeeble upgrades do not apply |
| 3 | **Infectious Curses:** each cast of a curse spell has a 20 % chance to put its curse on one more enemy within 5 blocks of the target, with the same power and duration | **Coup de Grace:** enemies below 30 % health take 20 % more damage from your curses (ticks and Last Rites), bosses too |

![Blightbloom in a horde](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/blightbloom.jpg)

![Soul Migration in the tree](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/skill-tree-soul-migration.png)

### Spell upgrades

Each tier has a fixed upgrade for one book spell per side, and after it a choice of two modifiers.

| Tier | Side | Upgrade | Modifier 1 | Modifier 2 |
|---|---|---|---|---|
| 2 | A | **Improved Soul Rot:** +55 % damage | **Spreading Rot:** Soul Rot also takes hold of the nearest other enemy within 4 blocks of the target | **Tenacious Rot:** Soul Rot lasts 4 s longer |
| 2 | B | **Improved Enfeeble:** lasts 3 s longer | **Deep Frailty:** Enfeeble +20 % damage taken instead of +10 % (bosses 10 %) | **Enervation:** while your Enfeeble lasts, the target deals 10 % less damage (bosses 5 %) |
| 3 | A | **Improved Gravebind:** radius 6 instead of 5 | **Enduring Chains:** Gravebind lasts 2 s longer | **Soulfire Chains:** Gravebind also puts Soulburn on every bound enemy (0.15 × Soul Spell Power per second for 4 s) |
| 3 | B | **Improved Drain Soul:** +35 % damage | **Deep Drain:** Drain Soul heals 50 % more | **Lingering Rend:** every pulse of Drain Soul extends your curses on the target by 0.5 s, up to the duration they had when they were put on (not Pestilence) |
| 4 | A | **Improved Pestilence:** 6 carriers per cast instead of 4, +25 % damage | **Rapid Contagion:** spreads every 1.5 s instead of every 2 s | **Wide Contagion:** reaches new carriers 2 blocks further away (7 instead of 5) |
| 4 | B | **Improved Last Rites:** +25 % per curse level instead of +15 % | **Swift Rites:** cooldown 3 s shorter | **Soul Echo:** Last Rites put a fresh Soulburn on every enemy whose curses they detonated (0.13 × Soul Spell Power per second for 4 s) |

- The upgrades and modifiers change the book spells, so you see their values in the spell tooltips. Seconds from the tree count before Curse Duration.
- Deepening Rot and Coup de Grace multiply each other; Last Rites detonate with the current Deepening Rot bonus.
- Blightbloom can run through a whole horde; it is spread over the server ticks (`[blightbloom] max_per_tick`), no bloom is lost.

## Weapon Skills tab

Like the staves of the other schools, Hex Bolt and Blight Burst get a group of three nodes in the Weapon Skills tab, with the points of that tab. The nodes belong to the spells, not to an item, so they work with every wand or grimoire.

| Node | Effect |
|---|---|
| **Blight Specialisation** (fixed) | Hex Bolt and Blight Burst deal 5 % more damage |
| **Hex Resonance** (choice, wand) | Hex Bolt deals +25 % per curse level instead of +15 % (at curse level 3: +75 % instead of +45 %) |
| **Bursting Blight** (choice, grimoire) | Blight Burst hits enemies within 4.5 blocks instead of 3 and deals 11 % more damage |

- The group sits near the Arcane, Fire and Frost groups; with Stormcaller next to its Lightning Bolt group.
- Switch: `weapon_skills` in `[skill_tree]` of `blightcaller-server.toml`. With More RPG Classes – Skill Tree only with `mode = "class_tree"`.

![Weapon Skills tab](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/skill-tree-weapon.png)

## Modes

Option `mode` in `[skill_tree]` of `blightcaller-server.toml`:

| Mode | Where the branch goes |
|---|---|
| `class_tree` (default) | Into the Class Skills tab, also with More RPG Classes – Skill Tree (into its circle) |
| `auto` | Like `class_tree`, but with More RPG Classes – Skill Tree into a separate Blightcaller tab |
| `own_tab` | Always into a separate **Blightcaller** tab with the same 28 nodes and its own graveyard background |

`class_tree_layout`: `respace` (default) spreads all branches evenly; `gap` leaves the other branches where they are and puts the Blightcaller branch further out between two of them.

### Lock against other classes

In the separate tab, Blightcaller counts as a class of its own:

- A player who has a class (a root) in one of the tabs in `class_lock_tabs` **cannot take the Blightcaller root**, and a player on the Blightcaller path cannot take a root in those tabs. The locked root is shown gray, with a note in its tooltip and a toast. By default these tabs are the Class Skills tab, the Stormcaller tab and the Blightcaller tab.
- Players who already have both keep them. Leftover Blightcaller nodes in the Class Skills tab do not count as another class.
- Switch it off with `class_lock = false`. In the Class Skills tab itself the lock is not needed, there you can only take one class anyway.

## Switching between the tabs

Pufferfish's Skills keeps nodes of tabs that are not loaded. So when the branch moves, Blightcaller cleans up after every login and `/reload`, with a chat message:

| What happened | What Blightcaller does |
|---|---|
| The branch is now in the Class Skills tab | Nodes in the separate tab are reset; their points can be spent again. Its experience stays saved |
| The branch is in the separate tab on purpose (`mode` changed, or More RPG Classes added with `mode = "auto"`) | Blightcaller nodes in the Class Skills tab are reset. The experience of the separate tab is raised once to that of the Class Skills tab (it never adds up) |
| The weapon nodes are off on purpose (`weapon_skills = false`, More RPG Classes without `class_tree`) | Our nodes in the Weapon Skills tab are reset |

- Points are never lost: reset nodes give their points back.
- A change of `mode`, `class_tree_layout` or `weapon_skills` applies after `/reload` or a restart.

## If something goes wrong

Blightcaller checks the changed tab with the parser of Pufferfish's Skills before it is used. If something does not fit (another pack uses one of the ids, broken data, no room in the circle), the original tab loads unchanged and the log says why: for the Class Skills tab the separate Blightcaller tab is used instead, the Weapon Skills tab loads without the weapon nodes. Nodes you took stay saved and come back once the problem is fixed. If you take another class in the Class Skills tab in the meantime, your Blightcaller nodes there are reset after the fix, with a chat message.

## Without Skill Tree

The skill nodes do not exist, but the class plays fully with its book spells. For packs without Skill Tree, `[soul_migration] always_on = true` in `blightcaller-server.toml` gives every Blightcaller the Soul Migration of side A.

## For pack makers

- **Place of the class branch:** `data/blightcaller/blightcaller_skill_tree/class_branch.json`: the place in each circle (`after` / `before` a root), the room between branches (`min_node_distance`, `min_line_distance`), how far the branches may move out, and the places of the nodes for the circle of Skill Tree and the one of More RPG Classes. Titles, texts, icons and rewards come from the separate tab (`definitions.json`).
- **Weapon nodes:** `data/blightcaller/blightcaller_skill_tree/weapon_branch.json`: their definitions, links and the rule for their place.
- **Values of the nodes:** the spell files in `data/blightcaller/spell/` (for example `improved_soul_rot.json`, `weapon_blight_wand.json`), see [Changing spell values](Changing-Spell-Values).
- Both layout files and the separate tab (`data/blightcaller/puffish_skills/categories/blightcaller/`) are in the built-in datapack `resourcepacks/skill_tree`, which only loads with Skill Tree. Replace them with a datapack or KubeJS; they are read on every load and `/reload`.
- With Stormcaller in the same tab, Blightcaller hooks in one step earlier and keeps the form Stormcaller picks, so both branches appear.
