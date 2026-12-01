---
type: Benchmark
title: "Oblique shock built by a concave surface"
description: "Compression fan from a concave cylindrical surface at Mach 1.96 converging into an oblique shock that turns the stream by 22.5 degrees."
status: established
tags: [family-10-shock-waves, grade-b, schlieren, oblique-shock, compression-fan]
timestamp: 2026-12-01T00:00:00Z
---

# Oblique shock built by a concave surface

Figure 227 of [Van Dyke (1982)](/sources/van-dyke-1982.md), family *10. Shock waves*, page 137. Reproducibility grade **B** (closable by a measurement or a stated choice).

A concave cylindrical surface in a supersonic stream sends out compression waves that converge, roughly to a point, and form an oblique shock turning the stream through the full angle of the surface.

# Setup

* Flat plate at zero incidence, with a slightly blunt leading edge, followed by a concave cylindrical surface.
* The surface is roughened so that the boundary layer is turbulent and stays attached.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Mach number | 1.96 | $\mathrm{Ma}_1=1.96$ | printed |
| Total turning | 22.5 degrees | $\theta=22.5^\circ$ | printed |
| Largest turning by one attached oblique shock | — | $\theta_{\max}=22.27^\circ$ at $\mathrm{Ma}_1=1.96$, $\gamma=1.4$ (closed form of the $\theta$–$\beta$–$\mathrm{Ma}$ relation) | derived |
| Radius, plate length, Reynolds number | — | — | missing |

# Visualization

Schlieren with the knife edge parallel to the free stream: compare with the transverse density gradient $\partial\rho/\partial y$.

# Features to reproduce

* Fan of compression waves converging away from the wall.
* Oblique shock springing from near the focus.
* Weak leading-edge shock crossing the field above the fan.

# Gaps

* **The printed turning exceeds the attached-shock limit.** A single oblique shock from the undisturbed stream cannot turn it by $22.5^\circ$ ($22.27^\circ$ at most, inviscid, $\gamma=1.4$); the 0.2 degree margin is within plausible rounding of Mach number and angle, so treat the outer shock as close to detachment.
* The radius over plate length can be measured from the photograph.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 227
2. Original work: Johannesen 1952 (`johannesen-1952` in the [bibliography](/bibliography.md)); not ingested.
