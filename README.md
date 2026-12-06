# $Z(\ell\ell)H$, $H\to WW^*\to\ell\nu\ell\nu$ at FCC-ee — journal paper

LaTeX source of a journal paper (target: *European Physical Journal C*) on the expected precision of
$\sigma(e^+e^-\to ZH)\times\mathcal{B}(H\to WW^*)$ in the fully leptonic final state
$Z(\ell\ell)H$, $H\to WW^*\to\ell\nu\ell\nu$ ($\ell=e,\mu$) at FCC-ee, at $\sqrt{s}=240$ GeV
(10.8 ab⁻¹) and 365 GeV (3.12 ab⁻¹), using a parameterised simulation of the IDEA detector.

The paper is based on the corresponding FCC analysis note. All numbers, figures and references
are taken from that note.

**Status:** work in progress. The introduction is written; the other sections are empty.

## Build

```sh
latexmk main.tex
```

The PDF is written to `build/main.pdf` (see `latexmkrc`). To remove generated files, run
`latexmk -C main.tex`.

It needs a TeX distribution with `pdflatex`, `latexmk` and BibTeX, plus the packages loaded in
`main.tex`, including `newtx`, `tikz-feynman`, `orcidlink`, `subcaption` and `placeins`.

## Structure

| Path | Content |
|---|---|
| `main.tex` | Preamble, title page, abstract, and the list of sections |
| `sections/` | One file per section, plus `appendix_cutflows.tex` (Appendix A) |
| `figures/` | Figures: TikZ sources, and plots from the analysis note |
| `macros.tex` | Physics notation and the macros holding the final results |
| `refs.bib` | Bibliography |
| `OUTLINE.md` | Agreed outline: content of each section and its source in the note |
| `CLAUDE.md` | Writing rules and editorial decisions for the paper |

## Authors

Gadi Ninio (Tel Aviv University), Jan Eysermans (MIT), Liron Barak (Tel Aviv University).
