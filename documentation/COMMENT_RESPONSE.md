# Response to annotated-manuscript comments

This revision uses the 26-page annotated journal manuscript as the source of
truth. The compiled output is `manuscript/main.pdf`; all editable source files
are in `manuscript/`.

| Comment theme | Revision applied |
|---|---|
| Section openings | Added substantive motivation and roadmap text before the first subsection of Sections 2--7, plus a deployment-design opening in Section 8. |
| Figure typography and arrows | Rebuilt Figures 1 and 11 as native LaTeX diagrams. They now inherit the manuscript font, use lateral arrows, a restrained grey palette and consistent spacing. |
| Empirical figure style | Regenerated Figure 2 with Latin Modern Roman and a restrained three-colour palette. |
| Captions and sources | Expanded short captions, added terminal punctuation and identified author calculations/design and the plotting method where relevant. Figure captions remain below figures and table captions above tables. |
| Symbols before use | Added a notation paragraph defining indices, hats, stars, the natural logarithm, `clip`, the positive-part operator and the indicator function before the model equations. Added local definitions for monthly and six-hour indices. |
| Discussion structure | Merged Discussion, Limitations and Conclusion into one continuous `Discussion and Conclusion` section and removed bold sub-part headings. |
| Appendix presentation | Added the explicit `Appendix` heading and retained lettered Appendix Sections A--D. The main text now references reconciliation, archived experiments, the stability design and companion-paper records. |
| References | Cross-checked cited metadata against publisher, central-bank, BIS and primary preprint records. Added complete entries for Auto.gov, Ormer, the Bank of Canada fragility paper, the BIS FX-spillover paper and the liquidation-dynamics preprint. Removed an unverifiable conference-reference claim. |
| Journal-version integrity | Preserved the corrected controller results, matched-credit analysis, observed ETH diagnostic, later-period replay and archived reconciliation contained in the annotated PDF's matching LaTeX source. |

## Scope note

The revisions improve exposition, notation, visual consistency and reference
traceability. They do not change the archived simulation outputs or convert the
off-chain research package into an audited on-chain deployment.
