---
type: Method
title: "Isothermal HLLD Riemann solver"
description: "HLLD for isothermal MHD: with no entropy mode the fan holds three states between two fast and two Alfvén waves; density, normal momentum and their fluxes are the HLL averages, the fan velocity is the HLL mass flux over the HLL density, and the Alfvén speeds are forced by compatibility; Roe-level accuracy at lower cost."
status: established
aliases: [isothermal HLLD, IMHD HLLD]
tags: [riemann-solver, godunov, mhd, isothermal, shock-capturing]
timestamp: 2026-12-04T00:00:00Z
---

# Isothermal HLLD Riemann solver

[Mignone (2007)](/sources/mignone-2007-b.md) builds the isothermal
counterpart of [HLLD](/methods/hlld-solver.md). Gas pressure is the squared
constant sound speed times $\rho$, there is no energy equation, and the
isothermal Riemann problem has six waves: fast, slow and Alfvén pairs, with
no entropy mode (§2).

## Construction

* **Three states, four waves** (§3). As in HLLD, density, normal velocity
  $u_n$ and total pressure are constant over the fan and slow modes cannot
  form inside it. With no entropy wave this leaves two outer states behind
  the fast waves and **one** central state between the two Alfvén waves,
  not HLLD's four states.
* **Why the adiabatic route fails** (eqs. 18–19). Mass and normal-momentum
  jump conditions across the two outer waves are four equations in three
  unknowns (density, normal velocity, total pressure): overdetermined.
* **The closure** (eqs. 20–23). Density, normal momentum and their flux
  components are set to their [HLL](/methods/hll-solver.md) averages in all
  three states, which satisfies their jump conditions across every wave.
* **The fan velocity** is the HLL mass flux over the HLL density, not the HLL
  normal momentum over the HLL density. Only the first lets transverse
  velocities be passively advected, with no jump across the outer sound
  waves, when the field vanishes. In HLLD the entropy wave fixes this
  velocity; here it is a choice, justified by that limit.
* **Alfvén speeds** (eq. 29): the fan velocity minus and plus $|B_n|$ over
  the square root of the fan density. They are not estimated: the tangential
  jump conditions across the inner waves are compatible on both sides only
  for these speeds.
* **States** (eqs. 30–37). The outer transverse momenta and fields are
  closed-form functions of the adjacent side's state, the outer speed and
  the two Alfvén speeds, and reduce to the side's values as
  $\mathbf B \to 0$. The central transverse momentum is the mean of the two
  outer ones plus half the right-minus-left jump of the outer transverse
  field times the square root of the fan density times $\mathrm{sign}(B_n)$;
  the central transverse field is the mean of the outer ones plus half the
  jump of the outer transverse momentum divided by that factor. These are HLLD's
  inner states with the two outer densities equal.
* **Flux** (eq. 38): five cases by the signs of the four speeds.
* **Outer speeds** (eq. 39): Davis's estimate from both sides' fast speeds,
  or Einfeldt's.

The count closes: 24 unknowns (three states of eight variables) against 12
outer jump conditions, 8 inner continuity conditions and 4 tangential
equations.

## Degenerate cases

* **Zero transverse field, $B_n^2$ above the squared sound speed times the
  side's density.** An Alfvén speed meets the adjacent outer speed and the
  outer-state denominators vanish; the transverse jumps are set to zero, as
  in HLLD's 0/0 case (p. 1432).
* **$B_n \to 0$.** Only the outer states are needed. The exact solution has
  one tangential discontinuity moving with the fan velocity. HLLD resolves
  it with its middle wave, density jump included; the isothermal solver
  keeps the HLL density across it and resolves only the tangential jumps,
  so it does not reduce to HLL either (p. 1433). On Mignone's colliding-flow
  tube with $B_n = 0$ it still gives a flat central density where HLL and
  Roe produce spikes.

## Properties

* **Positivity.** Mignone calls it "trivial": no energy equation, and the
  fan density is the HLL average (p. 1433). The page records no further
  proof.
* **Accuracy and cost** (§4). First-order 1D tests: indistinguishable from
  Roe where rotational waves are present, and better than Roe on the
  $B_n = 0$ tube (L1 density 0.03% against 0.1% at the finest grid).
  Standing Alfvén decay: numerical dissipation equal to Roe's, a third of
  HLL's at first order. 2D run times HLL : isothermal HLLD : Roe $= 1 :
  1.21 : 2.01$ (blast wave) and $1 : 1.25 : 2.06$ (Orszag–Tang). The same
  code with an adiabatic equation of state at $\gamma = 1.01$ costs
  1.2–1.35 times more, the paper's argument for a dedicated isothermal
  solver.

## Divergence constraint

As for HLLD, $B_n$ is a constant in 1D. Mignone's 2D runs use the
[flux-CT](/methods/flux-ct.md) update of
[Balsara & Spicer](/sources/balsara-spicer-1999.md), the edge field being
the arithmetic average of the four adjacent face fluxes; no divergence is
measured. [Mignone & Del Zanna (2021)](/sources/mignone-2021.md)
(Appendix A) derive the isothermal coefficient of their composition formula
from eqs. 32–33, with the same fan velocity, fan density and Alfvén speeds,
so an [upwind CT](/methods/upwind-constrained-transport.md) edge EMF can be
built from this solver.

# Citations

1. [Mignone (2007)](/sources/mignone-2007-b.md), §§2–4, eqs. 8–44, Table 1, Figs. 2–7.
2. [Mignone & Del Zanna (2021)](/sources/mignone-2021.md), Appendix A, eqs. A.1–A.3.
