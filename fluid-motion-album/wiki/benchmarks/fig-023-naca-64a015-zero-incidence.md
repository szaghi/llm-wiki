---
type: Benchmark
title: "NACA 64A015 airfoil at zero incidence"
description: "NACA 64A015 at zero incidence and chord Reynolds number 7000 in a water tunnel: laminar, apparently attached."
status: established
tags: [family-02-laminar-flow, grade-a, dye, airfoil]
timestamp: 2026-12-01T00:00:00Z
---

# NACA 64A015 airfoil at zero incidence

Figure 23 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *2. Laminar flow*, page 19. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

Laminar flow past a symmetric profile with no visible separation, although a small one near the trailing edge would be expected.

![Figure 23 of Van Dyke (1982)](/figures/fig-023-p019-b.svg)

# Setup

* NACA 64A015 profile, plane flow, water tunnel.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Reynolds number | 7000 | $\mathrm{Re}=7000$ (chord) | printed |
| Incidence | zero | $0^\circ$ | printed |

# Visualization

Dye or coloured-fluid filaments: streaklines. They coincide with streamlines only in steady flow; otherwise release passive tracers continuously and plot those.

# Features to reproduce

* Symmetric attached streamlines.

# Gaps

* Whether the rear separates is the point to test: a computation is expected to show it.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 23
2. Original work: Werlé 1974 (`werle-1974` in the [bibliography](/bibliography.md)); not ingested.
