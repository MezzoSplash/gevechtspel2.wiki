# Troubleshooting

## "I can't join / the server turns me away"

**Version mismatch is the first suspect, always.** The server refuses a client whose build (net version) differs, with a message. Update both to the same release — the server included. A net version bump means older clients are incompatible on purpose: map collision or the protocol changed, and letting them in would desync the match.

Other causes, in the order worth checking:

1. **Wrong port.** Default is `7777` UDP. If the host used another port, the join field's port has to match.
2. **Wrong network.** A LAN address (`192.168.x.x`) only works inside that network. From outside you need the public IP *and* a forwarded UDP port.
3. **Firewall.** UDP `7777` must reach the host.
4. **Host not actually hosting.** In the menu the host starts a match; if it crashed or is still loading, nobody can join.

## "The server list is empty / Find LAN finds nothing"

- The status query goes to **game port + 1** (`7778` by default), over **UDP**. If that port is blocked you can still join by typing the IP — you just get no status, ping or player count.
- **Find LAN** broadcasts on that same query port, so a host firewall blocking `7778` also breaks discovery.
- Manually added servers appear as soon as a query answers. **Refresh** re-queries.
- Recent servers are remembered in the join row; use the dropdown instead of retyping.

## "It says my status/ping is missing but people can join"

That is the `port + 1` case above. Open the second UDP port and the list starts showing status.

## "The game doesn't start"

- **Linux:** the exported binary needs the executable bit — `chmod +x gevechtspel.x86_64`.
- **Running from source:** Godot must be 4.7 and findable. `run.sh` looks for `$GODOT`, then `godot` on PATH, then `~/.local/bin/godot`.
- **Old GPU:** try Graphics → *Low*, Render scale 75 %, Antialiasing Off, VSync on.

## "Low FPS"

1. Graphics preset **Low** (drops SSAO, glow, fog and wall detail).
2. **Render scale** to 75 % or 50 % — it only affects the 3D image.
3. **Shadows** down, **Antialiasing** Off.
4. Turn off **speed effects** in Access if the FOV kick and speed lines bother you while framerate dips.
5. Cap **Max FPS** to your monitor's refresh rate so the GPU isn't running flat out.

## "My keys/mouse feel wrong"

- **Mouse** `1.00` is default; **Aim / scope** multiplies it while aiming (default `0.45`). A low ADS value makes scoped aiming feel sluggish.
- Mouse look is raw, no smoothing and no acceleration — if it feels different from another shooter, that's why.
- Check **Access → Speed effects** if the view keeps widening: that's the speed FOV, not a mouse issue.
- Bindings can be reset in **Controls → Reset keys to default**.

## "I keep dying on Skyline / I fell off the map"

Skyline has no floor under the roofs: falling below roof level is a death. Three catch ledges exist (under the centre bridge, and the lower lane reaching into its gap on both sides) — they turn a missed jump into lost height. Aim for those, not the void.

## "The bots are too hard / too easy"

**Bot skill** is per match: Easy, Medium (default), Hard. Hard is exactly how the bots played up to v0.4.1. You can change it in the menu (Singleplayer and the Host tab) or with `--bot-difficulty` on a server. It is not a global setting, so a new match can use a different level without touching your profile.

## "Style mode ended instantly / the score limit looks weird"

Style modes score to a **rate**, not a flat number: the limit is points-per-minute × round length. `--kills` in a style mode means "hundreds per minute", and `--style <total>` is converted to a rate. One big combo is worth 1 000–6 000, which is why a flat low limit was removed. See [Game Modes](Game-Modes).

## "CTF is greyed out"

Only **Quay** has flag bases. Pick CTF on another map and the mode is unavailable by design (the chip shows the reason).

## Reporting a bug

Include the version (menu/title), the map and mode, whether you were host or client, and the Godot log output if you run from source. The repo's [issues](https://github.com/MezzoSplash/gevechtspel2/issues) is the place for it.
