<p align="center">
  <img src="https://pixelplenum.com/assets/globe/plenum-globe-full.svg" alt="Plenum Globe" width="360">
</p>

<h3 align="center">Interactive 3D Globe Data Visualization</h3>

<p align="center">
  <img src="https://img.shields.io/badge/platform-macOS%20%7C%20Windows-blue" alt="Platforms: macOS, Windows">
  <img src="https://img.shields.io/badge/license-proprietary-lightgrey" alt="License: Proprietary">
  <img src="https://img.shields.io/badge/offline-100%25-green" alt="100% Offline">
</p>

<p align="center">
  Turn any CSV into a rotating 3D globe. Plenum Globe auto-detects countries, coordinates, and values from your data — no coding required. Choose from four visualization modes, customize colors and textures, then export as PNG or a standalone interactive HTML file.
</p>

---

## Screenshots

<p align="center">
  <img src="https://pixelplenum.com/assets/globe/screenshot-choropleth.jpg" alt="Choropleth Mode" width="280">
  <img src="https://pixelplenum.com/assets/globe/screenshot-columns.jpg" alt="3D Columns Mode" width="280">
  <img src="https://pixelplenum.com/assets/globe/screenshot-arcs.jpg" alt="Arcs Mode" width="280">
</p>

## Features

| | |
|---|---|
| **4 Visualization Modes** | Choropleth (color-coded countries), 3D Columns, Points, Connection Arcs |
| **244 Countries** | Built-in at 3 resolution levels (50m / 110m / detailed) |
| **19 Color Palettes** | Sequential, diverging, and categorical schemes |
| **4 Globe Textures** | Including NASA satellite imagery and clean vector styles |
| **Smart CSV Import** | Auto-detects country names, ISO codes, coordinates, and values |
| **Standalone HTML Export** | One self-contained file — interactive globe in any browser, no server needed |
| **PNG Export** | High-resolution image export |
| **100% Offline** | No cloud, no account, no tracking. Your data stays on your machine |

## Links

| | |
|---|---|
| Product Page | [pixelplenum.com/plenum-globe.html](https://pixelplenum.com/plenum-globe.html) |
| Online Demo | [Try in your browser](https://pixelplenum.com/globe-demo/index.html) |
| Handbook (EN) | [PDF Download](https://pixelplenum.com/docs/Plenum_Globe_Handbook_EN.pdf) |
| Handbuch (DE) | [PDF Download](https://pixelplenum.com/docs/Plenum_Globe_Handbuch_DE.pdf) |
| Mac App Store | [Download on the App Store](https://apps.apple.com/de/app/plenum-globe/id6762271980) |

## Sample Data

This repository includes ready-to-use CSV files in the [`sample-data/`](sample-data/) folder. Download any file and drag it into Plenum Globe or the [online demo](https://pixelplenum.com/globe-demo/index.html) to see it in action:

| File | Best Mode | Description |
|---|---|---|
| [`world-population-2024.csv`](sample-data/world-population-2024.csv) | Choropleth / 3D Columns | Population by country |
| [`global-flight-routes.csv`](sample-data/global-flight-routes.csv) | Arcs | Major international flight connections |
| [`world-capitals.csv`](sample-data/world-capitals.csv) | Points | Capital cities with coordinates |
| [`trade-flows.csv`](sample-data/trade-flows.csv) | Arcs | International trade flows with values |

See [`sample-data/README.md`](sample-data/README.md) for details on each file.

## Quick Start

1. **Open** the [online demo](https://pixelplenum.com/globe-demo/index.html) or download the app
2. **Import** a CSV file (drag & drop or file picker)
3. **Choose** a visualization mode (Choropleth, 3D Columns, Points, or Arcs)
4. **Customize** textures, colors, and rotation
5. **Export** as PNG or standalone HTML

See the full [Quick Start Guide](docs/QUICK-START.md) for details.

## Built with react-globe.gl

Plenum Globe is built on top of [react-globe.gl](https://github.com/vasturiano/react-globe.gl) by Vasco Asturiano — an excellent open-source React component for 3D globe visualizations powered by [three.js](https://threejs.org/) and WebGL. We're grateful for the amazing work the open-source community has put into this library.

## Who is Plenum Globe for?

- **Business Analysts** — visualize market data, regional KPIs, and global distributions
- **Journalists** — create compelling data stories with interactive 3D maps
- **Educators** — teach geography, economics, and global topics with engaging visuals
- **Logistics & Supply Chain** — map trade routes, shipping connections, and global networks
- **NGOs & Researchers** — present global indicators like HDI, CO₂ emissions, or health data

## Technology

Built with [Tauri 2](https://tauri.app/) (Rust) + React 18 + TypeScript + WebGL ([three.js](https://threejs.org/) / [react-globe.gl](https://github.com/vasturiano/react-globe.gl)).

## License

- **Sample data & documentation** in this repository: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to use, share, and adapt with attribution.
- **Plenum Globe app**: Proprietary, one-time purchase. Available on the [product page](https://pixelplenum.com/plenum-globe.html) and the [Mac App Store](https://apps.apple.com/de/app/plenum-globe/id6762271980).

See [LICENSE](LICENSE) for full details.

## Support the Project

If you find this useful, please **star this repo** — it helps others discover Plenum Globe. Found a great use case or have sample data to share? [Open an issue](https://github.com/helue6769-stefan/plenum-globe-public/issues) — we'd love to hear from you.

## Related

Looking for **flat map** visualizations instead of a 3D globe? Check out **[Plenum Atlas](https://github.com/helue6769-stefan/plenum-atlas-public)** — an interactive map dashboard for choropleth maps, data tables, and regional analysis. Same CSV workflow, same offline-first approach.

| | |
|---|---|
| **Plenum Globe** (this repo) | 3D rotating globe — Choropleth, 3D Columns, Points, Arcs |
| **[Plenum Atlas](https://github.com/helue6769-stefan/plenum-atlas-public)** | Flat map dashboard — Choropleth, Data Tables, Regional Drilldown |

Both apps are available at [pixelplenum.com](https://pixelplenum.com).

---

<p align="center">
  Made with care by <a href="https://pixelplenum.com">pixelplenum.com</a>
</p>
