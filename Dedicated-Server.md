# Dedicated Server

The dedicated server is the same Godot project running headless with `--server`. It has no owner: no spectator UI, no bot split, no menu. It just runs the match and lets people join.

## Quick start

```bash
./run-server.sh 7777                                    # Townhouses, Team Deathmatch
./run-server.sh 7777 --map skyline --mode ffa --bots 12 --bot-difficulty hard
./run-server.sh 7777 --map quay --mode ctf --time 10 --bots 9
```

From an exported build, run the binary with `-- --server --port 7777` instead of using the script.

`run-server.sh` needs Godot installed (it calls `run.sh`, which uses `~/.local/bin/godot` by default). For a guided setup that can also use an exported binary, use `server-menu.sh`.

## Options

| Option | Values | Default |
| --- | --- | --- |
| `--port <n>` | UDP port, status is `n + 1` | `7777` |
| `--map <id>` | `townhouses`, `foundry`, `rooftops`, `quay`, `skyline` (or 1–5) | `townhouses` |
| `--mode <id>` | `tdm`, `ffa`, `style-tdm`, `style-ffa`, `gungame`, `ctf` (aliases like `gg` work) | `tdm` |
| `--kills <n>` | 5–50 (style modes: style rate in hundreds per minute) | mode default |
| `--style <n>` | style modes: total style to win, e.g. `25000`, converted to a per-minute rate | — |
| `--time <min>` | round length, 1–20 minutes | 10 |
| `--bots <n>` | 0–16 | 9 |
| `--bot-difficulty <d>` | `easy`, `medium`, `hard` | `medium` |
| `--bots-allies`, `--bots-enemies` | stored for the menu / a listen host | — |

Two rules that surprise people:

- **CTF needs flag bases.** Only Quay has them. On any other map the server falls back to a mode it can run.
- **`--bots-allies` / `--bots-enemies` do nothing on a dedicated server.** Bots are filled by balance and dropped as humans join. The per-side split is a listen-host feature.

Unknown values print a hint and keep the default instead of crashing.

## Guided setup: `server-menu.sh`

```bash
./server-menu.sh              # walk through map, mode, bots, difficulty, limits, port
./server-menu.sh --defaults   # start with your saved defaults
```

It shows the exact command it will run and then starts the server. It uses the newest exported `gevechtspel-*-linux-x86_64` next to the script (or `GEVECHTSPEL_BIN=/path/to/binary`), and otherwise runs from source. After confirming, it can install your choices as the **`gevechtspel-server` systemd user service** — the old unit file is backed up first.

## systemd (Linux)

```bash
systemctl --user status gevechtspel-server
systemctl --user restart gevechtspel-server
journalctl --user -u gevechtspel-server -f
```

Run it once through `server-menu.sh` to have the unit generated with the settings you picked.

## Firewall and NAT

- UDP **game port** (7777) must reach the server.
- UDP **game port + 1** (7778) serves the server-list status query. Without it people can still join by IP, they just don't see status/ping/player count.

```bash
sudo ufw allow 7777/udp && sudo ufw allow 7778/udp
```

Behind a router, forward both UDP ports. For a public internet server, forward the same ports on the router to the server's LAN address.

## Versioning

The server refuses clients whose build/net version differs. After updating the server, everyone has to update too — restart the service once the new build is in place.

## Notes

- The server is authoritative for hits, deaths, bot actions and objectives. Clients only send input.
- It runs with a 1 s engine startup; checks and CI start it the same way (`./run.sh --headless --quit-after 1`).
- Players who disconnect mid-round free their slot; bots refill a dedicated server automatically.

## Related

- [Multiplayer](Multiplayer) — hosting from the menu, joining, LAN discovery
- [Troubleshooting](Troubleshooting)
