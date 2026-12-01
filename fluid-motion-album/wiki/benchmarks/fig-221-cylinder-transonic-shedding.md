---
type: Benchmark
title: "Cylinder shedding at Mach 0.45 and 0.64"
description: "Multiple sparks at 30,000 per second: one third of a shedding period at Mach 0.45 and 0.64."
status: established
tags: [family-09-subsonic-flow, grade-b, shadowgraph, transonic, cylinder, vortex-shedding]
timestamp: 2026-12-01T00:00:00Z
---

# Cylinder shedding at Mach 0.45 and 0.64

Figure 221 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *9. Subsonic flow*, page 130. Reproducibility grade **B** (closable by a measurement or a stated choice).

Left, purely subsonic; right, intermittently supercritical flow.

# Setup

* Circular cylinder, slightly distorted by parallax.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Spark rate | 30,000 per second | $33.3\ \mu$s between frames | printed and derived |
| Mach and Reynolds numbers, left | 0.45, 110,000 | $\mathrm{Ma}=0.45$, $\mathrm{Re}=1.1\times10^5$ | printed |
| Mach and Reynolds numbers, right | 0.64, 1.35 million | $\mathrm{Ma}=0.64$, $\mathrm{Re}=1.35\times10^6$ | printed |
| Same-cylinder scaling | — | at equal pressure and temperature $0.64/0.45$ times $1.1\times10^5$ is $1.6\times10^5$, eight times less than printed | derived |

# Visualization

Shadowgraph: compare $\nabla^2\rho$ integrated along the line of sight.

# Features to reproduce

* Alternate vortices; shocklets in the right sequence.

# Gaps

* The two Reynolds numbers do not scale with the same cylinder and pressure: another cylinder, a pressurized tunnel, or a slip (135,000 would fit). Not decided here.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 221
2. Original work: Dyment, Gryson & Ducruet 1980 (`dyment-1980` in the [bibliography](/bibliography.md)); not ingested.
