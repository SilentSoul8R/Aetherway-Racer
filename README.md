<p align="center">
  <img width="3200" height="1800" alt="Aetherway Banner 16x9" src="https://github.com/user-attachments/assets/e0c2b46a-e396-4246-8f3e-00d44323a5f0" />

</p>

<h1 align="center">The Aetherway Grand Prix</h1>
<p align="center"><em>Being a Motoring Entertainment upon the Celestial Highway</em></p>

<p align="center">
  A steampunk space racer that runs in your browser.<br>
  Sixteen star systems. One celestial highway. Every line of it in a single HTML file.
</p>

---

## Play

**In a browser:** download `aetherway-grand-prix.html` and open it in Chrome, Edge, Firefox or Safari. There's nothing to install and no build step.

**On GitHub Pages:** in this repository go to **Settings → Pages**, choose **Deploy from a branch**, and pick `main` / root. The game will be at
`https://<your-username>.github.io/<repo-name>/aetherway-grand-prix.html`
(rename the file to `index.html` if you'd like it at the bare URL).

> The first load needs an internet connection, because three.js and the fonts come from public CDNs. Progress is saved in your browser's local storage.

---

## What it is

You drive a brass motor-car down a highway floating through space. Change lanes, leap the toll-gates, dodge each system's hazards, and collect gold sovereigns while the road gets faster. Bank your earnings, buy better vehicles, and chart a path across the galaxy one hyperlane at a time.

<p align="center">
  <img width="2160" height="2160" alt="Aetherway Star Systems 1x1" src="https://github.com/user-attachments/assets/f87a51ef-538a-43d8-832d-0d93659e5cb4" />


</p>

### Features

- **16 star systems**, each with its own sky, scenery, weather, music, signature hazard and rules: low gravity, crosswinds, dense traffic, bonus coins, poor visibility, and more.
- **A living galaxy map** with hyperlanes to drive between systems. Unlock new systems by driving the lanes that lead to them in your starship.
- **Star goals:** three goals per system, 48 stars in all, each with a vault reward.
- **Score and combo:** close shaves, pickups and smashed hazards build a multiplier up to ×5.
- **Strikes:** every system has a telegraphed attack (Pulse Beams, Solar Flares, Meteor Showers, Worm Breaches…). When a lane glows, get out of it.
- **Power-ups:** 🧲 Magnet, ⚡ Aether Boost (smash straight through hazards) and an extra ◈ Shield.
- **22 motor-cars and 6 starships** to buy in the Garage, each with its own speed, handling, shields and coin bonus, plus a 3D showroom to inspect them.
- **Three graphics modes:** *Cinematic* (procedural nebula skies, lit planets with atmospheres, a burning star with lens flare, bloom and film grading), *Classic* (the original stylised look) and *Lite* (for slower devices).
- **Generative soundtrack:** synthwave music and sound effects made live in the browser, with a different key and tempo for every system.
- Pause, four camera modes, adjustable volume, screen-shake toggle and a first-run tutorial.

### The systems

| | | |
|---|---|---|
| **Aurelia Prime**: the brass-and-gaslight capital | **Ember Reach**: beneath a dying red giant | **Pulsar Haven**: sweeping beams of light |
| **Forge Hub**: furnaces and gantries | **Verdant Mythos**: floating islands, low gravity | **Gilded Bazaar**: lantern-lit market barges |
| **Imperial Navy Academy**: cadet squadrons and ring-stations | **Frostveil**: ice spires, aurora, crosswinds | **Wreckers Belt**: a graveyard of fallen fleets |
| **Singularity Gate**: the edge of a black hole | **Coral Abyss**: kelp forests and jellyfish | **Neon Sprawl**: a rain-soaked megacity |
| **Sirocco Wastes**: dunes, twin suns, sandstorms | **Cinder Throne**: volcanoes and rivers of fire | **Prism Gardens**: rainbow crystals, double coins |
| **The Hollow Moon**: gravity so weak every leap becomes a flight | | |

<p align="center"><img width="2160" height="2700" alt="Aetherway Key Art 4x5" src="https://github.com/user-attachments/assets/1428c917-ea9f-4661-8923-88867f3b82ce" />

</p>

---

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Change lane | ← → or A / D | Swipe left / right |
| Leap | ↑, W or Space | Tap or swipe up |
| Dive (drop fast from a leap) | ↓ or S | Swipe down |
| Pause | P or Esc | ❚❚ button |
| Camera (Far / Mid / Close / Chase) | C | 📷 button |
| Graphics (Cinematic / Classic / Lite) | G | ✦ button |
| Sound on / off | M | ♪ button |
| Start / continue | Enter | Tap |

---

## How it's built

- **One file.** All the code, models, textures, music and UI live in `aetherway-grand-prix.html`. Every vehicle, planet and texture is generated in code; the repo has no image, model or audio files.
- **[three.js](https://threejs.org/) r128** for 3D, with its bloom and post-processing add-ons, loaded from CDN.
- **Web Audio API** for the engine, effects and the generative soundtrack.
- **Local storage** for saves (key `aeth2`), settings, best score and graphics choice.

### Developer switches

Near the top of the save code:

```js
const UNLOCK_ALL=false;   // true = every system open on the map, without changing your real save
```

To wipe your progress, use **Settings → Reset progress** in the game.

---

## Credits

- Game design and development: **SilentSoul8R**
- [three.js](https://github.com/mrdoob/three.js): MIT License
- Fonts: [Cinzel](https://fonts.google.com/specimen/Cinzel), [Cinzel Decorative](https://fonts.google.com/specimen/Cinzel+Decorative) and [IM Fell English](https://fonts.google.com/specimen/IM+Fell+English) via Google Fonts, SIL Open Font License

## License

No license has been chosen yet. Until one is added, all rights are reserved by the author.
