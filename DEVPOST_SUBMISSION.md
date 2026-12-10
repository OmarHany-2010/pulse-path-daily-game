# Devpost submission — PULSE PATH

## Project name

PULSE PATH — The Daily Grid

## Tagline

One grid. One hidden route. One new signal every day.

## Short description

PULSE PATH is an original daily number-route puzzle. Each day, players get a fresh 5×5 grid and a five-step sequence of number changes. They must move tile to tile, following the exact changes, to find the one valid route from START to EXIT. A round takes only a few minutes, but the daily reset, streak, best time, and shareable result make it easy to come back tomorrow.

## Inspiration

We wanted to build a daily game that feels simple within seconds but still rewards careful thinking. PULSE PATH combines two familiar ideas—number patterns and pathfinding—into one compact challenge. The twist is that knowing the next number is not enough: players must also find where that number sits on the grid, without revisiting a tile.

## How to play

1. Open the live project link.
2. Begin on the mint START tile.
3. Read the five changes in Today's Pulse.
4. Move one tile up, down, left, or right. Each next tile must match the next change exactly.
5. Reach the orange EXIT tile on move five.
6. Undo, rewind, or reset while solving. Once complete, share your time and misses.

## What makes it daily

The puzzle is generated deterministically from the UTC date. Everyone receives the same board for a given day, and the generator checks that the board has exactly one valid route. The countdown signals the next reset at 00:00 UTC; if the page stays open across midnight, it refreshes to the new challenge.

## Built with

- HTML
- CSS
- Vanilla JavaScript
- Browser localStorage

No framework, backend, external API, account, or installation is required.

## Try it

- **Live demo:** [Add your deployed Cloudflare Pages or Vercel URL]
- **Source code:** [Add your public GitHub repository URL]
- **Screenshots:** add the supplied desktop and mobile preview images to the Devpost gallery.

## Notes for judges

- Best tested in a desktop browser, but the layout is responsive on mobile.
- Use the visible rules beside the grid; the first round needs no account or tutorial.
- Stats are stored locally in the current browser and are not synced across devices.
- The daily boundary is 00:00 UTC.