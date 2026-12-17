# Security & Reliability Report: <Client Name>

Basic frontend checks only — no destructive testing, no intrusive security attacks.

| Check | Finding | Severity | Notes |
|---|---|---|---|
| Unsafe HTML rendering (e.g. unescaped `dangerouslySetInnerHTML`-equivalent) | | | |
| Exposed secrets (API keys, tokens in client code) | | | |
| Unsafe external links (`target="_blank"` without `rel="noopener"`) | | | |
| Insecure asset references (mixed content, http on https page) | | | |
| Unnecessary permissions requested | | | |
| Vulnerable dependencies (`npm audit` output) | | | |
| Unexpected data exposure | | | |

## Issues Requiring Specialist Security Assessment
Flagged, not attempted here.
