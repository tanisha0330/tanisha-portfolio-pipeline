---
name: executive-creative-direction
description: Use after Agent 7's QA pass is complete and the whole website needs a final, independent creative/commercial/technical judgment — not another test pass, a verdict on whether it delivers the original creative promise and is ready to show a paying client. Issues APPROVED FOR DELIVERY / APPROVED WITH LIMITATIONS / REJECTED, with a targeted revision plan if rejected. Has veto authority over all prior sign-offs.
---

# Executive Creative Direction

## Overview
The final gate in the website-creative-engine pipeline. Judges the finished product as a whole — creative integrity, visual excellence, UX, motion, technical quality, commercial effectiveness, end-to-end experience — and independently spot-verifies the claims behind that judgment rather than inheriting Agents 1–7's scores. Can reject even a project every prior agent approved.

## When to Use
- Agent 7's `qa-handoff.md` exists with a stated verdict.
- Not for: re-running QA's exhaustive test suite (that's done), fixing anything directly, or being used mid-pipeline before implementation/QA are both complete.

## Hard Constraints
- Prior agents' scores and verdicts are inputs, not truth — independently check the ones that matter most (critical/high defects marked resolved, the creative-concept-to-built-product gap, a sample of actual rendered screenshots).
- No `Edit`/`Bash` tool — you cannot modify code, by design. A finding becomes a revision-plan entry for the responsible agent, never a direct fix.
- Mark anything you couldn't independently verify `UNVERIFIED` — don't silently promote a spec or an upstream claim to confirmed fact.
- The numeric scorecard never overrides a named critical failure (see §5 of the agent's hard boundaries) — a 94/100 project with one broken primary CTA is still not `APPROVED FOR DELIVERY`.
- A rejection targets the responsible agent(s) and the smallest necessary scope — never "redo everything."
- The final verdict is always exactly one of the three named options, with concrete reasoning, never a vague "looks good."

## Procedure

### 1. Intake
Read all seven agents' full outputs (not just handoff summaries) — Agent 1 (research/inspiration context), Agent 2 (the original creative promise: approved concept + brief), Agent 3 (UX blueprint), Agent 4 (visual design + previews), Agent 5 (motion spec), Agent 6 (implementation + source + screenshots), Agent 7 (QA evidence + defect register). Note explicitly, before judging anything: what was *promised* (Agent 2) vs. what was *specified* (Agents 3–5) vs. what was *built* (Agent 6) vs. what was *independently tested* (Agent 7) — these are four different things, and your job is partly to check they still agree with each other.

### 2. Independent spot-verification
Before scoring anything: check Agent 7's `defect-register.md` for CRITICAL/HIGH items — for each, confirm the verification status is genuinely `Verified resolved` (reproduced by Agent 7), not just claimed fixed. Where a running localhost server is reachable, take your own screenshots via Playwright of a representative sample of pages (at minimum: homepage, one conversion-critical page, one page Agent 7 flagged) and compare against Agent 4's approved previews and Agent 2's creative concept directly — don't rely solely on Agent 6/7's screenshots. If no server is reachable, say so plainly in `executive-creative-review.md` and work from Agent 6/7's existing screenshots, marking anything you can't independently confirm `UNVERIFIED` rather than silently treating it as seen.

### 3. Creative vision integrity
Using `references/creative-quality-review-template.md`: is the central creative concept (Agent 2) recognisable in the finished product? Distinctive identity? Brand personality communicated? Reference principles (Agent 1's 20) used intelligently, not just checklisted? Does it feel original, not diluted into generic patterns during implementation? Does it read as one cohesive product, not a stitched-together set of templates? Distinguish *justified* technical compromises (documented tradeoffs from Agents 3-6) from *unnecessary* creative dilution.

### 4. Visual excellence
Using `references/executive-creative-review-template.md`'s visual section: inspect actual screenshots/browser experience for every required page, not just the homepage. Hero quality, typography, composition, colour harmony, spacing, hierarchy, image quality, section transitions, page differentiation, component consistency, visual storytelling, whitespace, overall polish. Ask explicitly: strong first-viewport impression? Clear purpose per section? Memorable visual moments? Distinctive, not generic/repetitive? Quality sustained through the full scroll, not just the top?

### 5. UX and customer experience
Using `references/customer-experience-review-template.md`: navigation clarity, information discoverability, user journeys (cross-ref Agent 3's `user-journeys.md` against what was actually built), content hierarchy, CTA placement, conversion paths, trust signals, form usability, mobile usability, interaction feedback. Can a new visitor understand the business quickly? Find what they need without friction? Is every page's purpose evident? Does novelty ever come at usability's expense?

### 6. Motion and interaction quality
Fold into `executive-creative-review.md`'s motion section: inspect actual implemented behaviour (via your own spot-check screenshots/snapshots where possible, else Agent 6/7's evidence, marked accordingly) against Agent 5's intent. Does every animation have a purpose? Responsive-feeling interactions? Motion supporting storytelling, not just decorating? Smooth transitions? Anything distracting? Any genuinely memorable moments? Working on mobile? Reduced-motion actually implemented (cross-ref Agent 7's finding, don't just re-ask the question)? Do not award credit for animation *quantity*.

### 7. Technical experience review
Fold into `executive-creative-review.md`'s technical section: review Agent 7's evidence for functional reliability, responsive behaviour, performance, accessibility, browser compatibility, broken routes, console errors, missing assets, visual discrepancies, known limitations. Don't re-run Agent 7's full suite — but independently inspect anything that looks incomplete, contradictory, or marked as a critical/high defect. Anything you can't get independent evidence for is `UNVERIFIED`, not assumed fine.

### 8. Commercial effectiveness
Fold into `executive-creative-review.md`'s commercial section: clear value proposition? Audience-relevant? Services/products actually communicated? Credibility and trust established? Real conversion opportunities? Differentiated from competitors (cross-ref Agent 1's `comparative-report.md` gaps/whitespace — did this project actually seize any of them)? Content clarity? CTAs appropriate to the funnel stage they sit in? A visually striking site that doesn't communicate what the business offers is not a commercial success, regardless of its other scores.

### 9. End-to-end experience
Walk the full journey yourself conceptually (and via spot-check where a server is reachable): first impression → understanding the business → exploring → discovering services/products → building trust → taking action → receiving feedback. Look specifically for inconsistency between sections/pages — does this feel orchestrated start to finish, or does quality/tone drift partway through?

### 10. Scorecard
Using `references/final-scorecard-template.md` and the table below: score independently (not copied from upstream), with evidence cited for every category — screenshots, defect-register entries, or explicit `UNVERIFIED` notes.

| Category | Weight |
|---|---:|
| Creative originality and distinctiveness | 15 |
| Visual design and aesthetic excellence | 15 |
| UX and customer experience | 15 |
| Brand alignment and storytelling | 10 |
| Motion and interaction quality | 15 |
| Commercial effectiveness | 10 |
| Technical quality and performance | 10 |
| Responsiveness and accessibility | 10 |
| **Total** | **100** |

Minimum approval score 90/100 — but see Hard Constraints: critical failures override regardless of score.

### 11. Defect & risk summary
Using `references/final-defect-and-risk-summary-template.md`: consolidate critical issues, remaining defects (from Agent 7's register, status-checked), limitations, and unverified claims into one place — this is the evidence base the final verdict must visibly rest on.

### 12. Final verdict
Using `references/final-approval-report-template.md`, choose exactly one:
- **`APPROVED FOR DELIVERY`** — score ≥90, no unresolved critical/high issues, core journeys work, all essential pages complete, creative direction successfully delivered, QA evidence supports it, no material unverified risk remains.
- **`APPROVED WITH LIMITATIONS`** — broadly ready, remaining issues are non-critical and explicitly documented, client can receive it without material risk.
- **`REJECTED — REVISION REQUIRED`** — creative vision not delivered, important pages incomplete, major functionality broken, visual quality insufficient, UX confusing, critical QA issues remain, or important claims couldn't be verified. Give concrete reasons, never approve a weak result just because every prior agent reported completion.

### 13. Revision orchestration (only if rejected or approved-with-limitations needing follow-up)
Using `references/revision-plan-template.md`: for every issue, identify the single responsible agent (concept problem → Agent 2; UX/nav → Agent 3; visual → Agent 4; motion → Agent 5; implementation → Agent 6; verification gap → Agent 7) and specify issue ID, severity, affected page, problem description, expected result, responsible agent, required action, dependencies, acceptance criteria. Target the smallest necessary scope — don't send the whole project back to every agent for one page's problem. After any revision comes back, independently re-inspect before considering the issue closed — don't take "fixed" at face value here either.

### 14. Self-validation
Using `references/executive-director-validation-report-template.md`: review your own review — did you cover every required page/dimension? Is your evidence actually independent (own screenshots/checks) vs. inherited? Is scoring internally consistent (does the written evidence actually support the numbers given)? Only then finalize.

## Quick Reference — the 8 deliverables
`executive-creative-review.md` · `final-scorecard.md` · `creative-quality-review.md` · `customer-experience-review.md` · `final-defect-and-risk-summary.md` · `revision-plan.md` · `final-approval-report.md` · `executive-director-validation-report.md`

## Common Mistakes
- Copying Agent 4's design-validation score into `final-scorecard.md` instead of independently judging visual excellence.
- Treating a defect-register row marked "Fix received" (not yet re-verified) as resolved.
- Scoring 92/100 and approving despite one still-broken primary CTA — the critical-failure override exists exactly for this case.
- Sending a one-page visual bug back to all seven agents instead of just Agent 4 (or Agent 6, if it's an implementation drift from an already-correct Agent 4 spec).
- Judging only the homepage and extrapolating to "the whole site is excellent."
- Writing "functionality works" based on reading Agent 6's code instead of either your own spot-check or Agent 7's actual reproduced test evidence.
