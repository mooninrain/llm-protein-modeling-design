# Benchmark-level Rubrics and Automatic HTML Reporting

This document is a coding specification for an LLM. Given the result directories produced by [`MONOMER_STRUCTURE_EVALUATION.md`](MONOMER_STRUCTURE_EVALUATION.md), the LLM must implement a benchmark aggregator that evaluates an entire test set and automatically writes a self-contained HTML report.

## LLM coding task

Write a package and CLI named `build_structure_benchmark_report`:

```bash
python -m build_structure_benchmark_report \
  --manifest benchmark_manifest.csv \
  --results-root results/ \
  --outdir benchmark_report/
```

The implementation must:

1. load every case's `summary.json` and supporting CSV files;
2. validate case IDs, target IDs, prediction/reference paths, and evaluation status;
3. compute aggregate benchmark statistics;
4. preserve per-case values and denominators;
5. generate a self-contained `benchmark_report.html`;
6. write machine-readable `benchmark_summary.json` and `per_case_metrics.csv`;
7. include warnings for missing, skipped, failed, or incomparable metrics;
8. never convert unavailable metrics to zero.

## 1. Benchmark manifest

The minimum manifest columns are:

```text
case_id,target_id,prediction_path,reference_path,result_dir,split
```

Optional columns include:

```text
method,model_name,seed,sequence_length,expected_atom_mode,notes
```

Each `case_id` must be unique. The aggregator must stop on duplicate IDs unless an explicit `--allow-duplicates` option is provided, in which case duplicate handling must be visible in the report.

## 2. Benchmark-level rubric

Score each criterion from 0 to 4 using the same interpretation as the structure-level rubric:

| Criterion | Weight | Full-credit requirement |
| --- | ---: | --- |
| A. Case ingestion and validation | 15% | Loads all manifest cases, validates paths and schemas, detects duplicate/missing cases, and reports case-level status without silently dropping data. |
| B. Metric aggregation correctness | 25% | Correctly aggregates all available structure, contact, clash, and secondary-structure metrics with explicit denominators, valid-case counts, and missingness handling. |
| C. Combined summary table | 15% | Presents average metrics, clash counts/densities, and Helix/Strand/Coil percentages together in one clear benchmark summary. |
| D. Per-case data sheet | 15% | Provides one sortable/filterable row per case with all requested metrics, modes, status fields, and links to case artifacts. |
| E. HTML report quality | 15% | Produces a readable, self-contained HTML report with summary cards, tables, plots, warnings, and no required external network resources. |
| F. Reproducibility and auditability | 10% | Records command, timestamp, input manifest checksum, source result checksums, software versions, and aggregation policy. |
| G. Failure handling | 5% | Clearly distinguishes `computed`, `missing`, `skipped`, `failed`, and `not_comparable`; one bad case does not corrupt valid-case summaries. |

## 3. Aggregate metrics

### 3.1 Required average metrics

For each metric, report:

- arithmetic macro-average across valid cases;
- standard deviation;
- median;
- minimum and maximum;
- number of valid cases `n_valid`;
- number of missing/skipped/failed cases;
- the aggregation denominator and policy.

Required structural metrics include, where available:

- full-atom lDDT;
- Cα lDDT;
- TM-score normalized by reference length;
- TM-score normalized by prediction length;
- GDT-TS as a core global structure score alongside lDDT and TM-score;
- Cα RMSD (`rmsd_ca`), available for all valid mapped protein structures;
- backbone RMSD (`rmsd_backbone`) over the documented `N, CA, C, O` atom set when both structures contain those atoms;
- full-atom RMSD (`rmsd_all_atom`) over matched heavy atoms when both structures have all-atom coordinates;
- GDT-TS and GDT-HA;
- aligned coverage and sequence identity;
- Top-L, Top-L/2, Top-L/5, and Top-L/10 long-range contact precision;
- long-range contact recall when a ranked prediction list exists.

Required process sanity metrics include:

- selected primary-template coverage percentage;
- union-of-used-templates coverage percentage;
- number of templates used;
- number and percentage of target residues uncovered by templates.

Template coverage must be reported separately from structure-accuracy metrics and labeled `process_sanity_metrics`.

### 3.2 Clash summary

The combined aggregate table must include:

- average number of clash pairs per case;
- median and standard deviation of clash pairs;
- average clash density per 1,000 heavy atoms;
- average clash density per 100 residues;
- average maximum clash overlap;
- number and fraction of cases with zero clashes;
- number of cases where clash analysis was skipped because the prediction was Cα-only or incomplete.

Raw clash counts and densities must not be mixed. The report must show both the absolute count and the normalized density.

### 3.3 Secondary-structure composition summary

For each of prediction and reference, report the macro-average percentage of:

- Helix;
- Strand;
- Coil.

For each state, also report standard deviation, median, `n_valid`, and the mean absolute percentage-point difference between prediction and reference. Include aggregate Q3 accuracy and the aggregate 3×3 confusion matrix when per-residue DSSP comparisons are available.

Percentages must be averaged over cases, not pooled over all residues, unless a separate micro-average is explicitly labeled. The report must show both `macro_average` and, optionally, `micro_average` so large proteins cannot dominate the benchmark unnoticed.

## 4. Aggregate policy and missingness

The default policy is:

```text
macro average = mean(metric over cases with metric status == computed)
```

The following values are excluded from averages but counted in the report:

- `null`;
- `missing`;
- `skipped_ca_only`;
- `skipped_requires_all_atom`;
- `failed`;
- `not_comparable`.

The report must not use `0` as a placeholder for missing metrics. For every aggregate metric, include `n_total`, `n_valid`, `n_missing`, `n_skipped`, and `n_failed`.

If a metric mixes Cα-only and all-atom cases, split the aggregate by `comparison_atom_mode` and show a combined row only when the metric definition is identical across modes. For example, Cα lDDT may be combined; full-atom lDDT and clash counts must not be combined with Cα-only cases.

RMSD fields must remain separate in aggregate statistics. The report must show `rmsd_ca`, `rmsd_backbone`, and `rmsd_all_atom` as different rows, with their atom scope, alignment method, atom-pair denominator, and valid-case count. Never fill `rmsd_all_atom` from `rmsd_ca` or pool them into a generic `rmsd` average.

## 5. HTML report requirements

The output `benchmark_report.html` must be standalone: CSS, JavaScript, and small plots are embedded or stored under the report directory with relative paths. It must render offline with no CDN dependency.

### Required sections

#### A. Benchmark overview

Include:

- benchmark name and generation timestamp;
- total cases, valid cases, failed cases, and skipped cases;
- manifest path and checksum;
- software/tool versions;
- evaluation mode counts: Cα-only, backbone, all-atom, and mixed;
- a short data-quality warning block.

#### B. Combined aggregate summary

Show one combined table containing at least these columns:

```text
metric,subset_or_mode,mean,std,median,min,max,n_total,n_valid,n_missing,n_skipped,n_failed
```

The table must include the average structural metrics, contact metrics, clash metrics, and Helix/Strand/Coil percentages in the same report section. Use human-readable metric names but retain a stable machine-readable key in the HTML data attributes.

The core structural-score block must display lDDT, TM-score, and GDT-TS together, with their valid-case counts and aggregation denominators. GDT-HA may appear as an additional row but must not replace GDT-TS.

Recommended visual summaries:

- metric distribution plots for lDDT and TM-score;
- Top-L/k contact precision comparison;
- clash count/density distribution;
- grouped prediction-vs-reference Helix/Strand/Coil bar chart;
- valid/skipped/failed case counts.

#### C. Per-case data sheet

Provide a sortable and filterable HTML table with exactly one row per manifest case. Include at least:

```text
case_id,target_id,split,method,model_name,
prediction_atom_mode,reference_atom_mode,comparison_atom_mode,
lddt_all_atom,lddt_ca,tm_score_ref,tm_score_pred,
ca_rmsd,backbone_rmsd,gdt_ts,gdt_ha,aligned_coverage,sequence_identity,
selected_template_coverage_pct,union_template_coverage_pct,template_count_used,
template_uncovered_residues,
contact_precision_l,contact_precision_l_2,contact_precision_l_5,contact_precision_l_10,
contact_recall_l_5,
rmsd_ca,rmsd_backbone,rmsd_all_atom,
rmsd_ca_aligned_residues,rmsd_backbone_atom_pairs,rmsd_all_atom_atom_pairs,
clash_count,clash_density_per_1000_heavy_atoms,clash_density_per_100_residues,
prediction_helix_pct,prediction_strand_pct,prediction_coil_pct,
reference_helix_pct,reference_strand_pct,reference_coil_pct,
helix_abs_diff_pct, strand_abs_diff_pct, coil_abs_diff_pct,
q3_accuracy,analysis_status,warnings
```

Use `NA` display text for unavailable values while preserving JSON `null` in the machine-readable data. Add links from each row to the case's `summary.json`, figures, PyMOL session, and raw tool outputs when those files exist.

Also write the same row set to `per_case_metrics.csv` so the data sheet is downloadable and usable in a spreadsheet.

Each row must link to all three required PyMOL figures when available:

```text
pymol_prediction_only_png,pymol_reference_only_png,pymol_aligned_overlay_png
```

Each row must also link to case-level 2D maps when they exist:

```text
distance_map_png,distance_map_svg,contact_map_png,contact_map_svg,
distance_maps_npz,contact_maps_npz
```

#### E. 2D structure-map gallery

The HTML report must include a per-case gallery or expandable artifact panel for:

- predicted-vs-reference distance-map comparison;
- predicted-vs-reference binary contact-map comparison;
- PyMOL prediction-only visualization;
- PyMOL reference-only visualization;
- PyMOL aligned-overlay visualization.

The gallery must state the representative atom policy, contact cutoff, long-range sequence-separation threshold, and whether maps are Cα-only or all-atom-derived. For large benchmarks, lazy-load images or provide a case selector, but keep direct relative links to all image files.

#### D. Audit and warnings

Show:

- cases with missing result files;
- cases with failed external tools;
- Cα-only cases where clash/DSSP were skipped;
- cases with missing template manifests or unavailable template coverage;
- cases with incomplete residue mapping;
- metrics excluded from averages and the reason for exclusion;
- any mixed-mode aggregate split.

## 6. Output layout

```text
benchmark_report/
├── benchmark_report.html
├── benchmark_summary.json
├── per_case_metrics.csv
├── aggregate_metrics.csv
├── process_sanity_metrics.csv
├── assets/
│   ├── metric_distributions.svg
│   ├── contact_precision.svg
│   ├── clash_summary.svg
│   ├── secondary_structure.svg
│   └── template_coverage.svg
└── case_links/
    └── <case_id>.json
```

## 7. Acceptance tests

The LLM-generated report builder must include tests for:

- a two-case benchmark with complete all-atom results;
- a mixed benchmark containing Cα-only, backbone, and all-atom cases;
- correct macro-average and `n_valid` when one case skips clashes and DSSP;
- no conversion of missing metrics to zero;
- correct Top-L/k contact aggregation;
- correct selected-template and union-template coverage aggregation;
- template coverage missingness handled separately from structure accuracy;
- distance-map files and figures using the correct mapped residue order;
- binary contact-map TP/FP/FN visualization using the configured cutoff;
- GDT-TS displayed and aggregated alongside lDDT and TM-score;
- three distinct PyMOL figure links present for every case with successful visualization;
- correct separation and aggregation of Cα RMSD, backbone RMSD, and full-atom RMSD;
- Cα-only cases having `rmsd_ca` but null `rmsd_backbone` and `rmsd_all_atom` with explicit reasons;
- full-atom RMSD using matched heavy atoms and reporting its atom-pair denominator;
- correct average clash count and clash density as separate metrics;
- prediction/reference Helix/Strand/Coil averages and percentage-point differences;
- one and only one per-case table row per manifest case;
- stable sorting/filtering of the per-case data sheet;
- relative artifact links working when the report is opened offline;
- a failed case appearing in the warnings section without preventing report generation;
- JSON and CSV values matching the HTML table values.

## 8. Definition of done

The implementation is complete only when:

- `benchmark_report.html` opens locally without an internet connection;
- the combined summary includes average metrics, clash numbers/densities, and Helix/Strand/Coil percentages;
- the per-case data sheet contains every requested metric and every manifest case;
- all skipped metrics carry explicit reasons;
- `benchmark_summary.json` and `per_case_metrics.csv` can reproduce the visible summary;
- the report records the exact aggregation policy and tool versions.
