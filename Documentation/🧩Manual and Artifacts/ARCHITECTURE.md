# Architecture — EDITORS.PatchPanel

← [Wiki home](../README.md)

Plain web files with no build step. `index.html` loads the shared classic scripts, then one ES module.

## Modules

| Module | Role |
|---|---|
| `js/panelBuddyApp.js` | the app class, bridge, palette and exports |
| `js/shared/` | byte copy of Panel Buddy's shared methods |
| `js/cadPanelVisualizer.js`, `js/cadConnectorSymbols.js` | drawing and connector symbols |
| `js/panelIfc.js`, `js/cadDxfGenerator.js` | IFC and DXF |
| `js/portTables.js` | paired and linear schedules |
| `js/patchModel.js`, `js/patchApp.js` | the normalling model; not loaded by the page |

## Flow

A CAD `load` or an opened file fills `this.panel`. Each edit redraws and posts `blockChanged`. Save writes the block, or the `.json` and `.ifc` pair.

## Tests

`npm test` runs node's test runner. 44 tests in `tests/`, among them `sharedCopy`, `dxfIfc` and `panelIfc`.
