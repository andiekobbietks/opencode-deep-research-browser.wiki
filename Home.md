# Deep Research Embedded Browser

A Deep Research browser experiment based on [OpenCode](https://github.com/anomalyco/opencode), focused on keeping the embedded browser/tooling model and evolving it into a standalone Deep Research runtime.

## Quick links
- **Repository:** https://github.com/andiekobbietks/opencode-deep-research-browser
- **Deep Research SDK:** https://github.com/andiekobbietks/deep-research-sdk
- **Release:** [dr-v0.1.0](https://github.com/andiekobbietks/opencode-deep-research-browser/releases/tag/dr-v0.1.0)
- **ADR-001:** [Base Deep Research browser on OpenCode embedded browser](https://github.com/andiekobbietks/opencode-deep-research-browser/blob/main/docs/adr/ADR-001-deep-research-browser-base.md)
- **Changelog:** [CHANGELOG-DEEP-RESEARCH.md](https://github.com/andiekobbietks/opencode-deep-research-browser/blob/main/CHANGELOG-DEEP-RESEARCH.md)

## Wiki pages
- [Architecture](Architecture) — how the embedded browser works (measured from repo)
- [Tool Parity Matrix](Tool-Parity-Matrix) — browser tool capabilities to preserve
- [Source Map](Source-Map) — key source files and responsibilities
- [Security Model](Security-Model) — trust boundaries and safety rules
- [SDK Integration](SDK-Integration) — how browser runtime connects to Deep Research SDK
- [Build and Packaging](Build-and-Packaging) — toolchain/build/release notes
- [Runtime Choices](Runtime-Choices) — Electron (current) vs alternatives
- [Known Limits and Risks](Known-Limits-and-Risks) — constraints and risks
- [Glossary](Glossary) — terms
- [ADR Index](ADR-Index) — decisions
- [Roadmap](Roadmap) — status and next steps

## Status
- Repo/docs/ADR/changelog/release: set up.
- Standalone Electron/Chromium extraction/build: **not completed** (local disk constraint at time of writing: ~0.99 GB free; rough need 2–6+ GB).
