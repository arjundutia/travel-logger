# Travel logger

A world map that drills down. Tap a country to mark it visited (coral). Once the United States is visited, its states become tappable (teal). Once a state is visited, its counties become tappable (purple). Tap again to clear anything. Counts of visited countries and states sit above the map, and a searchable list below makes small countries easy to find.

Visits are saved in your browser (localStorage), so they stay on the device and browser you used.

## Run it

Open it through any static web server (the page loads `geo.json`, so opening the file directly may not work), for example:

```
python3 -m http.server
```

Or turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch).

## Data

Map shapes (countries, US states and US counties) come from [world-atlas](https://github.com/topojson/world-atlas) and [us-atlas](https://github.com/topojson/us-atlas) (Natural Earth and US Census Bureau data), simplified. Bundled libraries: [d3](https://d3js.org) and [topojson-client](https://github.com/topojson/topojson-client), both ISC licensed.
