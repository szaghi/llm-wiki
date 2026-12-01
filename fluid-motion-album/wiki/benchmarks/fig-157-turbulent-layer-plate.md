---
type: Benchmark
title: "Turbulent boundary layer on a 3.3 m plate"
description: "Natural turbulent layer at momentum Reynolds number 3500 on a 3.3 m plate: intermittent outer part."
status: established
tags: [family-06-turbulence, grade-a, smoke, boundary-layer, turbulence]
timestamp: 2026-12-01T00:00:00Z
---

# Turbulent boundary layer on a 3.3 m plate

Figure 157 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *6. Turbulence*, page 92. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

Smoke from a wire near the sharp leading edge shows how intermittent the outer layer is.

![Figure 157 of Van Dyke (1982)](/figures/fig-157-p092-a.svg)

# Setup

* Flat plate with a sharp leading edge in a wind tunnel; layer develops naturally.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Plate length | 3.3 m | $3.3$ m | printed |
| Reynolds number | 3500 | $\mathrm{Re}_\theta=3500$ (momentum thickness) | printed |

# Visualization

Smoke: streaklines. Release passive tracers continuously at the smoke source; compare with streamlines only if the flow is steady.

# Features to reproduce

* Intermittent outer edge with deep irrotational incursions.

# Gaps

* Fully specified for a boundary-layer computation by $\mathrm{Re}_\theta$.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 157
2. Credit: Photograph by Thomas Corke, Y. Guezennec, and Hassan Nagib; no published work is cited.
