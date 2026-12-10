# CLUE DROP — A Daily Word Game

**Three clues. One word. Three chances.** Built for Meltdown Hacks.

CLUE DROP is a quick daily word game. Everyone gets the same secret word for the day. Read the first clue and choose from four answers. If you guess incorrectly, another clue appears. You have three chances, and the word changes every day.

## How to play

1. Read clue 1.
2. Choose the word that you think matches.
3. A wrong answer reveals the next clue.
4. Solve the word within three chances to earn points.
5. Share your result and return tomorrow for a new word.

## Run locally

Open `index.html` in any modern browser. No dependencies, build command, API key, or backend are required.

## Deploy

This is a static website. Import the repository into Vercel or Cloudflare Pages with no framework and no build command. The output directory is the repository root (`/`).

## Daily challenge and progress

- The daily puzzle is selected from a curated 40-puzzle deck using the UTC date.
- Everyone sees the same word and clues on a given date.
- A fresh puzzle is selected at midnight UTC.
- Streak, solved count, and points are stored locally in the player's browser.

## Tech

HTML, CSS, and vanilla JavaScript. No external dependencies.
