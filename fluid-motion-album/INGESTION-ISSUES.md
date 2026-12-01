# Ingestion issues — fluid-motion-album

Reviewer's digest, by chapter. The `# Gaps` sections of the case pages stay
the normative record.

## Chapter 10, Shock waves (pilot, 2026-12-01)

* **OCR gate.** All 49 legend crops were read on the scan before the OCR
  output was opened. 112 numbers passed the acceptance rule (both models and
  PP-OCR agree on the value) and none was wrong. Three crops were flagged:
  143-00 (a power of ten), 151-00 and 151-01 (hand-lettered Mach numbers).
* **Figure 227 (reviewed 2026-12-01: withdrawn).** The earlier claim that the printed
  turning exceeds the attached-shock limit holds for a single shock from the
  undisturbed stream, which is not this flow. The page now gives the isentropic
  wall layer and the pressure-matched outer shock.
* **Figure 231** is $0.8^\circ$ below detachment, so it is sensitive to the
  Mach number.
* **Wedge angles of figures 238 and 241 (reviewed 2026-12-01: resolved).** Line fits at
  full resolution give 29.3 (± 0.5) and 54.4 (± 0.7) degrees; the pilot readings
  (28 ± 1.5, 55 ± 2) were inside their uncertainties. Check them in the cited works.
* **Grades (reviewed 2026-12-01).** 228, 231 and 234 keep A, read as inviscid; 248 keeps
  D. All 91 pages graded A were re-read: 34 lowered to B and 5 to C, because an
  input that a printed feature depends on was left open. The other 138 pages were
  re-read too: 15 moved (9 B to C, 2 C to D, 2 C to B, 2 D to C).
* **Drawings (reviewed 2026-12-01: closed).** Two sets were rejected and removed. The law
  now says that the pages carry none at present; `tools/site_sync.py` keeps its
  support for the bundle's own figures.

## Chapter 1, Creeping flow

* **Figures 8–9 (reviewed 2026-12-01: closed).** Two fluids are named (glycerine, oil),
  perhaps for two runs; the case depends only on the Reynolds number and the
  diameter ratio.
* **Figures 11, 12, 14, 17:** the oncoming profile or the reference length is
  not stated; grade B or a marked reading.

## Chapter 2, Laminar flow

* **Figure 30 (reviewed 2026-12-01: resolved).** "Based on distance from the leading
  edge" contradicts the printed speed and displacement thickness in water; with
  the displacement thickness as length they agree. The definition is tagged
  `printed, doubtful`; the page gives the consistent set and tells to use it.
* **Figure 31 (reviewed 2026-12-01: open).** Radians or cycles: two candidates on the page;
  a computation of the inner streaming region decides.
* **Figure 28** spells its source "Courtanceau".

## Chapter 3, Separation

* **Figures 34 and 74 (reviewed 2026-12-01: corrected).** No Reynolds number is printed; the
  value carried over from the earlier picture is now a stated assumption in the
  gaps, not a `derived` row.
* **Figures 40–42, 43, 44** quote both an experimental (4 or 5) and a
  computed (5 to 7) onset of separation for the cylinder: both kept.
* **Figures 18, 25 and 27 (reviewed 2026-12-01: closed).** Consistent: 20 is a lower
  bound, 24 the estimate, and figures 27 and 50 bracket the onset between 17.9 and
  26.8. The earlier note that the legends disagree was wrong.

## Chapter 4, Vortices

* **Figures 92–93 (reviewed 2026-12-01: resolved by a stated choice).** The photograph of
  figure 92 gives a height of half a diameter (measured), as printed; its layer is
  $d/6$ by its own legend and $d/3$ by that of figure 93. Preferred: $d/6$. Grade
  lowered from A to B.
* **Figures 87, 89 and 94:** printed values cross-check (Reynolds number from
  speed, length and water; normal Mach number).
* **Figure 88/89** do not name the visualization technique.

## Chapter 5, Instability

* **Figure 136 (reviewed 2026-12-01: resolved as open).** The rotation of 30
  revolutions per second is impossible for an open pan 4 cm deep (17 m rise of
  the free surface), and the 19.5 cm "diameter" equals the outer radius of figure
  137. Tagged `printed, impossible` and `printed, doubtful`, with two derived
  candidates (0.30 rev/s, 30 rev/min); only the cited monograph can decide.
* **Figure 137 (reviewed 2026-12-01: open).** Unit of 0.50 per second: both candidates on
  the page, none chosen.
* **Figure 103** cites no work; the credit is to the photographers.
* **Figures 112, 113, 115, 129:** the Reynolds number is not defined.

## Chapter 6, Turbulence

* **Figures 154, 161, 178:** Reynolds number or its length is missing or not
  defined; see the gaps.
* **Figure 166:** the Schmidt number of the dye is not printed.
* Wall-layer pictures without numbers (159, 160, 162, 164, 165) are graded C or
  D; the sources cited are the way to the values.

## Chapter 7, Free-surface flow

* **Figure 193 (reviewed 2026-12-01: not an issue).** "Some 60 m" and 28 wavelengths of
  2.3 m (64 m) agree within the rounding of the legend. The steepness is missing
  and sets the growth, so the grade is lowered from A to C.
* **Figures 194–195** give opposite directions of travel.
* **Figure 201:** the printed 19½ degrees agrees with $\arcsin(1/3)$.

## Chapter 8, Natural convection

* **Figure 206 (reviewed 2026-12-01: resolved).** The length of the Grashof number is
  not stated; only the radius fits (30,000–38,000 against 240,000–300,000 for the
  diameter). Tagged `printed, reading`; the page sets the case up from the
  diameter and the temperature difference.
* **Figure 204:** "uniformly heated" leaves open isothermal or uniform flux.
* **Figure 213** labels read on the scan.

## Chapter 9, Subsonic flow

* **Figure 221 (reviewed 2026-12-01: resolved by a stated choice).** 1.35 million does
  not fit the same cylinder and state (143,000 expected) nor the shedding
  frequency; 135,000 does. Tagged `printed, doubtful`; 135,000 is the stated choice
  until the cited paper is checked. (The earlier 0.16 million of this digest
  ignored the change of state with Mach number.)
* **Figures 223–224:** Mach numbers 0.946 and 0.990 read from the full-page OCR
  and checked on the scan.

## Chapter 11, Supersonic flow

* **Figure 256:** the printed attachment limit (1.4) agrees with the computed
  detachment Mach number (1.42) for a 10 degree wedge.
* **Figures 257–258:** the angle of figure 257 is read as semi-vertex.
* **Figures 252, 255** are qualitative; their models are unknown.
* **Figure 276:** the printed Mach number agrees with the pressure ratio.

## Front matter

* The picture of 1893 mentioned in the frontispiece legend is not in the scan.
* The pictures on pages 1 and 5 and on the back cover carry no legend.

## Closing, whole book

* **Grades:** A 52, B 91, C 65, D 21 over 229 pages, the three of the front
  matter included. The C list is the acquisition list of the cited works.
* **Checks of the printed values that failed,** recorded and not corrected:
  figures 30 (length of the Reynolds number), 92–93 (layer thickness), 136
  (rotation), 206 (length of the Grashof number), 221 (Reynolds numbers).
* **Wording (reviewed 2026-12-01: resolved).** Measured over the whole book: no run of ten
  or more words is shared with a legend. Runs of seven words were reworded; the
  ones left are printed values. The earlier sentence that they were listed in the
  night log was false: they were not.
* **Not read on the scan (reviewed 2026-12-01: pending).** Chapter 10 was read blind (112
  numbers, none wrong: below 2.7 per cent error by the rule of three). Outside it,
  406 legend crops were read only where flagged or disputed. The owner asked for a
  full reading of the rest, in a fresh session; the sheets and instructions are in
  the local OCR folder (`fullread/`). Until then, hand-check any case before
  building on it.
* **Grade A** now means that every input the printed features depend on is printed
  or only sets the scale (bundle law).
