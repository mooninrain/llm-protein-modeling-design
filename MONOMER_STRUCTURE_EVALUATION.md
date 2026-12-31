# Protein Monomer Structure Prediction: Result Analysis

This document is a coding specification for an LLM. The LLM should implement a reproducible command-line tool that evaluates a predicted monomer structure against a ground-truth/reference structure and produces machine-readable metrics, tables, plots, and PyMOL visualizations.

## LLM coding task

Write a Python package and CLI named `analyze_monomer_structure` with the following interface:

```bash
python -m analyze_monomer_structure \
  --prediction predicted.pdb \
  --reference reference.pdb \
  --outdir results/ \
  --chain-pred A \
  --chain-ref A \
  --contact-cutoff 8.0 \
  --long-range-separation 24 \
  --top-k 1 2 5 10 \
  --run-pymol
```

The implementation must:

1. validate and normalize the input structures;
2. establish a deterministic residue correspondence;
3. compute the metrics below;
4. run clash analysis on the predicted PDB;
5. run DSSP on prediction and reference and compare secondary-structure composition;
6. generate PyMOL scripts, PNG figures, and an optional `.pse` session;
7. write `summary.json`, `residue_metrics.csv`, `contact_metrics.csv`, `clashes.csv`, `secondary_structure.csv`, and `run_manifest.json`.

The code must fail loudly when the two structures cannot be mapped or when a required external executable is missing. It must never silently compare the wrong chains or silently treat missing residues as correctly predicted.

## Inputs and normalization

### Required inputs

- `prediction`: predicted monomer PDB or mmCIF;
- `reference`: experimental/reference monomer PDB or mmCIF;
- optional chain IDs; if omitted, select the only protein chain or stop with an explicit ambiguity error.

### Normalization rules

- Parse standard amino-acid residues only for protein metrics by default.
- Preserve the original files; write normalized copies under `results/normalized/`.
- Remove alternate locations deterministically, using the highest-occupancy conformer and then the first alphabetic altloc as a tie-breaker.
- Use one representative residue atom for contact metrics: Cβ, except Cα for glycine.
- For atom-level lDDT and clash analysis, retain all available heavy atoms and record missing atoms.
- Normalize insertion codes and residue numbering through an explicit mapping table; never assume PDB residue numbers are contiguous.
- Record chain ID, residue ID, residue name, atom count, and mapping status in `residue_metrics.csv`.

### Residue correspondence

Use the following order:

1. If the prediction and reference sequences are identical after normalization, map by sequence position.
2. Otherwise, create a global sequence alignment using a documented algorithm and map aligned residue pairs only.
3. Report aligned length, gaps in each structure, sequence identity, sequence coverage, and unmapped residues.
4. Compute correspondence-dependent metrics only on mapped residues and report the denominator explicitly.

## 1. Structural similarity metrics

### 1.1 lDDT

Compute global lDDT and per-residue lDDT using a standard implementation, preferably OpenStructure/`ost` or another version-pinned implementation. lDDT is superposition-free and measures whether local interatomic distances in the prediction reproduce those in the reference.

Required outputs:

- global lDDT;
- per-residue lDDT;
- lDDT-Cα if supported;
- lDDT at the standard distance-difference thresholds 0.5, 1, 2, and 4 Å when supported;
- number of evaluated atom pairs and mapped residues;
- a per-residue plot aligned to sequence position.

Do not substitute pLDDT for lDDT. pLDDT is a prediction confidence estimate; lDDT here is a reference-dependent accuracy metric.

### 1.2 TM-score

Run a version-pinned `TM-align` or `US-align` executable and parse stdout without relying on fragile screen-scraping. Report both normalizations when available:

- TM-score normalized by reference length;
- TM-score normalized by prediction length;
- aligned length;
- RMSD over aligned residues;
- sequence identity in the structural alignment;
- alignment coverage for prediction and reference.

TM-score is a global fold/topology metric and must not be interpreted as local accuracy. Keep the raw tool output in `results/raw/tmalign.stdout`.

### 1.3 Additional typical metrics

Implement the following whenever the required inputs are available:

- Cα RMSD and backbone RMSD after structural alignment;
- GDT-TS and GDT-HA, using a standard implementation such as TM-score/US-align output or an equivalent validated implementation;
- aligned residue fraction and sequence identity;
- per-residue distance error after the chosen alignment;
- radius of gyration difference;
- secondary-structure agreement (Q3 accuracy and a 3×3 confusion matrix);
- optional MolProbity-style geometry metrics: bond-length outliers, bond-angle outliers, Ramachandran outliers, rotamer outliers, and all-atom clashscore.

Every metric must include its definition, tool/version, input subset, and denominator in `run_manifest.json`.

## 2. Long-range contact precision

### Contact definition

For residue pair `(i, j)`, define a contact when the distance between representative Cβ atoms is at most `contact_cutoff` Å; use Cα for glycine. The default cutoff is 8.0 Å.

Define a long-range pair as:

```text
abs(sequence_index(i) - sequence_index(j)) >= 24
```

The threshold must be configurable because some benchmarks use `>= 12` or another convention. Report the chosen value.

### Top-L/k precision

Let `L` be the number of residues in the evaluated reference sequence. For each `k` in `{1, 2, 5, 10}`:

```text
N_k = max(1, floor(L / k))
Top-L/k Precision = (# true long-range contacts among the N_k selected pairs) / N_k
```

The selected pairs must be ranked using a model-derived confidence or contact probability matrix when one is supplied. The tool must support:

- `.npz` or `.npy` contact-probability matrices;
- a CSV/TSV edge list with `i`, `j`, and `score`;
- a distance matrix, converted to a ranking by ascending predicted distance only when explicitly requested.

If no contact confidence matrix is supplied, the tool may report structure-derived contact enrichment, but it must label it `descriptive_structure_contact_precision` and must not claim it is a prediction precision benchmark.

Required outputs:

- precision at Top-L, Top-L/2, Top-L/5, and Top-L/10;
- number of selected pairs, true positives, false positives, and ignored pairs;
- long-range contact coverage/recall when the ranked list is available;
- precision-recall curve and contact-map figures;
- the exact pair list used for each Top-L/k calculation.

Exclude diagonal and duplicate pairs. Handle missing residues by removing those pairs from the eligible set and reporting the resulting denominator.

## 3. Non-bonded heavy-atom clash analysis

Compute clashes on the predicted structure using all pairs of non-bonded heavy atoms from different residues, excluding disulfide bridges.

### Clash definition

For atom pair `(i, j)`, let `d_ij` be the Euclidean distance and `r_i`, `r_j` be the literature van der Waals radii. With tolerance `τ = 1.5 Å`, define a clash when:

```text
d_ij < r_i + r_j - τ
```

The implementation must:

- exclude hydrogen atoms by element, not only by atom name;
- exclude atom pairs within the same residue;
- exclude covalently bonded pairs, including peptide-neighbor bonds;
- exclude known 1–3 bonded-neighbor pairs if the bond graph is available;
- exclude disulfide bridge pairs between cysteine sulfur atoms (`SG`–`SG`), including when the bridge is inferred from distance;
- use a documented van der Waals radius table, with source and version;
- avoid double counting `(i, j)` and `(j, i)`;
- use a spatial neighbor search rather than an O(N²) loop for large structures;
- record all clashes, not only the worst one.

Required outputs:

- total clash-pair count;
- clash density per 1,000 heavy atoms;
- clash density per 100 residues;
- minimum heavy-atom distance;
- maximum overlap `r_i + r_j - τ - d_ij`;
- per-residue clash counts and the top 20 residues;
- `clashes.csv` with atom identifiers, residue identifiers, elements, radii, distance, overlap, and exclusion status;
- a PyMOL selection script that highlights clash atoms and pairs.

The report must distinguish a geometric clash from a steric contact. A close contact is not automatically a clash unless it satisfies the formula above.

## 4. DSSP secondary-structure composition

Run `mkdssp` on both normalized structures. DSSP assigns secondary structure from coordinates; it does not predict secondary structure.

### Mapping to three states

Map DSSP codes to three coarse states:

```text
Helix:  H, G, I
Strand: E, B
Coil:   T, S, -, or blank
```

If the installed DSSP version emits additional codes such as poly-proline helix, record the code and mapping explicitly rather than silently dropping it.

For each structure, compute percentages over mapped protein residues with a valid DSSP assignment:

```text
percentage(state) = 100 * count(state) / count(valid mapped residues)
```

Required outputs:

- prediction and reference Helix/Strand/Coil percentages;
- absolute percentage-point differences for each state;
- per-residue DSSP assignments for both structures;
- Q3 accuracy, balanced accuracy, and a 3×3 confusion matrix on mapped residues;
- a grouped bar chart and a per-residue assignment comparison plot;
- raw `mkdssp` output and version in `results/raw/`.

Do not compare percentages if the chain mapping or valid-residue denominator differs without reporting that difference.

## 5. PyMOL visualization

Generate a deterministic PyMOL script and, if PyMOL is installed, execute it in headless mode.

The visualization must include:

1. prediction and reference aligned as separate objects;
2. cartoon representation colored by secondary structure;
3. prediction residues colored by per-residue lDDT or aligned distance error;
4. clash atoms shown as red spheres and clash bonds/pairs highlighted;
5. optional long-range contact pairs shown as dashed lines;
6. labels or a legend for the color scale;
7. a saved high-resolution PNG;
8. a saved `.pse` session containing the loaded structures, selections, views, and styling.

Use PyMOL commands such as `load`, `align` or a precomputed transformation, `show cartoon`, `color`, `distance`, `ray`, `png`, and `save`. The generated script must be runnable without interactive clicks. Save the exact script as `results/pymol/visualize.py` and the session as `results/pymol/analysis.pse` when the executable is available.

## 6. Output contract

The command must create this minimum layout:

```text
results/
├── summary.json
├── run_manifest.json
├── residue_metrics.csv
├── contact_metrics.csv
├── clashes.csv
├── secondary_structure.csv
├── figures/
│   ├── residue_lddt.png
│   ├── contact_map.png
│   ├── secondary_structure_composition.png
│   └── pymol_model_vs_reference.png
├── raw/
│   ├── tmalign.stdout
│   ├── prediction.dssp
│   └── reference.dssp
└── pymol/
    ├── visualize.py
    └── analysis.pse
```

`summary.json` should contain at least:

```json
{
  "input": {},
  "mapping": {},
  "structure_metrics": {},
  "contact_metrics": {},
  "clash_metrics": {},
  "secondary_structure_metrics": {},
  "tool_versions": {},
  "warnings": []
}
```

## 7. Verification and tests

The LLM-generated implementation must include unit and integration tests for:

- identical structures giving TM-score near 1 and lDDT near 1;
- a known rigid-body rotation preserving lDDT while requiring alignment for RMSD;
- a synthetic long-range contact matrix with hand-calculated Top-L/k precision;
- duplicate contact pairs not being double counted;
- a synthetic atom pair that is just below and just above the clash threshold;
- peptide bonds and disulfide bridges being excluded from clash counts;
- DSSP code-to-three-state mapping;
- missing residues and insertion codes not corrupting residue mapping;
- a missing external executable producing a clear error;
- rerunning the same command producing byte-stable CSV/JSON outputs except for timestamps.

The final report must state whether metrics are reference-dependent, whether any contact ranking was inferred from coordinates, and which parts of the analysis were skipped.

## References and tool documentation

- [lDDT paper and definition](https://pmc.ncbi.nlm.nih.gov/articles/PMC3799472/)
- [Swiss-Model lDDT documentation](https://swissmodel.expasy.org/lddt/)
- [TM-score / TM-align](https://zhanggroup.org/TM-score/)
- [TM-align command-line tool](https://www.zhanggroup.org/TM-align/)
- [DSSP / mkdssp documentation](https://github.com/PDB-REDO/dssp/blob/trunk/doc/mkdssp.html)
- [PyMOL command reference](https://pymol.org/pymol-command-reference/)
