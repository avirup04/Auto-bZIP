# Auto-bZIP: Rational Engineering of Aureochrome Heterodimers

A local Python pipeline for generating combinatorial bZIP mutant libraries against a fixed **`ToAureo1`** (`K0SY93`) scaffold, predicting 3D heterodimer structures via cloud APIs / ColabFold, and scoring binding stability.

## Project Goal
Engineer high-affinity, orthogonal bZIP heterodimers by mutating **only two target sites** on partner proteins while keeping **`ToAureo1`** and the partner's coiled-coil tail 100% unchanged:
1. **DNA-Binding Motif** ($n$ variants) — the underlined basic region (e.g., Aureochrome-signature Histidine `H` motifs).
2. **Heptad `'d'` Residue** ($m$ variants) — the 4th position anchor Leucine (`L`) mutated to hydrophobic alternatives (e.g., `I`, `V`, `A`).

## Folder Structure
```text
├── bZIP_Master_Reference-v2.xlsx   # Verified 174-entry bZIP dataset
├── generate_and_screen.py          # Generates n × m FASTA pairs + runs ESMFold API test
├── fasta_library/                  # Auto-generated FASTA batches for ColabFold
└── pdb_outputs/                    # Downloaded/predicted 3D .pdb structures