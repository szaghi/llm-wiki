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

![Figure 221 of Van Dyke (1982)](/figures/fig-221-p130-a.svg)

![Figure 221 of Van Dyke (1982)](/figures/fig-221-p130-b.svg)

![Figure 221 of Van Dyke (1982)](/figures/fig-221-p130-c.svg)

![Figure 221 of Van Dyke (1982)](/figures/fig-221-p130-d.svg)

![Figure 221 of Van Dyke (1982)](/figures/fig-221-p130-e.svg)

![Figure 221 of Van Dyke (1982)](/figures/fig-221-p130-f.svg)

![Figure 221 of Van Dyke (1982)](/figures/fig-221-p130-g.svg)

![Figure 221 of Van Dyke (1982)](/figures/fig-221-p130-h.svg)

# Setup

* Circular cylinder, slightly distorted by parallax.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Spark rate | 30,000 per second | $33.3\ \mu$s between frames | printed and derived |
| Mach and Reynolds numbers, left | 0.45, 110,000 | $\mathrm{Ma}=0.45$, $\mathrm{Re}=1.1\times10^5$ | printed |
| Mach number, right | 0.64 | $\mathrm{Ma}=0.64$ | printed |
| Reynolds number, right | 1.35 million | $1.35\times10^6$, see the checks | printed, doubtful |
| Check, same cylinder and stagnation state | — | $1.1\times10^5\times1.30=1.43\times10^5$ at $0.64$ (1 atm and 290 K stagnation, isentropic, Sutherland viscosity) | derived |
| Diameter implied by the left sequence | — | $\approx11.6$ mm under the same assumptions | derived |
| Check, shedding | — | four frames (read off the photograph), so three intervals for a third of a period: $f\approx3.3$ kHz, Strouhal number $fd/U=0.26$ (left) and $0.18$ (right) with that diameter | derived |
| Stagnation pressure needed for the printed value | — | $\approx9.4$ atm with that diameter | derived |

# Visualization

Shadowgraph: compare $\nabla^2\rho$ integrated along the line of sight.

# Features to reproduce

* Alternate vortices; shocklets in the right sequence.

# Gaps

* **The printed 1.35 million is probably a slip for 135,000**, which is 6 per cent from the scaled value and fits the shedding frequency. Use 135,000 as a stated choice until the cited paper is checked; a pressurized tunnel would also explain the printed value. The diameter is not printed.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 221
2. Original work: Dyment, Gryson & Ducruet 1980 (`dyment-1980` in the [bibliography](/bibliography.md)); not ingested.
