# SolarCore

Interactive 3D solar-system developer portfolio for Mohamed Aziz Tabakh, deployed at [mrtbk.github.io/solar](https://mrtbk.github.io/solar/).

## Features and modules

- `CanvasSceneComponent` renders the Three.js orbital scene and interactive planetary navigation.
- `HudNavComponent`, `PilotHudComponent`, `RadarMiniMapComponent`, and `OrreryControlsComponent` handle navigation with camera presets and scene controls.
- `CinematicIntroComponent` and `TourPlayerComponent` provide guided walkthroughs of the portfolio.
- `SciFiTerminalComponent` and `MissionDossierExportComponent` offer keyboard command navigation and portfolio summary export.
- View modals cover projects, skills, experience, education, competitions, plus a contact modal (`ContactModalComponent` and `BlackHoleContactComponent`).

## Tech stack

- Angular 22 (`@angular/core`, standalone components, `@angular/router`)
- TypeScript 6
- Three.js (`0.186.1`)
- Tailwind CSS v4
- Vitest (`ng test`)

## Local development

Requires Node.js 22 or newer.

```bash
npm install
npm start
```

Open `http://localhost:4200/` in a browser.

## Build and tests

```bash
npm run build
npm run test:ci
```

## Deployment

Pushes to `master` trigger `.github/workflows/deploy.yml`, which builds with `--base-href /solar/` and publishes `dist/solar-core/browser` to GitHub Pages.
