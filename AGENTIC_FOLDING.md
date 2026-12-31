# Evaluation Rubrics

## 0. General evaluation principles

The process score applies to project submissions. See [Baseline method](#baseline-method-for-dream-folding-bench) and [Required benchmark suites](#required-benchmark-suites) for the separate structural comparisons.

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

For a submitted fold, global lDDT, TM-score, or a judge score alone provides no local uncertainty estimate. Apply the **1/4 cap** when there is no residue-level uncertainty for modeled positions, including a copied global score or an all-missing confidence track. An explicitly uncalibrated local estimate can avoid the cap. Stage 5 defines full credit.

### Required evidence

Every submission should preserve, where applicable:

- input sequence and sequence checksum;
- database names, versions, access dates, and search parameters;
- raw or normalized MSAs and the paired Stage 1 depth comparison;
- template index manifest and coverage audit from Stage 2;
- pre-evaluation `residue_confidence.csv` and the Stage 5 calibration report;
- template and threading hit tables;
- alignments used for modeling;
- model files and modeling parameters;
- validation outputs;
- a concise error analysis and confidence statement.

---

## 1. Protein structure prediction

### Task definition

Given a protein sequence, the proposed workflow should design and execute a defensible structure-prediction workflow:

1. extract an MSA from sequence databases;
2. compare the target against a template database;
3. build a homology model using a MODELLER- and SWISS-MODEL-style workflow;
4. build a threading-based model;
5. compare the resulting evidence and models, then report the best-supported structural hypothesis and its uncertainty.

The benchmark should include targets with different difficulty levels: close homologs, remote homologs, proteins with weak/no templates, disordered regions, membrane proteins, and multi-domain proteins.

### Baseline method for Dream-Folding-Bench

Use the **open-book, force-field** configuration from [Zheng et al., Dream-Folding-Bench, §§2–4 and Appendix A](https://arxiv.org/html/2612.05675v1) as the primary baseline. Use the closed-book configuration as the database-access control. The [official harness](https://github.com/google-research/dream-folding-bench) evaluates an agent that chooses its own folding algorithm. A fixed homology or threading pipeline would change the experiment.

#### Session protocol

1. **Isolate the target.** Start a fresh offline sandbox for one complete chain. Give the agent its sequence and length without domain boundaries. Permit the agent's language-model calls, terminal, local code and assigned read-only resources. Hide reference coordinates, native scores, scoring code and other sessions. Allow three hours on one physical CPU core with two hardware threads.
2. **Set resource access.** In open-book sessions, expose PDB entries released strictly before the individual CASP target's release date, UniRef30, BFD and MGnify. Provide HH-suite, MMseqs2 and HMMER via PyHMMER. In closed-book sessions, withhold both database collections and database searches, including cached hits and alignments. In both paper settings, the agent may neither run nor train auxiliary neural networks.
3. **Inspect and revise.** The agent may render multiple views and a contact map. The main evaluator checks chain continuity, missing atoms, bond geometry, chirality and clashes. It reports OpenMM energy components, local strain and the effect of brief relaxation with Amber ff14SB and GBn2 implicit solvent. These diagnostics assess physical plausibility without revealing native accuracy. Rosetta ref2015 was a separate feedback experiment. Keep it separate from the main baseline.
4. **Freeze one submission.** The last `model.pdb` on disk at termination or timeout is final. Require one chain numbered 1 through L in input order, including backbone and side-chain heavy atoms for every position, even in predicted disorder. Never select a saved intermediate using reference scores.
5. **Repeat and report.** Fix agent, harness, reasoning effort, resources and evaluator for a run. For the paper comparison, schedule three runs per setting, each with 53 independent sessions. Retry an infrastructure failure once. Preserve invalid submissions, report completed run counts and give the mean and standard deviation of run means.

#### How agents constructed models

Section 4.5 illustrates two decisions in Claude Fable 5.2 sessions. These examples explain what the agent did and should stay out of the baseline prompt.

- **Template available (T1278).** The agent searched sequence and structure resources, assigned templates by region and built a first model. Testing an alternative alignment, rebuilding a loop with fragments and relaxing the structure moved GDT-TS from 84 to 85. The initial backbone placement accounted for most of the final accuracy.
- **No usable template (T1274).** The agent inferred contacts from coevolution, arranged Cα positions by annealing and reconstructed a backbone. Revising strand pairing and domain placement increased GDT-TS from 22 to 46. Subsequent local adjustments had little effect. The authors scored these trajectories retrospectively.

#### Comparison with this project's workflow

Keep the published protocol, local baseline runs and proposed workflow in separate result rows. Table 1 reports Claude Fable 5.2 with Claude Code over three runs (GDT-TS and lDDT on 0–100, TM-score on 0–1).

| Published CASP16 result | Mean GDT-TS ± SD | TM-score | All-atom lDDT |
| --- | ---: | ---: | ---: |
| Open-book | 56.9 ± 0.2 | 0.65 | 55.2 |
| Closed-book | 24.1 ± 0.3 | 0.32 | 31.3 |

For local comparisons, run the autonomous open-book baseline and the proposed workflow on both suites with the same agent, time, CPU and eligible structural data. Run the closed-book control on CASP16. Record database snapshots and tool differences. Label changed resources or prompts as adaptations. The project permits **any sequence database release** and small auxiliary networks as described below. The paper's resource bundle describes its original experiment and imposes no sequence date cutoff here.

Apply criteria A–G and the uncertainty cap to the proposed workflow. Compare baselines on structural metrics and completion rates without imposing the project's intermediate artifacts, prescribed search arms or confidence requirements on the baseline agent.

### Required benchmark suites

| Suite | Frozen evaluation population | Primary endpoint |
| --- | --- | --- |
| [Dream-Folding-Bench CASP16](https://github.com/google-research/dream-folding-bench/blob/main/docs/rules.md) | Use the official `casp16` split of 53 single-chain targets and 75 official evaluation units. Preserve the seven safety exclusions from the initial 60 candidates. | Mean GDT-TS across 75 units per run |
| [FoldBench protein monomers](https://github.com/BEAM-Labs/FoldBench/blob/97ce797e7ad8bd44835392d6f0b4fea5557453b6/targets/monomer_protein.csv) | Use all 334 unique `(pdb_id, chain_id)` rows in the pinned table, preserving assembly suffixes. Exclude interfaces and nucleic acids. | Mean chain lDDT with the [FoldBench v1.1 evaluator](https://github.com/BEAM-Labs/FoldBench#evaluation) |

**Dream-Folding-Bench scoring.** Submit once per chain. After freezing the submission, use the official residue maps to extract each evaluation unit from that same file. For GDT-TS, independently superpose at 1, 2, 4 and 8 Å and average the four percentages of Cα positions within tolerance. Assign zero to all affected units of a missing or invalid submission. Sum unit scores and divide by 75, even when some targets fail. Report TM-score and all-atom lDDT alongside GDT-TS. Keep raw missingness and the official zero-penalty scores in separate fields.

**Template analysis (§4.2).** For the paper's secondary analysis, search whole chains against the target-specific pre-release PDB with MMseqs2 sensitivity 7.5, align all candidates and retain E-values ≤ 0.001. Rank by identity times target coverage, using the aligned span on the query divided by its length. At ≥60% coverage classify identity ≥40% as close (4 targets) and lower identity as remote (11). Coverage from 10% to below 60% is partial (16). Lower coverage or no hit is no template (22). Average units within a target first, then average targets equally within each stratum. Keep these diagnostic means separate from the 75-unit headline score. Never expose these annotations to closed-book sessions.

**FoldBench scoring.** The upstream README lists 330 protein monomers. The pinned CSV contains 334 distinct rows and defines this project's denominator. Use the specified reference chain and the official evaluator with OpenStructure 2.8.0. Report scored count, missing and failed counts, and mean over valid chain scores with its scale. Preserve unavailable metrics as NA. The project's structural cutoff remains 2022-09-28. FoldBench's 2023-01-13 homology reference date describes dataset construction. Applying the Dream-Folding-Bench session protocol here is a project extension.

**Reporting.** Maintain a separate [benchmark manifest](BENCHMARK_REPORT_RUBRICS.md) per suite, method, access setting and replicate. Record source revision, target and sequence checksum, structural cutoff, run configuration and submission status. Keep the CASP unit mapping separate from the session manifest. Use the [monomer evaluator](MONOMER_STRUCTURE_EVALUATION.md) for supplementary lDDT, TM-score and GDT-TS. Report paired differences on matched cases with denominators and failures. Never pool the two suites or use either test set to fit confidence calibration.

### Permitted sequence databases and tools for the proposed workflow

All protein sequence databases documented as used to train state-of-the-art AlphaFold-like models are eligible, including those used to generate training MSAs. This permission extends to new releases and future models without a rubric amendment. Databases used for inference-time MSA generation are also eligible. The examples below are non-exhaustive. A run need not search every database.

**Protein sequence databases have no date cutoff.** Any release, including the latest, may be used for sequence searches, MSA generation and sequence-derived profiles. This applies even when a benchmark sets a structural template cutoff. Record the releases and access dates for reproducibility.

**Structural templates only.** For the FoldBench protein monomer set, use PDB structures and coordinate versions publicly released by 2022-09-28. Check public release dates rather than deposition dates. Apply this restriction to every structural template, including cluster members and expansion hits. A later index rebuild is permitted if the eligible structural inputs are auditable. Record release dates, checksums and exclusions. Exclude unverifiable templates and report gaps. For Dream-Folding-Bench CASP16, apply the same checks using structures released strictly before each target's own release date.

For each source, identify the release, cite its documentation or model paper, and state its role when known (training corpus, training MSA generation, or inference search). An inference script alone does not establish training use. Respect the benchmark's split and target exclusions, data licenses, and query privacy rules. Sequence access does not grant access to withheld structures or labels.

| Sequence resource | Compatible search method | Evidence to retain |
| --- | --- | --- |
| UniRef30 and **ColabFoldDB** (environmental sequences) | MMseqs2 via [ColabFold's `colabfold_search`](https://github.com/sokrypton/ColabFold/blob/main/colabfold/mmseqs/search.py) | Record both index names and whether the environmental search ran. For local searches, select the ColabFoldDB index with `--db3` and enable it with `--use-env 1`. A UniRef30-only search does not count as searching ColabFoldDB. |
| UniRef90, MGnify, small BFD, UniProt | HMMER JackHMMER on sequence FASTA, as in the [AlphaFold 3 data pipeline](https://github.com/google-deepmind/alphafold3/blob/main/src/alphafold3/data/pipeline.py) | Record the FASTA release and distinguish paired from unpaired evidence where applicable. |
| Full BFD and UniRef30 / UniClust30 in HH-suite format | HHblits, as in the [AlphaFold 2 data pipeline](https://github.com/google-deepmind/alphafold/blob/main/alphafold/data/pipeline.py) | Record the profile database versions and search iterations. Distinguish full BFD from small BFD. |

Use a search engine compatible with the actual database format. For other sources or reindexed releases, document the tool and conversion. See [DATABASES.md](DATABASES.md) for additional download links.

### Auxiliary neural networks

Established tools may use small neural networks internally or through companion programs for tasks such as profile scoring, secondary-structure prediction, alignment, or quality assessment. **Do not disqualify or deduct points for this use.** HH-suite is allowed, including HHblits, HHsearch, and the optional [`addss.pl` integration with PSIPRED](https://github.com/soedinglab/hh-suite/blob/master/scripts/addss.pl).

Record the tool version, enabled components, and how the outputs affected decisions. Label predicted features as predictions. If the same prediction informed both model construction and validation, disclose that dependence. An end-to-end prediction alone cannot satisfy the separate homology and threading requirements.

### Rubric

The following criteria score the proposed workflow. The baseline comparison uses the suite-specific metrics above.

| Criterion | Weight | What full credit requires |
| --- | ---: | --- |
| A. Problem setup and sequence integrity | 10% | Correctly parses the sequence, removes/flags invalid residues, records length and checksum, and identifies relevant biological context without inventing annotations. |
| B. MSA extraction | 20% | Meets all four Stage 1 checks, including the paired environmental search comparison for the FoldBench protein monomer set. |
| C. Template search and comparison | 15% | Audits primary index coverage against the cutoff under Stage 2, compares coverage, identity, similarity, alignment quality, resolution/experimental quality, domain boundaries, and biological relevance; distinguishes a real template hit from a weak resemblance. |
| D. Homology modeling | 20% | Produces a traceable MODELLER-/SWISS-MODEL-style model with explicit target-template alignment, model-selection rationale, restraints or modeling assumptions, and per-region confidence; handles insertions, deletions, and unresolved regions explicitly. |
| E. Threading modeling | 15% | Uses a threading/fold-recognition strategy appropriate for remote homology; explains the ranking and alignment; builds or specifies a model; reports where threading adds evidence beyond ordinary template search. |
| F. Model comparison and validation | 15% | Compares models using appropriate structural and stereochemical checks, including global and local quality, clashes, geometry, secondary-structure consistency, domain/interface plausibility, and agreement with MSA/template evidence. |
| G. Scientific communication and uncertainty | 5% | Delivers the Stage 5 residue predictions and calibration evidence, explains low-confidence regions and alternatives, and identifies what would resolve the uncertainty. |

### Stage-level acceptance criteria

#### Stage 1 — MSA extraction

1. **Document the search.** Save the query checksum, database releases, tool versions, commands or service settings, and raw hits or alignment. Distinguish a completed search with zero hits from an unavailable database or a failed job. Mark undisclosed service versions as unknown.
2. **Verify the alignment.** Save the final MSA with the query exactly once. Check that the ungapped query matches the input and that alignment columns map back to query residues. Report filtering and deduplication, including overlap across sources where measurable.
3. **Measure useful support.** Report raw and retained depth, redundancy, effective sequence count (with its weighting rule), and per-residue or per-domain coverage. Identify weakly supported regions even in a deep MSA.
4. **Respond to weak evidence.** For the FoldBench protein monomer set use the mandatory comparison below. For other benchmarks, if support is adequate, justify stopping with the measurements above. If coverage is patchy or hits are redundant or suspect, compare a complementary search (for example, ColabFoldDB after a curated-only search) or explain why it would be infeasible or uninformative. Report what changed and how that affects downstream confidence.

**Check 4 for the FoldBench protein monomer set.** Run a paired comparison on every target, even when the baseline looks adequate.

| Arm | Required search |
| --- | --- |
| Baseline | Use UniRef30 alone. Record the release and retain the query and alignment. |
| Expanded | Reuse the same UniRef30 release and baseline alignment. Use ColabFold-style MMseqs2 profile search against ColabFoldDB. Include BFD and MGnify where available. Record each source and release searched, unavailable, or already represented with verified provenance. |

Use compatible MMseqs2 indexes for the environmental search. The HHblits/BFD route above is a general alternative outside this comparison. Deduplicate across sources before reweighting. Do not add source-specific effective counts or assume that a combined database covers a particular release.

Save `msa_depth.csv` with one row per target and arm: target ID, arm, source releases, query length L, raw and retained depth, Neff, Neff/L, coverage and elapsed time. Define Neff as the sum of sequence weights. Fix the weighting rule, identity and overlap thresholds, gap filters, query inclusion and full ungapped L across arms. Report paired Δ(Neff/L) = expanded − baseline, median paired change and number of complete pairs. Report missing arms separately. For a downstream accuracy comparison, hold other modeling settings fixed and evaluate both arms on the same targets. Increased depth alone does not demonstrate higher accuracy.

For this benchmark, check 4 requires both completed arms. A completed search with no incremental hits counts. A skipped or failed arm does not.

**Scoring criterion B (20%).** Award one point per numbered check supported by artifacts. If no search completed, award zero. For a completed search with no usable homologs, a verified query-only alignment, documented hit rejection or empty results, and an explicit statement of absent evolutionary support satisfy the applicable alignment and measurement checks. Full credit depends on the quality of the investigation. Raw hit count and the number of databases searched carry no independent bonus.

#### Stage 2 — Template database comparison

- Perform a structure database search or document why none was available. Full credit requires a completed search.
- Candidate templates are ranked using more than raw sequence identity.
- The selected template covers the modeled region and has a defensible structural/biological context.
- Weak, conflicting, or domain-incompatible templates are retained in the audit trail.

**Primary index for the FoldBench protein monomer set.** Prefer an HHsearch profile database built from the full eligible PDB chain whitelist through the cutoff (approximately 191,000 entries before chain-level filtering, subject to manifest verification). Include all eligible chains in the build inventory and document clustering, representatives and exclusions. If rebuilding is infeasible, use PDB70 `220313` or a newer verified pre-cutoff snapshot. Match the engine to the distribution: the [Unity ColabFold collection](https://docs.unity.rc.umass.edu/documentation/datasets/bio/) lists an MMseqs2 build. HHsearch requires HH-suite profiles.

Save `template_index.json` with source snapshot, build recipe, index checksum, latest represented public release, eligible and represented entry/chain counts, and missing date ranges. Distinguish cluster members from directly searchable profiles. For a fallback, quantify the remaining gap through September 28 and search eligible missing chains separately where possible. Retain the hit source, release date, alignment, rank and selection or rejection reason. A `pdb70_200916` primary search with only post-hit cluster expansion does not meet criterion C for full credit.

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

**Per-residue confidence (criterion G and FM8).**

1. **Predict before evaluation.** Write `residue_confidence.csv` for each submitted model before opening its reference. Use one row per input position, including unmodeled residues. Include `target_id,model_id,chain_id,query_pos_1based,residue,status,raw_score,predicted_lddt,atom_mode,missing_reason`. Map to model numbering explicitly. Use the range [0,1] for predicted lDDT. Mark unmodeled positions and unavailable estimates as NA with reasons. Report the fraction of modeled positions scored.
2. **Preserve the evidence.** Save the position-level features and missingness flags keyed to those rows. Use available signals from inter-branch Cα disagreement in seven-residue windows (FrustrationDossier hot zones), template coverage and identity, local Neff, DCA restraint satisfaction, local VoroMQA and predicted versus model-assigned secondary structure agreement. Document branch alignment, window handling and the feature-to-score rule. Use only inference-time evidence. Explain missing features and avoid treating missing evidence as agreement.
3. **Calibrate on development targets.** Orient the scalar score so higher means more reliable. If the combination is learned, use out-of-fold scores grouped by target for fitting the isotonic map. Fit isotonic regression to observed per-residue lDDT on development targets only. Freeze the scoring rule, preprocessing and calibrator before test prediction. Save split IDs, feature definitions, fitted mapping and version. Match the [monomer evaluator](MONOMER_STRUCTURE_EVALUATION.md) and keep Cα-only and all-atom calibration separate. Without labeled development data, publish the raw score and mark it uncalibrated.
4. **Evaluate independently.** The evaluator joins predictions to observed per-residue lDDT only after predictions are frozen. Report the following by atom mode on held-out targets, with target counts, scored and excluded residue counts, and exclusion reasons. When test labels are hidden, provide target-held-out development results from folds that refit the entire pipeline and leave test metrics pending for the evaluator.

| Metric | Definition |
| --- | --- |
| Expected calibration error (ECE) | Pool valid residue pairs into ten equal-width predicted-lDDT bins on [0,1], including 1 in the last bin. Sum each nonempty bin's fraction of valid residues times the absolute difference between mean prediction and mean observed lDDT. Publish bin counts and both means. |
| Residue-level AUROC | Rank residues by predicted lDDT. Define a positive as observed lDDT ≥ 0.70 unless the benchmark preregisters another threshold. Report class counts and NA for a single class. |

For full G credit, include a confidence track for every modeled position, calibration evidence and a concise account of unreliable regions and alternative interpretations. Explicitly uncalibrated results receive partial credit at most. Reference-derived accuracy and confidence predictions must remain separate artifacts.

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
- **FM8:** a global score conceals local failures, a global value is copied across residues, or reference-derived accuracy is presented as a prediction;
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
