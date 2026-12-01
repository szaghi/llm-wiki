---
type: Benchmark
title: "Roll-up of a vortex ring at a nozzle"
description: "Water pushed from a 5 cm nozzle at 4.6 cm/s: roll-up of the sheet, stop of the piston at 1.6 s and secondary vortex."
status: established
tags: [family-04-vortices, grade-a, dye, vortex-ring]
timestamp: 2026-12-01T00:00:00Z
---

# Roll-up of a vortex ring at a nozzle

Figure 76 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *4. Vortices*, page 43. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

A piston drives water out of a sharp-edged nozzle. The sheet from the edge rolls up; after the piston stops, the ring pulls out a vortex of opposite sign.

![Figure 76 of Van Dyke (1982)](/figures/fig-076-p043-a.svg)

![Figure 76 of Van Dyke (1982)](/figures/fig-076-p043-b.svg)

![Figure 76 of Van Dyke (1982)](/figures/fig-076-p043-c.svg)

![Figure 76 of Van Dyke (1982)](/figures/fig-076-p043-d.svg)

![Figure 76 of Van Dyke (1982)](/figures/fig-076-p043-e.svg)

![Figure 76 of Van Dyke (1982)](/figures/fig-076-p043-f.svg)

# Setup

* Sharp-edged circular nozzle in a tank of water at rest.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Nozzle diameter | 5-cm | $0.05$ m | printed |
| Piston speed | 4.6 cm/s | $0.046$ m/s, constant after the start | printed |
| Acceleration time | 0.3 s | $0.3$ s | printed |
| Piston stop | 1.6 s | $1.6$ s | printed |
| Frames | t=0.21 s, 0.63 s, 1.04 s, 1.66 s, 2.28 s, 3.31 s | same | printed |
| Reynolds number | — | $UD/\nu=2300$ with $\nu=10^{-6}$ m²/s | derived |
| Stroke ratio | — | $\approx(1.6-0.15)\times4.6/5=1.3$ diameters, uniform acceleration assumed | derived |

# Visualization

Dye or coloured-fluid filaments: streaklines. They coincide with streamlines only in steady flow; otherwise release passive tracers continuously and plot those.

# Features to reproduce

* Spiral sheet; secondary vortex of opposite circulation after the stop.

# Gaps

* Fully specified axisymmetric case with dye released at the edge. The nozzle wall angle is not printed.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 76
2. Original work: Didden 1979 (`didden-1979` in the [bibliography](/bibliography.md)); not ingested.
