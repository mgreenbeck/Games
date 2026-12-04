# Games

One-thumb phone games, each a single self-contained HTML file.

| Game | Folder | What it is |
|------|--------|-----------|
| Star Thumb | [`star-thumb/`](star-thumb/) | Galaga-style space shooter |
| Dead Thumb | [`dead-thumb/`](dead-thumb/) | Zombie shooter with gun progression (homing missiles included), pistol partners, vehicles up to a Harrier jet (real steering, headlights, wrecks drop you back a ride), six sidekicks with profile cards and banter, hordes, moon phases and fog levels, maxable perks, volume sliders, and extra sounds |
| Orbit Flip | [`orbit-flip/`](orbit-flip/) | Tap to flip between two rings, grab stars, dodge spikes |
| Frost Blast | [`frost-blast/`](frost-blast/) | Winter block puzzle: drag ice blocks onto an 8×8 board, clear rows and columns, combos and frozen gifts |
| Bounce Shot | [`bounce-shot/`](bounce-shot/) | Brick-breaker shooter: touch to aim, fire a stream of balls that bank off steel, smash numbered bricks and wreck robots; bombs that blow up walls, a bounce pad that pops up on the floor, +1 ball pickups, 12 levels with stars, 4 bonus chambers with one-way gates, a surprise 500-ball level in every 10 cleared, then Endless mode |

`index.html` at the root is the games page: a Play button and Share and Copy link buttons for each game, plus a button to share the whole page.

Orbit Flip's `index.html` is a plain HTML version that plays on its own. `orbit-flip/Main.dc.html` is the original source from Claude's design canvas.

## Play

Open any `index.html` in a phone or desktop browser. No build step and no dependencies.

To host them free, turn on GitHub Pages (Settings → Pages → Deploy from branch → `main` / root). The menu will then be at `https://mgreenbeck.github.io/Games/`.
