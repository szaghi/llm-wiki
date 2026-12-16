# Ingestion issues — immersed-boundary-methods

Reviewer's digest, one section per chunk, newest first: contradictions
opened (the normative record is the `## Contradictions` section of the
named page), printed inconsistencies, identity and metadata problems,
bundle-fit suggestions, and questions left to the human. Not part of the
OKF wiki; maintained by the compiler at every chunk.

## Chunk 9 — validation references for the cylinder (2026-12-16)

Sources (2): gautier-2013, canuto-2015, added to the archive by the owner as
validation references (ADAM #178, decision D12). 70 of 70 ingested.

### Decisions for the human

1. **Reference lists transcribed** from the printed lists, not from Crossref
   deposits (no network lookup in this session); the keys follow the bundle
   convention, metadata as printed, corrected years recorded as notes.
2. **Bundle fit:** canuto-2015 is not an immersed-boundary paper. It is
   filed here as the compressible reference of the cylinder benchmark, where
   its earlier citations (huang-2024, turner-2024) already sit.

### Contradictions

None opened. Recorded on the Source pages and the benchmark: canuto-2015's
$C_D = 1.54$ at $Re = 40$, $M = 0$ against gautier-2013's 1.49 (a domain and
order effect, not a contradiction of the physics; the wake lengths agree, 2.24).

### Identity and metadata

- gautier-2013 prints Ye et al. (J. Comput. Phys. 156:209) with 2006 and
  Tseng & Ferziger (192:593) with 2007; mapped to ye-1999 and tseng-2003.
- gautier-2013 prints "Russel" for Russell, "TVC" for TVD in Patil &
  Lakshmisha's title, and Schlichting without initials.
- canuto-2015 prints the separation angle at $Re = 40$, $M = 0$ as 53.7° in
  Table 3 and 53.8° in Table 4.
- canuto-2015's Williamson 1988b (Phys. Fluids 31:3165) is williamson-1988-c.
- `bib_merge.py --dupes` after this chunk reports one identical-title+year
  group, badia-2022-c / badia-2022-e, both present before this chunk (not
  touched here): left to you.

### Bundle fit

gautier-2013 fits (its point is immersed-boundary validation). canuto-2015:
see decision 2.

## Chunk 8 — 2015–2022: surface stresses and implicit-domain quadrature (2026-12-15)

Sources (3): saye-2015, goza-2016, saye-2022, cited works added to the
archive by the owner. 68 of 68 ingested, 33 concept pages plus the registry,
2843 bibliography entries.

### Decisions for the human

1. **Versions read.** goza-2016: arXiv:1603.02306v1 (submitted manuscript);
   saye-2022: arXiv:2105.08857v2 (accepted manuscript); metadata from the
   versions of record. saye-2015: version of record.
2. **New page** methods/implicit-domain-quadrature: two sources present the
   method as their contribution (granularity rule 1).
3. **osher-2004** (cited by jones-2026) is deposited with the DOI of a book
   review in Appl. Mech. Rev. 57:B15, while saye-2015 and saye-2022 cite the
   Springer book itself (osher-2003). Kept distinct; folding jones-2026's
   citation onto the book is a judgement left to you.

### Contradictions

None opened.

### Identity and metadata

- saye-2022's deposit gives only the author for five references (Bailey
  twice, Gunderman, Saye's Algoim, Vanherck); completed from the printed
  list with their printed years (2006, 2014, 2021, 2019, 2020).
- saye-2015's deposit gives only the series title of Hesthaven and
  Warburton's book; completed from the printed list.
- goza-2016's deposit dates Roshko's NACA note 1953 (printed 1954) and gives
  no year for Belov et al. (AIAA 95-0049); both mapped to existing keys.

### Bundle fit

- saye-2015 and saye-2022 also fit `orthogonal-polynomials-and-quadrature`;
  read here in this bundle's notation (D12).

## Chunk 7 — moving bodies across fixed grids: cell merging, GCL, smooth moving cut cells, space-time aggregation (2026-11-13)

Sources (8), the papers of the owner's `fossil-wp3-moving-cut-cells.bib`
list, all already in the archive: bayyuk-1993, murman-2003, seo-2011,
meinke-2013, schneiders-2013, schneiders-2016, bennett-2018, badia-2023.
65 of 65 ingested, 32 concept pages plus the registry, 2767 bibliography
entries. Compiled under the night protocol (snapshot step `07-chunk-7`).

### Decisions for the human

1. **Versions read.** bennett-2018 (arXiv:1711.11361v2) and badia-2023
   (arXiv:2206.03626v2); the others are versions of record.
   bayyuk-1993 is a degraded scan: its text layer was read in full, but the
   equations and figures are not legible and no equation is reproduced.
2. **Identity.** Page 1 and Crossref agree for all eight. Crossref lists
   bayyuk-1993's third author as "VA"; page 1 reads Bram van Leer, used here.
3. **New pages (2).** methods/cell-merging (Bayyuk et al.'s criteria,
   flux-telescoping equivalence, virtual merging, the merging on/off switch,
   finite-element aggregation; 7 sources) and
   definitions/geometric-conservation-law (3 sources). Updated (8):
   spurious-force-oscillations, fresh-cell-problem, small-cell-problem,
   cut-cell-method, redistribution, discrete-conservation, cutfem,
   fluid-structure-coupling; root index and reading guide.
4. **Reading depth.** murman-2003 and schneiders-2016: three-dimensional
   results read in outline; badia-2023: proofs of §4 not read, statements
   only.

### Contradictions

- **Opened: "Is conservation enough?"** on
  [spurious force oscillations](wiki/definitions/spurious-force-oscillations.md).
  seo-2011 (and xie-2022) attribute the oscillations primarily to violated
  geometric conservation and remove most of them by restoring local mass
  conservation; schneiders-2013 attributes them to abrupt changes of the
  discrete operator and shows them in a conservative cut-cell scheme with
  cell merging. Left open: no source settles which mechanism is primary.

### Bibliography

- Deposited lists used for all eight (409 printed references). bayyuk-1993's
  deposit has a tenth entry that is a figure label ("Pressure Line
  Contours"), dropped; its entries 1, 2 and 9 were completed from the
  printed list.
- **Repairs to entries merged in earlier chunks** (silent mis-merges found
  by this chunk's checks): jameson-1986 had taken the title and DOI of a
  different 1986 paper (Jameson & Mavriplis, AIAA J. 24:611), now
  jameson-1986-b; murman-2003 had taken the DOI of the companion paper
  (Simulations of 6-DOF motion, AIAA 2003-1246), now murman-2003-b, cited by
  murman-2003 itself; zeeuw-1991 folded into dezeeuw-1991 (both AIAA
  91-1542); preu-2018, preu-2021 and domains-2018 folded into preuss-2018
  (one Göttingen master's thesis); berger-1991's title cleaned.
- **Kept distinct (silenced pairs, each a claim):** dezeeuw-1990
  (bayyuk-1993 prints AIAA Paper "90-0000", 1990, a placeholder number; the
  title is that of dezeeuw-1991 and dezeeuw-1993, but the printed form
  identifies neither — **owner's call** whether to fold it into
  dezeeuw-1991); clarke-1985 (conference) vs clarke-1986 (AIAA J.);
  venkatakrishnan-1995 (ICASE report; the deposit links the AIAA conference
  paper doi:10.2514/6.1995-1705, not adopted) vs venkatakrishnan-1996 (J.
  Comput. Phys.); badia-2022-e (arXiv, cited by badia-2023) vs badia-2022-c
  (published).
- forrer-1999: murman-2003 and schneiders-2013 print 1998 (conference year);
  merged on the printed pages 315–324, note added.
- `--dupes`: 0 groups; scratch sweep (DOI, cross-year titles, fuzzy titles)
  shows no new pair beyond those listed.

### Bundle fit

- murman-2003, schneiders-2013 and schneiders-2016 (moving cut cells,
  space-time conservation) would also fit `overset-grid-methods` as the
  alternative to overlapping grids that murman-2003 discusses; read here
  only.

## Chunk 6 — 2025–2026: SBM for shocks, ILW–FSI, energy-stable SRD, MHD embedded boundaries; closing sweeps (2026-11-08)

Sources (7): boscheri-2025, liu-2025, taylor-2025, zeng-2025, jones-2026,
yang-2026, okafor-2026. 57 of 57 ingested (archive complete), 30 concept
pages plus the registry, 2598 bibliography entries.

### Decisions for the human

1. **Versions read.** taylor-2025 (arXiv:2404.06630v2), jones-2026
   (arXiv:2601.04099v1, accepted manuscript); the others are versions of
   record.
2. **Body-fitted papers.** boscheri-2025 is a body-fitted ALE method; it
   enters through the shifted-boundary polynomial correction on a polygonal
   surrogate of a curved wall, and zeng-2025 makes the same use of the SBM on
   body-fitted meshes. Both are recorded on the shifted-boundary page.
3. **Registry extension.** $k$ is now the polynomial degree; the clash with
   bound summation indices was removed by renaming those indices.
4. **Bibliography keys kept against a possible merge** (judgement calls):
   burman-2019 (cited as 2019 with the DOI of the 2022 IMA J. Numer. Anal.
   paper, kept as a pre-publication citation), khadra-1999 (printed as
   submitted), noh-1963 (report) vs noh-1964 (chapter), toro-2009 vs
   toro-2013 (same DOI, citing years differ), peskin-1992 vs peskin-1993-b
   (same chapter title, two different volume titles).

### Contradictions

None opened.

### Bibliography items still open after the sweep

- burman-2011 carries the deposit year; Appl. Numer. Math. 62 is the 2012
  volume (not rekeyed, the key follows the citing deposits).
- iaccarino-2003-c (Appl. Mech. Rev. 52:421) and fauci-1994 (Bull. Math.
  Biol. 57, the 1995 volume) need a Crossref check before any change.
- welch-1966 is the Welch et al. MAC report (Los Alamos), correctly keyed by
  its first author; agrawal-2024 prints 1965.

### Bundle fit

- jones-2026 (constrained-transport MHD embedded boundary) touches
  `div-free-amr`; okafor-2026 (multi-material shocks, ghost fluid) and
  yang-2026 (WCNS) touch `high-order-capturing-schemes` and `weno-teno`; read
  here in this bundle's notation (D12).

## Chunk 5 — 2023–2025: high-order compressible boundaries, weighted SRD, CutFEM review (2026-11-08)

Sources (10): mittal-2023, agrawal-2024, liu-2024, turner-2024, munschy-2024,
huang-2024, qi-2024, berger-2024, burman-2025, marashi-2025. 50 of 57
ingested, 30 concept pages plus the registry, 2287 bibliography entries.

### Decisions for the human

1. **Versions read.** liu-2024 (arXiv:2402.10152v1), berger-2024
   (arXiv:2308.16332v2), agrawal-2024 (Politecnico di Torino accepted
   manuscript); the others are versions of record.
2. **Reading depth.** burman-2025 (Acta Numerica, 121 pages): abstract,
   contents and §1 in full, §§2–9 by structure and key statements, proofs not
   read; its reference list is merged complete. mittal-2023: later
   perspective sections skimmed. munschy-2024: detailed sheath results skimmed.
3. **New page.** methods/high-order-immersed-boundary groups seven high-order
   routes (ILW, auxiliary-point SILW, polynomial WLS, no image point, DG
   polynomial, SBP, hybrid compact–WENO). It could later split by family if
   contradictions appear between routes.

### Contradictions

None opened.

### Bibliography items for the closing sweep

- welch-1966 (and the alias of agrawal-2024's welch-1965) is the Harlow &
  Welch MAC paper, keyed by the second author because of Crossref deposits;
  printed year 1965 (Phys. Fluids 8).
- boiveau-2014 and boiveau-2016 both hold the penalty-free Nitsche paper
  (IMA J. Numer. Anal. 36:770).
- burman-2025's printed list was parsed by a scratch parser: titles in it that
  include a part number or a colon may still be split wrongly; the fuzzy-title
  sweep should recheck burman-2025-only entries with short venues.

### Bundle fit

- munschy-2024 (kinetic plasma–wall penalization) would also fit a plasma or
  fusion bundle (D17 candidate).
- turner-2024, huang-2024, qi-2024, marashi-2025 (high-order shock-capturing
  interiors) touch `high-order-capturing-schemes` and `weno-teno`; read here
  in this bundle's notation (D12).

## Chunk 4 — 2022–2023: SBP embedded boundaries, moving cut cells, penalization, history (2026-11-08)

Sources (10): sharan-2022, xie-2022, boustani-2022, reiss-2022, giuliani-2022,
verzicco-2023, deprenter-2023, collins-2023, menez-2023, raj-2023. 40 of 57
ingested, 29 concept pages plus the registry, 1780 bibliography entries.

### Decisions for the human

1. **Versions read.** reiss-2022 (arXiv:2103.08144v2), giuliani-2022
   (arXiv:2102.01857v2), deprenter-2023 (Research Square preprint),
   sharan-2022 (LANL accepted manuscript), menez-2023 (HAL accepted
   manuscript), collins-2023 (preprint layout).
2. **Reading depth.** deprenter-2023 (62 pages) read for its framework and
   remedies; proofs skimmed. Its condition-number exponent (eq. 3.8) is not
   quoted because the text layer garbles it.
3. **Bibliography resolution tool.** Same-key collisions were resolved
   mechanically by DOI or title (51 aliases, 6 silences) and ten by hand;
   the closing duplicate sweep in chunk 6 will recheck them.

### Contradictions

None opened.

### Bibliography items for the closing sweep

- burman-2011 and burman-2012-b both hold "Fictitious domain finite element
  methods using cut elements: II" (year variants).
- iaccarino-2003-c: verzicco-2023's deposit gives Appl. Mech. Rev. 52:421 for
  an Iaccarino 2003 paper; possibly iaccarino-2003 (56:331) misdeposited.

### Bundle fit

All ten fit; verzicco-2023's wall-model section overlaps
`turbulence-modelling` (D17 candidate for the human, no copy made).

## Chunk 3 — 2014–2022: FSI reviews, shifted boundary, state redistribution, moving EB (2026-11-08)

Sources (10): sotiropoulos-2014, main-2018, griffith-2020, berger-2021,
atallah-2022, giuliani-2022-b, nair-2022, natarajan-2022, ni-2022, ou-2022.
30 of 57 ingested, 27 concept pages plus the registry, 1186 bibliography
entries.

### Decisions for the human

1. **Versions read.** Four sources were read from arXiv preprints of the
   published papers (berger-2021 arXiv:2005.05734v1, giuliani-2022-b
   arXiv:2112.12360v2, nair-2022 arXiv:2103.06415v1, natarajan-2022
   arXiv:2108.00126v1) and two from accepted manuscripts (main-2018,
   atallah-2022); metadata are the published identities.
2. **Timestamp correction (whole night).** Chunk-2 pages and the step-01
   registry first carried invented future timestamps; step 02 was re-snapped
   with real-clock times. Step 01's tree still holds notation.md with
   21:30Z, corrected by step 02.

### Contradictions

None opened. Recorded as a qualified difference: griffith-2020 states that
immersed formulations "do not appear to suffer" added-mass instabilities even
with explicit coupling, while uhlmann-2005 measures a density-ratio limit for
explicit coupling of rigid particles and sotiropoulos-2014 reviews the
added-mass problem of loose coupling (methods/fluid-structure-coupling).

### Identity and metadata

- giuliani-2022-b is the JCP paper of September 2022; the SISC paper of
  February 2022 (chunk 4) is giuliani-2022 by publication order.

### Bibliography decisions taken

- 30 same-key, different-work aliases, among them liu-1998-c (insect
  flight), kang-2009-b, burman-2010-b (ghost penalty), xu-2006 pair printed
  in swapped order by griffith-2020, berger-1989 pair swapped in
  natarajan-2022, berger-1984-b (Berger–Oliger), liu-2003-b, wang-2020-b/-c,
  yang-2012-c (deposited twice by ni-2022).
- 7 same-work merges, e.g. berger-2015 → berger-2016 (year variant noted),
  hansbo-2002, nitsche-1971, arnold-2002, AMReX zhang-2021.
- noh-1963 (CEL report year in natarajan-2022) kept apart from noh-1964
  (book chapter in pember-1995); a merge is the human's call.

### Bundle fit

All ten fit. ni-2022 (material point method) and ou-2022 (reacting low-Mach
flow) are application-driven but contribute named coupling and ghost-cell
variants.

## Chunk 2 — 2003–2015: ghost cells, embedded boundaries, projection, ILW, CutFEM (2026-11-08)

Sources (10): tseng-2003, mittal-2005, uhlmann-2005, colella-2006,
ghias-2007, taira-2007, mittal-2008, tan-2010, chaudhuri-2011, burman-2015.
20 of 57 ingested, 24 concept pages plus the registry, 609 bibliography
entries.

### Decisions for the human

1. **Versions read that are not the version of record.** uhlmann-2005 was
   read from arXiv:1809.08170v1 (a 2018 posting of the published paper);
   colella-2006 from an author preprint with the published title and
   abstract. Metadata are the published identities.
2. **Reconstructed formula.** The hybrid update and redistribution of
   colella-2006 are written in registry form from the paper's prose because
   the text layer of the version read garbles the equations
   (methods/redistribution); a visual check of the printed equations would
   confirm the sign convention of $\delta\mathbf M$.
3. **Reading depth** as in chunk 1: methods in full, results for set-up,
   tables and conclusions.

### Contradictions

None opened. Points of view recorded as such, not as contradictions:
tseng-2003 calls spreading and local reconstruction "equivalent", while
mittal-2005 and ghias-2007 distinguish diffuse from sharp forcing; ghias-2007
calls colella-2006 "locally first-order", consistent with colella-2006's own
$O(h)$ truncation error and $O(h)$ $L^\infty$ error at the boundary.

### Identity and metadata

- mittal-2008: Crossref gives the fourth author as "Najjar F."; page 1 prints
  F.M. Najjar.
- burman-2015: published online 29 Dec 2014, issue 2015 (slug uses 2015).
- chaudhuri-2011: the abstract describes the image-point interpolation as "a
  local quadratic scheme" while §2.2 uses inverse-distance weighting; the
  pages record both.

### Bibliography decisions taken

- Same key, different works (aliased): verzicco-2000-b (LES with boundary
  body forces), verzicco-1996-b (cylindrical finite-difference scheme),
  liu-1998-b (preconditioned multigrid), quirk-1994-b (Computers & Fluids),
  beyer-1992-b (Beyer–LeVeque SINUM), lee-2003-b (Lee–LeVeque IIM),
  mittal-1999-b (spectral collocation for spheres), mittal-2002-c (sphere
  wake symmetry), fedkiw-2002-b (book chapter), iaccarino-2003-b (CTR brief),
  peskin-1972-b (thesis, also via chaudhuri-2011), and the Mittal 1997 pair
  printed in swapped suffix order by ghias-2007.
- fauci-1994 kept under the year printed by peskin-2002 although Bull. Math.
  Biol. 57 is the 1995 volume (note on the entry); a re-key to fauci-1995
  is the human's call.
- khadra-2000 (published) and khadra-1999 (submitted form cited by
  angot-1999) kept distinct.
- Software entries GetFEM++ and LifeV keyed getfem-2014 and lifev-2014.
- patankar-2001: first page printed 185 by uhlmann-2005 and 197 in the
  mittal-2005 deposit; merged as one work with a note.

### Bundle fit

All ten fit. burman-2015 (finite elements) and tan-2010 (high-order finite
differences) extend the bundle beyond Cartesian finite volumes, as the
archive intends.

## Chunk 1 — the founding papers, 1972–2002 (2026-11-08)

Sources (10): peskin-1972, goldstein-1993, leveque-1994, pember-1995,
fedkiw-1999, ye-1999, angot-1999, fadlun-2000, kim-2001, peskin-2002.
10 of 57 ingested, 18 concept pages plus the registry, 312 bibliography
entries.

### Decisions for the human

1. **Bundle name** `immersed-boundary-methods` (D32), chosen on the owner's
   behalf — confirm or rename before committing.
2. **Reading depth.** Compiled inline without subagents. Method sections and
   theory were read in full; long result sections of fedkiw-1999, ye-1999,
   fadlun-2000, kim-2001 and pember-1995 were read for set-up, tables and
   conclusions. Each Source page states its version read.
3. **OCR sources.** goldstein-1993 and pember-1995 are image-only scans read
   through tesseract OCR; their display equations are not legible, so no
   equation from them is quoted beyond what their prose states (Pember's
   preliminary update and redistribution formulas are described in words).
   A visual page-by-page reading would recover the formulas.
4. **Slug order for Giuliani 2022.** By publication order the SISC paper
   (Feb 2022) is giuliani-2022 and the JCP paper (Sep 2022) giuliani-2022-b.
   The bundle `high-order-capturing-schemes` uses giuliani-2022 for the JCP
   paper. Bundles are independent (D12), so this is legal, but a reader
   moving between bundles may be confused.

### Contradictions

None opened.

### Identity and metadata

- pember-1995: Crossref spells the fourth author "Curtchfield"; page 1 prints
  Crutchfield (used).
- peskin-1972: the text layer prints the author as "PISKIN" on page 1.
- burman-2015 (chunk 2) is filed as 2014 (online year); the issue is 2015.
- Seven archive papers are also Sources elsewhere (peskin-2002, mittal-2008,
  berger-2021, giuliani-2022-b, natarajan-2022, liu-2025 in
  `high-order-capturing-schemes`; jones-2026 in `div-free-amr`).

### Printed slips (reference lists)

- pember-1995 ref. 18 prints 1969 for Math. Comput. 22:745 (1968), aliased to
  chorin-1968; ref. 45 prints 1944 for an AIAA paper of 1994; ref. 58 prints
  "J. Comput. Phys. 23(1):125" for Computers & Fluids 23:125, aliased by
  ye-1999's Crossref record; ref. 65 prints 1993 for the 1983 AIAA conference.
- goldstein-1993 ref. 2 is "Deleted in proof"; ref. 1's author reads
  "Bae-Lev" in the OCR, entered as Bar-Lev.

### Bibliography decisions taken

- Undated citations (in press, submitted, in preparation, "200x") are keyed
  by the citing paper's year with a note: chu-1993, colella-1995,
  khadra-1999, jiang-1999, liu-1999, mayo-1994, lim-2002, schmid-2002,
  zhang-2002, peskin-1993-b, tu-1993. peskin-1993-b has the title of
  peskin-1992 and tu-1993 is probably tu-1992; both kept distinct as
  pre-publication citations (standing ruling on preprints).
- fedkiw-1999-b (the isobaric-fix paper, JCP 148) is suffixed although it
  appeared before the ingested fedkiw-1999, whose slug is fixed.
- peskin-1972-b is Peskin's 1972 PhD thesis, distinct from the paper.

### Bundle fit

All ten papers fit this bundle. fedkiw-1999 (multimaterial ghost fluid) and
leveque-1994 (elliptic interface problems) are interface methods rather than
solid-body methods; they are central to the archive's sharp-interface line.
