# Style & Tricks

Style points are the game's second scoreboard and the only scoreboard in the style modes. They never change damage — a trick kill kills exactly as much as a plain one. What they do is tell you, loudly, when you did something hard.

## Trick kills

The match authority decides every trick from what it knows about both pawns at that moment, so it is the same for you, your victim and the spectators.

| Trick | Pays | How you get it |
| --- | --- | --- |
| `NOSCOPE` | 100 | sniper kill with the scope down (humans only — bots never scope) |
| `360 NOSCOPE` | 250 | a noscope after turning a full circle within 1 s before the shot |
| `POINT BLANK` | 100 | shotgun kill within 3 m while airborne, sprinting or sliding |
| `DOUBLE` | 150 | a second shotgun kill in the same shot or within 1 s |
| `SPRAY TRANSFER` | 150 | rifle kill on a new victim inside the same held burst |
| `HEADSHOT STREAK` | 200 | the 3rd (and every further) rifle headshot kill in a row |
| `RUN & GUN` | 125 | SMG kill while above 9 m/s for 0.5 s without stopping |
| `HOSE` | 150 | the 2nd (and further) kill from one SMG magazine |
| `QUICKDRAW` | 150 | revolver kill within 0.4 s of switching to it |
| `SIX SHOOTER` | 200 | the 3rd kill from one revolver cylinder |
| `MOW DOWN` | 200 | the 3rd (and further) kill from one 100-round belt |
| `SLUG SNIPE` | 125 | slug kill at 25 m or more |
| `YEET` | 250 | throwing-knife kill; `YEET ×2` (500) if you were airborne or surfing at the throw |
| `RCXPLODIE KILL` | 150 | any RC-XD kill |
| `AIRSHOT` | 75 | shooter or victim off the ground for 0.3 s or more |
| `LONGSHOT` | 50 | 38 m or more from your eye to the victim |
| `SURF KILL` | 150 | you were surfing when the kill landed |
| `DROP KILL` | 100 | you were falling, or landed within 1 s, after a drop of 3.5 m or more |
| `WALLRUN KILL` | 175 | you were wallrunning |
| `WALL JUMP KILL` | 200 | you wall jumped within 1.2 s and are still in the air |
| `DIVE KILL` | 150 | you were diving |
| `ROLL KILL` | 125 | you were rolling out of a dive (or just did) |
| `GRAPPLE KILL` | 175 | you were on the grapple rope, or let go of it within 0.5 s (not together with `AIRSHOT`) |
| `LOS` | 175 | melee kill with the hands streak while your body is still moving fast (12 m/s or more) |
| `LOS LONG` | 350 | the same, snapped in from 25 m or more |

The movement tricks (surf, drop, wallrun, wall jump, dive, roll, grapple) count for every gun, melee and the Shank. Grenade kills earn no tricks at all. The throwing knife is in no gun list — it has `YEET` and nothing else.

## Speed strips: `LINE`

Crossing a speed strip above 13.5 m/s pays `LINE` (100). Crossing a **different** strip within the carry window pays `LINE ×2` (200) instead. Strips have an 8 s cooldown and a respawn skips the segment, so `LINE` is a reward for a real line, not for walking over a marker.

## Combos (Tony Hawk style)

Movement builds a combo, a kill lands it:

- **Moves and their points:** wallrun 60, wall jump 80, wall to wall 120, dive 60, roll 40, grapple 60, slide 30, surf 70, long air time (1 s or more) 40.
- Each **new** move adds **+0.5×** to the multiplier, up to **×6**. Repeating a move you used within your last three moves is worth half and adds no multiplier.
- Every move refills a **3 s bar**. The bar running out or dying **bails** the combo and you lose all of it.
- A **kill** before the bar empties **lands** it: `points × multiplier`, plus that kill's own tricks, in one award and one popup.
- Kills in your current life scale the payout further: ×1.0 at 0 kills, ×1.7 at 1, ×2.4 at 2, ×3.1 at 3 and up.
- Movement moves are worth nothing on their own — only a landed combo scores. No double counting.

That is why one good line is worth 1 000–6 000 style and why the style modes score per minute rather than to a flat total.

## Trick chains

Trick kills landed within 8 s of each other chain: each adds **+0.25×** to a chain multiplier, up to **×2**. Stacking tricks on a single kill multiplies them too — a slide point-blank double is 100 + 150 before any chain.

Surfing and dropping count as *your own* air, so they replace the shooter half of `AIRSHOT` (an airborne victim still counts separately).

## Practice order

If you want the fastest route to big score:

1. **Slide → dive → roll** on flat ground until it is muscle memory.
2. **Wall jump → wallrun → wall jump** in Skyline's wallrun alley.
3. **Surf a line that ends on a strip** (Quay's flank, Skyline's ridge) and kill on the way out.
4. Then put a kill at the end of every line. Movement alone scores nothing until it lands.
