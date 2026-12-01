---
type: Benchmark
title: "Hele-Shaw flow around a circle"
description: "Plane potential-flow streamlines around a circle, obtained in a Hele-Shaw cell with a 1 mm gap."
status: established
tags: [family-01-creeping-flow, grade-a, dye, hele-shaw, potential-flow, cylinder]
timestamp: 2026-12-01T00:00:00Z
---

# Hele-Shaw flow around a circle

Figure 1 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *1. Creeping flow*, page 8. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

A thin viscous layer between close plates gives, in plan view, the streamlines of plane potential flow. Nothing separates, although the real flow around a bluff body would.

![Figure 1 of Van Dyke (1982)](/figures/fig-001-p008-a.svg)

# Setup

* Circle between two parallel plates, uniform stream from the left.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Plate spacing | 1 mm | $10^{-3}$ m | printed |
| Speed | 1 mm per second | $10^{-3}$ m/s | printed |
| Reynolds number on the gap | — | $uh/\nu\approx1$ for water with $\nu=10^{-6}$ m²/s (a choice) | derived |
| Circle diameter | — | — | missing |

# Visualization

Dye or coloured-fluid filaments: streaklines. They coincide with streamlines only in steady flow; otherwise release passive tracers continuously and plot those.

# Features to reproduce

* Fore-and-aft symmetric streamlines of the cylinder potential flow, stagnation points at front and rear.

# Gaps

* The depth-averaged model is potential flow, so the diameter only sets the scale; a 3D run of the gap needs it.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 1
2. Credit: Photograph by D. H. Peregrine; no published work is cited.
