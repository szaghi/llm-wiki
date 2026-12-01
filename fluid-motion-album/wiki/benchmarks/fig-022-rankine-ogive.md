---
type: Benchmark
title: "Axisymmetric flow past a Rankine ogive"
description: "Body of a point source in a uniform stream at Reynolds number 6000 and zero incidence: attached laminar flow."
status: established
tags: [family-02-laminar-flow, grade-a, bubbles, body-of-revolution]
timestamp: 2026-12-01T00:00:00Z
---

# Axisymmetric flow past a Rankine ogive

Figure 22 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *2. Laminar flow*, page 19. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

The axisymmetric counterpart of figure 2. The shape is gentle enough for the laminar layer to stay attached.

![Figure 22 of Van Dyke (1982)](/figures/fig-022-p019-a.svg)

# Setup

* Rankine ogive (surface of a point source in a uniform stream) at zero incidence, water.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Reynolds number | 6000 | $\mathrm{Re}=6000$ (diameter) | printed |
| Shape | — | $r^2=\tfrac{d^2}{8}(1-\cos\vartheta)$, $r$ the distance from the axis, $\vartheta$ the polar angle at the source from the upstream axis ($r\to d/2$ as $\vartheta\to\pi$) | derived |

# Visualization

Air bubbles lit by a sheet of light: short pathlines. Integrate particles over the exposure, or compare streamlines if the flow is steady.

# Features to reproduce

* Attached flow along the whole visible body.

# Gaps

* The length of the body downstream of the nose is not stated.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 22
2. Original work: Werlé 1962 (`werle-1962` in the [bibliography](/bibliography.md)); not ingested.
