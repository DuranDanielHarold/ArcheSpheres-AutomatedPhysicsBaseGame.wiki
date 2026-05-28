# Gameplay Mechanics

This page covers the core systems that drive ArcheSpheres — physics, combat, damage types, status effects, and the stack/ability system.

---

## Physics

### Movement

Every sphere moves in a continuous physics simulation. Key properties from `DEF` in `js/data.js`:

| Property | Key | Effect |
|----------|-----|--------|
| Speed | `spd` | Target movement speed in pixels/second |
| Mass | `mass` | Affects collision impulse and knockback resistance |
| Restitution | `rest` | Bounciness on wall impact (higher = livelier) |

Spheres are subject to constant **gravity** (`GRAVITY = 200`) which pulls them downward each frame. Wall bounces multiply the outgoing velocity by **`WALL_REST = 1.30`**, meaning each bounce actually accelerates the sphere slightly — building speed over time.

### Collision Resolution

Body collisions between spheres run in `resolveAll()` in `js/engine.js`. The resolution:

1. Calculates relative velocity along the collision normal.
2. Applies an elastic impulse using each sphere's mass.
3. Separates overlapping spheres by pushing them apart proportionally to their masses.

Certain states bypass body collisions:
- **Ghost/Vampire swarm mode** — the Vampire becomes `untargetable`; bodies pass through.
- **Dragoon's Wyrm's Descent** — the Dragoon is airborne and skips all collision.

### Weapon Arcs

Each sphere has a rotating weapon arm at angle `this.angle`. The angle advances each frame by `omegaCur` (current angular velocity). Weapon hit detection samples multiple points along the blade arc (`getBladePoints()`), checking if any point overlaps the enemy's radius plus the weapon's tip radius (`tipR`).

---

## Combat

### Weapon Hits

A weapon hit triggers when a blade point is within `enemy.radius + attacker.radius * tipR`. Key rules:

- `hasHitThisSwing` prevents double-hits on the same pass. It resets when the blade exits the target.
- On hit, spin reverses (`omegaCur *= -1`) and an angular impulse is applied to the target.
- Damage = `tipSpeed * dmg * 0.010 + weaponWeight * 0.12`, then divided by armor.

### Weapon Clashes

When two weapons' blade points are close enough, a **clash** fires (`_weaponClash`). Both spheres' spins reverse, a brief CD (`weaponHitCD`) prevents re-triggering, and audio plays. Spark and impact particles spawn at the clash midpoint.

### Ranged Classes

Classes in `RANGED_KEYS` (`ranger`, `wizard`, `necromancer`, `sheriff`, `priest`, `bard`) fire projectiles passively from their weapon tip. Their melee weapon contact deals a blunt 35% of base damage only — they're not designed for weapon clash trades.

Ranged classes also run **kite behavior** (`_applyKite`): when an enemy enters a danger radius (~3.5× their own radius), they apply repulsion force to move away.

---

## Damage Types

| Type | Function | Reduced By |
|------|----------|-----------|
| Physical | `receiveDamage(dmg)` | `arm` (armor) |
| Magic | `receiveMagicDamage(dmg)` | `magDef` (magic defense) |
| True | Direct `hp` subtraction | Nothing |

**Armor formula:** `finalDmg = rawDmg / (arm * 0.004 + 1)`

**Magic defense formula:** `finalDmg = rawDmg / (magDef * 0.004 + 1)`

---

## Status Effects

| Effect | Source | Mechanic |
|--------|--------|---------|
| **Burning** 🔥 | Wizard Fire rod, Whelpling, Inquisitor | 2 true dmg per tick (interval varies by source) |
| **Electrified** ⚡ | Wizard Lightning rod | −1 enemy DMG for 1s |
| **Water Slow** 💧 | Wizard Water rod | Stacks to 2; up to 70% speed reduction |
| **Stunned** 🌍 | Wizard Earth rod | Near-freeze for 0.3s |
| **Bleed** | Rogue Hemorrhage | 0.5s ticks, 18% Rogue DMG per stack (max 3) |
| **Wound** | Necromancer, Scythe | Halves all healing received |
| **Death Mark** | Necromancer ability | 7 delayed true damage ticks |
| **Bola Root** | Sheriff ability | 1s immobilization, gravity suspended |
| **Corrosion** | Alchemist passive | Strips 5 ARM per stack (max 6) |
| **Virulence** | Plague Doc ability | Infected enemies leave Toxic Smears on wall impact |
| **Discord** | Bard NoiseTrap | Zeroes enemy spin for 2s; silences ranged fire rate |
| **Blinded** | Alchemist yellow vial | 30% miss chance on attacks |

---

## The Stack System

Every class has a **stack counter** that increases by 1 on each weapon hit (Druid gains 2 per hit). When the counter reaches the class's **stack threshold**, the active ability fires automatically and the counter resets to 0.

Stack thresholds vary by class — from 2 (Trickster, Guardian) to 8 (Priest). The threshold for each class is defined in `STACK_THRESHOLD` in `js/data.js` and retrieved via `getStackThreshold(key)`.

The ability bar in the HUD shows current stacks as a progress bar. Pips below the sphere body show individual stacks during a match.

### Hit Buff

Every successful weapon hit also triggers `_applyHitBuff()`, which permanently applies tiny micro-increments to the attacking sphere's DMG, ARM, and omega — rewarding sustained aggression across the entire match.

---

## Projectiles

| Projectile | Owner | Key Behavior |
|-----------|-------|-------------|
| `FlameBolt` | Wizard | Elemental — behavior changes with active rod type |
| `Arrow` | Ranger | Applies momentum knockback; crits scale with missing HP |
| `SkullOrb` | Necromancer | Applies Death Mark + Wound on hit |
| `HolyOrb` | Priest | Homing after 0.18s; can buff allies on contact |
| `SheriffBullet` | Sheriff | Rapid-fire, high armor penetration |
| `PiercingBullet` | Sheriff (ability) | True-damage follow-up after Bola root |
| `Bola` | Sheriff (ability) | Roots target; triggers piercing shot sequence |
| `GrapplingHook` | Pirate (ability) | Pulls target toward Pirate |
| `Shuriken` | Ninja (passive) | Fired on wall bounce; 3- or 4-pointed |
| `SonicProjectile` | Bard (ability) | Accelerates ×1.3 per wall bounce; max speed 1100 |
| `RiptideBolt` | Tidecaller (ability) | Yanks target to nearest wall |
| `BreathFlame` | Whelpling (ability) | Short-range cone; leaves lingering FireBreathZone |
| `AlchemyFlask` | Alchemist (ability) | Arcs in projectile motion; shatters into LingeringMiasma |
| `BoneArrow` | Skeleton | Fires from necromancer-summoned skeletons |

---

## Terrain Entities

| Entity | Triggers | Effect |
|--------|---------|--------|
| `SlowZone` | Templar ability | Reduces velocity of enemies inside each frame |
| `ThornPatch` | Druid ability | Near-freezes and deals DMG DoT inside |
| `LingeringMiasma` | Alchemist ability | Three vial types: Poison, Melt, Burn |
| `FireBreathZone` | Whelpling ability | Burning zone with anti-stack protection (0.45s CD per target) |
| `VoidTear` | Voidwalker passive | Slows and deals magic damage when walked through |
| `SingularityZone` | Voidwalker ability | Draws enemies inward; tick damage |
| `NoiseTrap` | Bard passive | Zeroes spin; silences ranged fire rate |

---

## Skeletons

The Necromancer can summon **Skeletons** after completing a full Death Mark sequence (7 ticks). Skeletons are independent entities that:

- Wander the arena at high speed with random direction nudges.
- Randomly carry one of five weapons: Bow, Sword, Spear, Hammer, or Axe.
- Bow skeletons fire `BoneArrow` projectiles.
- Survive for 18 seconds or until their 150 HP is depleted.
- Do not attack the Necromancer that summoned them.

---

## Low-HP Buff

When any sphere drops below 30% HP for the first time, it receives a permanent **low-HP buff** (`_applyLowHpBuff`):

- DMG, ARM, omega, and speed all multiply by **1.17×**.
- An orange pulsing ring appears around the sphere.
- Stats update visually in the HUD.

This is a comeback mechanic that keeps losing spheres relevant.

---

## Win Condition

The game checks for a winner each frame in the main `loop()`. When fewer than two distinct factions have living, non-dying spheres, the match ends. The winner overlay shows the surviving class and offers rematch (tap) or repick (long press).
