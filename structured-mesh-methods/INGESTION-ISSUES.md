# Ingestion issues — structured-mesh-methods

Reviewer's digest, one section per chunk, newest first: contradictions
opened (the normative record is the `## Contradictions` section of the
named page), printed inconsistencies, identity and metadata problems,
bundle-fit suggestions, and questions left to the human. Not part of the
OKF wiki; maintained by the compiler at every chunk.

## Chunk 7 — 2013–2015: conservative time metrics and free-stream preserving WENO (2026-12-15)

Sources (5): abe-2013, abe-2014, sjogreen-2014, jiang-2014, nonomura-2015,
added to the archive by the owner (cited works of the bibliography). 59 of 61
ingested (files 025 and 036 still misnamed), 20 concept pages plus the
registry, 2164 bibliography entries.

### Decisions for the human

1. **Reading depth.** abe-2014 (41 pages): §§1–4 and §6 read, §5 by
   structure and tables; jiang-2014 and nonomura-2015: method sections and
   conclusions read, tests by results; abe-2013 and sjogreen-2014 in full.
2. **Version read.** sjogreen-2014 is read with its corrigendum (J. Comput.
   Phys. 338 (2017) 650, typographic errors in the Runge–Kutta formulas).
3. **No Crossref deposit for jiang-2014** (Methods Appl. Anal.): its 14
   references are transcribed from the printed list, the bundle's first
   transcribed list.

### Contradictions

1. **Runge–Kutta steps with conservative time metrics**
   ([geometric conservation law](wiki/properties/geometric-conservation-law.md)):
   abe-2013 states that any linear operator, time included, satisfies the
   discrete volume law and tests with a two-stage Runge–Kutta method;
   sjogreen-2014 objects that Runge–Kutta methods are not linear and that
   neither the identity nor the order was proved, and constructs methods that
   satisfy both. Open: no ingested source measures the order of abe-2013's
   scheme.

### Identity and metadata

- jiang-2014 prints Jiang and Shu (1996) as J. Comput. Phys. **181**; the
  volume is 126 (181 is Visbal and Gaitonde 2002). It also prints Visbal's
  initials as R. M. and Trépanier's as T. Y.
- abe-2014 cites sjogreen-2014 and jiang-2014 in their 2013 pre-publication
  forms: kept as sjogreen-2013 and jiang-2013-b (bundle law).
- The deposits key two different 2012 papers of Abe et al. (the ICCFD7
  symmetric-conservative paper and its geometric companion): abe-2012 and
  abe-2012-b; sjogreen-2014's ICCFD7 citation is the latter.
- Repair: jfthompson-1985 folded into thompson-1985 (Thompson, Warsi and
  Mastin, *Numerical Grid Generation*), found by `--dupes`.

### Bundle fit

- All five also touch `curvilinear-metric-discretization` (GCL, metric
  identities); jiang-2014 and nonomura-2015 touch `weno-teno`. Read here in
  this bundle's notation (D12).

## Chunk 6 — 2026: shock fitting, AI survey, curved adaptation, hybrid DG, X-point coordinates, ALE MHD; closing sweeps (2026-11-08)

Sources (6): muktieh-2026, owen-2026, coppeans-2026, keim-2026, shukla-2026,
mao-2026. 54 of 56 ingested (archive complete apart from the two
misnamed files), 20 concept pages plus the registry, 2132 bibliography
entries.

### Decisions for the human

1. **Two archive files to fix** (from chunks 3 and 4): 025 (VTK manual
   filed as Pietroni et al. 2023) and 036 (Spalart–Allmaras note filed as
   Galbraith et al. 2023). Replacing them with the right PDFs would let a
   later chunk ingest the two papers.
2. **Versions read.** owen-2026 (arXiv:2512.23719v2), shukla-2026
   (arXiv:2510.21676v2); the others are versions of record.
3. **Reading depth.** owen-2026 (survey) read in scope: abstract,
   introduction, §8 and §13.
4. **Bibliography keys kept distinct on judgement:** reprints of classic
   JCP papers (harten, roe, van Leer 1997), karniadakis editions,
   conference vs journal versions (johnen, kirilov), pre-publication
   citations (brackbill-1981, cerveny-2018, camier-2022), and six groups of
   different papers whose deposited "title" is a proceedings name.

### Contradictions

None opened.

### Bibliography items still open after the sweep

- Garbled deposit entries in hu-2026 and owen-2026 (titles such as
  "forum", "fluid dynamics conference", keys like williamschen-2020) are
  kept as deposited.
- anon-* keys for references deposited without authors remain where no
  duplicate was found.

### Bundle fit

- shukla-2026 (gyrokinetic X-point coordinates) and mao-2026 (ALE MHD)
  touch `fusion-mhd-simulation`; keim-2026 touches
  `high-order-capturing-schemes`; read here in this bundle's notation (D12).

## Chunk 5 — 2024–2026: adaptation, RL and neural meshing, GCL for Runge–Kutta, mimetic metrics, curving reviews (2026-11-08)

Sources (10): wang-2024, dzanic-2024, ma-2024, kim-2025, liao-2025,
chen-2025, wang-2025, bach-2025, hu-2026, kirilov-2026. 48 of 56 ingested,
20 concept pages plus the registry, 1710 bibliography entries.

### Decisions for the human

1. **Versions read.** dzanic-2024 (arXiv:2310.01695v2), kim-2025
   (arXiv:2402.15079v1, earlier title), bach-2025 (arXiv:2410.14502v2;
   the archive file is labelled Europe PMC), hu-2026 (journal pre-proof,
   volume not yet assigned); the others are versions of record.
2. **Reading depth.** hu-2026 (review) read in scope: abstract, contents,
   §1 and §5.
3. **Garbled deposit entries.** The hu-2026 Crossref deposit holds some
   unparsable references (titles "forum", "fluid dynamics conference");
   kept as deposited, flagged for the closing sweep.

### Contradictions

None opened.

### Bundle fit

- wang-2024 (tokamak MHD) touches `fusion-mhd-simulation`; bach-2025
  (de Rham projections) touches `div-free-amr`; read here in this bundle's
  notation (D12).

## Chunk 4 — 2022–2024: upwind free-stream preservation, mesh morphing and correction, NekMesh (2026-11-08)

Sources (9): han-2022, barrera-2023, rochery-2023, peng-2023, su-2023,
camier-2023, su-2023-b, chen-2023, green-2024. 38 of 56 ingested, 19
concept pages plus the registry, 1338 bibliography entries.

### Decisions for the human

1. **Archive file 036 is not the paper.**
   `2023_Crossref_Journal_of_Aircraft_Galbraith_HLPW-4GMGW-3_High-Order_Discretization_Technology_Focus_Grou.pdf`
   contains Allmaras, Johnson & Spalart, "Modifications and clarifications
   for the implementation of the Spalart-Allmaras turbulence model",
   ICCFD7-1902 (2012), not Galbraith et al., J. Aircraft (2023). Not
   ingested. A title-word check of all 56 files against their Crossref
   titles finds no other mismatch than 025 and 036.
2. **Versions read.** barrera-2023 (arXiv:2208.05062v2), su-2023
   (arXiv:2009.03802v2, earlier title), camier-2023 (arXiv:2205.12721v2),
   su-2023-b (arXiv:2101.05886v1); the others are versions of record.
3. **Self-citation in a deposit.** chen-2023's Crossref reference list
   includes the paper itself (reference 36); it is not entered.

### Contradictions

None opened.

### Bundle fit

- han-2022, su-2023, su-2023-b (free-stream preserving WENO) touch
  `weno-teno` and `curvilinear-metric-discretization`; peng-2023 (mapped
  AMR for detonations) touches `div-free-amr` and
  `chemical-airbreathing-propulsion`; read here in this bundle's notation
  (D12).

## Chunk 3 — 2019–2022: mesh optimization, curved-element stability, shock fitting, ML meshing (2026-11-08)

Sources (9): dobrev-2019, dobrev-2020, yu-2020, dobrev-2022, assonitis-2022,
elaouad-2022, chen-2022, cicchino-2022, nikl-2022. 29 of 56 ingested, 18
concept pages plus the registry, 1045 bibliography entries.

### Decisions for the human

1. **Archive file 025 is not the paper.**
   `2022_Crossref_ACM_Transactions_on_Graphics_Pietroni_Hex-Mesh_Generation_and_Processing_A_Survey.pdf`
   contains the VTK "File Formats" manual (19 pages), not Pietroni et al.,
   ACM Trans. Graph. 42(2) (2023). Not ingested. Replace the file with the
   survey (it would then be ingested in a later chunk) or remove it.
2. **Versions read.** dobrev-2019 (arXiv:1807.09807v1), dobrev-2020
   (arXiv:2001.11536v1), yu-2020 (arXiv:2001.04091v1), dobrev-2022
   (arXiv:2010.02166v1), nikl-2022 (arXiv:2110.11669v3), cicchino-2022
   (preprint submitted to JCP), assonitis-2022 and elaouad-2022 (HAL
   deposits); chen-2022 is the version of record.

### Contradictions

None opened.

### Bundle fit

- yu-2020 and nikl-2022 (MHD, constrained transport, de Rham spaces) touch
  `div-free-amr` and `fusion-mhd-simulation`; assonitis-2022 (shock
  fitting with cell blanking) touches `overset-grid-methods`; read here in
  this bundle's notation (D12).

## Chunk 2 — 2002–2019: metric identities, free-stream preservation, curved high-order meshes (2026-11-08)

Sources (10): visbal-2002, tang-2003, kopriva-2006, nonomura-2010, deng-2011,
xie-2013, deng-2013, johnen-2013, toulorge-2013, zhu-2019. 20 of 56
ingested, 14 concept pages plus the registry, 678 bibliography entries.

### Decisions for the human

1. **Versions read.** toulorge-2013 (preprint submitted to JCP), zhu-2019
   (arXiv:1811.06325v1); the others are versions of record.
2. **Bibliography repair of chunk 1.** Three ingested keys (thomas-1979,
   steger-1979, steger-1980) held other works of the same author and year
   cited by thompson-1982; they were rekeyed in this chunk (see the log).
   The chunk-1 commit therefore carries those wrong identities until the
   chunk-2 commit corrects them.
3. **Same-paper years.** thompson-1982's deposit dates Thomas & Lombard
   1980 (AIAA J. 17 is 1979); merged into thomas-1979 on DOI.

### Contradictions

None opened.

### Bundle fit

- visbal-2002, kopriva-2006, nonomura-2010, deng-2011, deng-2013, zhu-2019
  (metric identities, free-stream preservation) touch
  `curvilinear-metric-discretization`; nonomura-2010 and zhu-2019 (WENO,
  WCNS) touch `weno-teno`; read here in this bundle's notation (D12).

## Chunk 1 — 1966–2001: the founding papers (2026-11-08)

Sources (10): winslow-1966, gordon-1973, thompson-1974, thomas-1979,
steger-1979, steger-1980, brackbill-1982, thompson-1982, huang-1994,
knupp-2001. 10 of 56 ingested, 11 concept pages plus the registry.

### Decisions for the human

1. **Bundle name.** `structured-mesh-methods`, after the archive folder; the
   archive also holds unstructured high-order curvilinear meshing, mesh
   optimization and machine-learning meshing, all in scope (D33).
2. **Reading depth.** thompson-1982 (108 pages) is read in scope: Sections A,
   B, O and P in full, the rest by structure; its 346 deposited references
   are merged complete.
3. **Notation choices.** Time is $t$ in both frames and $\tau$ is reserved for
   the relaxation time of moving mesh PDEs; the Winslow coefficients are
   written as metric components ($g_{22}$, $g_{12}$, $g_{11}$).

### Contradictions

None opened.

### Identity and metadata

- Crossref misspells or truncates authors: thompson-1974 (C. Mastin →
  C.W. Mastin), thompson-1982 ("Wayne Mastin C." → C.W. Mastin),
  steger-1979 and brackbill-1982 (initials completed from page 1).
- thompson-1974 prints Winslow (1966) as J. Comp. Phys. **2** (1966), 149;
  the paper is in volume 1 (printed slip).

### Bundle fit

- thomas-1979 (geometric conservation law) and the conservative-metric part
  of thompson-1982 touch `curvilinear-metric-discretization`; read here in
  this bundle's notation (D12).
