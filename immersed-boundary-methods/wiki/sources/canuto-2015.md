---
type: Source
title: "Canuto & Taira (2015) — Two-dimensional compressible viscous flow around a circular cylinder"
description: "Second-order finite-volume DNS of laminar compressible flow past a circular cylinder for Re = 20–100 and free-stream Mach 0–0.5: compressibility lengthens the steady wake and the mean recirculation, raises the drag roughly as a Prandtl–Glauert factor at higher Re, lowers the shedding frequency and the linear growth rate, with all values tabulated."
resource: "doi:10.1017/jfm.2015.635"
source_kind: paper
authors: [Canuto D., Taira K.]
year: 2015
venue: "J. Fluid Mech. 785:349–371"
local_file: "/home/stefano/papers/mosaic/immersed-boundary/2015_Crossref_Journal_of_Fluid_Mechanics_Canuto_Two-dimensional_compressible_viscous_flow_around_a_circular_.pdf"
tags: [benchmark, compressible, validation, vortex-shedding]
timestamp: 2026-12-16T00:00:00Z
---

# Summary

Direct numerical simulation of two-dimensional, shock-free, laminar flow of a
perfect gas ($\gamma = 1.4$) past a circular cylinder, for $20 \le Re \le 100$
and $0 \le M \le 0.5$, with a no-slip adiabatic wall. The question is the
effect of compressibility below and above the critical Reynolds number of
two-dimensional shedding ($Re_c \approx 47$ at $M = 0$). Increasing $M$
lengthens the steady wake and the time-averaged recirculation, delays
separation slightly and raises $C_D$; it lowers the Strouhal number and the
linear growth rate of the primary instability. The closer $Re$ is to $Re_c$,
the stronger the effect. The paper is not about immersed boundaries. It
enters this bundle as a body-fitted reference for compressible cylinder
validations ([flow past a circular cylinder](/benchmarks/flow-past-circular-cylinder.md)).

**Version read:** the version of record (Cambridge University Press), 23
pages, by text extraction; the appendix tables by layout extraction.

# Key claims

1. **Solver and set-up** (§2.2). CharLES (Cascade Technologies):
   second-order finite volumes, third-order Runge–Kutta, CFL
   $a_\infty \Delta t/\Delta x_{\min} \le 1$. The domain is
   $[-20, 40]\times[-20, 20]$ diameters, with a uniform inlet, a sponge
   outlet, symmetry conditions on the top and bottom, and a no-slip
   adiabatic cylinder.
2. **Grid and domain checks** (Tables 1–2, $Re = 100$).
   * Grid: $9.2\times10^4$ points against $1.9\times10^6$ changes $C_D$ by
     0.073 % ($M = 0.25$).
   * Domain: $[-20, 60]\times[-40, 40]$ changes $C_D$ by 0.521 % ($M = 0.05$).
   * The authors judge the baseline sufficient.
3. **Validation at $Re = 40$, $M = 0$** (Table 3). $L_w/D = 2.24$,
   $\theta_{\mathrm{sep}} = 53.7°$ from the rear stagnation point, and
   $C_D = 1.54$. The comparison values are Coutanceau & Bouard (2.13, 53.8°),
   Linnick & Fasel (2.28, 53.6°, 1.52), Taira & Colonius (2.30, 53.7°, 1.54)
   and Tritton (1.59). The separation angle is printed as 53.7° here and as
   53.8° for the same case in Table 4.
4. **Steady wake versus $M$** (Table 4, Fig. 4). At $Re = 40$ (wake columns
   are lengths over $D$; the angle is from the rear):

   | $M$ | $C_D$ | $a/D$ | $b/D$ | $L_w/D$ | $\theta_{\mathrm{sep}}$ (rear, deg) |
   |---|---|---|---|---|---|
   | 0 | 1.54 | 0.715 | 0.594 | 2.24 | 53.8 |
   | 0.1 | 1.54 | 0.718 | 0.594 | 2.25 | 53.7 |
   | 0.2 | 1.56 | 0.724 | 0.596 | 2.28 | 53.7 |
   | 0.3 | 1.58 | 0.736 | 0.602 | 2.34 | 53.7 |
   | 0.4 | 1.62 | 0.752 | 0.609 | 2.43 | 53.5 |
   | 0.5 | 1.68 | 0.769 | 0.614 | 2.53 | 53.3 |

   At $Re = 20$, $C_D$ goes from 2.07 to 2.23 and $L_w/D$ from 0.921 to 0.963
   over the same range of $M$. Relative to $M = 0$, the wake lengths vary
   "more than twice as much" at $Re = 40$ as at $Re = 20$ (§3.1).
5. **Drag** (§3.1, eq. 3.1, Fig. 5). $C_D$ grows quadratically with $M$ in
   both regimes. A Prandtl–Glauert-type factor,
   $C_D = C_{D,M=0}/\sqrt{1 - M^2}$, approximates it better as $Re$ grows,
   although the transformation is built for slender bodies in inviscid flow.
6. **Surface pressure** (Fig. 6). As $M$ increases, $C_p$ on the front half
   rises; at $M = 0$ it agrees with Fornberg's incompressible solution.
7. **Unsteady wake** (Table 5, Figs. 7–8, $Re = 50$–100). The time-averaged
   recirculation grows, and the Strouhal number falls monotonically with
   $M$, less so at higher $Re$. Example: $Re = 100$, $St$ from 0.167 to
   0.161 and $C_D$ from 1.34 to 1.54.
8. **Linear stability** (§3.2, Table 6). About compressible steady states
   (obtained by selective frequency damping), the growth rate is linear in
   $Re$ at each $M$, with fit parameters depending on $M^2$, and decreases
   with $M$ (compressibility stabilizes). $Re_c \approx 47$ at $M = 0$ is
   "slightly sensitive" to $M$.

# Use as a reference

* The paper's absolute $C_D$ at $Re = 40$, $M = 0$ (1.54) is 3 % above the
  spectral reference of [Gautier et al. (2013)](/sources/gautier-2013.md)
  (1.49), and it is given to two decimals. Its walls are 20 diameters away,
  under symmetry conditions, and its scheme is second order. Its
  $L_w/D = 2.24$ matches Gautier's.
* What it measures well is the change with $M$ under a fixed set-up. At
  $Re = 40$, $M = 0.1$ moves $C_D$ by less than its printed resolution
  (0.01) and $L_w/D$ by $+0.01$. *Compiler's evaluation:* the
  Prandtl–Glauert factor would give $+0.5\,\%$ at $M = 0.1$, an upper bound
  in view of claim 5 (the factor fits higher $Re$ better).

# Notation map

| Canuto & Taira (2015) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $M_\infty$, $Re$, $St$ | $M$, $Re$, $St$ | $Re = \rho_\infty u_\infty d/\mu_\infty$ |
| $C_d$, $C_l$, $C_p$ | $C_D$, $C_L$, $C_p$ | sectional |
| $l_r$, $l_a$, $l_b$ | $L_w$, (page-local) $a$, $b$ | closed-wake length; recirculation-centre coordinates |
| $\theta_s$ | $\theta_{\mathrm{sep}}$ | measured from the rear stagnation point here (180° minus the registry's front-measured angle) |
| $d$ | $D$ | diameter |
| $\sigma_r$, $\sigma_i$ | (page-local) | linear growth rate and frequency |

# Pages created or updated

* Created this page.
* Updated [flow past a circular cylinder](/benchmarks/flow-past-circular-cylinder.md)
  (compressible cylinders: the tabulated shift with $M$).
* [Sources index](/sources/index.md), [log](/log.md), root [index](/index.md),
  bibliography (54 references, transcribed from the printed list).

# Citations

1. Canuto, D.; Taira, K. (2015). Two-dimensional compressible viscous flow
   around a circular cylinder. J. Fluid Mech. 785:349–371.
   doi:10.1017/jfm.2015.635.
