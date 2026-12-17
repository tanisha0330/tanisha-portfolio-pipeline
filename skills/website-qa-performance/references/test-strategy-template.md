# Test Strategy: <Client Name>

## Overall QA Approach
Independent, adversarial verification — Agent 6's claims are hypotheses, not facts, until reproduced here.

## Testing Scope
Pages, components, and interactions in scope (should match Agent 3's sitemap + Agent 6's implementation log).

## Environments
- Browser engine(s) available for automated testing: <state exactly what's available in this environment>
- Viewports tested: Desktop 1440×900, Tablet 768×1024, Mobile 390×844, Small mobile 360×800, plus intermediate widths per page
- Server: running localhost dev/build server at <url> (never `file://`)

## Test Methodology
- Functional: Playwright-driven real interaction, not code reading
- Visual: live screenshot comparison against live-rendered Agent 4 previews
- Performance: Lighthouse against localhost
- Accessibility: axe-core via Playwright injection + manual keyboard testing
- Security/content/SEO: manual inspection, no intrusive testing

## Known Environment Limitations (stated up front, not discovered mid-report)
