---
type: Definition
title: "Multiplicity and bifurcation of rotating detonation waves"
description: "Multiplicity is the existence of several rotating detonation waves (their number and directions) in one chamber; bifurcation is the process by which the wave count increases. Together with mode stability and mode locking, these terms classify RDE propagation modes."
status: established
aliases: [wave multiplicity, wave bifurcation, propagation mode, operation mode, multi-wave mode, mode-locked RDE, mode locking]
tags: [rotating-detonation, wave-multiplicity, bifurcation, propagation-mode, mode-stability]
timestamp: 2026-11-26T00:00:00Z
---

# Multiplicity and bifurcation of rotating detonation waves

**Multiplicity** is the existence of more than one detonation wave in a
[rotating detonation engine](/definitions/rotating-detonation-engine.md):
the number of waves and their directions of travel. St. George et al.
introduced the term (paper dated 2017, online 2016). Zhao and Zhang (2020)
described it as the bifurcation of the wave number together with changes in
propagation direction. Bykovskii and co-workers had already studied
multiple waves experimentally from 2003. All three are cited by
[He et al. (2022)](/sources/he-2022.md) (§1, attributed). He et al.
separate the two terms:

* **multiplicity** is the *state*: several waves present;
* **bifurcation** is the *process*: the wave count increases, usually through
  the birth of new waves.

## Propagation modes

He et al. classify the operation modes as follows (§3.3, Table 3):

| Mode | Description | Stability |
|---|---|---|
| single wave or $n_w$ co-rotating ("homo-rotating") waves | waves of equal sense, steady speed and thrust | stable |
| counter-rotating | waves travelling in both senses and colliding; much lower wave speed because of the velocity deficit from the collisions | less stable |
| transient | wave count changes in time, e.g. periodically | unstable |
| quenching | waves extinguish | unstable |

Transient and quenching modes give large swings in thrust and wave speed,
which is why they are undesirable. The wave count reported for a case is
the *detonation waves count* (DWC) of its final state.

## Mode locking

A *mode-locked* RDE keeps its wave count when operating parameters change.
Koch et al. (2020) explain it with a driven–dissipative model: when the
rates of combustion, mixing and energy ejection balance, the system does not
bifurcate to another wave count (attributed by He et al., §3.1). He et al.
observe one instance. In their cavity model C2, raising the
[inlet-area ratio](/methods/isentropic-micro-nozzle-injection.md) from 44.5
to 54.7 % leaves four co-rotating waves unchanged, while the other models
lose waves over the same range (Fig. 7b). They read this as a mode-locked
state, and as a sign that some
[cavity configurations](/definitions/cavity-based-combustor.md) are more
stable.

## What changes the wave count

The experiments and simulations that He et al. review (§1, attributed)
report more waves under several changes: fewer injection holes, higher
equivalence ratio or higher mass flow rate (Rankin et al. 2017), higher mass
flow rate (Anand et al. 2016), or a narrower air-inlet slit (Frolov et al.
2015). He et al. separate the effect of injection geometry from that of
mass flow in their own simulations (§3.1, Figs. 7–9):

* With array-hole injection the wave count falls as $\psi$ rises. In the
  deepest cavity it is 4, 3, 3 and 1 waves at $\psi$ = 44.5, 49.8, 54.7 and
  100 %; every array-hole case has several waves and every full-area case
  has one.
* Array-hole injection delivers less mass flow than full-area injection, so
  the authors repeat the full-area cases with the inlet pressure lowered to
  the array-hole mass flow (cases Cxh5). All four still run with one,
  weaker, wave.
* They conclude that the injection pattern, not the mass flow, is the
  dominant factor in their cases. They propose that the underlying variable
  is the circumferential homogeneity of the detonable reactant: see the
  [multiplicity–homogeneity hypothesis](/results/multiplicity-homogeneity-hypothesis.md).

He et al. also name other factors, combustor configuration and energy
dissipation, that they do not study. They add a path through hot spots:
with discrete injection, deflagration can enter the gaps between reactant
strips and ignite explosive spots that may grow into new detonations
(after Zhao et al., §3.2).

## Bifurcation pathways

Several mechanisms of wave birth are proposed, and there is no consensus.
He et al. list them (§1, attributed):

* micro-explosions in fresh fuel ignited by shock waves, some of which grow
  into detonation waves; collisions of asymmetric waves; detachment of the
  detonation tail (Wang and co-workers, 2016–2018, injection that He et al.
  describe as full-area, $\psi=1$);
* a shock from the main wave running the other way and becoming a new wave
  that collides with the first periodically (Schwer and Kailasanath, 2D,
  with varied injection patterns);
* interaction of travelling shocks with the deflagrative front during a
  chaotic propagation stage (Zhao and Zhang, 2D), with frequent extinction,
  re-ignition and re-orientation;
* attenuation of counter-rotating waves into sporadic combustion that may
  later re-initiate detonation (Smirnov et al.).

He et al. add two 3D observations at $\psi$ = 54.7 % (§3.3, Figs. 12–14):

* **Cavity chamber (C1h3): tortuous.** The initial wave quenches, and no
  front exists until 316 μs. Waves that drift inward into the cavity die
  after collisions; waves travelling around the circumference survive. The
  first stable wave, with an oblique shock attached, forms at 400 μs, and a
  stable three-wave mode at 484 μs. The authors attribute the delay to the
  low pressure and scarce reactant in the cavity, which cause frequent
  disordered collisions and quenching. The wavelet that survives resembles
  a shock-ignited wavelet reported by Yao et al. (2017).
* **Annular chamber (C4h3): periodic.** The first front appears at 132 μs.
  After quenching and re-ignition the case settles at 288 μs into a
  transient mode in which the count alternates between 3 and 2 with a
  period of about 240 μs. A third wave appears where combustion products
  penetrate the contact surface between fresh mixture and products, and
  the deflagration along that surface turns into detonation.

For the cavity models C2 and C3 the first front forms at 196 and 172 μs,
and the stable or relatively stable mode at 364 and 452 μs.

# Citations

1. [He et al. (2022)](/sources/he-2022.md), §1 (terms and literature,
   attributed), §3.1 and Figs. 7–9 (wave count against $\psi$, control
   cases Cxh5, mode locking), §3.2 (hot spots), §3.3, Table 3 and
   Figs. 12–14 (mode classes, bifurcation processes).
