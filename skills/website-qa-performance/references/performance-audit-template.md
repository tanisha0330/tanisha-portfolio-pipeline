# Performance Audit: <Client Name>

Measured via `npx lighthouse <url> --output=json --chrome-flags="--headless=new --no-sandbox"` against the running localhost server — real numbers, not estimates. State testing conditions (machine load, network, time) alongside results since Lighthouse numbers vary run to run.

| Page | LCP (≤2.5s target) | INP (≤200ms target) | CLS (≤0.1 target) | Total page weight | JS bundle size | Lighthouse performance score |
|---|---|---|---|---|---|---|

## Asset & Network Analysis
- Image optimisation observed: 
- Font loading: 
- Lazy loading: 
- Notable network requests (large/slow/failed): 

## Rendering & Animation Performance
- Frame-rate stability observations: 
- 3D rendering overhead (if applicable): 

## Bottlenecks Identified
| Bottleneck | Page | Severity | Recommended fix |
|---|---|---|---|

## Testing Conditions
(Machine, network throttling if any, time of measurement — for reproducibility context.)
