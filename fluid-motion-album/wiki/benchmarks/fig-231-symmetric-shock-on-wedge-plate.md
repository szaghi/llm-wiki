---
type: Benchmark
title: "Symmetric shocks on a wedge-plate at $\\mathrm{Ma}=1.45$"
description: "Steady attached shocks on a wedge-plate of 10 degrees semi-vertex angle at Mach 1.45 in a shock tube."
status: established
tags: [family-10-shock-waves, grade-a, interferogram, oblique-shock, wedge, shock-tube]
timestamp: 2026-12-01T00:00:00Z
---

# Symmetric shocks on a wedge-plate at $\mathrm{Ma}=1.45$

Figure 231 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *10. Shock waves*, page 139. Reproducibility grade **A** (every input the printed features depend on is printed, or only sets the scale).

A shock tube serves as a short-duration wind tunnel: after the incident shock has passed, a steady supersonic stream flows past a plate with a wedge-shaped nose.

![Figure 231 of Van Dyke (1982)](/figures/fig-231-p139-c.svg)

# Setup

* Plate with a wedge nose of $10^\circ$ semi-vertex angle, at zero incidence; the faces become parallel behind a shoulder (read off the photograph).

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Mach number | 1.45 | $\mathrm{Ma}_1=1.45$ | printed |
| Semi-vertex angle | 10° | $\theta=10^\circ$ | printed |
| Time after the incident shock passed the tip | 100 microseconds | $10^{-4}$ s | printed |
| Shock angle | — | $\beta=61.0^\circ$ (weak solution) | derived |
| Largest attached deflection | — | $\theta_{\max}=10.8^\circ$ | derived |
| Mach number behind | — | $\mathrm{Ma}_2=1.03$ | derived |
| Wedge length, plate thickness, gas state | — | — | missing |

# Visualization

Interferogram with finite fringes: compare the computed fringe shift, proportional to $\rho-\rho_1$.

# Features to reproduce

* Straight attached shocks symmetric about the axis.
* Uniform flow between shock and face; expansion at the shoulder.

# Gaps

* **A sensitive case.** The deflection is only $0.8^\circ$ below detachment and the flow behind the shock is barely supersonic: small errors in Mach number change the pattern.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 231
2. Original work: Bleakney, Weimer & Fletcher 1949 (`bleakney-1949` in the [bibliography](/bibliography.md)); not ingested.
