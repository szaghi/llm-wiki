---
type: Source
title: "Sjögreen, Yee & Vinokur (2014) — On high order finite-difference metric discretizations satisfying GCL on moving and deforming grids"
description: "Coordinate-invariant (symmetric) discretizations of the Jacobian and time metrics that satisfy the discrete volume law exactly whenever the space and time difference operators commute, with half the terms of the 2012 symmetric form of Abe et al., and the construction of linear multistep and Runge–Kutta time steps that keep the identity at their order of accuracy."
resource: "doi:10.1016/j.jcp.2014.01.045"
source_kind: paper
authors: [Sjögreen B., Yee H.C., Vinokur M.]
year: 2014
venue: "J. Comput. Phys. 265:211–220"
local_file: "/home/stefano/papers/mosaic/structured-mesh/2014_Crossref_Journal_of_Computational_Physics_Sjögreen_On_high_order_finite-difference_metric_discretizations_satis.pdf"
tags: [gcl, metric-identities, moving-mesh, time-integration, high-order]
timestamp: 2026-12-15T10:49:36Z
---

# Summary

A short note extending Vinokur and Yee's coordinate-invariant metric evaluation from steady to time-dependent grids
([geometric conservation law](/properties/geometric-conservation-law.md),
[conservative metric evaluation](/methods/conservative-metric-evaluation.md)). The Jacobian and the time metrics are
written as one third of a sum of derivatives of triple products of the position vector, e.g.
$J=\tfrac13\sum_i\partial_{\xi^i}\big(\mathbf x\cdot(\mathbf a_j\times\mathbf a_k)\big)$ ($i,j,k$ cyclic), and
differenced with commuting operators.

# Version read

Version of record, J. Comput. Phys. 265, 211–220 (2014), read in full, with the corrigendum J. Comput. Phys. 338
(2017) 650 (typographic errors in the Runge–Kutta formulas (46)–(52): equation numbers (47), (49) dropped, the first
two arguments of the moving-metric operator swapped).

# Key claims

1. With the coordinate-invariant forms and commuting difference operators along the different directions, the
   discrete metric identities and the discrete volume law hold exactly; only the outer operators take part in the
   cancellation, and the operators may differ between directions (eqs. 22–24, 36). **Derived**
2. The construction of Abe et al. (ICCFD7, 2012) decomposes the Jacobian once more and so needs twice the number of
   terms; the present form is equivalent with half of them (eq. 38). **Derived**
3. For a grid that is a given function of time, the time differences of the metrics may be taken between two other
   time levels than the undifferentiated factors (eq. 37), which lets every linear multistep method whose order does
   not exceed its number of steps carry time metrics of that order that satisfy the volume law exactly (Theorem 1).
   **Derived**
4. Runge–Kutta methods are not linear difference operators: a standard method used with conservative time metrics is
   not proved to satisfy the identity or to keep its order. Constructed two- and three-stage methods (conservative
   form, stage Jacobians) preserve constants exactly; the two-stage one is second-order accurate (Appendix A). **Derived**
5. No numerical tests; they are announced as planned (§4). **Stated**

# Notation map

| Sjögreen, Yee & Vinokur (2014) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $\mathbf S^{(\xi)}$, $\mathbf S^{(\eta)}$, $\mathbf S^{(\zeta)}$ | $J\mathbf a^1$, $J\mathbf a^2$, $J\mathbf a^3$ | metric terms |
| $\mathbf r$, $\mathbf r_\xi$ | $\mathbf x$, $\mathbf a_1$ | position vector and covariant base vectors |
| $\tau$, $\mathbf r_\tau$ | $t$, $\dot{\mathbf x}$ | time and grid velocity |
| $D^{(\xi)}$, $D^{(\tau)}$ | $\delta_i$, $\delta_t$ | space and time difference operators |

# Reference list

10 references, merged complete into the [bibliography](/bibliography.md) from the Crossref deposited list.

# Pages created or updated

Chunk 7 (2026-12-15). This source is cited on:

- [Geometric conservation law](/properties/geometric-conservation-law.md)
- [Conservative metric evaluation](/methods/conservative-metric-evaluation.md)
