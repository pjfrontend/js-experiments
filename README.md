# JavaScript Games & Experiments

https://pjfrontend.github.io/js-experiments/

A personal archive of standalone, single-file HTML/CSS/JavaScript games, simulations, and game-systems prototypes built over time. Every experiment lives in its own `.html` file inside `./docs/` with zero external build steps or dependencies, and `index.html` acts as a central launcher for browsing and playing them.

## Quick Start

1. Clone or download the repository.
2. Double-click `serve.bat` to serve all files locally on `localhost` (or open `index.html` directly / use another static server).
3. Click any card to open that experiment directly.

## What's Inside

### Roguelikes & RPGs
* **[`breed-bleed.html`](./docs/breed-bleed.html) — Biological Clock**: A turn-limited generational roguelike where you move through narrowing corridors, fight monsters, propose marriage, trigger divorces (spawning bitter exes), and kiss/fuse across generations before your turn clock runs out[cite: 2].
* **[`legal-survivors.html`](./docs/legal-survivors.html) — Legal Survivors**: A *Vampire Survivors*-style arena game set in a chaotic courtroom with auto-firing legal attacks, collectible XP/coffee drops, escalating waves, and level-up upgrades[cite: 5].
* **[`rougelike.html`](./docs/rougelike.html) — Rougelike: A Fashion Roguelike**: A click-to-move grid crawler where you battle fashion disasters, manage confidence, and climb floors toward the stairs[cite: 6].
* **[`synergy-emoji.html`](./docs/synergy-emoji.html) — Emoji Roguelike Deckbuilder**: A turn-based card battler featuring an event queue and combo archetypes around Poison, Shield/Block, Overheat/Energy, and Vulnerable[cite: 11].
* **[`trust-town.html`](./docs/trust-town.html) — Trust Town**: A 30-day reputation and resource game where taking jobs honestly or betraying townsfolk shifts trust, spreads gossip along a town network, and leads up to scheduled tax deadlines[cite: 13].

### Simulations & Physics
* **[`sand-fire-water.html`](./docs/sand-fire-water.html) — Sand, Water & Fire**: A cellular automata sandbox with falling sand, horizontal water flow checks, and short-lived rising fire[cite: 7].
* **[`sand-simple.html`](./docs/sand-simple.html) — Falling Sand (Simple)**: A compact falling-sand simulation using a next-frame grid buffer and diagonal grain displacement[cite: 8].
* **[`sand-simulator.html`](./docs/sand-simulator.html) — Elemental Sand Simulator**: A multi-element sandbox supporting sand, water, fire, lava, smoke, water-reactive plant growth, and explosive bombs[cite: 9].
* **[`stickman.html`](./docs/stickman.html) — Stickman Spawner**: An interactive HTML5 canvas toy where clicking spawns falling stick figures that walk across the ground line, and dragging picks them up[cite: 10].
* **[`world-counter.html`](./docs/world-counter.html) — World Counter: Civilization**: A ticking civilization simulator tracking year, population, money, and pollution across policy choices, random events, and megaprojects (Moon Base, Fusion Power, Mars Colony)[cite: 15].

### Procedural Generation & Game AI Systems
* **[`bfs-poisson-disc-sampling.html`](./docs/bfs-poisson-disc-sampling.html) — BSP Procedural Rooms**: Generates dungeon rooms via binary space partitioning, connects them with corridors, finds the furthest tile via BFS, and places items with minimum spacing constraints[cite: 1].
* **[`chunk-loading-infinite-scrolling.html`](./docs/chunk-loading-infinite-scrolling.html) — Chunk Loading & LRU Cache**: Demonstrates deterministic seeded chunk generation, radius preloading around the player, and Least Recently Used (LRU) cache eviction to keep memory bounded[cite: 3].
* **[`dijkstra-map.html`](./docs/dijkstra-map.html) — Dijkstra Map & Line-of-Sight**: Visualizes per-tile BFS distance from the player on a grid alongside raycasted visibility/shadows[cite: 4].
* **[`synergy-text-only.html`](./docs/synergy-text-only.html) — Balanced Synergy System Demo**: An interactive math/balance playground exploring diminishing returns, soft caps, tradeoffs, and multiplicative damage buckets[cite: 12].
* **[`utility-ai-npc.html`](./docs/utility-ai-npc.html) — Utility AI NPC**: Models NPC dialogue and action selection using personality weights, exponential/logarithmic response curves, per-NPC memory, and a shared world blackboard[cite: 14].

## Notes

* Most files are rough prototypes or focused mechanics experiments rather than finished commercial games, so balance, edge cases, and UI polish vary from file to file.
* Because each `.html` file is self-contained, you can easily tweak parameters or copy mechanics directly into other projects.