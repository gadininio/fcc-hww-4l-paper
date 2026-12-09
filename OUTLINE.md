# Paper outline (draft v5, 2026-12-06)

Source references are to ../h_ww_4l_note (sec = sections/*.tex, App = appendices/*.tex).
Planned floats: 7 figures and 3 tables in the body, plus 2 tables in Appendix A and 2 figures in Appendix B.

## 1. Introduction  — `sections/introduction.tex`
- Motivation: B(H→WW*) ≈ 21.5%; σ_ZH × B(H→WW*) constrains g²_HZZ g²_HWW / Γ_H, an input to
  the FCC-ee coupling fit alongside the inclusive ZH measurement. [sec introduction §1.2]
- FCC-ee running at 240 GeV (10.8 ab⁻¹) and 365 GeV (3.12 ab⁻¹); Higgsstrahlung dominates,
  ZZ-fusion gives the same e⁺e⁻H final state and becomes non-negligible at 365 GeV. The
  production cross sections and expected yields of note Table 1 go into the text (no table). [§1.1]
- Status: ATLAS/CMS ZH, H→WW* results; ILC and CEPC studies; FCC-ee hadronic-W channels
  (1.3%, 1.6%, 1.48%, combined 0.83%); the fully leptonic final state has not been studied. [§1.3]
- **Fig. 1** (new): ZH signal diagram, e⁺e⁻→Z*→ZH, Z→ℓℓ, H→WW*→ℓνℓν (TikZ, adapted from the
  note's Higgsstrahlung diagram).

## 2. The IDEA detector — `sections/idea.tex`
- The detector design as proposed, without the simulation, kept general (no reference to this
  analysis or to which capabilities matter for it): the tracking system
  (vertex detector, drift chamber, silicon wrapper, 2 T solenoid); the crystal ECAL and
  dual-readout calorimeter; the muon system. Numbers as in the note (layers, radii, 1.6% X₀,
  30%/√E, etc.), kept to what is relevant to this analysis. [sec idea_detector_simulation §2.1]

## 3. Detector response — `sections/response.tex`
- Fast simulation: Delphes with the winter2023 IDEA card, and how it differs from the current
  IDEA concept (vertex-detector geometry, solenoid placement); the parameterised response
  (propagation, efficiencies, smearing). [sec idea_detector_simulation §2.2]
- Reconstructed objects: e/μ identification from generator-level identity, flat 99% efficiency,
  tracking efficiency 1 in acceptance; particle-flow collection; definitions of p_miss, E_miss,
  m_miss. [sec idea_detector_simulation §2.2]
- Lepton isolation ISO_ℓ defined here (hollow cone 0.1 < ΔR < 0.5, from the PF collection);
  the ISO_ℓ < 3.0 cut itself is applied in 5.1. [sec preselection]

## 4. Simulated samples — `sections/samples.tex`
- Samples in the text (replacing note Table 7): generators (Whizard+Pythia 6 / Pythia 8);
  signal samples described once for both energies: generator-level filter keeping events where
  both W bosons decay to e or μ (no per-energy sample types, no generated cross sections, no
  filter efficiencies); background cross sections (ZZ, WW, tt̄); the ee/μμ samples don't
  survive the four-lepton requirement. [sec samples, App mc_sample_details]
- Signal definition: the μμH sample is the pure-ZH reference; 0.137/0.083 fb → 1482/260 events
  → statistical-only precision 2.60%/6.20%. [sec samples]
- Background topologies in one short paragraph: ZZ→ℓℓττ; WW with photon conversions or
  semileptonic heavy-flavour decays; tt̄ with b→cℓν. [sec samples, App mc_sample_details]

## 5. Event reconstruction and selection — `sections/selections.tex`
- 5.1 Preselection: exactly 4 leptons with p > 5 GeV, two opposite-sign pairs, ≥1 same-flavour
  pair, lepton-momentum windows at each energy; at 365 GeV, ISO_ℓ < 3.0 (rejects 86% of tt̄,
  keeps 93% of signal). **Fig. 2**: log₁₀ ISO of ℓ₄ at 365 GeV. [sec preselection]
- 5.2 Lepton pairing: recoil-mass definition (eq.), χ²(f), pairing-efficiency definition;
  f = 0.4 at 240 GeV, f = 1.0 at 365 GeV. **Fig. 3**: pairing efficiency vs f (2 panels).
  Flavour categories: one sentence, analysis inclusive. [sec event_reconstruction, intro eq.]
- 5.3 ZZ-fusion contribution at 365 GeV: eeH − μμH subtraction (expected pre-selection yields
  230 eeH and 130 μμH events, difference ≈100, from the cutflow; no cross sections, no mention of
  how the samples were generated);
  m_ℓℓ < 111 GeV rejects ≈95% of it, keeps ≈89% of ZH. **Fig. 4**: m_ℓℓ for f = 0.4 vs f = 1.0.
  [sec signal_decomposition, one sentence from App further_vbf_suppression]
- 5.4 Kinematic selection: all cuts for both energies in the text, plus **Table 1** summarising them (note Table 2); **Fig. 5**: cutflow
  plots (2 panels), pointing to the tables in App. A; final efficiencies and yields
  (240: 76%, 1157 S / 715 B, S/√(S+B) ≈ 26.7; 365: 48% (66% for ZH), 174 S / 195 B,
  9.1; no S/B); background composition (88/12; 74/19/7). **Fig. 6**: m_rec and m_WW* after
  selection (4 panels), with one sentence each on the ISR high-mass tail and the low-mass tail
  from the massless p_miss assumption. [sec event_selection, App cutflows]

## 6. Multivariate classification — `sections/mva.tex`
- XGBoost BDT, one per energy; trained on statistically independent signal and ZZ samples
  (ZZ only); depth 5, learning rate 0.20, ≤350 trees, early stopping, 70/20/10 split.
  No training-event counts. [sec multivariate_analysis, App multivariate_classification]
- **Table 2**: input variables (as in the note). Leading inputs m_WW* and m_ℓW1ℓW2 (plus
  ΔR(ℓW1,ℓW2) at 365 GeV); AUC ≈ 99%; no significant overtraining (text only, no figure).

## 7. Statistical analysis and results — `sections/results.tex`
- Binned likelihood fit to the BDT score (CMS Combine 9.2.1 — citation missing, TODO); μ
  definition; Asimov dataset with μ = 1; autoMCStats; 1% log-normal background normalisation,
  uncorrelated between energies; impact negligible. [sec results]
- **Fig. 7**: BDT score on the full analysis samples (2 panels).
- WW and tt̄ not in training (high scores); fits with ZZ-only vs all backgrounds give similar
  precision (moved here from §6).
- **Table 3**: expected vs statistical-only precision and degradation: 3.09/2.60 (19%),
  7.33/6.20 (18%), combined 2.90/2.40 (21%). 365 GeV is weaker because of the lower luminosity
  and cross section, and the f = 1.0 pairing plus the m_ℓℓ cut reduce ZH acceptance
  (≤2 sentences). 365 GeV improves the 240 GeV result by ≈6%.
- Combined with the FCC-ee hadronic-W channels: ≈3.4% improvement, ≈0.8% overall. [sec results]

## 8. Conclusions — `sections/conclusions.tex`
- Short summary of method and results; outlook: multiclass classifier with dedicated
  ZZ-fusion samples only (b-jet veto left out, decided 2026-12-08). [sec conclusions, sec results]

## Appendix A. Cutflow tables — `appendices/app_cutflows.tex`
- 240 and 365 GeV cutflows: yields only (no S/√(S+B) column, no per-cut efficiencies in
  parentheses); the "Total efficiency" and "Composition" rows are kept. With those removed
  they should fit in portrait. [App cutflows]

## Appendix B. Distributions of BDT input variables — `appendices/app_kinematics.tex`
- Selected BDT input distributions after the full selection: one figure per energy, 9 panels each
  (m_ℓℓ, ΔR(ℓZ1,ℓZ2), p_ℓℓ, m_ℓW1ℓW2, ΔR(ℓW1,ℓW2), p_WW*, ΔR(Z→ℓℓ,WW*), m_miss, E_miss).
  One or two sentences of text, without the note's interpretive paragraphs. The
  candidate-lepton momentum figures are left out. Referred to from Section 6.
  [App selection_kinematics, Figs. E.1–E.2]

## Cut entirely
- Note Table 1 (production cross sections) and Table 7 (samples) → text; production and background Feynman diagrams;
  limitations paragraph.
- App B (lepton-momentum and isolation plots), App C (flavour categories), App D (q²,
  acollinearity, pT studies, comparison plots), App E apart from the two BDT-input figures (FSR/boost discussion, candidate-lepton momenta), App F
  figures (feature importance, train/test and ROC plots at both energies).
- Interpretive asides: isolation footnote, "optimal f is not fundamental", "dedicated WW sample
  gives half the yield", the generator-level W-lepton matching footnote, and the commented-out text.
