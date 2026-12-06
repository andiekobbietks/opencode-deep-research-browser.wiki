# Architecture

## Overview
This repo is based on OpenCode and keeps its existing embedded browser/tooling model as the base for a Deep Research browser experiment.

## Browser runtime (measured from source)
The browser pane is implemented in `packages/gui-extensions/src/browser/` and is **Electron + Chromium (WebContents/CDP)**.

**Key evidence:**
- `packages/gui-extensions/src/browser/chromium.ts` imports `electron` (`BrowserWindow`, `WebContents`) and `devtools-protocol`; implements browser control (tabs, navigation, snapshot, input, capture, etc.).
- `packages/gui-extensions/src/browser/cdp.ts` — CDP (Chrome DevTools Protocol) integration.
- `packages/gui-extensions/src/browser/profile/chromium.ts` — Chromium profile/session handling.

## Agent/tool control surface
The embedded browser is exposed as OpenCode browser tools (`tools.browser.*`) in the OpenCode runtime. Core capability areas:
- Tab control (open/list/focus/close)
- Navigation (go/back/forward/reload/stop)
- Accessibility snapshot + element refs
- Input actions (click/fill/select/press/drag)
- JavaScript evaluation
- Screenshots/capture
- Console/network diagnostics
- File upload/download handling

## Desktop app areas in repo
- `packages/app/` — desktop/browser UI, tests, and app runtime
- `nix/desktop.nix` — desktop packaging/build config
- `.github/release/*desktop*` — desktop release/sign scripts

## Deep Research SDK relationship
Intended connection to Deep Research SDK (`https://github.com/andiekobbietks/deep-research-sdk`): preflight, routing, evidence/citations, audit trace, and report flows.
