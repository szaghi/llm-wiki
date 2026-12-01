---
type: Benchmark
title: "Grid turbulence"
description: "Smoke through a perforated plate at mesh Reynolds number 1500, and a finer grid with homogeneous decay."
status: established
tags: [family-06-turbulence, grade-b, smoke, grid, turbulence]
timestamp: 2026-12-01T00:00:00Z
---

# Grid turbulence

Figures 152–153 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *6. Turbulence*, page 89. Reproducibility grade **B** (closable by a measurement or a stated choice).

Laminar shear layers behind the holes break down into turbulence; behind a finer grid the wakes merge quickly and the field decays nearly isotropically.

![Figure 152 of Van Dyke (1982)](/figures/fig-152-p089-a.svg)

![Figure 153 of Van Dyke (1982)](/figures/fig-153-p089-b.svg)

# Setup

* Perforated plate across a uniform stream, smoke wires.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Plate thickness | 1/16-inch | $1.59\times10^{-3}$ m | printed and derived |
| Square holes | 3/4-inch | $1.905\times10^{-2}$ m | printed and derived |
| Mesh | 1-inch | $2.54\times10^{-2}$ m | printed and derived |
| Reynolds number | 1500 | $\mathrm{Re}=1500$ (mesh) | printed |
| Open-area ratio | — | $(3/4)^2=0.56$ | derived |

# Visualization

Smoke: streaklines. Release passive tracers continuously at the smoke source; compare with streamlines only if the flow is steady.

# Features to reproduce

* Shear-layer instability and breakdown (152); homogeneous decay (153).

# Gaps

* The second grid is only said to be finer.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), figs. 152–153
2. Credit: Photographs by Thomas Corke and Hassan Nagib; no published work is cited.
