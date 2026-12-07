# World Quiz

A geography quiz covering all 195 UN-recognized countries. It's one HTML file with some CSS and JavaScript, so there's no build step and nothing to install.

Play it here: `https://<your-username>.github.io/<your-repo>/` (swap in your own GitHub Pages link)

## Modes

- **Capitals**: name the capital of the country shown.
- **Flags**: work out which country a flag belongs to.
- **Borders**: identify a country from its outline. Turn on Neighbors if you want the surrounding countries drawn in for context.
- **Map**: click the country on a zoomable world map. You can zoom in up to 200x, and microstates and small islands get clickable dots so they're actually findable.
- **Compare**: pick the higher or lower of two countries by area, population, density or number of borders (or a mix).
- **Mixed**: use the dropdown arrow to combine any of the modes above in a single round.

## Settings

- **Difficulty**: Easy is the default and has 54 well-known countries. Medium has 118. Hard is all 195, microstates included. Hovering over each option in the menu explains it.
- **Round length**: 5, 10, 20 or all questions.
- **Lives**: 1, 3, 5 or 10.
- **Timer**: off, or 5, 10, 15 or 30 seconds per question.
- **Regions**: all, Asia, Europe, Americas, Africa or Oceania.
- **Choices**: switch off multiple choice to type your answers instead. Typing ignores capitalization, accents and punctuation, and forgives small typos. You can also turn on live suggestions.
- **Theme**: dark by default, with a light theme in Settings.

## Other stuff

- Your best streak and your high score for each setup are saved in `localStorage`. Tap Streak or Score to see them.
- At the end of a round you can go back over the questions you missed.
- Sound effects use the Web Audio API, and Android browsers that support it also get a small vibration.
- The layout works on phones in portrait and on desktop. On iPhone you can add it to your Home Screen as a full-screen app with its own icon.
- Keyboard: `1` to `4` pick an answer (`1` and `2` in Compare), and `Enter` moves on or starts a new round.

## Running it locally

Download `index.html` and open it in a browser. That's it.

## Credits

- [D3.js](https://d3js.org/) and [TopoJSON Client](https://github.com/topojson/topojson-client) for drawing the map, zooming, and working out neighbors
- [World Atlas](https://github.com/topojson/world-atlas) (Natural Earth 10m and 50m) for borders and map shapes
- [FlagCDN](https://flagcdn.com/) for the flags
- [REST Countries](https://restcountries.com/) and [country-json](https://github.com/samayo/country-json) for population and area data
