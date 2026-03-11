## Prerequisites

- Node.js and npm installed
- Repo cloned locally
- Dependencies installed:

```bash
npm install
```

## Build the icons catalog bundle

From repo root:

```bash
npm run build:spectrum:icons-catalog
```

This runs the Spectrum bundler with `ICONS_CATALOG=1` and updates the required files in:

- `express/code/scripts/widgets/spectrum/dist/`

## Run locally (recommended)

Do **not** use `file://` for reliable module loading.
Serve the repo over HTTP:

```bash
python3 -m http.server 8080
```

Then open:

`http://localhost:8080/dev/spectrum-icons-catalog.html`

<img width="796" height="806" alt="Screenshot 2026-03-11 at 10 06 20 AM" src="https://github.com/user-attachments/assets/af47b938-c517-4170-9825-4ee5dfcb8288" />

## Quick verification

- The page should render a Spectrum icon grid
- Search input should filter icon names
- Express Figma icons section should be visible

## Troubleshooting

- Icons not showing:
  - Re-run `npm run build:spectrum:icons-catalog`
  - Hard refresh browser (`Cmd/Ctrl+Shift+R`)
  - Confirm URL is `http://localhost:8080/...`, not `file://...`
- Missing modules/errors:
  - Re-run `npm install`
  - Ensure command is run from repo root

