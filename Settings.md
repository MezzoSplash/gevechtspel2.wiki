# Settings

Open from the main menu or the pause menu (**Esc**). Six tabs: **Game**, **Graphics**, **Controls**, **Audio**, **HUD**, **Access**. Everything is saved on this PC, applies immediately, and is loaded again the next time you start the game.

## Game

- **Name** — your player name, same field as the one in the menu
- **Weapon sway** — Off, Reduced or Full

## Graphics

**Display**

- **Window** — Windowed, Borderless or Fullscreen. Borderless uses the monitor's own resolution.
- **Resolution** — presets from 1280×720 up to 3840×2160, plus ultrawide (2560×1080, 3440×1440); your monitor's resolution is added when it isn't in the list. Your pick is kept even if the game starts on a smaller second monitor; it is only replaced when no connected monitor can show it.
- **VSync** — follows the monitor
- **Max FPS** — 0–360 (Unlimited = no cap)
- **FOV** — 70–110

**Quality**

- **Render scale** — 50–100 %, affects the 3D image only
- **Antialiasing** — Off, 2×, 4×, 8× MSAA
- **Graphics** — quality preset. *Low* drops SSAO, glow, fog and wall detail for the most FPS.
- **Shadows** — Auto follows the Graphics preset, or pick a level yourself
- **Renderer (next start)** — Auto (what the build was made with), Forward+, Mobile or Compatibility. Godot can't switch renderer while running, so the game restarts once to apply it. Mobile and Compatibility are lighter and can be a lot faster on a weak GPU.

## Controls

**Mouse**

- **Mouse** — sensitivity, 0.1–4.0, `1.00` = default
- **Aim / scope** — multiplier while aiming, 0.1–1.5, default `0.45`
- **Invert Y**

**Keys**

- One button per action from the [Controls](Controls) table
- Click a key, then press the new key or mouse button. **Esc** cancels. A key already in use swaps places with the old one.
- **Reset keys to default** restores everything

## Audio

Four sliders, and the enemy slider is the important one:

- **Master**
- **Effects** — guns, footsteps, explosions
- **Enemies** — enemy shots, steps and reloads *on top of* Effects (100 % = as loud as your own). It is deliberately louder by default.
- **Music** — menu loop, round start, final 30 seconds
- **UI** — hit markers, announcer, killcam

## HUD

**Crosshair**

- **Colour**, **Style** and **Size** (50–200 %)

**Show**

- **Minimap**
- **Kill feed**
- **Perf overlay** — Off, FPS, FPS + frame time, or Full (adds CPU time, physics, draw calls, renderer and GPU, with a hint when something looks off)

The **speed meter** above your health is always on and has no setting: your horizontal speed as a big number, with the meter's seam filling up to 24 m/s and a notch at sprint speed. Past sprint the number turns ice and a small chip names the move you are in — WALLRUN, DIVE, SLIDE or SURF. It hides while you are dead and during the final killcam.

## Access

- **Colourblind** — changes the team colours on bodies, name tags, scoreboard, feed and minimap
- **Less shake** — cuts hit, blast and melee camera shake and the FOV punch to a quarter; gun recoil stays
- **Speed effects** (default on) — widens the view with speed, draws speed lines, dips the camera on a hard landing and adds wind while you move fast. Off keeps only the old sprint FOV.

## Pause menu

**Esc** during a match. In singleplayer the game pauses. In multiplayer the match keeps running — the pause menu only covers your screen, so tell people in chat before you step away.
