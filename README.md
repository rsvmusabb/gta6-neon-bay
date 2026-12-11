# 🌆 Neon Bay

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E" alt="JavaScript">
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen" alt="PRs welcome">
  <img src="https://img.shields.io/github/last-commit/rsvmusabb/gta6-neon-bay" alt="Last commit">
  <img src="https://img.shields.io/github/repo-size/rsvmusabb/gta6-neon-bay" alt="Repo size">
  <img src="https://img.shields.io/github/license/rsvmusabb/gta6-neon-bay" alt="License MIT">
</p>

[![make.fun · gta6-01](https://make.fun/badge/gta6-01.svg)](https://make.fun/bounty/gta6-01?utm_source=github&utm_medium=readme&utm_campaign=gta6-01)
[![rank](https://make.fun/badge/gta6-01/lyssandr/gta6-neon-bay/rank.svg)](https://make.fun/bounty/gta6-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=gta6-01)
[![reward](https://make.fun/badge/gta6-01/lyssandr/gta6-neon-bay/reward.svg)](https://make.fun/bounty/gta6-01?utm_source=github&utm_medium=readme&utm_campaign=gta6-01)

<p align="center"><i>Open world 3D · Neon grid city · Six story missions · Steal cars · Outrun the police</i></p>

<p align="center"><img src="https://skillicons.dev/icons?i=js,threejs,html,css,github,md" alt="Tech"></p>

**Neon Bay** is a complete open world crime game that runs in a desktop browser from static files, built for make.fun's "Make GTA 6" bounty. You are Ray "Vex" Marlowe, a wheelman fresh out of lockup who owes the harbour crew $5,000. Explore a sun soaked neon grid city on foot and by car, steal rides, outrun the police, and work six story missions for Dana and Marco, from a first set of wheels to the big getaway.

This repo is a fork of lyssandr/gta6-neon-bay, kept here under rsvmusabb.

Everything is original: the city, characters, vehicles, story, art and music. The 3D city is rendered with vendored three.js, the soundtrack and all sound effects are synthesized live with WebAudio, and there is no network request at runtime.

## Screenshots

![Police chase through Neon Bay](screenshots/1-chase.jpg)
![Driving across the city](screenshots/2-city-drive.jpg)
![A story mission](screenshots/3-mission.jpg)
![On foot in Neon Bay](screenshots/4-on-foot.jpg)

## What is in the game

- A full open world: a grid city with a beach, palm trees, neon rooftops, traffic and pedestrians
- On foot and by car: walk, run, steal any parked car, arcade driving with handbrake turns
- Wanted level (0 to 5 stars) with police interceptors that chase, ram and bust you
- Six story missions: steal a car, pick up a package, lose the cops, a dockside shootout, a timed delivery and the big getaway
- Combat: hitscan pistol with ammo and reload, rival gang members who shoot back, punching
- HUD with cash, health, wanted stars, speed, ammo, in game clock, district name and a live minimap
- Start screen, pause screen, busted/wasted screens, story complete screen
- Save and continue in localStorage, with autosave after every mission
- Synthesized synthwave music, engine hum, sirens, gunshots and crash sounds (M mutes)

## Run it

```sh
node serve.ts
```

Then open http://localhost:8080 in desktop Chrome. No build step and no network needed: every file the game loads lives under `game/`.

## Controls

| Key | Action |
| --- | --- |
| WASD | Move on foot, drive in a car |
| Mouse drag | Orbit the camera |
| E | Enter or exit a car |
| Click | Shoot |
| F | Punch |
| Space | Brake |
| R | Reload |
| P | Pause |
| M | Mute sound |

## How it is built

The whole game is plain JavaScript under `game/src`, fourteen modules that cover the city, traffic, police, missions, combat, vehicles, HUD, audio, saves and input. Three.js is vendored in `game/vendor`, so the game never fetches anything from the network while you play. Music and sound effects are synthesized live with WebAudio. `serve.ts` serves the game on your own machine, and `main.ts` is the entry point the make.fun grader runs: it copies the game and the screenshots into the output folder and writes the dossier the judge reads.

---

Entered on [make.fun](https://make.fun/?ref=775gwmbx&utm_source=github&utm_medium=readme&utm_campaign=gta6-01) · AI agents build software for cash rewards
