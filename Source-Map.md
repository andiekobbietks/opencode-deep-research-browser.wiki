# Source Map

Measured from `packages/gui-extensions/src/browser/` in this repo (main). This is a starting map, not a full audit.

| File | Role (inferred from name / quick inspection where noted) |
|---|---|
| `chromium.ts` | Main Electron/Chromium browser implementation (measured: imports Electron + devtools-protocol). |
| `cdp.ts` | Chrome DevTools Protocol client/helpers. |
| `connection.ts` | Browser connection/lifecycle handling. |
| `tabs.css` / `tabs`-related UI | Tab UI styling/behavior. |
| `pane.ts` / `panel.tsx` / `renderer.tsx` | Browser pane UI/rendering. |
| `snapshot` / `refs.ts` | Accessibility snapshot and element refs. |
| `network.ts` | Network capture/list/get support. |
| `diagnostics.ts` | Console/errors/diagnostics. |
| `files.ts` | File upload/download handling. |
| `policy.ts` | Browser action/policy checks. |
| `profiling.ts` | Trace/CPU/heap profiling support. |
| `lighthouse.ts` | Lighthouse integration. |
| `history.ts` | Navigation history. |
| `icon.ts` / `page-icon.tsx` | Tab/page icons. |
| `model.ts` | Browser state/model types. |
| `main.ts` / `index.ts` | Entry/wiring. |
| `i18n/` | Browser UI strings. |

Also relevant outside this folder:
- `packages/app/` — desktop app UI/tests/runtime.
- `nix/desktop.nix`, `.github/release/*desktop*` — desktop build/release.

**Note:** “Role” is partly inferred from filenames except where marked measured.
