# Tool Parity Matrix

Goal: preserve browser tool capabilities needed for Deep Research while extracting/standalone.

| Capability | Examples (OpenCode browser tools) | Deep Research priority | Notes |
|---|---|---|---|
| Tab/session control | `tabs.open/list/focus/close` | Must keep | Needed to manage research tabs/pages. |
| Navigation | `navigate/back/forward/reload/stop` | Must keep | Core browsing. |
| Snapshot/refs | `snapshot`, ref-based actions | Must keep | Stable way to inspect/interact. |
| Input | `click/fill/select/press/drag` | Must keep | Form/login/search flows. |
| Evaluate JS | `evaluate` | Must keep | Extract structured page data when needed. |
| Screenshot/PDF capture | `screenshot`, `page.pdf` | Must keep | Evidence artifacts. |
| Console logs | `console` | Should keep | Debug failed runs. |
| Network capture | `network.list/get` | Should keep | Evidence/debugging for web-runtime flows. |
| File upload/download | `files.upload/downloads` | Situational | Needed only for upload/download workflows. |
| Tracing/profiling | `trace/*`, `cpu/*`, `heap/*` | Later | Useful for debugging/perf, not core MVP. |
| Dialog handling | `dialog` | Should keep | Blocks automation when present. |

**MVP for Deep Research browser:** tab control, navigation, snapshot/refs, input, evaluate, screenshot, console, network.
