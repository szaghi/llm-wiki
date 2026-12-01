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

![Figure 227 of Van Dyke (1982)](/figures/fig-227-p137-d.svg)

# Setup

* Flat plate at zero incidence, with a slightly blunt leading edge, followed by a concave cylindrical surface.
* The surface is roughened so that the boundary layer is turbulent and stays attached.

# Conditions

| Quantity | As printed | Value | Provenance |
|---|---|---|---|
| Mach number | 1.96 | $\mathrm{Ma}_1=1.96$ | printed |
| Total turning | 22.5 degrees | $\theta=22.5^\circ$ | printed |
| Wall layer: isentropic compression through the turning | — | Prandtl–Meyer angle $25.27^\circ$ at $1.96$, so $\mathrm{Ma}=1.17$ after $22.5^\circ$, pressure ratio $3.16$ ($\gamma=1.4$) | derived |
| Outer shock at the same pressure ratio (weak branch) | — | $\beta=59.5^\circ$, $\theta=21.6^\circ$, $\mathrm{Ma}_2=1.05$ (reflected wave neglected) | derived |
| Largest turning by one attached shock | — | $22.3^\circ$ at $1.96$: the outer shock is close to detachment | derived |
| Radius, plate length, Reynolds number | — | — | missing |

# Visualization

Schlieren, knife edge along the stream: compare with the transverse density gradient $\partial\rho/\partial y$.

# Features to reproduce

* Fan of compression waves converging away from the wall.
* Oblique shock springing from near the focus.
* Weak leading-edge shock crossing the field above the fan.

# Gaps

* The turning of $22.5^\circ$ is that of the surface. The wall layer can be turned through it isentropically; the outer shock, matched in pressure, turns about one degree less, and a weak reflected wave and a slip line from the focus take up the difference. Test of a computation: outer turning near $21.6^\circ$, slip line leaving the focus.
* The radius over plate length can be measured from the photograph.

# Citations

1. [Van Dyke (1982)](/sources/van-dyke-1982.md), fig. 227
2. Original work: Johannesen 1952 (`johannesen-1952` in the [bibliography](/bibliography.md)); not ingested.
