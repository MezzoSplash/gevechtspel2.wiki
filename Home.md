# Gevechtspel Wiki

**Gevechtspel** is a fast, feel-first arena FPS made in Godot 4 by [MezzoSplash](https://github.com/MezzoSplash). Surf, wallrun, slide and dive across small maps, and get paid in style points for kills nobody else would land.

- **4 maps** — Townhouses, Foundry, Quay, Skyline
- **6 modes** — Team Deathmatch, Free For All, Style TDM, Style FFA, Gun Game and CTF (Quay)
- **8 guns** plus the Shank knife class, custom classes, frag grenades, throwing knives, melee
- **Grapple** — swing to any wall or roof within 32 m and keep the speed
- **Map pickups** — extra knives, armour and health on every map
- **Scorestreaks** — a UAV, a drivable RC-XD and the LOS hands
- **Bots** up to 16, singleplayer, LAN host, dedicated server
- **Version:** 0.5.20 (Godot 4.7)

---

## Start here

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Download, first match, what the main menu does |
| [Controls](Controls) | Every key, plus how slide, dive, wallrun and surf actually work |
| [Multiplayer](Multiplayer) | Host, join, Find LAN, direct connect, ports, version mismatch |
| [Dedicated Server](Dedicated-Server) | `run-server.sh`, `server-menu.sh`, systemd, all options |
| [Game Modes](Game-Modes) | TDM, FFA, Style modes, Gun Game, CTF rules |
| [Maps](Maps) | The four maps and the routes that matter on them |
| [Weapons & Loadouts](Weapons-and-Loadouts) | Gun stats, secondaries, throwables, classes, streaks |
| [Style & Tricks](Style-and-Tricks) | Every trick, what it pays, how combos chain |
| [Settings](Settings) | Game, Graphics, Controls, Audio, HUD, Access |
| [Building from Source](Building-from-Source) | Godot 4.7, `run.sh`, headless checks, exports |
| [Troubleshooting](Troubleshooting) | Can't join, won't start, low FPS, forgot a key |
| [Adding Weapons](Adding-Weapons) | For artists: where a weapon's model, muzzle flash, animations and sounds go |
| [Making a Pull Request](Making-a-Pull-Request) | For artists: getting your files into the game with GitHub Desktop |

---

## The 30-second version

1. Grab the newest Windows or Linux build from [Releases](https://github.com/MezzoSplash/gevechtspel2/releases).
2. Start it, type a name, pick **Singleplayer** to fight bots or **Multiplayer** to host/join.
3. **WASD** move, **Space** jump, **Shift** sprint, **Ctrl/C** crouch (crouch while sprinting to slide), **LMB** fire, **R** reload, **Tab** scoreboard.
4. Everyone in a match must run the same version, server included. A mismatch is refused with a message.

Server for friends on your network: `./run-server.sh 7777`. Connect from the menu, or `./run.sh -- --connect [IP_ADDRESS]:7777 --name Friend`.
