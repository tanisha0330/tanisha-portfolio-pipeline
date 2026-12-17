---
name: tanisha-portfolio-pipeline-run
description: Use when asked to run, resume, or continue the 8-agent Website Creative Production Engine pipeline on Tanisha Jaiswal's personal portfolio project ("A Living World of Ideas"). Contains the full client brief and run instructions so the task survives across sessions.
---

# Tanisha Jaiswal Portfolio — 8-Agent Pipeline Run

## When to use
Invoke this skill whenever the user asks to start, resume, or check on the Tanisha Jaiswal
portfolio build. It exists so the task is not lost if the session that scheduled it ends —
scheduled cron jobs in this environment are session-only and do not survive a closed session.

## What to do
Execute the 8-agent pipeline (Agent 1 → Agent 8) already built in `~/.claude/agents/` and
`~/.claude/skills/`, in order, respecting every validation gate:

1. Agent 1 (Reference Intelligence / `website-reverse-engineering`) — **skip/mark not
   applicable**. This is an original creative project; the brief explicitly says no
   reference URLs will be provided and not to wait for references.
2. Agent 2 (`creative-strategist`) — generate three substantially different creative
   concepts respecting the brief's central direction, get approval on one.
3. Agent 3 (`ux-information-architect`) — translate the approved concept into a full UX/IA
   blueprint.
4. Agent 4 (`visual-design-director`) — full visual design system + inspectable previews.
5. Agent 5 (`motion-experience-designer`) — motion/interaction specification.
6. Agent 6 (`frontend-engineer`) — real implementation, screenshot-compared to Agent 4.
7. Agent 7 (`qa-performance-engineer`) — independent adversarial QA pass.
8. Agent 8 (`executive-creative-director`) — final veto-authority review and verdict.

Do not skip agents. Do not implement before concept/UX/visual/motion are approved. Do not
invent facts about the client — flag missing content and ask only when necessary.

## Client brief (source of truth)

Client: Tanisha Jaiswal — Software Developer | Systems Engineer | AI Enthusiast.
B.Tech, Manufacturing Science and Engineering, IIT Kharagpur (factual background only —
must not influence visual identity).

Professional interests: software development, backend engineering, distributed systems,
system design, AI/ML, AI agents and intelligent automation, problem-solving, scalable
reliable applications.

Creative interests: theatre arts, stand-up comedy, art and craft, creative experimentation.

**Primary objective:** unforgettable first impression; positions Tanisha as a capable
software/systems engineer; demonstrates technical depth through real projects; communicates
personality/creative thinking; makes recruiters/collaborators want to connect; shows
thinking beyond conventional website design. Must feel like a custom digital experience, not
a template.

**Central creative concept — "A Living World of Ideas":** an immersive, colourful, evolving
digital universe across five experiential dimensions (not literal objects):
- **Depth** — layered composition, parallax, dimensional gradients, floating forms,
  controlled 3D.
- **Motion** — continuous subtle movement, scroll-triggered transformation, organic motion,
  morphing shapes, animated typography.
- **Interaction** — cursor-reactive objects, hover transformations, interactive project
  showcases, scroll-controlled visuals.
- **Colour and atmosphere** — expressive harmonious palettes, layered gradients, lighting,
  atmospheric transitions.
- **Narrative** — beginning, progression, conclusion; one coherent creative universe.

Explicitly forbidden: literal 5D objects, hypercubes/tesseracts, sci-fi HUD interfaces.

**Signature visual identity — "The Revolving Colour Disc":** a sophisticated, non-flat,
non-spinner abstract revolving disc (overlapping circular surfaces, radial gradients,
organic colour transitions, layered translucent forms, dimensional depth, soft lighting,
irregular colour boundaries, fluid distortion, rotational movement). It evolves distinctly
per section (Hero → About → Projects → Skills → Experience → Beyond Code → Contact) —
never the same animation repeated.

**Colour system:** primary — electric cobalt blue, vibrant violet, coral orange, warm
tangerine, cyan, magenta. Supporting — soft lavender, butter yellow, peach, deep indigo,
warm off-white. Controlled hierarchy: one dominant family per composition, 1–2 accents,
smooth transitions, neutral breathing room. Explore both deep-midnight and warm-off-white
backgrounds across sections as one coherent system. No forced all-dark theme, no generic
purple-on-black AI aesthetic.

**Typography:** expressive, editorial, modern — large display type, serif/sans-serif
pairing, oversized titles, interesting alignment, negative space, occasional overlap.
Readability and usability maintained.

**Site structure (7 sections):**
1. **Hero** — headline "I turn complex ideas into intelligent software."; supporting text
   introducing Tanisha as a Software & AI Engineer; large revolving disc; name/positioning;
   Selected Work + About Me CTAs; nav; scroll indicator.
2. **About Me** — headline "Curiosity is where everything begins."; IIT Kharagpur, backend
   engineering, distributed systems, AI/ML, creative problem-solving; personal tone, not a
   résumé paragraph.
3. **Selected Projects** — headline "Things I've imagined, engineered and built." Four real
   projects (Crash-Safe KV Store in C++14/LSM-tree — 0/50,000 writes lost across 100 crash
   tests, 3.7x throughput improvement to 911,076 ops/sec, 12x p99 latency reduction; GitHub
   Dependency Upgrade Agent — five-strategy retrieval ablation, 300 queries, 88% Recall@10,
   29.74ms latency; Mnemos conflict resolution — CockroachDB+AWS, zero lost updates across
   200 concurrent writers, 80% of 500+ contradictions resolved; Microservices Ticket
   Booking Platform — 13 services, AI chat support, seat locking, distributed coordination).
   Non-identical, editorial/asymmetric presentation; each covers problem/objective/
   architecture/decisions/technologies/challenges/results. Never invent screenshots or
   metrics beyond what's given.
4. **Technical Landscape** — headline "The tools behind the ideas." Categories: Programming
   (C++, Python, JS, TS), Backend (Django, FastAPI, Node.js), Frontend (React, Next.js,
   Tailwind), Databases (PostgreSQL, MongoDB, CockroachDB, Redis), Systems (microservices,
   distributed systems, APIs, gRPC), AI/ML (LLMs, embeddings, retrieval, agents),
   Infrastructure (AWS, Docker, cloud). No generic logo walls — show relationships to
   actual projects.
5. **Experience and Milestones** — headline "Every experience adds another perspective."
   Internships/research/achievements: SRIC research (where applicable), 3rd place KTJ
   hackathon, patent filed (described accurately), academic/engineering milestones.
   Distinctive visual timeline. Only verified info.
6. **Beyond the Code** — headline "There's more to me than technology." Theatre, stand-up
   comedy, art and craft, creativity, exploration, curiosity. More colourful/playful.
7. **Contact** — headline "Have an interesting idea? Let's make it real." Email, LinkedIn,
   GitHub, resume download, contact CTA. Disc resolves to a calm elegant final state.

**Animation direction:** smooth, natural, deliberate — continuous disc revolution, fluid
colour morphing, scroll-driven transforms, layered parallax, cursor-responsive effects,
organic movement, text reveals, section transitions, interactive previews, hover response,
spatial depth. Avoid excessive bouncing, random floating objects, constant movement
everywhere, aggressive cursor effects, repetitive scroll gimmicks, anything that delays
access to content.

**Technical stack expectation:** React/Next.js + TypeScript; Three.js / React Three Fiber
where meaningful; GSAP + ScrollTrigger; Framer Motion where appropriate; custom shaders only
where genuinely valuable; CSS for lightweight effects; responsive, optimised, accessible,
reduced-motion support, semantic HTML, clean component architecture, SEO fundamentals,
reliable nav/interactions. No heavy libraries just to show off; performance/usability matter
as much as visuals.

**Strict restrictions — must NOT use:** mechanical/manufacturing/gear/factory/industrial
imagery or blueprints (despite the client's manufacturing degree — explicitly irrelevant to
visual direction), literal 5D objects/hypercubes/tesseracts, generic sci-fi HUDs, terminal
animations, code rain, floating tech-logo walls, repetitive identical project cards,
unnecessary glassmorphism, ungrounded random gradients, overused purple-on-black AI
aesthetic.

**Creative freedom:** Agent 2 explores 3 concepts within the central direction; Agent 3
designs the experience around the selected concept; Agent 4 builds the full visual system;
Agent 5 designs motion; Agent 6 implements faithfully; Agent 7 tests independently; Agent 8
is final authority. Agents may improve execution details but must preserve the underlying
identity — never introduce mechanical themes or literal 5D objects under the banner of
"creative freedom."

**Success criteria:** visually memorable, colourful without chaos, distinctive identity,
genuinely immersive, demonstrates technical depth, presents projects as compelling
engineering case studies, communicates personality, works smoothly on mobile/desktop,
strong accessibility/performance, straightforward contact. Never sacrifices usability for
effect.

**Final impression target:** "This is not another developer portfolio. This is a carefully
crafted digital experience belonging to someone who understands technology, thinks
creatively and builds interesting things." The revolving colour disc is the recognisable
signature.

## Pipeline-wide standing rules (apply throughout)
- Use this brief as the official client brief for all 8 agents.
- Go through every agent in order; respect every validation gate and approval requirement.
- Do not implement before concept/UX/visual/motion are approved.
- Do not invent facts about the client — flag missing content, ask only when necessary.
- Final deliverable: a complete, responsive, polished, independently reviewed personal
  portfolio website for Tanisha Jaiswal.

## Known limitation
A cron job (`CronCreate`) was also scheduled for 1:30 AM but is **session-only** — it is
lost if the scheduling session closes before firing. This skill file is the durable fallback:
it survives on disk across sessions, so the run can be resumed here any time by name even if
the timed trigger never fires.
