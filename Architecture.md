# Architecture

## Overview
This repo is based on OpenCode and keeps its existing embedded browser/tooling model as the base for a Deep Research browser experiment.

## Browser runtime (measured from source)
OpenCode's desktop/browser pane is implemented with **Electron + Chromium (WebContents/CDP)**.

**Evidence (source files):**
- `packages/gui-plugins/src/browser/chromium.ts` — imports `electron` (`BrowserWindow`, `WebContents`) and `devtools-protocol`; implements browser control (tabs, navigation, snapshot, input, capture, etc.).
- `packages/gui-plugins/src/browser/profile/chromium.ts`
- `packages/gui-plugins/src/browser/profile/chromium.test.ts`

## Agent/tool control surface
The embedded browser is exposed as OpenCode browser tools (`tools.browser.*`) in the OpenCode runtime, including capabilities such as:
- tab control (open/list/focus/close)
- navigation
- accessibility snapshot / element refs
- click/fill/input actions
- JavaScript evaluation
- screenshots/capture
- console/network inspection

## Desktop app areas in repo
- `packages/app/` — desktop/browser UI, tests, and app runtime
- `nix/desktop.nix` — desktop packaging/build config
- `.github/release/*desktop*` — desktop release/sign scripts

## Deep Research SDK relationship
This browser experiment is intended to connect to the Deep Research SDK:
- SDK repo: https://github.com/andiekobbietks/deep-research-sdk
- Planned integration: preflight, routing, evidence/citations, audit trace, and report flows.
