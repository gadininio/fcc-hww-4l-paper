# CLAUDE.md — FCC-ee Z(ℓℓ)H, H→WW*→ℓνℓν journal paper

## Project
- Paper based on the analysis note in ../h_ww_4l_note (read-only reference; never modify it).
- Topic: Feasibility study of σ(e⁺e⁻→ZH)×B(H→WW*) in the fully leptonic Z(ℓℓ)H, H→WW*→ℓνℓν (ℓ = e, μ)
  final state at FCC-ee, at √s = 240 GeV (10.8 ab⁻¹) and 365 GeV (3.12 ab⁻¹), using Delphes
  fast simulation of the IDEA detector, a kinematic selection plus BDT classification, and a
  binned likelihood fit to the BDT score.
- Target journal: EPJC (European Physical Journal C).
- Layout (decided 2026-12-06): single-column `article`, styled like the user's PhD thesis
  (/Users/gadi/My Drive (gadi.ninio@gmail.com)/0PhysPhD/Thesis/thesis.tex — READ-ONLY, never
  modify anything there): 12pt, A4, 1-inch margins, Times via newtxtext/newtxmath, microtype,
  blue hyperref links, `cite` + `unsrturl`, bold maths in section headings and \textbf.
  The Springer sn-jnl class was tried and rejected (page area too small, user disliked the font);
  svjour3 is not installed. Don't switch class without asking.
  - Keep the table of contents (\tableofcontents after the abstract).
- Appendices: only two. Appendix A holds the two cutflow tables; Appendix B holds the selected
  BDT-input distributions after the full selection (note App. E, the two 9-panel figures only).
  All other material from the note's appendices is left out or condensed into the main
  text — ask me when unsure.

## Content rules
- Every number, result, uncertainty, table entry and figure must come from the note.
  Never invent, round differently, or "improve" values. If something seems to be
  missing or inconsistent in the note, flag it with a % TODO comment and tell me.
- Cite only entries that exist in refs.bib (copied from the note's .bib file).
  Never invent references. If a citation is needed but missing, write \cite{TODO-<topic>}
  and list it for me.
- refs.bib may be edited for formatting only (never to add or change bibliographic facts):
  ATLAS/CMS papers use a braced collaboration author, `author = {{ATLAS Collaboration}}`
  (same for CMS), so they print as "ATLAS Collaboration"; brace titles whose capitalisation
  BibTeX would otherwise lower-case (e.g. "Higgs"). Check each newly cited entry for both.
- Keep the note's notation and symbols unless we agree on a change; record any
  notation decisions in this file.
- Copy figures from the note into figures/ only when a section that uses them is written.

## Notation decisions
- macros.tex is copied verbatim from the note's macros.tex (only analysis-irrelevant macros
  dropped). The result macros (\errTwo, \errTh, \errComb, ...U, ...Diff) hold the final numbers;
  never edit them by hand.
- Channel notation (decided 2026-12-06): "Z(xx)H, H→WW*→…", e.g. $Z(\ell\ell)H$, $H\to WW^*\to\ell\nu\ell\nu$;
  $Z(q\bar{q})H$, $H\to WW^*\to4q$; $Z(\nu\bar{\nu})H$; $Z(\mu\mu)H$. Use $q\bar{q}$ (not jj) and
  $4q$ (not W(jj)W(jj)); charged-lepton pairs without charges ($\ell\ell$, $\mu\mu$).
- "Electron channel" / "muon channel" refer to the Z-boson decay (Z→ee / Z→μμ), defined in
  the simulated-samples section (decided 2026-12-07). Don't use "channel" for the four-lepton flavour categories.
- No `glossaries` package (decided 2026-12-06): spell out acronyms by hand at first use
  (e.g. "boosted decision tree (BDT)"), then use the short form.

## Figure and table decisions (agreed 2026-12-06)
- Dropped: the Higgs-production cross-section table (note Table 1), the MC sample table
  (note Table 7, App. A); their content goes into the text.
- Kept: the selection-cuts summary table (note Table 2; restored 2026-12-07 on request, may be
  removed later), the BDT input-variable table (note Table 5) and the precision-summary table (note Table 6). Dropped: the Higgs-production and background Feynman diagrams.
  Dropped: any "scope and limitations" paragraph.
- Added: one Feynman diagram of the ZH signal with the fully leptonic final state
  (Z→ℓℓ, H→WW*→ℓνℓν), adapted from the note's Higgsstrahlung TikZ diagram.
- Cutflows: the cutflow plots stay in the body; the cutflow tables go to the appendix, without
  the S/√(S+B) column and without the per-cut efficiencies in parentheses, but keeping the
  "Total efficiency" and "Composition" rows. Final yields are stated in the text.
- Corresponding author: Gadi Ninio (first author).
- Training-sample event counts for the BDT are not quoted in the paper.
- Signal samples (agreed 2026-12-06): do not mention that 240 GeV used dedicated llnunu samples
  and 365 GeV used inclusive H->WW* samples. Describe them uniformly and truthfully: "filtered at
  generator level to retain events in which both W bosons decay to an electron or a muon".
  Do not claim the 240 GeV samples were inclusive. Do not quote per-sample generated cross
  sections or filter efficiencies (44% / 4.6%); quote only the effective signal cross sections
  (0.137 / 0.083 fb). The 365 GeV process cross sections 1.590 / 0.9007 / 0.689 fb are
  not quoted (decided 2026-12-07; kept only as a comment in sections/selections.tex); the ZZ-fusion
  subsection instead uses the expected pre-selection yields from the cutflow (eeH 230, μμH 130,
  difference ≈100 events).

## Style
- Journal-paper register: a stronger introduction and motivation than the note,
  less internal/technical detail, no "we tried X then Y" narrative.
- Keep interpretive/explanatory text to a minimum, only where necessary, as is usual in
  papers: state what was done and what was found; explain a feature only when a reader
  would otherwise be puzzled by it, in a sentence at most.
- Proper British spelling, with -ise endings (decided 2026-12-06): "centre", "programme",
  "favour", "modelling", "optimised", "normalised", "parameterised", "organised",
  "characterised", "minimise", "analyse". The note uses -ize and has American slips such as
  "favorable"; convert them when taking text over. Exceptions: proper names and software or
  option names keep their own spelling.
- Section 2 (IDEA detector) is a general description of the detector concept; it does not
  refer to this study or say which capabilities matter for it (decided 2026-12-07).
- Terminology: "stage" refers only to FCC-ee as the electron–positron stage of the FCC.
  For the energy points, say FCC-ee "operates/is planned to operate at √s = 240/365 GeV",
  "the 240 GeV run/dataset", never "the 240 GeV stage".
- Never use "energy"/"energies" alone for √s: write "centre-of-mass energy" (e.g. "at each
  centre-of-mass energy", "at both centre-of-mass energies") or "at 240/365 GeV" (decided 2026-12-07).
- Use \approx (not \simeq) for approximate values (decided 2026-12-08). After the selection, both
  S/B (1.62 / 0.90) and S/√(S+B) are quoted in Section 5 (S/B restored 2026-12-08); Section 7 does not
  repeat it (the reasons 240 GeV is more precise are given once, in the single-energy results).
- Consistent use of units. The note does not use siunitx (it writes `240~GeV`), so units
  follow the note's plain style.

## Workflow
- Work one section at a time. Do not write or edit other sections unless I ask.
- After writing a section, compile with latexmk and fix all errors and
  undefined references/citations (other than TODO ones) before reporting back.
  (`latexmk main.tex`; output goes to build/ per latexmkrc.)
- When reporting back, list: what you took from which part of the note, what you cut,
  and any TODOs or open questions.
- Final pass (only when I ask): check every number and claim in the paper against
  the note and list anything that can't be traced back.

## Note reference map (where things live in ../h_ww_4l_note)
- Entry point: note.tex; main text in sections/*.tex; appendices in appendices/*.tex
  (the cutflow tables in appendices/cutflows.tex are \input into the main-text event selection).
  appendices/before_selection_kinematics.tex is NOT included in the note build — ignore it.
- Figure directories actually used by the note (others under figures/ are old runs):
  - 240 GeV: figures/240/loose_full_20260807_071945/ll/, figures/240/pairing_eff/,
    figures/240/plots_training/, figures/240/sel0/
  - 365 GeV: figures/365/medium3_full_chi2-1.0_iso-3.0_20261018_110133/ (ll/, VBF/),
    figures/365/medium3_full_iso-3.0_20261018_130921/VBF/ (f=0.4 comparison),
    figures/365/medium3_full_20261018_110604/ll/ (isolation), figures/365/pairing_eff/,
    figures/365/plots_training/, figures/365/sel0/
  - TikZ Feynman diagrams: figures/higgs_production_diagrams.tex, figures/tree_level_background_diagrams.tex
