# Worldview Geo — Geospatial Visualization Platform

A browser-based geospatial visualization workspace for exploring publicly available information on an interactive map. Built with TypeScript, React and MapLibre GL JS, with server-side integrations for external data sources.

## Features

- Interactive 2D map and 3D globe views.
- Map layers and configurable visualization panels.
- Modular frontend and backend workspace architecture.
- Experimental assistant and additional interface work are documented in [PROGRESS.md](PROGRESS.md).

## Technology

React · TypeScript · Next.js · Vite · MapLibre GL JS · Express

## Getting started

Use Node.js 24 as documented in the workspace notes and a WebGL-capable browser.

```bash
git clone https://github.com/daggerm29-oss/PLANCC.git
cd PLANCC
npm install
npm run dev
```

Available root scripts:

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the development workspace |
| `npm run build` | Build the WORLDVIEW frontend |
| `npm run typecheck` | Run TypeScript project checks |

External integrations may require credentials and available upstream services. Review [workspace notes](replit.md) and the configuration before starting. Keep credentials out of source control.

## Repository structure

- `artifacts/worldview/` — map application
- `artifacts/api-server/` — backend routes and integrations
- `lib/` — shared packages
- `scripts/` — development tooling
- `docs/` — project documentation

## Project status

Development snapshot; features and upstream data availability may change. Data can be incomplete or delayed. Not suitable for navigation, emergency decisions, or safety-critical use. Respect privacy and applicable data-provider terms.

## Contributing

Open an [issue](https://github.com/daggerm29-oss/PLANCC/issues) with reproducible steps or submit a focused pull request. Explain the change, include relevant checks, and avoid submitting credentials or restricted data.

## License

The original project software is licensed under the [MIT License](LICENSE). Third-party dependencies, datasets, imagery, models, trademarks and other assets retain their respective licenses and usage terms; the MIT grant does not extend to rights the project does not own.
