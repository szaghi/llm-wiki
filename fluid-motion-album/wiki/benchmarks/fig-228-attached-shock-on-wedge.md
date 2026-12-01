---
type: Benchmark
title: "Attached oblique shocks on a wedge at $\\mathrm{Ma}=1.96$"
description: "Sharp wedge of 10 degrees total angle with its lower face along the stream at Mach 1.96: attached shocks above and below."
status: established
tags: [family-10-shock-waves, grade-a, schlieren, oblique-shock, wedge]
timestamp: 2026-12-01T00:00:00Z
---

# Attached oblique shocks on a wedge at $\mathrm{Ma}=1.96$

Figure 228 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *10. Shock waves*, page 138. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

Air at Mach 1.96 meets a sharp wedge whose lower face is parallel to the stream. The upper face makes a strong-looking attached shock; the lower one only a weak wave, produced by the laminar boundary layer.

![Figure 228 of Van Dyke (1982)](/figures/fig-228-p138-a.svg)

# Setup

* Wedge of $10^\circ$ total angle, lower face parallel to the stream.
* Supersonic wind tunnel, air.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Mach number | 1.96 | $\mathrm{Ma}_1=1.96$ | printed |
| Wedge total angle | 10° | $\theta=10^\circ$ above, $0^\circ$ below | printed |
| Pressure ratio, upper shock | 1.7 | $p_2/p_1=1.696$ from the weak solution, $\beta=40.1^\circ$ | printed and derived |
| Pressure ratio, lower wave | 1.02 | equivalent deflection $0.36^\circ$, $\beta=31.0^\circ$ (oblique-shock relations, $\gamma=1.4$) | printed and derived |
| Mach number behind upper shock | — | $\mathrm{Ma}_2=1.60$ | derived |
| Reynolds number | — | — | missing |

# Visualization

Schlieren, knife edge horizontal: compare with $\partial\rho/\partial y$.

# Features to reproduce

* Shock angle above ($40.1^\circ$) and wave angle below (close to the Mach angle, $30.7^\circ$).
* Laminar boundary layer visible on the lower face.

# Gaps

* The lower wave is viscous: an inviscid run reproduces the upper shock only.
* A printed-value check: theory gives 1.696 for the printed 1.7.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 228
2. Original work: Bardsley & Mair 1951, courtesy of N. Johannesen (`bardsley-1951` in the [bibliography](/bibliography.md)); not ingested.
