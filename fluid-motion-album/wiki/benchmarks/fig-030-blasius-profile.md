---
type: Benchmark
title: "Blasius profile on a flat plate"
description: "Tellurium time line showing the laminar velocity profile in water at 9 cm/s, Reynolds number 500."
status: established
tags: [family-02-laminar-flow, grade-b, timeline, plate, boundary-layer]
timestamp: 2026-12-01T00:00:00Z
---

# Blasius profile on a flat plate

Figure 30 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *2. Laminar flow*, page 22. Reproducibility grade **B** (closable by a measurement or a stated choice).

A pulsed tellurium wire normal to the plate leaves a thin cloud which, moments later, has the shape of the velocity profile.

![Figure 30 of Van Dyke (1982)](/figures/fig-030-p022-b.svg)

# Setup

* Flat plate in a water stream; wire perpendicular to it at the left.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Stream speed | 9 cm/s | $0.09$ m/s | printed |
| Reynolds number | 500 | $500$ | printed |
| Length of the Reynolds number | distance from the leading edge | inconsistent with the other values, see the check | printed, doubtful |
| Displacement thickness | about 5 mm | $5\times10^{-3}$ m | printed |
| Pulse | a few milliseconds | — | printed |
| Check, distance as length | — | $\delta^*=1.72\,x/\sqrt{500}$ gives $x=65$ mm and $\nu=1.2\times10^{-5}$ m²/s, twelve times that of water | derived |
| Check, displacement thickness as length | — | $U\delta^*/\nu=450$ with $\nu=10^{-6}$ m²/s | derived |
| Consistent set | — | $\mathrm{Re}_{\delta^*}=450$–$500$, $\delta^*=5.0$–$5.6$ mm, $x=0.76$–$0.94$ m, $\mathrm{Re}_x=6.8$–$8.4\times10^4$ | derived |

# Visualization

A time line: advect one line of passive markers released at the wire position for a short time.

# Features to reproduce

* Profile of the Blasius type, no inflection.

# Gaps

* **The printed definition is inconsistent.** Speed, thickness and Reynolds number agree for water only if the length is the displacement thickness. Set the case up with $\mathrm{Re}_{\delta^*}=450$–$500$: a stated choice, the one reading that needs a single change to the legend.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 30
2. Credit: Photograph by F. X. Wortmann; no published work is cited.
