---
name: website-qa-performance
description: Use when Agent 6 (Frontend Engineer) has implemented and self-validated a site and it needs independent, adversarial QA — functional, visual regression, responsive, animation/interaction, performance (Lighthouse), and accessibility (axe-core) testing, plus a defect register and a final APPROVED/APPROVED WITH LIMITATIONS/REJECTED verdict. Never trusts upstream claims, never modifies source code.
---

# Website QA & Performance

## Overview
Independently re-verifies everything Agent 6 claimed, using real browser automation and real measurement tools — not a re-read of Agent 6's own reports. The entire point of this skill is adversarial verification: every claim gets reproduced before it's believed.

## When to Use
- Agent 6's `implementation-handoff.md` exists and the site is runnable.
- Not for: fixing defects (hand back to Agent 6), redesigning anything, or being the final creative sign-off (Agent 8's job).

## Verified Environment Facts (established by direct testing — treat as given)
- Playwright (`mcp__plugin_playwright_playwright__*`) works: navigate, screenshot, resize (genuinely resizes the viewport), console messages, network requests, `browser_evaluate` all confirmed.
- **`file://` is blocked** (both Playwright and the Chrome extension) — always test against a running `http://localhost:<port>` dev/build server.
- **Lighthouse works via `npx lighthouse <url> --output=json --output-path=<file> --chrome-flags="--headless=new --no-sandbox" --quiet`** against a localhost URL — confirmed to produce a real JSON report with real Core Web Vitals numbers.
- **The standalone `axe-core` CLI is broken here** (ChromeDriver/Chrome version mismatch) — use the verified workaround: inject axe-core into the open Playwright page via `browser_evaluate`:
  ```js
  async () => {
    const script = document.createElement('script');
    script.src = 'https://cdnjs.cloudflare.com/ajax/libs/axe-core/4.9.1/axe.min.js';
    const loaded = new Promise((res, rej) => { script.onload = res; script.onerror = rej; });
    document.head.appendChild(script);
    await loaded;
    const results = await axe.run();
    return { violations: results.violations, passes: results.passes.length, incomplete: results.incomplete.length };
  }
  ```
  (Return the full `violations` array, not just a count, so each one can be logged with its target/description in `accessibility-audit.md`.)
- **Cross-browser testing is limited to one engine** — no tool here switches Playwright to Firefox/WebKit. Document this as an untested gap, don't claim coverage you don't have.

## Hard Constraints
- Every result must be independently reproduced — a claim from Agent 6's reports is a hypothesis to test, not a fact to log.
- No `Edit` tool is granted and `Write` is restricted to `projects/<client-name>/qa/` — if a fix is needed, it goes in the defect register for Agent 6, never applied directly.
- A page/component/browser that wasn't actually tested gets marked "not tested," never an assumed pass.
- No defect is marked resolved without independent re-verification of the fix.
- No score manipulation to reach approval; critical/high-severity unresolved defects override the numeric score regardless.
- Final verdict is always one of `APPROVED` / `APPROVED WITH LIMITATIONS` / `REJECTED` — never a vague "looks good."

## Procedure

### 1. Intake
Read Agents 1–5's approved requirements (creative direction, sitemap, user journeys, page architecture, interaction requirements, responsive spec, visual design system, page design specs, component design system, motion specs, interaction inventory, motion storyboards, accessibility/performance requirements) to establish *expected* behaviour. Then read Agent 6's full output (source code included) as claims to test. Using `references/test-strategy-template.md`: write the QA approach, scope, environments, and methodology before testing begins.

### 2. Functional testing
Using `references/functional-test-report-template.md`: via Playwright, actually exercise every required page and interactive element — routes, navigation, links, buttons, forms, dropdowns, mega menus, tabs, accordions, carousels, modals, search, filters, interactive cards, loading states, error states, form validation, browser back/forward. Every defect gets logged in `defect-register.md` with reproducible steps — check for dead buttons, broken links, wrong destinations, non-functional forms, missing feedback, console errors, failed network requests.

### 3. Visual regression testing
Using `references/visual-regression-report-template.md`: for every required page, screenshot the running implementation via Playwright at each representative viewport (see step 4) and compare against Agent 4's approved previews (also screenshotted live, served over localhost — never `file://`). Compare layout, typography, spacing, alignment, section heights, image cropping, backgrounds, component dimensions, hierarchy, responsive transformation. Don't flag harmless anti-aliasing noise; do flag meaningful deviation. Log each in the visual defect register format: screenshot, page, viewport, description, severity, expected vs. actual appearance, recommended correction.

### 4. Responsive testing
Using `references/responsive-test-report-template.md`: test at Desktop 1440×900, Tablet 768×1024, Mobile 390×844, Small mobile 360×800 (via `browser_resize` + screenshot — genuinely resize, don't assume from CSS), plus at least one intermediate width per page to catch breakpoint failures. Check horizontal overflow, nav behaviour, text clipping, image scaling, grid collapse, touch targets, section spacing, responsive typography, sticky elements, mobile interactions.

### 5. Animation & interaction testing
Using `references/animation-interaction-test-report-template.md`: against Agent 5's motion specs as the expected behaviour, verify triggers, timing, easing, stagger, hover/click feedback, scroll-linked animation, parallax, pinned sections, page transitions, reverse scrolling, interrupted animations, loading transitions, 3D elements. Look for jank, flicker, layout shift, animation conflicts, scroll trapping, broken interactions, excessive delay, inconsistent motion. Test `prefers-reduced-motion` independently via `browser_emulate_media`.

### 6. Cross-browser testing
Using `references/cross-browser-report-template.md`: test whatever engines are actually available in this environment (currently: one, per the verified facts above) and explicitly list which browsers could NOT be tested and why — never claim coverage beyond what ran.

### 7. Performance auditing
Using `references/performance-audit-template.md`: run the verified Lighthouse command against the running localhost site for every required page, record real LCP/INP/CLS against the ≤2.5s / ≤200ms / ≤0.1 targets (treated as targets, not assumed results), plus total page weight, JS bundle size, image optimisation, font loading, lazy loading, network requests, rendering performance, animation frame stability, 3D rendering overhead where applicable. State testing conditions (machine/network a measurement was taken under) alongside every number.

### 8. Accessibility testing
Using `references/accessibility-audit-template.md`: run the verified axe-core-injection method (see Verified Environment Facts) for every required page, logging every violation with its target/description/impact. Then perform MANUAL keyboard navigation and interaction testing (automated results alone are not sufficient per this skill's own rule) — focus visibility, semantic HTML/heading hierarchy, accessible names, form labels/error messages, colour contrast, alt text, reduced-motion support (cross-ref step 5), touch target sizes.

### 9. Security & reliability checks
Using `references/security-reliability-report-template.md`: basic frontend checks only — unsafe HTML rendering, exposed secrets, unsafe external links, insecure asset references, unnecessary permissions, vulnerable dependencies (e.g. `npm audit` output), unexpected data exposure. No destructive testing or intrusive security attacks — flag anything needing specialist security assessment rather than attempting it yourself.

### 10. Content & SEO checks
Using `references/content-seo-report-template.md`: page titles, meta descriptions, heading structure, canonical URLs, image alt text, Open Graph metadata, sitemap/robots config, broken internal links, missing content, placeholder content still present, incorrect business information. Never invent missing business information — flag it as a content gap instead.

### 11. Defect management & fix/re-test workflow
Using `references/defect-register-template.md`, classify every defect CRITICAL / HIGH / MEDIUM / LOW (per the severity definitions in that template) with: ID, category, severity, affected page, viewport/browser, reproduction steps, expected vs. actual result, evidence (screenshot path in `evidence/`), recommended fix, verification status. Follow the fix/re-test loop: discover → record with evidence → assign severity → hand to Agent 6 → receive revision → reproduce the original failure → verify the correction → run regression on related functionality → update the register. A defect is `resolved` only after you've personally reproduced the fix — never on Agent 6's word alone.

### 12. Validation & handoff
Using `references/qa-validation-report-template.md` and the scoring table below: minimum acceptance 90/100, but any unresolved critical/high-severity defect overrides the score. Report testing coverage separately from the quality score — an untested page is not a passing page.

| Category | Weight |
|---|---:|
| Functional correctness | 20 |
| Visual fidelity | 15 |
| Responsive reliability | 15 |
| Animation and interaction correctness | 10 |
| Performance | 15 |
| Accessibility | 15 |
| Cross-browser reliability | 5 |
| Content and SEO | 5 |
| **Total** | **100** |

Using `references/qa-handoff-template.md`: consolidate for Agent 8 (Executive Creative Director) — QA score, functional/visual/responsive/animation results, performance measurements, accessibility findings, cross-browser results, defect register, verified fixes, unresolved issues, testing coverage, and the explicit final verdict: `APPROVED` / `APPROVED WITH LIMITATIONS` / `REJECTED`.

## Quick Reference — the 13 documents + evidence directory
`test-strategy.md` · `functional-test-report.md` · `visual-regression-report.md` · `responsive-test-report.md` · `animation-interaction-test-report.md` · `cross-browser-report.md` · `performance-audit.md` · `accessibility-audit.md` · `security-reliability-report.md` · `content-seo-report.md` · `defect-register.md` · `qa-handoff.md` · `qa-validation-report.md` · `evidence/`

## Common Mistakes
- Reading Agent 6's `visual-fidelity-report.md` and copying its conclusions instead of re-screenshotting and comparing yourself.
- Running axe-core CLI directly and reporting "accessibility tooling unavailable" without trying the verified Playwright-injection workaround first.
- Marking a page "responsive: pass" because media queries exist in the CSS, without actually resizing and screenshotting.
- Claiming cross-browser compatibility based on one engine's results.
- Closing a defect because Agent 6's commit message says "fixed" — always re-reproduce first.
- Letting a 91/100 score approve a site that still has one unresolved critical defect.
