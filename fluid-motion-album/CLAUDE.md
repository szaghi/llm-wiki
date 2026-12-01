# Bundle law — fluid-motion-album

Domain: the flow visualizations collected in M. Van Dyke, *An Album of Fluid
Motion* (Parabolic Press, 1982; the scan is the fourth printing, 1988),
compiled as a catalogue of cases to reproduce numerically. The bundle holds
one ingested book and is an exception to the ingestion rules, recorded in
`DECISIONS.md` D34 and valid here only.

It is a standalone second brain, independent of every other bundle and
agnostic of every other repository (`DECISIONS.md` D12, D17).

## Corpus

- Archive: `~/papers/mosaic/fluid-motion-album/an-album-of-fluid-motion-van_dyke.pdf`
  (read-only; Layer 1). An image-only scan: 177 pages, printed page = PDF page.
- Text of the legends: local OCR output in `~/papers/mosaic/fluid-motion-album-ocr/`
  (outside the repository: it holds the legends verbatim).

## Copyright rules (binding)

- **No photograph of the book enters the repository**, in any form: not the
  scan, a crop or a vectorization. **Exception (owner, 2026-12-01):** the L4
  vector traces of the figures, in `wiki/figures/`, linked from the case pages
  (D34 amendment). No other copy of a plate enters.
- **No legend is copied**: no run of seven or more words shared with a legend,
  printed values and credits excepted. Facts (geometry, conditions, technique) are
  restated in the page's fields; features are described in our own words.
- **Figures.** Each case page carries the trace of its figure below the opening
  paragraph, one image per panel. Two generated sets were rejected in review
  (D34); a new kind of figure still needs the owner's agreement.

## Case pages

One `Benchmark` page per **case**: one figure, or several that share a
setup, or a sequence. Every figure 1–279, and each unnumbered figure of the
front matter, belongs to exactly one case page. File name `fig-NNN-<slug>.md`,
NNN the case's first figure. Body sections, in order: the opening paragraph,
`# Setup`, `# Conditions`, `# Visualization`, `# Features to reproduce`,
`# Gaps`, `# Citations`. No-stub and granularity rules are suspended for
case pages.

- **Families** are the book's eleven chapters. The frontmatter tag
  `family-NN-<name>` states the family, and `benchmarks/index.md` is
  sectioned by family.
- **Provenance** of every value: `printed` (legend or label), `derived` (the
  formula is on the page), `measured` (read off the photograph, with its
  uncertainty), `missing`; combinations are `printed and derived`, and
  `printed, reading` marks a value whose definition is the compiler's reading of
  the legend. `printed, doubtful` and `printed, impossible` mark a printed
  value that fails a check; it is never to be used in a run. Nothing is filled in from memory. Conditions are
  given as printed and then in SI. Van Dyke's convention that the Reynolds
  number is based on diameter applies only where the legend is silent.
- **Grade** (tag `grade-a` … `grade-d`): **A** every input that the printed
  features depend on is printed, or only sets the scale;
  **B** closable by a measurement or a stated choice; **C** needs the cited
  work; **D** qualitative only, or not recoverable.

## Bundle specifics

- Ingestion was one source in chapter chunks (D26, D34); all chapters and the
  front matter are in (2026-12-01). The Source page states its coverage.
- Notation registry: [`wiki/notation.md`](wiki/notation.md).
- Issues file: [`INGESTION-ISSUES.md`](INGESTION-ISSUES.md).
- Lint: `python3 tools/lint_okf.py fluid-motion-album/wiki`; it must pass.
- Commits: `docs(fluid-motion-album): ingest chapter N: <title>`.
