---
type: Source
title: "Nonomura, Terakado, Abe & Fujii (2015) — A new technique for freestream preservation of finite-difference WENO on curvilinear grid"
description: "Standard finite-difference WENO split into a consistent central part, differenced with conservative metrics, and a numerical dissipation part whose upwind fluxes use metrics frozen at the half point, so the dissipation vanishes for a uniform flow: the free stream is preserved on stationary curvilinear grids, the order is kept, and wavy, random and delta-wing grids run better."
resource: "doi:10.1016/j.compfluid.2014.09.025"
source_kind: paper
authors: [Nonomura T., Terakado D., Abe Y., Fujii K.]
year: 2015
venue: "Comput. Fluids 107:242–255"
local_file: "/home/stefano/papers/mosaic/structured-mesh/2015_Crossref_Computers_amp_Fluids_Nonomura_A_new_technique_for_freestream_preservation_of_finite-differ.pdf"
tags: [free-stream-preservation, weno, metric-identities, finite-difference]
timestamp: 2026-12-15T10:49:36Z
---

# Summary

The fifth-order WENO flux is rewritten as a sixth-order central flux minus a numerical dissipation built from the
split (upwinding) fluxes. The central part takes the conservative metric technique directly; in the dissipation part
the metrics of the split fluxes at both points of every difference are frozen at the half point (the average of the
two node values), so it vanishes for a uniform state
([conservative metric evaluation](/methods/conservative-metric-evaluation.md)).

# Version read

Version of record (open access), Comput. Fluids 107, 242–255 (2015). §§1–2 and §4 read; §3 (tests) by results,
tables and figures; Appendix A (WENOCU) in outline.

# Key claims

1. With metrics frozen only in the upwinding fluxes of the dissipation part, the free stream is preserved on
   stationary curvilinear grids and the formal order of WENO is maintained; on a Cartesian grid the original scheme
   is recovered (§2.3, §4). **Shown**
2. The technique carries over to high-resolution WENO variants (WENOCU) without losing their resolution, and leaves
   shock capturing unchanged (double Mach reflection, supersonic cylinder) (§3, §4). **Shown**
3. Vortex resolution on wavy and random grids is much improved; for the flow around a delta wing the standard WENO
   blows up (step 1712) while the freestream-preserving WENO does not (§3.5, Table 6). **Shown**
4. WCNS, point-flux WENO and the alternative-formulation WENO preserve the free stream by interpolating flow variables
   and metrics independently; the alternative-formulation WENO is analytically equivalent to a variant of WCNS (a
   special hybrid weighted compact nonlinear scheme) (§1, citing the authors' own work). **Stated**
5. Extension to moving and deforming grids is left for future work (§4). **Stated**

# Notation map

| Nonomura, Terakado, Abe & Fujii (2015) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $\tilde E$, $\tilde F$, $\tilde G$ | $\hat{\mathbf f}^1$, $\hat{\mathbf f}^2$, $\hat{\mathbf f}^3$ | contravariant fluxes |
| $\xi_x/J$ | $J\xi^i_{x_j}$ | the source's $J$ is the inverse Jacobian |
| $\tilde Q$ | $\hat{\mathbf q}$ | |
| SCL | metric identities | surface closure law |

# Reference list

36 references, merged complete into the [bibliography](/bibliography.md) from the Crossref deposited list.

# Pages created or updated

Chunk 7 (2026-12-15). This source is cited on:

- [Conservative metric evaluation](/methods/conservative-metric-evaluation.md)
