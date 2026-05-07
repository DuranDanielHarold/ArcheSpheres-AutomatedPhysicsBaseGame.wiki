<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ArcheSpheres Wiki — Automated Physics Base Game</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&family=VT323&family=Inter:wght@400;500;600&display=swap');

:root {
  --bg: #0d1117;
  --bg2: #111a2e;
  --bg3: #1a2340;
  --border: #1e2e45;
  --gold: #e8b430;
  --goldd: #8a6000;
  --goldl: #f0c040;
  --text: #ccddf0;
  --muted: #5a7090;
  --red: #ff5533;
  --blue: #88ccff;
  --green: #88cc44;
  --purple: #cc88ff;
  --cyan: #44ccff;
  --orange: #ff8844;
}

* { margin:0; padding:0; box-sizing:border-box; }
html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  line-height: 1.6;
}

/* ── LAYOUT ── */
.layout { display: flex; min-height: 100vh; }

nav {
  width: 260px;
  flex-shrink: 0;
  background: var(--bg2);
  border-right: 2px solid var(--border);
  position: sticky;
  top: 0;
  height: 100vh;
  overflow-y: auto;
  padding: 16px 0;
}

nav::-webkit-scrollbar { width: 4px; }
nav::-webkit-scrollbar-thumb { background: var(--border); }

main {
  flex: 1;
  max-width: 960px;
  padding: 40px 48px;
  overflow-x: hidden;
}

/* ── NAV ── */
.nav-logo {
  font-family: 'Press Start 2P', monospace;
  font-size: 8px;
  color: var(--gold);
  padding: 0 16px 16px;
  border-bottom: 1px solid var(--border);
  margin-bottom: 12px;
  line-height: 1.8;
}
.nav-logo span { color: #ff5533; }

.nav-section { padding: 4px 16px; }
.nav-section-label {
  font-family: 'Press Start 2P', monospace;
  font-size: 6px;
  color: var(--goldd);
  text-transform: uppercase;
  letter-spacing: 1px;
  margin: 12px 0 4px;
}
.nav-link {
  display: block;
  color: var(--muted);
  text-decoration: none;
  font-family: 'VT323', monospace;
  font-size: 15px;
  padding: 2px 8px;
  border-radius: 2px;
  transition: all 0.15s;
}
.nav-link:hover { color: var(--gold); background: rgba(232,180,48,0.08); }
.nav-role { display: inline-block; width: 10px; height: 10px; border-radius: 50%; margin-right: 5px; vertical-align: middle; }

/* ── HEADINGS ── */
h1 {
  font-family: 'Press Start 2P', monospace;
  font-size: 16px;
  color: var(--gold);
  letter-spacing: 1px;
  margin-bottom: 12px;
  line-height: 1.6;
}
h2 {
  font-family: 'Press Start 2P', monospace;
  font-size: 10px;
  color: var(--goldl);
  margin: 40px 0 16px;
  padding-bottom: 8px;
  border-bottom: 2px solid var(--border);
  letter-spacing: 1px;
}
h3 {
  font-family: 'VT323', monospace;
  font-size: 20px;
  color: var(--text);
  margin: 24px 0 8px;
}
h4 {
  font-family: 'Press Start 2P', monospace;
  font-size: 7px;
  color: var(--muted);
  text-transform: uppercase;
  letter-spacing: 1px;
  margin: 16px 0 6px;
}

/* ── HERO ── */
.hero {
  background: linear-gradient(135deg, #111a2e 0%, #0d1520 60%, #1a0d00 100%);
  border: 2px solid var(--goldd);
  padding: 32px;
  margin-bottom: 32px;
  position: relative;
  overflow: hidden;
}
.hero::before {
  content: '⚔';
  position: absolute;
  right: 24px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 80px;
  opacity: 0.06;
}
.hero p { color: var(--muted); max-width: 600px; }
.badge {
  display: inline-block;
  background: var(--bg3);
  border: 1px solid var(--border);
  color: var(--muted);
  font-family: 'VT323', monospace;
  font-size: 14px;
  padding: 2px 8px;
  margin: 4px 3px 0 0;
}
.badge.gold { border-color: var(--goldd); color: var(--gold); }

/* ── CARDS ── */
.class-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 12px;
  margin-top: 16px;
}

.class-card {
  background: var(--bg2);
  border: 2px solid var(--border);
  padding: 16px;
  transition: border-color 0.15s;
}
.class-card:hover { border-color: var(--goldd); }

.class-header {
  display: flex;
  align-items: center;
  gap: 10px;
  margin-bottom: 10px;
}
.class-dot {
  width: 18px;
  height: 18px;
  border-radius: 50%;
  flex-shrink: 0;
  border: 2px solid rgba(255,255,255,0.15);
}
.class-name {
  font-family: 'Press Start 2P', monospace;
  font-size: 7px;
  color: var(--text);
}
.class-weapon {
  font-family: 'VT323', monospace;
  font-size: 13px;
  color: var(--muted);
  margin-top: 1px;
}
.role-tag {
  font-family: 'VT323', monospace;
  font-size: 12px;
  padding: 1px 6px;
  border: 1px solid;
  border-radius: 2px;
  margin-left: auto;
  white-space: nowrap;
}

.stat-row {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
  margin-bottom: 8px;
}
.stat-chip {
  font-family: 'VT323', monospace;
  font-size: 13px;
  background: var(--bg3);
  padding: 1px 6px;
  color: #8899bb;
}
.stat-chip span { color: var(--text); }

.ability-block {
  background: rgba(80,30,120,0.15);
  border-left: 3px solid #9c27b0;
  padding: 6px 10px;
  margin-bottom: 6px;
}
.ability-block .label {
  font-family: 'Press Start 2P', monospace;
  font-size: 5.5px;
  color: var(--purple);
  margin-bottom: 4px;
}
.ability-block p {
  font-family: 'VT323', monospace;
  font-size: 14px;
  color: #b0a0d0;
  line-height: 1.35;
}

.passive-block {
  background: rgba(20,80,20,0.15);
  border-left: 3px solid #2e7d32;
  padding: 6px 10px;
}
.passive-block .label {
  font-family: 'Press Start 2P', monospace;
  font-size: 5.5px;
  color: var(--green);
  margin-bottom: 4px;
}
.passive-block p {
  font-family: 'VT323', monospace;
  font-size: 14px;
  color: #90b090;
  line-height: 1.35;
}

/* ── STAT BARS ── */
.stat-bar-row { margin-bottom: 5px; }
.stat-bar-labels { display: flex; justify-content: space-between; margin-bottom: 2px; }
.stat-bar-label { font-family: 'VT323', monospace; font-size: 13px; color: var(--muted); }
.stat-bar-val { font-family: 'VT323', monospace; font-size: 13px; color: var(--text); }
.stat-bar { height: 4px; background: var(--bg3); }
.stat-bar-fill { height: 100%; }

/* ── INFO BOXES ── */
.info-box {
  background: var(--bg2);
  border: 2px solid var(--border);
  padding: 20px 24px;
  margin: 16px 0;
}
.info-box.tip { border-color: #1e4a1e; background: rgba(20,80,20,0.1); }
.info-box.warn { border-color: #5a3000; background: rgba(90,40,0,0.1); }

.tip-label {
  font-family: 'Press Start 2P', monospace;
  font-size: 6px;
  color: var(--green);
  margin-bottom: 8px;
}
.warn-label {
  font-family: 'Press Start 2P', monospace;
  font-size: 6px;
  color: var(--orange);
  margin-bottom: 8px;
}

/* ── TABLE ── */
.wiki-table {
  width: 100%;
  border-collapse: collapse;
  font-family: 'VT323', monospace;
  font-size: 15px;
  margin: 16px 0;
}
.wiki-table th {
  font-family: 'Press Start 2P', monospace;
  font-size: 5.5px;
  color: var(--gold);
  background: var(--bg3);
  padding: 8px 10px;
  text-align: left;
  border-bottom: 2px solid var(--border);
}
.wiki-table td {
  padding: 6px 10px;
  border-bottom: 1px solid var(--border);
  color: var(--text);
}
.wiki-table tr:nth-child(even) td { background: rgba(255,255,255,0.02); }
.wiki-table tr:hover td { background: rgba(232,180,48,0.04); }

/* ── MECHANIC BLOCKS ── */
.mech-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 10px;
  margin-top: 12px;
}
.mech-card {
  background: var(--bg2);
  border: 1px solid var(--border);
  padding: 14px;
}
.mech-icon { font-size: 24px; margin-bottom: 6px; }
.mech-title {
  font-family: 'Press Start 2P', monospace;
  font-size: 6px;
  color: var(--gold);
  margin-bottom: 6px;
}
.mech-desc {
  font-family: 'VT323', monospace;
  font-size: 14px;
  color: var(--muted);
  line-height: 1.4;
}

/* ── DIVIDER ── */
hr {
  border: none;
  border-top: 1px solid var(--border);
  margin: 32px 0;
}

p { margin-bottom: 10px; color: var(--muted); }
strong { color: var(--text); }
code {
  font-family: 'VT323', monospace;
  font-size: 15px;
  background: var(--bg3);
  padding: 1px 5px;
  color: var(--cyan);
}

/* ── SECTION ANCHOR OFFSET ── */
section { scroll-margin-top: 20px; }

/* ── RESPONSIVE ── */
@media (max-width: 768px) {
  nav { display: none; }
  main { padding: 20px 16px; }
  .class-grid { grid-template-columns: 1fr; }
}
</style>
</head>
<body>
<div class="layout">

<!-- ═══════════════ SIDEBAR NAV ═══════════════ -->
<nav>
  <div class="nav-logo">⚔ ARCHE<span>SPHERES</span><br>WIKI</div>
  <div class="nav-section">
    <div class="nav-section-label">Getting Started</div>
    <a class="nav-link" href="#overview">▸ Overview</a>
    <a class="nav-link" href="#how-to-play">▸ How to Play</a>
    <a class="nav-link" href="#physics">▸ Physics Engine</a>
    <a class="nav-link" href="#stats">▸ Stats Reference</a>
    <a class="nav-link" href="#stacks">▸ Stack System</a>
    <a class="nav-link" href="#status-effects">▸ Status Effects</a>
  </div>
  <div class="nav-section">
    <div class="nav-section-label">Classes — Tank</div>
    <a class="nav-link" href="#knight"><span class="nav-role" style="background:#b0bec8"></span>Knight</a>
    <a class="nav-link" href="#templar"><span class="nav-role" style="background:#daa520"></span>Templar</a>
    <a class="nav-link" href="#golem"><span class="nav-role" style="background:#607d8b"></span>Golem</a>
    <a class="nav-link" href="#guardian"><span class="nav-role" style="background:#37474f"></span>Guardian</a>
  </div>
  <div class="nav-section">
    <div class="nav-section-label">Classes — Duelist / Brawler</div>
    <a class="nav-link" href="#samurai"><span class="nav-role" style="background:#5a0f18"></span>Samurai</a>
    <a class="nav-link" href="#viking"><span class="nav-role" style="background:#3a5070"></span>Viking</a>
    <a class="nav-link" href="#barbarian"><span class="nav-role" style="background:#7a2800"></span>Barbarian</a>
    <a class="nav-link" href="#berserker"><span class="nav-role" style="background:#8b0000"></span>Berserker</a>
    <a class="nav-link" href="#warlord"><span class="nav-role" style="background:#5d4037"></span>Warlord</a>
    <a class="nav-link" href="#phoenix"><span class="nav-role" style="background:#e65100"></span>Phoenix</a>
    <a class="nav-link" href="#monk"><span class="nav-role" style="background:#c8a870"></span>Monk</a>
    <a class="nav-link" href="#crusader"><span class="nav-role" style="background:#c8b870"></span>Crusader</a>
  </div>
  <div class="nav-section">
    <div class="nav-section-label">Classes — Assassin / Skirmish</div>
    <a class="nav-link" href="#ninja"><span class="nav-role" style="background:#1a1a2e"></span>Ninja</a>
    <a class="nav-link" href="#rogue"><span class="nav-role" style="background:#2c3e50"></span>Rogue</a>
    <a class="nav-link" href="#pirate"><span class="nav-role" style="background:#3e2723"></span>Pirate</a>
    <a class="nav-link" href="#trickster"><span class="nav-role" style="background:#00bcd4"></span>Trickster</a>
    <a class="nav-link" href="#vampire"><span class="nav-role" style="background:#1a0020"></span>Vampire</a>
  </div>
  <div class="nav-section">
    <div class="nav-section-label">Classes — Ranged</div>
    <a class="nav-link" href="#wizard"><span class="nav-role" style="background:#4a0080"></span>Wizard</a>
    <a class="nav-link" href="#ranger"><span class="nav-role" style="background:#2d5a1b"></span>Ranger</a>
    <a class="nav-link" href="#necromancer"><span class="nav-role" style="background:#1a0a2e"></span>Necromancer</a>
    <a class="nav-link" href="#sheriff"><span class="nav-role" style="background:#5c4a2a"></span>Sheriff</a>
    <a class="nav-link" href="#priest"><span class="nav-role" style="background:#e8e0d0"></span>Priest</a>
    <a class="nav-link" href="#bard"><span class="nav-role" style="background:#1a3a6e"></span>Bard</a>
  </div>
  <div class="nav-section">
    <div class="nav-section-label">Classes — Special</div>
    <a class="nav-link" href="#paladin"><span class="nav-role" style="background:#c0900a"></span>Paladin</a>
    <a class="nav-link" href="#druid"><span class="nav-role" style="background:#1b5e20"></span>Druid</a>
    <a class="nav-link" href="#inquisitor"><span class="nav-role" style="background:#2a0a00"></span>Inquisitor</a>
    <a class="nav-link" href="#alchemist"><span class="nav-role" style="background:#1a3a1a"></span>Alchemist</a>
    <a class="nav-link" href="#dragoon"><span class="nav-role" style="background:#1a2a3a"></span>Dragoon</a>
    <a class="nav-link" href="#plague"><span class="nav-role" style="background:#2a3a1a"></span>Plague Doc</a>
    <a class="nav-link" href="#tidecaller"><span class="nav-role" style="background:#0a2a4a"></span>Tidecaller</a>
    <a class="nav-link" href="#mimic"><span class="nav-role" style="background:#2a1a4a"></span>Mimic</a>
    <a class="nav-link" href="#stormbringer"><span class="nav-role" style="background:#1a1a3a"></span>Stormbringer</a>
    <a class="nav-link" href="#voidwalker"><span class="nav-role" style="background:#080808"></span>Void Walker</a>
    <a class="nav-link" href="#jester"><span class="nav-role" style="background:#e91e63"></span>Jester</a>
    <a class="nav-link" href="#whelpling"><span class="nav-role" style="background:#5a1010"></span>Whelpling</a>
  </div>
  <div class="nav-section">
    <div class="nav-section-label">Advanced</div>
    <a class="nav-link" href="#matchups">▸ Matchup Tips</a>
    <a class="nav-link" href="#changelog">▸ Version Notes</a>
  </div>
</nav>

<!-- ═══════════════ MAIN CONTENT ═══════════════ -->
<main>

<!-- ── HERO ── -->
<div class="hero">
  <h1>⚔ ARCHESPHERES<br>WIKI</h1>
  <p>Complete reference guide for ArcheSpheres — Automated Physics Base Game. Covers all 35 classes, abilities, passives, stats, physics mechanics, and advanced strategy.</p>
  <br>
  <div>
    <span class="badge gold">v43</span>
    <span class="badge">35 Classes</span>
    <span class="badge">Physics-Based Combat</span>
    <span class="badge">1v1 Arena</span>
    <span class="badge">Single File HTML</span>
  </div>
</div>

<!-- ═══════════════ OVERVIEW ═══════════════ -->
<section id="overview">
<h2>🎮 Overview</h2>
<p>ArcheSpheres is a single-file browser-based physics arena fighter. Two spheres — each representing a different class — are launched into a bounded arena where they bounce off walls, spin, and swing weapons at each other. Combat is fully automated: the spheres fight using their physics properties and AI behaviors. Your role is to pick the best class for the matchup.</p>

<div class="mech-grid">
  <div class="mech-card">
    <div class="mech-icon">🌀</div>
    <div class="mech-title">Physics-Driven</div>
    <div class="mech-desc">All movement, bouncing, and knockback is governed by a real-time physics engine with gravity, restitution, mass, and velocity.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">⚔</div>
    <div class="mech-title">Weapon Swings</div>
    <div class="mech-desc">Each sphere orbits a weapon arm. Hit detection uses the blade tip. Reach, tip radius, and spin speed all affect how often and how hard you land hits.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">⚡</div>
    <div class="mech-title">Ability System</div>
    <div class="mech-desc">Abilities charge via a stack system (hits scored). Once threshold is reached, the ability fires automatically.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">🏟</div>
    <div class="mech-title">Bounded Arena</div>
    <div class="mech-desc">Walls bounce spheres back with a 1.30× restitution boost, keeping combat perpetual. No ring-outs — damage is the only way to win.</div>
  </div>
</div>
</section>

<!-- ═══════════════ HOW TO PLAY ═══════════════ -->
<section id="how-to-play">
<h2>📖 How to Play</h2>

<h3>Starting a Match</h3>
<p>Open the HTML file in any modern browser. You'll see the <strong>Start Screen</strong> with 1v1 mode. Hit <strong>PICK FIGHTERS</strong> to open the class picker. Select a class for each side (RED and BLUE), then press <strong>FIGHT!</strong>. A 3-second countdown plays and then the battle begins automatically.</p>

<h3>Controls</h3>
<table class="wiki-table">
  <tr><th>Control</th><th>Action</th></tr>
  <tr><td>⏸ PAUSE</td><td>Freeze / resume the simulation</td></tr>
  <tr><td>⚔ REPICK</td><td>Return to class picker without losing selections</td></tr>
  <tr><td>Class dropdowns (top)</td><td>Change classes mid-match (auto-restarts)</td></tr>
  <tr><td>TAP on winner screen</td><td>Instantly start a new battle with same classes</td></tr>
</table>

<h3>Winning</h3>
<p>The first sphere to have its HP reach 0 loses. Damage is dealt when a weapon tip connects with the enemy sphere. Armor and magic defense reduce incoming physical and magic damage respectively.</p>

<h3>Picker Tips</h3>
<div class="info-box tip">
  <div class="tip-label">💡 TIP</div>
  <p style="color:var(--muted)">Toggle <strong>Detail Mode</strong> in the picker to see full stat bars for every class. Click a class card to see the full ability and passive descriptions in the right panel before committing.</p>
</div>
</section>

<!-- ═══════════════ PHYSICS ═══════════════ -->
<section id="physics">
<h2>⚙ Physics Engine</h2>

<p>The engine runs on a per-frame delta-time loop. Every sphere has velocity <code>(vx, vy)</code>, an angular spin <code>ω (omega)</code>, and a separate impact impulse vector <code>(impactVx, impactVy)</code> that decays rapidly. Gravity pulls all spheres downward at <strong>200 units/s²</strong>.</p>

<h3>Wall Bouncing</h3>
<p>When a sphere hits a wall, its perpendicular velocity component is reflected and multiplied by the wall restitution of <strong>1.30×</strong>. This means every wall bounce slightly accelerates the sphere — no sphere ever truly slows to a stop from bouncing alone.</p>

<h3>Collision & Knockback</h3>
<p>When two spheres collide body-to-body, momentum is exchanged based on mass. Heavier spheres absorb collision energy; lighter spheres get launched harder. Weapon hits apply a directional <code>applyImpact()</code> that bypasses mass — it's an instantaneous velocity burst.</p>

<div class="info-box">
  <h4>Key Physics Constants</h4>
  <table class="wiki-table" style="margin:8px 0 0">
    <tr><th>Constant</th><th>Value</th><th>Effect</th></tr>
    <tr><td>GRAVITY</td><td>200 units/s²</td><td>Downward acceleration on all spheres</td></tr>
    <tr><td>WALL_REST</td><td>1.30×</td><td>Speed multiplier on every wall bounce</td></tr>
    <tr><td>impactDecay</td><td>~0.04^dt</td><td>How fast impact impulse fades (very fast)</td></tr>
  </table>
</div>

<h3>Restitution (rest)</h3>
<p>Each class has a personal <strong>restitution</strong> stat (0.42–0.86). This governs how "bouncy" their body collision is. High restitution (Jester at 0.86, Berserker at 0.80) makes them ricochet off enemies. Low restitution (Golem at 0.42, Templar at 0.52) makes them absorb and stick.</p>

<h3>Weapon Hit Detection</h3>
<p>Hit detection samples multiple points along the weapon blade each frame. The <strong>tip</strong> of the weapon arm is located at: <code>sphere_center + angle_vector × radius × reach</code>. The tip has its own collision radius (<code>tipR × radius</code>) — wide tips (Golem 0.65, Berserker 0.55) land hits easily; narrow tips (Dragoon 0.10, Ranger 0.12) require precise angle alignment.</p>
</section>

<!-- ═══════════════ STATS REFERENCE ═══════════════ -->
<section id="stats">
<h2>📊 Stats Reference</h2>

<table class="wiki-table">
  <tr><th>Stat</th><th>Label</th><th>Description</th><th>Range</th></tr>
  <tr><td><code>hp</code></td><td>HP</td><td>Total hit points. Match ends when this hits 0.</td><td>180–580</td></tr>
  <tr><td><code>dmg</code></td><td>DMG</td><td>Base weapon damage per hit. Reduced by enemy ARM.</td><td>1.4–8.0</td></tr>
  <tr><td><code>arm</code></td><td>ARM</td><td>Physical armor. Reduces physical weapon damage.</td><td>0–180</td></tr>
  <tr><td><code>magDef</code></td><td>MDEF</td><td>Magic defense. Reduces magic/elemental damage.</td><td>0–70</td></tr>
  <tr><td><code>spd</code></td><td>SPD</td><td>Base movement speed in units/s.</td><td>155–310</td></tr>
  <tr><td><code>om</code></td><td>ω (SPIN)</td><td>Angular velocity of the weapon arm. Higher = faster swings.</td><td>3.0–13.0</td></tr>
  <tr><td><code>reach</code></td><td>REACH</td><td>Weapon arm length as a multiplier of sphere radius.</td><td>1.9–5.5</td></tr>
  <tr><td><code>tipR</code></td><td>TIP</td><td>Weapon tip hitbox radius (fraction of sphere radius). Larger = easier to land hits.</td><td>0.08–0.65</td></tr>
  <tr><td><code>mass</code></td><td>MASS</td><td>Physics mass. Affects collision impulse exchange and resistance to knockback.</td><td>4–16</td></tr>
  <tr><td><code>rest</code></td><td>REST</td><td>Body collision restitution. Higher = bouncier off enemies.</td><td>0.42–0.86</td></tr>
</table>

<h3>Damage Formula</h3>
<p>Physical damage received: <code>dmg × (1 / (arm × 0.004 + 1))</code>. At 0 ARM, damage is unmitigated. At 180 ARM (Knight), damage is reduced to ~58%. Magic damage uses <code>magDef</code> similarly. Some abilities deal <strong>true damage</strong> that bypasses all mitigation.</p>

<h3>Full Class Stats Table</h3>
<table class="wiki-table">
  <tr><th>Class</th><th>HP</th><th>DMG</th><th>ARM</th><th>MDEF</th><th>SPD</th><th>ω</th><th>REACH</th><th>MASS</th></tr>
  <tr><td>Knight</td><td>500</td><td>3.2</td><td>152</td><td>38</td><td>210</td><td>4.5</td><td>3.2</td><td>12</td></tr>
  <tr><td>Samurai</td><td>500</td><td>2.5</td><td>88</td><td>32</td><td>268</td><td>7.0</td><td>4.3</td><td>5.5</td></tr>
  <tr><td>Viking</td><td>500</td><td>4.8</td><td>120</td><td>35</td><td>220</td><td>4.5</td><td>2.6</td><td>8.5</td></tr>
  <tr><td>Barbarian</td><td>500</td><td>5.5</td><td>80</td><td>28</td><td>244</td><td>6.0</td><td>3.0</td><td>13</td></tr>
  <tr><td>Paladin</td><td>500</td><td>3.8</td><td>180</td><td>55</td><td>212</td><td>4.0</td><td>2.8</td><td>9</td></tr>
  <tr><td>Ninja</td><td>380</td><td>2.0</td><td>60</td><td>30</td><td>310</td><td>10.0</td><td>3.7</td><td>4</td></tr>
  <tr><td>Wizard</td><td>420</td><td>6.0</td><td>70</td><td>60</td><td>180</td><td>4.5</td><td>2.8</td><td>5</td></tr>
  <tr><td>Berserker</td><td>450</td><td>4.5</td><td>45</td><td>25</td><td>195</td><td>7.0</td><td>2.4</td><td>9</td></tr>
  <tr><td>Ranger</td><td>440</td><td>5.5</td><td>90</td><td>33</td><td>216</td><td>5.0</td><td>3.2</td><td>6</td></tr>
  <tr><td>Templar</td><td>380</td><td>3.2</td><td>100</td><td>28</td><td>196</td><td>3.8</td><td>2.2</td><td>9</td></tr>
  <tr><td>Rogue</td><td>360</td><td>2.8</td><td>55</td><td>28</td><td>290</td><td>10.5</td><td>2.0</td><td>4.5</td></tr>
  <tr><td>Warlord</td><td>580</td><td>8.0</td><td>140</td><td>40</td><td>200</td><td>4.2</td><td>3.4</td><td>16</td></tr>
  <tr><td>Druid</td><td>480</td><td>3.8</td><td>130</td><td>45</td><td>192</td><td>4.5</td><td>3.9</td><td>7</td></tr>
  <tr><td>Necromancer</td><td>450</td><td>6.2</td><td>85</td><td>55</td><td>196</td><td>5.5</td><td>4.1</td><td>6</td></tr>
  <tr><td>Pirate</td><td>520</td><td>4.4</td><td>95</td><td>30</td><td>240</td><td>8.0</td><td>2.9</td><td>7.5</td></tr>
  <tr><td>Jester</td><td>400</td><td>3.5</td><td>65</td><td>28</td><td>256</td><td>13.0</td><td>2.6</td><td>5</td></tr>
  <tr><td>Golem</td><td>480</td><td>5.5</td><td>120</td><td>30</td><td>155</td><td>3.0</td><td>1.9</td><td>12</td></tr>
  <tr><td>Phoenix</td><td>420</td><td>4.5</td><td>85</td><td>42</td><td>252</td><td>7.5</td><td>3.1</td><td>6.5</td></tr>
  <tr><td>Guardian</td><td>320</td><td>2.8</td><td>90</td><td>25</td><td>204</td><td>4.3</td><td>2.0</td><td>7</td></tr>
  <tr><td>Trickster</td><td>390</td><td>3.0</td><td>70</td><td>35</td><td>284</td><td>9.0</td><td>3.3</td><td>5</td></tr>
  <tr><td>Sheriff</td><td>460</td><td>5.0</td><td>88</td><td>30</td><td>235</td><td>5.5</td><td>3.0</td><td>6</td></tr>
  <tr><td>Priest</td><td>470</td><td>4.8</td><td>105</td><td>70</td><td>204</td><td>5.0</td><td>3.2</td><td>6.5</td></tr>
  <tr><td>Inquisitor</td><td>520</td><td>4.5</td><td>140</td><td>45</td><td>224</td><td>5.0</td><td>2.8</td><td>9</td></tr>
  <tr><td>Vampire</td><td>180</td><td>3.8</td><td>0</td><td>0</td><td>274</td><td>9.0</td><td>2.0</td><td>5.5</td></tr>
  <tr><td>Monk</td><td>360</td><td>1.4</td><td>32</td><td>18</td><td>260</td><td>11.0</td><td>2.7</td><td>5</td></tr>
  <tr><td>Alchemist</td><td>440</td><td>3.6</td><td>90</td><td>38</td><td>218</td><td>6.5</td><td>2.6</td><td>6</td></tr>
  <tr><td>Dragoon</td><td>520</td><td>3.5</td><td>75</td><td>60</td><td>195</td><td>5.0</td><td>5.5</td><td>8</td></tr>
  <tr><td>Bard</td><td>400</td><td>3.8</td><td>65</td><td>50</td><td>226</td><td>6.0</td><td>2.6</td><td>5</td></tr>
  <tr><td>Plague Doc</td><td>480</td><td>3.5</td><td>90</td><td>40</td><td>210</td><td>5.5</td><td>3.6</td><td>6</td></tr>
  <tr><td>Tidecaller</td><td>430</td><td>3.8</td><td>80</td><td>48</td><td>242</td><td>6.5</td><td>3.8</td><td>5.5</td></tr>
  <tr><td>Crusader</td><td>540</td><td>4.0</td><td>165</td><td>52</td><td>205</td><td>4.0</td><td>2.5</td><td>11</td></tr>
  <tr><td>Mimic</td><td>400</td><td>3.0</td><td>70</td><td>35</td><td>248</td><td>7.5</td><td>2.8</td><td>5</td></tr>
  <tr><td>Stormbringer</td><td>420</td><td>4.2</td><td>75</td><td>42</td><td>255</td><td>8.0</td><td>2.4</td><td>5.5</td></tr>
  <tr><td>Void Walker</td><td>450</td><td>4.5</td><td>85</td><td>50</td><td>228</td><td>6.0</td><td>3.0</td><td>6</td></tr>
  <tr><td>Whelpling</td><td>500</td><td>5.0</td><td>100</td><td>35</td><td>222</td><td>5.0</td><td>2.2</td><td>8</td></tr>
</table>
</section>

<!-- ═══════════════ STACK SYSTEM ═══════════════ -->
<section id="stacks">
<h2>⚡ Stack System</h2>
<p>Every class charges their ability by landing hits. Each weapon hit that deals damage calls <code>gainStack()</code>, adding 1 stack. When the threshold is reached, the ability fires automatically and stacks reset to 0.</p>

<table class="wiki-table">
  <tr><th>Stack Threshold</th><th>Classes</th></tr>
  <tr><td>2 stacks</td><td>Sheriff, Trickster</td></tr>
  <tr><td>3 stacks</td><td>Samurai, Barbarian, Rogue, Templar, Druid, Necromancer, Alchemist, Dragoon, Bard, Plague Doc, Tidecaller, Crusader, Mimic, Stormbringer, Void Walker, Whelpling, Vampire, Monk</td></tr>
  <tr><td>4 stacks</td><td>Wizard, Ranger</td></tr>
  <tr><td>5 stacks</td><td>Knight, Paladin, Ninja, Berserker, Warlord, Viking, Phoenix, Guardian, Pirate, Jester, Golem, Inquisitor</td></tr>
  <tr><td>8 stacks</td><td>Priest</td></tr>
</table>

<div class="info-box tip">
  <div class="tip-label">💡 TIP</div>
  <p style="color:var(--muted)">Low-stack classes (2–3) trigger abilities very frequently, making them feel ability-dependent. High-stack classes (5–8) have longer windows between abilities but are often stronger when they fire.</p>
</div>
</section>

<!-- ═══════════════ STATUS EFFECTS ═══════════════ -->
<section id="status-effects">
<h2>🔥 Status Effects</h2>

<div class="mech-grid">
  <div class="mech-card">
    <div class="mech-icon">🔥</div>
    <div class="mech-title">Burning</div>
    <div class="mech-desc">Deals periodic fire damage over time. Applied by Phoenix, Inquisitor's Pyre, Wizard (Fire rod), Whelpling's Firebreath, and Alchemist's Miasma.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">🩸</div>
    <div class="mech-title">Bleed</div>
    <div class="mech-desc">Rogue passive. Up to 3 stacks, each dealing 18% DMG every 0.5s for 1.8s. Refreshed on new hits.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">🐌</div>
    <div class="mech-title">Slowed</div>
    <div class="mech-desc">Velocity drained each frame. Applied by Templar's Slow Field, Wizard (Water rod), Alchemist's Miasma, Voidwalker tears, Bard traps.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">⚰</div>
    <div class="mech-title">Death Mark</div>
    <div class="mech-desc">Necromancer ability. Applies 7 delayed damage ticks at 0.7× projectile DMG each, every 0.6s.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">🧪</div>
    <div class="mech-title">Corrosion</div>
    <div class="mech-desc">Alchemist passive. Up to 6 stacks, each stripping 5 ARM. At 6 stacks, armor is fully dissolved.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">🤒</div>
    <div class="mech-title">Wound</div>
    <div class="mech-desc">Necromancer: halves all healing received. Applied by Skull Orbs and Soul Scythe.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">🔕</div>
    <div class="mech-title">Silenced</div>
    <div class="mech-desc">Bard's Noise Traps. Ranged enemies have fire rate reduced to 35% for 3s.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">🔗</div>
    <div class="mech-title">Rooted</div>
    <div class="mech-desc">Sheriff's Bola. Target is suspended (gravity disabled) for 1s.</div>
  </div>
  <div class="mech-card">
    <div class="mech-icon">🕳</div>
    <div class="mech-title">Virulence</div>
    <div class="mech-desc">Plague Doc ability. Infected enemies leave Toxic Smears on wall bounces for 4s, dealing DoT to anyone passing through.</div>
  </div>
</div>
</section>

<hr>
<h2 id="classes">⚔ Class Encyclopedia</h2>
<p>All 35 playable classes, sorted by role. Each entry includes full stats, ability description, and passive breakdown.</p>

<!-- ═══ KNIGHT ═══ -->
<section id="knight">
<div class="class-card" style="border-color:#506878; margin-top:20px;">
  <div class="class-header">
    <div class="class-dot" style="background:#b0bec8; box-shadow:0 0 8px #b0bec8aa"></div>
    <div>
      <div class="class-name">KNIGHT</div>
      <div class="class-weapon">⚔ Broadsword</div>
    </div>
    <span class="role-tag" style="color:#6080a8; border-color:#6080a8">TANK</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>500</span></div>
    <div class="stat-chip">DMG <span>3.2</span></div>
    <div class="stat-chip">ARM <span>152</span></div>
    <div class="stat-chip">SPD <span>210</span></div>
    <div class="stat-chip">ω <span>4.5</span></div>
    <div class="stat-chip">REACH <span>3.2</span></div>
    <div class="stat-chip">MASS <span>12</span></div>
  </div>
  <div class="ability-block">
    <div class="label">⚡ ABILITY — Shield Bubble (5 stacks)</div>
    <p>Grants full invincibility for 3.6s. During the bubble, spin doubles and damage output increases by 1.5×.</p>
  </div>
  <div class="passive-block">
    <div class="label">◈ PASSIVE — Stalwart</div>
    <p>Every weapon hit permanently stacks +0.6% DMG/ARM/SPIN (max 30 stacks). Encourages sustained aggressive play. Buff notified every 5 hits.</p>
  </div>
</div>
</section>

<!-- ═══ SAMURAI ═══ -->
<section id="samurai">
<div class="class-card" style="border-color:#8a1f28; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#5a0f18; box-shadow:0 0 8px #8a1f28aa"></div>
    <div><div class="class-name">SAMURAI</div><div class="class-weapon">⚔ Nodachi</div></div>
    <span class="role-tag" style="color:#c8a030; border-color:#c8a030">DUELIST</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>500</span></div><div class="stat-chip">DMG <span>2.5</span></div><div class="stat-chip">ARM <span>88</span></div><div class="stat-chip">SPD <span>268</span></div><div class="stat-chip">ω <span>7.0</span></div><div class="stat-chip">REACH <span>4.3</span></div><div class="stat-chip">MASS <span>5.5</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Spiral Rush (3 stacks)</div><p>Launches into a 1.2s spiral orbit around the enemy at 4× speed with 2.5× damage.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Iaijutsu</div><p>The first weapon hit after a spin-direction reversal deals 2× damage. 3s cooldown between procs. A pulsing silver ring shows when Iaijutsu is ready.</p></div>
</div>
</section>

<!-- ═══ VIKING ═══ -->
<section id="viking">
<div class="class-card" style="border-color:#3a5070; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#3a5070; box-shadow:0 0 8px #6080a8aa"></div>
    <div><div class="class-name">VIKING</div><div class="class-weapon">⚔ Battle Axe</div></div>
    <span class="role-tag" style="color:#b04010; border-color:#b04010">BRAWLER</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>500</span></div><div class="stat-chip">DMG <span>4.8</span></div><div class="stat-chip">ARM <span>120</span></div><div class="stat-chip">SPD <span>220</span></div><div class="stat-chip">ω <span>4.5</span></div><div class="stat-chip">REACH <span>2.6</span></div><div class="stat-chip">TIP <span>0.45 wide</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Rage Spin (passive stacks)</div><p>Each hit builds rage, increasing spin speed (+4.0ω max) and damage (up to 1.4×). Rage decays if no hit lands for 2.5s.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Battle Axe tip radius is large (0.45) — hits connect even at slight angles. Rage resets decay timer on every hit.</p></div>
</div>
</section>

<!-- ═══ BARBARIAN ═══ -->
<section id="barbarian">
<div class="class-card" style="border-color:#7a2800; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#7a2800; box-shadow:0 0 8px #b04010aa"></div>
    <div><div class="class-name">BARBARIAN</div><div class="class-weapon">⚔ Skull Flail</div></div>
    <span class="role-tag" style="color:#8b2000; border-color:#8b2000">BRUISER</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>500</span></div><div class="stat-chip">DMG <span>5.5</span></div><div class="stat-chip">ARM <span>80</span></div><div class="stat-chip">SPD <span>244</span></div><div class="stat-chip">ω <span>6.0</span></div><div class="stat-chip">MASS <span>13</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Ram Charge (3 stacks)</div><p>Blasts toward the nearest enemy at 3.5× speed for 0.7s with 2× damage. Direction locks on target at cast.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Bloodlust</div><p>Each landed hit adds +6 speed (max +60). Speed decays at 4/s when not hitting. Taking any damage resets all stacks. Punishes passivity but shatters on being touched.</p></div>
</div>
</section>

<!-- ═══ PALADIN ═══ -->
<section id="paladin">
<div class="class-card" style="border-color:#806000; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#c0900a; box-shadow:0 0 8px #f0c040aa"></div>
    <div><div class="class-name">PALADIN</div><div class="class-weapon">⚔ Holy Morningstar</div></div>
    <span class="role-tag" style="color:#c8a000; border-color:#c8a000">SUPPORT</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>500</span></div><div class="stat-chip">DMG <span>3.8</span></div><div class="stat-chip">ARM <span>180</span></div><div class="stat-chip">MDEF <span>55</span></div><div class="stat-chip">SPD <span>212</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Sacred Wrath (5 stacks)</div><p>3.5s aura dealing 5 dmg/sec to nearby enemies with 1.4× weapon damage. After expiry, briefly slowed to 75% speed for 0.5s.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Holy Pulse</div><p>Every 3s: heals 8 HP, fires a 12-damage radial blast, and builds a stack toward Sacred Wrath.</p></div>
</div>
</section>

<!-- ═══ NINJA ═══ -->
<section id="ninja">
<div class="class-card" style="border-color:#050510; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#1a1a2e; box-shadow:0 0 8px #9b59b6aa"></div>
    <div><div class="class-name">NINJA</div><div class="class-weapon">⚔ Kusarigama</div></div>
    <span class="role-tag" style="color:#9b59b6; border-color:#9b59b6">ASSASSIN</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>380</span></div><div class="stat-chip">DMG <span>2.0</span></div><div class="stat-chip">SPD <span>310 🏃 fastest</span></div><div class="stat-chip">ω <span>10.0</span></div><div class="stat-chip">REACH <span>3.7</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Blink Strike (5 stacks)</div><p>Teleports instantly behind the enemy with a burst of particles.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Shadow Step</div><p>On wall bounce (8s CD), fires 2 shurikens toward the enemy and briefly becomes untargetable for 0.35s. Purple dashed ring marks the active dodge window.</p></div>
</div>
</section>

<!-- ═══ WIZARD ═══ -->
<section id="wizard">
<div class="class-card" style="border-color:#4a0080; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#4a0080; box-shadow:0 0 8px #cc88ffaa"></div>
    <div><div class="class-name">WIZARD</div><div class="class-weapon">◎ Arcane Orb (Ranged)</div></div>
    <span class="role-tag" style="color:#2a8a8a; border-color:#2a8a8a">RANGED</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>420</span></div><div class="stat-chip">DMG <span>6.0</span></div><div class="stat-chip">MDEF <span>60</span></div><div class="stat-chip">SPD <span>180</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Rod Cycle (4 stacks)</div><p>Advances to the next elemental rod for 8s. Cycle: ⚡Lightning (−1 enemy DMG) → 🔥Fire (3 true dmg/tick) → 💧Water (35% slow stacking) → 🌀Wind (heavy knockback) → 🌍Earth (0.3s stun + massive knockback).</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Continuously fires elemental bolts. Wind rod boosts own speed and spin while active. Kites away from enemies.</p></div>
</div>
</section>

<!-- ═══ BERSERKER ═══ -->
<section id="berserker">
<div class="class-card" style="border-color:#8b0000; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#8b0000; box-shadow:0 0 8px #ff4444aa"></div>
    <div><div class="class-name">BERSERKER</div><div class="class-weapon">⚔ Blood Maul</div></div>
    <span class="role-tag" style="color:#8b0000; border-color:#8b0000">JUGGERNAUT</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>450</span></div><div class="stat-chip">DMG <span>4.5</span></div><div class="stat-chip">ARM <span>45</span></div><div class="stat-chip">ω <span>7.0</span></div><div class="stat-chip">TIP <span>0.55 very wide</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Orbit Frenzy (5 stacks)</div><p>Locks onto enemy and orbits at 3× speed for 2.5s with 1.1× damage boost.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Iron Will</div><p>When HP drops below 40%, automatically triggers 0.8s of full knockback immunity (red pulsing shield). 6s cooldown. Lets the Berserker keep swinging at death's door.</p></div>
</div>
</section>

<!-- ═══ RANGER ═══ -->
<section id="ranger">
<div class="class-card" style="border-color:#2d5a1b; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#2d5a1b; box-shadow:0 0 8px #88cc44aa"></div>
    <div><div class="class-name">RANGER</div><div class="class-weapon">◎ Longbow (Ranged)</div></div>
    <span class="role-tag" style="color:#2a8a8a; border-color:#2a8a8a">RANGED</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>440</span></div><div class="stat-chip">DMG <span>5.5</span></div><div class="stat-chip">ARM <span>90</span></div><div class="stat-chip">SPD <span>216</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Volley Shot (4 stacks)</div><p>Fires 3 bursts of 5 spread arrows (center + 4 flanking) over 10s with +2 bonus damage each. Single shots suppressed during volley.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Continuously fires single arrows. Each arrow applies momentum to the target on hit. Kites away from close enemies.</p></div>
</div>
</section>

<!-- ═══ TEMPLAR ═══ -->
<section id="templar">
<div class="class-card" style="border-color:#b8860b; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#daa520; box-shadow:0 0 8px #ffe680aa"></div>
    <div><div class="class-name">TEMPLAR</div><div class="class-weapon">⚔ Sacred Warhammer</div></div>
    <span class="role-tag" style="color:#6080a8; border-color:#6080a8">TANK</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>380</span></div><div class="stat-chip">ARM <span>100</span></div><div class="stat-chip">SPD <span>196</span></div><div class="stat-chip">REST <span>0.52 low</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Slow Field (3 stacks)</div><p>Drops a slow zone at current position for 3s with 2.5× sphere radius. Enemies inside are heavily decelerated. Templar spins 2× while active.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Immovable</div><p>All incoming collision knockback is halved. Combined with 65% physical damage reduction and high armor, the Templar is nearly impossible to bully off a position.</p></div>
</div>
</section>

<!-- ═══ ROGUE ═══ -->
<section id="rogue">
<div class="class-card" style="border-color:#2c3e50; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#2c3e50; box-shadow:0 0 8px #e74c3caa"></div>
    <div><div class="class-name">ROGUE</div><div class="class-weapon">⚔ Twin Daggers</div></div>
    <span class="role-tag" style="color:#9b59b6; border-color:#9b59b6">ASSASSIN</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>360</span></div><div class="stat-chip">DMG <span>2.8</span></div><div class="stat-chip">SPD <span>290</span></div><div class="stat-chip">ω <span>10.5 fastest melee</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Backstab (3 stacks)</div><p>Charges daggers for 3s with 3× damage on next hit. Spin direction reverses on activation.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Hemorrhage</div><p>Every weapon hit applies a Bleed stack on the target (max 3). Each stack deals 18% of Rogue's DMG every 0.5s for 1.8s, refreshed on new hits.</p></div>
</div>
</section>

<!-- ═══ WARLORD ═══ -->
<section id="warlord">
<div class="class-card" style="border-color:#5d4037; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#5d4037; box-shadow:0 0 8px #ff8a65aa"></div>
    <div><div class="class-name">WARLORD</div><div class="class-weapon">⚔ Doom Halberd</div></div>
    <span class="role-tag" style="color:#7a5030; border-color:#7a5030">FIGHTER</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>580 🏆 highest</span></div><div class="stat-chip">DMG <span>8.0 🏆 highest melee</span></div><div class="stat-chip">ARM <span>140</span></div><div class="stat-chip">REACH <span>3.4</span></div><div class="stat-chip">MASS <span>16 🏆 heaviest</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Earthquake (5 stacks)</div><p>Launches enemy with 320 impact force and deals 18 flat damage. Warlord gains 2× spin for 3s after.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Doom Halberd has the longest reach (3.4×) of all melee weapons. High mass amplifies collision physics — the Warlord is a sledgehammer.</p></div>
</div>
</section>

<!-- ═══ DRUID ═══ -->
<section id="druid">
<div class="class-card" style="border-color:#1b5e20; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#1b5e20; box-shadow:0 0 8px #69f0aeaa"></div>
    <div><div class="class-name">DRUID</div><div class="class-weapon">⚔ Thornwhip</div></div>
    <span class="role-tag" style="color:#1b6e20; border-color:#1b6e20">CONTROL</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>480</span></div><div class="stat-chip">ARM <span>130</span></div><div class="stat-chip">REACH <span>3.9</span></div><div class="stat-chip">MDEF <span>45</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Thorn Patch (3 stacks)</div><p>Drops a 4s thorn zone at current position. Enemies inside are near-frozen and take DoT every 0.8s based on Druid's DMG. Druid gains 2 stacks per hit for faster ramp.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Auto whip AoE every 4s hits all enemies in reach range for 0.4× DMG, building stacks passively.</p></div>
</div>
</section>

<!-- ═══ NECROMANCER ═══ -->
<section id="necromancer">
<div class="class-card" style="border-color:#1a0a2e; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#1a0a2e; box-shadow:0 0 8px #7c4dffaa"></div>
    <div><div class="class-name">NECROMANCER</div><div class="class-weapon">◎ Soul Scythe (Ranged)</div></div>
    <span class="role-tag" style="color:#2a8a8a; border-color:#2a8a8a">RANGED</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>450</span></div><div class="stat-chip">DMG <span>6.2</span></div><div class="stat-chip">MDEF <span>55</span></div><div class="stat-chip">REACH <span>4.1</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Death Mark (3 stacks)</div><p>Applies 7 delayed damage ticks (0.7× projectile DMG each, every 0.6s) to the nearest enemy.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Skull Orbs apply Death Mark + Wound (halves healing) on hit. Scythe applies Wound. Summons Skeletons after full mark sequences. Kites away from melee.</p></div>
</div>
</section>

<!-- ═══ PIRATE ═══ -->
<section id="pirate">
<div class="class-card" style="border-color:#3e2723; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#3e2723; box-shadow:0 0 8px #ff7043aa"></div>
    <div><div class="class-name">PIRATE</div><div class="class-weapon">⚔ Cutlass</div></div>
    <span class="role-tag" style="color:#5d4037; border-color:#5d4037">SKIRMISHER</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>520</span></div><div class="stat-chip">DMG <span>4.4</span></div><div class="stat-chip">SPD <span>240</span></div><div class="stat-chip">ω <span>8.0</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Boarding Action (3 stacks)</div><p>Fires a grappling hook that yanks the enemy toward the Pirate with 380 force, dealing 1.5× DMG on contact.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Sanguine Drain</div><p>While Draining (1+ stacks): heals 0.5 HP/sec and leeches 15% of melee damage dealt. Cutlass pulls enemies on hit rather than pushing them.</p></div>
</div>
</section>

<!-- ═══ JESTER ═══ -->
<section id="jester">
<div class="class-card" style="border-color:#880e4f; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#e91e63; box-shadow:0 0 8px #e91e63aa"></div>
    <div><div class="class-name">JESTER</div><div class="class-weapon">⚔ Jingle Flail</div></div>
    <span class="role-tag" style="color:#e91e63; border-color:#e91e63">CHAOS</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">ω <span>13.0 🏆 highest spin</span></div><div class="stat-chip">REST <span>0.86 bounciest</span></div><div class="stat-chip">SPD <span>256</span></div><div class="stat-chip">HP <span>400</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Chaos Lurch (3 stacks)</div><p>Fires in a completely random direction at 2.2× speed, reverses spin, and gains 2× damage for 1.5s.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Spin accelerates with stacks (up to 2.5× base spin). Higher speed = wider bell swing = more chaotic hit angles.</p></div>
</div>
</section>

<!-- ═══ GOLEM ═══ -->
<section id="golem">
<div class="class-card" style="border-color:#37474f; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#607d8b; box-shadow:0 0 8px #b0bec5aa"></div>
    <div><div class="class-name">GOLEM</div><div class="class-weapon">⚔ Stone Slab</div></div>
    <span class="role-tag" style="color:#6080a8; border-color:#6080a8">TANK</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">SPD <span>155 🐢 slowest</span></div><div class="stat-chip">DMG <span>5.5</span></div><div class="stat-chip">TIP <span>0.65 widest</span></div><div class="stat-chip">REST <span>0.42 lowest</span></div><div class="stat-chip">MASS <span>12</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Fortify (3+ stacks)</div><p>While fortified (3+ stacks held), gains 2× spin and up to 1.4× damage scaling with stacks.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Receives only 65% physical damage. Hardest hitting base melee (10.0 effective vs low ARM). Enormous mass makes it nearly immovable from collision.</p></div>
</div>
</section>

<!-- ═══ PHOENIX ═══ -->
<section id="phoenix">
<div class="class-card" style="border-color:#e65100; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#e65100; box-shadow:0 0 8px #ffcc02aa"></div>
    <div><div class="class-name">PHOENIX</div><div class="class-weapon">⚔ Flame Talon</div></div>
    <span class="role-tag" style="color:#7a5030; border-color:#7a5030">FIGHTER</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>420</span></div><div class="stat-chip">DMG <span>4.5</span></div><div class="stat-chip">SPD <span>252</span></div><div class="stat-chip">ω <span>7.5</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Rebirth (once per match)</div><p>When HP would reach 0, triggers automatically: restores to 35% HP and grants 1.2s of full invincibility with a burst of fire particles.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Flame Talons orbit visually. High base speed with moderate mass makes it a fast bruiser that can threaten lighter foes.</p></div>
</div>
</section>

<!-- ═══ GUARDIAN ═══ -->
<section id="guardian">
<div class="class-card" style="border-color:#37474f; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#37474f; box-shadow:0 0 8px #80cbc4aa"></div>
    <div><div class="class-name">GUARDIAN</div><div class="class-weapon">⚔ Tower Shield</div></div>
    <span class="role-tag" style="color:#6080a8; border-color:#6080a8">TANK</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>320</span></div><div class="stat-chip">ARM <span>90</span></div><div class="stat-chip">TIP <span>0.58 very wide</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Phalanx (2+ stacks)</div><p>While holding 2+ stacks: spin doubles, incoming knockback reduced by 30%, physical damage taken drops to 45%.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Tower Shield extends from both sides. Extremely high armor and low restitution — absorbs hits instead of deflecting them.</p></div>
</div>
</section>

<!-- ═══ TRICKSTER ═══ -->
<section id="trickster">
<div class="class-card" style="border-color:#006064; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#00bcd4; box-shadow:0 0 8px #00bcd4aa"></div>
    <div><div class="class-name">TRICKSTER</div><div class="class-weapon">⚔ Illusory Blade</div></div>
    <span class="role-tag" style="color:#00bcd4; border-color:#00bcd4">EVASION</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">SPD <span>284</span></div><div class="stat-chip">ω <span>9.0</span></div><div class="stat-chip">REST <span>0.80</span></div><div class="stat-chip">MASS <span>5</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Phase Out (2 stacks)</div><p>Turns semi-transparent, reverses direction at 1.4× speed, and grants 0.5s full invincibility.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Afterimage</div><p>Every Phase Out leaves a ghostly decoy at the departure point. The decoy lingers for 1.2s and absorbs the next weapon hit, flashing cyan and showing DECOY! on absorption.</p></div>
</div>
</section>

<!-- ═══ SHERIFF ═══ -->
<section id="sheriff">
<div class="class-card" style="border-color:#5c4a2a; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#5c4a2a; box-shadow:0 0 8px #d4a83aaa"></div>
    <div><div class="class-name">SHERIFF</div><div class="class-weapon">◎ .44 Magnum (Ranged)</div></div>
    <span class="role-tag" style="color:#2a8a8a; border-color:#2a8a8a">RANGED</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>460</span></div><div class="stat-chip">DMG <span>5.0</span></div><div class="stat-chip">SPD <span>235</span></div><div class="stat-chip">TIP <span>0.10 precise</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Bola & Buckshot (2 stacks)</div><p>Fires a bola that roots the target for 1s (gravity suspended). Immediately follows with a piercing gold laser dealing 30 true damage + armor penetration bonus.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Fires 6 rapid .44 rounds per cylinder (0.16s CD) then reloads for 1.8s. Reload smoke visible on cylinder. Kites away from melee.</p></div>
</div>
</section>

<!-- ═══ PRIEST ═══ -->
<section id="priest">
<div class="class-card" style="border-color:#888070; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#e8e0d0; box-shadow:0 0 8px #fff8e8aa"></div>
    <div><div class="class-name">PRIEST</div><div class="class-weapon">◎ Holy Censer (Ranged)</div></div>
    <span class="role-tag" style="color:#2a8a8a; border-color:#2a8a8a">RANGED</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>470</span></div><div class="stat-chip">MDEF <span>70 🏆 highest</span></div><div class="stat-chip">ARM <span>105</span></div><div class="stat-chip">Stacks <span>8 — slowest</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Benediction (8 stacks)</div><p>Fires 8 homing Holy Orbs in all directions. Orbs begin homing after 0.18s with sharp turn rate. Also grants +8 DMG for 10s.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE</div><p>Continuously fires fast homing Holy Orbs (every 0.35s). Enemy hits: deal magic damage and permanently reduce target MDEF by 5 (capped at −30). Builds shield stacks that absorb incoming damage.</p></div>
</div>
</section>

<!-- ═══ INQUISITOR ═══ -->
<section id="inquisitor">
<div class="class-card" style="border-color:#2a0a00; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#2a0a00; box-shadow:0 0 8px #ff6600aa"></div>
    <div><div class="class-name">INQUISITOR</div><div class="class-weapon">⚔ Branding Iron</div></div>
    <span class="role-tag" style="color:#cc3300; border-color:#cc3300">ZEALOT</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>520</span></div><div class="stat-chip">ARM <span>140</span></div><div class="stat-chip">MDEF <span>45</span></div><div class="stat-chip">SPD <span>224</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Heretic's Pyre (4 stacks)</div><p>Ignites a 4s burning aura around the Inquisitor. Enemies inside take heavy DoT every 0.4s. Armor grows by +8 every second the pyre burns.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Speed is Judgment</div><p>Damage scales with current movement speed. The faster the Inquisitor moves, the harder the Branding Iron burns. Also leaves scorching heat trails that briefly damage enemies who cross them.</p></div>
</div>
</section>

<!-- ═══ VAMPIRE ═══ -->
<section id="vampire">
<div class="class-card" style="border-color:#1a0020; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#1a0020; box-shadow:0 0 8px #cc0044aa"></div>
    <div><div class="class-name">VAMPIRE</div><div class="class-weapon">⚔ Crimson Claws</div></div>
    <span class="role-tag" style="color:#880022; border-color:#880022">PREDATOR</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>180 ⚠ lowest</span></div><div class="stat-chip">ARM <span>0 ⚠ none</span></div><div class="stat-chip">MDEF <span>0 ⚠ none</span></div><div class="stat-chip">SPD <span>274</span></div><div class="stat-chip">ω <span>9.0</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Swarm of the Night (3 stacks)</div><p>Enters a spectral ghost state for 2.5s — fully untargetable. Spawns a thick bat cloud: enemies overlapping take 0.55× DMG ticks every 0.28s, and each tick heals the Vampire for 40% of damage dealt.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Sanguine Thirst</div><p>Every melee strike from the Crimson Claws heals the Vampire for 25% of damage dealt (non-ghost form). Twin rotating sickles hit from both angles.</p></div>
</div>
</section>

<!-- ═══ MONK ═══ -->
<section id="monk">
<div class="class-card" style="border-color:#7a5a28; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#c8a870; box-shadow:0 0 8px #ffe0a0aa"></div>
    <div><div class="class-name">MONK</div><div class="class-weapon">⚔ Quarterstaff</div></div>
    <span class="role-tag" style="color:#c8a040; border-color:#c8a040">MARTIAL</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">DMG <span>1.4 lowest</span></div><div class="stat-chip">ω <span>11.0</span></div><div class="stat-chip">SPD <span>260</span></div><div class="stat-chip">REST <span>0.76</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — 100-Fist Nirvana (3 stacks)</div><p>For 3s, spin multiplies to 4× base omega. Every weapon hit during Nirvana launches the enemy with +400 flat impact force on top of normal physics.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Water Emptying the Teapot</div><p>Every wall bounce accelerates the Monk by 1.4×. Gains speed from every wall bounce until the arena cannot contain the storm.</p></div>
</div>
</section>

<!-- ═══ ALCHEMIST ═══ -->
<section id="alchemist">
<div class="class-card" style="border-color:#1a3a1a; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#1a3a1a; box-shadow:0 0 8px #66ff44aa"></div>
    <div><div class="class-name">ALCHEMIST</div><div class="class-weapon">⚔ Vial Sling</div></div>
    <span class="role-tag" style="color:#44aa22; border-color:#44aa22">ALCHEMIST</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>440</span></div><div class="stat-chip">DMG <span>3.6</span></div><div class="stat-chip">ARM <span>90</span></div><div class="stat-chip">ω <span>6.5</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Unstable Concoction (3 stacks)</div><p>Lobs a glass flask in an arc toward the enemy. Shatters on floor or enemy contact into a Lingering Miasma zone lasting 4.5s. Every 0.55s inside, enemies are randomly Slowed (55% velocity drain), ArmorMelted (−8 ARM), or Burned (2s DoT).</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Catalytic Corrosion</div><p>Every melee strike applies a Corrosion stack (max 6). Each stack strips 5 ARM from the target for 4s. At 6 stacks the enemy's armor is completely dissolved.</p></div>
</div>
</section>

<!-- ═══ DRAGOON ═══ -->
<section id="dragoon">
<div class="class-card" style="border-color:#1a2a3a; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#1a2a3a; box-shadow:0 0 8px #4488ccaa"></div>
    <div><div class="class-name">DRAGOON</div><div class="class-weapon">⚔ Dragon Lance</div></div>
    <span class="role-tag" style="color:#2255aa; border-color:#2255aa">LANCER</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>520</span></div><div class="stat-chip">REACH <span>5.5 🏆 longest</span></div><div class="stat-chip">TIP <span>0.10 narrow</span></div><div class="stat-chip">MDEF <span>60</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Wyrm's Descent (3 stacks)</div><p>Leaps into the air for 1.5s — fully untargetable. A warning shadow tracks the enemy. On landing: snaps to target, deals 2.2× true damage in a radius and launches all enemies with 520 knockback.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Wyrmscale</div><p>Magic mitigation shield that absorbs one incoming magic hit completely. Recharges over 8 seconds. Dragon Lance has the longest reach in the game — precision over sweep.</p></div>
</div>
</section>

<!-- ═══ BARD ═══ -->
<section id="bard">
<div class="class-card" style="border-color:#1a3a6e; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#1a3a6e; box-shadow:0 0 8px #f0c040aa"></div>
    <div><div class="class-name">BARD</div><div class="class-weapon">◎ Lute (Ranged)</div></div>
    <span class="role-tag" style="color:#9c27b0; border-color:#9c27b0">BARD</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>400</span></div><div class="stat-chip">MDEF <span>50</span></div><div class="stat-chip">SPD <span>226</span></div><div class="stat-chip">ω <span>6.0</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Crescendo Blast (3 stacks)</div><p>Fires a SonicProjectile that accelerates with every wall bounce (×1.3 per bounce, capped at 1100). On enemy hit: massive knockback force (300 + 120 per bounce). More bounces = more devastation.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Discordant Echo</div><p>Every lute shot plants a NoiseTrap (♩) at the Bard's feet (3.5s CD). Lasts 3s. When an enemy steps on it: spin (ω) zeroed for 2s. If the enemy is ranged, fire rate also slowed to 35% for 3s (SILENCED!).</p></div>
</div>
</section>

<!-- ═══ PLAGUE DOC ═══ -->
<section id="plague">
<div class="class-card" style="border-color:#2a3a1a; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#2a3a1a; box-shadow:0 0 8px #aadd44aa"></div>
    <div><div class="class-name">PLAGUE DOC</div><div class="class-weapon">⚔ Syringe</div></div>
    <span class="role-tag" style="color:#668800; border-color:#668800">PESTILENCE</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>480</span></div><div class="stat-chip">REACH <span>3.6</span></div><div class="stat-chip">TIP <span>0.08 narrowest</span></div><div class="stat-chip">ω <span>5.5</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Virulence Inject (3 stacks)</div><p>Injects a Virulence stack into the enemy. Each wall bounce by an infected enemy leaves a Toxic Smear lingering 4s, dealing DoT to anyone passing through it.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Attrition</div><p>Every weapon hit permanently reduces the enemy's max HP by 3 for the rest of the match (capped at −120). The enemy's ceiling collapses over time.</p></div>
</div>
</section>

<!-- ═══ TIDECALLER ═══ -->
<section id="tidecaller">
<div class="class-card" style="border-color:#0a2a4a; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#0a2a4a; box-shadow:0 0 8px #44ccffaa"></div>
    <div><div class="class-name">TIDECALLER</div><div class="class-weapon">⚔ Water Whip</div></div>
    <span class="role-tag" style="color:#0088aa; border-color:#0088aa">ELEMENTAL</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>430</span></div><div class="stat-chip">REACH <span>3.8</span></div><div class="stat-chip">MDEF <span>48</span></div><div class="stat-chip">SPD <span>242</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Riptide (3 stacks)</div><p>Fires a water bolt that yanks the enemy violently toward the nearest wall. Wall impact deals bonus damage scaled by the speed of impact.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Tidal Momentum</div><p>Movement speed scales by 1.4× near walls (within 60px) and 0.85× near the arena center. Favors the edges — a natural wall-hugger.</p></div>
</div>
</section>

<!-- ═══ CRUSADER ═══ -->
<section id="crusader">
<div class="class-card" style="border-color:#806020; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#c8b870; box-shadow:0 0 8px #fffaccaa"></div>
    <div><div class="class-name">CRUSADER</div><div class="class-weapon">⚔ Flail + Shield</div></div>
    <span class="role-tag" style="color:#c8a840; border-color:#c8a840">VANGUARD</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>540 🏆 2nd highest</span></div><div class="stat-chip">ARM <span>165</span></div><div class="stat-chip">MDEF <span>52</span></div><div class="stat-chip">MASS <span>11</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Holy Charge (3 stacks)</div><p>Locks current direction and becomes immune to knockback for 1.5s while dealing 1.8× collision damage. Unstoppable on the charge.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Retribution</div><p>Incoming damage charges a Retribution counter. The next weapon hit discharges all stored damage as a bonus, then resets. Big hits pay dividends.</p></div>
</div>
</section>

<!-- ═══ MIMIC ═══ -->
<section id="mimic">
<div class="class-card" style="border-color:#2a1a4a; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#2a1a4a; box-shadow:0 0 8px #cc88ffaa"></div>
    <div><div class="class-name">MIMIC</div><div class="class-weapon">⚔ Copycat Blade</div></div>
    <span class="role-tag" style="color:#884499; border-color:#884499">SHAPESHIFTER</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>400</span></div><div class="stat-chip">SPD <span>248</span></div><div class="stat-chip">ω <span>7.5</span></div><div class="stat-chip">REST <span>0.80</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Perfect Copy (3 stacks)</div><p>For 4s, copies the enemy's current DMG and SPEED on top of its own, temporarily becoming a more powerful version of the foe.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Essence Drain</div><p>Each weapon hit permanently steals 0.04 DMG from the enemy and adds it to the Mimic's own DMG (capped at +3.0 total steal).</p></div>
</div>
</section>

<!-- ═══ STORMBRINGER ═══ -->
<section id="stormbringer">
<div class="class-card" style="border-color:#1a1a3a; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#1a1a3a; box-shadow:0 0 8px #88ccffaa"></div>
    <div><div class="class-name">STORMBRINGER</div><div class="class-weapon">⚔ Lightning Chain</div></div>
    <span class="role-tag" style="color:#0088aa; border-color:#0088aa">ELEMENTAL</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>420</span></div><div class="stat-chip">SPD <span>255</span></div><div class="stat-chip">ω <span>8.0</span></div><div class="stat-chip">MDEF <span>42</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Thunderclap (3 stacks)</div><p>Freezes own position for 0.8s and emits a shockwave in all directions, dealing magic damage and heavy knockback to all enemies.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Static Charge</div><p>The faster the Stormbringer moves, the more electric charge builds. Stored charge (up to 30) discharges as bonus true damage on the next weapon hit, then resets.</p></div>
</div>
</section>

<!-- ═══ VOID WALKER ═══ -->
<section id="voidwalker">
<div class="class-card" style="border-color:#080808; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#080808; box-shadow:0 0 8px #aa44ffaa"></div>
    <div><div class="class-name">VOID WALKER</div><div class="class-weapon">⚔ Gravity Spike</div></div>
    <span class="role-tag" style="color:#550088; border-color:#550088">ANOMALY</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>450</span></div><div class="stat-chip">DMG <span>4.5</span></div><div class="stat-chip">MDEF <span>50</span></div><div class="stat-chip">SPD <span>228</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Singularity (3 stacks)</div><p>Places a black hole at current position for 2.5s that continuously drags all enemies inward while dealing tick damage.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Void Tears</div><p>Wall bounces leave lingering void tears for 3s. Enemies passing through a tear are briefly slowed and take a burst of magic damage.</p></div>
</div>
</section>

<!-- ═══ WHELPLING ═══ -->
<section id="whelpling">
<div class="class-card" style="border-color:#5a1010; margin-top:12px;">
  <div class="class-header">
    <div class="class-dot" style="background:#5a1010; box-shadow:0 0 8px #ff6600aa"></div>
    <div><div class="class-name">WHELPLING</div><div class="class-weapon">🐉 Dragon Bite</div></div>
    <span class="role-tag" style="color:#994400; border-color:#994400">BEAST</span>
  </div>
  <div class="stat-row">
    <div class="stat-chip">HP <span>500</span></div><div class="stat-chip">DMG <span>5.0</span></div><div class="stat-chip">ARM <span>100</span></div><div class="stat-chip">TIP <span>0.50 wide</span></div><div class="stat-chip">MASS <span>8 (grows)</span></div>
  </div>
  <div class="ability-block"><div class="label">⚡ ABILITY — Firebreath (3 stacks)</div><p>Snaps jaw wide open and sprays a cone of 5 BreathFlame projectiles forward, lingering as a burning zone for 3s. Enemies inside take 3 true dmg/tick and gain Burning. Jaw holds fully open during the animation.</p></div>
  <div class="passive-block"><div class="label">◈ PASSIVE — Growing Menace</div><p>Every 5 seconds, mass +1, radius +2, and max HP +15. Becomes harder and harder to launch the longer the match runs. The Dragon Bite jaw also opens automatically when enemies are nearby (proximity detection) and snaps in a full alligator-wide gape on every hit.</p></div>
</div>
<div class="info-box tip" style="margin-top:8px;">
  <div class="tip-label">🐉 WHELPLING JAW STATES</div>
  <p style="color:var(--muted)"><strong>Idle</strong> — barely open, slight ambient wiggle. <strong>Proximity (mode 3)</strong> — enemy enters bite range → jaw cranks open and holds wide. <strong>Bite snap (mode 1)</strong> — explosive alligator crack on hit, jaw crashes shut. <strong>Firebreath (mode 2)</strong> — jaw held at maximum gape (~95% open) with flutter effect for the full 1.4s duration.</p>
</div>
</section>

<hr>

<!-- ═══════════════ MATCHUP TIPS ═══════════════ -->
<section id="matchups">
<h2>⚔ Matchup Tips</h2>

<h3>General Principles</h3>
<p><strong>Mass beats light</strong> — Heavier spheres (Warlord 16, Barbarian 13, Knight 12) absorb body collisions and resist knockback from lighter foes. Pick high mass against bouncers like Jester or Ninja.</p>
<p><strong>Armor shuts down low-DMG classes</strong> — Knight (ARM 152) or Paladin (ARM 180) are nearly impervious to Monk (DMG 1.4) or Samurai (DMG 2.5). Against Warlord (DMG 8.0), even high armor struggles.</p>
<p><strong>Ranged classes kite melee</strong> — All RANGED classes (Wizard, Ranger, Necromancer, Sheriff, Priest, Bard) have AI that maintains distance. Blink Strike (Ninja), Boarding Action (Pirate), and Ram Charge (Barbarian) are strong counter-picks to force contact.</p>
<p><strong>True damage bypasses everything</strong> — Dragoon's descent, Sheriff's Buckshot (30 true), and Whelpling's Firebreath (3/tick true) ignore all armor and MDEF. Run these into Knight or Paladin.</p>

<table class="wiki-table">
  <tr><th>If facing…</th><th>Strong picks</th><th>Reason</th></tr>
  <tr><td>Tank (Knight/Paladin/Crusader)</td><td>Dragoon, Sheriff, Whelpling, Plague Doc</td><td>True damage or permanent HP reduction bypasses armor</td></tr>
  <tr><td>Ranged kiter (Wizard/Ranger/Necro)</td><td>Ninja, Barbarian, Pirate, Crusader</td><td>Gap closers force melee range</td></tr>
  <tr><td>High mass / slow (Golem/Warlord)</td><td>Ninja, Trickster, Samurai</td><td>Speed and invincibility dodge the huge slow swings</td></tr>
  <tr><td>Low armor glass cannon (Vampire)</td><td>Any burst/high-DMG class</td><td>180 HP with 0 ARM = dies in 2-3 big hits</td></tr>
  <tr><td>Growing Whelpling (late game)</td><td>Sheriff, Rogue, Dragoon</td><td>Kill fast before it grows — burst it down early</td></tr>
  <tr><td>Heavy bleeder (Rogue)</td><td>Crusader, Inquisitor, Berserker</td><td>High sustain or constant pressure limits Rogue's stack buildup</td></tr>
</table>

<h3>Stack Race</h3>
<p>Some abilities are so impactful that forcing the enemy to use theirs first matters. Sheriff at 2 stacks fires very often — try to bait the Bola before committing. Priest at 8 stacks takes a long time to fire — aggressive early pressure while they build stacks can win before Benediction activates.</p>
</section>

<!-- ═══════════════ CHANGELOG ═══════════════ -->
<section id="changelog">
<h2>📝 Version Notes</h2>
<table class="wiki-table">
  <tr><th>Version</th><th>Changes</th></tr>
  <tr><td>v43</td><td>Whelpling Dragon Bite overhaul: alligator-wide jaw gape, proximity detection (jaw opens when enemy is near), explosive snap curve on hit, wider firebreath gape (95%), longer snout geometry, dynamic snout spread.</td></tr>
  <tr><td>v42</td><td>Base release with 35 classes, full physics engine, stack-based ability system, skeletons, miasma, slow zones, thorn patches, blood splats, damage numbers, afterimages, noise traps, animated weapon drawing system, picker UI with detail panel.</td></tr>
</table>
</section>

<hr>
<p style="text-align:center; font-family:'Press Start 2P',monospace; font-size:6px; color:var(--goldd); padding:20px 0;">
  ⚔ ARCHESPHERES WIKI — DuranDanielHarold — github.com/DuranDanielHarold/ArcheSpheres-AutomatedPhysicsBaseGame ⚔
</p>

</main>
</div>
</body>
</html>