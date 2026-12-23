# Strike Arena (fightXO)

A 2D fighting game that runs right in the browser. I built it with plain HTML, CSS and JavaScript: no game engine, no libraries, and no image or sound files. Every fighter, stage and sound effect is drawn or generated in code.

**▶ Play it live:** https://raiankit1804.github.io/fightXO/

Works on laptop and phone. You can also open `index.html` locally (see below).

## Features

- **6 fighters**, each with their own stats and special move:
  - **Kaito**, Ember Monk: Flare Orb (fireball)
  - **Nyra**, Volt Duelist: Thunder Rush (fast lunge)
  - **Brutus**, Granite Brawler: Quake Smash (shockwave)
  - **Zephyr**, Veil Assassin: Phantom Step (teleport)
  - **Orion**, Gravity Sage: Sky Breaker (uppercut)
  - **Frost**, Ice Warden: Frost Shard (slows the opponent)
- **4 modes:** Arcade, VS CPU, 2 Players (same keyboard) and Training
- **3 stages:** Neon Roof, Sunset Temple and Frozen Dock (or pick Random)
- **CPU opponent** with Easy, Normal and Hard difficulty
- Punches, kicks, blocking, specials and a super move
- **Works on phones:** on-screen touch buttons, auto fullscreen, and it asks you to turn the phone sideways for landscape mode

## Controls

| Action  | Player 1 | Player 2 |
|---------|----------|----------|
| Move    | A / D    | ← / →    |
| Jump    | W        | ↑        |
| Block   | S        | ↓        |
| Punch   | F        | J        |
| Kick    | G        | K        |
| Special | H        | L        |
| Super   | R        | I        |

Press **P** or **Esc** to pause. On phones, use the on-screen buttons.

## How it works

- `index.html`: the menus, character select and styling
- `game.js`: the game itself
  - a game loop running on `requestAnimationFrame`
  - fighter physics (movement, jumping, gravity), hitboxes and damage
  - a simple AI that decides when to attack, block or jump based on distance and difficulty
  - fighters and stages drawn on an HTML5 canvas
  - sound effects generated with the Web Audio API

To add a new fighter, add an entry to the `CHARS` list at the top of `game.js`. Stages are built in `buildStage()`.

## Run it locally

```bash
git clone https://github.com/raiankit1804/fightXO.git
cd fightXO
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Tech

HTML5 Canvas · JavaScript · CSS · Web Audio API

---

Made by [Ankit Rai](https://github.com/raiankit1804) · [raiankit9621@gmail.com](mailto:raiankit9621@gmail.com)
