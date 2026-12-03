# Derya Hazal Yıldırım

M.Sc. Candidate in Chemistry, METU  
B.Sc. in Chemistry with a Double Major in Chemical Engineering, METU  
Ankara · yildirimderyahazal@gmail.com

---

I'm a chemistry graduate student working on functional polymers and electrochemistry,
in the lab and on the computer. The question I keep returning to: how much does a
reported number depend on choices that are rarely stated, such as which single
structure stands in for a flexible molecule, or which protocol produced an energy?

## Research software

**[ConformerLens](https://github.com/deryahazal/ConformerLens)**: does a property
taken from one conformer represent the molecule? In a reanalysis of 611 molecules
from a public benchmark, the lowest-energy conformer alone is off by more than 0.5 D
for 1 molecule in 9, even with coupled-cluster energies; Boltzmann averaging with DFT
energies cuts this about fivefold, and a cheap GFN2 screen flags the molecules at risk
(AUC 0.88). These results are preliminary; a pre-registered test on new molecules is
in preparation.

- **[CalcReview](https://github.com/deryahazal/CalcReview)**: checks whether the ORCA
  calculations behind an energy table used comparable protocols, with every value
  traced to its source line.
- **[ColorLab](https://github.com/deryahazal/ColorLab)**: turns spectroelectrochemical
  UV-Vis data into colour coordinates and colour-change paths for electrochromic films.
- **[LabCSV](https://github.com/deryahazal/labcsv)**: catches unit, decimal and column
  changes in instrument exports before analysis.

These started as scripts I wrote for my own research. In November 2026 I rebuilt them
as tested, versioned packages, each with a Zenodo DOI, so each repository's history
starts there. I designed the questions and the validation; LLM coding assistants
helped write the code, which I reviewed and tested myself.

## Interests

Organic materials for energy, electronics and sensing · electrochromism and
spectroelectrochemistry · conformer ensembles and computational protocols ·
reproducible data workflows, and machine learning for materials built on them.

**Working with:** Python · ORCA · CREST/xtb · RDKit · Spectroscopy · Electrochemistry

---

*Outside the lab: competing in underwater rugby nationally, chasing trails, and occasionally getting lost in new cities on purpose.*
