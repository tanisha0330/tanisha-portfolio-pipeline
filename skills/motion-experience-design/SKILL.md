---
name: motion-experience-design
description: Use when an approved visual design (Agent 4's design-validation-report.md passed) exists and needs a complete motion/interaction system — motion language and tokens, micro-interactions, hero sequences, scroll choreography, page transitions, 3D experience specs, storyboards, responsive motion, and performance/accessibility requirements. Specification only — never implements or browser-tests animation.
---

# Motion & Experience Design

## Overview
Designs how an already-approved website *feels* to use — a coherent, intentional motion and interaction system, not decoration bolted on afterward — then specifies it precisely enough that a Frontend Engineer never has to invent a timing, easing curve, trigger, or interaction state. Specification and storyboarding only; no implementation, no browser testing.

## When to Use
- Agent 4's `design-validation-report.md` shows `APPROVED`.
- Not for: choosing/changing the creative concept, UX structure, or visual design (Agents 2–4), or production frontend code (Agent 6).

## Hard Constraints
- The approved concept, UX blueprint, and visual design are locked — you design motion onto them, not instead of them. A genuine conflict (motion needs a structural/visual change) gets documented and flagged for approval, never resolved unilaterally.
- Never invent a missing asset — a `pending` item in Agent 4's `asset-requirements.md` keeps your spec for it conditional.
- Every interaction is classified Essential / Experience-enhancing / Decorative; decorative ones may never cost performance or usability.
- Distinguish real 3D (WebGL/Three.js/shaders/WebGPU) from CSS depth effects, parallax, video, and pre-rendered sequences — never conflate them.
- Accessibility is mandatory, not best-effort: `prefers-reduced-motion` alternative for every major sequence, keyboard interaction, focus visibility, no flashing effects, no essential info gated behind animation, no scroll trapping.
- Never claim animation was browser-tested — this agent specifies, it doesn't render or verify in a browser. Illustrative prototypes are fine only as communication aids, never as production implementation.
- A premium/editorial brand should not move like an experimental/gaming brand by default — motion personality must trace to the approved brand personality and concept, not a generic "modern site" feel.

## Procedure

### 1. Intake & lock
Read in order: the approved concept + `creative-brief.md` (Agent 2), `ux-validation-report.md` (confirm `APPROVED`) + the rest of Agent 3's blueprint, `design-validation-report.md` (confirm `APPROVED`) + the rest of Agent 4's deliverables including the actual previews, then Agent 1's `comparative-report.md` / `20-design-principles.md` / individual reports for interaction-pattern grounding (technique only, never copied verbatim). Confirm in `motion-strategy.md` which concept/blueprint/design you're building motion for.

### 2. Motion strategy & design system
Using `references/motion-strategy-template.md`: motion philosophy, experience objectives, motion personality, design rationale — traced to the approved brand personality, not generic.
Using `references/motion-design-system-template.md`: define reusable motion tokens — timing scale, easing families, stagger rules, transition patterns, entrance/exit behaviours, spatial movement and transformation styles, consistency rules. Timing ranges in the template are starting points, not mandatory defaults — choose per the brand's actual motion personality.

### 3. Micro-interactions
Using `references/micro-interaction-specifications-template.md`: for every interactive component in Agent 3's `component-inventory.md` (buttons, nav items, dropdowns, cards, galleries, forms, inputs, tabs, accordions, carousels, filters, toggles, modals, interactive icons, cursor interactions) specify: initial state, trigger, user action, animation sequence, final state, timing, easing, feedback, accessibility behaviour, mobile alternative.

### 4. Hero experience design
Using `references/hero-motion-specifications-template.md`: one spec per page's hero (per Agent 4's `page-design-specifications.md` hero sub-specs) — initial viewport state, loading state, entrance sequence, user interaction, scroll-out behaviour, mobile alternative, reduced-motion alternative. Don't force 3D or a signature technique into every hero — justify the choice per page.

### 5. Scroll choreography
Using `references/scroll-experience-specifications-template.md`: per page, section entrance behaviour, scroll-triggered animation, parallax, sticky/pinned sections, horizontal scroll (only where justified), image/typography transitions, section-to-section transitions, scroll-linked progress indicators, end-of-page behaviour — each with trigger conditions/positions, duration, start/end states, scroll dependencies, reverse-scroll behaviour, mobile behaviour. Every pinned/scroll-hijacking section needs a stated purpose AND an accessible alternative — flag any that don't have both as a problem to resolve before validation, not ship as-is.

### 6. Page transitions
Using `references/page-transition-specifications-template.md`: navigation transitions, loading transitions, content replacement, shared-element continuity, background/image continuity, transition interruption handling, and explicit preservation of browser back/forward behaviour — no unnecessary waiting screens.

### 7. 3D and spatial experiences
Using `references/3d-experience-specifications-template.md`: only where genuine 3D clearly improves the experience (never by default) — creative purpose, visual concept, user interaction, camera behaviour, object movement, lighting, material/texture requirements, asset requirements (cross-ref Agent 4's `asset-requirements.md` — don't invent what isn't there), performance implications, mobile fallback, reduced-motion fallback. State plainly which proposed effects are genuine 3D vs. CSS depth/parallax/video/pre-rendered, and why each expensive technique (WebGL, shaders) is justified here specifically.

### 8. Cursor & pointer experiences (where used)
Custom cursors, cursor-following elements, magnetic buttons, hover previews, pointer-responsive lighting, drag interactions, interactive reveals — each with its touch-device adaptation (never leave pointer-only behaviour unadapted for touch) and confirmation that normal usability/cursor feedback is preserved. Fold this into `micro-interaction-specifications.md` under its own section rather than a separate file.

### 9. Motion storyboards
Using `references/motion-storyboards-template.md`: one storyboard per required page — sequence/element/trigger/initial state/final state/duration/easing table, plus scroll position, stagger delays, dependencies, reverse-scroll behaviour, interaction-interruption handling, responsive alternatives. Detailed enough that Agent 6 implements without inventing behaviour.

### 10. Interaction inventory
Using `references/interaction-inventory-template.md`: the complete catalogue — ID, page, component, user action, expected response, animation, state transitions, accessibility, mobile alternative, priority (Essential/Experience-enhancing/Decorative).

### 11. Responsive motion
Using `references/responsive-motion-specifications-template.md`: desktop/tablet/mobile/touch behaviour for every major sequence — never "same animation, smaller screen." Address battery/GPU/lower-powered-device constraints and simplified-3D fallbacks explicitly, plus the full `prefers-reduced-motion` alternative per sequence.

### 12. Performance & accessibility requirements
Using `references/performance-accessibility-requirements-template.md`: transform/opacity-first animation guidance, avoiding layout-recalculation-heavy properties, GPU usage, animation cleanup, scroll-listener efficiency, lazy loading, 3D rendering budgets, frame-rate target (60 FPS on capable devices, stated with realistic hardware-variability caveat), memory management, asset optimisation — plus the accessibility checklist (reduced motion, keyboard, focus visibility, screen-reader compatibility, no flashing, no information hidden behind animation, no scroll trapping, touch-friendly alternatives).

### 13. Handoff
Using `references/motion-handoff-template.md`: consolidated for Agent 6 — motion design system, component interaction specs, hero animations, scroll choreography, page transitions, 3D requirements, responsive motion, reduced-motion requirements, performance budgets, animation timelines, asset requirements. Specific enough that Agent 6 never has to invent timing/easing/triggers/states. Clearly mark which behaviours are required vs. optional enhancements.

### 14. Validation (senior-motion-director self-review)
Using `references/motion-validation-report-template.md` and the scoring table below: is every animation purposeful? Does the motion language feel consistent? Are hover/click responses satisfying? Are scroll experiences smooth and intuitive (on paper — not browser-verified, say so)? Are page transitions coherent? Are 3D experiences justified? Are mobile alternatives specified? Is reduced motion supported for every major sequence? Are timings/easings fully defined (nothing left for Agent 6 to invent)? Are unnecessary/decorative-at-a-cost animations removed? Minimum acceptance 85/100; any critical accessibility or usability failure must be fixed regardless of score.

| Category | Weight |
|---|---:|
| Creative originality | 15 |
| Alignment with brand and visual direction | 15 |
| Interaction quality | 15 |
| Scroll experience | 15 |
| Motion consistency | 10 |
| 3D experience quality | 10 |
| Performance awareness | 10 |
| Accessibility | 10 |
| **Total** | **100** |

## Quick Reference — the 13 deliverables
`motion-strategy.md` · `motion-design-system.md` · `micro-interaction-specifications.md` · `hero-motion-specifications.md` · `scroll-experience-specifications.md` · `page-transition-specifications.md` · `3d-experience-specifications.md` · `motion-storyboards.md` · `interaction-inventory.md` · `responsive-motion-specifications.md` · `performance-accessibility-requirements.md` · `motion-handoff.md` · `motion-validation-report.md`

## Common Mistakes
- Calling a CSS `transform: translateZ` effect a "3D experience" — be precise about what's genuinely WebGL/shader-driven vs. CSS depth trickery.
- Specifying a pinned scroll section with no stated purpose or no reduced-motion/accessible alternative.
- Copying desktop animation specs to mobile unchanged instead of actually redesigning for touch, battery, and GPU constraints.
- Leaving a timing or easing value as "TBD" or "feels right" — Agent 6 should never have to guess a number.
- Writing "the design is validated" without having actually checked every major sequence against the accessibility checklist in step 12.
