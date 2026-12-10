# PULSE PATH — The Daily Grid

**A fresh number-route puzzle every day.** Created for Meltdown Hacks.

PULSE PATH is a short daily logic game: read five number changes, trace the only route that follows them across a 5×5 grid, and reach the exit in exactly five moves.

## Play

1. Open `index.html` in a modern browser, or deploy the folder as a static site.
2. Start at the mint **START** tile in the top-left corner.
3. Move one square at a time (up, down, left, or right). Diagonal moves are not allowed, and a tile cannot be reused.
4. Follow the five changes in **Today's pulse**. For example, `+2, −1, +2, −1, +2` means each next tile must be exactly that amount higher or lower than the current tile.
5. Reach the orange **EXIT** tile on the fifth move.
6. Use **Undo**, tap a tile already in your route to rewind, or use **Reset** to start over. After solving, share your result and come back for tomorrow's puzzle.

## The daily loop

- **One shared puzzle:** the board and pulse are generated from the UTC calendar date, so players around the world get the same challenge that day.
- **A fair route:** the puzzle generator searches for a board with exactly one valid solution before showing it.
- **A clear reset:** the countdown shows when the next challenge arrives. At 00:00 UTC, an open tab refreshes to the new board.
- **A reason to return:** solve count, current streak, best time, and today's result are saved locally in the player's browser.
- **A social finish:** players can share their completion time and misses using native share where available, with clipboard fallback.

## How PULSE PATH maps to the judging criteria

| Criterion | What the project delivers |
|---|---|
| **Gameplay and daily loop (35%)** | Rules are visible beside the board; a round is five moves; wrong moves explain what needs to change; Undo and Reset keep experimentation low-friction; the UTC countdown, daily refresh, streak, best time, and share result encourage a return visit. |
| **Originality (25%)** | It combines a number sequence with spatial route-finding. Players must reason about both the next value and the next adjacent tile; the route is unique rather than a simple arithmetic quiz. |
| **Execution (25%)** | Date-seeded generation makes the daily challenge reproducible; the generator verifies a unique route; progress survives refreshes through local storage; the page handles the UTC rollover and provides share/clipboard fallbacks. No backend or API key is needed. |
| **Design and usability (15%)** | The game uses a responsive 5×5 board, clear start/exit states, immediate feedback, a short rule panel, keyboard-focus styling, reduced-motion support, and the requested motion/hover details. |

## Included interaction details

- Magnetic CTA buttons
- Cursor-following spotlight
- 3D tilt cards
- Scroll reveal animations
- Sticky, frosted-glass navigation
- Button and tile hover feedback
- Frosted-glass panels
- Dropdown navigation
- Custom cursor on fine-pointer devices (automatically disabled on touch)
- Smooth anchor scrolling
- Responsive mobile layout and reduced-motion support

## Run locally

No install or build step is needed. Open `index.html` directly in a modern browser. For a local server, run:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploy

This is a static site with no build step, package install, API key, or backend requirement.

### Cloudflare Pages

1. Create a Pages project and connect the public GitHub repository, or upload the project folder.
2. Choose **None** / no framework preset.
3. Leave the build command empty.
4. Set the output directory to `/` (the project root).
5. Deploy and test the generated URL on both desktop and mobile.

### Vercel

1. Import the public GitHub repository.
2. Choose **Other** as the framework preset.
3. Leave the build command empty and set the output directory to `.`.
4. Deploy.

## Project structure

```text
pulse-path-daily-game/
├── index.html
├── README.md
├── DEVPOST_SUBMISSION.md
└── screenshots/
    ├── desktop.png
    └── mobile.png
```

## Privacy and scope

PULSE PATH does not collect personal information and does not use third-party analytics. Player stats remain on the device where the puzzle is played. The streak is local to that browser; it is not synced across devices.