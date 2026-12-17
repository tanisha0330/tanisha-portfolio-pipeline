# Responsive Motion Specifications: <Client Name>

**Desktop animation specs are never simply copied to mobile — every row below is a deliberate per-breakpoint decision.**

| Sequence (from motion-storyboards.md) | Desktop behaviour | Tablet adaptation | Mobile adaptation | Touch interaction change | Battery/GPU simplification | Reduced-motion alternative |
|---|---|---|---|---|---|---|

## Lower-Powered Device Considerations
General rules for simplifying motion/3D complexity when device capability is constrained (not just screen size).

## prefers-reduced-motion — Full Coverage Check
Confirm every sequence in `motion-storyboards.md` has an entry in the table above or is explicitly exempted with a reason (essential feedback that has no motion to reduce, e.g. a colour change).
