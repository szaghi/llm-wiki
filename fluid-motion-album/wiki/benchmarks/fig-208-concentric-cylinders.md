---
type: Benchmark
title: "Convection between concentric cylinders"
description: "Outer diameter three times the inner, Grashof number 120,000; isotherms at ratio 3.14, 122,000."
status: established
tags: [family-08-natural-convection, grade-a, smoke, interferogram, annulus, natural-convection]
timestamp: 2026-12-01T00:00:00Z
---

# Convection between concentric cylinders

Figures 208–209 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *8. Natural convection*, page 122. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

Smoke shows the streamlines, an interferogram the isotherms at nearly the same conditions. The fluid below the inner cylinder is almost still.

![Figure 208 of Van Dyke (1982)](/figures/fig-208-p122-a.svg)

![Figure 209 of Van Dyke (1982)](/figures/fig-209-p122-b.svg)

# Setup

* Horizontal concentric cylinders, air at atmospheric pressure, the inner one hotter.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Diameter ratio, fig. 208 | three times | $3$ | printed |
| Temperature difference, fig. 208 | 14.5°C | $14.5$ K | printed |
| Grashof number, fig. 208 | 120,000 | $1.2\times10^5$ (gap width) | printed |
| Diameter ratio, fig. 209 | 3.14 | $3.14$ | printed |
| Temperature difference, fig. 209 | 13°C | $13$ K | printed |
| Grashof number, fig. 209 | 122,000 | $1.22\times10^5$ | printed |
| Gap width | — | $\approx3.9$ cm (fig. 208, air at 295 K), so an inner diameter near the same | derived |

# Visualization

Smoke: streaklines. Release passive tracers continuously at the smoke source; compare with streamlines only if the flow is steady. Infinite-fringe interferogram: fringes are lines of constant density (of constant temperature at constant pressure). Compare those contours.

# Features to reproduce

* Streamlines and isotherms of one state; still fluid below the inner cylinder.

# Gaps

* The gap length of figure 209 is not stated to be the one used, only implied.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), figs. 208–209
2. Original work: Grigull & Hauf 1966 (`grigull-1966` in the [bibliography](/bibliography.md)); not ingested.
