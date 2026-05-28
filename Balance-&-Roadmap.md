# Balance & Roadmap

This page tracks balance philosophy, current development phases, and the planned path toward a fully testable simulation.

---

## Balance Philosophy

ArcheSpheres is built around spectacle from simple rules: elastic motion, rotating weapon arcs, ranged pressure, impact bursts, and class-specific ability spikes. Balance targets keep the game feeling expressive and readable rather than producing random or unfair outcomes.

### Working Balance Targets

| Target | Goal |
|--------|------|
| Win rate spread | No single class should dominate across large sample sizes |
| Hard counters | Hard-counter matchups should exist but not be near-unwinnable |
| Match duration | Avoid both instant stomps and overly long stalemates |
| Ranged safety | Ranged classes should trade survivability for pressure — not get both for free |
| Ability impact | High-impact abilities should feel meaningful without deciding every match alone |

---

## Core Balance Questions

These are the questions that should drive balance analysis once simulation tooling is in place:

- Which spheres are overperforming across many seeds?
- Which matchups are too one-sided?
- Are ranged spheres too safe relative to melee spheres?
- Are abilities deciding matches too often or too rarely?
- Are specific mechanics (e.g. Barbarian Bloodlust reset, Whelpling growth) causing runaway wins?

---

## Balance Metrics (Planned)

### Match Outcome Metrics

- Win rate by class
- Win rate by matchup
- Mirror match stability
- Average match duration
- Shortest and longest match duration

### Combat Metrics

- Total damage dealt / taken
- Projectile hit rate
- Weapon hit rate
- Ability activation count and hit effectiveness
- Healing total
- Survivability time

### Control / Feel Metrics

- Stun frequency
- Knockback pressure
- Wall interaction frequency
- Time near target vs. kiting distance

---

## Development Roadmap

### ✅ Complete

- Core physics arena with elastic collisions and wall bounces
- 34 playable classes with unique weapons, passives, and active abilities
- Modular file split (data, weapons, entities, engine, UI, main)
- Per-sphere audio scaffolding with SFX and BGM volume controls
- Weapon clash audio and Wizard projectile audio wired
- Class picker with stat panels and ability descriptions

---

### Phase 1 — Audio Stability

- [ ] Verify mute / SFX / BGM controls behave correctly across browsers
- [ ] Add arena BGM asset and confirm playback lifecycle
- [ ] Wire `damage` SFX slot for more classes
- [ ] Wire `ability` SFX slot for more classes

---

### Phase 2 — Match Logging Foundation

Add structured output to every match for later analysis:

- [ ] Winner, loser, duration
- [ ] Total damage dealt/taken per class
- [ ] Weapon clashes, projectile hits, ability activations
- [ ] Death event with remaining HP of winner

---

### Phase 3 — Testing Ground

A dedicated sandbox/test mode within the game:

- [ ] Quick class selection without the full picker flow
- [ ] Restart, pause, and frame-step controls
- [ ] Seed input for repeatable runs
- [ ] Arena size and stat override inputs
- [ ] Live telemetry panel (real-time HP, speed, stacks, omega)

---

### Phase 4 — Automated Battles

Batch simulation support:

- [ ] Auto-run a set number of battles per matchup
- [ ] Round-robin testing across all class pairs
- [ ] Output summary results as JSON

---

### Phase 5 — Balance Data Storage

- [ ] Local JSON format for match result history
- [ ] Local JSON format for patch notes and baselines
- [ ] Folder structure under `balance/patches/` and `balance/results/`

---

### Phase 6 — AI-Assisted Analysis

Use structured match logs as input:

- [ ] Summarize win-rate outliers
- [ ] Identify likely overtuned/undertuned stats
- [ ] Draft human-readable patch note language

---

## Patch Workflow (Vision)

Once simulation tooling exists, the intended workflow for any balance change:

1. Choose a balance hypothesis
2. Change a small set of values in `js/data.js`
3. Run a simulation batch
4. Compare against the previous baseline
5. Record results and notes in the patch log
6. Keep or revert

### Patch Record Format

```
Patch Name:
Reason:
Changed Values:
Expected Outcome:
Simulation Summary:
Decision:
```

---

## Risks to Watch

| Risk | Notes |
|------|-------|
| Monolithic entity logic | `js/entities.js` is large; watch for coupling that makes tuning harder |
| Audio spreading | Keep audio calls centralized — avoid scattering them across many gameplay branches |
| No repeatable seeds | Until seeds are added, results aren't strictly reproducible |
| Hidden coupling | Battle flow and UI flow have some coupling — changes to one can affect the other |

---

## Session Resume

When continuing development in a new session:

```
Continue from PROJECT_ROADMAP.md, BALANCE_PLAN.md, and ARCHITECTURE_NOTES.md.
```
