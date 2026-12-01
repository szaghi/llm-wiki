---
type: Benchmark
title: "Convection in a rotating cylinder"
description: "Water 4 cm deep in a rotating pan heated at the rim with 150 W: jets and irregular vortices."
status: established
tags: [family-05-instability, grade-c, particles, rotating-convection]
timestamp: 2026-12-01T00:00:00Z
---

# Convection in a rotating cylinder

Figure 136 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *5. Instability*, page 80. Reproducibility grade **C** (needs the cited work).

A laboratory atmosphere: thin jet streams among vortices of many sizes on the free surface.

![Figure 136 of Van Dyke (1982)](/figures/fig-136-p080-a.svg)

# Setup

* Cylinder of water, rotating counterclockwise, with rim heating and central cooling.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Depth | 4 cm | $0.04$ m | printed |
| Diameter | 19.5 cm | $0.195$ m (as printed; figure 137 gives 19.5 cm as an outer radius) | printed, doubtful |
| Rotation | 30 revolutions per second | $188$ rad/s (as printed) | printed, impossible |
| Heating | 150 W | $150$ W nominal, at the rim wall | printed |
| Free-surface rise at that rotation | — | $\omega^2R^2/2g\approx17$ m with $R=9.75$ cm | derived |
| Candidate 0.30 rev/s, surface rise | — | $1.7$ mm ($R=9.75$ cm), $6.9$ mm ($R=19.5$ cm) | derived |
| Candidate 30 rev/min, surface rise | — | $4.8$ mm ($R=9.75$ cm), $19$ mm ($R=19.5$ cm) | derived |

# Visualization

Suspended particles lit by a sheet of light over an exposure: short pathlines in that plane. Integrate particles over the exposure; in steady flow compare streamlines.

# Features to reproduce

* Narrow jets, irregular vortices.

# Gaps

* **The printed rotation cannot be right:** the free surface would stand 17 m high in a pan 4 cm deep. The related figure 137 rotates at 0.50 per second, between cylinders whose outer *radius* is 19.5 cm: both values of figure 136 may be slips. The two candidates of the table are plausible and nothing in the book decides between them: take rotation and diameter from the cited monograph before any run.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 136
2. Original work: Fultz et al. 1959 (`fultz-1959` in the [bibliography](/bibliography.md)); not ingested.
