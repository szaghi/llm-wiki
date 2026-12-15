---
type: Source
title: "Jiang, Shu & Zhang (2014) — Free-stream preserving finite difference schemes on curvilinear meshes"
description: "Finite-difference WENO in the alternative flux formulation — WENO interpolation of the solution, a two-point monotone flux and linear higher-derivative corrections — reduces to a linear scheme for a uniform state, so the conservative metric technique applies and the free stream is preserved on stationary and moving curvilinear grids, which standard flux-reconstructing WENO cannot do."
resource: "doi:10.4310/MAA.2014.v21.n1.a1"
source_kind: paper
authors: [Jiang Y., Shu C.-W., Zhang M.]
year: 2014
venue: "Methods Appl. Anal. 21:1–30"
local_file: "/home/stefano/papers/mosaic/structured-mesh/2014_Crossref_Methods_and_Applications_of_Analysis_Jiang_Free-stream_preserving_finite_difference_schemes_on_curvilin.pdf"
tags: [free-stream-preservation, weno, metric-identities, finite-difference]
timestamp: 2026-12-15T10:49:36Z
---

# Summary

The numerical flux at a half point is built from the WENO-interpolated solution states on either side, a monotone
two-point flux evaluated with the metrics interpolated to the half point by a fixed linear stencil, and correction
terms in the second and fourth derivatives of the transformed flux, approximated by fixed linear stencils. For a
uniform state the interpolated states equal the state, the scheme is linear, and the conservative metric technique of
Thomas and Lombard / Visbal and Gaitonde makes the flux difference vanish
([conservative metric evaluation](/methods/conservative-metric-evaluation.md),
[free-stream preservation](/properties/free-stream-preservation.md)).

# Version read

Version of record, Methods Appl. Anal. 21(1), 1–30 (2014). §§1–3 and §5 read; §4 (tests) by results and figures.

# Key claims

1. Standard finite-difference WENO reconstructs fluxes that contain the metrics, so the nonlinear weights break the
   cancellation; the alternative flux formulation interpolates the solution and keeps the metric evaluation linear
   (§1, §3). **Derived**
2. For constant $\mathbf q$ the scheme degenerates to a linear one and the flux difference is $\mathbf q$ times a
   linear difference of the metrics, which vanishes with conservatively evaluated metrics (eqs. 22–24). **Derived**
3. Free stream preserved to round-off ($L_2$ errors of the cross velocities below $10^{-14}$, against about $10^{-3}$
   for standard WENO) on stationary wavy, randomized and spherical grids and on a moving wavy grid; vortex
   preservation much better with Lax–Friedrichs and HLLC fluxes; flow past a cylinder equally good with both (§4).
   **Shown**

# Notation map

| Jiang, Shu & Zhang (2014) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $\tilde\xi_x=J\xi_x$ (similarly $\tilde\xi_t$) | $J\xi^i_{x_j}$, $J\xi^i_t$ | metric terms |
| $\tilde E$, $\tilde F$, $\tilde G$ | $\hat{\mathbf f}^1$, $\hat{\mathbf f}^2$, $\hat{\mathbf f}^3$ | contravariant fluxes |
| $Q$ | $\mathbf q$ | conserved variables |
| $k$ (scheme order) | $r$ | order of accuracy |
| $\tau$ | $t$ | time |

# Reference list

14 references, transcribed complete from the printed list (Crossref holds no deposited list) and merged into the
[bibliography](/bibliography.md). Printed slips: Jiang and Shu (1996) given as J. Comput. Phys. 181 (the volume is
126); Visbal's initials printed R. M.; Trépanier's printed T. Y.

# Pages created or updated

Chunk 7 (2026-12-15). This source is cited on:

- [Conservative metric evaluation](/methods/conservative-metric-evaluation.md)
- [Free-stream preservation](/properties/free-stream-preservation.md)
