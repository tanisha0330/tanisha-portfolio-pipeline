---
name: visual-design-direction
description: Use when an approved creative direction (Agent 2) and an approved UX/IA blueprint (Agent 3's ux-validation-report.md passed) both exist and need to become a complete, inspectable high-fidelity visual design — design tokens, visual identity, page-by-page visual specs, component library, and actual browser-rendered HTML/CSS previews. Not for motion timing/3D implementation or production frontend code.
---

# Visual Design Direction

## Overview
Translates an approved creative concept + approved UX/IA blueprint into a cohesive visual design system and page-by-page visual specification, then *actually renders and inspects* static HTML/CSS previews of every required page — because written descriptions alone don't catch bad hierarchy, weak contrast, or broken composition. Hands off to a Motion Designer and a Frontend Engineer without prescribing their jobs.

## When to Use
- Agent 3's `ux-validation-report.md` shows `APPROVED`.
- Not for: choosing/replacing the creative concept (Agent 2), redesigning the sitemap/page structure (Agent 3), animation choreography (Agent 5), or production frontend code (Agent 6).

## Hard Constraints
- The approved concept and the approved UX blueprint are both structural truth — you execute visual expression on top of them, you don't re-decide them. A conflict between the two (e.g. the blueprint's section sequence seems to fight the concept's signature idea) gets flagged in `design-validation-report.md`, not silently resolved.
- Never copy a reference site's specific photograph, illustration, 3D asset, or exact composition — study technique, don't reproduce execution.
- Never specify animation timing/easing/3D rigging — describe what moves and why, leave how to Agent 5.
- Never produce production code/architecture — previews are static, inspectable prototypes only (no backend, no business logic, no production-grade animation).
- Never default to generic patterns without a stated reason: no unearned purple gradients, no identical 3-column feature grids, no glassmorphism/floating elements used "because it looks nice" rather than because the concept calls for it.
- Never claim a preview was rendered/inspected without actually doing it — verify tool availability first (see Procedure step 7) and document honestly if unavailable.

## Procedure

### 1. Intake & concept + blueprint lock
Read in this order: `creative-direction-recommendation.md` + the approved concept file (the mandate), the other two concept files (context only), `creative-brief.md`, `comparative-report.md` + `20-design-principles.md` (technique grounding), then all ten of Agent 3's `ux-architecture/` files — `ux-validation-report.md` first, to confirm it's `APPROVED` before anything else. If any client brand assets/guidelines were provided, read those too. Confirm explicitly in `design-strategy.md` which concept + which UX blueprint you are executing.

### 2. Design strategy
Using `references/design-strategy-template.md`: state the visual philosophy, art direction, how the approved concept's central idea is being interpreted visually, design rationale, and creative constraints inherited from Agents 2 and 3.

### 3. Design tokens
Using `references/design-tokens-template.md`: define the complete token system — colour (primary/secondary/accent/background/surface/text/border/semantic, light+dark variants if required, real hex values, purpose of each), typography (real typeface choices with licensing/availability notes, full hierarchy, weights, line-height, letter-spacing, responsive scaling), spacing (base unit, section spacing, container widths, grid gaps, component spacing, vertical rhythm), layout (grid architecture, columns, max-widths, alignment rules, breakpoints, section composition patterns), and additional tokens (radius, shadow, border, blur/glass, gradient, image/surface treatment) — every token choice traced to the approved concept, not generic defaults.

### 4. Visual identity
Using `references/visual-identity-template.md`: define overall visual personality, composition philosophy, photography/illustration style, graphic elements, text treatments, background treatments, the visual metaphor/signature element (inherited from the concept, now made visually concrete), decorative language, and the consistency rules that keep every page feeling like one brand.

### 5. Page-by-page visual design
Using `references/page-design-specifications-template.md` (one instance per page in Agent 3's `sitemap.md` — do not stop at the homepage): for every page, specify overall composition, header appearance, hero layout (full sub-spec per the hero block below), typography placement, content hierarchy, image/media placement, grid/alignment, background treatment, section transitions, CTA styling, component appearances, footer design, responsive variations. Each page should feel like the same brand while keeping its own visual personality — do not force identical section layouts across structurally different pages.

**Hero sub-spec per page:** composition, headline placement, typography treatment, supporting text, CTA arrangement, visual asset, background, depth/layering, negative space, image cropping, focal point, responsive transformation. Use techniques like oversized type, edge-bleeding layouts, split composition, full-screen experiences, editorial arrangement, asymmetric grids, or spatial composition only where the concept and page objective actually call for it — not indiscriminately.

### 6. Component design system
Using `references/component-design-system-template.md`: design every component Agent 3's `component-inventory.md` actually requires (don't invent components nothing calls for) — default/hover/active/focus/disabled/loading appearance, responsive behaviour, variants.

### 7. Build and inspect actual previews
**This step is mandatory — written specs alone don't satisfy it.**

a. First, check capability honestly: call `tabs_context_mcp` with `createIfEmpty: true`. If the Chrome extension doesn't connect, stop pretending a visual inspection is possible — document the limitation plainly in `design-validation-report.md` and proceed with written specs only, clearly labelled as *not visually verified*.

b. Write a static, self-contained HTML/CSS prototype per required page to `previews/<page-slug>.html` using `references/preview-skeleton.html` as the starting structure (CSS custom properties wired to `design-tokens.md`'s values). Use realistic content pulled from the brief/page-architecture — not lorem ipsum — and clearly labelled placeholder images where real assets don't exist yet. Implement the page's actual section sequence and responsive behaviour (real CSS, real breakpoints — not just a description of one).

c. **Serve the previews over a local static HTTP server before navigating to them — `file://` navigation is confirmed blocked by this environment's Chrome automation tool.** Start a lightweight static server scoped to the `previews/` directory (e.g. `python -m http.server <port>` run in the background via `Bash`), verify it responds (a quick `curl` status check), then `navigate` to `http://127.0.0.1:<port>/<page-slug>.html` in a fresh tab (`tabs_create_mcp`). Screenshot at desktop width, then `resize_window` to tablet (~834×1200) and mobile (~390×844) and screenshot again at each — honestly logging in `responsive-design-specifications.md` if resize doesn't take effect in this environment, the same way Agent 1 had to. Close tabs you created and stop the server when done inspecting. `Bash` is scoped to this one purpose only — never use it for builds, installs, or anything beyond serving static files.

d. Write `previews/README.md` explaining what's in the directory and how a human opens each file directly in a browser by double-clicking it (no server needed for a human viewer — the local-server step above is only how *this agent* gets a screenshot for its own QC pass).

### 8. Responsive design specification
Using `references/responsive-design-specifications-template.md`: real breakpoint values, and explain layout transformations as actual restructuring (nav changes, grid changes, typography scaling, image repositioning, section reordering, content prioritization, touch spacing, reduced-motion) — not "same but smaller." Cross-reference what you actually observed in step 7's screenshots where available; label anything not visually verified.

### 9. Asset requirements
Using `references/asset-requirements-template.md`: for every required visual asset — name, purpose, intended style, subject, composition, aspect ratio, placement, crop behaviour, required resolution, status (existing/generated/sourced/pending). No reference-site assets copied; placeholders clearly marked as placeholders, never presented as final.

### 10. Handoff
Using `references/design-handoff-template.md`: consolidated for Agent 5 (page compositions, component states, visual interaction targets, layering/depth, elements needing motion, 3D asset requirements, scroll-storytelling opportunities, visual transitions) and Agent 6 (design tokens, page specs, component library, responsive layouts, asset requirements, the actual previews, implementation constraints) — detailed enough that neither has to guess, without prescribing either agent's actual job (no animation timelines, no frontend architecture).

### 11. Validation (senior-design-director self-review)
Using `references/design-validation-report-template.md` and the scoring table below: **inspect the actual rendered screenshots from step 7**, not just the source code or written specs. Score, list issues, revise, re-render, re-inspect, re-score. Minimum acceptance 85/100; any critical visual/responsive failure (broken layout, mobile overflow, missing hierarchy, unreadable contrast) must be fixed regardless of score. If previews couldn't be rendered (step 7a), say so plainly here rather than scoring as if they had been.

| Category | Weight |
|---|---:|
| Visual originality and distinctiveness | 20 |
| Alignment with approved creative direction | 15 |
| Visual hierarchy and typography | 15 |
| Composition and layout quality | 15 |
| Brand consistency | 10 |
| Component design quality | 10 |
| Responsive visual quality | 10 |
| Asset and imagery direction | 5 |
| **Total** | **100** |

Specifically check for: generic layouts, repetitive compositions, inconsistent spacing, weak typography, poor image crops, unbalanced whitespace, unnecessary decoration, missing hierarchy, unclear CTAs, inconsistent component variants, mobile overflow, layout breakage.

## Quick Reference — the 9 documents + previews directory
`design-strategy.md` · `design-tokens.md` · `visual-identity.md` · `page-design-specifications.md` · `component-design-system.md` · `responsive-design-specifications.md` · `asset-requirements.md` · `design-handoff.md` · `design-validation-report.md` · `previews/` (+ `previews/README.md`)

## Common Mistakes
- Approving a design because the written spec reads well, without actually opening the rendered preview — the whole point of step 7/11 is that code-that-runs ≠ design-that-works.
- Claiming a preview was inspected after a failed `navigate`/screenshot call — if Chrome wasn't available, say so; don't backfill a description as if it were observed.
- Reusing one hero/section layout across every page "for consistency" — consistency comes from the token system and visual language, not from flattening every page's composition.
- Treating `20-design-principles.md` the way Agent 2 was told not to — apply only the principles and reference techniques that serve this concept, don't tile the whole list onto the design.
- Writing animation descriptions with specific durations/easing — that's Agent 5's job; describe the *what* and *why*, not the *how*.
