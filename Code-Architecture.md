# Code Architecture

ArcheSpheres is organized as a set of plain JavaScript files that must be loaded in a specific dependency order. There is no bundler, no transpiler, and no framework.

---

## File Load Order

The script tags in `index.html` define the load order. Each file depends on everything above it:

```
js/data.js        ← pure data, no dependencies
js/weapons.js     ← reads DEF from data.js
js/entities.js    ← reads DEF, WEAPONS, engine helpers, and global arrays from main.js (resolved at call-time)
js/engine.js      ← reads everything above; contains resolveAll(), combat, particles, game loop
js/ui.js          ← reads DEF, CLASS_ROLE, ROLE_COLOR, CLASS_DESC; calls launchBattle() which calls newBattle()
js/main.js        ← canvas bootstrap, global mutable arrays, newBattle(), resize(), window.onload
```

> **Important:** `main.js` defines the global arrays (`spheres`, `particles`, etc.) that `entities.js` and `engine.js` reference by name. Those references are resolved at call-time, not at parse-time, so the load order is safe.

---

## File Responsibilities

### `js/data.js`

The single source of truth for all tunable values.

| Export | Contains |
|--------|---------|
| `DEF` | Per-class object with all stats (`hp`, `dmg`, `arm`, `spd`, etc.) |
| `RANGED_KEYS` | Set of keys for ranged classes |
| `CLASS_ROLE` | Role string per class key |
| `ROLE_COLOR` | Hex color per role string |
| `CLASS_DESC` | Ability and passive description strings per class |
| `SPHERE_AUDIO` | Audio file paths per class per slot |
| `ARENA_AUDIO` | Arena BGM path |
| `AUDIO_VOLUMES` | Per-slot volume defaults and per-class overrides |
| `AUDIO_SETTINGS_DEFAULTS` | Default master/SFX/BGM volumes and mute state |
| `STACK_THRESHOLD` | Stack count to trigger each class's ability |
| `STACK_DISPLAY_THRESHOLD` | Stack count to show the "stacked" visual glow |
| `GRAVITY` | Downward acceleration constant (`200`) |
| `WALL_REST` | Wall bounce velocity multiplier (`1.30`) |

**Tuning rule:** Change balance values here first, in isolation. Other files read from `DEF` dynamically, so edits propagate immediately.

---

### `js/weapons.js`

Contains the `WEAPONS` object — a map from weapon key string to a draw function.

```js
WEAPONS['broadsword'](ctx, radius, d, sphere)
```

Each function receives:
- `ctx` — the 2D canvas context, already translated to the sphere's position and rotated to `sphere.angle`
- `radius` — the sphere's current radius
- `d` — the sphere's `d` object (a copy of its `DEF` entry, possibly modified by buffs)
- `sphere` — the full sphere instance (for reading live state like `ashwingActive`, `nirvanaActive`, etc.)

Weapon functions are purely visual — they do not affect gameplay logic.

---

### `js/entities.js`

The largest file. Organized loosely into:

**Terrain / zone classes:**
- `SlowZone` — decelerates enemies inside each frame
- `ThornPatch` — near-freezes and deals DoT (also used as `FireBreathZone` base for Whelpling)
- `FireBreathZone` — lingering fire damage from Whelpling breath
- `LingeringMiasma` — three-type zone from Alchemist flask
- `VoidTear` — damage/slow patch from Voidwalker wall bounces
- `SingularityZone` — visual draw for Voidwalker's ability

**Projectile classes:**
- `FlameBolt`, `SkullOrb`, `HolyOrb`, `Arrow`, `SheriffBullet`, `PiercingBullet`
- `Bola`, `GrapplingHook`, `RiptideBolt`, `BreathFlame`, `AlchemyFlask`
- `SonicProjectile`, `NoiseTrap`, `Shuriken`

**Skeleton system:**
- `BoneArrow` — projectile fired by bow skeletons
- `Skeleton` — autonomous AI entity summoned by Necromancer

**The `Sphere` class** (the main game entity):

| Method | Purpose |
|--------|---------|
| `constructor` | Initializes all stats, timers, and state flags |
| `applyImpact(ivx, ivy)` | Adds knockback velocity (some classes reduce or ignore this) |
| `gainStack()` | Increments stack counter; calls `_checkAbilityTrigger()` |
| `_checkAbilityTrigger()` | Fires the class ability when stacks reach threshold |
| `update(dt)` | Main per-frame update — timers, physics, wall bounce, slow zones |
| `_passiveAbility(dt)` | Class-specific passive behavior (ranged firing, kite, etc.) |
| `receiveDamage(dmg)` | Physical damage pipeline — applies armor, guard effects |
| `receiveMagicDamage(dmg)` | Magic damage pipeline — applies magDef, Wyrmscale |
| `receiveHeal(amount)` | Heals up to maxHp; halved if Wound is active |
| `getTip()` | Returns {x, y} of the weapon's far tip |
| `getBladePoints()` | Returns array of {x, y} points sampled along the blade |
| `draw()` | Renders body, weapon, overlays, HP bar, stack pips |
| `_drawBody()` | Sphere body gradient and rim |
| `_drawPowerOverlay()` | All conditional visual effects (glows, rings, text labels) |
| `_drawHpBar()` | HP bar above the sphere |

---

### `js/engine.js`

Handles everything that requires reading from multiple sphere instances simultaneously.

| Function / Class | Purpose |
|-----------------|---------|
| `resolveAll()` | Body collisions, weapon hits, clashes, skeleton interactions |
| `_weaponHit(att, def)` | Weapon damage, knockback, and trait triggers on a hit |
| `_weaponClash(a, b)` | Mutual spin reversal and audio on weapon collision |
| `_skeletonWeaponHit(sk, def)` | Skeleton weapon damage to spheres |
| `_sphereHitSkeleton(att, sk)` | Sphere weapon damage to skeletons |
| `Afterimage` | Trickster decoy — absorbs one enemy weapon hit |
| `SonicProjectile` | Bard ability projectile (wall-bouncing note with knockback) |
| `NoiseTrap` | Bard passive trap (zeroes spin + silences ranged) |
| `Shuriken` | Ninja passive projectile (fired on wall bounce) |
| `spawnBurst`, `spawnSpark`, `spawnPulse`, etc. | Particle factories |
| `spawnDmgNum`, `spawnHealNum` | Floating damage/heal numbers |
| `spawnBloodSplat`, `spawnToxicCloud`, etc. | Visual splat effects |
| `updateParticles`, `drawParticles` | Particle tick and draw |
| `updateDmgNums`, `drawDmgNums` | Floating number tick and draw |
| `updateBloodSplats`, `drawBloodSplats` | Splat fade and draw |
| `drawBg()` | Tiled grid background |
| `updateAbBar()` | Updates ability bar and stat readouts in the HUD |
| `fillStats(key, side)` | Populates the stat panel at battle start |
| `loop(ts)` | Main `requestAnimationFrame` loop |
| `showWinner(winner)` | Shows the winner overlay with rematch/repick logic |

**Audio functions** (also in `engine.js`):

| Function | Purpose |
|----------|---------|
| `_playSphereAudio(key, slot, volume)` | Plays a configured sphere audio slot |
| `_playAudioPath(path, volume)` | Low-level pooled audio playback |
| `_primeAudioPath(path, poolSize)` | Pre-loads an audio asset into the pool |
| `_preloadConfiguredAudio()` | Called at battle start to warm up all configured paths |
| `_syncArenaBgm(forceRestart)` | Starts, updates, or pauses the arena BGM |
| `toggleAudioMute()` | Flips mute state, persists to localStorage |
| `setAudioVolume(channel, value)` | Updates SFX or BGM volume, persists to localStorage |

---

### `js/ui.js`

Controls everything the player sees before and between battles.

| Function | Purpose |
|----------|---------|
| `showStartScreen()` | Renders the animated start screen with mode selection |
| `startPicker(mode)` | Creates the full class picker overlay |
| `renderPickerGrid()` | Populates the grid of class cards |
| `renderDetailPanel(key)` | Populates the right-side detail panel with full class info |
| `launchBattle()` | Applies picker selections to selects, hides picker, calls `newBattle()`, shows countdown |
| `showCountdown(n, onDone)` | 3-2-1-FIGHT countdown overlay |
| `makeSphereIcon(key, size)` | Renders a tiny canvas icon for a class (used in picker cards) |
| `getSphereIcon(key, size)` | Cached version of `makeSphereIcon` |

---

### `js/main.js`

Bootstraps the entire application.

| Variable / Function | Purpose |
|--------------------|---------|
| `canvas`, `ctx` | The `<canvas>` element and its 2D context |
| `W`, `H` | Current canvas width and height (updated on resize) |
| `spheres` | Active sphere instances |
| `particles` | Active particle objects |
| `projectiles` | Active projectile instances |
| `afterimages` | Active Trickster afterimage instances |
| `noiseTraps` | Active NoiseTrap and VoidTear instances |
| `slowZones` | Active SlowZone instances |
| `thornPatches` | Active ThornPatch and FireBreathZone instances |
| `skeletons` | Active Skeleton instances |
| `dmgNums` | Active floating damage number objects |
| `bloodSplats` | Active blood splat objects |
| `miasmaClouds` | Active LingeringMiasma instances |
| `paused`, `winDone`, `lastTime`, `animId` | Battle state flags |
| `gameMode` | Current mode string (`'1v1'`) |
| `newBattle()` | Resets all arrays, creates two spheres, starts the loop |
| `togglePause()` | Pause/resume |
| `resize()` | Syncs canvas pixel dimensions to layout dimensions |

---

## Adding a New File

If you add a new JS file (e.g., `js/logging.js`), insert a `<script>` tag in `index.html` in the correct dependency position. The comment block in `index.html` documents the intended load order — keep it updated.

---

## Design Constraints

- **No framework** — keep it plain HTML/CSS/JS until UI complexity clearly exceeds the current structure.
- **Centralize tunable values** in `js/data.js` — don't hardcode balance numbers in entity or engine logic.
- **Keep game logic separate from presentation** — weapon drawing stays in `js/weapons.js`, not in the `Sphere` class or engine.
- **Future balance tooling** should consume structured logs rather than scrape UI state.
