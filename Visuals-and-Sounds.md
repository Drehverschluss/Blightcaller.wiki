# Visuals and sounds

Since version 0.2.0 the Blightcaller has its own look and sound. You can tell every curse on a mob by its sign, the big moments of the class have short effects of their own, and every spell sounds like itself. Nothing on this page changes a value; it is all about seeing and hearing what your curses do.

## One sign per curse

Every curse has exactly one sign on the mob, so you can read three or four curses at once even without the icons above the head.

![One sign per curse](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/signs-per-curse.jpg)

| Curse | Sign on the mob |
|---|---|
| Soulburn | Turquoise sculk souls rise just outside the body, up to just below the icons |
| Soul Rot | Green rot drips and rot smoke at the trunk; landing drips leave short rot stains on the ground |
| Enfeeble | Violet runes flicker in a circle around the head |
| Gravebind | Ghostly chains hold the target |
| Soul Rend | Pale, almost white shreds of soul tear loose and flutter away to the side |
| Pestilence | Matte yellow green spores around the legs |

- The signs are drawn by your own client for every cursed mob within 32 blocks, also on bosses, no matter whose curse it is. Each sign has its own height and movement, so they do not blend into each other.
- In a pack every mob shows a little less of its sign (Soulburn at most half as much), so a big fight does not drown in particles.
- **Deepening Rot** (skill tree, side B) makes the sign of your curses with damage denser: at the full bonus it comes up to twice as often. You see a curse ripen.
- A hit can show more than the sign (for example the splash of Soul Rot or the runes and haze of Enfeeble); afterwards only the sign stays.

## Moments

| Moment | What happens | Sound |
|---|---|---|
| **Last Rites** | The curse icons sink into every target and hex embers fall inwards. A moment later the burst: violet skulls, hex embers, soul flames and the signs of the detonated curses shoot out of each target, and a ritual circle of hex embers flares up under the main target | A drawing-in sound when you cast, a deep bell with the burst |
| **Curse level 3** | When a target reaches curse level 3, a ring of hex embers closes above its curse icons. Once per target, again only after its curse level dropped | A dark crystal chime, only for players with an own curse on the target, at most once per second |
| **Enfeeble** | A circle of runes lies flat on the ground under the target and breaks outwards, and a see-through copy of the target sags | A low sound as the copy sags |
| **Pestilence** | When the plague jumps, a swarm of spores flies from the old carrier to the new one | A quiet rustle with the jump |
| **Blight Burst** | A flat green ring marks the area of the burst on the ground | – |
| **Soul Rot** | Rot stains where its drips land | – |
| **Death** | A cursed enemy sheds the signs of its curses while it falls, before the usual cloud of death (Gravebind has no sign here, its chains crumble on their own) | Very quiet, only if it wore one of your curses |

![Last Rites burst](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/last-rites-burst.jpg)

![A ring of hex embers at curse level 3](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/curse-level-3.jpg)

![The spore swarm of Pestilence](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/pestilence-swarm.jpg)

- Moments are drawn for mobs within 32 blocks. Many deaths or spore swarms at the same time are thinned out, so a big fight stays readable.
- The client option `moments.death_rot` turns the death moment and its sound off (see [[Configuration]]).

## Sounds

Every spell has its own sounds while it is cast and when it is released, built from several vanilla sounds played together and quieter than the sounds of 0.1.0. The hits keep their sound but have their own subtitles, so with subtitles on you read "Soul Rot takes hold" or "Hex Bolt strikes" instead of the name of a vanilla sound.

| Spell | Casting | Release |
|---|---|---|
| Hex Bolt, Blight Burst, Soul Rot, Enfeeble, Gravebind, Pestilence | own sound while you cast | own sound |
| Drain Soul | own start and channel sound | own sound |
| Last Rites | instant | drawing in, then the bell of the burst |

The sounds of the moments are in the table above. All of them are definitions in `sounds.json` that play vanilla sound files; Blightcaller brings no sound files of its own. Pack makers can change them, see [Particles and sounds](Particles-and-Sounds).

## Casting at the tip of your weapon

While you cast a Blightcaller spell, small particles rise from the tip of your wand or the upper corner of your grimoire, in the colour of the spell: violet hex embers for Hex Bolt, Enfeeble and Gravebind, rot drips and a little rot smoke for Soul Rot, slime drops for Blight Burst and spores for Pestilence. Now and then a small violet skull joins the violet spells. Drain Soul has its strands, Last Rites has no cast time.

![Casting at the tip of the wand](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/casting-wand-tip.jpg)

- Other players see the particles at your weapon, and you see theirs.
- In your own first person view there are only a third as many, smaller, never a skull and nothing near the middle of the screen.
- Client option `casting.weapon_particles`.

## Tier 4 robes

- **Hexbinder Robe:** the brow eye glows brighter while your curses lie on enemies within 24 blocks, more with every cursed enemy (one enemy gives a little more glow, ten almost the full glow). It fades in within about a second and out within two. Curses of other players do not count. Client option `robes.hexbinder_eye`.
- **Blightspore Robe:** now and then a few matte spores in the pale green of the robe fall from the spore clusters on the shoulders (the top) and from the hem (the bottom), sink slowly and sway. Each piece shows its own part, no full set needed. Client option `robes.blightspore_spores`.
- Both are never in your own first person view and are seen by every player. They have no sound and cost almost nothing.

![The brow eye of the Hexbinder Robe](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/hexbinder-eye.jpg)

![Spores of the Blightspore Robe](https://raw.githubusercontent.com/Drehverschluss/Blightcaller/main/docs/images/wiki/blightspore-spores.jpg)

## Particle setting and shaders

- All Blightcaller particles follow Minecraft's particle setting (All, Decreased, Minimal).
- Nothing of a curse sign or moment is drawn on your own body in first person.
- Tested with Sodium, Iris, **Complementary Unbound** and **Euphoria Patches**; other shader packs are not tested. With a shader, glowing parts bloom more and some quiet effects (the Blightspore spores, the faint haze of Grave Mould) are hard to see at night.
- Every player can turn the new effects off in `blightcaller-client.toml` or the mod's config screen, see [[Configuration]].
