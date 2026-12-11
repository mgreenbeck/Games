# Games

One-thumb phone games, each a single self-contained HTML file.

| Game | Folder | What it is |
|------|--------|-----------|
| Star Thumb | [`star-thumb/`](star-thumb/) | Galaga-style space shooter |
| Dead Thumb | [`dead-thumb/`](dead-thumb/) | Zombie shooter with gun progression (homing missiles included), pistol partners, vehicles up to a Harrier jet (real steering, headlights, wrecks drop you back a ride), six sidekicks with profile cards and banter, hordes, moon phases and fog levels, maxable perks, volume sliders, and extra sounds |
| Orbit Flip | [`orbit-flip/`](orbit-flip/) | Tap to flip between two rings, grab stars, dodge spikes |
| Frost Blast | [`frost-blast/`](frost-blast/) | Winter block puzzle: drag ice blocks onto an 8×8 board, clear rows and columns, combos and frozen gifts |
| Bounce Shot | [`bounce-shot/`](bounce-shot/) | Brick-breaker shooter: touch to aim, fire a stream of balls, tap again to call them back. 32 levels plus 10 bonus chambers and Endless mode; portals, moving steel, bombs, one-way gates, a bounce pad, marching and shielded robots, fire/split/heavy power-ups, score with combos, a surprise 500-ball level in every 10 cleared, sound and buzz toggles |
| Tower Thumb | [`tower-thumb/`](tower-thumb/) | Tower defense: tap a spot to build, tap a tower to upgrade, aim or sell. 6 maps (Meadow, Desert, Snow, a two-path Swamp, a split-path Lava map and a dark Night map), Normal/Hard/Insane, 20 waves each plus Endless; 8 towers (Bolt, Cannon, Frost, Tesla, Mortar, Sniper, Venom, Gold Mine) with a choice of two level-3 upgrades each; hidden Phantoms, Shieldbearers, diving Hawks and a different boss on each map; Meteor, Freeze and Troops powers; scores, records, a daily challenge and a shared family high-score board (in the Claude version) |

`index.html` at the root is the games page: a Play button and Share and Copy link buttons for each game, plus a button to share the whole page.

Orbit Flip's `index.html` is a plain HTML version that plays on its own. `orbit-flip/Main.dc.html` is the original source from Claude's design canvas.

## Play

Open any `index.html` in a phone or desktop browser. No build step and no dependencies.

To host them free, turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root). The menu will then be at `https://mgreenbeck.github.io/Games/`.
