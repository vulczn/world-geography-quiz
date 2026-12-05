# World Quiz

A fast, single-file geography game covering all **195 UN-recognized countries**—built with plain HTML, CSS, and JavaScript with zero build steps.

> **Play Live:** `https://<your-username>.github.io/<your-repo>/` *(replace with your GitHub Pages link)*

## Game Modes

* **Capitals** — Guess the capital of any country.
* **Flags** — Identify countries from high-resolution vector flags.
* **Borders** — Recognize countries from 1:10m border silhouettes, with an optional **Neighbors** toggle for surrounding context.
* **Mixed** — Combine any selection of Capitals, Flags, Borders, Map, and Compare in a single round via the **Mixed** dropdown arrow.
* **Map** — Click directly on the country on an interactive, zoomable world map (up to 200× zoom, 50m smooth panning, and clickable dots for microstates and small islands).
* **Compare** — Higher-or-lower matchups across **Area**, **Population**, **Density**, **Borders**, or **Mixed** via the **Compare** dropdown arrow.

## Features

* **Difficulty tiers:** Choose **Easy** (default, 54 most well-known countries), **Medium** (118 familiar & regional countries), or **Hard** (all 195 countries, including microstates), with hover descriptions inside the menu.
* **Flexible rounds:** Choose **5**, **10**, **20**, or **All** questions, set a **Lives** limit (**1 / 3 / 5 / 10**), and add a per-question **Timer** (**5s / 10s / 15s / 30s**).
* **Region filters:** Play **All**, **Asia**, **Europe**, **Americas**, **Africa**, or **Oceania**.
* **Multiple Choice or Typing:** Toggle **Choices** off for forgiving typed answers (ignores capitalization, accents, punctuation, and minor typos) with optional live **Suggestions**.
* **Stats & feedback:** Saved all-time best streaks and per-setup high scores (`localStorage`) in clickable **Streak** and **Score** popovers, missed-question review at the end of each round, Web Audio chimes, and haptic vibrations on supported Android browsers.
* **Responsive & installable:** Adapts cleanly to mobile portrait and desktop landscape, defaults to **Dark Mode** (with Light Mode in Settings), and supports full-screen iPhone Home Screen shortcuts with a custom app icon.
* **Keyboard shortcuts:** Press `1`–`4` to answer (`1`–`2` in Compare) and `Enter` to advance or play again.

## Run Locally

No installation required—just download `index.html` and open it in any modern web browser.

## Data & Libraries

* [D3.js](https://d3js.org/) & [TopoJSON Client](https://github.com/topojson/topojson-client) — map rendering, zoom, and neighbor topology
* [World Atlas (Natural Earth 10m & 50m)](https://github.com/topojson/world-atlas) — country borders and world map geometry
* [FlagCDN](https://flagcdn.com/) — vector country flags
* [REST Countries](https://restcountries.com/) & [country-json](https://github.com/samayo/country-json) — population and area data