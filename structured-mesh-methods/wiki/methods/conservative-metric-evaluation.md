---
type: Method
title: "Conservative metric evaluation"
description: "Computing the metric terms of a curvilinear discretization in a conservative (curl) form with the same discrete operators as the flux divergence, so that the discrete metric identities hold: the Thomas–Lombard form, the conditions of the conservative metric method (outer operator equal to the flux operator, inner equal to outer), the symmetrical (coordinate-invariant) form and its geometric meaning, conservative time metrics on deforming grids, the curl forms for spectral elements, and why upwind and WENO fluxes break it and how they are repaired."
status: established
aliases: [conservative metric method, CMM, symmetrical conservative metric method, SCMM, conservative curl form, invariant curl form, Thomas–Lombard metrics, asymmetric conservative metrics, symmetric conservative metrics]
tags: [free-stream-preservation, metric-identities, high-order, finite-difference]
timestamp: 2026-12-15T10:47:02Z
---

# Conservative metric evaluation

The metric terms $J\mathbf a^i$ can be written in several analytically
equivalent forms with different discrete errors. In 3-D the cross-product
form, e.g. $J\xi_x=y_\eta z_\zeta-y_\zeta z_\eta$, differenced with central
schemes does **not** satisfy the discrete metric identities
([free-stream preservation](/properties/free-stream-preservation.md)), even
though the same practice works in 2-D. The remedy common to all sources is
to write the metrics as a curl, so that their discrete divergence cancels.

## The conservative (curl) form

Thomas and Lombard's form ([Thomas & Lombard 1979](/sources/thomas-1979.md))
writes, with the outer and inner operators of the [notation](/notation.md),

$$J\xi_x=\delta^{\mathrm o}_\zeta\!\big(z\,\delta^{\mathrm{in}}_\eta y\big)-\delta^{\mathrm o}_\eta\!\big(z\,\delta^{\mathrm{in}}_\zeta y\big)$$

and cyclically. [Visbal & Gaitonde (2002)](/sources/visbal-2002.md) show
that with sixth-order compact schemes the standard form leaves free-stream
errors that shrink with order but stay unacceptable, while the conservative
form, differenced with the flux scheme, preserves a uniform flow on a
strongly curved 3-D mesh.

## Conditions: the conservative metric method

[Deng et al. (2011)](/sources/deng-2011.md) make the conditions explicit. The
discrete identities hold if (1) the conservative form is used and (2) the
outer operator in each direction equals the flux-derivative operator,
$\delta^{\mathrm o}_i=\delta_i$, so the cross differences commute. This is a
sufficient condition; it holds also at boundary and near-boundary closures,
and different operators in different directions are allowed. The inner
operator does not affect the identities in theory, but $\delta^{\mathrm{in}}_i\ne\delta^{\mathrm o}_i$
gave large errors and even breakdown, so $\delta^{\mathrm{in}}_i=\delta^{\mathrm o}_i$
is recommended. The flux operator must be **linear** (independent of the
solution): the method applies to central schemes, including the weighted
compact nonlinear scheme whose final difference is a linear central
midpoint-to-node formula, but not to upwind or dissipative schemes.

[Abe et al. (2013)](/sources/abe-2013.md) and [Abe et al. (2014)](/sources/abe-2014.md)
state the condition as commutativity of the mixed operators, which holds when
one linear operator is used for every difference in a given direction, the
same on every grid line of that direction; its coefficients may change along
the line, so one-sided boundary closures are allowed. The same reading
extends to the time direction on moving grids
([geometric conservation law](/properties/geometric-conservation-law.md)).
[Sjögreen, Yee & Vinokur (2014)](/sources/sjogreen-2014.md) note that only the
outer operators take part in the cancellation and that the operators may
differ between directions.

## The symmetrical (coordinate-invariant) form

[Deng et al. (2013)](/sources/deng-2013.md) average the two conservative
forms (the symmetrical form, identical to the coordinate-invariant form of
Vinokur and Yee) and pair it with a consistent Jacobian. With second-order
central differences these are exactly the finite-volume face vectors and
cell volume, so the face vectors enclose the cell; the geometric argument
also proves $\delta^{\mathrm{in}}_i=\delta^{\mathrm o}_i=\delta_i$ necessary. On
randomized grids the symmetrical method gives the most accurate and robust
results with high-order weighted compact schemes.

[Abe et al. (2014)](/sources/abe-2014.md) call the Thomas–Lombard form the
*asymmetric* and the Vinokur–Yee form the *symmetric* conservative form, build
both recursively in any dimension, and show for any linear high-order scheme
that only the symmetric forms of the spatial metrics, the Jacobian and the
time metrics have an exact-node-based geometric structure (at second order the
Jacobian is the average of the eight cell volumes around the node). In their
tests on randomized stationary grids (sixth-order compact) and randomly
deforming grids (fourth-order central) the symmetric forms give lower vortex
errors and more robust runs; they conclude that the symmetry matters whenever
the grid has randomized, non-smooth components.

## Element-wise curl forms

For discontinuous spectral elements on curved hexahedra,
[Kopriva (2006)](/sources/kopriva-2006.md) writes the conservative form and
the invariant form as curls of interpolated products,
$J\mathbf a^i=-\nabla_{\boldsymbol\xi}\times\mathcal I_k(\dots)$, and proves:
in 2-D the usual cross-product form satisfies the discrete identities for
isoparametric geometry (mapping degree not above the solution degree $k$)
with Gauss quadrature; in 3-D it does not, except in special cases; the
interpolated curl forms always do (with Gauss quadrature, and for the
second weak form with Gauss–Lobatto).

## Upwind and WENO fluxes

The cancellation needs one linear operator for metrics and fluxes. In
finite-difference WENO the interpolated quantities are fluxes that contain
the metrics, so the metrics alter the nonlinear weights even in a free
stream, and the metrics cannot be split into upwind parts: WENO in
generalized coordinates does not preserve the free stream, while the
weighted compact nonlinear scheme, which interpolates the flow variables and
differences the fluxes centrally, does
([Nonomura, Iizuka & Fujii 2010](/sources/nonomura-2010.md)).
[Zhu & Hu (2019)](/sources/zhu-2019.md) split the Lax–Friedrichs flux into a
central part, treated with the symmetrical method, and a dissipative part
written as differences of the conservative variables between neighbouring
points; making each pair share one half-point Jacobian and metric set makes
the dissipation vanish in a uniform flow, for linear-upwind, WENO and hybrid
schemes.

## Splitting WENO: central part and frozen dissipation

[Nonomura, Terakado, Abe & Fujii (2015)](/sources/nonomura-2015.md) rewrite the
standard fifth-order finite-difference WENO flux as a sixth-order central flux,
differenced with the conservative metrics, minus a numerical dissipation built
from the split upwinding fluxes; in the dissipation the metrics of both points
of every difference are frozen at the half point (the average of the two node
values). The dissipation then vanishes for a uniform flow: the free stream is
preserved on stationary grids, the formal order and the shock capturing are
kept, the technique carries over to high-resolution variants (WENOCU), and a
delta-wing computation that blows up with standard WENO runs through. Freezing
the metrics over each stencil during flux splitting
([Han, Xu & Liu 2022](/sources/han-2022.md), below) and sharing one half-point
metric set in the dissipative differences
([Zhu & Hu 2019](/sources/zhu-2019.md), above) act on the same part of the flux.

## WENO on the solution, and MHD

The obstacle for finite-difference WENO is that it reconstructs fluxes.
In the alternative formulation of Shu and Osher the WENO interpolation acts
on the solution, and the flux difference is a linear central operation to
which the conservative metric technique applies, so the free stream is
preserved on stationary and moving curvilinear grids.
[Jiang, Shu & Zhang (2014)](/sources/jiang-2014.md) build the flux at the half
point from the WENO-interpolated states, a monotone two-point flux with the
metrics interpolated by a fixed linear stencil, and linear corrections in the
second and fourth derivatives of the transformed flux; for a uniform state the
scheme is linear and the free stream is kept to round-off on wavy, randomized,
spherical and moving grids, where standard WENO leaves errors near $10^{-3}$.
Nonomura et al. (2015) state that this alternative-formulation WENO is
analytically a variant of the weighted compact nonlinear scheme.
[Yu, Jiang & Zhang (2020)](/sources/yu-2020.md) carry it to ideal MHD with
unstaggered constrained transport, where the magnetic field is the discrete
curl of a vector potential advanced by a Hamilton–Jacobi equation, Yu et al.
note that a free stream needs a potential that is linear in physical space,
which standard Hamilton–Jacobi WENO on the computational lattice need not
keep; a Lax–Friedrichs-type monotone Hamiltonian with metric terms designed
to cancel keeps linear potentials, and so the free stream, on stationary and
moving grids.

## Curved elements of flux reconstruction

[Cicchino et al. (2022)](/sources/cicchino-2022.md) use Kopriva's
conservative curl form (interpolate the product to the flux nodes, then
take the reference curl) to satisfy the metric identities a priori in
energy-stable flux reconstruction, and recall Abe et al.'s use of separate
interpolation operators for mapping points and flux nodes so that face
normals agree at facet cubature points.

## Upwind schemes without consistent metrics

Three later routes for upwind and WENO fluxes:

- [Han, Xu & Liu (2022)](/sources/han-2022.md) solve the full transformed
  equations — the strong form plus the source term that the metric
  identities would cancel — and require that fluxes and source-term
  derivatives use the same operator; freezing the metrics and the
  Jacobian over each stencil during flux splitting does this for any linear
  upwind or WENO scheme without discretizing the source term, on stationary
  and moving grids. Even analytic metrics leave a nonzero discrete source
  term.
- [Su et al. (2023)](/sources/su-2023.md) rewrite the WENO5 dissipation as a
  combination of sub-stencil reconstructions and prove that it vanishes for
  uniform flow if the metrics take the same value under those sub-stencil
  reconstructions — a sufficient condition from which free-stream
  preserving metrics for WENO5 and WENO7 are built, with the central part of
  the flux raised in order to keep accuracy.
- [Su et al. (2023b)](/sources/su-2023-b.md) subtract a reference cell-face
  state from every cell-centre value of the stencil, so the dissipation is
  reformulated and vanishes for a uniform flow; this lifts the requirement
  that metrics and fluxes share their discretization, so low-order metrics
  can serve poor meshes while the flow is reconstructed at high order.

## Multi-resolution, linear streams and mimetic metrics

- [Ma et al. (2024)](/sources/ma-2024.md) remove the metric errors of the
  WENO-ZQ dissipation and make the prediction and projection operators of
  adaptive multi-resolution respect the metrics, so that refinement on
  curvilinear grids keeps the geometric conservation law.
- [Chen, Liu & Artola-Zúñiga (2025)](/sources/chen-2025.md) build on the
  discrete-equivalence approach with a gradient-based interpolation that
  preserves a **linear** flow exactly, a stronger requirement than a uniform
  one ([free-stream preservation](/properties/free-stream-preservation.md)).
- [Bach et al. (2025)](/sources/bach-2025.md) compute discontinuous
  Galerkin spectral-element metrics with projections that commute with the
  discrete de Rham complex (Lagrange and edge polynomials), writing
  $J\mathbf a^i$ as the curl of a projected field; the discrete divergence then
  vanishes by construction. In 2-D this equals Kopriva's curl form; in 3-D
  it differs, and its rounding errors are more than an order of magnitude
  smaller.

## Hybrid curved meshes

[Keim et al. (2026)](/sources/keim-2026.md) build entropy-stable
discontinuous Galerkin spectral-element schemes on curvilinear meshes of
triangles, quadrilaterals, tetrahedra, prisms, pyramids and hexahedra by
collapsed coordinates; the metric terms are computed in the conservative
curl form on the polytopal reference element, interpolated to the
quadrature nodes and mapped by the collapse, so the discrete identities —
needed for free-stream preservation and entropy stability — hold.

# Citations

- [Thomas & Lombard (1979)](/sources/thomas-1979.md) — conservative metric form.
- [Visbal & Gaitonde (2002)](/sources/visbal-2002.md) — §4.2.
- [Kopriva (2006)](/sources/kopriva-2006.md) — §7, Theorems 3–5, §9.
- [Nonomura, Iizuka & Fujii (2010)](/sources/nonomura-2010.md) — formulations, conclusion.
- [Deng et al. (2011)](/sources/deng-2011.md) — §2–§3, §5.
- [Deng et al. (2013)](/sources/deng-2013.md) — symmetrical conservative form, concluding remarks.
- [Abe et al. (2013)](/sources/abe-2013.md) — §3.
- [Abe et al. (2014)](/sources/abe-2014.md) — §3.3–§3.5, §4, §6.
- [Sjögreen, Yee & Vinokur (2014)](/sources/sjogreen-2014.md) — §2.
- [Jiang, Shu & Zhang (2014)](/sources/jiang-2014.md) — §1, §3, §5.
- [Nonomura, Terakado, Abe & Fujii (2015)](/sources/nonomura-2015.md) — §1, §2.3, §4.
- [Zhu & Hu (2019)](/sources/zhu-2019.md) — §3, §5.
- [Yu, Jiang & Zhang (2020)](/sources/yu-2020.md) — introduction, method, conclusions.
- [Cicchino et al. (2022)](/sources/cicchino-2022.md) — metric-term appendix.
- [Han, Xu & Liu (2022)](/sources/han-2022.md) — §I, §III, §V.
- [Su et al. (2023)](/sources/su-2023.md) — abstract, method.
- [Su et al. (2023b)](/sources/su-2023-b.md) — abstract, method.
- [Ma et al. (2024)](/sources/ma-2024.md) — abstract, §1, §3.
- [Chen, Liu & Artola-Zúñiga (2025)](/sources/chen-2025.md) — abstract, §I.
- [Bach et al. (2025)](/sources/bach-2025.md) — §1–§4.
- [Keim et al. (2026)](/sources/keim-2026.md) — §1, §2.
