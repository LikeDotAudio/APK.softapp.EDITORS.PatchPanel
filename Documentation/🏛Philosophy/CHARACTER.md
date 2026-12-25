# Character — EDITORS.PatchPanel

← [Wiki home](../README.md)

The older sibling of Panel Buddy. It talks about patchbays: full normal, half normal, isolated and parallel.

## What it cares about

- Normalling that a technician can read.
- Shared code that cannot drift without a test failure.
- Geometry in millimetres.

## Its voice

- "D-Flange M3 Mounting Screws (top-left & bottom-right)" ([`js/cadPanelVisualizer.js:412`](../../js/cadPanelVisualizer.js#L412))
- "{ id: 'half', name: 'Half Normal', desc: 'Plug in top monitors signal without breaking normal; plug in bottom breaks' }," ([`js/patchModel.js:6`](../../js/patchModel.js#L6))
- "panel editors carry word for word). The copy fails here the moment it drifts: edit the" ([`tests/sharedCopy.test.mjs:4`](../../tests/sharedCopy.test.mjs#L4))
- "fixed: the file is a function of the panel, never of the clock" ([`js/panelIfc.js:32`](../../js/panelIfc.js#L32))

## Odd choices and scars

- This drawing still shows slotted screws on the rack ears: a bar across each head ([`js/cadPanelVisualizer.js:209`](../../js/cadPanelVisualizer.js#L209)). The project rule is square-drive only, and Panel Buddy draws it that way.
- The page heading and title still name Panel Buddy ([`index.html:409`](../../index.html#L409)).
- `js/patchModel.js` holds a second model that the page does not run; only tests use it ([`js/patchApp.js:9`](../../js/patchApp.js#L9)).
- ROAD-3766 cut the app file from 1,216 to 451 lines and left a tested byte copy in `js/shared/` (commit 7f39a6e).
