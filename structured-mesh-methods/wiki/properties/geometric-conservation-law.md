---
type: Property
title: "Geometric conservation law"
description: "On moving grids the volume element must change exactly as the swept volume of its moving faces: the differential law ∂J/∂t + Σ∂(Jξ^i_t)/∂ξ^i = 0 solved with the same discrete operators as the flow equations, or satisfied identically by conservative time metrics and Jacobian, makes the Jacobian consistent with the scheme's effective volume and keeps a uniform flow uniform."
status: established
aliases: [GCL, volume conservation law, discrete geometric conservation law]
tags: [gcl, moving-mesh, conservation, metric-identities]
timestamp: 2026-12-15T10:47:33Z
---

# Geometric conservation law

## Statement

[Thomas & Lombard (1979)](/sources/thomas-1979.md) observe that a
finite-volume scheme on moving cells implicitly solves an integral law for
cell volume, $\frac{d}{dt}\int_V dV=\oint_{\partial V}\dot{\mathbf x}\cdot d\mathbf S$,
which they call the **geometric conservation law**. In curvilinear
coordinates the Jacobian $J$ multiplies the solution inside the time
derivative, $\partial_t(J\mathbf q)|_{\boldsymbol\xi}$, and its differential
counterpart is

$$\partial_t J\big|_{\boldsymbol\xi}+\sum_i\frac{\partial(J\xi^i_t)}{\partial\xi^i}=0,\qquad \xi^i_t=-\dot{\mathbf x}\cdot\mathbf a^i$$

([notation](/notation.md)).

## Why it matters discretely

The $J$ used to recover $\mathbf q$ from $J\mathbf q$ must equal the
effective volume element that the difference scheme implies; computing it by
arbitrary geometric formulas on a time-varying grid introduces errors, a
point Thomas and Lombard say "apparently has not been recognized previously".
Their remedy is to integrate the differential law **with the same difference
scheme** as the flow equations; at interior points the result coincides with
the finite-volume method (with central differences) without any geometric
construction of volumes and face areas.

The test is uniform flow. A spatially uniform state must stay uniform
($\Delta\mathbf q=0$). On a fixed grid this requires the discrete
[metric identities](/properties/free-stream-preservation.md); on a moving grid
it requires in addition that the discrete geometric conservation law hold.
Thomas and Lombard apply it to implicit (Beam–Warming) unsteady
Navier–Stokes solutions on moving grids and to explicit MacCormack marching of
steady supersonic flow; Thompson, Warsi and Mastin (1982, Section P) list
the conservation-law forms of the time-dependent equations that make the
time variation of $J$ explicit.

## Time metrics at high order

[Visbal & Gaitonde (2002)](/sources/visbal-2002.md) split the time derivative
as $\partial_t(J\mathbf q)=J\,\partial_t\mathbf q+\mathbf q\,\partial_tJ$ (not strictly
conservative in time, so not meant for fast strong shocks) and take
$\partial_tJ$ not from the grid coordinates but from the law itself,
$\partial_tJ=-\sum_i\delta_i(J\xi^i_t)$, with
$\xi^i_t=-\dot{\mathbf x}\cdot\mathbf a^i$ and the conservatively evaluated
spatial metrics. The free-stream residual then regroups into the four
discrete identities, which all vanish, whatever way the grid velocities are
obtained, analytically or numerically; an analytic $\partial_tJ$ brings back
errors like those of analytic spatial metrics. With sixth-order compact
schemes and filters this keeps a uniform flow uniform on rapidly deforming
meshes (pitching airfoil, fluttering panel). [Deng et al. (2011)](/sources/deng-2011.md)
call this part the volume conservation law and the spatial part the surface
conservation law ([free-stream preservation](/properties/free-stream-preservation.md)).

## Conservative time metrics and Jacobian

Instead of integrating the law, the time metrics and the Jacobian can be
written so that their differences satisfy it identically, as the conservative
form does for the spatial metrics
([conservative metric evaluation](/methods/conservative-metric-evaluation.md)).
[Abe et al. (2013)](/sources/abe-2013.md) extend Thomas and Lombard's
(asymmetric) form to $J$ and $J\xi^i_t$: each is a sum of cross differences of
coordinate products, the terms shared pairwise, and the discrete law cancels
when the mixed operators commute, $\delta_t\delta_i=\delta_i\delta_t$, which
holds when one linear operator serves every difference in a given direction,
time included. This lets the equations keep their **conservative** form
$\partial_t(J\mathbf q)$. The split form above preserves a uniform flow but not
the sum of the conserved quantities over a deforming domain (integrated mass
error $6.4\times10^{-6}$ against $6\times10^{-17}$ with the conservative form,
randomly deforming periodic cube, fourth-order central scheme).
[Abe et al. (2014)](/sources/abe-2014.md) add the symmetric conservative form
of the time metrics: it alone has a node-based geometric (swept-volume)
structure, and on randomly deforming grids it gives lower errors and more
robust runs than the asymmetric form. [Sjögreen, Yee & Vinokur (2014)](/sources/sjogreen-2014.md)
write the coordinate-invariant Jacobian and time metrics as derivatives of
triple products of the position vector, e.g.
$J=\tfrac13\sum_i\partial_{\xi^i}\big(\mathbf x\cdot(\mathbf a_j\times\mathbf a_k)\big)$
($i,j,k$ cyclic), which satisfies the discrete law with commuting operators and
needs half the terms of the symmetric construction of Abe et al. (ICCFD7,
2012).

## Time integration

The commutativity involves the time operator. For a grid given as a function
of time, Sjögreen et al. (2014) allow the time differences of the metrics to be
taken between other time levels than the undifferentiated factors; with that
freedom every linear multistep method whose order of accuracy does not
exceed its number of steps carries time metrics of that order which satisfy
the volume law exactly. Runge–Kutta
methods are not linear difference operators; Sjögreen et al. construct two-
and three-stage methods in conservative form, with stage Jacobians, that keep
constants exactly, and prove second order for the two-stage one.

## Runge–Kutta time stepping

[Liao & Jin (2025)](/sources/liao-2025.md) satisfy the discrete law for
explicit and implicit Runge–Kutta methods in a high-order cell-centred
finite-difference method: the time-difference combination that each method
applies to the cell-centred solution is extracted and applied to the face
time metrics, the grid is moved by integrating the grid velocities with the
same Runge–Kutta scheme, and a conservative spatial difference removes the
volume-conservation error to machine precision. Both of the time-metric
forms they compare preserve the free stream with high-order time accuracy.

## Contradictions

**Does a standard Runge–Kutta step keep the discrete law with conservative
time metrics?** Open (chunk 7, 2026-12-15).
[Abe et al. (2013)](/sources/abe-2013.md) state that the asymmetric
conservative time metrics and Jacobian satisfy the discrete law for any linear
finite-difference operator used uniquely per direction, the time derivative
included, and run their tests with a two-stage Runge–Kutta method, the free
stream kept to $10^{-15}$. [Sjögreen, Yee & Vinokur (2014)](/sources/sjogreen-2014.md)
reply that Runge–Kutta methods are not explicitly linear, that Abe et al. did
not prove their method satisfies the commutative property, and that it is
uncertain whether it keeps second order on the time metrics; they construct
methods that do. [Liao & Jin (2025)](/sources/liao-2025.md) treat each
Runge–Kutta method by extracting its time-difference combination, a
construction of the kind Sjögreen et al. call for. No ingested source measures
the order of Abe et al.'s scheme.

# Citations

- [Thomas & Lombard (1979)](/sources/thomas-1979.md) — GCL, modified finite-volume method, applications.
- [Thompson, Warsi & Mastin (1982)](/sources/thompson-1982.md) — Section P.
- [Visbal & Gaitonde (2002)](/sources/visbal-2002.md) — §4.3.
- [Deng et al. (2011)](/sources/deng-2011.md) — §1.
- [Abe et al. (2013)](/sources/abe-2013.md) — §1, §3, §4.
- [Abe et al. (2014)](/sources/abe-2014.md) — §2, §3, §6.
- [Sjögreen, Yee & Vinokur (2014)](/sources/sjogreen-2014.md) — §1–§3, Theorem 1, Appendix A.
- [Liao & Jin (2025)](/sources/liao-2025.md) — abstract, §1–§2.
