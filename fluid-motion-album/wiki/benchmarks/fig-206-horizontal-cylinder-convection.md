---
type: Benchmark
title: "Free convection from a horizontal cylinder"
description: "Cylinder of 6 cm, 9 °C above air, Grashof number 30,000: layers merging into a plume."
status: established
tags: [family-08-natural-convection, grade-a, interferogram, cylinder, natural-convection]
timestamp: 2026-12-01T00:00:00Z
---

# Free convection from a horizontal cylinder

Figure 206 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *8. Natural convection*, page 121. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

The two layers meet at the top, where a steady laminar plume begins, as in figure 203.

![Figure 206 of Van Dyke (1982)](/figures/fig-206-p121-a.svg)

# Setup

* Horizontal circular cylinder in air.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Diameter | 6 cm | $0.06$ m | printed |
| Length | 60 cm | $0.60$ m | printed |
| Excess temperature | 9°C | $9$ K | printed |
| Ambient temperature | — | — | missing |
| Grashof number | 30,000 | $3\times10^4$, read as based on the radius | printed, reading |
| Check, length = diameter | — | $g\beta_T\Delta T\,L^3/\nu^2=3.0,\ 2.7,\ 2.4\times10^5$ for air at 290, 298, 305 K and 1 atm | derived |
| Check, length = radius | — | $3.8,\ 3.3,\ 3.0\times10^4$ for the same temperatures | derived |

# Visualization

Infinite-fringe interferogram: fringes are lines of constant density (of constant temperature at constant pressure). Compare those contours.

# Features to reproduce

* Merging layers and steady plume.

# Gaps

* **The length in the Grashof number is not stated**; only the radius fits the printed values. Set the case up from the diameter and the 9 K, which define it without the Grashof number, and never use the printed number with the diameter.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 206
2. Credit: Photograph by U. Grigull and W. Hauf; no published work is cited.
