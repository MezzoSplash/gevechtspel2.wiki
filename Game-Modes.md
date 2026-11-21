# Game Modes

Six modes. Two are classic kill races, two score style instead of kills, and two have their own win condition.

| Mode | Id | Teams | Wins by |
| --- | --- | --- | --- |
| Team Deathmatch | `tdm` | Blue vs Orange | first team to the kill limit |
| Free For All | `ffa` | none | first player to the kill limit |
| Style Team Deathmatch | `style-tdm` | Blue vs Orange | most style points |
| Style Free For All | `style-ffa` | none | most style points |
| Gun Game | `gungame` | none | last gun in the ladder |
| Capture the Flag | `ctf` | Blue vs Orange | 3 captures (Quay only) |

Default round length is 10 minutes; the last 30 seconds switch the music into the tense cue, and a leader within 3 kills of the limit does the same earlier.

## Team Deathmatch

Blue vs Orange, default 25 kills to win, 10 minutes. Teams spawn at opposite ends and no spawn sees the other spawn. Bots fill both sides; on a listen host you choose how many are with you and against you.

## Free For All

Everyone against everyone, default 20 kills to win. Team ids still exist internally for spawn and bot balancing, but nobody is your teammate — check `is_enemy`, not team colour, when in doubt.

## Style modes (`style-tdm`, `style-ffa`)

Identical teams and maps to their kill counterparts, but the score that decides the match is **style points**, earned from tricks, movement and combos. Kills still happen; they just aren't the win condition.

Scoring in these modes is a **rate**, not a flat number: the limit is `STYLE_UNIT` (100) points per minute of round time, so the target grows with the round.

- **Style TDM** defaults to a rate of 40 → 4 000 style per minute (40 000 over 10 minutes for the team).
- **Style FFA** defaults to a rate of 25 → 2 500 style per minute (25 000 over 10 minutes for one player).

`--kills` sets that rate in hundreds for style modes, and `--style 25000` sets a total goal which is converted to the rate. The reason for a rate: one good landed combo is worth roughly 1 000–6 000, so a flat low limit ended matches on the first big play.

Details of what pays what: [Style & Tricks](Style-and-Tricks).

## Gun Game

Free for all on a fixed weapon ladder. Every **gun kill** moves you one step up; a kill with the last gun wins the round.

The ladder, first to last:

`SMG → Rifle → LMG → Shotgun → Slug Shotgun → Revolver → Sniper → Pistol`

It ends on the pistol on purpose: the hardest gun to close a round with.

- A **melee or Shank kill** sends the *victim* back one step — it does not promote the killer.
- **Suicide** (your own grenade, your own RC-XD, falling off the map) sets you back one step.
- Grenade and RC-XD kills move nobody.
- The win condition is a ladder step, so the Kills row is hidden in the menu.

## Capture the Flag

Two teams, one flag on each base. Quay is the only map with flag bases (both harbour office roofs).

- Touch the enemy flag to take it.
- Bring it to **your own base while your flag is home** to capture.
- A carrier who dies drops the flag. A teammate touching your dropped flag returns it.
- A dropped flag goes home by itself after **20 seconds**, or immediately if it falls off the map.
- First team to **3 captures** wins.

Flags are server-authoritative: the match authority decides pickups, drops, returns and captures, clients mirror them for the flag visuals and the HUD.
