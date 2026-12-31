# Protein Structure Refinement Rubrics

This is an **independent refinement track**. It must not be merged into the earlier protein structure prediction coding pipeline. The prediction pipeline supplies an initial predicted structure and its artifacts; this track starts from that output and evaluates whether an LLM can reason over pairwise geometric representations, propose valid refinements, and close the loop through a structure generator.

The central hypothesis is that LLMs may have useful native abilities for reasoning over distograms, contact maps, distance constraints, torsion-angle patterns, and structured geometric feedback, even when they are not competitive with specialized folding models for sequence-only structure generation.

## 0. Scope and strict separation from the prediction track

The refinement track must use a separate command, configuration, output directory, and evaluation manifest:

```bash
python -m refine_protein_structure \
  --initial-structure initial_prediction.pdb \
  --reference reference.pdb \
  --sequence target.fasta \
  --outdir refinement_case/
```

The initial structure, reference, sequence, and all upstream artifacts must be treated as immutable inputs. Refinement may call the existing structure-rebuilding pipeline, but it must record that call as a downstream reconstruction step rather than silently modifying the original prediction run.

### Required upstream artifacts

The refinement runner should request:

- the initial predicted PDB/mmCIF;
- the target sequence and chain mapping;
- the ground-truth/reference PDB/mmCIF for training and evaluation only;
- upstream `summary.json`, `run_manifest.json`, contact/distance maps, and template manifest when available;
- the exact command, model version, database version, and seed used by the previous prediction pipeline.

At the time this rubric was written, the current workspace contains the rubric documents but does **not** expose previous prediction-pipeline logs or completed case result directories. The implementation must therefore fail with a clear `upstream_artifacts_unavailable` status and request their path rather than fabricate an initial-prediction provenance record.

## 1. Required refinement manifest and split policy

Create a versioned `refinement_manifest.csv` with at least:

```text
case_id,target_id,sequence_path,initial_prediction_path,
reference_path,upstream_result_dir,split,cluster_id
```

Recommended optional fields:

```text
source_pdb_id,chain_id,initial_model_name,initial_seed,
template_manifest_path,upstream_log_path,notes
```

### Leakage rules

- Split by sequence cluster or structural family, not by random PDB rows alone.
- No target, close homolog, or near-identical chain may appear in both train and evaluation splits.
- Ground-truth structures may supervise heuristic learning on the training split only.
- Ground-truth distance maps, contact maps, angles, and evaluation metrics must never be passed to the LLM during test-time refinement.
- The evaluator may use the reference after the refinement is complete to calculate metrics.
- The upper-bound model may use the same input information available to that model, but it must not receive the evaluation reference unless the baseline is explicitly labeled an oracle control.

## 2. Common representations

Every refinement method must record the representation it edits and its conversion policy.

### 2.1 Distogram

Represent each residue pair `(i, j)` by a distribution over distance bins. The implementation must record:

- atom definition: Cβ with Cα for glycine, or all-atom/atom-pair scope;
- bin edges and units;
- matrix shape and residue order;
- symmetry policy for `(i, j)` and `(j, i)`;
- missing-residue mask;
- confidence or entropy per pair.

The edited distogram must satisfy basic constraints before structure reconstruction:

- symmetry where the representation is pairwise symmetric;
- diagonal masking;
- valid probability normalization or an explicit continuous-distance format;
- chain-connectivity and local-distance sanity checks;
- no impossible negative distances;
- a documented treatment of uncertain or masked pairs.

### 2.2 Distance matrix

Store a continuous `L × L` distance matrix separately from a probabilistic distogram. Report whether the matrix came from a model, a PDB, or an LLM edit. Never call a continuous matrix a distogram unless it has a declared binning/distribution representation.

### 2.3 Torsion and orientation representation

Optionally encode:

- backbone torsions `φ`, `ψ`, and `ω`;
- side-chain χ angles when all-atom coordinates exist;
- local frame orientations or residue-pair orientations;
- secondary-structure tokens and residue-level uncertainty.

Angles must be represented with periodicity-aware features such as sine/cosine pairs or circular distributions. A raw angle average is invalid across the `−π/π` boundary.

## 3. Upper-bound baseline: model-in-the-loop distogram refinement

### 3.1 Purpose

This is the fixed upper-bound reference baseline for heuristic learning methods. It measures how much refinement is achievable when a pretrained AlphaFold-like structure generator can be steered through its pairwise geometric interface. It is an **upper-bound baseline for this benchmark**, not a mathematical upper bound on all possible refinement methods.

The design is inspired by [TALKFOLD](https://arxiv.org/pdf/2612.45825), which uses an LLM to inspect an initial structure and distogram, produce distance clauses, update pair representations, and regenerate a structure. The implementation may differ from TALKFOLD and must not claim to reproduce its exact method unless it actually does.

### 3.2 Model backends

Evaluate the baseline with each available AlphaFold-like backend independently:

- MOL-1;
- BOLTZ-2;
- OPENFOLD3;
- ESMFOLD2.

The backend adapter must expose:

```text
initial_structure -> pair/distogram representation -> constrained update -> regenerated structure
```

Not every model exposes the same pair representation or accepts the same control mechanism. The adapter must record `backend`, `backend_version`, `control_interface`, `frozen_weights`, `random_seed`, and unsupported operations. If a backend cannot accept distogram-style updates, report `not_supported_by_backend`; do not substitute an unrelated prompt-only run.

### 3.3 Upper-bound protocol

For each case and backend:

1. Generate an unsteered baseline from the same input and seed policy.
2. Compute the initial structure's distance map, contact map, distogram, confidence, and structural metrics.
3. Give the LLM the initial representation, the task prompt, and the allowed biological context, but not the evaluation reference.
4. Ask the LLM to emit structured distance clauses or pairwise updates.
5. Apply the updates to the frozen model's pair representation or documented control interface.
6. Regenerate one or more structures.
7. Run the full evaluation suite.
8. Store every proposed clause, validation result, rejected edit, model output, and final structure.

Use a fixed maximum number of refinement rounds and report best-of-1 and best-of-N separately. The selection rule for best-of-N must be defined without using the ground truth at test time; allowed choices include model confidence, self-consistency, geometric validity, or a held-out critic.

### 3.4 Upper-bound outputs

```text
upper_bound/
├── backend_runs.csv
├── initial_vs_refined_metrics.csv
├── clauses/
├── edited_distograms/
├── regenerated_structures/
├── raw_backend_outputs/
└── upper_bound_summary.json
```

The summary must report the delta from the unsteered baseline for lDDT, TM-score, GDT-TS, RMSD, Top-L/k contact precision, clash metrics, and DSSP composition. This baseline becomes the reference line for all heuristic-learning methods.

## 4. Heuristic learning track

### 4.1 Training data

Use the whole monomer PDB dataset used for AlphaFold3 training **only after the exact dataset manifest, release, chain filters, and license are available**. For every training case, pair:

```text
(sequence, initial_prediction_from_previous_pipeline, ground_truth_structure)
```

The initial prediction must be generated by the earlier coding-agent pipeline under a recorded configuration. The reference structure supplies training-time target geometry and evaluation-time labels, but the test-time LLM must not see it.

If the previous pipeline logs or result directories are unavailable, stop dataset construction with an explicit `upstream_artifacts_unavailable` report and ask for the log/result root. Do not regenerate only some cases and silently mix provenance.

### 4.2 Method A — figure-based map editing

Create standardized figure inputs for the LLM:

- initial distance map;
- initial binary contact map;
- optional distogram heatmap with bin legend;
- residue index axes and chain breaks;
- uncertainty/entropy overlay;
- optional secondary-structure and template-coverage tracks.

Ask the LLM to inspect the figure and return a structured edit file rather than an unparseable free-form answer:

```json
{
  "edits": [
    {
      "i": 42,
      "j": 117,
      "operation": "increase_contact_probability",
      "target_distance": 8.0,
      "tolerance": 2.0,
      "confidence": 0.7,
      "reason_code": "long_range_diagonal_consistency"
    }
  ],
  "stop_reason": "..."
}
```

The parser must reject edits with invalid residue indices, asymmetric conflicts, impossible distances, or unsupported operations. The LLM may propose a small number of high-confidence edits per round; it must not rewrite the entire map without an audit trail.

### 4.3 Method B — native 2D distogram/angle reasoning

Provide the LLM with a numerical or tokenized representation in addition to the rendered figure:

- binned pairwise distance distributions;
- contact probabilities and entropy;
- torsion-angle distributions;
- secondary-structure tokens;
- local confidence and template-coverage masks;
- optional pairwise orientation bins.

Ask the LLM to iteratively:

1. identify inconsistent or low-confidence regions;
2. propose local pairwise updates or angle updates;
3. run geometric sanity checks;
4. compare the updated representation to the previous round;
5. stop when no valid improvement proposal remains or the round limit is reached.

At every round, record the edited representation, the reason codes, the validator output, and whether the reconstruction improved geometry without using test-time ground truth.

### 4.4 Method C — distogram reconstruction and feedback

After each accepted distogram or angle update, call the existing structure-rebuilding coding pipeline to reconstruct a PDB/mmCIF. The refinement runner must treat that pipeline as a black-box reconstruction backend and record:

- exact input representation;
- exact command and code version;
- stdout/stderr and exit status;
- output structure path;
- reconstruction time and seed;
- whether the reconstruction was Cα-only, backbone, or all-atom.

Run the existing structure evaluation rubric on the reconstructed result, then feed back only allowed test-time signals such as model confidence, geometry validity, clash status, and self-consistency. Do not feed the reference-derived lDDT, TM-score, GDT-TS, contact precision, or RMSD back to the LLM during evaluation.

### 4.5 Optimization target

The primary heuristic-learning target is long-range contact recovery:

- Top-L precision;
- Top-L/2 precision;
- Top-L/5 precision;
- generic Top-k precision when `k` is explicitly declared;
- long-range contact recall and F1 when a ranked list is available.

The method must also report secondary objectives and regressions:

- lDDT, TM-score, GDT-TS;
- Cα/backbone/full-atom RMSD where applicable;
- clash count and clash density;
- Helix/Strand/Coil agreement;
- template coverage sanity metrics;
- percentage of edited pairs and fraction of rejected edits.

An edit is not considered successful if Top-L/k contact precision improves while clash burden or global fold metrics catastrophically regress. Report a Pareto table rather than hiding trade-offs in a single score.

## 5. Creative methods to test LLM-native geometric reasoning

The benchmark should encourage methods beyond direct heatmap editing. Candidate methods include:

### 5.1 Multi-view geometric debate

Give independent LLM calls different views: distance map, contact map, torsion map, DSSP track, template coverage, and clash map. Ask a final adjudicator to reconcile only edits supported by at least two views.

### 5.2 Uncertainty-directed editing

Prioritize high-entropy distogram pairs, inconsistent contact-map regions, and residues with low local confidence. Compare against random editing and highest-confidence-only editing.

### 5.3 Geometric constraint repair

Ask the LLM to identify violations of triangle inequalities, chain continuity, symmetry, secondary-structure geometry, or steric plausibility, then propose the smallest valid repair. Measure whether repair reduces inconsistency without collapsing long-range contacts.

### 5.4 Symbolic structure language

Serialize the protein as structured tokens for motifs, secondary-structure segments, contact edges, distance intervals, domain boundaries, and topology. Test whether the LLM reasons better over a compact symbolic graph than over a raw image.

### 5.5 Counterfactual refinement

Generate several candidate edits with mutually exclusive hypotheses, reconstruct each, and ask the LLM to compare their self-consistency and geometry. Select without reference access, then evaluate all candidates post hoc.

### 5.6 Iterative critic and repair loop

Use separate roles for proposal, geometry critic, biological plausibility critic, and final editor. Keep the roles frozen across train/evaluation splits and report the number of rounds and rejected proposals.

### 5.7 Distogram-to-structure cycle consistency

After reconstruction, recompute the structure's distogram and compare it with the edited target distogram. Penalize edits that are not realized by the rebuilt structure, even if the textual proposal sounds plausible.

### 5.8 Contact-graph and angle-graph reasoning

Represent the protein as a graph of short-range and long-range edges, annotated with distance bins, torsions, secondary structure, and uncertainty. Let the LLM propose graph edits, then use a deterministic validator before reconstruction.

### 5.9 Ensemble consensus and self-consistency

Sample multiple reasoning traces or model backends, aggregate only consistent pairwise edits, and compare against single-trace and single-backend baselines. Do not select the winner using ground-truth metrics at test time.

## 6. Refinement evaluation rubric

Score each method from 0 to 4:

| Criterion | Weight | Full-credit requirement |
| --- | ---: | --- |
| A. Provenance and split integrity | 15% | Uses versioned upstream outputs, leakage-safe splits, and complete logs; stops when required artifacts are unavailable. |
| B. Representation fidelity | 15% | Correctly encodes/decodes distograms, contacts, distances, angles, masks, and residue order without silent information loss. |
| C. Geometric reasoning | 20% | Produces valid, auditable, biologically plausible edits with symmetry, chain-connectivity, and steric checks. |
| D. Iterative refinement quality | 15% | Uses a reproducible edit–reconstruct–reassess loop and improves or preserves target metrics without hidden oracle selection. |
| E. Contact optimization | 15% | Improves Top-L/k long-range contact precision and reports recall, regression, and Pareto trade-offs. |
| F. Structure quality and safety | 10% | Tracks lDDT, TM-score, GDT-TS, RMSD, clashes, DSSP, and template coverage; rejects catastrophic geometric regressions. |
| G. Scientific auditability | 10% | Saves prompts/structured outputs, representations, edits, logs, seeds, versions, intermediate structures, and final reports. |

## 7. Required outputs

```text
refinement_case/
├── refinement_summary.json
├── refinement_manifest.json
├── initial_metrics.json
├── final_metrics.json
├── round_metrics.csv
├── edit_log.jsonl
├── representations/
│   ├── initial_distogram.npz
│   ├── edited_distogram_round_*.npz
│   ├── initial_angles.npz
│   └── edited_angles_round_*.npz
├── structures/
│   ├── initial.pdb
│   └── refined_round_*.pdb
├── figures/
│   ├── distogram_initial.png
│   ├── distogram_final.png
│   ├── distance_map_initial_vs_final.png
│   ├── contact_map_initial_vs_final.png
│   └── refinement_trajectory.png
└── logs/
    ├── upstream_pipeline.log
    ├── reconstruction_round_*.stdout
    └── reconstruction_round_*.stderr
```

At benchmark scale, additionally write:

- `refinement_benchmark_report.html`;
- `refinement_per_case.csv`;
- `refinement_aggregate_metrics.csv`;
- upper-bound versus heuristic Pareto plots;
- a table of delta metrics from initial prediction to refined structure.

## 8. Definition of done

The refinement track is complete only when:

- the upper-bound baseline is run or explicitly marked unavailable per backend;
- heuristic methods are trained only on the declared training split;
- test-time LLM refinement never sees ground-truth metrics or maps;
- every map/angle edit is validated and logged;
- every accepted edit is passed through structure reconstruction;
- Top-L/k contact metrics are reported with deltas and denominators;
- lDDT, TM-score, GDT-TS, RMSD, clash, DSSP, and template-coverage results are reported for initial and refined structures;
- missing upstream pipeline logs produce an explicit `upstream_artifacts_unavailable` status;
- the final benchmark report makes it possible to audit every refinement round.
