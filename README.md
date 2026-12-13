# Rack Visualization

This repository contains reusable React/TypeScript views for a 42U server rack and a data-centre floor. `src/App.tsx` combines them in a Buddy Computer Forge-style dashboard. The worker, capability, rack, and workload values in the checked-in components are sample data, not live hardware telemetry.

## Main files

- `src/components/rack-app.tsx` — single-rack view.
- `src/components/data-center-app.tsx` — multi-rack floor view.
- `src/App.tsx` — current dashboard composition.

The README previously referred to `rack-preview.html`; that file is not in the current repository tree. The checked-in application is a Vite project.

## Run locally

The package manifest provides these scripts:

```sh
npm install
npm run dev
npm run build
npm test
npm run preview
```

`npm test` runs Vitest with `--passWithNoTests`, so a successful command may still mean no tests were discovered. No test or build result is claimed here.

## Naming and licensing notes

The repository name is `rack-visualization`, while `package.json` and `index.html` use `buddy-computer-forge` branding. Confirm the intended identity before renaming either. The previous README stated MIT, but no `LICENSE` file appears in the inspected repository tree; the license remains for the owner to confirm.

## Status boundary

The repository contains visualization components and sample values. No live machine-discovery integration, production deployment, or operational inventory is established by the source reviewed for this README.
