# Color: Spectrum Build and Import

How we build and consume [Adobe Spectrum Web Components](https://opensource.adobe.com/spectrum-web-components/) in da-express-milo.

---

## Overview

- **Source:** We use npm packages `@spectrum-web-components/*` (see root `package.json`).
- **Build:** We bundle them into a small set of ESM files under `dist/` so the site can load Spectrum without relying on node_modules or many separate requests.
- **Import:** Blocks load the built files from `express/code/scripts/widgets/spectrum/dist/` (usually via dynamic `import()`).

---

## NPM dependencies

In **root `package.json`** (devDependencies):

| Package | Purpose |
|--------|--------|
| `@spectrum-web-components/base` | Lit-based base, `css`, `html`, `defineElement` |
| `@spectrum-web-components/theme` | `sp-theme`, light/dark, scale (medium), spectrum-two |
| `@spectrum-web-components/picker` | `sp-picker` |
| `@spectrum-web-components/menu` | `sp-menu`, `sp-menu-item` |
| `@spectrum-web-components/overlay` | `sp-overlay` |
| `@spectrum-web-components/popover` | `sp-popover` |
| `@spectrum-web-components/reactive-controllers` | Controllers used by overlay/picker |
| `@spectrum-web-components/shared` | Shared utilities |
| `@spectrum-web-components/styles` | Used by theme |

`@spectrum-web-components/tags` is a dependency (used elsewhere; e.g. spectrum-tags.bundle.js).

---

## Build

**Command (from repo root):**

```bash
npm run build:spectrum
```

Runs: `cd express/code/scripts/widgets/spectrum && node build.mjs`.

**What `build.mjs` does:**

1. **Entry points** — Each file in `src/*.js` is an entry that re-exports or imports from `@spectrum-web-components/*` (and `lit` for `lit.js`).

2. **Bundling (esbuild)**  
   - **`lit.js`** — Bundles `lit` (and selected directives/decorators) into `dist/lit.js`.  
   - **`base.js`** — Bundles `@spectrum-web-components/base`; resolves `lit` to `./lit.js` (external).  
   - **Icons** — `src/icons-*.js` are bundled into `dist/icons-ui.js`, `dist/icons-workflow.js`.  
   - **Other modules** — `theme`, `picker`, `menu`, `overlay`, `popover`, `shared`, `reactive-controllers` are bundled with a plugin that rewrites `@spectrum-web-components/…` and `lit` imports to the corresponding **local** `dist/*.js` files (and `./lit.js`), so the browser loads our bundles instead of node_modules.

3. **Output** — All output is under `dist/`: `lit.js`, `base.js`, `theme.js`, `picker.js`, `menu.js`, `overlay.js`, `popover.js`, `shared.js`, `reactive-controllers.js`, `icons-ui.js`, `icons-workflow.js`. Built files are ESM, minified, target `es2021`, with a small banner.

**When to run:** After pulling changes to `src/` or after updating `@spectrum-web-components/*` (or `lit`) versions in `package.json`. Commit the updated `dist/*.js` if the team relies on them in the repo.

---

## Import order (runtime)

Spectrum and Lit have a fixed load order. When loading the built files, use this order:

1. **`lit.js`** — Lit runtime (required by base).
2. **`base.js`** — Base and Lit helpers (`css`, `html`, etc.).
3. **`theme.js`** — Registers theme/scale/color fragments (e.g. `sp-theme`); include before components that depend on theme.
4. **`reactive-controllers.js`** — Used by overlay and picker.
5. **`shared.js`** — Shared utilities.
6. **`icons-ui.js`**, **`icons-workflow.js`** — Icons (required before menu/picker).
7. **`overlay.js`**, **`popover.js`** — Overlay layer.
8. **`menu.js`** — Menu and menu item.
9. **`picker.js`** — Picker (depends on menu, overlay, popover).

Example (dynamic import, from a block under `express/code/blocks/...`):

```js
await import('../../../scripts/widgets/spectrum/dist/lit.js');
await import('../../../scripts/widgets/spectrum/dist/base.js');
await import('../../../scripts/widgets/spectrum/dist/theme.js');
await import('../../../scripts/widgets/spectrum/dist/reactive-controllers.js');
await import('../../../scripts/widgets/spectrum/dist/shared.js');
await import('../../../scripts/widgets/spectrum/dist/icons-ui.js');
await import('../../../scripts/widgets/spectrum/dist/icons-workflow.js');
await import('../../../scripts/widgets/spectrum/dist/overlay.js');
await import('../../../scripts/widgets/spectrum/dist/popover.js');
await import('../../../scripts/widgets/spectrum/dist/menu.js');
await import('../../../scripts/widgets/spectrum/dist/picker.js');
```

If the block is loaded via a different base path (e.g. `getLibs()` / code root), resolve the path to `.../spectrum/dist/` from that base so the same order applies.

---

## Where Spectrum is used

- **Color Explorer (filters):** `express/code/blocks/color-explorer/components/createFiltersComponent.js` dynamically imports the `dist/` files in the order above and then uses `<sp-theme>`, `<sp-picker>`, etc.
- **Tags / other:** Some flows use a separate `spectrum-tags.bundle.js` (e.g. in `blocks/color-explorer/components/s2/`); that bundle is built separately and is not part of this widget build.

---

## Folder layout

```
express/code/scripts/widgets/spectrum/
├── README.md           (same content as this wiki page)
├── build.mjs           (esbuild script)
├── src/                (entry modules; re-export from npm)
│   ├── lit.js
│   ├── base.js
│   ├── theme.js
│   ├── picker.js
│   ├── menu.js
│   ├── overlay.js
│   ├── popover.js
│   ├── shared.js
│   ├── reactive-controllers.js
│   ├── icons-ui.js
│   └── icons-workflow.js
└── dist/               (built ESM; consumed by blocks)
    └── *.js
```

---

## Adding or changing components

1. Add or update the npm dependency in root `package.json` (`@spectrum-web-components/…`).
2. Add or edit an entry in `src/` (e.g. `src/my-component.js` that imports/registers the component).
3. If the new module is used by others, add it to the `moduleMap` in `build.mjs` so imports resolve to `dist/my-component.js`.
4. Run `npm run build:spectrum` and load the new `dist/*.js` in the correct order where Spectrum is imported.

---

**Source in repo:** `docs/wiki/Color-Spectrum-Build-and-Import.md` and `express/code/scripts/widgets/spectrum/README.md`
