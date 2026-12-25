# 🔌 EDITORS.PatchPanel — Patch Panel CAD & Normalling Schedule

**Documents:** [Manual](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/MANUAL.md) · [Contracts](Documentation/%F0%9F%A4%9DStandards%20and%20Protocols/CONTRACTS.md) · [Character](Documentation/%F0%9F%8F%9BPhilosophy/CHARACTER.md) · [Ideas](Documentation/%F0%9F%92%A1Notes%20and%20Ideas/DEVELOPMENT-IDEAS.md)

Patch panels and patchbays: label strips, CAD panel visualisation and the normalling schedule.

**The 2,174 vendor models are parts in the BIM library** (`DATABASE.server.BIM`, class "Patch Panel", panel
geometry in `ext.patch_panel`); `js/patchPanelVendorCatalog.js` rebuilds the rows this editor has always used
from them (`/api/bim/parts?class=Patch Panel&full=1` in the browser, the library repo on disk under node). The
`data/vendors` copy it and PanelBuddy each carried is gone; the rows are field-for-field identical.
Tests: `node --test tests/*.test.mjs`.

<!-- wiki:smoke -->
**Smoke test** — ✅ PASS 3/3 since 2026-11-12 00:40 EST — [results](Documentation/%F0%9F%A7%A9Manual%20and%20Artifacts/SMOKE.md)
<!-- /wiki:smoke -->
