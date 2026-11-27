---
type: Definition
title: "Cavity-based RDE combustor"
description: "Annular RDE chamber whose head-end region is deepened radially inward by a recess; in 3D kerosene–air simulations a deeper cavity favours stable co-rotating modes, delays the formation of stable waves, and raises specific thrust above the annular chamber at high inlet-area ratio."
status: established
aliases: [cavity RDE, cavity-based annular combustor, cavity combustor]
tags: [rotating-detonation, combustor-geometry, cavity-combustor, mode-stability, simulation]
timestamp: 2026-11-27T00:00:00Z
---

# Cavity-based RDE combustor

A cavity-based combustor is an annular
[rotating detonation engine](/definitions/rotating-detonation-engine.md)
chamber in which the channel is deepened near the head end by a recess in
the inner wall, so that the region next to the injector face is wider than
the downstream channel. The idea comes from the cavity flameholders of
scramjets, where the hot recirculation zone of the cavity shortens ignition
delay and holds the flame; Peng et al. (2019) proposed it for RDEs, as
[He et al. (2022)](/sources/he-2022.md) report (§1, attributed).

## The family studied by He et al.

He et al. simulate four models with the same outer radius (2.0 cm), length
(4.0 cm) and injection annulus (radii 1.5–2.0 cm at the head end) and a
cavity of radial depth 1.0, 0.67, 0.33 and 0 cm (C1–C4). The cavity
region spans two axial segments of 1.0 cm each; the shape of the
transition back to the channel is given only by a sketch (§2.3, Fig. 1). C4, with zero depth,
is the conventional annular chamber. The head-end face inside the
injection annulus ($r<1.5$ cm), which forms the head-end wall of the cavity,
is solid. Each model is run with four
[injection patterns](/methods/isentropic-micro-nozzle-injection.md)
($\psi$ = 44.5, 49.8, 54.7 and 100 %).

## Findings (single source, 16 simulations)

* **Mode stability rises with depth** (§3.3, Table 3). Every C1 and C2 case
  runs in a stable co-rotating mode. In C3 and C4 the discrete-injection
  cases are counter-rotating (ψ = 44.5 %: "ten and eight" waves, listed in
  order of increasing cavity depth, read as ten in C4 and eight in C3; the
  text does not state the assignment) or unstable (C3 at 54.7 %, C4 at 49.8 and
  54.7 %); only full-area injection is stable in all four. He et al. conclude
  that cavity chambers stabilise detonation more readily than the annular
  one and that the stable working range widens with depth, within the four
  models tested.
* **Slower, more tortuous bifurcation** (§3.3, Fig. 12). In the deepest
  cavity at ψ = 54.7 % (C1h3) waves drift radially inward into the cavity,
  where pressure is lower but reactant scarce, and die after collisions with
  each other or the cavity bottom; the first detonation front appears at
  316 μs, against 132 μs in the annular chamber (C4h3). See
  [multiplicity and bifurcation](/definitions/detonation-wave-multiplicity.md).
* **Weaker fronts.** The front is lower in the cavity chamber than in the
  annular one with full-area injection (1.18 against 1.76 cm) and meets the
  fresh layer at about 90° instead of about 67° (§3, Figs. 5–6).
* **Higher specific thrust at high ψ** (§3.4, Fig. 15). Below ψ ≈ 0.6 the
  four models give nearly the same
  [specific thrust](/definitions/specific-thrust-and-impulse.md); C3
  overtakes C4 above ψ ≈ 0.6, C1 and C2 above ψ ≈ 0.75, and at ψ = 1 the
  annular chamber is lowest (about 1590 against 1610–1615 N·s/kg, read from
  the figure).

These are single-configuration numerical results: one fuel (premixed
gaseous kerosene surrogate), one inlet stagnation state, one grid, no
experiment.

# Citations

1. [He et al. (2022)](/sources/he-2022.md), §1 (origin of the concept,
   attributed to Peng et al. 2019), §2.3 and Fig. 1 (geometry), §3.3 and
   Table 3 (mode stability), Fig. 12 (cavity wave dynamics), §3.4 and
   Fig. 15 (specific thrust).
