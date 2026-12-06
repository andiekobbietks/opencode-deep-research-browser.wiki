# Standalone Build

## Goal
Extract/run the OpenCode browser pane as a standalone Deep Research browser app while preserving browser tool parity.

## What it takes
1. **Use this repo as the base** and keep upstream attribution/license.
2. **Install toolchain/deps** (Node/Bun + Electron/desktop build deps; platform packaging tools).
3. **Extract browser pane path** (`packages/gui-plugins/src/browser/*` plus required app/runtime glue) into a standalone app entry.
4. **Preserve tool parity** (tab control, snapshot refs, input, evaluate, console/network, capture, session isolation).
5. **Add Deep Research layer** (connect SDK preflight/routing/evidence/audit/report flows).
6. **Build/package/test** (Windows exe/installer first, then other platforms as needed).

## Size / disk (rough estimate)
- Fork/extract + deps + Electron desktop build artifacts: **~2–6+ GB**.
- Measured local constraint at time of writing: **~0.99 GB free on C:**, so full local standalone build was not feasible on that machine.

## Runtime note
OpenCode's current browser implementation is Electron/Chromium-based (see [Architecture](Architecture)). A smaller-runtime rewrite (e.g. Tauri/system webview) would be a separate rewrite/adaptation, not a direct extraction.
