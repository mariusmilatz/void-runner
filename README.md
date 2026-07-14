# Void Runner 🛸

A space-escape action-runner. Drag to steer your ship up through the collapsing void: blast drones, grab plates to bridge the gaps, unleash god-powers, and survive the zone bosses. Inspired by *Hell Escape: Firebound* — but with **no ads, no energy meter, and no waiting.**

## Play it

- **Live:** https://mariusmilatz.github.io/void-runner/
- **On your phone (installable):** open the link in Safari → **Share → Add to Home Screen**. Runs full-screen like a real app, and works offline.
- **Locally:** `python3 -m http.server` in this folder, then visit `http://localhost:8000`.

## How to play

- **Drag anywhere** to steer your ship left/right (it follows your finger). Desktop: arrow keys / `A` `D`.
- Your ship **auto-fires** upward — steer to aim at drones and dodge their shots.
- **Collect plates (▮)** to cross **gaps** (each gap eats one plate; no plates = you take a hit).
- **Coins ●** and **gems ◆** are currency; **green crosses** heal you.
- **God-powers** (bottom bar, cooldown-based): ⚡ **Dash** (surge + clear), 🛡️ **Shield** (invuln), 💥 **Nova** (wipe the screen / hurt boss), 🕒 **Slow** (slow time). Desktop: `1` `2` `3` `4`.
- Reach the end of a **zone** to fight its **boss**. Beat it for bonus loot and advance to a harder zone.
- Die → keep all coins/gems → spend them in **Upgrades** → go further next run.

## Progression (the "earn to unlock" economy, minus the dark patterns)

Shop upgrades: **Blaster** (fire rate/damage), **Hull Plating** (max HP), **Cargo Bay** (plate capacity), **Reactor** (power cooldowns), **Divine Focus** (power strength, gems), plus unlockable **ships** (Ares, Zeus). Everything is earnable by playing — no purchases, no timers, no energy.

## Files

| File | What it is |
|------|-----------|
| `index.html` | The whole game (canvas + inline CSS/JS, self-contained) |
| `manifest.json` | Makes it installable as an app |
| `sw.js` | Service worker — offline support (network-first for the page) |
| `icon.svg` | App icon |

## Roadmap (phased)

Phase 1 (done): auto-run + drag-steer, collect-to-bridge, auto-combat + HP, 4 god-powers, traps, choice gates, zones, bosses, shop.
Later phases: companions, gear/blessing modifiers, rebirth, daily/live events, a world-map with zone-select.

## Tuning knobs (all in `index.html`)

- **Zone length / names / colors / enemies:** the `ZONES` array.
- **Boss HP & behaviour:** `spawnBoss()` (`bhp`) and `updateBoss()` (strafe speed, fire rate).
- **Player stats & upgrade effects:** `computeStats()` and the `UPGRADES` object.
- **Scroll speed / difficulty ramp:** `scrollSpeed()`.
- **What spawns and how often:** `spawnCluster()` (the weighted `rnd` thresholds) and the `G.spawnT` reset in `update()`.
- **Power cooldowns:** the `POWERS` object.
