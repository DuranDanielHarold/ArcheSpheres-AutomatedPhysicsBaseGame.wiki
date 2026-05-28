# ArcheSpheres Wiki

> A browser-based HTML5 canvas combat sandbox built around automated physics battles between weaponized spheres.

---

## Welcome

ArcheSpheres is a client-side arena battler written in plain HTML, CSS, and JavaScript — no framework, no backend, no account system. Each sphere has its own stats, weapon geometry, class role, passive behavior, and active ability. Physics drive every collision, and classes feel distinct through their weapons, abilities, and passive mechanics.

---

## Wiki Pages

| Page | Description |
|------|-------------|
| [[Home]] | You are here — project overview and navigation |
| [[Class Roster]] | All 34 playable classes with stats, roles, abilities, and passives |
| [[Gameplay Mechanics]] | Physics, combat, projectiles, status effects, and game systems |
| [[Audio System]] | Audio architecture, volume controls, and wiring guide |
| [[Code Architecture]] | File structure, module responsibilities, and load order |
| [[Balance & Roadmap]] | Current balance goals, metrics, and planned development phases |
| [[Customization Guide]] | How to add classes, wire audio, and tune stats |

---

## Quick Start

Open `index.html` directly in your browser. No build step or server needed.

**PowerShell:**
```powershell
start index.html
```

**Specific browser:**
```powershell
Start-Process chrome.exe .\index.html
Start-Process msedge.exe .\index.html
```

---

## Project At a Glance

- **34 playable classes** — each with a unique weapon, passive, and active ability
- **Physics-driven** — elastic collisions, wall bounces, rotational weapon arcs
- **Pure frontend** — HTML5 Canvas, no dependencies, no build tooling
- **Modular split** — data, weapons, entities, engine, UI, and main are separate files
- **Audio ready** — SFX and BGM scaffolding with per-sphere audio slots
- **No telemetry** — fully local, no accounts, no analytics

---

## Repository Structure

```
.
├── index.html          # App shell and canvas
├── styles.css          # Layout and UI styling
├── js/
│   ├── data.js         # Class definitions, stats, audio config
│   ├── weapons.js      # Weapon draw functions
│   ├── entities.js     # Sphere, projectiles, terrain, helper entities
│   ├── engine.js       # Physics, combat, particles, game loop
│   ├── ui.js           # Start screen, class picker, countdown
│   └── main.js         # Canvas bootstrap, global state, battle creation
├── audio/
│   └── <sphere-name>/  # Per-sphere audio assets
└── ...
```

---

## License

Released under the [MIT License](../blob/main/LICENSE). © 2026 Duran Daniel Harold.
