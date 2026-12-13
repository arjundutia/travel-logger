# Travel logger

A world map of countries with US states drawn in and dots for 512 major cities. Tap a country, state or city to mark it visited; tap again to clear it. Counts of visited countries, states and cities sit above the map, and a searchable list below makes small countries easy to find.

Visits are saved in your browser (localStorage), so they stay on the device and browser you used.

## Run it

Open it through any static web server (the page loads `geo.json`, so opening the file directly may not work), for example:

```
python3 -m http.server
```

Or turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch).

## Data

Map shapes come from [world-atlas](https://github.com/topojson/world-atlas) and [us-atlas](https://github.com/topojson/us-atlas) (Natural Earth and US Census Bureau data), simplified. Cities come from [all-the-cities](https://github.com/zeke/all-the-cities) (GeoNames data, CC BY 4.0): every city of 1 million people or more, every national capital, and US cities of 300,000 or more. Bundled libraries: [d3](https://d3js.org) and [topojson-client](https://github.com/topojson/topojson-client), both ISC licensed.
