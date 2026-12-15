---
type: Method
title: "Quadrature on implicitly defined domains"
description: "High-order quadrature for volume and surface integrals over the part of a grid cell cut out by a level set, by recasting the geometry as the graph of an implicitly defined height function and recursing on dimension with one-dimensional root finding and Gaussian or tanh-sinh quadrature: positive weights, nodes inside the domain, order about twice the one-dimensional node count, multi-component and singular geometry for polynomial level sets."
status: established
aliases: [implicit-domain quadrature, dimension-reduction quadrature, height-function quadrature, cut-cell quadrature]
tags: [quadrature, level-set, cut-cell, high-order, unfitted-fem]
timestamp: 2026-12-15T10:54:23Z
---

# Quadrature on implicitly defined domains

Cut-cell, [CutFEM](/methods/cutfem.md) and embedded-boundary discontinuous
Galerkin methods need integrals over the part of a grid cell inside the
fluid and over the piece of boundary it contains, with the geometry given by
a level set $\phi$ ([notation](/notation.md)):
$\int_{U\cap\{\phi<0\}}f\,d\mathbf x$ and $\int_{U\cap\Gamma}g\,dS$ for a
hyperrectangle $U$. [Saye (2015)](/sources/saye-2015.md) reviews the usual
routes: a piecewise-linear reconstruction (marching cubes or tetrahedra)
with standard rules is second order unless subdivided; curved mappings of a
reference shape need smooth Jacobians that depend delicately on the
interface topology inside the cell; discrete delta and Heaviside functions on
the grid rely on cancellation of errors over regularly spaced points, and a
common regularized delta can even give $O(1)$ errors as $h\to0$.

## Dimension reduction through a height function

Saye (2015) picks a coordinate direction along which $\Gamma\cap U$ is the
graph of an implicitly defined height function (the derivative of $\phi$
along it keeps one sign and the slope stays bounded). The volume integral
becomes an integral over the face of $U$ normal to that direction, of
one-dimensional integrals along vertical lines between the roots of $\phi$;
the surface integral becomes an integral over the same face of $g$ times the
surface Jacobian at the root. Applied recursively, only one-dimensional root
finding (bisection with Newton) and one-dimensional Gaussian quadrature are
needed; bounds of $\phi$ and its derivatives on a box (from automatic
differentiation) decide the direction and prune boxes the interface misses.
When no direction qualifies, the box is subdivided along its largest extent.
The resulting rules have strictly positive weights and nodes strictly inside
the domain, so the integrand need not be extended outside it; with $n_q$
nodes per direction they use $O(n_q^d)$ volume and $O(n_q^{d-1})$ surface
points and converge at order about $2n_q$ for smooth problems (up to
twentieth order observed). $\phi$ need not be continuous between cells, as
in a discontinuous Galerkin level-set method.

## Polynomial level sets: multi-component cells and singularities

[Saye (2022)](/sources/saye-2022.md) restricts the level sets to
multivariate polynomials (Bernstein form) and lets the height function be
multi-valued. Resultants and pseudo-discriminants of the polynomials locate
the points where the branches cross or fold, and the base integral is split
there, so the pieces align exactly with the geometry instead of being found
by heuristic subdivision. Each connected component of $U$ minus the
interface, and of the interface, gets its own rule. Gauss–Legendre or
tanh-sinh rules (the latter for endpoint singularities at branching points)
give order about $2n_q$ under $h$-refinement (up to twenty-second order) and
roughly exponential convergence under $n_q$-refinement. Tunnels, junctions
of several level sets, cusps and self-intersections are handled; the
algorithm extends to simplices and to Boolean combinations of domains. Flux-form
surface integrals, $\int_\Gamma f\,\mathbf n\,dS$, come out more accurate than
non-flux ones because the normal cancels the curved surface Jacobian.

## Use in an embedded-boundary method

Saye (2015) uses the 2015 algorithm in an embedded-boundary discontinuous
Galerkin method on a Cartesian grid: cut cells with less than 20 % of their
volume in the domain are merged with a face neighbour
([cell merging](/methods/cell-merging.md)), and the interior-penalty
discretization of a Neumann Poisson problem on a torus converges at about
order $k+1$ for tensor-product degree $k=1,\dots,4$, the one-dimensional node
count chosen larger than $k$ because of the curved-boundary Jacobians.

# Citations

- [Saye (2015)](/sources/saye-2015.md) — §1–§3, §5, §6.
- [Saye (2022)](/sources/saye-2022.md) — §1–§3, §5.
