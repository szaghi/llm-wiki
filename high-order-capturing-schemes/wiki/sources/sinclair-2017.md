---
type: Source
title: "Sinclair & Cui (2017) — A theoretical approximation of the shock standoff distance for supersonic flows around a circular cylinder"
description: "A closed-form stand-off distance for a circular cylinder from the modified Newtonian surface sonic point and a linear Mach-number profile on the stagnation line, whose free factor is set by matching two reduction-rate parameters; checked against second-order Roe finite-volume Euler runs and the experiments of Alperin and Kim for Mach 1.35 to 6, in a figure only."
resource: "doi:10.1063/1.4975983"
source_kind: paper
authors: [Sinclair J., Cui X.]
year: 2017
venue: "Phys. Fluids 29:026102"
local_file: "/home/stefano/papers/mosaic/high-order-capturing-schemes/2017-PhysFluids-Sinclair-10106314975983.pdf"
tags: [benchmark, euler, boundary-treatment, steady, shock-standoff]
timestamp: 2026-12-16T00:00:00Z
---

# Summary

The paper proposes an algebraic formula for the bow-shock stand-off
distance $\delta_{\mathrm{so}}$ of a perfect gas ($\gamma = 1.4$) past a
circular cylinder at supersonic speed. Lees' modified Newtonian law,
$C_p/C_{p,\max} = \sin^2\theta$, together with the normal-shock and
isentropic relations, fixes the surface sonic point. The stand-off is
then tied to the size of the subsonic region between the shock and the
body through an assumed linear Mach-number profile on the stagnation
streamline. The result is eq. 32. The authors judge it against their own
inviscid Euler computations and against the experiments of Alperin (1950)
and Kim (1956) for $\mathrm{Ma}_\infty$ = 1.35 to 6, in Fig. 7 only: no
table gives the computed or measured stand-offs.

For this bundle the paper is the only quantitative stand-off source for
the [supersonic cylinder](/benchmarks/supersonic-cylinder-flow.md)
benchmark, with a caveat: eq. 32 is a fitted closure, not a converged
solution of the Euler equations (claims 4 and 8 below).

**Version read:** the published PDF (AIP), 13 pages plus the AIP cover page,
read in full by text extraction; the figures are read from their captions
and the text.

# Key claims

1. **Surface pressure** (§III A, eqs. 10–19). Lees' modified Newtonian law,
   the normal-shock pressure jump, isentropic flow behind the shock on the
   stagnation line, and $\mathrm{Ma} = 0$ (stagnation) or $\mathrm{Ma} = 1$
   (sonic point) give closed forms for $C_{p,\max}$ (eq. 17) and
   $C_{p,\mathrm s}$ (eq. 19). For $\gamma = 1.4$: at $\mathrm{Ma}_\infty = 1$,
   $C_{p,\mathrm s} = 0$ and $C_{p,\max} = 1.2756$; as
   $\mathrm{Ma}_\infty \to \infty$, $0.9717$ and $1.8394$.
2. **Surface sonic point** (§III B, eq. 20):
   $\beta_{\mathrm s} = \pi/2 - \sin^{-1}\sqrt{C_{p,\mathrm s}/C_{p,\max}}$, from
   $90°$ at $\mathrm{Ma}_\infty = 1$ to $43.3787°$ as
   $\mathrm{Ma}_\infty \to \infty$ (with $\mathrm{Ma}_2 = 0.3780$ and a
   density ratio of $1/6$).
3. **Sonic stream tube and subsonic-region parameter** (§III C 1,
   eqs. 23–27). Isentropic continuity makes the cross-section of a sonic
   stream tube independent of $\mathrm{Ma}_\infty$; a subsonic-region
   parameter and its reduction rate
   $b_{y\mathrm s} = \beta_{\mathrm s}^2/(\theta_{\mathrm s}^2\cos\beta_{\mathrm s})$
   follow, after choosing the stream-tube area as the square of the arc
   length to the sonic point "since … this choice is shown to offer a
   better result" than the alternatives tried.
4. **The closure** (§III C 2–3, eqs. 28–31). A linear Mach-number profile
   on the stagnation line gives $\delta_{\mathrm{so}} = \mathrm{Ma}_2/\tan\alpha$,
   with $\alpha$ the slope angle of the profile. The authors then "tune"
   the reduction rate $\cot\alpha$ by setting it equal to $b_{y\mathrm s}$
   (eq. 30), "in its simplest form", on the grounds that both vary from
   infinitely large to small with $\mathrm{Ma}_\infty$. This step is a
   modelling choice, not a derivation.
5. **The formula** (eq. 32), $\delta_{\mathrm{so}}$ over the radius
   $R_{\mathrm b}$:
   $$\frac{\delta_{\mathrm{so}}}{R_{\mathrm b}} = \frac{\beta_{\mathrm s}^2}{\theta_{\mathrm s}^2\cos\beta_{\mathrm s}}\sqrt{\frac{2 + (\gamma - 1)\mathrm{Ma}_\infty^2}{2\gamma\mathrm{Ma}_\infty^2 - \gamma + 1}}.$$
   It is infinite as $\mathrm{Ma}_\infty \to 1$ and tends to
   $\delta_{\mathrm{so}}/D = 0.2251$ as $\mathrm{Ma}_\infty \to \infty$
   (Table I). *Compiler's evaluation* of eqs. 17, 19, 20 and 32, not printed
   in the paper: $\beta_{\mathrm s} = 45.82°$ and
   $\delta_{\mathrm{so}}/R_{\mathrm b} = 0.734$ ($\delta_{\mathrm{so}}/D = 0.367$)
   at $\mathrm{Ma}_\infty = 3$, $0.648$ at $3.5$; the $\mathrm{Ma}_\infty \to \infty$
   limit reproduces Table I's 0.2251.
6. **Alternatives** (eqs. 33–37, Table I). A linear density profile instead
   (eq. 33) gives a markedly smaller stand-off in Fig. 7. Lobb's density-ratio
   law for spheres, $\delta_{\mathrm{so}}/D = 0.41\,\rho_\infty/\rho_2$ (eq. 22),
   becomes $0.5956\,\rho_\infty/\rho_2$ for the cylinder (eq. 35). Hida's
   incompressible rotational theory (eqs. 36–37) tends to $\delta_{\mathrm{so}}/D = 0.1241$
   and breaks down as $\mathrm{Ma}_\infty \to 1$.
7. **Agreement** (§IV A, Fig. 7). Eq. 32 shows "an excellent agreement" with
   the experiments of Alperin (filled diamonds) and Kim (filled circles) and
   with the authors' computations (hollow squares) for $\mathrm{Ma}_\infty$ =
   1.35 to 6, in particular up to about 3, "since most of the available
   theoretical methods have so far failed". The agreement is shown in the
   figure only; no deviations are quantified.
8. **The computations** (§II, Appendix A). Two-dimensional inviscid Euler
   equations, a cell-centred finite-volume method on unstructured
   quadrilaterals, Roe's flux-difference splitting with a least-squares cell
   gradient (second order), a pressure far field with Riemann invariants,
   $p_\infty = 101\,350$ Pa, $T_\infty = 300$ K, and a slip wall. The mesh is
   adapted on the density gradient (the error indicator of "Daunenhofer and
   Baron", as printed), "until no additional iterations were required to
   converge the solution between each relative grid".
   Neither the cell sizes nor the resulting stand-offs are reported, and no
   convergence order or uncertainty is stated.
9. **Wake** (§II B, Figs. 10–11). The recirculation zones behind the cylinder
   become steady for every Mach number from 1.35 to 6 in their runs. The
   authors note that Salas reported them unsteady even at low supersonic
   speeds.
10. **Stagnation-line profiles** (§IV B, Fig. 8). On the stagnation line the
    computed density and Mach number are closer to linear-density profiles
    at $\mathrm{Ma}_\infty$ = 1.35 and 2, and to linear Mach-number profiles
    at 5.
11. **Granular flow** (§IV C, Fig. 9). Applied by analogy to free-surface
    granular flow around a cylinder (Froude number in place of the Mach
    number), the formulas agree for low Froude numbers and depart for high
    ones.

# Use as a reference

* Eq. 32 is a semi-empirical closure (claims 3–4: the stream-tube area and
  the identification of eq. 30 are chosen because they fit). It carries no
  stated accuracy. At $\mathrm{Ma}_\infty = 3$ it gives
  $\delta_{\mathrm{so}}/R_{\mathrm b} = 0.734$, against $0.6485$ from Billig's
  correlation (0.386 exp(4.67/Ma²), not a source of this bundle). The two
  closed forms differ by 13 % at this Mach number.
* The paper's Euler stand-offs, the closest to a numerical reference, are
  only plotted.

# Notation map

| Sinclair & Cui (2017) | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $\delta$ | $\delta_{\mathrm{so}}$ | stand-off; over $R$ in eqs. 31–33 ($R = 1$), over $D$ in Fig. 7, Table I, eqs. 22, 35 |
| $M_\infty$, $M_2$, $M$ | $\mathrm{Ma}_\infty$, $\mathrm{Ma}_2$, $\mathrm{Ma}$ | |
| $C_p$, $C_{p,\max}$, $C_{ps}$ | $C_p$, $C_{p,\max}$, $C_{p,\mathrm s}$ | |
| $\theta_s$, $\beta_s$ | $\theta_{\mathrm s}$, $\beta_{\mathrm s}$ | $\theta$ alone is the local surface inclination, eq. 10 |
| $R$, $D$ | $R_{\mathrm b}$, $D$ | |
| $b$, $b_{ys}$, $\delta_{M_2}$, $A_3$, $L_s$, $L$ | (page-local) | subsonic-region parameter, its reduction rate, the stand-off reduction rate, sonic stream-tube area, sonic arc length, Lobb-type coefficient |
| $p_{02}$, $T_{02}$ | (page-local) | stagnation pressure and temperature behind the shock |

# Pages created or updated

* Created this page.
* Updated [supersonic cylinder flow](/benchmarks/supersonic-cylinder-flow.md)
  (quantitative stand-off, the closure's status).
* [Notation registry](/notation.md): section "Blunt-body stand-off".
* [Sources index](/sources/index.md), [log](/log.md), bibliography (55
  references merged; Ren 2003 resolved to `ren-2003-b`, the rotated-Riemann
  paper; Moretti 1987 printed with a shorter title).

# Citations

1. Sinclair, J.; Cui, X. (2017). A theoretical approximation of the shock
   standoff distance for supersonic flows around a circular cylinder.
   Phys. Fluids 29:026102. doi:10.1063/1.4975983.
