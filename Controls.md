# Controls

Every binding can be changed in **Settings → Controls**. The table is the default layout.

## Keys

| Action | Default key |
| --- | --- |
| Move | **W A S D** |
| Jump | **Space** |
| Sprint | **Shift** |
| Crouch | **Ctrl** or **C** |
| Slide | crouch **while sprinting** |
| Dive | **Shift + Ctrl**, then **Space** (jump out of a slide), or crouch in the air while sprinting |
| Wallrun | sprint + forward **in the air** alongside a wall |
| Wall jump | **Space** during a wallrun |
| Fire | **Left mouse** |
| Aim / scope | **Right mouse** |
| Reload | **R** |
| Switch weapon | **Q**, or **1**–**4** |
| Frag grenade | **G** |
| Throwing knife | **F** |
| Melee | **E** |
| Scorestreak slot / use | **Up** / **Down**, then **Enter** |
| Chat | **T** |
| Scoreboard (hold) | **Tab** |
| Pause menu | **Esc** |

You roll on landing after a dive. Roll and slide are separate moves with their own cooldowns (slide 0.3 s, dive 0.6 s), so chaining them is intentional, not a bug.

## Movement, in plain terms

The movement is Quake-style: ground accel and friction, not Godot's default character controller. Air control is deliberate and slightly floaty — there is extra hang time near the apex, and you can steer your arc. Mouse look is raw, no smoothing anywhere.

**Speeds** (for the curious, from `scripts/player.gd`):

| State | Speed |
| --- | --- |
| Walk | 7.6 m/s |
| Sprint | 11.4 m/s |
| Crouch | 3.5 m/s |
| Air cap from strafing | 13.5 m/s |
| Dive start | up to 15 m/s |
| Speed strip trigger | 13.5 m/s |

Sprint alone can never cash a speed strip — you need the strip's exit boost or a real surf to be moving that fast.

### Surf

Ramps between roughly 45° and near-vertical are surf surfaces: touching one while moving fast converts your fall into sideways speed along the face. They are deliberately *not* wallrun surfaces — a ramp never gives you a wallrun.

Surf lines are the fastest routes on every map, and most of them end on a **speed strip**. Crossing a strip above the trigger speed pays `LINE` (100 style); crossing a second, different strip within the carry window pays `LINE ×2` (200). Strips have an 8 s cooldown, so you cannot farm one.

### Wallrun

Requirements: you are airborne, holding sprint and forward, moving at least 6.5 m/s along a wall, and the surface is flat enough to count as a wall. You get 3 wallruns per airtime, and a run lasts up to 1.25 s while sinking slowly. Press jump to wall jump: 6.5 m/s away from the wall, 7.0 m/s up. There is 0.15 s of coyote time after leaving the wall.

A new wallrun within 1.6 s of a wall jump is a **WALL TO WALL** (75 style, and it feeds the combo multiplier).

### Dive and roll

Dive is the aggressive option: 1.9 m/s of extra horizontal speed that fades over 0.5 s, up to 15 m/s. Landing from a dive rolls you out — 0.55 s of low friction and 1.5 s of surf-style speed carry, so the speed survives the landing. Kills during a dive pay `DIVE KILL` (150), kills during the roll pay `ROLL KILL` (125).

### Slide

Crouch while sprinting. Slide holds speed with low friction (2.4) and no fixed duration — you stay low until you stop or stand up. Jumping out of a slide is the standard way into a dive, so slide → dive → roll is one continuous line.

## FOV and speed effects

With **Access → speed effects** on (default), your hip FOV widens with horizontal speed from sprint upward, speed lines fade in above roughly 12 m/s, a hard landing dips the camera once, and a wind loop follows your speed. It is local only — it changes nothing for anyone else. Turn it off for the old sprint/carry FOV behaviour.
