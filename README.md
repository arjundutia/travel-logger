# Travel logger

A world map that drills down. Tap a country to mark it visited (coral). Once the United States is visited, its states become tappable (teal). Once California is visited, its 58 counties become tappable (purple). Once a country, or a US state, is visited, its metro areas appear as dots to tap. Tap again to clear anything. Counts of visited countries, states and metro areas sit above the map, and a searchable list below makes small countries easy to find.

Visits are saved in your browser (localStorage), so they stay on the device and browser you used.

## Run it

Open it through any static web server (the page loads `geo.json`, so opening the file directly may not work), for example:

```
python3 -m http.server
```

Or turn on GitHub Pages for this repo (Settings → Pages → deploy from the `main` branch).

## Data

Map shapes (countries, US states and California counties) come from [world-atlas](https://github.com/topojson/world-atlas) and [us-atlas](https://github.com/topojson/us-atlas) (Natural Earth and US Census Bureau data), simplified. Metro areas are built from the UN's World Urbanization Prospects 2018 urban agglomerations of 300,000+ people (CC BY 3.0 IGO). Only big metros of about 2 million people or more are included. In the US they are grouped by hand into familiar regions such as the Bay Area, Los Angeles, Inland Empire, Houston and Dallas–Fort Worth. Elsewhere, urban areas within about 55 km of a bigger one in the same country join it. That gives 297 metro areas, each linked to its country or US state. Bundled libraries: [d3](https://d3js.org) and [topojson-client](https://github.com/topojson/topojson-client), both ISC licensed.
