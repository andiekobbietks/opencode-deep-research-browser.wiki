# Runtime Choices

## Current (measured)
- **Electron/Chromium** (OpenCode browser pane imports Electron WebContents and uses CDP).

## Options
| Option | Pros | Cons | Fit for this repo now |
|---|---|---|---|
| Electron (keep) | Closest to existing code; Chromium/CDP compatibility; fastest path to parity | Larger app size/RAM | Best for extraction/parity |
| Tauri (rewrite) | Smaller binaries, often lower memory (uses system webview) | Requires rewrite; WebView differences; CDP/tool parity work | Later rewrite option |
| System webview / custom shell | Potentially lighter | More platform differences; less direct parity | Research only |

## Notes
- “More efficient than Electron” depends on metric (size/RAM/startup). Tauri is commonly smaller/lighter, but not a drop-in replacement for this code.
