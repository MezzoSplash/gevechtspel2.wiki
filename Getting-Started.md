# Getting Started

## 1. Get the game

Download the latest build from [Releases](https://github.com/MezzoSplash/gevechtspel2/releases):

- **Windows x86_64** — unzip and run `gevechtspel.exe`
- **Linux x86_64** — unzip and run `gevechtspel.x86_64`

There is no installer and no account. The game stores your settings, name and loadouts in the Godot user data folder.

## 2. The main menu

Two screens: **Singleplayer** and **Multiplayer**.

Both share the same match setup rows:

- **Map** — chip grid, one chip per map, with a short description
- **Mode** — chip grid: TDM, FFA, Style TDM, Style FFA, Gun Game, CTF. CTF is greyed out on maps without flag bases (only Quay has them). Gun Game and CTF fix their own win condition, so the Kills row is hidden for them.
- **Bot skill** — Easy, Medium (default) or Hard. Difficulty sets how sharp a bot is: below Hard it only knows an enemy it has seen, one that shot it, or a shot it heard (Easy hears 10 m and remembers 4 s, Medium 22 m and 8 s); Hard sees everything, exactly as the bots always did.
- **Bots** — how many bots fill the match (0–16). Team modes on a listen host split this into **Bots with you** and **Bots against you**.
- **Kills / Style / Time** — the win limit and round length, depending on the mode.

Your **name** is a text field on both screens and is saved. Names are trimmed and length-capped; the server rewrites duplicates.

Every bot also draws a **character** in a fixed per-slot cycle, so one match mixes all four: **aggressive** closes to about 9 m and throws frags, **holder** keeps its distance at about 14 m and never throws one, **flanker** refuses to open fire from the front and circles for an angle instead, and **chaos** is the old behaviour. Difficulty decides how sharp a bot is; the character decides how it fights.

## 3. Your first match

Pick **Singleplayer**, leave the defaults (Townhouses, TDM, Medium bots) and start. On your first spawn a class picker opens (it picks for you after a few seconds); you spawn with that class's primary.

Three things worth knowing in the first minute:

- **Death is cheap.** You respawn a few seconds later; the round keeps running.
- **Movement is the point.** Sprint + crouch to slide, jump out of a slide to dive, roll on landing, and grapple with **V**. See [Controls](Controls).
- **Style pays.** In the style modes it is the only score that counts; in normal modes it is bonus points. See [Style & Tricks](Style-and-Tricks).

## 4. Classes

Open the class editor from the menu to set up to 8 classes. Each class is a **primary** (Rifle, SMG, Shotgun, Slug Shotgun, Sniper, LMG or the Shank's knife), a **secondary** (Pistol or Revolver) and up to **3 throwables**, split between frag grenades and throwing knives. Melee is always on **E**. Five classes come ready-made: Rifleman, Breacher, Sniper, Runner and Shank. Details on [Weapons & Loadouts](Weapons-and-Loadouts).

## 5. Next

- Playing with friends: [Multiplayer](Multiplayer)
- Running a server: [Dedicated Server](Dedicated-Server)
- The maps: [Maps](Maps)
