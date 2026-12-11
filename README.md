# 2,4,8-Trisubstituted Adamantyl Derivatives - Drug-Likeness Analysis

MSc Computational Chemistry Project extended to Cheminformatics.

## What I did
- Studied adamantyl cation stability with EDA / NBO / ESP in MSc thesis
- Extended it here: Calculated MW, LogP, Lipinski Rule for 5 derivatives
- Substituents at 3 bridgehead positions: CH3, F, Cl, Br, I

## Results
| Derivative | MW | LogP | Lipinski |
|---|---|---|---|
| Tri-CH3 | 178.3 | 4.00 | PASS |
| Tri-F | 190.2 | 3.11 | PASS |
| Tri-Cl | 239.6 | 3.92 | PASS |
| Tri-Br | 372.9 | 4.39 | PASS |
| Tri-I | 513.9 | 4.51 | FAIL - MW > 500 |

## Key Finding
Tri-F is most drug-like (lowest LogP), Tri-I fails Lipinski.
Electronic stability (from EDA) vs Drug-likeness shows opposite trend - important for drug design.

## Tools
Python, RDKit, Google Colab (done entirely on Android phone)
