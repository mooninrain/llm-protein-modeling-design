# Protein Monomer Structure Prediction: Result Analysis

This document is a coding specification for an LLM. The LLM should implement a reproducible command-line tool that evaluates a predicted monomer structure against a ground-truth/reference structure and produces machine-readable metrics, tables, plots, and PyMOL visualizations. The tool must support both Cα-only PDB files and all-atom PDB/mmCIF files without silently applying all-atom metrics to Cα-only input.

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
6. calculate the coverage of the template structures actually used during prediction;
7. generate PyMOL scripts, 2D distance/contact maps, PNG figures, and an optional `.pse` session;
8. write `summary.json`, `residue_metrics.csv`, `contact_metrics.csv`, `clashes.csv`, `secondary_structure.csv`, `template_coverage.csv`, and `run_manifest.json`.

The tool must detect the atom completeness of each input independently and expose it in the report:

| Structure mode | Detection rule | Metrics allowed |
| --- | --- | --- |
| `ca_only` | Protein residues contain only one representative Cα atom, with no complete backbone | Cα-based lDDT, TM-score, Cα RMSD, GDT-style scores, residue mapping, contacts, and visualization; no full-atom clash count or standard DSSP |
| `backbone` | Most mapped residues contain N, Cα, C, and O, but side chains are incomplete | Cα/backbone metrics, contacts, and DSSP if `mkdssp` accepts the structure; no all-heavy-atom clash analysis; report missing side chains |
| `all_atom` | Mapped residues have the expected heavy-atom content subject to legitimate omissions | Full-atom lDDT, all-atom clash analysis, DSSP, all other metrics, and visualization |

When prediction and reference have different modes, use the most restrictive common metric mode. For example, an `all_atom` reference versus a `ca_only` prediction must be evaluated with Cα-only structural metrics; it must not receive a full-atom lDDT or clash score. The report must contain `comparison_atom_mode`, `prediction_atom_mode`, `reference_atom_mode`, and a list of skipped metrics with reasons.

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
- Classify each residue as `ca_only`, `backbone_complete`, `sidechain_partial`, or `all_atom_like`; summarize the classification per input before computing metrics.
- Do not manufacture missing N, C, O, Cβ, or side-chain atoms by copying coordinates or by adding idealized atoms. If a downstream tool needs completed atoms, that repair must be a separate, explicitly named preprocessing step and all repaired-atom metrics must be labeled as such.

### Cα-only handling

For a Cα-only structure:

- use Cα as the representative atom for all contact calculations, including glycine;
- calculate Cα lDDT only, and label it `lddt_ca` rather than `lddt_all_atom`;
- calculate TM-score, aligned Cα RMSD, GDT-style scores, residue mapping, sequence coverage, and contact metrics normally;
- do not infer side-chain positions, hydrogen bonds, atom clashes, or solvent accessibility from the Cα trace;
- do not report standard DSSP percentages unless the input actually contains the backbone atoms required by `mkdssp`;
- do not count Cα–Cα proximity as a heavy-atom clash;
- use a ribbon/cartoon or Cα trace representation in PyMOL and clearly label the structure as Cα-only.

For a mixed Cα-only/all-atom comparison, the reference may still provide the sequence and its DSSP annotation, but the prediction's secondary-structure composition is `unavailable` unless a separate secondary-structure predictor is explicitly supplied. A coordinate-only approximation must never be called DSSP.

### Residue correspondence

Use the following order:

1. If the prediction and reference sequences are identical after normalization, map by sequence position.
2. Otherwise, create a global sequence alignment using a documented algorithm and map aligned residue pairs only.
3. Report aligned length, gaps in each structure, sequence identity, sequence coverage, and unmapped residues.
4. Compute correspondence-dependent metrics only on mapped residues and report the denominator explicitly.

## 1. Template-structure coverage sanity check

Template coverage is a process/sanity-check metric, not a prediction-accuracy metric. It measures how much of the target sequence was covered by the template structures actually used by the modeling run.

### Required template input

The evaluator must accept a machine-readable template manifest, for example:

```text
template_id,template_chain,target_residue_indices,template_residue_indices,
aligned_residue_count,template_length,alignment_score,template_resolution
```

The implementation may also accept an AF2/AF3-specific alignment export, but it must normalize it into the same internal schema and preserve the raw source file. If no template manifest is available, report `template_coverage_status = unavailable_no_template_manifest`; do not infer template use from the final PDB alone.

### Coverage definitions

For target length `L`:

```text
per_template_coverage_pct = 100 * aligned_target_residues_for_template / L
union_template_coverage_pct = 100 * target_residues_covered_by_at_least_one_used_template / L
selected_template_coverage_pct = 100 * target_residues_covered_by_the_selected_primary_template / L
```

The report must distinguish `selected_template_coverage_pct` from `union_template_coverage_pct`, report `template_count_used`, and list covered and uncovered target residues. Overlapping templates must not double count target residues.

Required outputs:

- `template_coverage.csv` with one row per template and a summary row;
- selected, union, and per-template coverage percentages;
- a target-position coverage track showing covered/uncovered residues;
- a warning when the final model contains long regions outside template coverage;
- exact template IDs, database/version, alignment source, and cutoff date in `run_manifest.json`.

Do not combine template coverage with lDDT/TM-score into one accuracy score. In the benchmark report, label it as `process_sanity_metrics`.

## 2. Structural similarity metrics

### 2.1 lDDT

Compute global and per-residue lDDT using a standard implementation, preferably OpenStructure/`ost` or another version-pinned implementation. lDDT is superposition-free and measures whether local interatomic distances in the prediction reproduce those in the reference.

Select the lDDT atom scope from the common comparison mode:

- `all_atom`: compute the full-atom lDDT when corresponding atoms are available;
- `backbone`: compute a documented backbone scope, preferably Cα-only for consistency across partial structures;
- `ca_only`: compute Cα-only lDDT and report that side-chain accuracy was not assessed.

Required outputs:

- global lDDT;
- per-residue lDDT;
- lDDT-Cα if supported;
- lDDT at the standard distance-difference thresholds 0.5, 1, 2, and 4 Å when supported;
- number of evaluated atom pairs and mapped residues;
- atom scope (`all_atom`, `backbone`, or `ca_only`) and a reason when full-atom lDDT was unavailable;
- a per-residue plot aligned to sequence position.

Do not substitute pLDDT for lDDT. pLDDT is a prediction confidence estimate; lDDT here is a reference-dependent accuracy metric.

### 2.2 TM-score

Run a version-pinned `TM-align` or `US-align` executable and parse stdout without relying on fragile screen-scraping. Report both normalizations when available:

- TM-score normalized by reference length;
- TM-score normalized by prediction length;
- aligned length;
- RMSD over aligned residues;
- sequence identity in the structural alignment;
- alignment coverage for prediction and reference.

TM-score is a global fold/topology metric and must not be interpreted as local accuracy. Keep the raw tool output in `results/raw/tmalign.stdout`.

### 2.3 Core GDT-TS score

Compute and report GDT-TS alongside global lDDT and TM-score for every case where a valid reference comparison exists. Prefer the value from the version-pinned TM-align/US-align implementation; otherwise use a documented, validated implementation.

Required outputs:

- `gdt_ts` in the range and scale defined by the selected implementation;
- the underlying aligned residue set and denominator;
- the four distance thresholds or equivalent components used by the implementation;
- tool version and raw stdout in `results/raw/`.

GDT-TS must appear in the same core metric bundle as `lddt`, `tm_score_ref`, and `tm_score_pred`. Do not replace GDT-TS with GDT-HA; GDT-HA may be reported as an additional metric.

### 2.4 RMSD: Cα, backbone, and full atom

Report RMSD with an explicit atom scope. RMSD must be calculated after a documented least-squares/Kabsch superposition of the mapped atom pairs; also report the number of atom pairs and residues included.

#### Cα RMSD (`rmsd_ca`)

- Available for `ca_only`, `backbone`, and `all_atom` structures.
- Use one Cα atom per mapped residue.
- This is the primary RMSD for Cα-only predictions and must not be replaced by zero or marked as full-atom RMSD.
- Report `rmsd_ca_aligned_residues`, sequence coverage, and the alignment method.

#### Backbone RMSD (`rmsd_backbone`)

- Available only when both structures contain the mapped backbone atoms N, Cα, C, and O, unless a narrower scope is explicitly requested.
- The default backbone atom set is `N, CA, C, O`.
- If only Cα is present, set `rmsd_backbone = null` with reason `requires_backbone_atoms`.

#### Full-atom RMSD (`rmsd_all_atom`)

- Available only when both structures are `all_atom` or contain an explicitly declared common all-heavy-atom subset.
- Match atoms by chain, residue mapping, residue name, atom name, and alternate-location policy.
- Exclude hydrogens by default and report whether heteroatoms/ligands were excluded.
- Require a minimum atom-pair count and report missing atoms; do not fabricate missing side chains.
- If either structure is Cα-only or backbone-only, set `rmsd_all_atom = null` with reason `requires_all_atom_coordinates`.

The report must include all applicable RMSDs together, never a single ambiguous field called only `rmsd`:

```text
rmsd_ca,rmsd_backbone,rmsd_all_atom,
rmsd_ca_aligned_residues,rmsd_backbone_atom_pairs,rmsd_all_atom_atom_pairs
```

Do not compare Cα RMSD and full-atom RMSD as interchangeable scores. Cα RMSD assesses fold/backbone placement; full-atom RMSD additionally reflects side-chain packing and local atom placement.

### 2.5 Additional typical metrics

Implement the following whenever the required inputs are available:

- Cα RMSD, backbone RMSD, and full-atom RMSD after structural alignment, subject to the atom-scope rules above;
- GDT-HA, using a standard implementation such as TM-score/US-align output or an equivalent validated implementation;
- aligned residue fraction and sequence identity;
- per-residue distance error after the chosen alignment;
- radius of gyration difference;
- secondary-structure agreement (Q3 accuracy and a 3×3 confusion matrix);
- optional MolProbity-style geometry metrics: bond-length outliers, bond-angle outliers, Ramachandran outliers, rotamer outliers, and all-atom clashscore.

For Cα-only input, omit full-atom RMSD, bond geometry, Ramachandran, rotamer, and all-atom clashscore metrics. Emit them as `null` with a machine-readable reason such as `requires_all_atom_or_backbone_coordinates` rather than returning zero.

Every metric must include its definition, tool/version, input subset, and denominator in `run_manifest.json`.

## 3. Long-range contact precision

### Contact definition

For residue pair `(i, j)`, define a contact when the distance between representative atoms is at most `contact_cutoff` Å. Use Cβ except for glycine; for a `ca_only` structure, use Cα for every residue. The default cutoff is 8.0 Å. The selected representative atom must be recorded in `contact_metrics.csv`.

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

## 4. Non-bonded heavy-atom clash analysis

Compute clashes on the predicted structure using all pairs of non-bonded heavy atoms from different residues, excluding disulfide bridges. This analysis is valid only for `all_atom` input (or an explicitly declared atom-complete subset). For `ca_only` and partial-backbone input, set clash metrics to `null`, write an empty `clashes.csv` with the correct schema, and state `clash_analysis_status = skipped_requires_all_atom`.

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

Never apply the clash formula to Cα-only coordinates. A Cα trace does not contain the heavy atoms or covalent graph needed to distinguish a real steric clash from a legitimate backbone geometry.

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

## 5. DSSP secondary-structure composition

Run `mkdssp` on both normalized structures when the input contains sufficient backbone atoms and the executable accepts the files. DSSP assigns secondary structure from coordinates; it does not predict secondary structure. A Cα-only structure does not contain the hydrogen-bond and backbone geometry required for standard DSSP, so its DSSP result must be `unavailable`, not an inferred percentage.

The implementation must record a status for each structure: `computed`, `failed`, `skipped_ca_only`, or `skipped_incomplete_backbone`. If only one structure has DSSP, report the available composition but do not compute a prediction-vs-reference composition difference or Q3 score.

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

For a Cα-only prediction versus an all-atom reference, the output should still include the reference's Helix/Strand/Coil percentages, but prediction percentages and all DSSP agreement metrics must be `null` with an explicit reason. If a separate sequence-to-secondary-structure predictor is provided, it must be reported under a different metric namespace such as `predicted_ss3`, not merged with DSSP.

## 6. 2D distance-map and contact-map visualization

The evaluator must generate 2D maps in addition to the 3D PyMOL view. All maps must use the same residue correspondence and representative-atom policy as the contact metrics.

### 6.1 Distance-map comparison

Build an `L × L` pairwise distance matrix for prediction and reference using Cβ atoms, Cα for glycine, and Cα for every residue when the structure is Cα-only. Use mapped target residues in the same order for both structures.

Generate a figure with at least four panels:

1. prediction distance map in Å;
2. reference distance map in Å;
3. signed difference map `prediction - reference` in Å;
4. absolute difference map `abs(prediction - reference)` in Å.

Missing residues or missing representative atoms must be masked and displayed as `NA`, never as zero distance. Use the same color scale for prediction and reference and a diverging scale centered at zero for the signed difference.

Required files:

- `figures/distance_map_comparison.png`;
- `figures/distance_map_comparison.svg`;
- `distance_maps.npz` containing matrices, residue indices, mapping mask, and cutoff metadata.

### 6.2 Binary contact-map comparison

Use the configured contact cutoff, default 8.0 Å, to convert each distance matrix into a binary contact map. Exclude diagonal entries and use an explicit sequence-separation mask for long-range maps.

Generate a figure with at least four panels:

1. predicted binary contact map;
2. reference binary contact map;
3. true-positive / false-positive / false-negative map;
4. long-range contact disagreement map or a clearly labeled difference map.

Required files:

- `figures/contact_map_comparison.png`;
- `figures/contact_map_comparison.svg`;
- `contact_maps.npz` containing prediction/reference maps, long-range mask, residue indices, and contact cutoff.

The legend must state the representative atom policy, cutoff, and long-range sequence-separation threshold. These maps are descriptive structure comparisons; contact precision/recall must still use the ranked contact-list procedure when a prediction score matrix exists.

## 7. PyMOL visualization

Generate a deterministic PyMOL script and, if PyMOL is installed, execute it in headless mode.

The visualization must produce three separate required figures, not only one overlay:

1. prediction structure alone;
2. ground-truth/reference structure alone;
3. prediction aligned with ground truth in a shared coordinate frame.

The visualization must include:

1. prediction and reference aligned as separate objects for the overlay figure;
2. cartoon representation colored by secondary structure;
3. prediction residues colored by per-residue lDDT or aligned distance error;
4. clash atoms shown as red spheres and clash bonds/pairs highlighted;
5. optional long-range contact pairs shown as dashed lines;
6. labels or a legend for the color scale;
7. a saved high-resolution PNG for each of the three required views;
8. a saved `.pse` session containing the loaded structures, selections, views, and styling;
9. separate PyMOL scripts or named scenes for prediction-only, reference-only, and aligned-overlay views.

Required figure names:

- `figures/pymol_prediction_only.png`;
- `figures/pymol_reference_only.png`;
- `figures/pymol_aligned_overlay.png`.

The prediction-only and reference-only figures must not accidentally reuse the overlay transformation or camera framing without recording that choice. The overlay figure must state which object was used as the alignment/reference frame.

Mode-specific visualization requirements:

- For `all_atom`, show the all-atom model in cartoon plus optional sticks for selected residues and red clash spheres/pairs.
- For `backbone`, show cartoon and backbone sticks only; do not imply that missing side-chain atoms were evaluated.
- For `ca_only`, show a Cα trace or cartoon if PyMOL can render it, plus Cα spheres for mapped/unmapped residues. Do not draw clash selections, side-chain contacts, or atom-level lDDT that were not computed.
- For mixed-mode comparisons, use distinct object names and a legend that states the common comparison mode.

Use PyMOL commands such as `load`, `align` or a precomputed transformation, `show cartoon`, `color`, `distance`, `ray`, `png`, and `save`. The generated script must be runnable without interactive clicks. Save the exact script as `results/pymol/visualize.py` and the session as `results/pymol/analysis.pse` when the executable is available.

## 8. Output contract

The command must create this minimum layout:

```text
results/
├── summary.json
├── run_manifest.json
├── residue_metrics.csv
├── contact_metrics.csv
├── clashes.csv
├── secondary_structure.csv
├── template_coverage.csv
├── figures/
│   ├── residue_lddt.png
│   ├── contact_map.png
│   ├── contact_map_comparison.png
│   ├── distance_map_comparison.png
│   ├── secondary_structure_composition.png
│   ├── template_coverage.png
│   ├── pymol_prediction_only.png
│   ├── pymol_reference_only.png
│   └── pymol_aligned_overlay.png
├── distance_maps.npz
├── contact_maps.npz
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
  "structure_metrics": {
    "rmsd_ca": null,
    "rmsd_backbone": null,
    "rmsd_all_atom": null
  },
  "contact_metrics": {},
  "clash_metrics": {},
  "secondary_structure_metrics": {},
  "tool_versions": {},
  "warnings": []
}
```

It must also contain these mode and availability fields:

```json
{
  "prediction_atom_mode": "ca_only | backbone | all_atom",
  "reference_atom_mode": "ca_only | backbone | all_atom",
  "comparison_atom_mode": "ca_only | backbone | all_atom",
  "metric_availability": {
    "lddt_all_atom": {"status": "computed | skipped", "reason": null},
    "clashes": {"status": "computed | skipped", "reason": null},
    "dssp_prediction": {"status": "computed | skipped", "reason": null},
    "dssp_reference": {"status": "computed | skipped", "reason": null}
  }
}
```

## 9. Verification and tests

The LLM-generated implementation must include unit and integration tests for:

- identical structures giving TM-score near 1 and lDDT near 1;
- a known rigid-body rotation preserving lDDT while requiring alignment for RMSD;
- a synthetic long-range contact matrix with hand-calculated Top-L/k precision;
- duplicate contact pairs not being double counted;
- a synthetic atom pair that is just below and just above the clash threshold;
- peptide bonds and disulfide bridges being excluded from clash counts;
- DSSP code-to-three-state mapping;
- missing residues and insertion codes not corrupting residue mapping;
- a Cα-only prediction versus an all-atom reference computing Cα-only metrics and skipping clashes/DSSP with explicit reasons;
- two Cα-only structures computing contacts and Cα structural metrics without fabricating side-chain atoms;
- a backbone-only structure being distinguished from an all-atom structure;
- a malformed Cα-only PDB not being silently upgraded to all-atom;
- selected-template and union-template coverage matching a hand-calculated alignment example;
- overlapping templates not double counting target residues;
- distance maps using Cα representatives for Cα-only structures and masking missing residues;
- contact maps using the configured cutoff and producing correct TP/FP/FN pixels;
- GDT-TS being computed, parsed, and reported alongside lDDT and TM-score;
- three distinct PyMOL figures being generated for prediction-only, reference-only, and aligned-overlay views;
- a missing external executable producing a clear error;
- rerunning the same command producing byte-stable CSV/JSON outputs except for timestamps.

The final report must state whether metrics are reference-dependent, whether any contact ranking was inferred from coordinates, and which parts of the analysis were skipped.

## References and tool documentation

