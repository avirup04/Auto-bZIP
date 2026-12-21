# Auto-bZIP

This is a small computational biology project I worked on to test how single mutations in the dimerization zipper affect bZIP pairing between *ToAureo1* and *PtAuero1*.

I kept the DNA-binding region unchanged and only mutated the heptad **'d' residue (position 42, Chain B)** to **I**, **L**, or **V** across two *PtAuero1* motifs (`NRILARRTR` and `NREHAKRSR`). Pairing those 6 variants with *ToAureo1*, plus 1 untouched *ToAureo1* homodimer as the control, gave 7 complexes in total.

## Tools Used
- **ColabFold (AlphaFold2-Multimer)** – to predict the 3D structures and get `ipTM` scores (`rank_001` models)
- **Biopython** – to check sequence indices, motif positions, H-bonds, salt bridges, and backbone RMSD
- **PRODIGY** – to predict binding energy ($\Delta G$) and $K_d$ at 25 °C
- **1YSA.pdb** – crystal structure used to align the dimers and check DNA fit (RMSD, contacts $\le 4.0$ Å, clashes $< 2.0$ Å)
- **UCSF ChimeraX** – to render all 7 structures from the exact same camera angle

## Naming Format
Heterodimers are named as `PtAuero1_<Motif>_d<AA>`.
For example: `PtAuero1_NRILARRTR_dI` has the `NRILARRTR` motif with Isoleucine (`I`) at position 42.

## Quick Results

| Complex | Motif | 'd' Res | ipTM | $\Delta G$ (kcal/mol) | $K_d$ (µM) | RMSD to 1YSA (Å) | DNA Contacts | Clashes |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| PtAuero1_NRILARRTR_dV | NRILARRTR | V (42) | **0.76** | -5.8 | 58 | 3.560 | 273 | 13 |
| PtAuero1_NRILARRTR_dI | NRILARRTR | I (42) | 0.75 | **-6.0** | **37** | **3.503** | **291** | 14 |
| PtAuero1_NRILARRTR_dL | NRILARRTR | L (42) | 0.75 | -5.5 | 99 | 3.560 | 285 | 18 |
| PtAuero1_NREHAKRSR_dI | NREHAKRSR | I (42) | 0.74 | **-6.0** | 39 | 3.583 | 260 | **11** |
| PtAuero1_NREHAKRSR_dL | NREHAKRSR | L (42) | 0.74 | **-6.0** | **37** | 3.525 | 279 | 15 |
| PtAuero1_NREHAKRSR_dV | NREHAKRSR | V (42) | 0.74 | **-6.0** | 39 | 3.585 | 286 | 15 |
| Control_ToAureo1_Homodimer | Control | WT | 0.67 | -7.4 | 3.5 | 4.070 | 236 | 17 |

## Main Takeaway
All 6 engineered heterodimers had better AlphaFold confidence (`ipTM` 0.74–0.76 vs 0.67), closer alignment to `1YSA` (3.503–3.585 Å vs 4.070 Å), and more DNA contacts (260–291 vs 236) than the wild-type control. Overall, **`PtAuero1_NRILARRTR_dI`** gave the best balance across DNA fit, contacts, and binding energy.

## Credits
Guided by Dr. Devrani Mitra (Presidency University, Kolkata).
