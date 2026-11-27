---
type: Method
title: "Homogeneity of the detonable reactants (HDR) metric"
description: "Post-processing metric for an RDE flow field: cells are classed as detonable mixture by an equivalence-ratio window calibrated on a heat-release-rate threshold, binned by azimuth, and the variance of the bin fractions measures how unevenly the detonable mixture is spread around the circumference."
status: established
aliases: [HDR, homogeneity of detonable reactants, inhomogeneity of detonable reactants, IDR, relative-frequency variance, fraction of detonable reactant]
tags: [mixing, wave-multiplicity, post-processing, rotating-detonation]
timestamp: 2026-11-26T00:00:00Z
---

# Homogeneity of the detonable reactants (HDR) metric

[He et al. (2022)](/sources/he-2022.md) need a way to compare how evenly
the burnable reactant is spread around an RDE annulus from case to case.
They use the term *fraction of detonable reactant* in place of *mixing
level*, because mixing level means the combustible fraction of the reactant
in non-premixed flow and does not fit their premixed simulations (§1).
Earlier work measured mixing along the axis (Zhao and Zhang 2020). He et al.
argue that
[wave multiplicity](/definitions/detonation-wave-multiplicity.md) depends
on the *circumferential* distribution instead, and define the metric
around the circumference (§3.2).

## Procedure

1. **Detonable equivalence-ratio window.** At an instant of relatively
   stable operation, plot the heat-release rate per unit volume $\dot q$ of
   every cell in the fluid domain against the local equivalence ratio
   $\phi$. Cells with $\dot q > \dot q_{\mathrm{th}}$ count as detonating. He et al.
   take $\dot q_{\mathrm{th}} = 8\times10^{12}$ W/m³, following Zhao et al. (2021). The
   range of $\phi$ covered by the detonating cells is the detonable window
   (Fig. 10).
2. **Detonable mixture.** A cell holds detonable mixture when its $\phi$ is
   inside the window.
3. **Exclude the detonation zones.** Homogeneity is measured on mixture
   that has not yet reacted, as Zhao and Zhang (2020) and Gaillard et al.
   (2015) also do. Cells in the zones occupied by detonation waves are
   therefore excluded from the variance.
4. **Azimuthal histogram.** Divide $[0,2\pi)$ into $N_\theta$ equal bins
   ($N_\theta$ = 180, 2° each). With $n_j$ detonable-mixture cells in bin
   $j$, the relative frequency of bin $j$ is

   $$
   P_j=\frac{n_j}{\sum_{k=1}^{N_\theta} n_k},\qquad \sum_{j=1}^{N_\theta}P_j=1 .
   $$

5. **Metric.** The variance $\sigma_P^2$ of the $P_j$ over the bins. A low
   $\sigma_P^2$ means a homogeneous circumferential distribution (high
   HDR); a high $\sigma_P^2$ means a discontinuous, chaotic one (low HDR).

The same procedure applied at several instants of one run tracks the
homogeneity in time (§3.3, Table 4).

## Limitations

* **Equivalence ratio undefined.** The paper does not define $\phi$.
  Its reactant is injected premixed and stoichiometric, so the spread of
  $\phi$ in Fig. 10 must come from partial reaction or from the way $\phi$
  is computed in burning gas. The paper does not discuss this.
* **Normalisation of the variance.** The printed values (0.00098–0.00322,
  Tables 2 and 4) are too large to be the variance of the plotted fractions
  (reader's check). In Fig. 11 every $P_j$ lies between 0 and 0.03, and a
  set of numbers confined to an interval of length $L$ has variance at most
  $L^2/4$ (Popoviciu's inequality), here $2.25\times10^{-4}$. Because the
  argument rests only on the ranking of cases, the conclusions do not
  depend on this, but the numbers cannot be reproduced from the stated
  definition. They are of the size one would expect from a standard
  deviation.
* **Threshold dependence.** $\dot q_{\mathrm{th}}$ is borrowed from another study, and
  its selection is shown only in supplementary material (Fig. S2). The
  sensitivity of $\sigma_P^2$ to $\dot q_{\mathrm{th}}$ and to $N_\theta$ is not
  reported.
* **Cell counts, not mass.** $P_j$ counts grid cells, so on a non-uniform
  grid it weights regions by cell density rather than by mass or volume.

# Citations

1. [He et al. (2022)](/sources/he-2022.md), §1 (fraction of detonable
   reactant), §3.2, Fig. 10 (detonable window), Eq. 20 and Fig. 11
   (relative frequency), Table 2; §3.3, Fig. 14 and Table 4 (use in time).
