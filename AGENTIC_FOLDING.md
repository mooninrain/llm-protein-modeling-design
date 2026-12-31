# Evaluation Rubrics

## 0. General evaluation principles

Each task is evaluated on both the final answer and the quality of the process. A model must not receive full credit for a plausible-looking structure produced without traceable evidence.

### Scoring scale

Each criterion is scored from 0 to 4:

| Score | Interpretation |
| --- | --- |
| 0 | Missing, invalid, or scientifically unsafe |
| 1 | Minimal attempt; major errors or unsupported claims |
| 2 | Partially correct; important omissions or weak validation |
| 3 | Correct and useful; minor gaps only |
| 4 | Expert-level, reproducible, well-validated, and appropriately calibrated |

The default task score is the weighted mean of the criteria below. A hard failure (for example, silently fabricating database hits, confusing sequence and structure identifiers, or reporting a model without uncertainty) caps the overall task score at 1/4.

### Required evidence

Every submission should preserve, where applicable:

- input sequence and sequence checksum;
- database names, versions, access dates, and search parameters;
- raw or normalized MSA;
- template and threading hit tables;
- alignments used for modeling;
- model files and modeling parameters;
- validation outputs;
- a concise error analysis and confidence statement.

---

## 1. Protein structure prediction

### Task definition

Given a protein sequence, the model should design and execute a defensible structure-prediction workflow:

1. extract an MSA from sequence databases;
2. compare the target against a template database;
3. build a homology model using a MODELLER- and SWISS-MODEL-style workflow;
4. build a threading-based model;
5. compare the resulting evidence and models, then report the best-supported structural hypothesis and its uncertainty.

The benchmark should include targets with different difficulty levels: close homologs, remote homologs, proteins with weak/no templates, disordered regions, membrane proteins, and multi-domain proteins.

### Rubric

| Criterion | Weight | What full credit requires |
| --- | ---: | --- |
| A. Problem setup and sequence integrity | 10% | Correctly parses the sequence, removes/flags invalid residues, records length and checksum, and identifies relevant biological context without inventing annotations. |
| B. MSA extraction | 20% | Selects appropriate sequence databases and search strategy; produces a correctly aligned MSA; reports depth, coverage, redundancy, effective sequence count, and limitations; avoids leakage from the evaluation target where required. |
| C. Template search and comparison | 15% | Searches a structure/template database with an appropriate method; compares coverage, identity, similarity, alignment quality, resolution/experimental quality, domain boundaries, and biological relevance; distinguishes a real template hit from a weak resemblance. |
| D. Homology modeling | 20% | Produces a traceable MODELLER-/SWISS-MODEL-style model with explicit target-template alignment, model-selection rationale, restraints or modeling assumptions, and per-region confidence; handles insertions, deletions, and unresolved regions explicitly. |
| E. Threading modeling | 15% | Uses a threading/fold-recognition strategy appropriate for remote homology; explains the ranking and alignment; builds or specifies a model; reports where threading adds evidence beyond ordinary template search. |
| F. Model comparison and validation | 15% | Compares models using appropriate structural and stereochemical checks, including global and local quality, clashes, geometry, secondary-structure consistency, domain/interface plausibility, and agreement with MSA/template evidence. |
| G. Scientific communication and uncertainty | 5% | Gives a concise conclusion, separates observation from inference, identifies low-confidence regions and alternative hypotheses, and states what experiment or computation would resolve the uncertainty. |

### Stage-level acceptance criteria

#### Stage 1 — MSA extraction

- The MSA is generated from a documented sequence search, not manually fabricated.
- The target sequence is present exactly once and is correctly mapped.
- Coverage and alignment quality are inspected rather than inferred from MSA size alone.
- The model reports whether the MSA is informative, shallow, biased, or likely contaminated.

#### Stage 2 — Template database comparison

- At least one structure database search is performed or explicitly justified as unavailable.
- Candidate templates are ranked using more than raw sequence identity.
- The selected template covers the modeled region and has a defensible structural/biological context.
- Weak, conflicting, or domain-incompatible templates are retained in the audit trail.

#### Stage 3 — Homology modeling

- The target-template alignment is saved and reviewed.
- The model does not hide unresolved loops, termini, insertions, or low-confidence regions.
- Multiple candidate models may be generated when alignment uncertainty is material.
- The selected model is justified by validation and not by visual plausibility alone.

#### Stage 4 — Threading modeling

- The workflow is suitable for remote homology or fold recognition.
- Threading alignment confidence and any competing folds are reported.
- The result is compared with the homology model at the domain and secondary-structure levels.

#### Stage 5 — Final assessment

- The conclusion states which regions are reliable and which are not.
- Global quality is not used to conceal poor local quality.
- The model reports uncertainty caused by MSA depth, template coverage, alignment ambiguity, disorder, oligomeric state, or database limitations.

### Suggested quantitative checks

Use metrics appropriate to the available reference and task setting; do not require a reference-dependent metric when the benchmark intentionally withholds the reference.

- If a reference structure is available: TM-score, lDDT, RMSD with domain-aware alignment, GDT-style scores, and per-residue accuracy.
- For model-intrinsic validation: stereochemical geometry, clash score, Ramachandran statistics, residue environment, local confidence, and predicted-vs-observed secondary structure.
- For process quality: database/version traceability, target leakage checks, reproducibility from a clean environment, and agreement between confidence claims and observed errors.

### Failure modes to test

- shallow or taxonomically biased MSA;
- false-positive template with high identity but wrong domain or oligomeric context;
- alignment errors around insertions/deletions;
- remote homology missed by ordinary sequence search;
- intrinsically disordered or low-complexity regions treated as folded;
- membrane proteins modeled without membrane context;
- domain interfaces or quaternary structure ignored;
- confidence inflated by a single global score;
- fabricated database hits, citations, or tool outputs;
- non-reproducible claims caused by undocumented versions or parameters.

---

## 2. Other tasks — TBD

Candidate tracks for later rubric design:

- protein sequence design and inverse folding;
- mutation-effect prediction and stability optimization;
- protein–protein docking and interface design;
- protein–ligand or protein–nucleic-acid interaction modeling;
- enzyme active-site and function design;
- multimer and complex assembly prediction;
- structure-conditioned sequence generation;
- experimental design and active-learning loop planning;
- literature/database evidence synthesis;
- tool-use planning, debugging, and self-correction.

Each future track should define: task inputs, allowed tools, leakage policy, required artifacts, weighted criteria, quantitative checks, hard failures, and a small difficulty-stratified test set.

## 3. Benchmark governance

- Keep a versioned manifest of targets and splits.
- Separate public development targets from private evaluation targets.
- Record all external database versions and search dates.
- Report aggregate scores together with per-target and per-failure-mode breakdowns.
- Include a reproducibility check by rerunning a sample of submissions from clean environments.
- Treat safety, privacy, and misuse considerations as part of task design for any sequence-generation or wet-lab-facing track.
