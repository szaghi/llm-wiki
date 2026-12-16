---
type: Source
title: "Gautier, Biau & Lamballais (2013) — A reference solution of the flow over a circular cylinder at Re = 40"
description: "A pseudo-spectral (Fourier–Chebyshev) solution of the steady incompressible flow past a circular cylinder at Re = 40, with far-field conditions built from the Schlichting wake and the 1/r and 1/r² decay of the mass and circulation corrections, made available everywhere by spectral interpolation as a reference for code verification; used to measure the errors of a body-fitted MAC code and of a direct-forcing immersed boundary."
resource: "doi:10.1016/j.compfluid.2012.12.017"
source_kind: paper
authors: [Gautier R., Biau D., Lamballais E.]
year: 2013
venue: "Comput. Fluids 75:103–111"
local_file: "/home/stefano/papers/mosaic/immersed-boundary/2013_Crossref_Computers_amp_Fluids_Gautier_A_reference_solution_of_the_flow_over_a_circular_cylinder_at.pdf"
tags: [benchmark, validation, incompressible, direct-forcing, convergence]
timestamp: 2026-12-16T00:00:00Z
---

# Summary

The steady flow past a circular cylinder at $Re=40$ is a standard test of
[immersed boundary methods](/definitions/immersed-boundary-method.md). Its
published global quantities scatter: across 17 studies,
$2.13 < L_w/D < 2.35$ and $1.48 < C_D < 1.62$, a relative spread of about
10 %. The authors attribute it mainly to how the unbounded domain is
reproduced (§1). They compute a reference solution with a pseudo-spectral
code in polar coordinates and far-field conditions designed for an unbounded
domain, and give it as a script that evaluates it at any point to spectral
accuracy. They then use it as an exact solution to measure the convergence
and the error maps of a second-order body-fitted code and of a direct-forcing
immersed boundary on a Cartesian grid.

**Version read:** the version of record (Elsevier), 9 pages, by text
extraction; figures from their captions and the text.

# Key claims

1. **Scatter** (§1, Table 2). 17 reference results give
   $1.48 \le C_D \le 1.62$ and $2.13 \le L_w/D \le 2.35$, about 10 %, which
   "forbids any accurate validation simply based on these values".
2. **Method** (§2). Incompressible Navier–Stokes, Fourier in $\theta$ with
   $N_\theta$ modes (3/2 de-aliasing), Chebyshev collocation in $r$ with
   $N_r$ nodes on $[1/2, r_\infty]$ (lengths in diameters), second-order
   time marching (implicit viscous terms, Chorin–Temam projection), pressure
   on polynomials two degrees lower than the velocity. Far field: the
   Schlichting self-similar plane-wake solution plus the correction of Hasan
   et al., with $1/r$ and $1/r^2$ decay of the radial and azimuthal
   components from mass and circulation conservation, extrapolated from the
   last interior node.
3. **Convergence of the run** (§2). The divergence is below $10^{-14}$; the
   change between time steps is below $10^{-12}$ at the steady state; the
   symmetry of the expansion holds to $10^{-15}$.
4. **Grid and domain** (Table 1):

   | | $N_r \times N_\theta$ | $r_\infty = 30$ | $r_\infty = 40$ | $r_\infty = 50$ |
   |---|---|---|---|---|
   | $C_D$ | $100\times512$ | 1.4903 | 1.5153 | 1.5024 |
   | $C_D$ | $200\times1024$ | 1.4906 | 1.4931 | 1.4943 |
   | $L_w/D$ | $200\times1024$ | 2.2346 | 2.2360 | 2.2369 |
   | $\theta_{\mathrm{sep}}$ (deg) | $200\times1024$ | 126.4059 | 126.3945 | 126.3888 |

   The reference is $N_r = 200$, $N_\theta = 1024$, $r_\infty = 40$. Its
   $C_D$ agrees with Posdziech and Grundmann's 1.4942, computed with a domain
   of up to 4000 diameters.
5. **Reference values** (Table 2): $C_D = 1.49$, $\theta_{\mathrm{sep}} = 126.4°$,
   $L_w/D = 2.24$, recirculation centre at $(0.71, 0.59)\,D$.
6. **What limits the integral quantities** (§2). The spectra reach machine
   precision, but "numerical convergence … does not necessarily correspond
   to the convergence toward the exact solution": the outer boundary cannot
   mimic an infinite domain, and with the extrapolated conditions the mesh
   and domain effects are coupled (the boundary values depend on $C_D$).
   Table 1's integral quantities still depend on resolution and domain size
   in the third or fourth digit.
7. **Accuracy as a Dirichlet reference** (§3, Fig. 3). Recomputed on
   $r_\infty = 10$ with the reference imposed on the outer boundary, the
   velocity converges spectrally to $2.75\times10^{-12}$ ($N_r = 90$); the
   pressure saturates at $2.47\times10^{-8}$ ($N_r = 70$), for lack of a
   pressure boundary condition. The reference is accurate to about 11 digits
   in velocity and 7 in pressure, as a solution on that bounded domain.
8. **Body-fitted second-order code** (§4, Figs. 4–5). A MAC code on polar
   grids from $91\times360$ to $721\times2880$, $0.5D \le r \le 10.5D$, with
   the reference as the outer Dirichlet condition, converges at second order
   in velocity and pressure. Its largest errors sit just upstream of the two
   separation points.
9. **Direct-forcing immersed boundary** (§5, Figs. 6–7). A MAC code on
   Cartesian $181^2$ to $1441^2$ grids over $20D\times20D$, with
   [direct forcing](/methods/direct-forcing.md) after Fadlun et al., converges
   at about first order without interpolation and close to second order for
   the velocity with second-order interpolation. The pressure converges
   worse, which the authors attribute to the forcing leaving the pressure
   without a boundary condition. With interpolation the error concentrates
   next to the immersed surface. At equal degrees of freedom both codes
   reach a velocity error of order $10^{-4}$, the immersed boundary at about
   a tenth of the body-fitted cost (no azimuthal time-step limit); its
   pressure is less accurate.
10. **Use** (§6, Appendix A). The solution is distributed as data plus an
    Octave/Matlab script (`interpol.m`) returning $u$, $v$, $p$ and the
    vorticity at any $(x, y)$ inside $r_\infty = 40$. The recommended use is
    as the boundary condition of a smaller domain, which decouples the
    domain error from the discretization error.

# Use as a reference

* For a code verification at $Re = 40$, the converged incompressible values
  are $C_D \approx 1.493$–$1.494$, $L_w/D \approx 2.236$,
  $\theta_{\mathrm{sep}} \approx 126.39°$. The domain effect is about
  $10^{-3}$ in $C_D$ between $r_\infty = 40$ and 50, and the 4000-diameter
  value is 1.4942.
* *Compiler's note:* Table 2 lists values up to 1.62 for $C_D$, among
  them 1.54 for [Taira & Colonius (2007)](/sources/taira-2007.md). The
  spread is wider than the domain effect measured here, so a code compared
  with the reference should use its recommended Dirichlet set-up, or a
  domain of at least $r_\infty \approx 40$.

# Notation map

| Gautier et al. (2013) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $C_D$, $L_w$, $h_s$ (printed $\theta_s$) | $C_D$, $L_w$, $\theta_{\mathrm{sep}}$ | separation angle from the front stagnation point |
| $r_\infty$ (printed $r_1$ in the extraction) | $r_\infty$ | outer radius in diameters |
| $N_r$, $N_\theta$ | (page-local) | Chebyshev nodes, Fourier modes |
| $Re = UD/\nu$ | $Re$ | |
| $a$, $b$ | (page-local) | recirculation-centre coordinates |

# Pages created or updated

* Created this page.
* Updated [flow past a circular cylinder](/benchmarks/flow-past-circular-cylinder.md)
  (reference values, the scatter, the domain effect).
* [Notation registry](/notation.md): $C_p$, $L_w$, $\theta_{\mathrm{sep}}$, $r_\infty$.
* Root [index](/index.md), [sources index](/sources/index.md), [log](/log.md),
  bibliography (30 references, transcribed from the printed list).

# Citations

1. Gautier, R.; Biau, D.; Lamballais, E. (2013). A reference solution of the
   flow over a circular cylinder at Re = 40. Comput. Fluids 75:103–111.
   doi:10.1016/j.compfluid.2012.12.017.
