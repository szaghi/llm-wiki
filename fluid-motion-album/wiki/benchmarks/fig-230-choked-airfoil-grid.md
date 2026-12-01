---
type: Benchmark
title: "Choked passage of an airfoil row, two back pressures"
description: "Choked channel between symmetrical airfoils: normal shock returning to Mach 0.65, or acceleration to Mach 1.4 behind the grid."
status: established
tags: [family-10-shock-waves, grade-c, schlieren, choking, cascade]
timestamp: 2026-12-01T00:00:00Z
---

# Choked passage of an airfoil row, two back pressures

Figure 230 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *10. Shock waves*, page 139. Reproducibility grade **C** (needs the cited work).

The passage between two symmetrical airfoils is choked. With one back pressure a weak normal shock returns the flow to the upstream subsonic Mach number; with a lower one the flow stays supersonic behind the grid.

![Figure 230 of Van Dyke (1982)](/figures/fig-230-p139-a.svg)

![Figure 230 of Van Dyke (1982)](/figures/fig-230-p139-b.svg)

# Setup

* Straight grid of symmetrical airfoils in a wind tunnel; one passage is shown.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Choking Mach number ahead of the grid | 0.65 | $\mathrm{Ma}_1=0.65$ | printed |
| Mach number behind the weak shock | essentially the same | $\approx 0.65$ | printed |
| Largest Mach number behind the grid | 1.4 | $\mathrm{Ma}=1.4$ | printed |
| Throat to inlet area | — | $A^*/A=0.881$ (isentropic, $\gamma=1.4$, $\mathrm{Ma}_1=0.65$) | derived |
| Mach angle at 1.4 | — | $45.6^\circ$ | derived |
| Airfoil profile, pitch, chord, back pressures | — | — | missing |

# Visualization

Schlieren, knife edge horizontal: compare with $\partial\rho/\partial y$.

# Features to reproduce

* Left: weak normal shock in the passage.
* Right: Mach diamonds from the trailing edges.

# Gaps

* The profile is needed from the cited paper; the area ratio above fixes only the passage.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 230
2. Original work: Ackeret & Rott 1949 (`ackeret-1949` in the [bibliography](/bibliography.md)); not ingested.
