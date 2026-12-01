---
type: Benchmark
title: "Hele-Shaw flow around a Rankine half-body"
description: "Source in a uniform stream in a Hele-Shaw cell with a 0.5 mm gap: inner and outer streamlines of the half-body."
status: established
tags: [family-01-creeping-flow, grade-a, dye, hele-shaw, potential-flow]
timestamp: 2026-12-01T00:00:00Z
---

# Hele-Shaw flow around a Rankine half-body

Figure 2 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *1. Creeping flow*, page 9. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

Fluid fed through an orifice into a stream of the same fluid in a Hele-Shaw cell forms the plane half-body of a point source in a uniform flow.

![Figure 2 of Van Dyke (1982)](/figures/fig-002-p009-a.svg)

# Setup

* Two parallel plates, point source at the left in a uniform stream of the same viscous fluid.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Plate spacing | 0.5 mm | $5\times10^{-4}$ m | printed |
| Asymptotic width of the body | — | $Q/U$ (source strength per unit depth over stream speed), the only length | derived |
| Source strength, stream speed | — | — | missing |

# Visualization

Dye or coloured-fluid filaments: streaklines. They coincide with streamlines only in steady flow; otherwise release passive tracers continuously and plot those.

# Features to reproduce

* Dividing streamline, with dye inside and outside it.

# Gaps

* A drift of the source rate during the exposure blurs the lines a little: do not read the blur as diffusion.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 2
2. Original work: Taylor 1972 (`taylor-1972` in the [bibliography](/bibliography.md)); not ingested.
