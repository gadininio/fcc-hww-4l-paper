# Assessment of the referee report on paper v0

Referee report dated 9 December 2026, on paper v0 (git tag `v0`). The report itself is kept
locally in `review/` and is not tracked. Page and figure numbers refer to the v0 PDF
(`drafts/HWW_4l_paper_v0.pdf`).

The report's two central claims, an impossible 365 GeV precision and an existing study of
the same channel, both check out. Neither can be fixed by rewording, so they need analysis
work before the text changes.

## 1. To resolve in the analysis first

**The 365 GeV fit result contradicts its own inputs.** Arithmetic checked:

- In an Asimov fit with no external constraint on μ, the uncertainty cannot be smaller
  than 1/√S, where S is the number of selected signal events.
- Cutflow yield: S = 174.4 (Table 5) gives a floor of 7.57%.
- Plotted yield: S ≈ 182 (Fig. 7(b), as read by the referee) gives 7.41%.
- Quoted result: 7.33% would need at least 186 signal events.
- Combination: the two single-energy results combine to (3.09⁻² + 7.33⁻²)^(-1/2) = 2.85%,
  not the 2.90% quoted.
- Event counts: Fig. 7(b) does not match the cutflow at 365 GeV (signal 182 vs 174,
  background 243 vs 195). At 240 GeV they agree exactly.

This points to the 365 GeV fit using different inputs from the cutflow. The BDT-score figure
comes from `figures/365/sel0/`, while every other 365 GeV plot comes from
`medium3_full_chi2-1.0_iso-3.0_…`. The sel0 run may predate the f = 1.0 pairing or the
isolation cut. Worth checking:

- which selection produced the 365 GeV datacard;
- whether the datacard signal and background rates match Table 5;
- luminosity scaling and overflow handling.

Every 365 GeV and combined number may change. Corrected numbers go into the note first
(CLAUDE.md rule).

**There is a prior study of the same channel.** Kemp, Desai and Jackson,
[arXiv:2601.21327](https://arxiv.org/abs/2601.21327) (January 2026), "Measurements of
H→W⁺W⁻ in the Fully Leptonic Decay Mode at the FCC-ee", report 2.9% at 240 GeV and 6.8% at
365 GeV. The paper and its headline numbers were confirmed; only the abstract was read.
Consequences:

- The abstract's "projections … have so far relied on hadronic W-boson decays" is now wrong.
- The introduction must cite and discuss this paper.
- The paper's distinct contribution shifts to the pairing study and the treatment of
  ZZ fusion, as the referee suggests.
- The paper is not in `refs.bib` yet; a bib entry is needed.

A CERN repository record,
["FCCee Z ll H, H to WW"](https://repository.cern/records/jvwqa-ntq09/files/FCCee_Z_ll_H__H_to_WW.pdf),
also appeared in the search. Check whether it is our note or another study.

**Other Higgs backgrounds are not simulated.** These need new samples, not text:

- ZH, H→ττ with both τ decaying leptonically (referee's estimate: about 1100 events
  produced at 240 GeV, comparable to the signal before selection);
- ZH, H→ZZ*;
- W→τ→ℓ feed-down, which the generator-level filter removes from the signal.

The physics argument is sound: these processes peak in the recoil mass like the signal.

## 2. Signal definition (text, possibly analysis)

- **Mismatched baselines.** The ultimate precision uses the pure-ZH baseline (260 events at
  365 GeV), but the fit scales the inclusive e⁺e⁻H + μ⁺μ⁻H templates (360 events). The
  degradation compares the two.
- **Interpretation as σ_ZH×B.** It needs an explicit statement that it assumes the SM ratio
  of ZH to ZZ fusion, and the same for the 240 + 365 GeV combination (a common fractional
  scaling, not only negligible cross-section uncertainties).

## 3. Text-only fixes

1. Call S/√(S+B) a "counting sensitivity" rather than a "statistical significance". This
   also bears on the open S/B question in Section 5.
2. Combination wording: say explicitly that it assumes a common fractional scaling at both
   centre-of-mass energies.
3. Describe Fig. 1 as a representative Higgsstrahlung diagram. The referee also asks again
   for ℓ′ on the W decays (declined earlier).
4. Cutflow table rows: rename to "Fraction of selected signal/background".
5. Citations:
   - the Freund–Schapire entries are AdaBoost papers, not gradient boosting;
   - cite XGBoost at the first description of the method;
   - cite the Asimov formalism (Cowan et al., not in `refs.bib`);
   - cite the 1.3% Z(νν̄)H result in [16] alongside [6].
6. Bibliography formatting:
   - protect H, W, Z, Higgs and FCC in titles;
   - fix month strings such as "12 2025";
   - add the Volume 3 subtitle to [3];
   - check the DOI of [14] (1d9a2-qqm10 vs x48j4-3kg84).
7. Acknowledgements placeholder (now commented out in v0); possibly drop the table of
   contents.

## 4. Needing input from the code or the authors

- **Z mass in the pairing score:** Fig. 3 prints 91 GeV, the text says 91.2 GeV. Which
  value does the code use?
- **Recoil-mass tail:** the text attributes it to ISR and beamstrahlung. Are both actually
  simulated in the winter2023 samples?
- **B(H→WW):** the text says 21.5%, the PDG table gives 0.214. Which value was used?
- **ATLAS SM prediction:** the paper quotes 189 fb (LHC Higgs Cross Section Working Group);
  the ATLAS paper prints 190 fb.
- **Plot changes** need regenerated plots: m_ℓℓ window edges on Fig. 4, a hatching
  definition, larger axis labels on Fig. 3, readable step labels on Fig. 5.
- **Reproducibility requests** (sample IDs, datacards, a ZZ-only versus all-background
  training test with a fixed fit, rotated-event checks) are optional. A data-availability
  statement can cover part of them.

## Sources

- [arXiv:2601.21327 (Kemp, Desai, Jackson)](https://arxiv.org/abs/2601.21327v1)
- [FCCee Z ll H, H to WW (CERN repository)](https://repository.cern/records/jvwqa-ntq09/files/FCCee_Z_ll_H__H_to_WW.pdf)
