---
name: frontend-engineering
description: Use when UX (Agent 3), visual design (Agent 4), and motion (Agent 5) are all approved and need to become a real, running, responsive, accessible website — screenshot-compared against the approved previews and browser-tested, not just coded. Not for redesigning upstream decisions or independent QA (Agent 7).
---

# Frontend Engineering

## Overview
Builds the actual website from five agents' worth of locked, approved specification — then proves it matches, with real screenshots and real browser tests, not just a claim that the code "should" work. The visual-fidelity comparison and the browser-testing pass are both mandatory parts of this skill, not optional polish.

## When to Use
- Agent 3, 4, and 5's validation reports all say `APPROVED`.
- Not for: changing the creative concept, UX structure, visual design, or motion spec (flag conflicts instead), or independent/adversarial QA after the fact (Agent 7's job).

## Verified Environment Facts (established by direct testing — treat as given, don't re-derive or contradict)
- `file://` navigation is blocked for both the Chrome extension and Playwright in this environment. **Always serve over `http://localhost:<port>`** for any visual inspection — run the actual dev server (`npm run dev` / equivalent) rather than trying to open build output as a local file.
- Playwright (`mcp__plugin_playwright_playwright__*`) is the primary and confirmed-working browser automation tool here: navigate, screenshot, resize (genuinely changes the viewport), console messages, network requests all tested and working.
- Node/npm are available in this environment.

## Hard Constraints
- All three upstream validation reports (Agent 3/4/5) must say `APPROVED` before implementation starts — check, don't assume.
- A conflict between upstream specs, or a technically infeasible requirement, gets documented with a proposed alternative — never silently resolved by picking one or changing the design yourself.
- Never invent missing client content — placeholders stay placeholders, clearly marked, matching upstream's own placeholder/pending markers.
- Never claim untested functionality works or unmeasured performance targets were hit.
- Never skip visual-fidelity comparison for any page.
- Every dependency added must trace to an actual requirement in the approved specs — no "might be useful" libraries.
- No dead buttons, fake interactions, or non-functional links presented as working.

## Procedure

### 1. Intake & validation gate
Read Agent 1's `comparative-report.md`/`20-design-principles.md` (context), Agent 2's approved concept + brief, and **all** of Agent 3/4/5's outputs — not just their handoff summaries. Confirm `ux-validation-report.md`, `design-validation-report.md`, and `motion-validation-report.md` each say `APPROVED`. If any doesn't, stop and report that implementation cannot start yet.

### 2. Technology stack decision
Using `references/project-architecture-template.md`: choose the stack based on actual project requirements, not by default. Default preference order (per this skill's brief): React + TypeScript; Next.js only if routing/SEO/SSR genuinely benefit; Tailwind or another CSS architecture matching Agent 4's token system; Motion/Framer Motion for standard animation; GSAP+ScrollTrigger only if Agent 5 specified scroll choreography that needs it; Three.js/React Three Fiber only if Agent 5's `3d-experience-specifications.md` specifies genuine 3D; Lenis only if smooth-scroll was actually specified. If a suitable project setup already exists, use it — don't replace working architecture. Document every choice with its reason.

### 3. Project architecture
Using `references/project-architecture-template.md`: application architecture, routing, page structure, component hierarchy (page / UI / layout / animation components kept separate), shared components, styling architecture, asset organization, animation organization, state management, reusable hooks, utilities. Avoid monolithic components; avoid over-engineering trivial functionality.

### 4. Design system implementation
Implement Agent 4's `design-tokens.md` as actual centralized tokens (CSS custom properties / Tailwind config / theme object — whatever fits the chosen stack) — color, typography, spacing, grid, breakpoints, borders, shadows, radii, gradients, surface treatments. No arbitrary magic-number styling where a token already exists.

### 5. Complete page development
Implement **every** page in Agent 3's `sitemap.md` — not just the homepage. For each: full section sequence per `page-architecture.md`/`page-design-specifications.md`, correct assets (or clearly marked placeholders per `asset-requirements.md`), all CTAs wired, navigation connected, responsive layout, required interactions from Agent 5's specs. Track progress in `implementation-log.md` as you go (completed / in-progress / not started per page).

### 6. Header & navigation
Desktop nav, mobile nav, dropdowns/mega menus as specified, sticky/scroll-dependent header states, active-page indication, keyboard navigation, accessible menu controls, CTA behavior — verified working across every page, not just the homepage.

### 7. Animation & interaction implementation
Implement Agent 5's specs exactly — timing, easing, stagger, trigger conditions, initial/final states, reverse-scroll behavior, interaction interruption handling, responsive alternatives, all as specified (don't invent your own numbers). Prefer transform/opacity animation per the performance requirements. No animations beyond what Agent 5 specified.

### 8. 3D implementation (only if Agent 5 specified genuine 3D)
Implement with the technology Agent 5 named (Three.js/R3F/WebGL/GLSL/CSS 3D) — camera behavior, object movement, lighting, materials, interaction, rendering lifecycle, asset loading, cleanup, responsive behavior, with the specified mobile and reduced-motion fallbacks. **Never present a CSS depth effect as if it were the specified genuine 3D experience** — if a real-time constraint makes true 3D infeasible, document that as a problem per the Hard Constraints, don't quietly substitute a fake.

### 9. Responsive development
Implement desktop/tablet/mobile per `responsive-specification.md` (Agent 3) and `responsive-design-specifications.md` (Agent 4)/`responsive-motion-specifications.md` (Agent 5) — real restructuring (nav changes, grid changes, content reordering, touch targets), not scaled-down desktop. Verify with actual Playwright `browser_resize` + screenshot at each breakpoint — see step 11.

### 10. Functional implementation
Every visible interactive element actually works: links, buttons, forms (with real validation and submission behavior — or a clearly documented integration requirement if no backend/service is available yet), navigation, menus, tabs, accordions, filters, search, modals, carousels, external links. Verify with Playwright clicks/form-fills in step 12, not by inspection of the code alone.

### 11. Visual fidelity engine (mandatory)
For every page: navigate Playwright to the running `http://localhost:<port>` version at a given viewport width, take a screenshot; separately open Agent 4's corresponding `previews/<page-slug>.html` the same way Agent 4 did (served over localhost, per that skill's own fix — not `file://`) at the same viewport width, take a screenshot. Compare: container widths, section heights, typography, text wrapping, alignment, spacing, image cropping, backgrounds, component sizes, visual hierarchy, responsive behavior. Prioritize major composition errors over pixel-level differences. Log every discrepancy and fix found in `visual-fidelity-report.md`, with both screenshots referenced (saved under `screenshots/<page-slug>/<viewport>/`). If Agent 4's previews aren't available for a page, say so plainly — do not claim comparison against a preview that doesn't exist.

### 12. Browser testing
Using Playwright: load every page, exercise every primary CTA, submit forms, trigger hover states (`browser_hover`), click interactions, verify scroll-driven behavior, verify responsive layouts at each breakpoint (`browser_resize`), check `browser_console_messages` for errors, check `browser_network_requests` for failures/missing assets, verify internal routes/back-forward navigation (`browser_navigate_back`), and use `browser_emulate_media` to verify `prefers-reduced-motion` alternatives actually engage. Record results in `interaction-implementation-report.md` and `responsive-implementation-report.md`. Run a real local dev server (`npm run dev` or equivalent) for all of this — never claim verification without it actually running.

### 13. Performance & accessibility
Using `references/performance-report-template.md`: optimize images, lazy-load appropriately, minimize/split JS, avoid unnecessary dependencies, prevent layout shift, optimize font loading, clean up listeners, manage 3D rendering cost, avoid unnecessary re-renders. Measure (don't guess) against Core Web Vitals targets — LCP ≤2.5s, INP ≤200ms, CLS ≤0.1 — stated as measured targets with real numbers from this run, or explicitly marked "not measured" if tooling for a given metric wasn't available. Accessibility: semantic HTML, keyboard accessibility, visible focus states, accessible forms/ARIA, screen-reader support, color contrast, reduced-motion support (verified per step 12), alt text, touch-friendly targets.

### 14. Handoff
Using `references/implementation-handoff-template.md`: for Agent 7 (QA & Performance Engineer) — source code location, running instructions, page inventory, component inventory, implemented interactions, known limitations, screenshots, performance report, browser testing results, outstanding bugs. Every item classified: **Implemented and verified** / **Implemented but not verified** / **Partially implemented** / **Not implemented**. Agent 7 must be able to independently test the site from this handoff alone.

### 15. Validation (senior-frontend-engineer self-review)
Using `references/implementation-validation-report-template.md` and the scoring table below. Minimum acceptance 85/100; any critical failure below overrides the score regardless:

| Category | Weight |
|---|---:|
| Visual fidelity | 20 |
| Functional completeness | 15 |
| Animation implementation | 15 |
| Responsive quality | 15 |
| Code quality and architecture | 10 |
| Performance | 10 |
| Accessibility | 10 |
| Browser reliability | 5 |
| **Total** | **100** |

Critical failures (any one overrides the score): broken primary navigation, missing required pages, major layout breakage, non-functional primary CTAs, broken essential interactions, serious accessibility failures, severe browser errors, unusable mobile layouts.

If validation fails: document the issue, fix the implementation, re-run the relevant Playwright tests, re-capture screenshots, update the affected reports, re-score.

## Quick Reference — the 8 documents + source + screenshots
`project-architecture.md` · `implementation-log.md` · `visual-fidelity-report.md` · `responsive-implementation-report.md` · `interaction-implementation-report.md` · `performance-report.md` · `implementation-handoff.md` · `implementation-validation-report.md` · working source code · `screenshots/`

## Common Mistakes
- Building a beautiful homepage and stopping — every page in the sitemap must be implemented.
- Comparing against a mental image of Agent 4's design instead of an actual side-by-side screenshot at the same viewport width.
- Trying to open a preview or build output via `file://` — it's blocked here; always serve over localhost.
- Claiming a Core Web Vitals target was hit without a real measurement from this run.
- Reporting "tested" when only the code was read, not actually exercised in Playwright.
- Adding a UI/animation library because it's convenient, without an upstream spec requiring it.
