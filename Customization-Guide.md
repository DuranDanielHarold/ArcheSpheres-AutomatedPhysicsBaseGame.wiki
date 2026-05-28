# Customization Guide

This page covers how to add a new class, wire audio, tune existing stats, and extend the project without breaking the load order.

---

## Tuning Existing Stats

All balance-relevant values live in `DEF` inside `js/data.js`. Edit values there — changes propagate automatically since other files read from `DEF` at runtime.

### Common Tuning Targets

| Property | Key | Effect of increasing |
|----------|-----|---------------------|
| Hit points | `hp` | More survivable |
| Damage | `dmg` | Higher weapon damage output |
| Armor | `arm` | Reduces physical damage taken |
| Magic defense | `magDef` | Reduces magic damage taken |
| Speed | `spd` | Moves faster |
| Spin (omega) | `om` | Weapon rotates faster; more frequent hit opportunities |
| Reach | `reach` | Weapon tip extends further |
| Tip radius | `tipR` | Larger weapon hit zone (as fraction of sphere radius) |
| Mass | `mass` | Heavier; harder to knock back, bigger collision impulse |
| Restitution | `rest` | How bouncy wall impacts feel |

**Damage formula reminder:**  
`finalDmg = tipSpeed * dmg * 0.010 + mass * 0.35 * 0.12`  
divided by `arm * 0.004 + 1`

---

## Adding a New Class

### Step 1 — Add stats to `DEF` in `js/data.js`

```js
const DEF = {
  // ... existing entries ...
  myclass: {
    label: 'MyClass',
    weapon: 'My Weapon Name',
    ab: 'Ability Name',
    color: '#rrggbb',
    dark: '#rrggbb',
    rim: '#rrggbb',
    out: '#rrggbb',
    wcol: '#rrggbb',
    wdrk: '#rrggbb',
    mass: 7,
    spd: 220,
    hp: 450,
    om: 5.5,
    dmg: 3.8,
    arm: 90,
    magDef: 35,
    rest: 0.70,
    reach: 3.0,
    tipR: 0.22,
    wt: 'myweapon',       // matches key in WEAPONS object
  },
};
```

### Step 2 — Add a role in `CLASS_ROLE`

```js
const CLASS_ROLE = {
  // ...
  myclass: 'FIGHTER',
};
```

Use an existing role key (`TANK`, `DUELIST`, `BRAWLER`, `ASSASSIN`, `RANGED`, etc.) or add a new one and give it a color in `ROLE_COLOR`.

### Step 3 — Add descriptions in `CLASS_DESC`

```js
const CLASS_DESC = {
  // ...
  myclass: {
    ability: 'Ability Name (N stacks) — Short description of what it does.',
    passive: 'Passive Name — Short description of the passive effect.',
  },
};
```

### Step 4 — Set the stack threshold in `STACK_THRESHOLD`

```js
const STACK_THRESHOLD = {
  // ...
  myclass: 3,
};
```

### Step 5 — Add audio slots in `SPHERE_AUDIO`

```js
const SPHERE_AUDIO = {
  // ...
  myclass: {
    weaponCollision: 'audio/myclass/weaponCollision.wav',
    damage: '',
    ability: '',
  },
};
```

### Step 6 — Add a weapon draw function in `js/weapons.js`

```js
const WEAPONS = {
  // ...
  myweapon(ctx, r, d, s) {
    // ctx is translated to sphere center and rotated to sphere.angle
    // Draw your weapon using r (radius) as the size unit
    ctx.fillStyle = d.wcol;
    ctx.fillRect(r * 0.8, -r * 0.06, r * 2.0, r * 0.12);
    // ...
  },
};
```

### Step 7 — Add ability logic in `js/entities.js`

Inside `Sphere._checkAbilityTrigger()`, add a `case` for your class key:

```js
case 'myclass':
  if (this.stacks >= 3) {
    this.stacks = 0;
    // your ability logic here
    spawnBurst(this.x, this.y, this.d.rim, this.d.color, 18);
  }
  break;
```

For passive behavior that runs every frame, add a `case` inside `Sphere._passiveAbility(dt)`.

---

## Modifying the Stack Threshold

Change the number in `STACK_THRESHOLD` for that class key. If the display threshold (when the glowing ring appears) should differ from the trigger threshold, also update `STACK_DISPLAY_THRESHOLD`.

---

## Adding Audio for a New Slot Type

If you want to add a slot beyond `weaponCollision`, `damage`, `ability`, `projectileThrow`, and `projectileHit`:

1. Add the slot key and path to `SPHERE_AUDIO[yourClass]`.
2. Add a base volume for it in `AUDIO_VOLUMES.default`.
3. Call `_playSphereAudio(key, 'yourSlot')` at the right point in `js/engine.js` or `js/entities.js`.

---

## Adding a New Projectile

1. Create a class in `js/entities.js` with `update(dt)` and `draw()` methods, following the pattern of existing projectiles.
2. Push an instance into the `projectiles` array from within `Sphere._checkAbilityTrigger()` or `Sphere._passiveAbility(dt)`.
3. The main loop in `js/engine.js` calls `update` and `draw` on all `projectiles` and filters out `alive === false` entries each frame.

---

## Adding a Terrain Zone

1. Create a class with `update(dt)` and `draw()`.
2. Push instances into the appropriate global array:
   - `slowZones` — for `SlowZone`-style entities
   - `thornPatches` — for `ThornPatch` / `FireBreathZone` style entities
   - `miasmaClouds` — for `LingeringMiasma` style entities
   - `noiseTraps` — for `NoiseTrap` / `VoidTear` style entities
3. The main loop already processes and filters each of these arrays.

---

## Adding a New JS File

1. Create the file in `js/`.
2. Add a `<script src="js/yourfile.js"></script>` tag in `index.html` in the correct dependency position.
3. Update the comment block in `index.html` that documents the load order.

---

## Privacy and Safety Reminders

- Do not commit `.env` files, API keys, or local machine paths.
- Audio assets committed to the repository should be files you have permission to use, modify, and distribute.
- The game executes entirely in the browser — no data is sent anywhere by default.

See [PRIVACY.md](../blob/main/PRIVACY.md) in the repository for the full privacy statement.
