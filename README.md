# LLM Native Protein Modeling and Design

Test and improve the native ability of large language models (LLMs) for protein modeling and design.

## Project goal

This project evaluates whether an LLM can plan, execute, inspect, and improve protein modeling workflows using sequence databases, structure databases, established modeling methods, and reproducible evidence.

The benchmark emphasizes:

- scientifically valid reasoning and tool selection;
- reproducible intermediate artifacts;
- structural quality and biological plausibility;
- calibrated uncertainty and failure analysis;
- iterative improvement rather than one-shot answers.

## Current rubric tracks

1. Protein structure prediction
   - extract an MSA from sequence databases;
   - compare the target sequence against a template database;
   - build a homology model following MODELLER- and SWISS-MODEL-style workflows;
   - build a threading-based model;
   - compare models, identify failure modes, and report confidence.
2. Other tasks: TBD

See [AGENTIC_FOLDING.md](AGENTIC_FOLDING.md) for the evaluation specification.

## Database download links

See [DATABASES.md](DATABASES.md) for official AlphaFold2/3 sequence, structure, template, and AlphaFold DB download links, including the full and reduced database recipes.

For benchmark-wide aggregation and automatic HTML reporting, see [BENCHMARK_REPORT_RUBRICS.md](BENCHMARK_REPORT_RUBRICS.md).

## Status

Early-stage benchmark design. The first milestone is a small, auditable set of protein targets spanning easy, remote-homology, disordered, oligomeric, and membrane-protein cases.
