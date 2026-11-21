# Weapons & Loadouts

Eight guns, all hitscan, plus the Shank's knife as a primary. Numbers come straight from `data/weapons/*.tres`, which is the single source of truth — client and server read the same files, so what you see here is what the game uses.

## Primaries

| Gun | Damage | Headshot | Fire rate | Mag | Reload | Falloff |
| --- | --- | --- | --- | --- | --- | --- |
| **Rifle** | 30 | ×3.0 | 6.5/s (auto) | 30 | 1.55 s | 16–48 m, to ×0.5 |
| **SMG** | 11 | ×1.5 | 22/s (auto) | 35 | 1.7 s | 14–26 m, to ×0.35 |
| **Shotgun** | 32 × 12 pellets | ×1.6 | 1.55/s | 6 | 2.1 s | 7–20 m, to ×0.12 |
| **Slug Shotgun** | 85 | ×1.6 | 1.1/s | 5 | 2.6 s | 14–45 m, to ×0.45 |
| **Sniper** | 50 | ×2.0 | 1.15/s | 10 | 1.75 s | 40–100 m, to ×0.8 |
| **LMG** | 24 | ×1.8 | 8.5/s (auto) | 100 | 4.2 s | 20–50 m, to ×0.6 |

A sniper headshot is 100 damage: an instant kill. The slug is 85 body damage — a two-shot body kill that punishes missing.

### Shank (knife primary)

The Shank class holds a knife instead of a gun. **Fire** or **E** stabs: **100 from behind** (a one-hit kill), 50 from the front or side, within 2.2 m. Holding it you move **×1.23** (sprint about 14 m/s). At sprint on the ground a stab lunges 2.5 m forward first; in the air, or when you're already faster than the lunge (surf, grapple, carry), there is no lunge so it never brakes your run. In Gun Game a shank kill demotes the victim, like melee.

### Move speed

Most guns leave you at normal speed. Three don't:

| Held | Move speed |
| --- | --- |
| Shank | ×1.23 |
| SMG | ×1.08 |
| LMG | ×0.86 |

## Secondaries

| Gun | Damage | Headshot | Fire rate | Mag | Reload | Falloff |
| --- | --- | --- | --- | --- | --- | --- |
| **Pistol** | 30 | ×1.6 | 6.0/s | 18 | 1.15 s | 8–28 m, to ×0.5 |
| **Revolver** | 55 | ×1.6 | 2.2/s | 6 | 2.8 s | 22–45 m, to ×0.8 |

The revolver is a pocket sniper with a 6-round cylinder and a long reload; the pistol is the reliable backup.

## Throwables and melee

| Tool | Key | Notes |
| --- | --- | --- |
| Frag grenade | **G** | Up to 165 damage within 5.5 m, 1.2 s fuse. A cut crystal whose band pulses faster and turns red in the last 0.4 s; the blast throws shards out to the edge of its radius. No tricks, no style. Suicides count. |
| Throwing knife | **F** | One hit kills (200), any body part. A kill pays `YEET` (250), doubled if you were airborne or surfing. Carry up to 3. |
| Melee | **E** | 50 per bash, two from full HP. Pays no style by itself, but in Gun Game it demotes the victim |

## Time to kill

Target TTK on the body is **0.4–0.8 s**, and headshots matter everywhere. Three deliberate exceptions the design does not want "fixed":

- **Sniper** — 0.87 s body TTK, instant on a headshot.
- **Slug Shotgun** — 0.91 s body TTK.
- **Shotgun** — faster than the band: one close hit with all pellets is a kill.

## Loadouts

Up to **8 classes**. Each one is:

1. a **primary**: Rifle, Shotgun, Sniper, SMG, LMG, Slug Shotgun or Shank,
2. a **secondary**: Pistol or Revolver,
3. up to **3 throwables**, split between frag grenades (**G**) and throwing knives (**F**) however you like.

Melee (**E**) is always there and takes no slot. The class editor saves your classes on this PC; you pick one when you first spawn in a match (it auto-picks after a few seconds), and you can switch with **Change class** in the pause menu; a mid-match pick applies on your next spawn.

The defaults:

| Class | Primary | Secondary | Throwables |
| --- | --- | --- | --- |
| Rifleman | Rifle | Pistol | 2 frags |
| Breacher | Shotgun | Pistol | 3 frags |
| Sniper | Sniper | Pistol | 1 frag |
| Runner | SMG | Revolver | 1 frag, 2 knives |
| Shank | Shank | Pistol | 1 frag |

Small arms feel identical on bots and humans — the difference is aim, not the gun.

## Map pickups

Every map has three pads. Walk over one to take it; it comes back after a while.

| Pickup | Does | Back after |
| --- | --- | --- |
| **Extra Messen** | +2 throwing knives (max 3) | 20 s |
| **Schildplaat** | 40 armour, which takes damage before your HP. Never stacks, gone when you die. | 28 s |
| **Herstelkern** | +45 HP (max 100) | 22 s |

A pickup that would do nothing (full knives, full HP, armour already on) stays on its pad. Where they are: [Maps](Maps).

## Scorestreaks

Kills in one life charge streaks. Death clears the count, not a streak you already earned. All charges reset at the start of a new round.

| Kill count | Streak | What it does |
| --- | --- | --- |
| 3 | **UAV** | A physical drone circles the map and shows enemies on the minimap. You can shoot it down. |
| 5 | **RC-XD** | A drivable explosive car. Its kills pay `RCXPLODIE KILL` style. |
| 7 | **LOS** | Your body keeps its line and your hands fly out and melee from there. One bash is a kill; landing it snaps your body to your hands. A snap from 25 m or more pays `LOS LONG` (350). |

Controls: **Up/Down** picks the slot, **Enter** uses it. Using the same slot again is what ends the streak early (the LOS hands come back). Bots bank the UAV and RC-XD but never LOS — they don't pilot the hands.

## Related

- [Style & Tricks](Style-and-Tricks) — what each gun's tricks pay
- [Controls](Controls) — switching, aiming, sprinting while firing
