---
type: Benchmark
title: "Oblique sections of a turbulent layer"
description: "Head-on views in sheets inclined 45 degrees at momentum Reynolds numbers 600 and 9400."
status: established
tags: [family-06-turbulence, grade-a, smoke, boundary-layer, turbulence]
timestamp: 2026-12-01T00:00:00Z
---

# Oblique sections of a turbulent layer

Figure 163 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *6. Turbulence*, page 95. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

Sections inclined downstream and upstream by 45 degrees differ: hairpins are lit along or across.

![Figure 163 of Van Dyke (1982)](/figures/fig-163-p095-b.svg)

![Figure 163 of Van Dyke (1982)](/figures/fig-163-p095-c.svg)

![Figure 163 of Van Dyke (1982)](/figures/fig-163-p095-d.svg)

# Setup

* Turbulent layer over a wall, light sheet.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Sheet inclination | 45° | $45^\circ$ downstream (left) and upstream (right) | printed |
| Reynolds number, upper pair | 600 | $\mathrm{Re}_\theta=600$ (momentum thickness) | printed |
| Reynolds number, lower pair | 9400 | $\mathrm{Re}_\theta=9400$ | printed |

# Visualization

Smoke: streaklines. Release passive tracers continuously at the smoke source; compare with streamlines only if the flow is steady.

# Features to reproduce

* Different structure in the two sheet orientations and Reynolds numbers.

# Gaps

* 9400 is out of reach of direct simulation at low cost.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 163
2. Original work: Head & Bandyopadhyay 1981 (`head-1981` in the [bibliography](/bibliography.md)); not ingested.
