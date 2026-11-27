# Directory Update Log

## 2026-11-27

* **Corrections to [he-2022](/sources/he-2022.md)** (from a review of the
  ingestion against the paper): the C3/C4 "ten and eight" wave
  counts are given in the paper's order with their reading stated as such, on
  the Source page and on [cavity-based combustor](/definitions/cavity-based-combustor.md);
  Eq. 12's missing oxidiser coefficient and the Fig. 15 crossovers inside the
  unsimulated $\psi$ gap are recorded as printed, and
  [specific thrust and impulse](/definitions/specific-thrust-and-impulse.md)
  says the crossovers are not computed results; ref. [59] is re-keyed
  `shahsavari-2017` → `shahsavari-2018` (vol. 100 is the January 2018 issue,
  Crossref) with its verified DOI.

## 2026-11-26

* **Ingest [he-2022](/sources/he-2022.md)**: He, Liu & Wang (2022), *On the
  mechanisms of the multiplicity and bifurcation of detonation waves in 3D
  rotating detonation engines*, Aerosp. Sci. Technol. 130:107874. This is
  the bundle's first source.
  * **Notation registry extended** ([notation](/notation.md)):
    * section 1: $R$, $\dot q$;
    * section 3: $A$ (subscripts $\mathrm{inj}$, $\mathrm{wall}$, $\mathrm{exit}$), $\psi$, $p_{\mathrm{hw}}$, $u_{\mathrm{inj}}$;
    * new section 4, coordinates: $r$, $\theta$, $z$, $u_r$, $u_\theta$, $u_z$, $t$;
    * new section 5, performance: $F$, $F_{\mathrm{sp}}$, $I_{\mathrm{sp}}$, $g_0$;
    * new section 6, mixture statistics: $N_\theta$, $n_j$, $P_j$, $\sigma_P^2$, $\dot q_{\mathrm{th}}$;
    * conventions: ambient subscript $\infty$, sonic superscript $*$, time-average overbar.
  * **Definitions (4):** [Rotating detonation engine](/definitions/rotating-detonation-engine.md), [Multiplicity and bifurcation of rotating detonation waves](/definitions/detonation-wave-multiplicity.md), [Cavity-based RDE combustor](/definitions/cavity-based-combustor.md), [Specific thrust and specific impulse](/definitions/specific-thrust-and-impulse.md).
  * **Methods (2):** [Isentropic micro-nozzle injection boundary condition](/methods/isentropic-micro-nozzle-injection.md), [Homogeneity of the detonable reactants (HDR) metric](/methods/detonable-reactant-homogeneity.md).
  * **Results (1):** [Multiplicity–homogeneity hypothesis](/results/multiplicity-homogeneity-hypothesis.md) (`status: hypothesis`).
  * **Sources (1):** [He, Liu & Wang (2022)](/sources/he-2022.md).
  * **Bibliography:** 81 printed references, 80 distinct works ([36] = [78]),
    merged by hand with `citedby = {he-2022}`. The source's own entry was
    added, and [bibliography](/bibliography.md) regenerated.
  * **Contradictions:** none (single source).
  * **Doubts recorded on the Source page:**
    * the inlet-area ratio does not agree with the printed hole radius;
    * the variance magnitudes are inconsistent with the plotted fractions;
    * the specific-thrust basis is ambiguous;
    * the equivalence ratio is undefined.
* **Scaffolding**: bundle card, bundle law, empty wiki and seeded notation registry.
