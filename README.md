# Burning Earth: Global Wildfire Crisis

**[Live demo](https://akhilavg1425.github.io/burning-earth/)**

A scrolling D3 data story about the 2023 wildfire season, the worst on record with about 423 million hectares burned.

## Features

- World choropleth switchable between wildfire risk, temperature change and burned area, with country tooltips
- Scroll-driven story: burned area by continent, regional case studies (Canada, the Amazon, southern Europe) and the link to rising temperatures
- Bar chart of hectares burned by continent

## Data

Country and continent wildfire figures are stored in `data.js`. Country boundaries load from [world-atlas](https://github.com/topojson/world-atlas).

## Tools

D3.js v7, TopoJSON, JavaScript, HTML/CSS.

## Run locally

Serve the folder with any static server (`python -m http.server`) and open `index.html`.

## Author

Akhila Vattaluri Gangireddigari, UW–Madison (D3 coordinated visualization lab).
