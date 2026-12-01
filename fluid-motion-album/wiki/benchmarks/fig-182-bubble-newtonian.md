---
type: Benchmark
title: "Bubble in a Newtonian fluid"
description: "Air bubble of 40.6 cm³ in silicone oil in an 8.2 cm tube, Reynolds number below 0.1."
status: established
tags: [family-07-free-surface-flow, grade-a, particles, bubble, stokes-flow]
timestamp: 2026-12-01T00:00:00Z
---

# Bubble in a Newtonian fluid

Figure 182 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *7. Free-surface flow*, page 106. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

Nearly spherical, slightly stretched by the walls, with fore-and-aft symmetry.

![Figure 182 of Van Dyke (1982)](/figures/fig-182-p106-a.svg)

# Setup

* Bubble centred in a vertical tube of silicone oil.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Bubble volume | 40.6 cm³ | $4.06\times10^{-5}$ m³, equivalent diameter $4.3$ cm | printed and derived |
| Tube diameter | 8.2 cm | $0.082$ m | printed |
| Reynolds number | less than 0.1 | $\mathrm{Re}<0.1$ | printed |

# Visualization

Suspended particles lit by a sheet of light over an exposure: short pathlines in that plane. Integrate particles over the exposure; in steady flow compare streamlines.

# Features to reproduce

* Symmetric bubble and flow.

# Gaps

* Viscosity and surface tension are said not to matter; only the volume ratio does.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 182
2. Original work: Coutanceau & Thizon 1981 (`coutanceau-1981` in the [bibliography](/bibliography.md)); not ingested.
