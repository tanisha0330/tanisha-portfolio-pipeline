---
name: ux-information-architecture
description: Use when an approved creative direction (Agent 2's creative-direction-recommendation.md plus the one approved concept file) exists and needs to become a complete UX/IA blueprint — sitemap, journeys, page-by-page architecture, components, interactions, responsive spec, wireframes, and a handoff for a Visual Design Director. Not for visual design, motion implementation, or frontend code.
---

# UX & Information Architecture

## Overview
Translates ONE approved creative concept (never all three, never a blend) into an executable, user-centred website blueprint: sitemap, journeys, page-by-page structure, reusable components, interaction requirements, responsive intentions, and wireframes — so the next two agents (Visual Design Director, then motion/frontend) don't have to re-interpret the creative brief themselves.

## When to Use
- `creative-direction-recommendation.md` exists and names one approved concept.
- Not for: visual design (colour/type/decorative treatment), animation timing/easing/3D implementation, or frontend code — those belong to later agents.

## Hard Constraints
- Work from the approved concept only. If it's unclear which of the three was actually approved, stop and ask — never default to the highest score, never blend two concepts.
- Every page must serve a specific user or business objective — no padding the sitemap to look comprehensive.
- Structure must support the approved concept's actual idea, not flatten it into a generic template (an immersive editorial site ≠ a conversion-focused B2B site, even using the same SKILL).
- No final visual design, no animation choreography/easing/3D implementation, no frontend code.
- Never assume a reference site's mobile behaviour was verified (check Agent 1's reports — several logged it as NOT INSPECTED) — responsive decisions here are proposed UX judgment, labelled as such.
- Never fabricate customer research or business facts — label hypotheses as hypotheses, and flag missing essentials as gaps to ask about instead of inventing them.

## Procedure

### 1. Intake & concept lock
Read, in order: the approved concept file (primary), `creative-direction-recommendation.md`, `creative-brief.md`, `concept-comparison.md` (context), the two non-approved concepts (context only — do not borrow their signature ideas), then Agent 1's `comparative-report.md` and `20-design-principles.md` for grounding. Confirm explicitly (in `ux-strategy.md`) which concept is being executed and cite the recommendation file as the source of that mandate.

### 2. UX strategy
Using `references/ux-strategy-template.md`: restate UX objectives, audience segments, user needs, business objectives, the UX principles this blueprint will hold itself to, and design assumptions (explicitly labelled as assumptions where the client brief didn't specify).

### 3. Information architecture → sitemap
Using `references/sitemap-template.md`: build the complete hierarchy — primary nav, secondary nav, footer nav, main pages, subpages, page relationships, reusable structures. Every page gets a one-line "why this page exists" justification; cut anything that doesn't earn one.

### 4. User research & journey mapping
Using `references/user-journeys-template.md`: identify audience segments, expectations, pain points, questions, motivations, trust requirements, objections, conversion barriers (label client-provided facts vs. hypotheses throughout). Map the primary conversion journey and the important secondary journeys, each with: entry point, user intention, pages/sections visited, key interactions, information required, friction points, desired outcome.

### 5. Page-by-page architecture
Using `references/page-architecture-template.md` (one instance per required page — do not skip to generic Hero/About/Services treatment): for every page specify objective, target audience, user intent, primary CTA, secondary CTA, complete section sequence with each section's specific purpose (not just its name), required content, content hierarchy, suggested layout structure, trust signals, cross-page connections, relevant interactions, mobile considerations. Give the hero section its own sub-spec per `references/page-architecture-template.md`'s hero block: headline objective, supporting message, CTAs, required visual asset/concept, hierarchy, text/visual relationship, potential interaction, initial viewport composition. Where exact copy isn't available, state the messaging objective and mark placeholder copy clearly as placeholder.

### 6. Header, navigation, and reusable components
Using `references/component-inventory-template.md`: specify header structural behaviour (initial state, scrolled state, nav hierarchy, dropdowns/mega menus, mobile nav, sticky behaviour, CTA placement, active-page indication, keyboard/accessibility behaviour) and every other reusable component (purpose, variants, states, content requirements, responsive behaviour) — structure only, no final colours/typography/decoration.

### 7. Interaction requirements
Using `references/interaction-requirements-template.md`: for every required interaction (nav, tabs/accordions, filtering, carousels, forms, product demos, scroll storytelling, content reveals, mobile-specific patterns) state the user-facing behaviour, its purpose, functional states, accessibility requirements, and what later agents (motion/frontend) depend on from this spec — without prescribing timing, easing, or 3D implementation.

### 8. Responsive architecture
Using `references/responsive-specification-template.md`: for every page and important component, specify desktop/tablet/mobile layout intentions, nav transformations, grid restructuring, content reordering, image cropping, typography hierarchy shifts, touch interaction, reduced-motion considerations — each labelled as a proposed design decision grounded in UX principles and client needs, not an assumption inherited from reference-site research.

### 9. Wireframes
Using `references/wireframes-template.md`: produce a low-fidelity wireframe for every required page (structured Markdown layout blocks, and Mermaid diagrams where they clarify flow/hierarchy better than prose) — section sequence, content placement, layout relationships, relative hierarchy, image/media positions, CTA locations, nav structure. No colour, no final typography, no polish — structural clarity only.

### 10. Handoff
Using `references/ux-handoff-template.md`: consolidate for Agent 4 — critical design constraints, structural priorities, open questions, assumptions made, and decisions that must not be changed without approval. Agent 4 should not have to guess the intended structure, but must retain full creative freedom over visual execution.

### 11. Validation (senior-UX-director self-review)
Using `references/ux-validation-report-template.md` and the scoring table below, score the complete output, list issues found, revise the relevant deliverables, and re-score. Minimum acceptance: 85/100 — but any critical usability failure (missing primary CTA, broken conversion journey, missing page a stated objective requires, nav inconsistency) must be fixed regardless of the numeric score. Only mark the work complete once it passes.

| Category | Weight |
|---|---:|
| Information architecture | 15 |
| User journey quality | 15 |
| Page structure completeness | 20 |
| Alignment with creative direction | 15 |
| Content hierarchy | 10 |
| Conversion effectiveness | 10 |
| Responsive architecture | 10 |
| Handoff clarity | 5 |
| **Total** | **100** |

Specifically check for: missing pages, unnecessary pages, inconsistent navigation, weak conversion journeys, missing CTAs, repetitive sections, unclear content hierarchy, missing mobile behaviour, incomplete interaction requirements, unsupported assumptions, and inconsistencies between the wireframes and the page architecture doc.

## Quick Reference — the 9 blueprint deliverables (+ validation report)
`ux-strategy.md` · `sitemap.md` · `user-journeys.md` · `page-architecture.md` · `component-inventory.md` · `interaction-requirements.md` · `responsive-specification.md` · `wireframes.md` · `ux-handoff.md` · `ux-validation-report.md`

## Common Mistakes
- Treating this as a generic UX exercise and producing the same page structure regardless of which concept was approved — the structure must visibly serve that concept's specific idea.
- Writing "Hero / About / Services / Contact" as if that's a complete spec — every section needs its own stated purpose, and pages need sections the generic template wouldn't predict when the concept calls for them.
- Stating a responsive/mobile decision as if reference research proved it works — it didn't (see Agent 1's NOT INSPECTED sections); label your own proposal as a proposal.
- Specifying *how* an animation should feel (easing, duration, 3D rigging) instead of *what* interaction is needed and why — that's scope creep into Agent 5's job.
- Scoring the validation rubric high while a critical usability gap (e.g., no primary CTA on the money page) remains unresolved — the 85-point bar is a floor, not a waiver for named critical failures.
