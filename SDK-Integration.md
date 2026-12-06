# SDK Integration

## Target
Connect this browser runtime to the Deep Research SDK (`https://github.com/andiekobbietks/deep-research-sdk`).

## Intended flow
1. **Preflight** (SDK): validate budget/time/provider/auth/risk before run.
2. **Browser run** (this app): open/navigate/snapshot/interact/capture evidence.
3. **Evidence capture**: URLs, page snapshots, screenshots/PDF, console/network logs (redacted), timestamps.
4. **Normalization** (SDK): map outputs into `ResearchResult` (report, citations, cost, latency, trace ID, status).
5. **Audit** (SDK): store machine-readable trace.

## Integration points
- Browser action layer: tab/nav/snapshot/input/evaluate/capture.
- SDK adapter layer: `src/adapters/chatgpt-web.ts` (experimental, browser-driven) and future official adapters.
- Artifact handoff: save evidence artifacts and return trace IDs/paths.

## Current state
- SDK adapter scaffold exists in deep-research-sdk (experimental ChatGPT web runtime).
- This repo does **not** yet have a standalone extracted browser app wired to SDK.
