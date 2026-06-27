# CA-RPG

A self-running tactical battle simulation that crosses a **cellular automaton** with **turn-based RPG rules**. Every tile on the grid is an autonomous agent — a hero, a monster, a spawning structure, loot, or a barrier — and each one decides for itself what to do every turn. There's no central AI; the army-scale behavior is purely emergent from thousands of identical local decisions.

It's a single self-contained HTML file. No build step, no dependencies, no external requests. Open it in a browser or drop it on any static host.

## Live demo

If you've deployed it to GitHub Pages, link it here:

```
https://<your-username>.github.io/<repo-name>/
```

For example: [cell-tactics](cell-tactics.html)

## Quick start

```bash
# clone, then just open the file
open cell-tactics.html        # macOS
xdg-open cell-tactics.html    # Linux
start cell-tactics.html       # Windows
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/cell-tactics.html
```

## Deploying to GitHub Pages

1. Rename `cell-tactics.html` to `index.html` (so it loads at the root URL), or keep the name and link to it directly.
2. Push to a GitHub repo.
3. In the repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**, pick your branch and `/ (root)`.
4. Wait a minute, then visit the published URL.

Everything (presets, sharing) works on a static host — there's no server component.

## How it works

The board is a 32×32 grid. Each step, every living cell is collected, the **resolution order is shuffled** (so neither side gets a fixed positional advantage), and each cell runs the same priority rule:

1. **Heal** — healers mend the most-wounded adjacent ally, then reposition toward wounded allies or away from danger. Healers never attack.
2. **Attack** an enemy in range — class-specific (see below).
3. **Eat** (monsters only) — a monster next to a corpse devours it, healing and looting its gold.
4. **Grab loot** (heroes only) — adjacent loot gives a stat boost and gold.
5. **Move** toward the nearest enemy — or toward loot/corpses when no enemy is reachable.

Two factions fight: **Heroes** (warriors, archers, mages, healers, towns) versus **Monsters** (monsters, dens). A side wins only when the other has *no units and no structures* left.

### Unit classes

| Cell | Role |
| --- | --- |
| **Warrior** | Melee, high HP, hits adjacent tiles. |
| **Archer** | Strikes up to 3 tiles in a straight line (blocked by barriers). |
| **Mage** | Splash damage to a 3×3 area around the target. |
| **Healer** | Mends nearby allies; never attacks. |
| **Monster** | Hostile to all heroes; eats corpses to heal. |
| **Town** | Spawns heroes each turn; taxes adjacent heroes' gold to self-repair. Has HP. |
| **Den** | Spawns monsters each turn; taxes adjacent monsters' gold to self-repair. Has HP. |
| **Loot** | Grabbed by a hero for +HP, +power, and +gold. |
| **Corpse** | A fallen hero. Stays on the board carrying its gold until a monster eats it. |
| **Barrier** | Blocks movement, line of sight, and archer fire. |

### The gold economy

Gold isn't just a score — it drives a feedback loop that gives the simulation its character.

- Heroes earn gold by grabbing loot.
- A **slain hero becomes a corpse** holding its gold (it doesn't vanish).
- A **monster that eats a corpse** heals a percentage of its max HP and takes the gold — so killing heroes makes monsters stronger *and* richer.
- **Killing a monster** hands its accumulated gold to the hero who struck the killing blow — so a fattened, gold-rich monster is a prize target.
- A wounded **town or den taxes the gold of its own units standing adjacent**, converting it into structure repairs. Gold is the resource that keeps spawners alive under siege.

This corpse-feeding loop is a positive feedback system, which is why the balance is on a knife's edge (see below).

## Controls

- **RUN / PAUSE** — auto-step the simulation. **STEP** advances one turn. **RESET** / **NEW SEED** rebuilds the battlefield from the current slider settings.
- **Speed slider** — from slow (study each turn) to fast (watch the war unfold).
- The **census panel** tracks live populations, corpses on the field, and each side's total gold. The **event log** narrates kills, eats, loot grabs, and structure repairs.

## Tuning

Every parameter is a live slider. **Changes apply on the next RESET / NEW SEED**, not mid-battle (so a running simulation never mutates under itself). Defaults are tuned to roughly 50/50.

| Slider | Default | Range | Effect |
| --- | --- | --- | --- |
| Hero count | 28 | 4–60 | Total heroes placed. |
| Monster ×heroes | 1.6 | 0.5–6.0 | Monster count as a multiple of heroes. **The main balance lever.** |
| Loot | 14 | 0–50 | Loot tiles. Only heroes can grab it. |
| Barriers | 26 | 0–60 | Wall clusters that block movement and sight. |
| Monster HP | 10 | 4–30 | |
| Monster attack | 4 | 1–12 | |
| Monster range | 1 | 1–4 | Biggest single monster buff — ranged monsters pick off squishy heroes. |
| Corpse heal %maxHP | 35 | 0–100 | How much a monster recovers per corpse eaten. |
| Towns | 2 | 0–8 | Hero spawners. |
| Dens | 3 | 0–8 | Monster spawners. |
| Structure HP | 40 | 10–120 | Shared HP for towns and dens. |
| Spawn chance %/step | 18 | 0–100 | Per-structure chance to spawn a unit each turn. |
| Gold tithe /step | 3 | 0–15 | Max gold a wounded structure pulls from adjacent allies per turn. |
| HP repaired per gold | 2 | 1–10 | Conversion rate of tithed gold into structure HP. |
| Warriors / Archers / Mages / Healers | 9 / 7 / 5 / 5 | 0–12 each | Relative *shares* of the hero mix (scaled to hit the hero total, not absolute counts). |

### Notes on balance

The defaults sit near a 50/50 outcome, found by running the simulation headless across hundreds of battles. The crossover is steep: because of the corpse-feeding loop, small changes to the monster multiplier swing the result hard.

| Monster ratio | Approx. hero win rate |
| --- | --- |
| 3.0 : 1 | ~0% |
| 2.0 : 1 | ~6% |
| 1.7 : 1 | ~45% |
| **1.6 : 1** | **~56%** |
| 1.5 : 1 | ~73% |

Other sliders shift this curve. Cranking **corpse heal** or **monster range** up will favor monsters even at 1.6:1; raising **healer share** is the single biggest hero buff, since healers keep front-line warriors alive indefinitely.

## Presets and sharing

- **Save / Load / Delete** named presets. They persist in your browser via `localStorage` (namespaced under `cellTactics:`), so they survive refreshes and revisits. A built-in `Balanced_1.6` preset is created on first run as a known-good baseline.
- **Export** encodes the current sliders into a compact code, copies a **shareable link** to your clipboard, and writes the code into the URL (`...#<code>`).
- **Import** accepts either a bare code or a full URL and applies its sliders.
- **Open a `#code` link** and the simulation loads with those settings automatically — handy for sharing a specific scenario.

`localStorage` is per-browser and per-origin, so presets saved while testing locally won't appear on the deployed site. Use export codes / share links to move a configuration between machines or origins.

## Things to try

Six of these are built in as **one-click scenario buttons** under the main controls — click one to load its settings and rebuild the board instantly:

- **Last stand:** 1 town, 0 dens, monster ratio 4:1, beefy structure HP and high tithe — can a single besieged town hold out?
- **Glass cannons:** mage share maxed, healers at 0. Devastating but fragile.
- **Siege grind:** structure HP 120, tithe and repair maxed — long attritional wars where breaking a spawner is decisive.
- **Ranged terror:** monster range 3 — watch the melee blob become a real threat.
- **Pure ALife:** loot and corpse-heal cranked — sit back and watch the gold economy drive boom-and-bust population swings.
- **Balanced:** the tuned ~50/50 baseline to return to.

## Sharing a battle

Click **🔗 SHARE** in the main controls (or **EXPORT** in the presets panel) to copy a link that encodes the current sliders in its URL (`...#<code>`). Anyone who opens that link gets the simulation pre-loaded with those exact settings. **IMPORT** accepts either a pasted link or a bare code.

## Tech

Vanilla HTML, CSS, and JavaScript in one file. Rendering is a single `<canvas>`; state is a flat array of cell objects. No frameworks, no libraries, no network calls.

## License

MIT — do whatever you like. Attribution appreciated but not required.
