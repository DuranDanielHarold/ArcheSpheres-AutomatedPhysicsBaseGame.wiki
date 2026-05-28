# Audio System

ArcheSpheres has a fully scaffolded audio system supporting per-sphere SFX, arena BGM, volume controls, and mute persistence. Most audio slots are wired with path placeholders — adding a file and updating the path is all that is required to activate a sound.

---

## Audio Architecture

All audio config lives in `js/data.js`. The audio engine itself lives in `js/engine.js`.

### Key Objects in `js/data.js`

| Object | Purpose |
|--------|---------|
| `SPHERE_AUDIO` | Per-sphere audio file paths, keyed by sphere key then slot name |
| `ARENA_AUDIO` | Global arena audio (currently: BGM) |
| `AUDIO_VOLUMES` | Per-sphere per-slot volume overrides and defaults |
| `AUDIO_SETTINGS_DEFAULTS` | Default master, SFX, and BGM volume levels and mute state |

---

## Audio Slots

Each sphere has the following named slots in `SPHERE_AUDIO`:

| Slot | When it plays |
|------|--------------|
| `weaponCollision` | When two weapons clash together |
| `damage` | When the sphere takes damage *(placeholder — not yet wired)* |
| `ability` | When the sphere activates its ability *(placeholder — not yet wired)* |

The **Wizard** has two additional slots:

| Slot | When it plays |
|------|--------------|
| `projectileThrow` | When a FlameBolt is fired |
| `projectileHit` | When a FlameBolt hits a target |

---

## Currently Wired Audio

| Event | Status |
|-------|--------|
| Weapon collision (all classes) | ✅ Live — fires from `_weaponClash()` in `js/engine.js` |
| Wizard projectile throw | ✅ Live — fires from `_fireFlameBolt()` in `js/entities.js` |
| Wizard projectile hit | ✅ Live — fires from `FlameBolt.update()` in `js/entities.js` |
| Arena BGM | ⚙️ Scaffolded — plays automatically when a path is set in `ARENA_AUDIO.bgm` |
| Damage SFX | 🔲 Placeholder |
| Ability SFX | 🔲 Placeholder |

---

## Adding Audio

### Step 1 — Place the file

Put your audio file in the matching sphere folder:

```
audio/
└── knight/
    └── damage.wav
```

### Step 2 — Update the path in `js/data.js`

```js
const SPHERE_AUDIO = {
  knight: {
    weaponCollision: 'audio/knight/weaponCollision.wav',
    damage: 'audio/knight/damage.wav',   // ← add your path here
    ability: '',
  },
  // ...
};
```

### Step 3 — Wire the event (if adding a new slot type)

For `damage` and `ability` slots, you need to call `_playSphereAudio` at the right point in `js/engine.js` or `js/entities.js`:

```js
// Example: play damage audio when a sphere receives damage
_playSphereAudio(sphere.key, 'damage');
```

For weapon collision and Wizard projectile audio, the wiring already exists — just supply a non-empty path and it plays automatically.

---

## Volume System

### Volume Hierarchy

```
masterVolume × sfxVolume × slotBaseVolume = finalVolume
masterVolume × bgmVolume × slotBaseVolume = finalBGMVolume
```

All values are 0.0–1.0. The slider UI in `index.html` maps 0–100 to this range.

### Default Volumes (`AUDIO_SETTINGS_DEFAULTS`)

| Setting | Default |
|---------|---------|
| Master Volume | 1.0 |
| SFX Volume | 0.85 |
| BGM Volume | 0.45 |
| Muted | false |

### Per-Slot Base Volumes (`AUDIO_VOLUMES`)

Global defaults apply when no per-sphere override exists:

| Slot | Default Base Volume |
|------|-------------------|
| `weaponCollision` | 0.72 |
| `damage` | 0.65 |
| `ability` | 0.70 |
| `projectileThrow` | 0.32 |
| `projectileHit` | 0.68 |

Per-sphere overrides under keys like `AUDIO_VOLUMES.knight` or `AUDIO_VOLUMES.wizard` take priority over defaults.

### Persisting Volume Settings

Volume state is saved to `localStorage` under the key `archeSpheresAudioState`. It loads automatically on startup via `_loadAudioState()` and saves on any change via `_saveAudioState()`.

---

## Audio Pooling

The engine pre-creates a small pool of `Audio` objects for each configured path (`_primeAudioPath`). When a sound fires, it finds the first idle clip in the pool rather than creating a new `Audio` instance — avoiding gaps from overlapping sounds.

Pool size is 2 for most SFX and 1 for BGM. The pool grows automatically if all clips are busy.

---

## Arena BGM

BGM is handled separately from SFX. Set a path in `ARENA_AUDIO.bgm`:

```js
const ARENA_AUDIO = {
  bgm: 'audio/arena/bgm.wav',
};
```

The engine calls `_syncArenaBgm()` at battle start and whenever volume/mute state changes. BGM loops automatically (`_bgmAudio.loop = true`) and is paused when muted or when volume is 0.

---

## UI Controls

The audio panel in `index.html` provides:

| Control | Function |
|---------|---------|
| **SOUND ON / SOUND OFF** button | Toggles global mute |
| **SFX** slider | Controls all SFX volume (0–100) |
| **BGM** slider | Controls BGM volume (0–100) |

These bind to `toggleAudioMute()` and `setAudioVolume(channel, value)` in `js/engine.js`, both exposed on `window`.
