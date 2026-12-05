# Robot Factory (Фабрика роботів)

**▶ Play it here: https://mkon83.itch.io/robotplatformer**

A tiny joke project: a kid drew a couple of levels on paper, and we turned the drawings into a real browser platformer. No game designers were harmed (or involved). The kid was the product owner, the drawings were the spec, and every wobbly square was taken very seriously.

The game is in Ukrainian, because that is the language of the product owner.

## The requirements (official spec)

### Level 1: the underground robot factory

![Level 1 drawing](docs/level1-drawing.jpg)

What we read in the spec:
- Same-color portals (yellow to yellow, green to green) teleport you.
- A spring after the yellow portal bounces you to the top.
- Filled-in squares crumble a moment after you land on them, then come back.
- Green acid at the bottom.
- The giant robot is not an enemy. It is part of the level, and the green portal takes you inside it.
- Triangles with circles are checkpoints. The blue dot is the end.

### Level 2: laser obstacles

![Level 2 drawing](docs/level2-drawing.jpg)

What we read in the spec:
- You can crouch now, and you have to crawl under lasers.
- Coins are now nuts (bolts and nuts are a robot's money).
- The portal after the 3rd checkpoint only opens once you have 20 nuts.
- Jump over vertical laser barriers on the 4th platform.
- Pick up **X-RAY** to see the invisible platforms.
- Finish the level inside the big robot again.

## Controls

| Action | Keyboard | Tablet |
|---|---|---|
| Move | ← → / A D | ◀ ▶ buttons |
| Jump | Space / ↑ / W | СТРИБОК (jump) button |
| Crouch / climb down a ladder | ↓ / S | ▼ |
| Pause | Esc / P | ⏸ |

Gamepads work too. Progress is saved in `localStorage`.

## Tech

Everything is in a single `index.html`, with inline CSS and JS, no dependencies and no build step. Open it in a browser or drop it on any static host (itch.io, GitHub Pages, Netlify, and so on).

Made with Claude Code, from a kid's pencil drawings.
