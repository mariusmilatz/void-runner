# Void Runner 🛸

A space-escape climber. Tap **left** or **right** to build your way up and outrun the collapsing void. Earn **coins** and **gems** as you climb, spend them on upgrades and ships.

**No ads. No energy meter. No waiting.** Hit *Play Again* as many times as you like.

## Play it

- **Locally:** open `index.html` in any browser (or run a tiny server so the offline cache works: `python3 -m http.server` then visit `http://localhost:8000`).
- **On your phone (installable):** host it on GitHub Pages (below), open the page in Safari, tap **Share → Add to Home Screen**. It then runs full-screen like a real app and works offline.

## Controls

- **Tap left / right** side of the screen — build a step that way and climb.
- **Boosters** (bottom): ⚡ Warp dash · 🛡️ Shield · 🕒 Slow the void. The meter fills as you climb.
- Desktop testing: arrow keys / `A` `D` to move, `1` `2` `3` for boosters.

## Files

| File | What it is |
|------|-----------|
| `index.html` | The whole game (HTML + CSS + JS, self-contained) |
| `manifest.json` | Makes it installable as an app |
| `sw.js` | Service worker — lets it work offline once loaded |
| `icon.svg` | App icon |

## Hosting on GitHub Pages (free)

1. Create a new repo on GitHub, e.g. `void-runner`.
2. Push these files to it.
3. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / root**.
4. Your game is live at `https://<your-username>.github.io/void-runner/`.

## Tuning knobs

All game feel lives in `index.html`. Common tweaks:

- **Void speed / pressure:** `update()` — `G.floodSpeed` formula and the `ramp` divisor.
- **Starting gap before the void:** `resetGame()` — `G.flood = head - 6`.
- **Booster costs:** `useBooster()` and `updateBoosterUI()` — the `costs` object.
- **Coin / gem / hazard frequency:** `ensureRows()` — the `diff` and `rnd` thresholds.
- **Upgrade prices & effects:** the `UPGRADES` and `SKINS` objects near the top.
