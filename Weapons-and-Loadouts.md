# Weapons & Loadouts

Eight guns, all hitscan. Numbers come straight from `data/weapons/*.tres`, which is the single source of truth — client and server read the same files, so what you see here is what the game uses.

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

## Secondaries

| Gun | Damage | Headshot | Fire rate | Mag | Reload | Falloff |
| --- | --- | --- | --- | --- | --- | --- |
| **Pistol** | 30 | ×1.6 | 6.0/s | 18 | 1.15 s | 8–28 m, to ×0.5 |
| **Revolver** | 55 | ×1.6 | 2.2/s | 6 | 2.8 s | 22–45 m, to ×0.8 |

The revolver is a pocket sniper with a 6-round cylinder and a long reload; the pistol is the reliable backup.

## Throwables and melee

| Tool | Key | Notes |
| --- | --- | --- |
| Frag grenade | **G** | No tricks, no style. Suicides count. |
| Throwing knife | **F** | A kill pays `YEET` (250), doubled if you were airborne or surfing |
| Melee | **E** | Pays no style by itself, but in Gun Game it demotes the victim |

## Time to kill

Target TTK on the body is **0.4–0.8 s**, and headshots matter everywhere. Three deliberate exceptions the design does not want "fixed":

- **Sniper** — 0.87 s body TTK, instant on a headshot.
- **Slug Shotgun** — 0.91 s body TTK.
- **Shotgun** — faster than the band: one close hit with all pellets is a kill.

## Loadouts

Up to **8 loadouts**. Each one is:

1. a primary,
2. a secondary,
3. three throwables (frag / knife / melee in whatever mix you want).

The class editor saves them locally; you pick one in the lobby before the match or in singleplayer. Small arms feel identical on bots and humans — the difference is aim, not the gun.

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
