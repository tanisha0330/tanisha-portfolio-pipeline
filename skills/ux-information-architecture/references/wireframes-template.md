# Wireframes: <Client Name>

Low-fidelity, structural only — no colour, no final typography, no decoration. One wireframe per required page, matching its `page-architecture.md` section sequence exactly (if they drift apart, fix one of the two documents before finishing).

## <Page Name>

```
┌─────────────────────────────────────────┐
│ HEADER: [logo]        [nav items]  [CTA] │
├─────────────────────────────────────────┤
│ SECTION 1 — <name>                       │
│   [content block]      [media/visual]    │
│   purpose: <one line, cross-ref page-architecture.md> │
├─────────────────────────────────────────┤
│ SECTION 2 — <name>                       │
│   ...                                    │
├─────────────────────────────────────────┤
│ FOOTER: [links]  [legal]  [social]       │
└─────────────────────────────────────────┘
```

Or, where flow/branching is clearer than a stacked block diagram, use Mermaid:

```mermaid
flowchart TD
    A[Header] --> B[Hero]
    B --> C[Section 2]
    C --> D[Section 3]
    D --> E[Footer]
```

(Repeat the per-page block for every required page. Keep annotations to structural facts: section sequence, content placement, layout relationships, relative hierarchy, image/media position, CTA location, nav structure — nothing aesthetic.)
