# Bundle law — rotating-detonation-engine

Domain: rotating (continuous spin) detonation engines and the detonation physics
they rest on — Chapman–Jouguet and ZND theory, cellular structure, wave modes,
multiplicity and bifurcation of detonation waves, injection, mixing and the fill
region, losses and non-idealities, stagnation pressure gain, nozzles and turbine
integration — and the numerical methods used to simulate them (reacting
compressible solvers, detailed and reduced chemistry, stiff integration,
data-driven and reduced-order models).

It is a standalone second brain, independent of every other bundle and
agnostic of every other repository (`DECISIONS.md` D12, D17).

## Corpus

- Primary archive: `~/papers/mosaic/rotating-detonation-engine/*.pdf` (read-only; Layer 1).
  Files keep the collection's names (`year_Crossref_Journal_Surname_Title-prefix.pdf`).
  Treat the filename as a hint and verify identity against page 1.

## Bundle specifics

- Notation registry: [`wiki/notation.md`](wiki/notation.md) is normative
  for every concept page. Extend it, and log the extension, before
  writing math that needs a symbol it lacks. Units are SI.
- Keys and slugs: `firstauthor-year[-b, …]`, the first author's surname
  in lowercase ASCII, the year that of the published issue.
- Worklist: `tools/worklist.sh rotating-detonation-engine`.
- Bibliography: `wiki/bibliography.bib` plus the generated
  `wiki/bibliography.md` (D15).
- Lint: `python3 tools/lint_okf.py rotating-detonation-engine/wiki`. It must pass before commit.
- Commits: `docs(rotating-detonation-engine): ingest <slug>`.

## Status

Ingestion started 2026-11-26 with `he-2022`. Progress is derived from
`wiki/sources/` and the worklist, never recorded here (D8).
