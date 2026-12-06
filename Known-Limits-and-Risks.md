# Known Limits and Risks

## Known limits (current)
- Standalone Deep Research browser extraction/build not completed.
- No measured end-to-end browser->SDK run from this repo yet.
- Local machine disk constraint measured at ~0.99 GB free during setup.
- Repo is based on OpenCode codebase; large footprint.

## Risks
- **Upstream drift:** this repo can lag behind/fork from upstream OpenCode.
- **Build complexity:** Electron/desktop packaging and dependency size.
- **Security:** prompt injection/untrusted web content, session leakage in captures.
- **Automation fragility:** web UI selectors/endpoints change.
- **Parity gaps:** extracting browser pane may miss hidden runtime dependencies.

## Open questions
- Minimum tool subset for MVP?
- Which SDK adapter path is default (official API vs browser-driven)?
- Packaging target (Windows only first?)
- Storage/redaction policy for traces/screenshots/network logs?
