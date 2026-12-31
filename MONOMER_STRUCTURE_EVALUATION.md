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
