---
type: Result
title: "Multiplicity–homogeneity hypothesis"
description: "Conjecture that, within a given RDE configuration, the number of detonation waves rises as the detonable reactant becomes less evenly spread around the circumference, supported by a within-model correlation in 16 kerosene–air simulations and by consistent readings of earlier experiments, but not tested causally."
status: hypothesis
aliases: [HDR hypothesis, inhomogeneity causes multiplicity]
tags: [wave-multiplicity, bifurcation, mixing, injection, rotating-detonation]
timestamp: 2026-11-26T00:00:00Z
---

# Multiplicity–homogeneity hypothesis

**Statement** ([He et al. 2022](/sources/he-2022.md), §1, §3.2, §4).
The [multiplicity](/definitions/detonation-wave-multiplicity.md) of rotating
detonation waves is closely related to how unevenly the detonable reactant
is distributed around the circumference. As homogeneity falls, measured by a
rise in the variance $\sigma_P^2$ of the
[HDR metric](/methods/detonable-reactant-homogeneity.md), the wave count
rises. The usual control parameters (number of injection holes, mass flow
rate, equivalence ratio) act through this variable. The same idea is
extended to [bifurcation](/definitions/detonation-wave-multiplicity.md): a
periodic change in the wave count follows a periodic change in the
distribution. The authors call it a hypothesis and test it by correlation.

## Evidence offered

* **Across injection patterns** (Table 2). In every one of the four
  combustor models, $\sigma_P^2$ falls as the inlet-area ratio $\psi$ rises,
  and full-area injection ($\psi$ = 1) has both the lowest $\sigma_P^2$ of
  its model and a single wave:

  | Model | $\psi$ = 44.5 % | 49.8 % | 54.7 % | 100 % |
  |---|---|---|---|---|
  | C1 | 0.00273 | 0.00263 | 0.00222 | 0.00119 |
  | C2 | 0.00311 | 0.00265 | 0.00220 | 0.00125 |
  | C3 | 0.00264 | 0.00250 | 0.00214 | 0.00142 |
  | C4 | 0.00322 | 0.00255 | 0.00240 | 0.00230 |

  The same holds at the wave level for C1: 4, 3, 3 and 1 waves.
* **Mass flow is not the driver.** Full-area cases run at the lower mass
  flow of the array-hole cases still have one wave (§3.1, Fig. 9).
* **In time** (§3.3, Table 4, annular case C4h3 at $\psi$ = 54.7 %).
  $\sigma_P^2$ is 0.00098 with 1 wave (132 μs), 0.00244 and 0.00240 with
  2 waves (228 and 900 μs), and 0.00255 and 0.00256 with 3 waves (288 and
  992 μs).
* **Literature read in its favour** (§3.2, attributed):
  * Stechmann, Heister and Sardeshmukh (2016): fewer, faster waves with
    upstream injectors. He et al. suggest the longer mixing length improves
    homogeneity.
  * Rankin et al. (2017): one wave becomes two when the fuel holes go from
    120 to 80.
  * Zhao et al. (2021): better mixing goes with one wave, poorer mixing
    with three.
  * Zhao and Zhang (2020): beyond some mass flow rate, mixing worsens as
    mass flow rises, in the same AFRL engine where Rankin et al. saw one
    wave become two.

## Limits of the evidence

The paper itself restricts the claim to one model and names mode locking
for C2. The rest of this list is the reader's reading of the paper's own
tables.

* **Within a model only.** The paper restricts the claim to "one model".
  Across models the variance does not order the wave count: C4h4 has one
  wave at 0.00230, while C1h3 has three at 0.00222.
* **A counter-example inside the data.** In model C2, $\sigma_P^2$ falls
  from 0.00311 to 0.00220 between $\psi$ = 44.5 and 54.7 % while the count
  stays at four waves. The authors call this mode locking, which means the
  hypothesis cannot predict the count where locking occurs.
* **Confounding.** $\psi$, the gap width between reactant strips and
  $\sigma_P^2$ all change together by design. The control cases Cxh5
  remove the mass-flow confound but not the geometric one, so the data
  cannot separate homogeneity from the presence of gaps where hot spots can
  form. The paper itself offers gaps as a second mechanism (§3.2).
* **Small differences, no uncertainty.** In Table 4 the two-wave and
  three-wave instants differ by about 5 % in $\sigma_P^2$. Neither table
  gives an uncertainty, or the sensitivity to the heat-release threshold or
  to $N_\theta$.
* **Unstable and counter-rotating cases.** Several low-$\psi$ cases in C3
  and C4 are counter-rotating or transient (see
  [cavity-based combustor](/definitions/cavity-based-combustor.md), Table 3).
  Their wave count is not a steady quantity, but they are ranked in the
  same table.
* **Causal language.** The abstract says the decrease of HDR *causes* the
  increase in wave number. The data show co-variation, and no case varies
  homogeneity at fixed $\psi$.

He et al. note that combustor configuration and energy dissipation also
affect multiplicity. They tie the hypothesis to pressure gain without
demonstrating it: higher HDR gave a larger detonated fraction and a
pressure–specific-volume ($p$–$1/\rho$) scatter closer to the ideal ZND path (case C2h4 against C2h1, Fig. 16), so
they consider HDR control a key to pressure gain.

# Citations

1. [He et al. (2022)](/sources/he-2022.md), Abstract, §1 (origin of the
   hypothesis), §3.1 and Fig. 9 (mass-flow control), §3.2, Table 2 and
   Fig. 11 (across patterns), §3.3, Table 4 and Fig. 14 (in time), §3.4 and
   Fig. 16 (pressure-gain remark).
