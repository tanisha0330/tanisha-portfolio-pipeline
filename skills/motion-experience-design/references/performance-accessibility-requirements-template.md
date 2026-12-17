# Performance & Accessibility Requirements: <Client Name>

## Performance Requirements
- Animate only transform/opacity where possible; flag any spec elsewhere in this project that requires layout-recalculating properties and why it's necessary.
- GPU usage guidance: 
- Animation cleanup (listeners/timers removed on unmount/navigation): 
- Scroll listener efficiency (throttling/rAF, passive listeners): 
- Lazy loading for below-fold motion/3D assets: 
- 3D rendering budget (draw calls, polygon count, texture size ceiling — if any 3D is specified): 
- Frame-rate target: 60 FPS on capable devices (state explicitly that lower-powered devices may not sustain this, and what degrades gracefully first — decorative interactions, per the inventory's priority ranking)
- Memory management: 
- Asset optimisation (compression, format choices): 

## Accessibility Requirements
- [ ] `prefers-reduced-motion` alternative specified for every major sequence (cross-ref `responsive-motion-specifications.md`)
- [ ] Full keyboard interaction for every interactive component
- [ ] Focus visibility preserved/enhanced, never hidden by animation
- [ ] Screen-reader compatibility (ARIA live regions where content changes without navigation, etc.)
- [ ] No flashing effects (seizure-safety)
- [ ] No essential information conveyed only through animation
- [ ] No scroll trapping (user can always escape a pinned/hijacked section)
- [ ] Touch-friendly alternative for every pointer-only interaction

Confirm each checked item against the actual specs in this project's other documents — don't check a box without cross-referencing where it's satisfied.
