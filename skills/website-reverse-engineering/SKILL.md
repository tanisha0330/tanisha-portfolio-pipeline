---
name: website-reverse-engineering
description: Use when asked to analyse, research, or reverse-engineer reference websites for design inspiration before designing or building a new site — covers brand/creative analysis, visual and interaction inventories, and producing structured per-site and comparative research reports.
---

# Website Reverse-Engineering

## Overview
Deep, evidence-based analysis of reference websites — never a build step. Produces one structured report per site plus a cross-site comparative report, so design decisions later are grounded in what was actually observed, not assumed.

## When to Use
- Given one or more reference URLs and asked to analyse, research, or extract design inspiration from them.
- Before any design or development work starts on a new site that draws on references.

Not for: actually building/coding a site (out of scope for this skill), or analysing a site you already own/built (that's a normal audit, not reverse-engineering).

## Hard Constraints
- Do not build or code a website.
- Do not copy a design — extract principles, not pixels.
- Do not invent interactions, animations, or behavior you did not witness.
- Tag every claim `[OBSERVED]` (directly witnessed) or `[INTERPRETED]` (your analysis/inference). Never blur the two.
- If a page, breakpoint, or interaction is inaccessible (blocked, broken, timeout, JS canvas you can't probe), write `NOT INSPECTED` with the reason. Never fill the gap with a guess.

## Procedure

For each reference site:

1. **Set up output location**: `research/<site-slug>.md` (slug = domain, e.g. `grids03-obys-agency.md`).
2. **Inspect live first.** Use `claude-in-chrome` to load the site, scroll through every major section, hover interactive elements, resize to desktop/tablet/mobile widths, and screenshot key states (hero, mid-scroll, footer, hover state, mobile view). This is the only way to catch animation, scroll-triggered motion, hover states, and 3D/WebGL experiences.
3. **Fall back / supplement with `firecrawl_scrape`** (`formats: markdown, links, screenshot`) for fast structural passes (page list, headings, nav/footer text) or when a page can't be reached live.
4. **Walk the 12 analysis dimensions** (see template) taking notes tagged `[OBSERVED]`/`[INTERPRETED]` as you go — don't wait until the end to reconstruct from memory.
5. **Fill `references/research-report-template.md`** with the findings, save to `research/<site-slug>.md`.
6. **Log any `NOT INSPECTED` items honestly** in the report's own section for that — don't bury them.

After all sites are done:

7. **Fill `references/comparative-report-template.md`** — shared patterns, divergences, and concrete opportunities for an original design that isn't a remix of any single reference. Save to `research/comparative-report.md`.

## Quick Reference — the 12 dimensions
Brand identity & positioning · Creative concept & design philosophy · Target audience & intended UX · Colour/typography/visual hierarchy · Navigation/headers/footers/page structure · Hero sections & content layout · Spacing/grids/composition · Animations/transitions/hover/scroll · Interactive & 3D elements · Responsive behaviour · What makes it memorable · What's reusable without copying.

## Common Mistakes
- Writing interpretation as if it were observed fact ("the site uses a sticky nav" when you never actually scrolled to check it stays sticky).
- Skipping mobile/tablet breakpoints because the desktop pass felt complete.
- Treating a scrape-only pass as sufficient for a site that's animation/interaction-heavy — go back and inspect live.
- Letting the comparative report just list each site again instead of synthesizing cross-site patterns and gaps.
