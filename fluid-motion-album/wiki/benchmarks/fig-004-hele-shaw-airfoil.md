---
type: Benchmark
title: "Hele-Shaw flow around a NACA 64A015 at 13 degrees"
description: "Potential flow without the Kutta condition around a NACA 64A015 airfoil at 13 degrees, in oil with a 1 mm gap."
status: established
tags: [family-01-creeping-flow, grade-a, dye, hele-shaw, potential-flow, airfoil]
timestamp: 2026-12-01T00:00:00Z
---

# Hele-Shaw flow around a NACA 64A015 at 13 degrees

Figure 4 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *1. Creeping flow*, page 10. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

Without circulation the rear stagnation point lies on the upper side and the flow turns the trailing edge with, ideally, infinite speed.

![Figure 4 of Van Dyke (1982)](/figures/fig-004-p010-a.svg)

# Setup

* NACA 64A015 profile between parallel plates, oil.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Angle of attack | 13° | $13^\circ$ | printed |
| Plate spacing | 1 mm | $10^{-3}$ m | printed |

# Visualization

Dye or coloured-fluid filaments: streaklines. They coincide with streamlines only in steady flow; otherwise release passive tracers continuously and plot those.

# Features to reproduce

* Zero-circulation streamlines, rear stagnation point off the trailing edge.

# Gaps

* Compare potential flow with zero circulation, not with the Kutta value.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 4
2. Original work: Werlé 1973 (`werle-1973` in the [bibliography](/bibliography.md)); not ingested.
