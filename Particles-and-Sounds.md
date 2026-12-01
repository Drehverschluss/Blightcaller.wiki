# Particles and sounds

For pack makers: Blightcaller's own particles can be used in spell files (also of other mods) and with `/particle`, and all of its sounds can be changed with a resource pack. What the players see and hear is described on [Visuals and sounds](Visuals-and-Sounds).

## Own particles

| Id | What it looks like | Default colour |
|---|---|---|
| `blightcaller:rot_smoke` | Thick, uneven puffs of smoke with a dark rim | Rot green `#5FBF5A` |
| `blightcaller:rot_drip` | A thick drop that hangs, falls and splashes on the ground | Rot green `#5FBF5A`, glowing |
| `blightcaller:spore` | A matte, soft mote of pollen that drifts and slowly sinks, at most faintly glimmering | Yellow green `#C4D445` |
| `blightcaller:hex_ember` | A small flickering ember that burns down | Violet `#6F5BE8`, glowing |
| `blightcaller:rune` | One of several angular carved runes | The violet of its texture, glowing |
| `blightcaller:soul_shred` | A pale shred of soul that tears loose and flutters away to the side | The pale white of its texture, glowing |
| `blightcaller:rot_stain` | A flat stain on the ground that fades within 1.5 to 2 seconds | Dark rot green `#4E9A48` |
| `blightcaller:rot_ring` | A flat ring on the ground that spreads quickly and fades; its scale is the radius in blocks | Rot green `#5FBF5A`, glowing |
| `blightcaller:hex_skull` | A small bone-white skull with glowing violet eyes (not used by Blightcaller itself) | Violet tint `#6F5BE8` |
| `blightcaller:burning_skull` | A bone skull that catches a violet soul flame while it rises (not used by Blightcaller itself) | Violet `#6F5BE8` |

All of them follow Minecraft's particle setting. `blightcaller:grave_wave` is a special particle of Gravebind (an invisible particle that starts the wave of chains on the ground) and is not meant for other uses.

### In a spell file

The particles are Spell Engine particle types, so a spell file names them like Spell Engine's own particles, and the `appearance` reaches the particle: `color` (a number in the form `0xRRGGBBAA`, written as a decimal number in JSON), `scale`, `glow` and `motion`. This is the hit of Soul Rot as it is in `data/blightcaller/spell/soul_rot.json`:

```json
"particles": [
  {
    "id": "blightcaller:rot_drip",
    "appearance": { "color": 1606376191, "scale": 2.0, "motion": "BURST" },
    "batch": { "count": 20.0, "shape": "SPHERE", "anchor": "ENTITY", "vertical_origin": 0.9, "min_speed": 0.12, "max_speed": 0.26 }
  },
  {
    "id": "blightcaller:rot_smoke",
    "appearance": { "color": 1606376106, "motion": "BURST", "scale": 1.0 },
    "batch": { "count": 10.0, "shape": "SPHERE", "anchor": "ENTITY", "vertical_origin": 0.6, "min_speed": 0.1, "max_speed": 0.25 }
  }
]
```

`1606376191` is `0x5FBF5AFF`, the rot green fully opaque; `1606376106` is the same green at about two thirds opacity. Without `color` a particle keeps its own default colour. How to replace a spell file with a datapack is on [Changing spell values](Changing-Spell-Values).

### With `/particle`

Unlike Spell Engine's own particles, Blightcaller's particles also carry colour, scale and glow in the `/particle` command (and over the network), so commands, functions and server code can colour them as well. The colour is red, green, blue and alpha from 0 to 1:

```
/particle blightcaller:rot_smoke{color:[0.37,0.75,0.35,1.0],scale:1.5} ~ ~1 ~
/particle blightcaller:spore ~ ~1 ~ 0.5 0.5 0.5 0.02 30
/particle blightcaller:hex_ember{glow:true} ~ ~2 ~ 0.3 0.3 0.3 0.01 20
```

All three fields are optional.

## Sounds

Blightcaller has no sound files of its own. Every sound is a sound event in `assets/blightcaller/sounds.json` that plays vanilla sound files with its own volume and pitch. A sound event can only pick one file per play, so the bigger sounds are made of a **main event** plus **layer events** that play together; which layers belong to which main event is in `assets/blightcaller/sound_layers.json`.

| Sound events | What |
|---|---|
| `blightcaller:spell.<spell>.casting` | While a spell is cast (Hex Bolt, Blight Burst, Soul Rot, Enfeeble, Gravebind, Pestilence, Drain Soul) |
| `blightcaller:spell.<spell>.release` | When a spell is released (the same spells and Last Rites) |
| `blightcaller:spell.drain_soul.start` | Start of the Drain Soul channel |
| `blightcaller:spell.<spell>.impact` | The hits of the eight spells (vanilla sounds with own subtitles) |
| `blightcaller:moment.last_rites.burst` | The bell of the Last Rites burst |
| `blightcaller:moment.curse_level` | Curse level 3 (only played for players with an own curse on the target) |
| `blightcaller:moment.enfeeble.sag` | The sagging copy of Enfeeble |
| `blightcaller:moment.pestilence.jump` | The jump of Pestilence |
| `blightcaller:moment.death` | Death of an enemy with your curses |
| `blightcaller:item.armor.equip_robe`, `equip_blightspore`, `equip_hexbinder` | Equip sounds of the robes |
| `blightcaller:layer.…` | Layer events, only played through `sound_layers.json`, without subtitle |

### `sound_layers.json`

An example with a delayed second layer (in Blightcaller's own file both layers of the burst start together):

```json
{
  "blightcaller:moment.last_rites.burst": [
    { "sound": "blightcaller:layer.moment.last_rites.burst.1" },
    { "sound": "blightcaller:layer.moment.last_rites.burst.2", "delay": 2 }
  ]
}
```

- The key is a main event (any namespace), the list its layers. `sound` is a sound event, `delay` the number of ticks the layer starts later (0 to 200, default 0). A layer can also be written as a plain string, `"blightcaller:layer.…"`, without delay.
- Every namespace can have a `sound_layers.json` (for example `assets/mypack/sound_layers.json`), and its keys can be events of any mod, so packs can layer sounds of other mods as well.
- Whenever the client starts a main event, no matter who plays it (a spell file through Spell Engine, the server, `/playsound`, a moment on the client), it starts the layers with it at the same place, with the same volume and pitch. A `volume` or `pitch` in a spell file therefore acts on the whole sound.
- Layers of a moving or looping sound (the casting sound of Spell Engine follows the caster) follow it and stop with it.
- Only the main event has a subtitle; it stands for the whole sound.
- Nothing goes over the network: the layers are played by each client.

### With a resource pack

- To change a sound, put your own `assets/blightcaller/sounds.json` into a resource pack with `"replace": true` for the events you change, or point them to your own sound files.
- To change layers, put a `sound_layers.json` into the resource pack. For every event it names, its list replaces the layers of the lower packs; events it does not name keep Blightcaller's layers. An empty list (`[]`) plays the main event alone.
- Spell files can name any of the events above (for example in `release.sound` of a spell of another mod).
