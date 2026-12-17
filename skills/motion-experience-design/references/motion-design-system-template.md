# Motion Design System: <Client Name>

## Timing Tokens
| Token | Range (starting point, adjust to this brand's personality) | Used for |
|---|---|---|
| `--motion-fast` | 120–180ms | Immediate feedback (button press, toggle) |
| `--motion-standard` | 250–400ms | Standard transitions (hover reveal, tab switch) |
| `--motion-expressive` | 500–900ms | Expressive transitions (card reveal, menu open) |
| `--motion-cinematic` | 900ms+ | Cinematic sequences (hero entrance, page transition) |

(Replace ranges with this project's actual chosen values once set — these are starting points, not defaults to leave unchanged.)

## Easing Families
| Name | Curve | Used for |
|---|---|---|

## Stagger Rules
Default stagger delay between sibling elements, and when staggering is/isn't used.

## Transition Patterns
Named, reusable patterns (e.g. "fade-rise," "mask-reveal," "slide-cross") — each with its token usage, so `micro-interaction-specifications.md` and the storyboards can reference them by name instead of re-describing.

## Entrance & Exit Behaviours
Default entrance/exit pattern(s) for sections/components, and exceptions.

## Spatial Movement & Transformation Styles
How things move through space in this system (e.g. always vertical, never diagonal; scale-from-center vs. scale-from-edge) — a consistency rule, not per-instance improvisation.

## Motion Consistency Rules
The handful of rules that keep every page/component feeling like one system.
