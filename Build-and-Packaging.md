# Build and Packaging

## Current state
Not built as a standalone Deep Research browser in this environment.

## Known components (measured)
- Desktop/browser code: `packages/app/`, `packages/gui-extensions/src/browser/`
- Desktop build config: `nix/desktop.nix`
- Desktop release scripts: `.github/release/publish-desktop.sh`, `.github/release/sign-desktop-macos.sh`

## Expected build needs (rough)
- Node.js + Bun (repo uses Bun tooling in places)
- Electron/desktop dependencies
- Platform packaging/signing tools (Windows/macOS/Linux as applicable)

## Disk / machine constraint (measured)
- C: free space observed ~0.99 GB during setup.
- Rough estimate for clone+deps+desktop build: 2–6+ GB.

## To document next (when build is attempted)
- Exact commands run
- OS/tool versions
- Build output paths
- Installer/exe size/hash
- Smoke test results
