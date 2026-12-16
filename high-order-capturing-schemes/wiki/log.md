# Directory Update Log

## 2026-12-16

* **Ingested [Sinclair & Cui (2017)](/sources/sinclair-2017.md)** (Phys.
  Fluids 29:026102), added to this bundle's archive at the owner's request as a
  quantitative reference for the stand-off of the
  [supersonic cylinder](/benchmarks/supersonic-cylinder-flow.md): a closed-form
  stand-off from the modified Newtonian sonic point and a fitted
  reduction-rate closure, checked against second-order Euler runs and
  experiments in a figure only.
  * Updated [supersonic cylinder flow](/benchmarks/supersonic-cylinder-flow.md):
    the stand-off paragraph, with the closure's status (fitted, no stated
    accuracy, no tabulated numerical value) and the compiler's evaluation
    $\delta_{\mathrm{so}}/R_{\mathrm b} = 0.734$ at $\mathrm{Ma}_\infty = 3$.
  * **Notation extension:** section "Blunt-body stand-off" in the
    [registry](/notation.md): $\mathrm{Ma}_\infty$, $\mathrm{Ma}_2$,
    $\delta_{\mathrm{so}}$, $R_{\mathrm b}$, $C_p$, $C_{p,\max}$, $C_{p,\mathrm s}$,
    $\theta_{\mathrm s}$, $\beta_{\mathrm s}$.
  * Bibliography: 55 references merged (48 new); `ren-2003` of the printed
    list resolved to `ren-2003-b` (Comput. Fluids 32:1379, the rotated-Riemann
    paper); `yang-1986` and `yang-1987` confirmed distinct; Moretti (1987)
    printed with the title "Computation of flows with shocks".
  * Root [index](/index.md) corpus count 145; [sources](/sources/index.md)
    index.

## 2026-10-16

* **Ingested [Bhole et al. (2023)](/sources/bhole-2023.md)** (HAL preprint
  hal-03811224v1 of the Comput. Math. Appl. 142:225–256 article), copied
  into this bundle's archive and read for this bundle's subject (D17): the
  stabilization of $C^1$ bi-cubic Hermite–Bézier continuous Galerkin
  elements for an advection-dominated, shock-forming MHD system.
  * Created [VMS stabilization](/methods/variational-multiscale-stabilization.md)
    and [artificial viscosity](/methods/artificial-viscosity.md). The
    second also gathers the artificial-viscosity claims already on the
    Source pages of Sod (1978), Woodward & Colella (1984), Balsara (1998)
    and Dumbser et al. (2014).
  * Linked [WENO limiters for DG](/methods/weno-limited-dg.md),
    [RKDG](/methods/rkdg.md) and
    [fourth-order finite volume](/methods/fourth-order-finite-volume.md) to
    the new artificial-viscosity page.
  * Updated the root [index](/index.md) (reading-guide item 10, corpus
    count 144), [methods](/methods/index.md) and [sources](/sources/index.md)
    indexes.
  * **Notation extension:** a "Stabilized continuous Galerkin" section in
    the [registry](/notation.md), with $\Omega$, $\Omega_{\mathrm e}$;
    $\mathcal V_h$, $\mathcal V'$; $u_h$, $u'$, $w_h$; $\mathscr R$,
    $\mathscr J$, $\mathscr A$, $\mathscr A_{\mathrm d}$;
    $\tau_{\mathrm{VMS}}$, $C^{\mathrm{VMS}}_\ell$; $h_{\mathrm e}$,
    $\lambda_{\max,\mathrm e}$; $\mu_{\mathrm{sc}}$, $\mathbb D_{\mathrm{sc}}$,
    $\hat{\mathbf b}$, $\mathbb I$, $C_\parallel$, $C_\perp$, $C_{\mathrm{sc}}$;
    $\chi_{\mathrm p}$, $\dot p_{\mathrm{op}}$, $\dot p_{\mathrm{src}}$;
    $\zeta_{\mathrm{BDF}}$, $\theta_{\mathrm{BDF}}$.
  * No contradiction opened. Sod's explicit-step objection to high-order
    artificial viscosity and Bhole et al.'s implicit-step gain are recorded
    as claims about different time integrators.
  * **Bibliography:** 66 references merged, 3380 → 3441 entries (60 new
    plus the source's own entry). Human decisions (2026-10-16):
    `hughes-1982` renamed `brooks-1982` (Brooks & Hughes 1982, also cited by
    cockburn-1989); Johnson, Szepessy & Hansbo (1990) is `johnson-1990`,
    distinct from the undated preprint `johnson-1989` of cockburn-1989; the
    French Godunov et al. (1979) is `godunov-1979`, distinct from
    `godunov-1976`. Same-work merges: Balsara et al. (2016) onto `balsara-2016-d`, and Balsara & Nkonga (2017)
    onto `balsara-2017-b`. The undated ADAS URL is `adas-2023`.

## 2026-10-13

* **Human ruling (2026-10-13).** The parallel-force sign entry of
  [GLM cleaning](/methods/hyperbolic-divergence-cleaning.md) stays an Open
  question: no fiat.

* **Deep lint** (19 ingestions since the batch-16 lint: Zaghi (2026),
  batches 17 and 18). Two read-only audits; two fixers on disjoint page sets,
  each fix checked against the Source pages or PDFs:
  * **Contradictions.** Parallel-force sign entry consolidated: one *Open*
    label (the heading), the scattered "stays Open"/"needs fiat" remarks
    removed, Derigs et al.'s page locators corrected (eqs. 2.18–2.19 p. 5,
    2.20–2.21 p. 6), Tóth's §3 wording quoted, and one closing bullet
    stating the evidence for the human's fiat (printed plus: Brackbill &
    Barnes eq. 8; printed minus: Derigs et al. eq. 2.21 only; plus by the
    compiler's one-line projection: Derigs et al. eqs. 2.18–2.20, Dedner et
    al. eqs. 22/24b, Tóth eq. 11, Powell eqs. 14–15; Zaghi (2026)
    hypothesis-grade). No entry opened or closed.
  * **Claims.** Donor-cell and CTU stability conditions on the SSP page had
    the sufficient/necessary labels swapped (Colella 1990, eqs. 1.5–1.6);
    "not ingested" remarks on Einfeldt (1988) dated to batch 16; mixed EGLM
    "within 5%" → "within 6% (5.3% on the finest grid)"; Tóth's error
    averaged over the non-zero primitive variables; Balsara (2012) §3.3 blast
    bullet no longer attributes a divergence treatment §3.3 does not name;
    Zachary et al.'s HLLE switch written in registry symbols; Cockburn & Shu
    (1989) row added to the Burgers table; CFL locators (§§3.1, 3.3).
  * **Notation.** Registered $\mathbf k$, $k_d$ (wavevector) and
    $K_{\mathrm d}$ (PNPM data degree); the Einfeldt-speed row written as
    $S_{L,R} = v_{n,\mathrm{Roe}} \mp \bar c_{\mathrm E}$; radius $r$ →
    $\varrho$ on the MHD-rotor page; h-box $\kappa_k$ → $\kappa_i$; FORCE-α
    spelled as the scheme name; one term ("data degree") on the ADER page.
  * **Audit lists and tags.** Every page citing a batch-17/18 source is now
    on that source's audit list (DeVore and Balsara 2012 leftovers
    "sent to the compiler" replaced); "3380 entries" on all batch-18 Source
    pages; tags merged (`staggered`, `unstructured`, `characteristic-limiting`;
    `divergence-cleaning` dropped where `glm` is present).
  * **Deferred.** Order-table audit trail: the Burgers measured-orders table
    and the MR-WENO orders bullet carry numbers not found on their Source
    pages; left unchanged pending a re-read of the PDFs.

* **Batch 18 (frontier 4b): ingested [Balsara (1998)](/sources/balsara-1998-b.md),
  [Balsara (2012)](/sources/balsara-2012.md), [DeVore (1991)](/sources/devore-1991.md),
  [Powell (1994)](/sources/powell-1994.md), [Orszag & Tang (1979)](/sources/orszag-1979.md),
  [Cockburn & Shu (1989)](/sources/cockburn-1989.md), [Einfeldt (1988)](/sources/einfeldt-1988.md),
  [Harten & Osher (1987)](/sources/harten-1987-b.md), [Toro et al. (1994)](/sources/toro-1994.md),
  [Berger et al. (2003)](/sources/berger-2003.md), [Dumbser et al. (2008)](/sources/dumbser-2008.md)
  and [Toro (2009)](/sources/toro-2009.md)** (third edition, scoped to Chs. 10 and
  18–20), the user's downloads plus Powell's ICASE report copied from a sibling
  archive (D17); 143 sources.
  * **New page:** [self-adjusting positivity limiter](/methods/self-adjusting-positivity-limiter.md).
  * **Updated:** [GLM cleaning](/methods/hyperbolic-divergence-cleaning.md) (Powell's
    source terms at their origin), [constrained transport](/methods/constrained-transport.md)
    (DeVore's staggered FCT; Balsara's 1998 projection), [HLL](/methods/hll-riemann-solver.md),
    [HLLEM](/methods/hllem-riemann-solver.md), [HLLC](/methods/hllc-riemann-solver.md)
    (Toro 1994: star pressures computed separately; Toro 2009's revised chapter; "Test 6" is
    Test 7 in the third edition), [approximate Riemann solvers](/methods/approximate-riemann-solvers.md)
    (FORCE, GFORCE), [RKDG](/methods/rkdg.md), [monotone flux](/definitions/monotone-flux.md),
    [ENO definition](/definitions/essentially-non-oscillatory.md) and
    [ENO reconstruction](/methods/eno-reconstruction.md) (the nonoscillatory notion is Harten &
    Osher's part I), [ADER](/methods/ader.md), [cut-cell FV](/methods/cut-cell-finite-volume.md)
    (h-box has no cut cells in its primary source), [positivity](/properties/positivity-preserving.md),
    the scaling and flux limiters, [characteristic decomposition](/methods/characteristic-decomposition.md),
    [PPM](/methods/ppm.md), [contact sharpening](/methods/contact-sharpening.md),
    [Taylor time discretization](/methods/taylor-time-discretization.md), benchmarks
    (Orszag–Tang origin, MHD blast, high-Mach jets, oblique and Brio–Wu tubes, Ryu–Jones tubes,
    Lax tube, Burgers) and the Source pages of Cockburn & Shu (1998), Tsai et al. (2012),
    Einfeldt et al. (1991), Berger & Giuliani (2021) and Balsara (2017).
  * **Contradictions.** None opened. Parallel-force sign entry (Open): a bullet for the plus
    sign from Powell's eqs. 14–15 (projection by the compiler; the report predates Derigs et
    al.). Picard-count and cut-cell entries: evidence added, still Open. Qualifications: the
    RKDG limits 1/3 and 1/5 are sufficient conditions; Einfeldt's entropy-violating stationary
    shock concerns Roe-eigenvalue speeds, not the pressure-based speeds of the Toro line; no
    Einfeldt paper proves positivity for HLLEM; "divided by the dimension" is Balsara 2017's.
  * **Bibliography** (3380 entries): 442 references merged (Toro 2009 scoped to the 141 works
    cited in the chapters read). Corrected: the toro-1994 title and venue from page 1 (an earlier
    citing source's wording); DeVore's private communication split from Zalesak's IMACS paper
    (zalesak-1987-b); Berger et al.'s author spelling LeVeque; Powell's title (no "Actually");
    Dumbser et al.'s title; Balsara's "algorithim". Berger et al. cite their own 2002 preprint
    (kept separate, berger-2002); a Käser & Iske title printed by Toro kept separate
    (kaser-2005-b), its identity with kaser-2005 unverified. Notation: the Einfeldt-speed row
    names the Roe-averaged velocity (eq. 5.8).

* **Batch 17 (frontier 4a): ingested [Dedner et al. (2002)](/sources/dedner-2002.md),
  [Tóth (2000)](/sources/toth-2000.md), [Colella (1990)](/sources/colella-1990.md),
  [Evans & Hawley (1988)](/sources/evans-1988.md),
  [Zachary, Malagoli & Colella (1994)](/sources/zachary-1994.md) and
  [Dai & Woodward (1998)](/sources/dai-1998.md)**, the bundle's most-cited works
  not yet ingested whose PDFs sat in sibling archives, copied into this
  bundle's archive (D17); 131 sources.
  * **New page:** [corner transport upwind](/methods/corner-transport-upwind.md).
  * **Updated:** [GLM cleaning](/methods/hyperbolic-divergence-cleaning.md)
    (the GLM family, the time-step-tied $c_h$ and $c_p^2/c_h = 0.18$ originate
    in Dedner et al.; mixed GLM recommended over EGLM; "EGLM" names different
    source sets), [constrained transport](/methods/constrained-transport.md)
    (Evans & Hawley's CT; Dai & Woodward's face-averaged CT; Tóth's seven
    treatments, the corner divergence that the unstaggered CT schemes keep,
    projection accuracy and cost, the FFT boundary-condition remark),
    [SSP Runge–Kutta](/methods/ssp-runge-kutta.md) (the 2D limit 1/2 is the
    donor-cell limit; CTU's is 1), [characteristic decomposition](/methods/characteristic-decomposition.md),
    [PPM](/methods/ppm.md), [divergence-free reconstruction](/methods/divergence-free-reconstruction.md)
    (the blast-wave pressure drop credited to Tóth's comparison: Tóth (2000)
    has no blast test; the attribution is Balsara 2004's),
    [approximate Riemann solvers](/methods/approximate-riemann-solvers.md)
    (Zachary et al.'s Engquist–Osher flux), and the benchmarks
    [MHD rotor](/benchmarks/mhd-rotor.md), [Orszag–Tang](/benchmarks/orszag-tang-vortex.md),
    [oblique shock tubes](/benchmarks/oblique-mhd-shock-tubes.md),
    [double Mach reflection](/benchmarks/double-mach-reflection.md),
    [shock–cloud](/benchmarks/shock-cloud-interaction.md) and
    [Brio–Wu](/benchmarks/brio-wu-shock-tube.md).
  * **Contradictions.** None opened. Parallel-force sign entry (Open): a bullet
    on the plus side — Dedner et al.'s eq. 22, a printed identity checked on the
    page image, with the EGLM source $-(\nabla\cdot\mathbf B)\mathbf B$ (eq. 24b),
    entails $+(\nabla\cdot\mathbf B)\vert\mathbf B\vert$ along the field
    (projection by the compiler); Tóth's eq. 11 is consistent with it. Both predate
    Derigs et al. (2018), so the entry stays Open. Cleaning-speed entry (Open): a
    qualification bullet (Dedner originated the rule; his tests do not probe
    Tomida et al.'s failure case). Qualifications: the rotor velocity distortion
    (Tóth: not caused by $\nabla\cdot\mathbf B$; different runs from Balsara &
    Spicer's), Dai & Woodward's runs with and without the constraint against the
    CT page's "often crash the code" (different schemes).
  * **Bibliography** (3270 entries): 207 references merged. Repaired: the entry
    keyed blandford-1982 carried Blandford's single-author 1976 paper (MNRAS
    176:465), as printed by Roe & Balsara; rekeyed blandford-1976 (Crossref), and
    blandford-1982 is now the real Blandford & Payne, MNRAS 199:883 (Crossref),
    cited by Evans & Hawley. Tóth's ref. 10 (PPM title, Riemann-solver venue)
    assigned to dai-1994-b by title and in-text use; Liu printed 1981 is
    liu-1975 (Crossref); Yee et al. "150, 1" is the issue (yee-1999); Powell et
    al. in Numerical Methods for Fluid Dynamics V is powell-1995-b.

* **Ingested [Zaghi (2026)](/sources/zaghi-2026.md)**, a frozen capture
  (D12 amendment) of three ADAM FLUME source files at commit 4a3a0815, in
  `raw/docs/zaghi-2026/`, on the human's request to record its evidence on
  the parallel-force sign. Claims are `hypothesis`-grade.
  * **Updated** [GLM cleaning](/methods/hyperbolic-divergence-cleaning.md):
    a bullet in the Open entry on the sign of the parallel force. The EGLM
    model adds $-(\nabla\cdot\mathbf B)\mathbf B$ to a conservative
    Maxwell-stress flux, which together give $(\nabla\times\mathbf B)\times\mathbf B$:
    implicit support for the plus sign. The entry stays Open by the human's
    decision (a code record cannot close it).
  * The human also decided to leave the cut-cell entry Open (deep-lint
    flag of the same day).
  * **Bibliography** (3185 entries): an entry for the record itself; its
    code comments cite Derigs et al. (2018) and Dedner et al. (2002), both
    merged.

* **Deep lint** (12 ingestions since the whole-bundle lint of batch 13).
  Two read-only audits, fixes checked against the PDFs:
  * **Contradictions.** Parallel-force sign entry: added that Derigs et
    al.'s own eqs. 2.18–2.20 entail the plus sign against their eq. 2.21; a
    printed-sign erratum is the likely reading; still Open, for the
    human's fiat. α_s entry restated (is the $1/c_f$ intended?), Brio &
    Wu's eq. 46 ($\alpha_s = 1$) added, and the batch-11 compiler reading
    "a different scaling, not a misprint" withdrawn. The cut-cell entry is
    flagged to the human as possibly a scope difference (local first order
    vs global L² second order); unchanged.
  * **Claims.** "HLL/HLLEM class" sentences now attribute the claim to
    Balsara & Kim (HLLE only proved); Lax shock-tube set-up no longer
    credited to Lax (1954); RKDG cost "8 times fewer cells as the paper
    counts them (4.8 with the CFLs used)"; AMReX ghost-fill order matched
    to Berger & Colella; Harten (1983) evidence added to the Sod,
    stationary-shock, forward-facing-step and contact-sharpening pages it
    linked to; section locators added to four Contradictions sides.
  * **Notation.** Registered $TV(u)$, $B_{\mathrm{TV}}$, $P^K$ and the
    fixed-step $a_i$, $b_i$; $\mathbf I$ → $\mathsf I$; bare $r$, $T$, $J$,
    $N$, $\epsilon$, $\alpha$ replaced; non-conforming "Later" block labels
    renamed; tag merges (flux-vector-splitting, steady-state,
    conservation-form; `hll` added).
  * **Deferred:** the order tables on the multi-resolution WENO and Burgers
    pages are verified against the PDFs but not yet transcribed onto their
    Source pages.

* **Batch 16 (frontier 3b): ingested [Lax (1954)](/sources/lax-1954.md),
  [Harten, Lax & van Leer (1983)](/sources/harten-1983-d.md),
  [Einfeldt et al. (1991)](/sources/einfeldt-1991.md),
  [Shu (1988)](/sources/shu-1988-b.md), [Cockburn & Shu (1998)](/sources/cockburn-1998.md)
  and [Roe & Balsara (1996)](/sources/roe-1996.md)**, the user's downloads of
  the bundle's most-cited works not yet ingested (124 of 124).
  * **New page:** [Runge–Kutta discontinuous Galerkin method](/methods/rkdg.md)
    (the scheme, the TVB minmod limiter with $M = 50$, characteristic
    limiting, the $P^1$-only limiting assumption, triangles); linked from
    the reading guide.
  * **Updated:** [HLL](/methods/hll-riemann-solver.md), [HLLEM](/methods/hllem-riemann-solver.md),
    [HLLC](/methods/hllc-riemann-solver.md), [approximate Riemann solvers](/methods/approximate-riemann-solvers.md),
    [Godunov's method](/methods/godunov-method.md), [monotone flux](/definitions/monotone-flux.md),
    [positivity preservation](/properties/positivity-preserving.md),
    [total variation diminishing](/properties/total-variation-diminishing.md),
    [Lax shock tube](/benchmarks/lax-shock-tube.md), [double rarefaction](/benchmarks/double-rarefaction.md),
    [SSP Runge–Kutta](/methods/ssp-runge-kutta.md), [SSP order barriers](/results/ssp-order-barriers.md),
    [SSP multistep](/methods/ssp-linear-multistep.md), [Taylor time discretization](/methods/taylor-time-discretization.md),
    [WENO-limited DG](/methods/weno-limited-dg.md), [double Mach reflection](/benchmarks/double-mach-reflection.md),
    [forward-facing step](/benchmarks/forward-facing-step.md), [shock diffraction](/benchmarks/shock-diffraction.md),
    [characteristic decomposition](/methods/characteristic-decomposition.md)
    and [MHD nonconvexity](/results/mhd-nonconvexity.md).
  * **New Open `Contradictions` entry** on
    [characteristic decomposition](/methods/characteristic-decomposition.md):
    does Brio & Wu's printed $\alpha_s$ (eq. 40) carry $1/c_f$, read in
    batch 11 as "a different scaling, not a misprint", when Roe & Balsara
    (p. 60) say their $\alpha_s$ is "defined here identically"?
  * **Qualifications, not contradictions:** Harten, Lax & van Leer prove an
    entropy inequality for a convergent limit, not "the entropy solution",
    and have no positivity result; Einfeldt et al. prove positivity for
    HLLE only, HLLEM asserted; the "Lax shock tube" data are not in Lax
    (1954); "four times more zones" on the double Mach reflection is
    Balsara et al.'s figure, Cockburn & Shu's is a factor 2 per direction.
    The "not in the corpus" sentences on the HLL and double-rarefaction
    pages now point to the ingested papers.
  * Shu (1988) Table 1, row (3 steps, third order): the printed
    $\beta_3 = 44/27$ fails the first order condition; the order conditions
    give $4/9$, which reproduces the printed CFL 1/3 (compiler's
    derivation, recorded beside the printed value).
  * **Bibliography** (3184 entries): 132 references merged; the Annals of
    Mathematics Studies chapter cited by Lax without year keyed lax-1955
    (Crossref); Osher's two 1981 papers are osher-1981-b and -c, apart from
    Osher & Solomon; Roe printed 53:357 by Einfeldt merged into roe-1981;
    Harten & Hyman's "JCP 235" is harten-1983-c; the HLL paper's
    bibliography title corrected to "Godunov-type".

* **Batch 15 (frontier 3a): ingested [Brackbill & Barnes (1980)](/sources/brackbill-1980.md)
  and [Berger & Colella (1989)](/sources/berger-1989.md)**, cited by 14
  sources each, from PDFs copied out of sibling archives into this
  bundle's (118 of 118).
  * **Updated:** [high-order AMR](/methods/high-order-amr.md) (the primary
    Berger–Colella algorithm: nesting, Richardson error estimation,
    subcycling, refluxing eqs. 2–5 and its cost, second-order ghost
    interpolation, the strong-shock caveat; the buffer formula
    McCorquodale & Colella state is theirs, not Berger & Colella's),
    [constrained transport](/methods/constrained-transport.md) and
    [GLM cleaning](/methods/hyperbolic-divergence-cleaning.md) (the
    "Projection (Brackbill–Barnes)" attribution: the note states the
    Poisson projection in one sentence and proposes the nonconservative
    momentum equation instead, a qualification),
    [divergence-free reconstruction](/methods/divergence-free-reconstruction.md),
    [AMReX](/software/amrex.md), [double Mach reflection](/benchmarks/double-mach-reflection.md),
    [Mach reflection](/definitions/mach-reflection.md) and the
    [Shu–Osher problem](/benchmarks/shu-osher-problem.md).
  * **New Open `Contradictions` entry** on
    [GLM cleaning](/methods/hyperbolic-divergence-cleaning.md): Brackbill &
    Barnes print the dot product of the conservative magnetic force with
    $\mathbf B$ as $+\vert\mathbf B\vert^2\nabla\cdot\mathbf B$ (eq. 8);
    Derigs et al. (2018) print its projection as
    $-(\nabla\cdot\mathbf B)\vert\mathbf B\vert$ (eq. 2.21) for the same
    force (eq. 2.20). The compiler's expansion supports the plus sign; a
    derivation is not a source, so the entry stays open for the human.
  * Brackbill & Barnes' eq. 3 is printed with $+\nabla\times(\mathbf v\times\mathbf B)$,
    the opposite of the ideal induction law (checked on the page image);
    recorded as printed.
  * **Bibliography** (3122 entries): 27 references merged; Bolstad's
    Stanford thesis re-keyed bolstad-1982 (dated June 1982, eScholarship;
    it had been keyed by a citing year); Colella & Glaz's 9th ICNMFD paper
    is colella-1985-c; Berger & Colella's "Colella & Woodward, J. Comput.
    Phys. 59:264" merged into colella-1985-b (Colella & Glaz, by venue);
    Gropp printed as vol. 4 merged into gropp-1980 (vol. 1, same page);
    Osher & Sanders is osher-1983-b; Winkler's Göttingen thesis merged
    into winkler-1976 with its identity to the MPI report marked unverified.

* **Batch 14 (frontier): ingested [Godunov (1959)](/sources/godunov-1959.md),
  [van Leer (1979)](/sources/vanleer-1979.md), [Roe (1981)](/sources/roe-1981.md)
  and [Harten (1983)](/sources/harten-1983.md)**, the user's downloads of
  the bundle's most-cited works not yet ingested, filed into the archive
  (116 of 116).
  * **New pages:** [Godunov's method](/methods/godunov-method.md),
    [MUSCL](/methods/muscl.md) and
    [Godunov's order barrier](/results/godunov-order-barrier.md); linked
    from the reading guide and the folder indexes.
  * **Updated:** [total variation diminishing](/properties/total-variation-diminishing.md),
    [monotone flux](/definitions/monotone-flux.md),
    [exact Riemann solver](/methods/exact-riemann-solver.md),
    [SSP order barriers](/results/ssp-order-barriers.md),
    [approximate Riemann solvers](/methods/approximate-riemann-solvers.md),
    [finite-volume reconstruction](/methods/finite-volume-reconstruction.md),
    [Sod shock tube](/benchmarks/sod-shock-tube.md), [PPM](/methods/ppm.md)
    and the [forward-facing step](/benchmarks/forward-facing-step.md)
    (van Leer's runs; the $45 \times 15$ run is a steady state at
    $t = 16.02$).
  * **No new Contradictions entry.** Qualifications: "Harten's lemma for
    implicit schemes" is not in Harten (1983), whose Lemma 2.2 is for
    explicit schemes; Roe (1981) prints no averaged density.
  * **Notation:** the [registry](/notation.md) row $q_{\mathrm{Roe}}$ now
    attributes the $\sqrt\rho$-weighted velocities and enthalpy to Roe
    (1981) and the geometric-mean density to the later Roe–Pike form
    (Toro); it had credited all three to Roe.
  * **Bibliography** (3104 entries): 57 references merged; vanleer-1979
    given its full title and DOI (Crossref); godunov-1959's first page
    confirmed as 271 on the original (several citing sources print 357);
    Harten's three in-press reports resolved by Crossref to their journal
    versions (harten-1983-c, -d, -e); Roe's 7th ICNMFD paper kept apart
    from the J. Comput. Phys. paper and the RAE report (roe-1981-c).

* **Seven new concept pages** (user decision, from the deep lint's
  candidates; the Roe solver page was declined):
  * [HLL Riemann solver and wave-speed estimates](/methods/hll-riemann-solver.md)
    (20 sources; the overview keeps its text and links it; the corpus
    holds no positivity proof for HLL itself, only Zhang & Shu's for
    Lax–Friedrichs);
  * [flux redistribution](/methods/flux-redistribution.md) (4 sources;
    the two printed weightings, never compared, are both recorded);
  * [multi-resolution WENO](/methods/multi-resolution-weno.md) (5
    sources; Balsara et al.'s own third-order table falls short of their
    "comparable" summary, recorded as a qualification);
  * [Hermite WENO](/methods/hermite-weno.md) (borderline: defined by both
    Shu reviews, with Dumbser et al.'s critique, but no ingested source
    prints its formulas or tests; the page says so);
  * [AMReX and PeleC](/software/amrex.md) (4 sources; GPU support stated,
    never measured);
  * [Rayleigh–Taylor instability](/benchmarks/rayleigh-taylor-instability.md)
    (2 sources, set-up gaps recorded);
  * [Burgers equation: shock formation](/benchmarks/burgers-shock-formation.md)
    (16 sources that run it; those that do not were checked and left out).
  * Linked from the overview, HLLC, HLLEM, cut-cell, state-redistribution,
    WENO, WENO-AO, weighted-extrapolation, negative-weights, WENO-limited
    DG, high-order AMR, immersed-boundary, ENO and TENO pages, the folder
    indexes and the reading guide; every cited Source page lists the new
    page. No new Contradictions entry.

* **Ingested [Mittal et al. (2008)](/sources/mittal-2008.md)**, the last
  missing paper of the user's manual downloads (112 sources): the
  incompressible ghost-cell sharp-interface immersed-boundary method
  (image point, trilinear interpolation, implicit Dirichlet closure for
  velocity, nominally first-order Neumann closure for the pressure
  correction, closest-element classification, fresh-cell filling), with
  second-order velocity convergence shown graphically. Updated
  [immersed-boundary methods](/methods/immersed-boundary-method.md) (a
  "Later uses (batch 13)" block; the description widened to cover
  incompressible ghost-cell methods). Bibliography: 65 references merged
  (3052 entries); Kim, Kim & Choi (2001) is `kim-2001-b`, Peskin's 1972
  paper `peskin-1972-b`.

* **Whole-bundle deep lint** (112 sources, 222 concept pages), by four
  auditors (methods A–H, methods I–Z, the other concept folders with the
  registry and root index, and a cross-cutting pass over contradictions,
  tags and Source pages), then four fixer groups with disjoint pages. Every
  finding was checked against the Source pages and, where cited, the PDFs;
  none was rejected. Compiler wording that was stale or wrong was corrected
  in place, with a note where it stood; no source-attributed claim was
  removed; no Contradictions entry was closed.
  * **Contradictions:** the ADER Picard-count entry restated as a genuine
    one-update difference (Balsara et al. 2009, §4.2 step 5: "the minimum
    permissible number"); the NSCBC entry rescoped to outflow with no
    incoming characteristics (both sides agree at subsonic boundaries);
    evidence added to the entries on the slowly moving shock (Deng et al.,
    Kitamura & Shima, Woodward & Colella: amplitude, not presence), GLM
    $c_h$ (Derigs et al.'s global rule; constant $c_h$ on cell-by-cell AMR
    in Dumbser 2013 and Zanotti 2015), positivity limiting inside RK stages
    (Zhang & Shu 2012, fifth order observed), flux-redistribution order
    (Giuliani et al., by analogy) and the Sedov DG run (both set-ups made
    explicit; kept open). The Alfvén-wave "tension" is not a contradiction
    (both Balsara 2009 papers report the instability reduced, not absent);
    the earlier sentence that neither reports it was wrong and is corrected.
  * **Corrected compiler wording:** effective SSP coefficient 0.624 (two
    extra $\tilde{\mathcal L}$ evaluations, not $\mathcal C_{\mathrm{eff}}$);
    "two registers reach $\mathcal C \approx 0.32$" (three-stage Williamson
    form); the SSP coefficient as $\min a_{ik}/b_{ik}$ (a lower bound);
    Jiang–Shu's weight condition labelled "sufficient" (per flux, only
    with Henrick's condition 2); shock-instability cures "tested only at
    first or second order" (flux switching with MPWENO is the exception);
    HLLEM positivity (Einfeldt's proof covers first-order 1D Euler); the
    1989 finite-difference form as "equivalent" to 1988's (in order only);
    Castro's $\varepsilon = h^2$ result at $n_{\mathrm{cp}} = r-1$; CPU costs of
    mapped WENO attributed separately; Başkaya et al.'s INCA on/off
    experiment stated as their diagnosis; the cylinder, forward-step and
    Ryu–Jones set-up lines and descriptions; PLUTO's orders; the root
    index's ILW, order-of-accuracy and open-entry lists.
  * **Merged:** batch-11 runs of Deng et al. (2019) and Balsara & Nkonga
    (2017) into 11 benchmark pages (Sedov gains a full-domain variant);
    Woodward & Colella and Deng et al. into numerical shock instability.
  * **Notation:** paper-native symbols replaced by registry symbols or
    words on about 25 pages; the registry made self-consistent with
    "distinct from" notes for $R$, $\delta_0$, $\alpha_{i+1/2}$/$S$, the
    Gauss–Lobatto points, Roe averages, $\Delta u_i$ and the placeholder
    $q$ (no symbol renamed); the "Spectral analysis" section dated.
  * **Bibliography:** own entries seeded from the frontmatter for the 36
    Source pages that had none (3088 entries, 112 ingested).
  * **Audit lists:** 16 Source pages now list the batch-12 HLLC and exact
    Riemann solver pages; deng-2019-b and balsara-2017-b list the merged
    benchmarks. The "Updated notation.md" lines on Source pages are kept
    as written (the registry credits batches, not sources).
  * **Tags:** `cut-cell` replaced by `cartesian-grid` on the ILW and
    weighted-extrapolation pages and added to the cut-cell page;
    `mach-reflection` on double Mach reflection; `experiment` on the five
    experimental sources; `multiphase` on Yeom & Chang; synonyms merged
    (`extrema`, `flux-limiter`, `riemann-free`, `shock-turbulence`,
    `kernel-methods`, `gaussian-process`); page-type tags dropped.
  * **Candidates for new pages, not created (≥2 sources each):** a Roe
    solver page and an HLL page split from the 440-line Riemann-solver
    overview; flux redistribution; multi-resolution WENO; Hermite WENO;
    an AMReX/PeleC Software page; Rayleigh–Taylor and scalar Burgers
    benchmarks.

* **Batch 12: the user's manual downloads, second half** (11 sources).
  The shock-diffraction and reflection papers, experiments and
  simulations, and Toro's book:
  [Bryson & Gross (1961)](/sources/bryson-1961.md),
  [Kleine, Ritzerfeld & Grönig (1995)](/sources/kleine-1995.md),
  [Kleine, Grönig & Takayama (2006)](/sources/kleine-2006.md),
  [Gnani et al. (2014)](/sources/gnani-2014.md),
  [Zhang et al. (2017)](/sources/zhang-2017-c.md),
  [Brahmi et al. (2020)](/sources/brahmi-2020.md) and
  [(2020b)](/sources/brahmi-2020-b.md),
  [Martyushov, Igra & Elperin (2016)](/sources/martyushov-2016.md),
  [Yeom & Chang (2010)](/sources/yeom-2010.md),
  [Tsai et al. (2012)](/sources/tsai-2012.md) and
  [Toro (1997)](/sources/toro-1997.md) (1st edition; scoped read of
  Ch. 4, 6, 9–12 and §§17.1–17.2, full 387-entry reference list).
  Bryson & Gross, Kleine (1995) and Toro are scans, read from page images
  where the OCR layer fails.
  * **Created:**
    * the Definition [regular and Mach reflection](/definitions/mach-reflection.md);
    * the Benchmarks [shock passing a sphere](/benchmarks/shock-sphere-interaction.md)
      and [shock reflection from double concave wedges](/benchmarks/double-concave-shock-reflection.md);
    * the Methods [exact Riemann solver](/methods/exact-riemann-solver.md)
      and [HLLC Riemann solver](/methods/hllc-riemann-solver.md).
  * **Updated** ("Later uses (batch 12)" blocks, no old text reworded):
    shock reflection from a cylinder, shock diffraction, Sod, double
    rarefaction, multidimensional explosion, double Mach reflection,
    approximate Riemann solvers, HLLEM, characteristic decomposition,
    immersed boundaries, slowly moving shock anomaly.
  * **Corrections from the origin paper** (stated in the batch-12 block of
    the cylinder page, which quotes the lines it qualifies): Bryson &
    Gross show regular reflection first and Mach reflection from 40°–50°
    of azimuth, not a detached bow shock at once; their triple-point loci
    (Fig. 6) are quantitative data; they print no times, so the compared
    times are simulation times. The page's description was rewritten to
    cover body-fitted runs (Tsai et al.); its set-up lines are left as
    written, with the qualifications in the block (the bundle's add-only
    convention; the deep lint proposed editing them in place).
  * **Contradiction opened** on the
    [slowly moving shock anomaly](/definitions/slowly-moving-shock-anomaly.md):
    is it independent of the Riemann solver (Navas-Montilla & Murillo)
    when Osher's solver with O-ordering shows no slow-shock oscillations
    (Toro)? Open, with the differences of system, quantity and evidence
    recorded; the page's description and mechanism bullet now attribute
    the claim.
  * **Notation:** registry sections "Shock reflection, diffraction and
    bodies in a shock tube (batch 12)" ($\theta_{\mathrm w}$,
    $\theta_{\mathrm{tr}}$, $M_s^*$, $D$, $C_D$, $\Gamma$) plus the
    exact-solver and HLL-type symbols ($p_*$, $v_{n*}$, $\rho_{*L}$,
    $f^{\mathrm p}$, $g^{\mathrm{TS}}$, $p_{\mathrm{PV}}$, $p_{\mathrm{TR}}$,
    $p_{\mathrm{TS}}$, $\mathrm{TOL}$, $Q_{\mathrm{user}}$,
    $q^{\mathrm w}$, $\bar c_{\mathrm E}$, $q_{\mathrm{Roe}}$).
  * **Bibliography** (3002 entries): merged with `bib_merge.py`, then
    folded by hand where one work had two keys: `colella-1984-c` (the
    in-preparation Colella & Glaz) into `colella-1985-b`, `colella-1984-b`
    (in-press MUSCL) into `colella-1985`, `boris-1975` into `book-1975`
    (Crossref author order), `zeeuw-1993` into `dezeeuw-1993`,
    `chakraborty-1994` into `toro-1994-c`, and `boris-1987` into
    `oran-1987` (Toro prints the book twice). Rekeyed by Crossref year:
    `bazhenova-1979`, `vanleer-1984-c`, `yuen-1978`; the "E. Weinan"
    report is `e-1992`. `taub-1948` corrected to Phys. Rev. 74:328
    (Crossref) and `yang-1990`'s year field to 1990.
  * **Deep lint** (11 ingestions since the last): two auditors, on the
    batch-12 concept pages and Source pages. Fixed: notation drift (Roe
    averages now $q_{\mathrm{Roe}}$, a signed Mach number written out,
    scalar $v$ replaced by $v_x$, a paper-native $\bar u$ removed); the
    unstated conventions of quoted transition angles (Tanno via Zhang,
    Brahmi) no longer labelled $\theta_{\mathrm{tr}}$; attribution of
    Zhang et al.'s sphere-drag reading; the HLLC contact verdict scoped to
    the strong Lax problem; "vacuum condition" corrected to the
    no-vacuum condition; Kleine's transition-regime features scoped; the
    printed-vs-figure drag values flagged; the two $p_{\mathrm{PV}}$
    floors; the ambiguous "Toro's Test 4"; duplicate "Created" claims in
    the audit lists; the bibliography notes above. Kept: the HLLC
    material on the Riemann-solver overview duplicates the new HLLC page
    (add-only convention; the overview's `HLLC` alias was dropped so the
    alias points one way).

* **Batch 11: the user's manual downloads, first half** (10 sources).
  Ingested the origin papers of several benchmarks the bundle already
  described, plus four method papers:
  [Sod (1978)](/sources/sod-1978.md),
  [Woodward & Colella (1984)](/sources/woodward-1984.md),
  [Brio & Wu (1988)](/sources/brio-1988.md),
  [Dai & Woodward (1994)](/sources/dai-1994.md),
  [Balsara & Spicer (1999)](/sources/balsara-1999.md),
  [Falcovitz et al. (1997)](/sources/falcovitz-1997.md),
  [Deng, Boivin & Xiao (2019)](/sources/deng-2019-b.md),
  [Balsara & Nkonga (2017)](/sources/balsara-2017-b.md),
  [van Leer & Nomura (2005)](/sources/vanleer-2005.md) and
  [Poinsot & Lele (1992)](/sources/poinsot-1992.md). Five were image-only
  scans or had unusable text layers and were read from page images.
  * **Created:**
    * [multidimensional Riemann solvers](/methods/multidimensional-riemann-solvers.md);
    * [recovery DG for diffusion](/methods/recovery-dg-diffusion.md);
    * [Navier–Stokes characteristic boundary conditions](/methods/characteristic-boundary-conditions.md);
    * the Result [MHD nonconvexity](/results/mhd-nonconvexity.md).
  * **Updated** ("Later uses (batch 11)" blocks, no old text reworded):
    * 11 benchmarks: Sod, interacting blast waves, double Mach
      reflection, forward-facing step, Brio–Wu, Ryu–Jones, MHD rotor, MHD
      blast, shock–cylinder lift-off, stationary normal shock, Quirk.
    * 12 methods: PPM, contact sharpening, characteristic decomposition,
      constrained transport, cut cells, Riemann solvers, HLLEM,
      shock-instability cures, low Mach, ILW, weighted extrapolation,
      cleaning.
    * The slowly-moving-shock definition.
  * **Attribution corrections from the origin papers** (stated in the
    batch-11 blocks, which quote the corrected line):
    * Emery (1968) introduced the forward-facing step.
    * The interacting blast waves come from Woodward (1982).
    * No "30°" wedge angle is printed for the double Mach reflection.
    * Sod prints neither a diaphragm position nor an end time; the figures
      suggest about $t = 0.14$.
    * The Balsara–Spicer erratum (JCP 153:671) gives the rotor parameters
      actually used, which explains the page's two rotor normalizations.
      The 1999 paper has no 3D blast.
    * Falcovitz et al. (1997) is the original of the lift-off problem,
      at lengths ×100.
    * The Ryu–Jones page's "DW Table 7/5a" labels follow the preprint,
      not the published Dai & Woodward.
    * The Brio–Wu high-Mach "t = 0.012" is Jiang & Wu's.
    * Brio & Wu found no Roe state for general γ; the page said none
      exists.
  * **Contradiction opened** on the
    [NSCBC page](/methods/characteristic-boundary-conditions.md): does
    outflow extrapolation over-specify the boundary (Poinsot & Lele
    against Li, Shu & Zhang and Baeza et al.)? The deep lint judged it
    incompatible in argument, not only in scope.
  * **Batch-11 evidence added to two open entries, closing neither:**
    * "Is HLLE carbuncle-free?" (Deng et al.'s 1.5D test, the twin of
      Xie et al.'s);
    * "Is constrained transport or cleaning the more robust?"
      (Balsara & Spicer; Balsara & Nkonga).
  * **Notation:** registry section "Recovery DG, characteristic
    boundaries and MHD Roe matrices (batch 11)", plus $S$ and the
    edge-state subscripts. The $\delta_p$ row now says its bound is
    solver-specific.
  * **Bibliography:** 365 references merged; the record grew from 2418 to
    2578 entries, with `FLAGS: 0` and a clean `--dupes` sweep.
    * Titles corrected from Crossref: `balsara-1999`, `balsara-2017-b`,
      `brio-1988`, `poinsot-1992`.
    * Misprints folded with notes:
      * Roe (1981), printed 43:358;
      * Brackbill & Barnes, printed 35:462;
      * Godunov, printed Mat. Sb. 89:271;
      * Harten–Lax–van Leer, printed SIAM Rev. 25:289.
    * Same work, merged:
      * the Russian original and English translation of Godunov &
        Zabrodin;
      * Castro-Díaz is `castro-2012`;
      * Quirk's final report is `quirk-1994-b`.
    * Distinct works, kept separate:
      * Boris's NRL memo is `boris-1976-b`;
      * Colella's LBL-14442 report is `colella-1984-e`;
      * Noh's CEL chapter is `noh-1964`.
    * The deep lint caught one alias-shadowing collapse: Colella,
      Woodward & Zalesak (in preparation) and LBL-14442 had been merged
      into one key. It is now separated.
    * Notes record the year conflict of `roe-1988` (a 1986 paper) and the
      unresolved identity of Poinsot's `gustafsson-1982`.
  * **Deep lint (100 ingestions).** Two read-only auditors re-read the
    batch-11 pages against the notes and PDFs; about 70 claims checked.
    Fixes:
    * The Brio–Wu eq. 40 factor is a deliberate scaling, not a misprint.
    * The Balsara (2017) nonconvexity quote is now verbatim, with its
      Ibáñez et al. attribution.
    * The 0.5849 value is labelled numerical.
    * The multidimensional-solver page now cites the primary source for
      the rotor and blast, records "zone center" as printed, adds the
      fourth-order CFL, and states the doubling condition.
    * An unverified HLLC claim at Mach $10^{-5}$ was removed.
    * The lift-off wording and the pressure-versus-family-index clash
      were fixed.
    * Source-page labels and paths were made consistent.
  * **Also:** `Also cited on` lines were added to older Source pages
    whose audit lists missed existing backlinks.

* **Source-page paths made absolute** on user instruction, as the repo
  schema asks: `local_file` in all 90 Source pages now reads
  `/home/stefano/...` instead of `~/...`. Every path was checked to exist.
  Citation lines in page bodies are unchanged.

* **Deferred papers dropped** by user decision: Williams (2011, the RAW
  filter), Robert (1966) and Secchi's MHD well-posedness note (the
  collection's "paolo-2024") will not be ingested. They had been deferred
  as out of scope (batches 9 and 10). No pages change.
* **Runge (1895) pending warning kept** by user decision: the work prints
  no references, and the linter's `--pending` warning for it stays.

## 2026-10-12

* **Deep lint (90 ingestions; the pages of batches 9 and 10).** Two
  read-only auditors re-read 25 concept pages and the 13 new Source pages
  against [notation](/notation.md), the reader notes and the PDFs; the
  compiler applied the fixes. Metadata of all 13 sources matched Crossref,
  and every audit list matched the backlinks.
  * **Corrections to batch 9–10 text.**
    * The low-storage reading of Gottlieb, Shu & Tadmor's
      $\mathcal C = 0.32$ (on [low-storage](/methods/low-storage-runge-kutta.md),
      [SSP Runge–Kutta](/methods/ssp-runge-kutta.md) and
      [SSP barriers](/results/ssp-order-barriers.md)) said "Williamson
      form". It is the best **three-stage** Williamson method; five-stage
      Williamson methods reach 1.40 (Higueras & Roldán, Table 1).
    * Başkaya et al.'s heat-flux result was overgeneralized on
      [IB](/methods/immersed-boundary-method.md),
      [cut cells](/methods/cut-cell-finite-volume.md) and
      [ILW](/methods/inverse-lax-wendroff.md). The factor of about 40
      belongs to one ghost-cell solver (CHESS); the other is closer but
      still wrong. The conservation explanation is the authors'
      hypothesis.
    * Other corrections:
      * the naming convention for embedded pairs counts effective
        evaluations, not stages;
      * multi-functional relaxation needs $\mathsf b_j \ge 0$;
      * the 0.132 ramp jump is for 2×2 merging only;
      * the 2022 weighted-SRD implementation's assumption that the
        coarse–fine boundary crosses no cut cell is not a rule;
      * on the ranocha-2020 Source page, the existence theorem's convexity
        condition was missing and the $\gamma$ bound belongs to the rod run
        only.
    * A compiler remark (inverse-distance weighting reproduces only
      constants) was marked as such.
  * **Two contradictions recorded, both open:**
    * whether positivity limiting inside Runge–Kutta stages reduces the
      order ([positivity](/properties/positivity-preserving.md));
    * what order flux redistribution gives and what limits it on moving
      bodies ([cut cells](/methods/cut-cell-finite-volume.md)).
  * **Notation:**
    * the registry row of $a_{ik}$, $b_{ik}$ now says
      $\min a_{ik}/b_{ik}$ is a lower bound on $\mathcal C$;
    * new rows: $a_{i,n}$, $b_{i,n}$, $\mathcal L(t,u)$, $\mathsf I$,
      $\mathbf 1$, $N_{\mathrm{dof}}$, $u^{n+1}_{\mathrm{emb}}$,
      $\mathtt{atol}$, $\mathtt{rtol}$,
      $(\nabla\cdot\mathbf f)^{\mathrm c}$,
      $(\nabla\cdot\mathbf f)^{\mathrm{nc}}$, and $\varrho_{\mathrm{IB}}$
      for the IB kernel argument (was $r$);
    * paper-native $A_i$, $B_i$, $c$, $S$, $\hat u$, $\gamma_n$ and a
      bare $\mu$ unit were removed from concept pages.
  * **Tags:** the batch-10 cut-cell pages now use `embedded-boundary`
    (`cut-cell` keeps its ILW meaning, a small boundary offset);
    `eigensystem` was merged into `eigenvectors`.
  * **Bibliography:** `giuliani-2022` and `berger-2021` corrected from
    page 1 and Crossref (volume, author name, DOI).

* **Batch 10: immersed and embedded boundaries from the ADAM paper
  collection** (7 sources). The user assigned this class to the bundle
  (2026-10-12). Ingested [Peskin (2002)](/sources/peskin-2002.md),
  [Berger & Giuliani (2021)](/sources/berger-2021.md),
  [Giuliani et al. (2022)](/sources/giuliani-2022.md),
  [Barrio Sanchez et al. (2024)](/sources/barriosanchez-2024.md),
  [Natarajan et al. (2022)](/sources/natarajan-2022.md),
  [Seshadri & De (2020)](/sources/seshadri-2020.md) and
  [Başkaya et al. (2024)](/sources/baskaya-2024.md). Three files were copied
  from the collection, four came from fresh downloads (arXiv preprints).
  * **Identity corrections.**
    * The collection's "marsha-2020" is Berger & Giuliani, published as
      J. Comput. Phys. 428:109820 (2021), so it is `berger-2021`.
    * "barrio-2024" is keyed by the first author's surname,
      `barriosanchez-2024`.
  * **Deferred:** the collection's "paolo-2024", Secchi's note on the
    well-posedness of ideal MHD with perfectly conducting walls in a
    quarter space (Nonlinear Anal. Real World Appl. 84, 2025). It is PDE
    analysis, not a boundary method; the collection's "immersed-boundary"
    tag is wrong. It can be added on request.
  * **Created:**
    * [immersed-boundary methods](/methods/immersed-boundary-method.md),
      [cut-cell finite volume](/methods/cut-cell-finite-volume.md) and
      [state redistribution](/methods/state-redistribution.md);
    * benchmarks [supersonic vortex in a quarter annulus](/benchmarks/supersonic-vortex-annulus.md),
      [shock reflection from a cylinder](/benchmarks/shock-reflection-from-cylinder.md)
      and [Schardin's problem](/benchmarks/schardin-problem.md).
  * **Updated:**
    * [inverse Lax–Wendroff](/methods/inverse-lax-wendroff.md),
      [weighted extrapolation](/methods/weighted-extrapolation.md) and
      [high-order AMR](/methods/high-order-amr.md);
    * [double Mach reflection](/benchmarks/double-mach-reflection.md)
      (embedded wedge) and [Sod](/benchmarks/sod-shock-tube.md) (rotated
      channel with AMR);
    * [free-stream preservation](/properties/free-stream-preservation.md),
      [positivity preservation](/properties/positivity-preserving.md) and the
      root index.
  * **Claims recorded with a correction.**
    * Natarajan et al. conclude that a mass error falling from 0.92 % to
      0.31 % under refinement "ensures conservation". That is a
      non-sequitur, recorded as consistency without discrete conservation.
    * The ghost-cell heat flux of 0.167 MW/m² (Başkaya et al., Table 7)
      is as printed.
  * **Notation:** new registry section "Immersed and embedded boundaries"
    ($\kappa_i$, $u^{\mathrm{pr}}$, $\mathcal N_i$, $N^{\mathrm{ov}}_i$,
    $\widehat{\mathcal V}_i$, $\bar u^{\mathcal N}_i$, $q^{\mathcal N}_i$,
    $\mathsf W$, $\eta^{\mathrm{self}}_i$, $\eta^{\mathrm{nb}}_i$,
    $\mathbf X_{\mathrm{IB}}$, $\mathbf F_{\mathrm{IB}}$, $\mathbf b_{\mathrm{IB}}$,
    $\delta_h$, $\phi_{\mathrm{IB}}$).
  * **Bibliography:** 399 references merged (2114 → 2418 entries).
    Resolver merges overridden as distinct works:
    * Saye 2017 Parts I/II, and Yang et al. 1997 Parts A/B;
    * Berger's 1982 thesis and Berger & Oliger (1984);
    * Zhu's 2001 thesis and Zhu & Peskin (2002);
    * the two Giuliani 2022 papers (the weighted-SRD paper owns
      `giuliani-2022`).

    Folded or annotated:
    * "Muralidhara" into `muralidharan-2016` (the `--dupes` sweep);
    * Berger's Appl. Numer. Math. 96:180, printed 2016, into `berger-2015`;
    * the ghost fluid method into its existing key `fedkiw-2000`;
    * a vol:page note on `berger-1991`.

    Undated references take the citing year (bundle rule). `peskin-2002`'s
    author is corrected to C.S. Peskin from page 1.

* **Batch 9: time integration from the ADAM paper collection** (6
  sources). The user assigned this class to the bundle (2026-10-12).
  Ingested [Ranocha et al. (2020)](/sources/ranocha-2020.md),
  [Ranocha et al. (2022)](/sources/ranocha-2022.md),
  [Nüßlein, Ranocha & Ketcheson (2021)](/sources/nusslein-2021.md),
  [Hadjimichael et al. (2016)](/sources/hadjimichael-2016.md),
  [Higueras & Roldán (2019)](/sources/higueras-2019.md) and
  [Runge (1895)](/sources/runge-1895.md). Three files were copied from the
  collection (all arXiv preprints) and three came from fresh downloads
  (the Springer publisher PDF of Ranocha et al. 2022, arXiv for Higueras &
  Roldán, the Zenodo scan of Runge).
  * **Deferred, not ingested:** Williams (2011, the RAW filter) and Robert
    (1966), leapfrog filters for semi-implicit weather models, outside the
    capturing-scheme scope. They can be added on request.
  * **Created:** [explicit Runge–Kutta methods](/methods/explicit-runge-kutta.md),
    [low-storage Runge–Kutta](/methods/low-storage-runge-kutta.md),
    [step-size control](/methods/runge-kutta-step-size-control.md),
    [relaxation Runge–Kutta](/methods/relaxation-runge-kutta.md),
    [SSP linear multistep methods](/methods/ssp-linear-multistep.md) and
    [positivity-preserving adaptive Runge–Kutta](/methods/positivity-preserving-adaptive-runge-kutta.md).
  * **Updated:** [SSP Runge–Kutta](/methods/ssp-runge-kutta.md),
    [SSP order barriers](/results/ssp-order-barriers.md),
    [positivity preservation](/properties/positivity-preserving.md),
    [TVD](/properties/total-variation-diminishing.md),
    [isentropic vortex](/benchmarks/isentropic-vortex.md),
    [Sod](/benchmarks/sod-shock-tube.md),
    [Shu–Osher problem](/benchmarks/shu-osher-problem.md) and
    [interacting blast waves](/benchmarks/interacting-blast-waves.md), plus the
    root index.
  * **Clarifications, not contradictions.**
    * The SSP page's "the methods preserve … entropy inequalities" holds
      only when forward Euler satisfies the inequality; for an
      entropy-conservative semi-discretization it does not, and Ranocha et
      al. show SSP methods changing the entropy. Recorded as a qualifier.
    * The barrier page's "best two-register third-order method found has
      $\mathcal C = 0.32$" was re-read in Gottlieb, Shu & Tadmor §4.2. It
      concerns the Williamson 2N form; SSP(4,3) reaches $\mathcal C = 2$ in
      two registers in the 2N\* Shu–Osher form (Higueras & Roldán).
    * The barrier page's two-step second-order SSP value $1/2$ needs a
      negative coefficient ($b_2 = -2/5$, checked against Gottlieb, Shu &
      Tadmor's Proposition 5.2), consistent with Lenferink's bound.
    * Two reasons for multistep methods with positivity limiters (unknown
      stage wave speeds; order reduction of Runge–Kutta with the limiter)
      are recorded side by side.
  * **Notation:** new registry section "Butcher form, step-size control,
    relaxation and multistep methods" ($\mathsf a_{ij}$, $\mathsf b_j$,
    $\mathsf c_i$, $Y_i$, $p_{\mathrm t}$, $R_{\mathrm{st}}$,
    $\mathcal C_{\mathrm{eff}}$, $\mathcal C_{\mathrm{obs}}$,
    $\mathrm{err}^{n+1}$, $\beta^{\mathrm c}$, $U$, $\mathcal S$,
    $\gamma^n_{\mathrm R}$, $\Psi^n$, $\Omega_{\Delta t}$).
  * **Bibliography:** 216 references merged (1957 → 2114 entries, 157
    new). Resolutions:
    * the ingested SISC paper owns `ranocha-2020`, and the other Ranocha
      2020 works take `-b` (Numer. Math.), `-c` (J. Sci. Comput.) and `-d`
      (Comput. Math. Appl.);
    * Del Rey Fernández, printed "Fernández", is keyed
      `delreyfernandez-*`;
    * Kennedy & Carpenter's NASA TM 109112, printed with the authors
      reversed, folds into `carpenter-1994`;
    * Titarev & Toro printed 2014 is `titarev-2004`;
    * Shu's ICASE report is `shu-1998`, with a note;
    * Tadmor (1987) has two DOIs, of which the JSTOR one redirects to the
      AMS one (doi.org, checked);
    * a PETSc manual revision (`balay-2020`) and Lenferink's 1991 implicit
      paper are kept distinct from their near-namesakes.
    `--dupes` and the fuzzy-title sweep show only edition pairs (Butcher
    2008/2016, Hairer 1993/2008), which are kept.
  * **Runge (1895) has no reference list** (no bibliography, no
    footnotes), so nothing was merged for it. The linter's pending
    warning for `runge-1895` is expected. It cannot be cleared without
    inventing a citation; a tool-level "no references" marker is a
    decision for the human.

* **Deep lint (77 ingestions; the pages of batches 7 and 8).** Two
  read-only auditors re-read 46 concept pages and 15 Source pages against
  [notation](/notation.md); the compiler applied the fixes.
  * **Corrections to batch-8 text.**
    * The HLLE `Contradictions` entry on
      [approximate Riemann solvers](/methods/approximate-riemann-solvers.md)
      said Xie et al. give no 2D HLLE run. They do (a flat plate and
      Elling's test), with smearing and no carbuncle. The entry now says so
      and adds Navas-Montilla & Murillo's HLLS evidence; the status stays
      open.
    * [Numerical shock instability](/definitions/numerical-shock-instability.md)
      no longer cites Xie et al. §6 for HLLE's robustness.
    * [HLLEM](/methods/hllem-riemann-solver.md) now writes the clipped
      speeds as $S_L^-$, $S_R^+$ and states the condition under which
      $\delta_p$ reduces to Einfeldt's form.
  * **A false gloss fixed** on [Zhang (2017)](/sources/zhang-2017.md): the
    Lemma 6 root is $(\gamma-1)\sqrt{e/2}$, below $c$, not equal to it.
  * **Three contradictions recorded that were stated only in prose**, all
    open:
    * CT against cleaning robustness, on [GLM cleaning](/methods/hyperbolic-divergence-cleaning.md)
      (pointer from [CT](/methods/constrained-transport.md));
    * positivity-limited DG on [Sedov](/benchmarks/sedov-blast-wave.md);
    * the Picard iteration count on [ADER](/methods/ader.md).
  * **Notation drift fixed:**
    * rotation angles were written as $\alpha$, $\gamma$ and $\theta$ (now
      $\theta_{\mathrm{rot}}$, $\phi_{\mathrm{rot}}$), and radii as $r$
      (now $\varrho$);
    * $u$ was used as a velocity on seven pages (now $v_x$ or
      $\vert\mathbf v\vert$);
    * $M$ and $m$ were used as lower bounds;
    * a bare source $s(u)$, a triangle written $K$, $e_i$, and the modal
      derivatives of ADER;
    * the PPM parabola variable ($\xi$ is now the cell coordinate
      $\zeta$) and the MC slope.
    * Registry section "Deep-lint additions".
  * **Batch-7 audit lists completed** on four Source pages (balsara-2017-d,
    derigs-2018, balsara-2001, mignone-2010-b).
  * **Tags merged:** steady-state→steady, spectral-analysis→spectral-resolution,
    shock-tube→riemann-problem, nonlinear-stability→stability,
    entropy-stable→entropy, balance-law→source-terms,
    preconditioning→low-mach. Missing tags added (glm, hllem,
    shock-instability).
  * **Left for later, flagged for human review:**
    * whether Harten et al. (1987) put Lax's problem in Figs. 11–15 or
      12–16;
    * two pages give the label "Ryu–Jones 1a/2a" to different problems;
    * the angle conventions on the Alfvén-wave page;
    * whether Derigs et al.'s cleaning speed bears on the open cleaning-speed
      entry (needs a PDF check);
    * candidate pages: a flat-plate boundary-layer benchmark (3 sources), a
      Kelvin–Helmholtz benchmark and an AUSM-family page;
    * prose Unicode ε and plasma β, and the remaining unregistered set-up
      constants.

* **Batch 8: Riemann solvers and shock anomalies from the ADAM paper
  collection** (8 sources). The user assigned this class of the ADAM
  collection to this bundle (2026-10-12). The bundle scope gains
  Riemann-solver design as it bears on capturing schemes: shock
  instabilities and their cures, HLLEM, low-Mach fluxes and
  well-balancing (bundle law). Five of the files came from fresh downloads
  (the collection held HTML error pages): arXiv for Xie et al.,
  institutional repositories for Dumbser & Balsara, Navas-Montilla &
  Murillo and Kitamura & Shima, and arXiv for Simon & Mandal (2019). The
  other three were copied from the collection.
  * **Two identity corrections.** The collection's "simon-2019" file
    (arXiv:1806.03187) is Simon & Mandal's HLLEM paper (IJNMF 89:533), not
    the JCP 378:477 HLLC paper its DOI names; the arXiv record carries the
    wrong DOI. Both are ingested: the HLLC preprint (arXiv:1803.04922),
    fetched separately, as `simon-2019`, and the HLLEM paper as
    `simon-2019-b`. The collection's "samala-2016" is arXiv:1611.06755,
    already ingested as [Rathan & Naga Raju (2017)](/sources/rathan-2017.md),
    so it was dropped.
  * Ingested [Simon & Mandal (2019)](/sources/simon-2019.md),
    [Simon & Mandal (2019b)](/sources/simon-2019-b.md),
    [Miczek et al. (2015)](/sources/miczek-2015.md),
    [Edelmann et al. (2021)](/sources/edelmann-2021.md),
    [Xie et al. (2021)](/sources/xie-2021.md),
    [Dumbser & Balsara (2016)](/sources/dumbser-2016.md),
    [Navas-Montilla & Murillo (2019)](/sources/navasmontilla-2019.md) and
    [Kitamura & Shima (2019)](/sources/kitamura-2019.md). Every one is a
    preprint or author manuscript; each Source page records which. None
    uses a reconstruction above second order. Edelmann et al. contains no
    shocks at all, and its link to this bundle is flux design.
  * Created:
    * [Numerical shock instability](/definitions/numerical-shock-instability.md)
      and the [slowly moving shock anomaly](/definitions/slowly-moving-shock-anomaly.md);
    * [Cures for numerical shock instability](/methods/shock-instability-cures.md),
      [HLLEM (HLLI) Riemann solver](/methods/hllem-riemann-solver.md) and
      [low-Mach-number fluxes](/methods/low-mach-number-fluxes.md);
    * [Well-balanced schemes](/properties/well-balanced.md);
    * benchmarks: [Quirk's odd–even test](/benchmarks/quirk-odd-even-test.md),
      [hypersonic blunt body](/benchmarks/hypersonic-blunt-body.md) and
      [stationary normal shock](/benchmarks/stationary-normal-shock.md).
  * [Approximate Riemann solvers](/methods/approximate-riemann-solvers.md):
    a batch-8 block, and a **new open `Contradictions` entry** on whether
    HLLE is carbuncle-free. Balsara (2004) and Simon & Mandal say yes;
    Kitamura & Shima, and Xie et al.'s 1D steady shock, say no. The block
    records that Dumbser & Balsara (2016) name the solver HLLEM, with HLLI
    as an alias, and do not mention LLFI. The bundle's "HLLI / LLFI
    (Dumbser–Balsara)" bullet therefore rests on Balsara et al. (2025) for
    LLFI.
  * Batch-8 blocks on [double Mach reflection](/benchmarks/double-mach-reflection.md),
    [forward step](/benchmarks/forward-facing-step.md),
    [shock diffraction](/benchmarks/shock-diffraction.md) (description
    widened to the instability use), [double rarefaction](/benchmarks/double-rarefaction.md),
    [Sod](/benchmarks/sod-shock-tube.md), [Brio–Wu](/benchmarks/brio-wu-shock-tube.md)
    and [supersonic cylinder](/benchmarks/supersonic-cylinder-flow.md)
    (a pointer to the different Mach 20 test).
  * Both Simon & Mandal papers print the double Mach reflection end time as
    $t = 0.02$. It is recorded as printed and flagged, not corrected.
  * [Notation registry](/notation.md): new section "Riemann-solver design,
    shock instability, low Mach and well-balancing":
    * $u^{\mathrm{HLL}}_*$, $u^{\mathrm{HLLC}}_{*L,R}$, $S_L^-$, $S_R^+$,
      $\mathbf d^{\mathrm{HLL}}$, $\delta_p$, $\mathcal I$, $v_n$, $v_t$,
      $\Theta_{i+1/2}$;
    * $S^{\mathrm w}_{L,R}$, $\alpha_{\mathrm{SWM}}$, $\epsilon_{\mathrm{SWM}}$,
      $\omega_{\mathrm p}$, $\varphi_{\mathrm p}$, $\nu_y$;
    * $\mathrm{Ma}$, $\mathrm{Ma}_r$, $\mathrm{Ma}_{\mathrm{cut}}$,
      $M_{\mathrm{prop}}$, $M_{\mathrm{sig}}$, $\epsilon_{\mathrm{sh}}$,
      $\epsilon_{\mathrm g}$, $P_{\mathrm{pc}}$, $\mu_{\mathrm{pc}}$,
      $\delta_{\mathrm{pc}}$;
    * $\mathbf s(u)$, $u^{\mathrm{eq}}$, $\varphi_{\mathrm g}$, $\mathbf g$.
  * **Bibliography.** 436 references merged with `tools/bib_merge.py`,
    using the vol:page resolver and reviewed overrides:
    * `kappeli-2016` (A&A 587:A94 = 587:94) and `toro-2009` (3rd ed.) kept
      on their existing keys;
    * `zhang-2016-b` (Comput. Fluids 134:11) and `zhang-2017-b` (IJNMF
      84:135), so neither lands on an unrelated key, `zhang-2017` being the
      ingested source;
    * Edelmann et al.'s "accepted in CiCP" Berberich 2020 onto
      `berberich-2021` (Crossref, same four authors), with the thesis as
      `berberich-2021-b` and the Comput. Fluids paper as `berberich-2021-c`;
    * this last one was first wrongly merged into the thesis, caught by a
      per-fragment collision check and redone from the pre-batch file;
    * 15 reviewed silences of distinct pairs (FLAGS 0); `xie-2021` merged
      first so that `simon-2019` lands in its published form.
    * **Closing sweeps.** `--dupes` folded two first-author spelling
      variants (`pandolfini-2001` into `pandolfi-2001`, `gressiera-2000`
      into `gressier-2000`). The fuzzy-title sweep left distinct editions,
      a reprint and a conference/journal pair apart.
    * 1707 → 1957 entries.

## 2026-10-09

* **Batch 7: gap closure against the ADAM paper collection** (7 sources).
  A cross-check of the ADAM bibliography's numerics and MHD papers against
  this bundle found these missing. Archive copies were added: four from the
  div-free-amr archive (D17), Ryu & Jones from the ADAM collection, and two
  downloaded because the collection held HTML error pages in their place
  (Zhang 2017 from the author's page; Balsara 2017 from NSF PAR).
  * Ingested [Ryu & Jones (1995)](/sources/ryu-1995.md),
    [Balsara (2001)](/sources/balsara-2001.md),
    [Mignone & Tzeferacos (2010)](/sources/mignone-2010-b.md),
    [Zhang (2017)](/sources/zhang-2017.md),
    [Balsara (2017)](/sources/balsara-2017-d.md) (213-page review, whole
    text read), [Derigs et al. (2018)](/sources/derigs-2018.md) and
    [Tomida et al. (2026)](/sources/tomida-2026.md). Two other "missing"
    papers were already ingested under their journal DOIs
    ([Guo et al. (2014)](/sources/guo-2014.md), [Rathan & Naga Raju (2017)](/sources/rathan-2017.md)).
  * Created [Ryu–Jones and Dai–Woodward MHD shock tubes](/benchmarks/ryu-jones-shock-tubes.md).
  * Rewrote [Hyperbolic (GLM) divergence cleaning](/methods/hyperbolic-divergence-cleaning.md):
    CTU-GLM and the origin of $\alpha_p$, EGLM, the entropy-consistent
    system, the consistency conditions on the cleaning parameters, AMR, and a
    **new open `Contradictions` entry**: should the cleaning speed follow the
    time step (Mignone et al. against Tomida et al.)?
  * Corrected the attribution of the second-order divergence-free
    reconstruction formulas on
    [divergence-free reconstruction](/methods/divergence-free-reconstruction.md):
    they first appear in Balsara (2001), not (2004); added its AMR section.
  * Added "Later uses (batch 7)" blocks to 31 pages: CT, high-order AMR,
    positivity, scaling limiter, WENO-limited DG, characteristic
    decomposition, Riemann solvers, ADER, PPM, WENO, SSP-RK, subcell
    limiting, TVD, PLUTO and 17 benchmarks. Flagged for human review:
    [Sedov](/benchmarks/sedov-blast-wave.md), where Zhang (2017) runs DG
    with only the positivity limiter to completion against an earlier
    "blows up" statement; and an attribution tension on the ADER-CG
    iteration count ([ADER](/methods/ader.md)).
  * [Notation registry](/notation.md): new section "Cleaning parameters,
    MHD eigensystems and viscous positivity" ($L_{\mathrm{GLM}}$, $C_r$,
    $\hat\psi_{\mathrm{GLM}}$, $\alpha_f$, $\alpha_s$, $B_\perp$,
    $\mathbf f^{\mathrm v}$, $\boldsymbol\tau$, $\mathbf q$, $\beta^{\mathrm v}_{i+1/2}$,
    $\theta_e$, $\hat f^{\mathrm{EC}}$, $\hat f^{\mathrm{ES}}$).
  * Bibliography: 585 references merged with `tools/bib_merge.py`, using
    the vol:page resolver, nine manual overrides and 11 reviewed silences of
    distinct pairs, plus one temporary silence for the Kurganov fold (FLAGS 0); seed entries for derigs-2018 and tomida-2026. Folds:
    `harten-1983-b` into `harten-1983` (balsara-2001 prints the same
    misprinted venue with the title, which settles the open identity), the
    UCLA report `kurganov-2001` into `kurganov-2000`, and, from the closing
    `--dupes` and fuzzy-title sweeps, five spelling or author-order variants
    and `deng-2005` into `deng-2000`. Crossref-checked: Antón et al. 2010
    (ApJS 188:1, printed 187:1) and Ha et al. 2005 (J. Sci. Comput. 24:29).
    `dai-1994` keeps ryu-1995's title-less "in press" citation by inference,
    recorded in its note. 1494 → 1707 entries.

## 2026-10-08

* **Human review of batch 6** (fiat decisions, recorded with
  `status: hypothesis` attribution):
  * [Constrained transport](/methods/constrained-transport.md): the Yee-mesh
    contradiction (Balsara & Kim against Christlieb et al.) is *closed by
    human fiat*. Both are reasonable, for different discrete divergences,
    and both designs are kept.
  * [Self-similarity](/properties/self-similarity.md): human note that ε is
    not a non-dimensional parameter and that its mesh and flow dependences
    are a real concern.

* **Batch 6 (12 sources, the last of the archive), ingested autonomously on
  user instruction** and staged as one unit:
  [Balsara (2004)](/sources/balsara-2004.md),
  [Balsara (2009b)](/sources/balsara-2009-b.md),
  [Mignone, Tzeferacos & Bodo (2010)](/sources/mignone-2010.md),
  [Christlieb, Rossmanith & Tang (2014)](/sources/christlieb-2014.md),
  [Balsara & Kim (2016)](/sources/balsara-2016-b.md),
  [Balsara et al. (2023)](/sources/balsara-2023.md),
  [Seo & Ryu (2023)](/sources/seo-2023.md),
  [Berta et al. (2024)](/sources/berta-2024.md),
  [Ding & Wu (2024)](/sources/ding-2024.md),
  [Bernardini et al. (2021)](/sources/bernardini-2021.md),
  [Shu (2009)](/sources/shu-2009.md),
  [Shu (2020)](/sources/shu-2020.md).
  All 62 archived PDFs are now ingested. Papers were read by parallel
  subagents into scratch notes and reference fragments; the compiler wrote
  every page from those notes.
  * **Created** 11 concept pages:
    * methods: divergence-free reconstruction, hyperbolic (GLM) divergence
      cleaning, edge-centred curl-preserving reconstruction, negative
      linear weights;
    * property: self-similarity;
    * benchmarks: circularly polarized Alfvén waves, field-loop
      advection, grid-oblique MHD shock tubes;
    * software (the folder's first pages): STREAmS, HOW-MHD, PLUTO.
  * **Updated**:
    * methods: constrained transport (primary source for the unstaggered
      design, new sections on fourth-order upwind CT, staggered FD-CT from
      WENO fluxes and projection of reconstructed traces), fourth-order
      finite volume (pointwise reconstruction), WENO, ENO, WENO-AO,
      WENO-Z, mapped WENO, central WENO, WENO-limited DG, MP limiting,
      energy-stable WENO, hybrid compact-WENO, PPM, ADER, Lax–Wendroff,
      Riemann solvers, characteristic decomposition, SSP Runge–Kutta,
      conservative FD, FV reconstruction, alternative FD-WENO,
      polynomial WENO, inverse Lax–Wendroff, scaling limiter;
    * definition: smoothness indicator; result: weight accuracy
      conditions;
    * properties: positivity preservation, accuracy at critical points;
    * benchmarks: Orszag–Tang, rotor, blast, shock–cloud, Brio–Wu,
      high-Mach jet, shock–vortex, isentropic vortex (MHD and relativistic
      variants);
    * the root reading guide: items 3, 9, a new item 12 (codes), 13.
  * **Contradictions.**
    * *Opened* on constrained transport: Balsara and Kim state that
      divergence-free MHD "requires" a Yee mesh; Christlieb et al.'s
      unstaggered CT keeps its central discrete divergence exactly zero.
      The compiler notes that the two use different discrete divergences.
    * *Open, new evidence:* first-order Lax–Friedrichs MHD positivity.
      Ding and Wu report a proof by Wu (2018), conditional on a discrete
      divergence-free property. This is secondhand; Wu (2018) is the
      decisive ingestion target.
    * *Closed, later position recorded:* critical points. Shu (2020) still
      calls the Jiang–Shu proof valid but concedes the degeneracy for some
      extrema, which he says needs ε of $10^{-10}$ or smaller; the closure
      stands.
    * *Open, unchanged:* WENO-ZQ non-oscillation (Shu 2020 runs no tests).
  * **Kept inline**: $K$ against $K + 1$ ADER predictor iterations; the
    CT resistivity coefficient (about 0.01 in 2016, 0.02–0.2 in 2014, with
    different integrators); global against local Lax–Friedrichs for MHD
    (2014 found no difference); Shu's view that $\varepsilon = 10^{-6}$ is
    legitimate design, against Henrick et al.'s "masking"; Shu's
    self-similarity principle against mesh-dependent ε (a design-principle
    conflict); the parametric-instability statements of the two
    torsional-wave papers.
  * **Recorded as printed**: Balsara (2004) labels the explicit midpoint
    rule "TVD … Heun"; Balsara and Kim's Tables 3 and 4 are identical;
    Balsara (2009b) labels RK tables "ADER"; Seo and Ryu's eq. 47 swaps the
    blast pressures; Shu (2020) calls $10^{-12}$ "close to machine zero".
  * **Registry extensions** ([notation](/notation.md)): $\psi$ (in use since
    batch 3, now registered), $\psi_{\mathrm{GLM}}$, $c_h$, $c_p$,
    $\alpha_p$, $c_f$, $c_A$, $c_s$, $\hat B_{x,\mathbf m}$, $f^{**}_x$,
    $A^{\mathrm{DDF}}_x$, $\rho e(u)$, $\mathbf J$, $\boldsymbol\Omega$.
  * **Bibliography**: 1086 printed references merged with 0 flags under
    155 scoped aliases, 41 checked silences, 21 notes and 3 field fixes;
    1003 → 1494 entries. Many citing lists number same-author-year works in
    printed order, so their `-b`/`-c` suffixes swap against the master; a
    resolver matched each fragment entry to an existing work by printed
    vol:page or near-identical title (same surname stem), allocated fresh
    suffixes otherwise, and every match and allocation was reviewed. Twelve
    manual overrides fix resolver errors or settle identities (e.g. chou-2006/2007 and
    xing-2006-b/-c are distinct works).
    * Same-key venue check: all mismatches explained (Brackbill & Barnes
      35:462 for 426; Colella–Sekora vol. 277 for 227; Helzel et al.
      227:9527 for 230:3803, Crossref; SIAM page B1302).
    * Field fixes: Stone & Norman 80:791 is ApJS (Crossref); Wu & Shu's
      SIAM page B1302; MHDCLAW's year is the citing date.
  * **Closing sweeps (final batch, whole corpus).** `--dupes` found three
    spelling variants (Del Zanna printed "Zanna", Merriman printed
    "Merryman", Friedrich printed "Friedrichs"), folded. The fuzzy-title
    and venue sweeps found two misprinted citations (Roe's 1981 paper with
    Sod's venue, now on roe-1981; Mock & Lax with reversed authors) and
    three report or submitted versions of published papers, folded into
    them: jiang-1997-b into jiang-2000, powell-2009 into powell-1994,
    xiong-2013 into xiong-2016. One citation stays undecided (pao-1981-b
    carries Meadows et al.'s title). Edition pairs (Toro 1997/2009) and
    conference/journal pairs (Aftosmis 1997/1998) stay separate.
  * **Deep lint (62 ingestions, corpus complete)**: four registry
    collisions in the new text fixed ($\gamma$ for the Lorentz factor,
    $\eta$ and $\nu$ for a flattener and a resistivity coefficient); tag
    `curvilinear` merged into `mapped-grid`; the unregistered gauge scalar
    $\psi$ registered; contradiction entries reviewed as above.

* **Batch 5 (10 sources), ingested autonomously on user instruction** and
  staged as one unit: [Jiang & Wu (1999)](/sources/jiang-1999.md),
  [McCorquodale & Colella (2011)](/sources/mccorquodale-2011.md),
  [Chen, Tóth & Gombosi (2016)](/sources/chen-2016.md),
  [Owen, Guzik & Gao (2018)](/sources/owen-2018.md),
  [Wang et al. (2025)](/sources/wang-2025.md),
  [Ding, Shu & Zhang (2020)](/sources/ding-2020.md),
  [Lu et al. (2021)](/sources/lu-2021.md),
  [Liu et al. (2022)](/sources/liu-2022.md),
  [Liu et al. (2023)](/sources/liu-2023.md),
  [Liu et al. (2025)](/sources/liu-2025.md).
  Papers were read by parallel subagents into scratch notes and reference
  fragments; every page was written by the compiler from those notes.
  * **Created** 5 concept pages:
    * method: fourth-order finite volume with average–point conversions;
    * property: free-stream preservation on curvilinear grids;
    * benchmarks: Brio–Wu MHD shock tube, supersonic flow past a
      cylinder, shock-driven cylinder lift-off.
  * **Updated**:
    * methods: inverse Lax–Wendroff (new sections on sign-changing wind,
      conservation, moving boundaries, interfaces between two media),
      high-order AMR (new section on block-structured hierarchies with
      Runge–Kutta subcycling; the $r_{\mathrm{AMR}} \ge K$ rule now
      attributed to the tree design), weighted extrapolation (new section
      on multi-resolution WENO extrapolation), constrained transport (new
      section on projection), WENO, characteristic decomposition,
      conservative finite difference, alternative FD-WENO, MP limiting,
      PPM, finite-volume reconstruction (the Gauss-quadrature sentence
      qualified at fourth order), SSP Runge–Kutta;
    * property: accuracy at critical points;
    * benchmarks: Orszag–Tang, double Mach reflection, interacting blast
      waves, isentropic vortex, Sod, Lax, Shu–Osher, 2D Riemann problems;
    * the root reading guide: items 8, 9, 11 and 12.
  * **Contradictions**: none opened. Kept inline as design trade-offs or
    scope differences:
    * Chen et al. omit refluxing because it costs FD its order, and Wang
      et al. reflux anyway for robustness and accept second-order
      conservation error. Both report the same order effect (AMR page).
    * Lu et al. (2021) take only $u^{*(0)}$ from the data, below the SILW
      threshold; the authors flag stability above fifth order (ILW page).
    * Liu et al. (2025) analyse stability only at the DG solid's Courant
      number, far below the fluid scheme's limit (ILW page).
    * Owen et al. and Chen et al. run fourth and fifth order with
      $r_{\mathrm{AMR}} = 2$, outside the tree rule $r_{\mathrm{AMR}} \ge K$
      (AMR page).
  * **Recorded as printed** (internal inconsistencies of single sources):
    Ding et al.'s Example 5 exact solution does not satisfy its PDE; Wang
    et al. call their prolongation fourth order and their restriction fifth
    order, where the coefficients give sixth (compiler's check), and print
    12/32 for 21/32; Liu et al. (2025) eq. 4.1 has a sign that their own
    eigenvectors contradict; Jiang and Wu write $B_x^2 + B_y^2$ for
    $B_y^2 + B_z^2$ once.
  * **Registry extensions** ([notation](/notation.md)): $c$, $T$, $T_b$,
    $\Phi$, $f^{*(k)}$, $f_{-\varsigma}$, $\varpi_j$, $\tilde{\mathcal M}$,
    $\hat f^{\mathrm{tot}}_{i+1/2}$, $\hat f^{\mathrm R}_{i+1/2}$, $\dot a$,
    $\epsilon_{\mathrm{ILW}}$, $\mathbf X$, $\mathcal J$, $\tilde m^a_b$,
    $\tilde f^a$, $\mathbf e_d$, $\Delta_h$, $\Delta^\perp_h$, $\mathbf W$,
    $\langle w\rangle_i$, $\langle w\rangle_{i+1/2}$, $C_2$, $C_3$, $\chi$,
    $k_m$, $M_s$, $\mathrm{Re}$, $\mathrm{Pr}$. Collisions avoided: Ding
    et al.'s quadrature weights $\omega_j$ (now $\varpi_j$), Liu et al.'s
    swapped $\epsilon$/$\mu$, the computational coordinates $\xi, \eta, \zeta$
    (now $X^a$), McCorquodale and Colella's flattening coefficient (1 means
    none, the opposite of $\phi_i$).
  * **Bibliography**: 351 printed references (348 fragment entries, after
    three repeats within Wang et al.'s list) merged with 0 flags, under 21
    scoped aliases, 3 checked silences, 14 notes and 4 field fixes;
    845 → 1003 entries.
    * Same-key venue check: all mismatches explained. Two master entries
      were wrong and are fixed against Crossref: Roe & Balsara (1996) is in
      SIAM J. Appl. Math., not SIAM J. Numer. Anal.; Peskin (2002) starts
      at Acta Numer. 11:479, not 11:1. Berger & Colella's first page
      printed as 67 by Chen et al. is a misprint (Crossref: 64).
      Jeffrey & Taniuti's second author is T., not A.
    * Identities settled: Jiang, Shu & Zhang's free-stream report is the
      published jiang-2014; Zhang, Johansen & Colella's preprint is
      SISC 34:B179 (zhang-2012-c); the Brown preprint cited by Liu et al.
      (2022) is liu-2023; "Vanna" is De Vanna (devanna-2020); JCAM 400 is
      the 2022 issue (li-2022).
    * Closing sweeps: `--dupes` found one cross-stem pair (the De Vanna
      spelling, folded); the fuzzy-title sweep found the two editions of the
      Chombo design document (2009 and 2014, kept separate with notes);
      the venue sweep found no duplicates.
  * **Deep lint (50 ingestions)**: no notation drift in the batch-5 pages
    and no paper-native symbols in concept pages. Tag synonyms normalized:
    `viscous` → `navier-stokes`, `runge-kutta` → `time-discretization`
    (including gottlieb-2001 from batch 3), `characteristic-decomposition`
    → `eigenvectors`, `monotonicity-preserving` → `monotonicity`. The four
    `Contradictions` entries (two open, two closed) have no new evidence.

* **Batch 4 (10 sources), ingested autonomously on user instruction** and
  staged as one unit: [Qiu & Shu (2005)](/sources/qiu-2005.md),
  [Dumbser & Käser (2007)](/sources/dumbser-2007.md),
  [Balsara et al. (2009)](/sources/balsara-2009.md),
  [Dumbser et al. (2013)](/sources/dumbser-2013.md),
  [Dumbser et al. (2014)](/sources/dumbser-2014.md),
  [Zanotti et al. (2015)](/sources/zanotti-2015.md),
  [Fisher et al. (2011)](/sources/fisher-2011.md),
  [Baeza, Mulet & Zorío (2016)](/sources/baeza-2016.md),
  [Li, Shu & Zhang (2016)](/sources/li-2016.md),
  [Lu et al. (2016)](/sources/lu-2016.md).
  * **Created** 10 concept pages:
    * methods: ADER, polynomial WENO, WENO limiters for DG, a posteriori
      subcell limiting (MOOD), high-order AMR, inverse Lax–Wendroff,
      weighted extrapolation, energy-stable WENO;
    * benchmarks: 2D Riemann problems, cylindrical and spherical explosion.
  * **Updated**:
    * methods: WENO, finite-volume reconstruction, Lax–Wendroff (Taylor),
      SSP Runge–Kutta, constrained transport (new section on staggered
      divergence-free reconstruction with ADER, and on GLM cleaning),
      approximate Riemann solvers, WENO-Z, conservative finite difference,
      characteristic decomposition;
    * definition: smoothness indicator;
    * result: SSP order barriers;
    * properties: positivity preservation, accuracy at critical points;
    * benchmarks: interacting blast waves, Shu–Osher, DMR (including a
      triangle-ramp variant), forward step, Lax, Sod, isentropic vortex,
      Orszag–Tang, rotor, MHD blast, shock–vortex, composite profile;
    * the root reading guide: new items 10 (limiting high-order DG) and
      11 (boundaries and adaptive meshes).
  * **Contradictions**: none opened. Kept inline as scope, parameter or
    attribution differences:
    * Li et al.'s 1D stability of outflow Lagrange extrapolation, against
      Baeza et al.'s mild instability of Lagrange extrapolation on complex
      2D domains (ILW page);
    * Zanotti et al. attribute $\delta_{\mathrm{DMP}} = \max(\delta_0, \dots)$
      to Dumbser et al. (2014), whose arXiv version read here has no
      $\delta_0$ (subcell-limiting page);
    * different polynomial-WENO parameters across papers
      ($d_{\mathrm c} = 10^3$, 100 or $10^5$; $q = 4$ or 8);
    * different rotor variants (taper, $\gamma$).
  * **Flagged inside one source**: Fisher et al. require
    $O(h^3) \le \varepsilon \le O(h^2)$ for design order at critical points
    but prescribe $\varepsilon \propto h^4$ in the implementation recipe
    (energy-stable WENO page). Also recorded as printed:
    * Dumbser et al. (2014) print the Shu–Osher data as $\sin(5\pi x)$ and
      $t = 0.18$;
    * Zanotti et al. give the 3D explosion degree as 3 in the text and 5
      in the caption.
  * **Agreement noted**: Li et al.'s SSP-RK3 limits for orders 5–13
    (1.43 to 0.99) match Balsara and Shu's range.
  * **Registry extensions** ([notation](/notation.md)):
    * modal and DG: $\zeta$, $P_l(\zeta)$, $\hat u^{(l)}_i$;
    * polynomial WENO: $d_{\mathrm c}$, $\mathsf B$;
    * one-step schemes: $u^{\mathrm p}_i$;
    * DG limiting: $\mathcal{B}_i$, $N_{\mathrm s}$, $\bar v_{i,m}$, $\Pi$,
      $\mathcal R$, $\delta_{\mathrm{DMP}}$ (with $\delta_0$,
      $\epsilon_{\mathrm{DMP}}$), $V_i$, $M$, $\operatorname{minmod}_M$,
      $x_G$, $w_G$;
    * boundaries: $g(t)$, $C_a$, $u^{*(k)}$, $n_{\mathrm b}$,
      $k_{\mathrm{ILW}}$, $\mu$, $\theta_{\mathrm{ILW}}$, $\varsigma$,
      $x_N$, $e_j$, $\omega^{\mathrm{ext}}_k$, $x^{\mathrm g}$,
      $\breve u_k$, $\lambda_{\mathrm{UW}}$;
    * summation by parts: $\mathsf P$, $\mathsf Q$, $\mathsf D$;
    * time stepping: $\nu_{\max}$;
    * AMR: $r_{\mathrm{AMR}}$, $N_{\mathrm{lev}}$;
    * the GP amplitude $\Sigma^2$, which was used on the GP-WENO page but
      unregistered.
  * **Bibliography**: 10 fragments (575 printed references) merged with
    `tools/bib_merge.py`. The resolutions module had 63 scoped aliases, 10
    verified silences and 13 notes; the merge ran to FLAGS: 0. The record
    grew from 597 to 845 works. The alias families: Qiu & Shu 2004–2005,
    Dumbser 2005–2014, the Balsara pairs, and the Cockburn and Carpenter
    pairs.
  * **Master renames**, done before the merge (pre-merge copy kept in the
    session scratchpad):
    * `qiu-2005` → `qiu-2005-b` (the CMAME Lax–Wendroff DG paper), so the
      ingested SISC paper takes the bare key;
    * `friedrichs-1998` → `friedrich-1998` (Crossref: Oliver Friedrich);
    * `berger-1990` → `berger-1989` (Crossref: JCP 82 is the May 1989 issue).
  * **Identity checks on Crossref**:
    * Hermite WENO I is JCP 193 (2004): `qiu-2004`;
    * JCP 248:200 is Zhu, Zhong, Shu & Qiu, printed with scrambled authors:
      `zhu-2013-b`;
    * Abgrall is JCP 114:45; the citing lists misprint 144.
  * **New check — same-key venue comparison.** `bib_merge` flags a same-key
    conflict only for *dissimilar* titles, so near-identical titles merge
    silently. Comparing the printed vol:page of every same-key merge found:
    * in batch 4, swapped Cockburn & Shu 1989 parts II/III in three lists,
      a second van Leer 1979 print landing on the TICOM proceedings entry,
      and Schulz-Rinne's two 1993 papers;
    * run retroactively over batches 1–3, two citations attached to the
      wrong work: castro-2011's Yamaleev & Carpenter JCP 228:3025, from
      batch 2; and zhang-2012's Cockburn et al. JCP 84:90 (part III), from
      batch 3. Both are moved, with notes;
    * three printed misprints, now noted.

    The check is not part of `bib_merge` yet.
  * **Closing sweeps**:
    * `--dupes`: one same-stem group, `yang-2009` / `yang-2009-b` (AIAA
      paper vs journal paper, distinct);
    * venue sweep: one real duplicate, `filbert-2013` folded into
      `filbet-2013`;
    * fuzzy-title sweep: only known distinct works.
  * **Versions read**:
    * `dumbser-2013` as arXiv:1212.3585v3;
    * `dumbser-2014` as arXiv:1406.7416v3 and `zanotti-2015` as
      arXiv:1412.0081v2, despite their journal-style filenames;
    * `baeza-2016` as the accepted manuscript (arXiv:2501.17106v1).

    All are checked on Crossref against the published versions.
  * **Deep lint** (due at 40 ingestions; whole bundle):
    * no $\Delta x$ or $\epsilon$ drift left in concept pages;
    * the new ghost index (was $p$, now $\varsigma$), the plasma beta, the
      CFL symbols and the extrapolation recurrence (was $u^{(k)}$, which
      collides with RK stages) were rewritten into registry notation;
    * a GP amplitude clash was resolved: the oscillation-indicator matrix
      became $\mathsf B$;
    * tags: no synonyms found (`spectral-analysis` and
      `spectral-resolution` are distinct);
    * contradictions: the two closed entries still hold; the open WENO-ZQ
      and MHD-positivity entries have no new evidence;
    * the retroactive bibliography venue check above.

* **Batch 3 (10 sources), ingested autonomously on user instruction** and
  staged as one unit: [Gottlieb, Shu & Tadmor (2001)](/sources/gottlieb-2001.md),
  [Titarev & Toro (2004)](/sources/titarev-2004.md),
  [Zhang & Shu (2010)](/sources/zhang-2010.md),
  [Zhang & Shu (2012)](/sources/zhang-2012.md),
  [Hu, Adams & Shu (2013)](/sources/hu-2013.md),
  [Guo, Xiong & Shi (2014)](/sources/guo-2014.md),
  [Christlieb et al. (2016)](/sources/christlieb-2016.md),
  [Reyes et al. (2018)](/sources/reyes-2018.md),
  [Balsara, Bhoriya, Shu & Kumar (2025)](/sources/balsara-2025.md),
  [Balsara, Bhoriya & Shu (2026)](/sources/balsara-2026.md).
  * **Created** 20 concept pages:
    * result: SSP order barriers;
    * property: positivity preservation;
    * methods: scaling and flux positivity limiters, compact-reconstruction
      WENO, GP-WENO, alternative finite-difference WENO, Lax–Wendroff
      (Taylor) time discretization, constrained transport, approximate
      Riemann solvers;
    * benchmarks: Sedov, double rarefaction, Leblanc, Mach 2000 jet, shock
      diffraction, isentropic vortex, Orszag–Tang, MHD rotor, MHD blast,
      shock–cloud.
  * **Updated** SSP Runge–Kutta, WENO, finite-volume reconstruction,
    conservative finite difference, characteristic decomposition, WENO-Z,
    WENO-AO (new section on WENO-AO interpolation), smoothness indicator,
    hybrid compact-WENO, monotone flux, central WENO, accuracy at critical
    points, and the DMR, forward-step, blast-wave, Lax, Sod and Shu–Osher
    benchmarks.
  * **Contradictions**: **opened** on
    [positivity preservation](/properties/positivity-preserving.md): is the
    first-order Lax–Friedrichs MHD update provably positive? Christlieb et
    al. say it is conjectured and unproven; Balsara et al. say Gurski proved
    it. The scopes may differ, and Gurski is not in the corpus.
  * **Not recorded as contradictions**, kept inline: Titarev & Toro's
    1D RK3 stability condition (CFL $\le 1$, called "optimal" without
    derivation) against Balsara & Shu's linear-stability 1.43
    (SSP Runge–Kutta page); and Balsara et al.'s "FD cannot draw on ADER"
    against the existence of FD single-step Taylor schemes (Taylor
    time-discretization page). Both are scope or definition differences.
  * **Registry extensions** ([notation](/notation.md)):
    * positivity: $\rho(u)$, $p(u)$, $\epsilon_{\mathcal G}$, $\nu_0$,
      $\mathcal P_i$, $K$, the Gauss–Lobatto points and weights,
      $\theta_\rho$, $\theta_p$, $\hat f^{\mathrm{LO}}$/$\hat f^{\mathrm{HO}}$
      and $\sigma$;
    * Riemann solvers: $S_L$, $S_R$, $S_M$ (and $S_D$, $S_U$);
    * time stepping: $\eta$, $K_{\mathrm L}$, $\mathcal F^n_i$;
    * MHD: $\boldsymbol{\mathcal E}$, $\mathbf A$, the face and edge
      averages;
    * GP symbols;
    * the directional spacings $h_x$, $h_y$, $h_z$.
  * **Bibliography**: 10 fragments (455 printed references) merged with
    `tools/bib_merge.py`. The resolutions module had 51 scoped aliases, 13
    verified silences and 11 notes; the merge ran to FLAGS: 0. The record
    grew from 342 to 597 works. The alias families:
    * Shu (SISC 1988) printed before Shu & Osher (JCP 1988);
    * the Zhang–Shu positivity and maximum-principle papers;
    * the Balsara papers. Bare keys stay free for archived works awaiting
      ingestion: `balsara-2009-b`, `balsara-2016-b`, `balsara-2023`,
      `mignone-2010`, `chen-2016` (see bundle law).
  * **Master renames**, done before the merge to follow the
    published-year key rule (pre-merge copy kept in the session scratchpad):
    * `balsara-1997` → `balsara-1999`;
    * `balsara-2000-b` → `balsara-2001-b`, identified with ApJS 132:83;
    * `gottlieb-1997` → `gottlieb-1998`;
    * `tadmor-1997` → `tadmor-1998`, the report form of the LNM 1697 chapter;
    * **correction of batch 2**: `kim-2006` → `kim-2005-b`. Kim & Kwon is
      J. Comput. Phys. 210:554 (2005), verified on Crossref; martin-2006
      had printed 215:417 (2006), and batch 2 had followed it.
  * **Closing sweeps**:
    * `--dupes` found two spelling duplicates, both folded: `loubcre-2005`
      into `loubere-2005`, and `tao-1999` into `tang-1999`;
    * the venue sweep found no real collisions;
    * the fuzzy-title sweep found only distinct works and the known JCP
      republications. `roe-1997` is noted as the JCP 135 republication of
      `roe-1981` (verified on Crossref).
  * **Versions read**:
    * `hu-2013` as arXiv:1203.1540v5, although its filename says JCP;
    * `guo-2014` as arXiv:1402.5618v2;
    * `balsara-2025` as the author manuscript. Its slug takes the issue
      year 2025 (online 2024); the bundle law now says the year is the
      issue year.
  * **Deep lint** (first one, due since 10 ingestions; whole bundle):
    * tag synonyms fixed: `three-dimensional` → `3d`, `weno-ao` →
      `adaptive-order`; `smooth` dropped;
    * notation drift fixed in older pages: $\Delta x$ → $h$ in SSP
      Runge–Kutta, MP limiting and Sod;
    * notation drift fixed in new pages: GP indices and eigenpairs (the
      Jacobian eigenvalue $\lambda$ and the weights $d_k$ were clashing),
      $\lambda = \Delta t/h$ and the partition weights $\alpha_x$,
      $\alpha_y$ in the flux-limiter page, the floors
      $\epsilon_\rho$/$\epsilon_p$, and the vortex strength $\epsilon$;
    * contradictions: two closed entries (MP fiat, Henrick supersession)
      still hold; the WENO-ZQ entry is still open, with no new evidence in
      batch 3.

* **Batch 2 (10 sources), ingested autonomously on user instruction** and
  staged as one unit: [Pirozzoli (2002)](/sources/pirozzoli-2002.md),
  [Henrick, Aslam & Powers (2005)](/sources/henrick-2005.md),
  [Martín et al. (2006)](/sources/martin-2006.md),
  [Borges et al. (2008)](/sources/borges-2008.md),
  [Hu, Wang & Adams (2010)](/sources/hu-2010.md),
  [Castro, Costa & Don (2011)](/sources/castro-2011.md),
  [Fu, Hu & Adams (2016)](/sources/fu-2016.md),
  [Balsara, Garain & Shu (2016)](/sources/balsara-2016.md),
  [Zhu & Qiu (2016)](/sources/zhu-2016.md),
  [Rathan & Naga Raju (2017)](/sources/rathan-2017.md).
  * **Created** 9 concept pages: methods (mapped WENO, WENO-Z,
    central-upwind WENO, TENO, WENO-AO/ZQ, bandwidth-optimized WENO,
    hybrid compact-WENO); definition (modified wavenumber); result (WENO
    weight accuracy conditions). **Updated** WENO, central WENO,
    smoothness indicator, accuracy at critical points, MP limiting, SSP
    Runge–Kutta, conservative finite difference, characteristic
    decomposition and all eight benchmarks.
  * **Contradictions**: the MP-limiting entry (batch 1) **closed by human
    fiat in favour of Balsara & Shu** (recorded on the page with
    `status: hypothesis` attribution). The critical-point entry on
    [accuracy at critical points](/properties/accuracy-at-critical-points.md)
    **closed by explicit supersession**: Henrick et al. show WENO-JS loses
    order at first-order critical points, confirmed by Borges et al. and
    Castro et al. **Opened** on [WENO-AO](/methods/weno-ao.md): Zhu–Qiu's
    non-oscillation claim for WENO-ZQ vs Balsara et al.'s composite-advection
    overshoots.
  * **Registry extended**: $n_{\mathrm{cp}}$, mapping $g_k(\omega)$,
    $\tau_{2r-1}$, $\tau_6$, $C_w$, TENO $\gamma_k$, $\chi_k$, $\delta_k$,
    $C_T$; AO $\gamma_{\mathrm{Hi}}, \gamma_{\mathrm{Lo}}$; hybrid switch
    threshold $\vartheta$; wavenumber $\xi$ and modified wavenumber
    $\tilde\xi$.
  * **Bibliography**: 10 fragments, 295 references merged with
    `tools/bib_merge.py` (FLAGS: 0); 190 → 342 works. 15 scoped key
    aliases (Harten report/proceedings variants, misprinted years for
    Henrick 2005 and Kim & Kwon 2006, same-key different-work splits
    `martin-2006-b`, `fedkiw-2000-b`, `hu-2011-b`, `hu-2016-b`), three
    silenced pairs (Levy 2000 vs Levy 1999 ×2, Harten 1983 self-pair).
    Closing sweeps (`--dupes`, venue collisions, fuzzy titles): folded
    `deng-2005` into `deng-2000`, renamed Liu & Osher's convex ENO to
    `liu-1998-b`, and added a republication note to `harten-1997`.
  * **Versions read**: rathan-2017 as arXiv:1611.06755v1 (slug and metadata
    follow the Comput. Fluids version, verified on Crossref).

* **Batch 1 (10 sources), ingested autonomously on user instruction** and
  staged as one unit: [Colella & Woodward (1984)](/sources/colella-1984.md),
  [Harten et al. (1987)](/sources/harten-1987.md),
  [Shu & Osher (1988)](/sources/shu-1988.md),
  [Shu & Osher (1989)](/sources/shu-1989.md),
  [Liu, Osher & Chan (1994)](/sources/liu-1994.md),
  [Jiang & Shu (1996)](/sources/jiang-1996.md),
  [Suresh & Huynh (1997)](/sources/suresh-1997.md),
  [Shu (1998)](/sources/shu-1998.md),
  [Levy, Puppo & Russo (1999)](/sources/levy-1999.md),
  [Balsara & Shu (2000)](/sources/balsara-2000.md).
  * **Created** 23 concept pages: methods (PPM, finite-volume
    reconstruction, ENO, WENO, conservative finite difference, SSP
    Runge–Kutta, characteristic decomposition, MP limiting, central WENO,
    contact sharpening); definitions (essentially non-oscillatory,
    monotone flux, smoothness indicator); properties (TVD/TVB, accuracy at
    critical points); eight benchmarks.
  * **Registry extended**: primitive $\mathcal{U}$ and divided
    differences; monotone flux $\hat f(a,b)$, Roe speed, local LF speed,
    eigenvectors $\ell^{(p)}, r^{(p)}$; Shu–Osher RK coefficients
    $a_{ik}, b_{ik}$ and $\tilde{\mathcal{L}}$; minmod, median,
    $\delta^2$, $\kappa$, MP values $u^{\mathrm{or}}, u^{\mathrm{MD}},
    u^{\mathrm{LC}}, u^{\min}, u^{\max}$, $\mathcal{D}^{\mathrm{M4}}$; PPM
    $\Delta u_i, u_{6,i}, \phi_i$. Wording of $\mathcal{H}$ corrected (it
    is the function whose sliding average is $f$, not a primitive).
  * **Contradictions**: opened on
    [monotonicity-preserving limiting](/methods/monotonicity-preserving-limiter.md)
    (Suresh–Huynh accuracy claim vs Balsara–Shu's $\sin^4$ results).
    Jiang–Shu's critical-point claim (also asserted by Balsara–Shu for
    $r = 4$–$7$) recorded on
    [accuracy at critical points](/properties/accuracy-at-critical-points.md)
    with a compiler reading.
  * **Versions read**: shu-1988 as ICASE Report 87-33; jiang-1996 as the
    40-page preprint; shu-1998 as ICASE Report 97-65. Slugs follow the
    published versions (bundle law); the earlier plan to identify Shu's
    notes as the report is reversed for consistency with that rule.
    liu-1994 is an image-only scan, read visually.
  * **Bibliography**: reference lists extracted to fragments and merged
    with `tools/bib_merge.py` (10 fragments, 302 printed references;
    resolutions: 19 aliases, 27 silenced pairs, all distinct works
    verified by venue). Supplementary sweeps folded three duplicates (roe-1978 into
    roe-1981, cockburn-nd-b into cockburn-1998, harten-1985-b into
    harten-1987-b). 22 undated keys renamed to the citing date per the
    div-free-amr precedent. Record: 190 works, 10 ingested.

* **Bundle scaffolded** on user instruction: broad scope (all high-order
  capturing schemes), independent of every other bundle. Created the
  folder indexes, an empty `bibliography.bib`, and the
  [notation registry](/notation.md), seeded once (D12) with the
  reconstruction, weight, flux-splitting, time-stepping and positivity
  symbols the ingestion order needs first. Corpus archive:
  `~/papers/mosaic/high-order-capturing-schemes/` (62 PDFs).
