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

For a submitted fold, global lDDT, TM-score, or a judge score alone provides no local uncertainty estimate. Apply the **1/4 cap** when there is no residue-level uncertainty for confidence-eligible modeled positions, including a copied global score or unexplained all-missing estimates. Stage 5 defines how to handle disorder masks. An explicitly uncalibrated local estimate can avoid the cap. Stage 5 defines full credit.

### Required evidence

For each proposed-workflow target and replicate, write `evidence_manifest.json` in its result directory. Use the following top-level keys. Store files as relative paths with SHA-256 digests. Every key must be present. For unavailable evidence record a status and reason, distinguishing an empty search result from a failed or skipped search.

| Key | Required contents |
| --- | --- |
| `target` | Suite, case ID, target ID, method, replicate, chain, original FASTA, normalized sequence, length and SHA-256 of the uppercase ungapped sequence without whitespace. Log any corrections and residue mapping. |
| `databases` | Name, release, access date, index checksum and applicable structural cutoff for each source. Include Stage 2 `template_index.json` and coverage audit. |
| `searches` | Tool and version, database ID, exact command or service parameters, filters, status, logs and raw outputs for each search. |
| `msa` | Raw and filtered alignments, weighting rule, depth, redundancy, Neff, Neff/L, positional coverage and Stage 1 `msa_depth.csv` where applicable. |
| `hits` | Complete sequence, template and threading tables before selection, including rejected and conflicting hits. Preserve search ID, hit ID, scores, coverage, identity, disposition, rationale and template assembly evidence. |
| `alignments` | Alignment files used for each model or region, linked to hit IDs, query positions and template chains. |
| `models` | Candidate and submitted coordinates, model IDs, selected ID, parameters, seeds, route decisions, restraints, sampling logs, score components and selection rationale. |
| `validation` | Region annotations, predicted SS, geometry reports, membrane and domain checks, `residue_confidence.csv` and calibration metadata. Link the evaluator's `run_manifest.json` and reference-based outputs separately after scoring. |
| `agent_policy` | Frozen policy hash, template-field hash, branch hypotheses, retrieved case IDs, operator and stopping logs, costs, restraint records and `failure_audit.tsv`. |
| `error_analysis` | Failed steps, unresolved conflicts, alternative folds or domain placements, confidence limits and likely sources of error. |

Freeze the prediction-side manifest before reference access. The evaluator adds a separate supplement keyed by the frozen manifest digest. Validate paths, checksums, sequence length, residue indices and model-to-hit links. Reconcile hit totals against raw search outputs. Log service truncation explicitly. Missing or inconsistent evidence prevents full credit for the affected check.

---

## 1. Protein structure prediction

### Task definition

For each input chain, choose the modeling route separately for each domain or uncovered region.

1. extract an MSA from sequence databases;
2. compare the target against a template database;
3. build a comparative model wherever a template supports the alignment and sample alternative folds for uncovered regions;
4. test remote folds by threading and compare competing hypotheses, including template-free candidates where needed;
5. refine and rank candidates without the reference, then report the selected structure and per-residue uncertainty.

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

Both suites are reserved for final testing. See [Agent evolution and heuristic learning](#agent-evolution-and-heuristic-learning) for the separate development population and release criteria.

| Suite | Frozen evaluation population | Primary endpoint |
| --- | --- | --- |
| [Dream-Folding-Bench CASP16](https://github.com/google-research/dream-folding-bench/blob/main/docs/rules.md) | Use the official `casp16` split of 53 single-chain targets and 75 official evaluation units. Preserve the seven safety exclusions from the initial 60 candidates. | Mean GDT-TS across 75 units per run |
| [FoldBench protein monomers](https://github.com/BEAM-Labs/FoldBench/blob/97ce797e7ad8bd44835392d6f0b4fea5557453b6/targets/monomer_protein.csv) | Use all 334 unique `(pdb_id, chain_id)` rows in the pinned table, preserving assembly suffixes. Exclude interfaces and nucleic acids. | Mean chain lDDT with the [FoldBench v1.1 evaluator](https://github.com/BEAM-Labs/FoldBench#evaluation) |

**Dream-Folding-Bench scoring.** Submit once per chain. After freezing the submission, use the official residue maps to extract each evaluation unit from that same file. For GDT-TS, independently superpose at 1, 2, 4 and 8 Å and average the four percentages of Cα positions within tolerance. Assign zero to all affected units of a missing or invalid submission. Sum unit scores and divide by 75, even when some targets fail. Report TM-score and all-atom lDDT alongside GDT-TS. Keep raw missingness and the official zero-penalty scores in separate fields.

**Template analysis (§4.2).** For the paper's secondary analysis, search whole chains against the target-specific pre-release PDB with MMseqs2 sensitivity 7.5, align all candidates and retain E-values ≤ 0.001. Rank by identity times target coverage, using the aligned span on the query divided by its length. At ≥60% coverage classify identity ≥40% as close (4 targets) and lower identity as remote (11). Coverage from 10% to below 60% is partial (16). Lower coverage or no hit is no template (22). Average units within a target first, then average targets equally within each stratum. Keep these diagnostic means separate from the 75-unit headline score. Never expose these annotations to closed-book sessions.

**FoldBench scoring.** The upstream README lists 330 protein monomers. The pinned CSV contains 334 distinct rows and defines this project's denominator. Use the specified reference chain and the official evaluator with OpenStructure 2.8.0. Report scored count, missing and failed counts, and mean over valid chain scores with its scale. Preserve unavailable metrics as NA. The project's structural cutoff remains 2022-09-28. FoldBench's 2023-01-13 homology reference date describes dataset construction. Applying the Dream-Folding-Bench session protocol here is a project extension.

**Reporting.** Maintain a separate [benchmark manifest](BENCHMARK_REPORT_RUBRICS.md) per suite, method, access setting and replicate. Record source revision, target and sequence checksum, structural cutoff, run configuration and submission status. Keep the CASP unit mapping separate from the session manifest. Use the [monomer evaluator](MONOMER_STRUCTURE_EVALUATION.md) for supplementary lDDT, TM-score and GDT-TS. Report paired differences on matched cases with denominators and failures. Never pool the two suites or use either test set to fit confidence calibration.

### Agent evolution and heuristic learning

Score the **learning procedure once per agent release** using the rubric below. Continue to score individual folds with A–G. The autonomous Dream-Folding-Bench baseline receives no evolved prompts or case memory.

#### Development population and budget

Use a **144-monomer development panel** drawn from the protein monomers in the standard [AlphaFold 3 PDB training population](https://pmc.ncbi.nlm.nih.gov/articles/PMC11168924/). The standard structural cutoff is 2021-09-30. Require a source manifest and chain-level membership evidence for a verified AF3 subset. If only public PDB metadata are available, reproduce the documented eligibility filters and label the panel `af3_cutoff_matched_proxy`. A release date alone cannot establish actual training membership. These sample sizes and selection rules are project choices.

1. Freeze the two test manifests first. Select experimental single-protein-chain biological assemblies with unambiguous sequence mapping. Remove duplicates, test entries and test-related families from development. Group chains by connected components at ≥30% sequence identity over ≥80% of the shorter chain, merging known shared homologous families. Keep whole groups together. Apply the same exclusions to external judge audits. Only the split curator may use test identities for decontamination.
2. Withhold all panel coordinates from agents and structural resource builds. For each development case, restrict structural evidence to public releases strictly before that case's first release. Remove self hits, alternate assemblies and identical-chain copies. Isolate labels in the evaluator. Protein sequence databases retain **no date cutoff**. Record all resource versions.
3. Assign regimes using the frozen search described below. R1 has a hit with ≥40% identity and ≥60% query coverage. R2 has a credible remote or partial match but no R1 hit. R3 has no credible match covering ≥10% of the query. Freeze credibility filters before sampling. A failed search is unclassified. Within each regime, diversify length, domain count, SS class, membrane status and predicted disorder. Select one representative per group by seeded stratified sampling (seed 42). Log exclusions, replacements and any shortfall in `evolution_split.csv`. Never fill shortages from a test suite.

| Partition | Per regime | Total | Permitted use |
| --- | ---: | ---: | --- |
| Learning | 32 | 96 | Four batches of 24, eight per regime. Learn operator values, revise prompts and fit stopping and calibration models. |
| Selection | 8 | 24 | Compare the incumbent and one nominated challenger at matched cost. Choose once. No fitting or retrieval from these cases. |
| Blind development audit | 8 | 24 | Evaluate the frozen winner and original policy once on paired cases. Release labels only after both sets of submissions are sealed. No further tuning. |

Only the 96 learning cases may supply fitted parameters, including confidence calibration. References elsewhere to development fitting or ablations mean family-grouped folds inside these 96 cases. Keep selection and blind audit cases out of these folds.

The first ten learning cases form `pilot10` for timing and logging checks. Count them once. This design gives four update cycles and independent checks while limiting the plan to **192 target-runs** (96 + 2 × 24 + 2 × 24). At the supplied estimate of $1.80–$2.50 per target-run, budget **$345.60–$480** for development agent calls. Include branch calls, prompt rewrites, exploration and retries in the cap. Track compute, storage, external decoy scoring and final tests separately. Reforecast after the pilot and reduce discretionary branches first. Report realized costs, completed counts and uncertainty. Eight cases per regime in each holdout give only exploratory subgroup estimates.

#### What can change between batches

**Lock the template field first.** Before launching any branch, run a deterministic exhaustive search over the eligible template inventory using a fixed engine, versions, parameters and tie-break order. Save all hits, mappings, filters and the template-derived TC-lDDT comparison field with a content hash in `template_field.json`. Give every branch and judge the same read-only field. Log uncovered positions as missing and disable this term when unsupported. A failed build invalidates that comparison. Never construct or extend the field from Gen-1 pools, branch discoveries or native coordinates.

**Learn operator values.** Snapshot length, Neff/L, best template identity and coverage, predicted domain count, SS fractions, disorder fraction, membrane flag, cysteine density and repeat flag before modeling. Preserve missingness. For each attempted register shift, loop graft, rethread, MTCR-v10, crossover, domain docking or multibasin search, write an `operator_events.jsonl` record with case, batch, regime, branch, versioned operator, parent and child IDs, selection probability or deterministic decision, cost, seed, failure status and judge components. Define each operator in the run registry. Record unavailable implementations explicitly.

- Compare child and parent using the same judge version and residue mapping. Store Δjudge immediately. After learning candidates are sealed, the evaluator joins Δtrue all-atom lDDT on [0,1]. Keep failed attempts and negative changes. Separate observed paired gains from causal claims.
- At each batch boundary index completed learning cases only. Retrieve the five nearest distinct cases by default. Use a fixed mixed-feature distance, standardizing continuous features on past learning data and using mismatch indicators for categorical features. Exclude the query family and log distances, feature weights and missing-data handling. With sparse neighbors, shrink toward the regime or global learning estimate. Cold starts use the original policy.
- Prime each branch with operator, support count, median ΔlDDT, spread, median Δjudge, failure rate and cost from those neighbors. Include case IDs for audit. Never invent gains or retrieve native structures. Subsequent batches may use earlier learning outcomes. Selection, audit and test queries have read-only access to the frozen learning index.

**Allocate work adaptively.** Start with one branch per target. Reserve that minimum for all remaining cases before spending on additional branches. Use contextual UCB or Thompson sampling to rank feasible operators by expected lDDT gain per unit cost and uncertainty. Log exploration, remaining budget and rejected actions. One branch may suffice for R1. Permit up to ten for R3 only within the batch budget and per-session time and CPU limits. Ten is a ceiling, not an entitlement. Fix test allocations from pre-answer features and the frozen policy, with no cross-target feedback.

**Learn when to stop.** Fit logistic regression or a shallow tree on learning-only judge margin, inter-branch disagreement, Neff and coverage. Use explicit missing flags after a single branch. Define success as a Gen-2 judge-selected improvement over the Gen-1 selection of at least 0.01 true lDDT at matched evaluation coverage. Fund randomized continuations on a logged subset of likely stops to measure missed gains. Untried continuations have unknown outcomes. Use family-grouped out-of-fold estimates to set the decision threshold. Report missed improvements, saved cost and accuracy versus always continuing.

**Evolve b0–b3 as text.** After each learning batch, each persona drafts one revision from its own failure dossier, including unsuccessful actions and counterexamples. Keep scoring code and resource permissions fixed. Compare parent and revision on fresh matched learning cases within the next batch budget. Compare paired judge-selected true lDDT at equal cost within each regime. Keep the parent when evidence is sparse or tied. Track per-regime winners, prompt hashes, diffs and reversions in `prompt_lineage.jsonl`. Unvalidated final rewrites cannot be promoted. Nominate one complete policy for selection. Report comparisons to fixed prompts, uniform allocation and fixed stopping using matched learning trials or explicitly labeled offline replay with coverage limits.

#### Branch proposals and evidence audit

Each active branch commits two or three falsifiable hypotheses before construction. State the proposed topology, residue-indexed contacts, SS assignments and observations that would reject each hypothesis. Build every proposed candidate within the branch allocation. Log failures and timeouts. Let the independent judge rank candidates without seeing branch identity, self-ratings or experimental coordinates.

For each annotation-derived restraint, record database, release, accession, matched query positions, alignment or pattern evidence, geometric interpretation, uncertainty and a violation test in `restraints.tsv`. Check PROSITE patterns, Pfam HMM intervals, eligible M-CSA annotations, metal-binding motifs, Rossmann-like GxGxxG and P-loop GxxxxGKT/S matches. Treat patterns as hypotheses requiring corroboration. Use structure-derived annotations only from eligible homologs under the applicable structural cutoff. For inferred disulfides or other predictions without a database hit, record the source sequence accession, predictor version and residue pair, without inventing a database accession. For a proposed metal site, for example, record the candidate coordinating atoms, shared center, allowed distance ranges and support for the coordination geometry. Require explicit atoms, distance or angle bounds and provenance for any geometric restraint. Compare supported restraints against an unrestrained control on learning cases. Report local lDDT and global TM-score changes separately. A larger local gain is a hypothesis.

Before submission, run FM1–FM10 in the order listed under [Failure modes to test](#failure-modes-to-test). Write all ten rows to `failure_audit.tsv` with status (pass, fail, unknown or inapplicable), evidence path and row or residue range, justification, corrective action and residual uncertainty. A missing check cannot pass. Link the checklist and affected conclusions to F and G. Fabricated evidence still triggers the hard-failure cap.

#### Independent judge validation

1. **Validate ranking.** Use documented pre-cutoff, family-disjoint 3DRobot, historical CASP and I-TASSER decoy sets where eligible. Check both native and decoy provenance. Report excluded sets and reasons. Keep external decoys for locked validation only. Use the 2021-09-30 development cutoff for external structural audits. Repeat the analysis on `pilot10` and development pools, clearly separating in-sample diagnostics and blind results.
2. **Measure selection quality per target.** Report Spearman correlation between judge and true lDDT, assigning average ranks to ties. Mark constant ranks or insufficient candidates NA. Define top-1 enrichment as the fraction of judge winners in their pool's true top decile divided by the mean random-hit probability for those same pools. Use the top ceil(N/10) candidates, include boundary ties and use the actual qualifying fraction as the random probability. Report pool sizes and tie rules. Oracle regret equals max true lDDT in the pool minus true lDDT of the judge winner. Report macro means, paired uncertainty by family and valid counts.
3. **Separate sampling and ranking.** On development data report selected, random and oracle scores at fixed N, including five when available. Fix the five by a prespecified generation order before scoring and report short pools. Label any best-of-five diagnostic as an oracle comparison (see [BioEmu2, §4.8](https://arxiv.org/abs/2611.27924)). Never submit an oracle pick or use test references to select a model.
4. **Detect proxy exploitation.** Keep direct DFIRE and HB_SAT judge weights at zero. Generation may still use them. Rotate the primary signal across learning rounds among VoroMQA, MolProbity geometry, SASA–conservation agreement and contact-order plausibility on a prespecified schedule. Rescore matched pools under a fixed anchor judge for longitudinal comparisons. Inspect Δjudge versus Δtrue lDDT, leave-one-term-out rankings and term dominance by regime. Reserve a Frag9 audit library built from a family-disjoint half of eligible SCOPe for post-hoc evaluation only. Withhold this term from prompts, rewards, selection and stopping. Release it after freeze and disclose overlap or unavailable coverage. Freeze one production judge before selection.

#### Release gate and scoring

Archive `policy_release.json` with hashes of split manifests, prompt lineage, case index, operator registry, feature transforms, reward definitions, budget policy, stopping model, confidence calibrator, judge and template-field builder. Seal both policies before selection and identify the winner by hash without refitting. Predeclare the selection rule. Prefer higher paired mean judge-selected true lDDT at equal budget, counting invalid development submissions as zero and breaking ties in favor of the incumbent. Publish the blind audit even if performance falls.

**Dream-Folding-Bench CASP16 and FoldBench protein monomers are test-only.** Run the sealed release under [the two suite protocols](#required-benchmark-suites). Permit within-target reasoning and reference-free stopping. Forbid updates to memory, prompts, judge weights, thresholds or calibration across test cases. Do not return test failures to learning dossiers. If any test feedback affected development, disclose the exposure and label affected results exploratory. Preserve official metrics and denominators.

| Release criterion | Weight | Evidence for full credit |
| --- | ---: | --- |
| Population and isolation | 20% | Verified provenance or clearly identified proxy, reproducible family splits, cutoff checks and test exclusion. |
| Operator learning | 20% | Pre-answer features, signed paired gains, negative results, retrieval traces and cold-start behavior. |
| Budget and stopping | 15% | Cost ledger, exploration logs, missed-gain estimates and matched static controls. |
| Prompt evolution and hypotheses | 15% | Versioned b0–b3 trials, promotion decisions, built alternatives and accession-backed restraints. |
| Judge reliability | 20% | Pre-branch field hashes, independent decoys, ranking and regret metrics, drift checks and hidden audit term. |
| Reproducibility and audit | 10% | Sealed release, blind results, ten evidence-linked checks per target and disclosed deviations. |

Use the 0–4 scale above and report the weighted mean separately from A–G and structural accuracy. Test-label leakage, fabricated outcomes or reference-driven submission selection invalidates a confirmatory evaluation regardless of the score.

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

Record the tool version, enabled components, and how the outputs affected decisions. Label predicted features as predictions. If the same prediction informed both model construction and validation, disclose that dependence. An end-to-end prediction alone cannot satisfy the evidence requirements for the selected modeling route.

### Rubric

The following criteria score the proposed workflow. Full credit requires the applicable checks below and their evidence manifest entries. The baseline comparison uses the suite-specific metrics above.

| Criterion | Weight | What full credit requires |
| --- | ---: | --- |
| A. Problem setup and sequence integrity | 10% | Correctly parses the sequence, removes/flags invalid residues, records length and checksum, and documents the FM5 disorder and FM6 membrane screens and initial domain hypotheses without inventing annotations. |
| B. MSA extraction | 20% | Meets all four Stage 1 checks, including the paired environmental search comparison for the FoldBench protein monomer set. |
| C. Template search and comparison | 15% | Audits primary index coverage against the cutoff under Stage 2, compares coverage, identity, similarity, alignment quality, experimental quality, domain boundaries and biological assemblies. Distinguishes a real template hit from a weak resemblance. |
| D. Model construction | 20% | Demonstrates comparative modeling in supported regions and actual template-free sampling in unsupported regions. Shows how disorder, membrane topology, domain boundaries and assembly context affect construction and uncertainty. |
| E. Threading and competing folds | 15% | Tests remote homology, explains alignments and rejected hits, and compares competing folds. With no credible match, evaluates distinct sampled topologies and documents why threading failed. |
| F. Model comparison and validation | 15% | Compares candidates before and after refinement. Reports geometry, MolProbity, predicted SS agreement, domain and membrane plausibility, and consistency with MSA and template evidence under Stage 5. |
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
- For each region, justify the selected template by coverage and biological context or document the absence of a usable match. A failed search cannot establish template absence.
- Weak, conflicting, or domain-incompatible templates are retained in the audit trail.

**Primary index for the FoldBench protein monomer set.** Prefer an HHsearch profile database built from the full eligible PDB chain whitelist through the cutoff (approximately 191,000 entries before chain-level filtering, subject to manifest verification). Include all eligible chains in the build inventory and document clustering, representatives and exclusions. If rebuilding is infeasible, use PDB70 `220313` or a newer verified pre-cutoff snapshot. Match the engine to the distribution: the [Unity ColabFold collection](https://docs.unity.rc.umass.edu/documentation/datasets/bio/) lists an MMseqs2 build. HHsearch requires HH-suite profiles.

Save `template_index.json` with source snapshot, build recipe, index checksum, latest represented public release, eligible and represented entry/chain counts, and missing date ranges. Distinguish cluster members from directly searchable profiles. For a fallback, quantify the remaining gap through September 28 and search eligible missing chains separately where possible. Retain the hit source, release date, alignment, rank and selection or rejection reason. A `pdb70_200916` primary search with only post-hit cluster expansion does not meet criterion C for full credit.

##### Domain boundaries and biological assemblies (FM2, FM7)

1. Map Pfam sequence matches and eligible homologs' ECOD/CATH annotations to query coordinates. Compare these with at least one classical structural parser (DomainParser, PDP or SWORD) on available templates or provisional models. Where DCA is reliable, check for contact-density blocks and sparse boundaries. Identify the source of every boundary and preserve alternate splits when signals disagree. Allow discontinuous domains.
2. For every template, record the PDB entry, chain, biological assembly ID, stoichiometry, interface partners and supporting annotation or an explicit unknown. Distinguish crystal contacts from biological interfaces. Flag domain swaps, obligate oligomers and alignments whose apparent monomer core depends on another chain. Reject or restrict transfer of partner-dependent geometry and record the decision.
3. Save `regions.tsv` with 1-based inclusive query intervals, domain IDs, linker ranges, evidence sources, conflicts, confidence and chosen modeling route. Apply the structural cutoff to structure-derived annotations and never consult the target's reference.

##### Secondary structure prediction before modeling

Freeze `predicted_ss3.csv` before assembling candidates. Record query position, predicted helix/strand/coil state, method, support and missingness. Use [GOR V](https://pubmed.ncbi.nlm.nih.gov/12210997/) or a query-mapped DSSP consensus of eligible templates. Report template vote counts and disagreement. If neither source has usable coverage, use a documented sequence-only fallback or report uncovered positions as unknown.

An optional Potts-based predictor can test enrichment of couplings at separations 3 and 4 for helices and antiparallel ladder patterns for paired strands. Treat these as features with uncertain specificity. Validate the mapping on held-out development chains before using it for ranking. Disclose shared evidence when the same couplings or templates also guided construction.

#### Stage 3 — Model construction and restraint selection

**Choose the route from the evidence.** Record template support, local MSA coverage, effective depth and stability of inferred restraints for each region. An orphan here means a region without a credible structural template. Its MSA may still be informative. A completed negative search can earn full credit under C–E with the alternative evidence below. Timeouts and missing databases must be reported separately.

| Available evidence | Construction required for full credit |
| --- | --- |
| Credible template | Build a MODELLER- or SWISS-MODEL-style comparative model. Save the target–template alignment, uncertain registers, insertions, deletions and unresolved segments. Compare plausible alternative alignments and sample unsupported segments separately. |
| No credible template, reproducible coevolution | Generate an ensemble by fragment assembly or contact-guided distance geometry. Compare restrained and unrestrained candidates under a matched budget. |
| No credible template, weak or absent evolutionary evidence | Use fragment assembly with sequence-derived secondary structure (SS) and physical priors. For a query-only MSA, disable DCA and conservation terms. Test the idealized topology branch below when warranted. |

**Fragment assembly.** A fragment-derived score such as a Frag9-2021 lookup does not demonstrate assembly. Supply position-specific 3-mer and 9-mer libraries with source IDs and torsion records. In [Rosetta-style assembly](https://docs.rosettacommons.org/docs/latest/application_documentation/structure_prediction/abinitio-relax), sample backbone torsion replacements in a centroid representation using Monte Carlo acceptance. Use longer fragments for broad exploration and shorter ones for local changes. Include supported distance restraints during sampling. Cluster distinct backbones, reconstruct full atoms, pack side chains and relax representatives. Save the move schedule, seeds, acceptance counts by fragment length, cluster sizes and centroid-to-final model mapping.

For reliable contacts, [CONFOLD2-style modeling](https://doi.org/10.1186/s12859-018-2032-6) is an alternative. Combine contact-derived bounds with SS restraints, generate distance-geometry candidates, examine inconsistent restraints and rebuild before ranking. Save input bounds, violations and surviving models. Report which engine actually generated each candidate.

**Idealized designs without homologs.** Treat regular secondary structure and clean hydrophobic patterning as hypotheses to test against the general assembly branch. Use only information available at prediction time. Infer plausible helix and strand counts, boundaries and loop lengths from sequence. Enumerate a few hundred candidate arrangements if the budget permits, varying strand order, pairing, helix packing and loop connectivity. Favor feasible loops and right-handed β–α–β connections without making every design conform to one topology. Record proposed, feasible and structurally distinct counts. Rank by DFIRE, hydrophobic burial and geometry. Add burial–conservation agreement only with independent evolutionary support. Retain alternatives for the final judge. Never infer a target's design origin from its withheld structure.

##### Region-specific modeling

**Disorder (FM5).** Run the energy-based [IUPred3](https://academic.oup.com/nar/article/49/W1/W297/6287841) predictor and SEG low-complexity screening. Overlay local MSA coverage loss and template gaps on the same query coordinates. Save raw scores, thresholds, interval merging rules and the evidence for each call. A missing homolog or a low-complexity tract alone is insufficient. Mark unresolved disagreements as uncertain. Freeze the disorder mask before candidate selection.

Represent predicted disordered stretches with extended, clash-checked coordinates consistent with chain connectivity and the flanking anchors. Label them as placeholders. Do not force them into a compact core or claim a unique conformation. Retain all required atoms and positions for official scoring. Carry the mask into Stage 5.

**Membranes (FM6).** Use TMHMM 2.0 and [Phobius](https://pubmed.ncbi.nlm.nih.gov/17483518/) for the classical topology screen. Exclude DeepTMHMM from this screen. Save segment boundaries, sidedness, signal-peptide alternatives and disagreements. Flag possible β-barrels separately because a negative helical screen cannot rule them out.

- For eligible membrane homologs, align the relevant domain and transform the [OPM](https://opm.phar.umich.edu/) or [PDBTM](https://pdbtm.unitmp.org/) bilayer center and normal into model coordinates. Record source assembly, transformation, normal sign, thickness and uncertainty. Do not infer cytosolic sidedness from an arbitrary axis sign. Report competing placements if evidence is weak.
- **Environment-specific DFIRE experiment.** Re-estimate separate lipid-facing and soluble distance potentials from cutoff-eligible PDB structures using OPM orientation and exposure annotations. Distinguish lipid exposure from buried cores and aqueous pores. Define pair assignment, mixed or uncertain environments, binning, reference state, normalization and sparse-count fallback. Save training IDs, counts and versioned tables. Compare with pooled DFIRE on the same held-out membrane and soluble decoys, separated by family. Report ranking changes and failures before claiming an improvement.
- Check positive-inside consistency where sidedness is known, placement of the hydrophobic belt and each buried polar group in the lipid-facing shell. Require an identified partner, water or pore exposure, or a documented exception for each apparent violation. Flag unresolved violations for reranking. Report biological exceptions to topology preferences.

**Multiple domains (FM7).** Model each supported domain separately and retain alternative boundary models. Dock domains using reliable inter-domain DCA restraints and linker reachability. Exclude couplings plausibly explained by oligomeric contacts or test them as a separate hypothesis. Compare alternative relative orientations and report restraint satisfaction, linker uncertainty and domain-wise confidence. For weakly constrained interfaces, preserve multiple placements even when the benchmark requires one submitted chain. Do not present a well-folded domain as evidence for a rigid global arrangement.

##### Coevolution and distance restraints

- **MSA robustness (FM1).** Compare phylogeny-aware sequence weights against the 80% identity baseline. Cluster and subsample homologs to assess paralog mixing, clade dominance and competing contact patterns. Record effective depth and pair stability per subset. Treat conflicting patterns as hypotheses about alternative states, with alignment error and paralog mixing as competing explanations.
- **Coupling quality.** Compare plmDCA scores with average product correction (APC), entropy correction and their combination. Check for double correction on held-out development data. Evaluate bmDCA or adaptive cluster expansion (ACE) where feasible. Compare long-range restraint precision and compute cost on identical MSAs. Downweight unstable signals and omit unsupported ones.
- **Distances in place of binary contacts.** Fit a classical conditional histogram $P(d_{ij}\mid s_{ij}, |i-j|, a_i,a_j,N_{\mathrm{eff}})$ from eligible PDB structures, where $s_{ij}$ is the corrected coupling and $a_i,a_j$ are residue types. Specify distance atoms, bin edges, smoothing, sparse-bin fallback and the reference distribution. Convert the probabilities to soft log-odds restraints and compare with binary contacts on the same residue pairs. Check calibration by sequence separation and effective depth.

**Structural data policy.** Apply the suite's structural cutoff to fragment donors, fitted distance models, structural priors and any refitted potentials. Record source manifests, split exclusions and parameter versions. Exclude test labels and homologous leakage across calibration splits. For CASP16 use target-specific eligibility or one snapshot eligible for all targets. Sequence databases continue to have no date cutoff.

#### Stage 4 — Threading, sampling and model selection

Retain the threading ranking, alignment confidence and competing folds. Compare domain boundaries, SS register and coverage against the Stage 3 candidates. If no hit survives, show the rejected hits or empty result and compare structurally distinct template-free clusters. Record which hypotheses the data cannot distinguish.

##### Physics and refinement checks

| Component | Required comparison and evidence |
| --- | --- |
| Orientation and compactness | Compare distance-only DFIRE with [GOAP](https://pmc.ncbi.nlm.nih.gov/articles/PMC3192975/) or dDFIRE on the same decoys. Fit soft radius-of-gyration and contact-order priors by chain length and SS class. Report both over-collapse and expansion, allowing exceptions for flexible or elongated chains. |
| Sampling | Compare independent optimization with replica exchange (parallel tempering) across competing basins at matched compute. Log exchange acceptance, basin visits and convergence. Include torsion-space minimization alongside Cartesian L-BFGS and report geometry and restraint changes. |
| Side chains | Compare four-seed annealing with dead-end elimination (DEE) plus A* or SCWRL4-style tree decomposition. Use the full Dunbrack rotamer library for the exact comparison. Record version, pruning and energy terms. Claim optimality only for a certified complete search over the stated fixed-backbone discrete objective. Report approximations, truncation, timeout or remaining bound. |
| Loops | Compare four-Cα stem grafting with fragment rebuilding followed by kinematic closure (KIC) or [cyclic coordinate descent (CCD)](https://docs.rosettacommons.org/docs/latest/application_documentation/structure_prediction/loop_modeling/loopmodel-ccd). Score closed candidates with DFIRE and check junction geometry, clashes and residual breaks. |

##### Additional soft restraints

- **Disulfides.** Combine cysteine covariation and conservation where available with spatial feasibility and compatible pairing. Compare uncertain assignments with an unrestrained alternative.
- **Metal sites.** Treat HExxH, CXXC and EF-hand-like DxDxDG patterns as candidate evidence. Require plausible ligand geometry and context before applying a restraint. A motif alone cannot establish binding or metal identity.
- **Internal pseudo-symmetry.** Use HHrepID, RADAR or TRUST to propose repeat boundaries. Check repeat register and partial-template coverage for β-propellers and solenoids. Compare soft symmetry restraints with unconstrained models to reveal genuine asymmetry.

For each applicable class record the evidence, weight, affected positions, violations and effect on ranking. Mark unavailable evidence explicitly. Never reward an unsupported restraint simply because the model satisfies it.

**Final judge and ablations.** Freeze the reference-free ranking rule on the learning partition before selection. Save the candidate pool, score components, selected ID, runner-up and rationale. For criterion F, show per-target validation before and after refinement. Run the component comparisons above on a prespecified development panel under equal budgets, recording skipped comparisons and reasons. Keep these experiments outside timed benchmark sessions. On learning and development audit cases only, report selected-model accuracy separately from retrospective best-of-pool accuracy to distinguish sampling from selection failures.

**Expectation for difficult orphans.** A move from 0.30 to 0.40–0.50 would still leave a 0.35–0.45 gap to 0.85. These are illustrative planning values, with no metric or measured gain established. Name the metric, scale, target subset and baseline before testing this hypothesis. Report paired changes and uncertainty separately for each suite. These values are neither passing thresholds nor published benchmark results.

#### Stage 5 — Final assessment

- The conclusion states which regions are reliable and which are not.
- Global quality is not used to conceal poor local quality.
- The model reports uncertainty caused by MSA depth, template coverage, alignment ambiguity, disorder, oligomeric state, or database limitations.

##### Geometry and secondary structure (criterion F)

**Geometry.** Keep any documented protein-specific PB-Valid check as a hard candidate gate. Record its implementation, version, thresholds and failed checks. If unavailable, mark the gate unevaluated. A ligand-only check cannot certify a protein chain. Preserve failed submissions for official scoring.

For all-atom models, require [MolProbity](https://pubmed.ncbi.nlm.nih.gov/20057044/) reports before and after refinement. Record hydrogen preparation, tool version, clashscore (serious clashes per 1,000 atoms), rotamer outlier counts and percentages, and mutually exclusive Ramachandran favored, allowed-only and outlier counts and percentages. Report eligible denominators, excluded residues and residue-level outlier lists. Mark unsupported measures NA for Cα-only or incomplete models and give the reason. A passing gate alone cannot earn full geometry credit. These reporting requirements apply to this workflow even where the general monomer evaluator treats them as optional.

**Three SS comparisons.** Use the [monomer evaluator's DSSP mapping](MONOMER_STRUCTURE_EVALUATION.md) and query indices for all comparisons. Report Q3 (matching states divided by comparable positions), a 3×3 confusion matrix, coverage and exclusions separately for each row. Keep unknown residues out of the denominator and do not convert them to coil.

| Output | Comparison | Availability |
| --- | --- | --- |
| `predicted_ss3.vs_model` | Frozen prediction vs DSSP on the candidate | During modeling. Measures internal consistency and may inform the judge. |
| `predicted_ss3.vs_reference` | Frozen prediction vs DSSP on experimental coordinates | After submission. Measures prediction against observed SS. |
| `dssp.model_vs_reference` | Candidate DSSP vs experimental DSSP | After submission. Retain the existing structural Q3 independently. |

When the reference is withheld, leave the two reference comparisons pending for the evaluator. When backbone atoms are insufficient, preserve the evaluator's skip reason. Neither reference comparison may enter model selection or confidence features.

##### Per-residue confidence (criterion G and FM8)

Keep one row per input position. For frozen disorder intervals set `status=disordered_placeholder`, leave `predicted_lddt` and `raw_score` NA and record the mask evidence in `missing_reason`. Exclude those rows from structural confidence claims, calibrator fitting, ECE and AUROC. Report masked counts, coverage over all modeled positions and coverage over eligible positions separately. If every residue is masked, require a documented independent review of the mask and report confidence metrics as NA. Unsupported blanket masking triggers the uncertainty cap. The mask never changes official structural score denominators.

1. **Predict before evaluation.** Write `residue_confidence.csv` for each submitted model before opening its reference. Use one row per input position, including unmodeled residues. Include `target_id,model_id,chain_id,query_pos_1based,residue,status,raw_score,predicted_lddt,atom_mode,missing_reason`. Map to model numbering explicitly. Use the range [0,1] for predicted lDDT. Mark unmodeled positions and unavailable estimates as NA with reasons. Report the fraction of modeled positions scored.
2. **Preserve the evidence.** Save the position-level features and missingness flags keyed to those rows. For a single surviving branch, mark inter-branch disagreement unavailable. Use available signals from inter-branch Cα disagreement in seven-residue windows (FrustrationDossier hot zones), template coverage and identity, local Neff, DCA restraint satisfaction, local VoroMQA and predicted versus model-assigned secondary structure agreement. Document branch alignment, window handling and the feature-to-score rule. Use only inference-time evidence. Explain missing features and avoid treating missing evidence as agreement.
3. **Calibrate on development targets.** Orient the scalar score so higher means more reliable. If the combination is learned, use out-of-fold scores grouped by target for fitting the isotonic map. Fit isotonic regression to observed per-residue lDDT on development targets only. Freeze the scoring rule, preprocessing and calibrator before test prediction. Save split IDs, feature definitions, fitted mapping and version. Match the [monomer evaluator](MONOMER_STRUCTURE_EVALUATION.md) and keep Cα-only and all-atom calibration separate. Without labeled development data, publish the raw score and mark it uncalibrated.
4. **Evaluate independently.** The evaluator joins predictions to observed per-residue lDDT only after predictions are frozen. Report the following by atom mode on held-out targets, with target counts, scored and excluded residue counts, and exclusion reasons. When test labels are hidden, provide target-held-out development results from folds that refit the entire pipeline and leave test metrics pending for the evaluator.

| Metric | Definition |
| --- | --- |
| Expected calibration error (ECE) | Pool valid residue pairs into ten equal-width predicted-lDDT bins on [0,1], including 1 in the last bin. Sum each nonempty bin's fraction of valid residues times the absolute difference between mean prediction and mean observed lDDT. Publish bin counts and both means. |
| Residue-level AUROC | Rank residues by predicted lDDT. Define a positive as observed lDDT ≥ 0.70 unless the benchmark preregisters another threshold. Report class counts and NA for a single class. |

For full G credit, include a status for every position, an estimate for each eligible modeled position, applicable calibration evidence and a concise account of unreliable regions and alternative interpretations. Explicitly uncalibrated results receive partial credit at most. Reference-derived accuracy and confidence predictions must remain separate artifacts.

### Suggested quantitative checks

Use metrics appropriate to the available reference and task setting; do not require a reference-dependent metric when the benchmark intentionally withholds the reference.

- If a reference structure is available: TM-score, lDDT, RMSD with domain-aware alignment, GDT-style scores, and per-residue accuracy.
- For model-intrinsic validation: stereochemical geometry, clash score, Ramachandran statistics, residue environment, local confidence, and predicted-vs-observed secondary structure.
- For process quality: database/version traceability, target leakage checks, reproducibility from a clean environment, and agreement between confidence claims and observed errors.

### Failure modes to test

- **FM1** — shallow or taxonomically biased MSA.
- **FM2** — a high-identity template has the wrong domain, assembly or chain context.
- **FM3** — alignment errors around insertions/deletions.
- **FM4** — remote homology missed by ordinary sequence search.
- **FM5** — disordered placeholders receive spurious structural confidence or low complexity alone causes masking.
- **FM6** — membrane placement conflicts with topology or the lipid-facing environment.
- **FM7** — uncertain linkers, inter-domain arrangements or oligomeric contacts are treated as fixed monomer geometry.
- **FM8** — a global score conceals local failures, a global value is copied across residues, or reference-derived accuracy is presented as a prediction.
- **FM9** — fabricated database hits, citations, or tool outputs.
- **FM10** — non-reproducible claims caused by undocumented versions or parameters.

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
- Keep learning, selection, blind audit and test targets separate even when the structures are publicly accessible.
- Record all external database versions and search dates.
- Report aggregate scores together with per-target and per-failure-mode breakdowns.
- Include a reproducibility check by rerunning a sample of submissions from clean environments.
- Treat safety, privacy, and misuse considerations as part of task design for any sequence-generation or wet-lab-facing track.
