---
type: Definition
title: "Rotating detonation engine"
description: "Combustor in which one or more detonation waves travel continuously around an annular, hollow or cavity-based chamber through a layer of fresh mixture fed axially from the head end, with the products expanding axially to the exit."
status: established
aliases: [RDE, rotating detonation combustor, RDC, continuous spin detonation engine, continuously rotating detonation engine]
tags: [rotating-detonation, definition, combustor-geometry, injection]
timestamp: 2026-11-26T00:00:00Z
---

# Rotating detonation engine

A rotating detonation engine (RDE) burns its propellant in one or more
detonation waves that propagate azimuthally, without stopping, around a
chamber of revolution. Fresh mixture enters axially through the head end
(the injector face at $z=0$) and forms a layer of height $h$ ahead of each
wave; the wave consumes the layer, and the burnt gas behind it expands
axially to the exit while new mixture refills the layer before the next
passage. The engine is therefore steady in the frame of the waves and
unsteady at any fixed point, where the waves pass at frequency $f_w$.
[He et al. (2022)](/sources/he-2022.md) motivate the concept by its higher
thermodynamic efficiency and faster heat release than deflagration-based
engines (§1, stated with the literature, not demonstrated in the paper).

## Configuration terms

* **Chamber.** The *annular* chamber, a channel between two coaxial
  cylinders, is the conventional form. A *cavity-based* chamber deepens the
  head-end part of the channel by a recess; see
  [cavity-based RDE combustor](/definitions/cavity-based-combustor.md).
  He et al. treat the annular chamber as the zero-depth member of a cavity
  family (model C4).
* **Injection.** The fresh mixture enters either through the whole injection
  annulus (*full-area injection*, inlet-area ratio $\psi=1$) or through
  discrete orifices (*array-hole* or *discrete* injection, $\psi<1$), which
  leaves strips of reactant separated by gaps. Numerical models of both are
  described under [isentropic micro-nozzle injection](/methods/isentropic-micro-nozzle-injection.md).
* **Fresh-mixture layer.** In He et al.'s simulations of a premixed
  kerosene–air RDE the layer is a smooth triangle in the annular chamber
  with full-area injection, a wrinkled layer in the cavity chamber with
  full-area injection, and a set of strips with array-hole injection
  (§3, Figs. 4–6). The detonation front height is 1.76 cm (annular,
  full-area), 1.18 cm (deepest cavity, full-area) and 0.59 cm (deepest
  cavity, array holes); the angle between the front and the bottom line of
  the fresh layer is about 90° in the cavity chamber and about 67° in the
  annular one.
* **Wave count and direction.** The number of waves and their sense of
  rotation define the propagation mode; how and why they change is the
  subject of [multiplicity and bifurcation of rotating detonation waves](/definitions/detonation-wave-multiplicity.md).
* **Performance.** Thrust is reduced to [specific thrust and specific impulse](/definitions/specific-thrust-and-impulse.md),
  whose mass-flow basis has to be stated.

# Citations

1. [He et al. (2022)](/sources/he-2022.md), §1 (motivation), §2.3
   (configurations, injection), §3 and Figs. 4–6 (fresh-mixture layer,
   front height, intersection angle).
