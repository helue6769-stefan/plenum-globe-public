# Sample Data for Plenum Globe

Ready-to-use CSV files for [Plenum Globe](https://pixelplenum.com/plenum-globe.html) and the [online demo](https://pixelplenum.com/globe-demo/index.html). Download any file and drag it into the app to see it visualized instantly.

---

## world-population-2024.csv

**40 countries** with population estimates based on UN World Population Prospects 2024.

**Columns:** `Country`, `ISO_A3`, `ISO_A2`, `Population`

**Recommended modes:**
- **Choropleth** — color-coded countries by population size
- **3D Columns** — extruded bars showing population height per country

---

## global-flight-routes.csv

**40 major international flight routes** with approximate weekly flight frequencies.

**Columns:** `Origin_Country`, `Origin_ISO`, `Destination_Country`, `Destination_ISO`, `Flights_Per_Week`

**Recommended mode:**
- **Arcs** — animated connection arcs between origin and destination countries. Thicker arcs = more flights.

---

## world-capitals.csv

**30 capital cities** worldwide with geographic coordinates and city population.

**Columns:** `City`, `Country`, `ISO_A2`, `Latitude`, `Longitude`, `Population`

**Recommended mode:**
- **Points** — dots placed at exact coordinates, sized by population. Try switching the globe texture to NASA satellite imagery for a striking look.

---

## trade-flows.csv

**35 bilateral trade relationships** with trade values in billion USD, based on UN Comtrade 2023 data.

**Columns:** `Exporter`, `Exporter_ISO`, `Importer`, `Importer_ISO`, `Trade_Value_Billion_USD`

**Recommended mode:**
- **Arcs** — connection arcs colored and weighted by trade volume. Great for exploring global supply chains and trade dependencies.

---

## How to use

1. Download a CSV file (click the file, then "Raw" → Save As)
2. Open [Plenum Globe](https://pixelplenum.com/plenum-globe.html) or the [online demo](https://pixelplenum.com/globe-demo/index.html)
3. Drag the CSV file onto the globe or use the import button
4. The app auto-detects columns — select a visualization mode and explore

All files are UTF-8 encoded with comma separators.
