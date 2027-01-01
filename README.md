# FlappyBot

A robotic Flappy Bird arcade game built for **Omarchy Game Vibes** — featuring 4 playable mechanical birds, riveted patchwork metal cylinders, a living cyber-jungle, dynamic weather & wind gusts, beat-synced visuals, and a cycling procedural Web Audio techno soundtrack.

![FlappyBot Title Screen](screenshots/title.png)

## Play Online (Any Computer / Browser)

Play instantly in your browser — no install needed:

**https://homebrew-gh.github.io/FlappyBot/**

Or clone/download this repo and open `index.html` in any modern browser (Chrome, Firefox, Safari, Edge) — `three.min.js` is bundled right beside it for offline standalone play.

## Install in Omarchy Game Vibes

```bash
omarchy games vibes install https://github.com/homebrew-gh/FlappyBot
```

Or open **Install > Gaming > Game Vibes** from the Omarchy menu and paste the repo URL.

## Features

- **4 Selectable Mechanical Birds** *(live 3D rotating hangar preview on the title screen — drag to spin!)*:
  - **Cyber-Falcon** — Balanced all-rounder with crisp flaps and steady glide.
  - **Humming-Drone** — Agile micro-interceptor with lighter gravity and rapid flaps for tight gaps.
  - **Solar Owl** — Master thermal glider with slower glide sink, boosted updraft lift, and high wind stability.
  - **Plasma Raven** — Heavy stealth jet-raptor with punchy flaps that cuts straight through gusts.
- **Tap to Flap, Hold to Glide:** Tap `Space` to flap through patchwork metal cylinders, or hold `Space` while falling to flare wings into a controlled soaring glide (and ride thermal updrafts!).
- **Progressive Obstacles:** Narrowing gaps, sliding hydraulic cylinders, and clamping hydraulic jaws at higher scores.
- **Dynamic Weather & Time-of-Day Expedition:** Transitions every 10 cylinders with stage-clear callouts across **Jungle Canopy**, **Neon Monsoon** (slanted rain, lightning & thunder), **Ember Dusk** (sunset & rising embers), and **Cyber Midnight** (starlit sky).
- **Telegraphed Wind Gusts:** Brief updrafts, tailwinds, headwinds, and monsoon gusts that visibly bend the vines, foliage, rain, and drifting leaves before engaging.
- **Living Cyber-Jungle:** Lush open-sky rainforest inhabited by prowling robotic pumas, swinging cyber-monkeys, grounded pythons, tree-climbing boas, macaws, and holo-butterflies.
- **3 Cycling Adaptive Techno Tracks:** Procedural Web Audio synthesis (**Knight Turbo**, **Cyber Prowler**, **Solar Circuit**) that ramps BPM with your score, syncs glowing world elements to every kick drum, harmonizes SFX to the active track's key, and rotates on each restart.
- **Top-5 Pilot Leaderboard & Light/Dark Toggle:** Persistent local leaderboard with pilot name entry, `DIED` crash beat, and a title-screen light/dark mode toggle (while automatically matching your Omarchy desktop theme by default).

![FlappyBot Neon Monsoon Gameplay](screenshots/gameplay.png)
![FlappyBot Daylight Light Mode](screenshots/light-mode.png)

## Controls

| Key | Action |
| --- | --- |
| `Space` / `Enter` | Start from title screen |
| `Space` (tap) | Flap |
| `Space` (hold) | Flare wings to glide while falling |
| `N` | Start new game after a crash |
| `←` / `→` (`A` / `D`) | Switch mechanical bird (title / game over) |
| `T` | Next music track |
| `L` | Toggle light / dark mode (title screen) |
| `M` | Mute / unmute audio |
| `Esc` / `P` | Pause / resume (`Esc` or `Q` returns to Game Vibes from title, pause, or game over) |
| `?` | Show controls |

## Architecture

Single-file offline web game (`index.html` + `icon.svg`) using Three.js (`../three.min.js` provided by Game Vibes) with 100% procedural 3D geometry, procedural `CanvasTexture` surfaces, and real-time Web Audio API synthesis — zero external network requests or asset files.
