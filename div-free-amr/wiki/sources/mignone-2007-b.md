---
type: Source
title: "Mignone (2007) — A simple and accurate Riemann solver for isothermal MHD"
description: "The isothermal HLLD solver: with no entropy mode, constant density, normal velocity and total pressure over the fan give three intermediate states between two fast and two Alfvén waves; density, normal momentum and their fluxes are the HLL averages and the fan velocity is the HLL mass flux over the HLL density; Roe-level accuracy at lower cost."
resource: "doi:10.1016/j.jcp.2007.01.033"
source_kind: paper
authors: [Mignone A.]
year: 2007
venue: "J. Comput. Phys. 225:1427-1441"
local_file: "/home/stefano/papers/mosaic/div-free-amr/2007-JCP-Mignone-101016jjcp200701033.pdf"
tags: [riemann-solver, godunov, mhd, isothermal, shock-capturing]
timestamp: 2026-12-04T00:00:00Z
---

# Summary

The paper carries [Miyoshi & Kusano (2005)](/sources/miyoshi-kusano-2005.md)'s
[HLLD](/methods/hlld-solver.md) construction over to MHD with an isothermal
equation of state, where gas pressure is the squared (constant) sound speed
times $\rho$ and there is no energy equation. The isothermal Riemann problem
has six waves (fast, slow and Alfvén pairs) and no entropy mode. Keeping
density, normal velocity and total pressure constant over the fan therefore
gives **three** intermediate states, not four: two outer states behind the
fast waves and one central state between the Alfvén waves
([isothermal HLLD Riemann solver](/methods/isothermal-hlld-solver.md)). The
naive transcription of the adiabatic derivation is overdetermined; the paper
closes it by taking density, normal momentum and their fluxes as the
[HLL](/methods/hll-solver.md) averages and the fan velocity as the HLL mass
flux over the HLL density. In 1D and 2D tests the solver matches Roe's
accuracy; its 2D run times are about 60% of Roe's and 1.2 times HLL's.

# Key claims

1. **Wave structure** (§2, eqs. 8–11). Signal speeds are the normal velocity
   plus or minus the fast, Alfvén and slow speeds, defined as in adiabatic
   MHD with the isothermal sound speed. The contact (entropy) mode is absent.
   Across rotational waves density and normal velocity are continuous,
   tangential components are not; $B_n$ is a given constant.
2. **Approximate fan** (§3, Fig. 1). Three constant states separated by four
   waves: two outer fast waves (left speed below right) and two inner
   rotational discontinuities. Slow modes cannot form inside the fan.
   Density, normal velocity and total pressure are constant over the fan.
   Jump conditions hold across each outer wave (eq. 12) and each inner wave
   (eq. 13); summing them gives the consistency conditions on states
   (eq. 14) and fluxes (eq. 16), whose right-hand sides are the HLL state
   (eq. 15) and the HLL flux (eq. 17).
3. **The adiabatic route is overdetermined** (eqs. 18–19). Writing the fan
   states in density, normal velocity and total pressure, the mass and
   normal-momentum jump conditions give four equations (two per outer wave)
   in three unknowns; the tangential equations bring in more unknowns
   without helping.
4. **The closure** (eqs. 20–24). Density, normal momentum and their two flux
   components are taken equal to their HLL averages in all three states;
   the total pressure does not appear explicitly in the momentum flux of the
   fan states (eq. 24). With no entropy mode the fan velocity is free. Of
   the two candidates, HLL mass flux over HLL density and HLL normal
   momentum over HLL density, only the first is an advective velocity: with
   no field, transverse velocities are passively advected and carry no jump
   across the outer sound waves only if the fan density times the fan
   velocity equals the HLL mass flux.
5. **The Alfvén speeds are forced** (eqs. 25–29). The tangential jump
   conditions across the two inner waves are compatible for left and right
   only if they are linearly dependent, which fixes the rotational speeds at
   the fan velocity minus and plus $|B_n|$ over the square root of the fan
   density.
6. **Closed-form states** (eqs. 30–37). The outer transverse momenta and
   fields follow from the outer jump conditions; they tend to the unperturbed
   values as $\mathbf B \to 0$. The central transverse momentum and field are
   the arithmetic means of the two outer ones plus a cross term in the jump
   of the other variable, weighted by the square root of the fan density
   times $\mathrm{sign}(B_n)$ (or its inverse).
7. **Flux** (eq. 38): five cases chosen by the signs of the four speeds;
   the outer cases use the outer jump condition, the middle case the flux of
   the central state.
8. **Outer speeds** (eq. 39): Davis's simple estimate from the fast speeds of
   both sides; Einfeldt et al. is named as an alternative.
9. **Degenerate cases** (p. 1432).
   * Zero transverse field with $B_n^2$ above the squared sound speed times
     the side's density: the rotational speed tends to the outer one and the
     denominators of the outer states vanish. As in the adiabatic case, the
     transverse velocity and field are given zero jump.
   * $B_n \to 0$: only the two outer states are needed. Alfvén and slow
     modes degenerate into one tangential discontinuity moving with the fan
     velocity. Unlike adiabatic HLLD, which resolves it with its middle
     wave, the isothermal solver keeps the HLL density across it (the density
     jump is the merger of two slow shocks, which the fan excludes);
     tangential velocity and field may still jump, so the solver does not
     reduce to HLL in this limit.
10. **Well-posed count** (p. 1433). Eight variables per state, 24 unknowns:
    12 outer jump conditions, 8 continuity conditions (density, fan
    velocity, mass and normal-momentum flux across the inner waves) and 4
    tangential equations. Positivity is called "trivial" because there is no
    energy equation and the density is the HLL average.

# Tests

All at CFL 0.8. First order uses the two-point update (eq. 7). Second order
uses the fully unsplit TVD Runge–Kutta scheme of Gottlieb & Shu with van
Leer's harmonic limiter. The multi-dimensional runs evolve a staggered field
with the [Balsara & Spicer](/sources/balsara-spicer-1999.md) CT update
(eqs. 40–41), the edge electric field being the arithmetic average of the
four adjacent upwind face fluxes (eq. 42; [flux-CT](/methods/flux-ct.md)).
No divergence measurement is reported.

1. **Shock tubes** (§4.1, Table 1; first order, 400 zones, sound speed 1;
   Roe adapted from Cargo & Gallice, HLL).
   * Test 1 (no rotational wave): HLLD resolves the slow rarefaction as Roe
     does and better than HLL.
   * Test 2: HLLD and Roe overlap almost completely; HLL smears the
     rotational discontinuities and underestimates the $B_y$ peak by
     "≳4%".
   * Test 3 ($B_n = 0$, colliding flows): HLLD and Roe place the shocks to
     relative errors below $10^{-2}$ of the analytic speed 1.6529; HLL
     shows a central density spike ≈3.1, Roe ≈0.73, HLLD a flat profile.
   * L1 errors at $N = 50$–$1600$ against a 512,000-zone-equivalent AMR
     reference (Fig. 6): test 2, HLLD ≈ Roe, about half HLL's; test 3,
     HLLD 0.03% (density) and 0.07% (field) against Roe's 0.1% and 0.13%,
     HLL "≳10%".
   * CPU (Fig. 4, 200–6400 zones): isothermal HLLD is 35–40% faster than
     Roe. The same code with an adiabatic equation of state ($\gamma = 1.01$)
     costs 1.2 times the isothermal one below about 600 zones and 1.35
     above.
2. **Standing Alfvén wave decay** (§4.2, eqs. 43–44): $16^2$–$128^2$, to
   $t = 10$. HLLD and Roe give indistinguishable decay rates; HLL's is 3
   times higher at first order and 2.6 times at second; slopes confirm the
   orders.
3. **Cylindrical blast wave** (§4.3): $400^2$ on $[-1/2, 1/2]^2$, density
   100 (pressure 100, sound speed 1) inside radius 0.05, uniform field
   $10/\sqrt{4\pi}$ along $x$, $t = 0.09$, thermal-to-magnetic pressure
   ratio 0.251. Run times HLL : HLLD : Roe $= 1 : 1.21 : 2.01$.
4. **Isothermal [Orszag–Tang vortex](/benchmarks/orszag-tang-vortex.md)**
   (§4.4, eqs. 45–46). Velocity amplitude equal to the sound speed (2),
   field amplitude the sound speed times $\sqrt{3/5}$, unit density,
   periodic $[0, 2\pi]^2$, shown at $t = 1.5$ and $3$; run times
   $1 : 1.25 : 2.06$. A central magnetic island forms by $t = 3$ with HLLD
   and Roe; HLL needs at least twice the resolution to show it, and no
   solver shows it at low enough resolution. The paper speculates it is
   numerically induced (lower effective resistivity at the central current
   sheet) and leaves it open.

# Notation map

| Mignone | Registry ([notation](/notation.md)) | Note |
|---|---|---|
| $\mathbf U$, $\mathbf F$, $\hat{\mathbf F}$ | $U$; words for the fluxes | conserved state, physical and numerical flux |
| $\rho$, $\mathbf v = (u, v, w)$, $\mathbf m = \rho\mathbf v$ | $\rho$; $u_n$ and words for the transverse components | |
| $B_x$ | $B_n$ | constant normal field |
| $\mathbf B$; $(H_x, H_y, H_z) = \sqrt{4\pi}(B_x, B_y, B_z)$ (Table 1) | $\mathbf B$; words | the $4\pi$ is absorbed into $\mathbf B$ in the text, not in Table 1 |
| $a$ | words (isothermal sound speed) | not registered |
| $p$, $p_T = a^2\rho + \lvert\mathbf B\rvert^2/2$ | $p$; words (total pressure) | |
| $c_f$, $c_a$, $c_s$; $\lambda_{f\pm}$, $\lambda_{a\pm}$, $\lambda_{s\pm}$; $\mathbf b = \mathbf B/\sqrt\rho$ | words; $\lambda_k$ | |
| $S_L$, $S_R$, $S^*_L$, $S^*_R$ | words (outer and Alfvén signal speeds) | **collision:** registry $S(U)$ is the Powell source vector |
| $\mathbf U^*_\alpha$, $\mathbf U^*_c$, $\rho^*$, $u^*$, $X = \sqrt{\rho^*}\,\mathrm{sign}(B_x)$ | words (outer and central fan states, fan density and velocity) | **collision:** registry stars mark provisional base-scheme fields |
| $\mathbf U^{hll}$, $\mathbf F^{hll}$, $F^{hll}_{[\rho]}$, $F^{hll}_{[m_x]}$ | words (HLL state and flux, their mass and normal-momentum components) | |
| $\Omega^z$ | $E_h$ | edge electric field of the CT update |
| $\Gamma$ (adiabatic runs), $\Gamma_A$ (decay rate) | $\gamma$; words | |

# Pages created or updated

* Created this Source page.
* Created [isothermal HLLD Riemann solver](/methods/isothermal-hlld-solver.md).
* Updated [HLLD Riemann solver](/methods/hlld-solver.md): the isothermal variant, linked.
* Updated [Orszag–Tang vortex](/benchmarks/orszag-tang-vortex.md): Mignone's isothermal variant next to Balsara's.

# Citations

1. `/home/stefano/papers/mosaic/div-free-amr/2007-JCP-Mignone-101016jjcp200701033.pdf`.
   * **Version read.** The published journal version (Elsevier typeset,
     15 pp.). Received 14 November 2006, revised 25 January 2007, accepted
     30 January 2007, online 9 February 2007.
   * **Identity.** doi:10.1016/j.jcp.2007.01.033, printed on page 1;
     checked on Crossref: title and author match; J. Comput. Phys. vol. 225,
     pp. 1427–1441, issued August 2007.
   * **Corpus.** Copied from the user's download
     `~/papers/re-download/mignone-2007.pdf` (2026-12-04), which was left in
     place.
   * **How it was read.** Full text extraction; pdftotext loses stars, minus
     signs and relational symbols, so eqs. 18–42, Table 1 and the quoted
     figures of §4.1–4.2 were checked on page renders (pp. 1431–1437).
     Fig. 4's per-resolution timings and Fig. 7's decay rates are read only
     as the text states them.
   * **Recorded as printed.**
     * Eq. 39 prints $S_R = \min(\lambda_{f+}(U_L), \lambda_{f+}(U_R))$, a
       minimum for both speeds; Davis's estimate takes the maximum for the
       right speed. Compiler reading: a typesetting slip.
     * The degeneracy bullet locates the vanishing denominator in
       "Eqs. (29)–(32)"; it is in eqs. 30–33.
     * The reference list numbers Dai & Woodward "[2]" a second time; it is
       entry 4.
     * "Harten–Lav–van Leer" (§5).
   * **Reference list.** 16 works (14 numbered entries, two with parts a and
     b), all merged; every one was already in the bibliography. Balsara's
     two 1998 ApJS papers are `balsara-1998` and the ingested
     `balsara-1998-b`; Dai & Woodward's are `dai-woodward-1994` (JCP 111)
     and `dai-woodward-1994-b` (JCP 115). The title of `kim-1999`, missing
     until now, was taken from this list. Key `mignone-2007-b` was already
     the work's key (`mignone-2007` is PLUTO).
2. [Mignone & Del Zanna (2021)](/sources/mignone-2021.md), Appendix A: the
   same fan velocity, fan density and Alfvén speeds, from eqs. 32–33 of this
   paper.
