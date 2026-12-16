---
title: "Games: browser and mobile games"
summary: "Classic games in an installable web app, with no ads or sign-up, that also works offline."
year: 2026
role: Personal project
stack: [JavaScript, HTML, CSS, PWA]
order: 5
demo: https://games.eloyalonso.dev/
---

## The idea

Games to pass the time in a browser or on a phone, with no ads, no accounts and nothing to download from a store.

## What it has

- **Lots of games**: sudoku, minesweeper, solitaire, nonograms, hidden word, minigolf, snake and more.
- **Designed for portrait phones first**, with touch controls; mouse and keyboard work too.
- **Installable and offline-capable**, as a PWA.
- **Five languages** (Spanish, Galician, English, Portuguese and Russian) and three visual themes.
- **Saves and high scores stay in the browser**, with backup export and restore.

## How it is built

HTML, CSS and JavaScript, with no frameworks, dependencies or build step. Each game keeps its DOM-free logic apart from the interface, so the rules are tested with Node's test runner.

- **Sudokus generated in the browser**, always with a single solution. Easy and medium ones only need simple deductions.
- **Nonograms without guessing**: a solver rejects random pictures that can't be completed line by line.
- **Checked translations**: a test fails if any language is missing a string.
- **Original artwork** for covers and backgrounds.

## Deployment

The site is served from an Android phone running nginx, published through a Cloudflare Tunnel. A script runs the tests, uploads each version to its own folder and activates it by switching a symlink, so rolling back takes one command.
