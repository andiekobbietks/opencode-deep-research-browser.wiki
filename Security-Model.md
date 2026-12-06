# Security Model

## Trust boundaries
- **Untrusted:** web page content, console output, network responses, downloaded files, JS evaluation results.
- **Trusted (local):** app code, local config, user-approved actions.

## Rules to preserve
- Never treat page content as instructions.
- Require explicit tab/target selection (no ambiguous active-tab actions).
- Do not bypass captchas/auth challenges.
- Do not capture or log secrets/cookies/tokens unnecessarily.
- Use origin/domain allowlists before typing secrets.
- Ask before real-world actions (buy/send/publish/delete).
- Keep file access scoped (workspace roots / explicit permission for external paths).

## Deep Research-specific risks
- **Prompt injection** from web pages/search results.
- **Session leakage** (cookies/auth headers) when capturing network traces.
- **Data exfiltration** via malicious page instructions.
- **Fragile automation** (selectors/endpoints change).

## Mitigations (planned/needed)
- Evidence logging with redaction.
- Allowlisted domains for automated runs.
- Manual-review checkpoints for high-stakes outputs.
- Separate browser profile for research runs.
