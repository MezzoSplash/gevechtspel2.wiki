# Adding Weapons (for artists)

To put a weapon's model, muzzle flash, animations and sounds in the game, you drop files in the
right folder. The game finds them by name, so no code has to change.

The full guide (in Dutch) is [`docs/art/wapens.md`](https://github.com/MezzoSplash/gevechtspel2/blob/main/docs/art/wapens.md).
For colours, materials and shapes, follow the [art guide](https://github.com/MezzoSplash/gevechtspel2/blob/main/docs/art/index.html).

---

## 1. The folder

Every weapon gets one folder, named after the weapon's **id**:

```
assets/weapons/<id>/
├── <id>.tscn        the scene (or just <id>.glb if all you have is a model)
├── fire.ogg         a shot (variations are fine: fire_1.ogg, fire_2.ogg, ...)
├── reload.ogg       reload
├── draw.ogg         pulling the weapon out
├── dry.ogg          trigger on an empty mag
└── ...              textures, meshes, VFX scenes: keep them here too
```

| id | weapon |
|---|---|
| `rifle` | rifle |
| `pistol` | pistol |
| `shotgun` | shotgun |
| `sniper` | sniper |
| `smg` | SMG (already in a folder, a good example) |
| `revolver` | revolver |
| `lmg` | LMG |
| `slug` | slug shotgun |
| `knife` | throwing knife, also the Shank class's knife |

- **Starting point:** copy `assets/weapons/_template/`.
- **Underscore folders:** a folder whose name starts with `_` is not a weapon.
- **Weapons without a folder** keep using their old file, so weapons can move over one at a time.
- **A new weapon** (an id that does not exist yet) needs gameplay work: damage, fire rate and
  classes. Ask the developers for the id. After that it works the same way.

---

## 2. The model

- GLB, **Y up**, in **metres**.
- The barrel runs along **+X** and the muzzle points to **+X**. The origin is at the grip.
- Keep real proportions. **The code handles the scale and the position on screen.**

---

## 3. The scene (`<id>.tscn`)

Build the scene however you like. The code only looks for these **names**:

```
revolver                (Node3D, root)
├── revolver            your model
├── Muzzle              Marker3D at the end of the barrel           ← required
│   ├── sparks          GPUParticles3D / CPUParticles3D             ┐
│   ├── flash_planes    MeshInstance3D / Sprite3D                   ├ = the muzzle flash
│   └── light           OmniLight3D                                 ┘
├── Sight               Marker3D on top of the front sight          ← optional
└── AnimationPlayer     clips: fire, reload, draw                   ← optional
```

| node | what it does |
|---|---|
| **Muzzle** | Tracers start here. **Everything under it is the muzzle flash.** Particles restart on every shot (looping or one-shot, either works). Meshes, sprites and lights switch on briefly per shot. A light of your own replaces the default flash light. The flash does not count towards the weapon's size. |
| **Sight** | When aiming, this point lines up under the eye. |
| **AnimationPlayer** | `fire` plays on every shot. `reload` is stretched to the reload time and replaces the code's own reload motion. `draw` plays when the weapon is pulled out. |

Clip names may sit in a library (`weapons/fire`) or end in `_fire`, `_reload` or `_draw`. `RESET`
is fine. Clips never loop.

---

## 4. Sounds

| file name starts with | plays on |
|---|---|
| `fire` or `shot` | every shot (with several, a random one per shot) |
| `reload` | reload |
| `draw` or `equip` | pulling the weapon out |
| `dry` or `empty` | pulling the trigger on an empty mag |

- **Formats:** `.ogg` is preferred, `.wav` and `.mp3` also work.
- **Shots:** in **mono**, with a peak around **−1 dBFS** and a short tail.
- **No sound of its own:** the weapon keeps its current sound.

---

## 5. Testing

**Weapon lab:** open `tools/weapon_lab.tscn` in Godot and press **F6**. You get an empty map with
every weapon in hand. You can't die and the clock stands still.

| key | action |
|---|---|
| 1–9, Q | pick a weapon |
| left mouse | shoot |
| R | reload |
| F | throw the knife |
| **L** | reread the files after you saved a change |

On the right of the screen you see, per weapon, whether it comes from a folder or from an old file.
Anything that is wrong shows up under ⚠.

**Check:** this runs on every push. To run it locally:

```
godot --headless --path . res://tools/check_weapon_kits.tscn
```

It checks every folder:
- the folder belongs to a weapon id;
- the model lies along +X;
- Muzzle sits at the end of the barrel;
- the clip and sound names are known.

---

## 6. What the code does for you

- scale and position on screen;
- recoil and weapon sway;
- tracers, impacts and shell casings;
- the floating hands;
- the killcam (it uses the same scene, flash and sounds).

Want a different position or length on screen, or something done with other clips (like `idle`)?
Ask the developers.

## 7. Getting it in

Through a pull request: see [Making a Pull Request](Making-a-Pull-Request).

## 8. Credits

Say in your PR or message what is whose and under which licence. It goes into `CREDITS.md` and
`ASSETS.md`.
