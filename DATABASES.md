# AlphaFold-related sequence, structure, and template databases

This page collects official download entry points and the database roles used by AlphaFold 2 (AF2) and AlphaFold 3 (AF3). Database versions are part of the experiment: record the release, download date, and checksum in each benchmark run.

## Quick-start download scripts

| Pipeline | Official download entry point | Notes |
| --- | --- | --- |
| AlphaFold 2 — full databases | [`scripts/download_all_data.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_all_data.sh) | Downloads the full AF2 database bundle and model parameters. The official documentation estimates about 556 GB to download and about 2.62 TB after extraction. |
| AlphaFold 2 — reduced databases | [`scripts/download_all_data.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_all_data.sh) with `reduced_dbs` | Use with AF2's `--db_preset=reduced_dbs`; this uses Small BFD instead of the full BFD and a reduced database set. |
| AlphaFold 3 | [`fetch_databases.sh`](https://github.com/google-deepmind/alphafold3/blob/main/fetch_databases.sh) | `./fetch_databases.sh [DB_DIR]`; the official AF3 documentation estimates about 252 GB to download and about 630 GB after extraction. |

## AlphaFold 2 databases

| Database | Role | Download / official source |
| --- | --- | --- |
| BFD | Large protein sequence database for MSA generation | [BFD / MMseqs](https://bfd.mmseqs.com/) or the AF2 [`download_all_data.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_all_data.sh) script |
| Small BFD | Reduced-database alternative for faster/lower-storage AF2 runs | [BFD / MMseqs](https://bfd.mmseqs.com/) or the AF2 reduced-database script above |
| MGnify | Metagenomic protein sequences for MSA generation | [MGnify](https://www.ebi.ac.uk/metagenomics/) or the AF2 [`download_mgnify.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_mgnify.sh) script |
| UniRef90 | Clustered UniProt protein sequences for MSA generation | [UniRef](https://www.uniprot.org/help/uniref) or the AF2 [`download_uniref90.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_uniref90.sh) script |
| UniRef30 / UniClust30 | Clustered protein sequences used by the AF2 HH-suite search path | [UniClust](https://uniclust.mmseqs.com/) or the AF2 [`download_uniref30.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_uniref30.sh) script |
| PDB70 | Sequence/profile template database for HH-suite template search | [HH-suite PDB70](http://wwwuser.gwdg.de/~compbiol/data/hhsuite/databases/hhsuite_dbs/) or the AF2 [`download_pdb70.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_pdb70.sh) script |
| PDB / mmCIF | Experimental structures used for template search | [RCSB PDB](https://www.rcsb.org/) or the AF2 [`download_pdb_mmcif.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_pdb_mmcif.sh) script |
| PDB SEQRES | Protein sequences from PDB entries; especially relevant to AlphaFold-Multimer template search | [RCSB PDB](https://www.rcsb.org/) or the AF2 [`download_pdb_seqres.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_pdb_seqres.sh) script |
| UniProt | Protein sequences; used by AF2-Multimer in the official pipeline | [UniProt](https://www.uniprot.org/uniprot/) or the AF2 [`download_uniprot.sh`](https://github.com/google-deepmind/alphafold/blob/main/scripts/download_uniprot.sh) script |

The authoritative AF2 database list, presets, storage estimates, and reproducibility notes are in the [AlphaFold genetic databases documentation](https://github.com/google-deepmind/alphafold#genetic-databases).

## AlphaFold 3 databases

The AF3 repository's [`fetch_databases.sh`](https://github.com/google-deepmind/alphafold3/blob/main/fetch_databases.sh) downloads the versions used for the AF3 paper from the official Google Cloud Storage mirror. The direct links below are the individual compressed files in that script.

### Protein sequence and MSA databases

| Database | Role | Direct download |
| --- | --- | --- |
| BFD small | Protein sequence search for MSA generation | [`bfd-first_non_consensus_sequences.fasta.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/bfd-first_non_consensus_sequences.fasta.zst) |
| MGnify | Metagenomic protein sequences for MSA generation | [`mgy_clusters_2022_05.fa.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/mgy_clusters_2022_05.fa.zst) |
| UniProt | Protein sequence search, including paired-MSA support | [`uniprot_all_2021_04.fa.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/uniprot_all_2021_04.fa.zst) |
| UniRef90 | Protein sequence search and profile construction for template search | [`uniref90_2022_05.fa.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/uniref90_2022_05.fa.zst) |

### Structure and template databases

| Database | Role | Direct download |
| --- | --- | --- |
| PDB mmCIF | Experimental structures used for template search | [`pdb_2022_09_28_mmcif_files.tar.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/pdb_2022_09_28_mmcif_files.tar.zst) |
| PDB SEQRES | PDB-derived sequence database used for template search | [`pdb_seqres_2022_09_28.fasta.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/pdb_seqres_2022_09_28.fasta.zst) |

### RNA databases included in the AF3 data pipeline

These are not needed for a protein-only benchmark, but they are part of the official AF3 database bundle and should be retained for mixed biomolecule tasks:

| Database | Direct download |
| --- | --- |
| NT RNA | [`nt_rna_2023_02_23_clust_seq_id_90_cov_80_rep_seq.fasta.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/nt_rna_2023_02_23_clust_seq_id_90_cov_80_rep_seq.fasta.zst) |
| Rfam | [`rfam_14_9_clust_seq_id_90_cov_80_rep_seq.fasta.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/rfam_14_9_clust_seq_id_90_cov_80_rep_seq.fasta.zst) |
| RNAcentral | [`rnacentral_active_seq_id_90_cov_80_linclust.fasta.zst`](https://storage.googleapis.com/alphafold-databases/v3.0/rnacentral_active_seq_id_90_cov_80_linclust.fasta.zst) |

The authoritative AF3 setup instructions are in the [official installation guide](https://github.com/google-deepmind/alphafold3/blob/main/docs/installation.md). The AF3 model parameters are separate from these databases and are subject to their own access and terms-of-use requirements.

## AlphaFold Protein Structure Database

For reference structures and precomputed predictions rather than local inference databases:

- [AlphaFold Protein Structure Database downloads](https://www.alphafold.com/download) — bulk downloads for model-organism proteomes, global-health proteomes, and Swiss-Prot predictions.
- [AlphaFold DB FTP area](https://ftp.ebi.ac.uk/pub/databases/alphafold) — bulk archives and collaborator datasets.
- [AlphaFold DB FAQ](https://www.alphafold.com/faq) — file formats, PAE downloads, and bulk-download guidance.

## Reproducibility checklist

- Record the exact Git commit of the AF2/AF3 repository and the database preset.
- Record database versions, URLs, download dates, and SHA-256 checksums.
- Keep template cut-off dates fixed during evaluation.
- Do not mix PDB coordinate files and PDB SEQRES files from incompatible releases.
- Report whether a target or close homolog was present in the database before the evaluation date.
- Check the license and terms of use for every database and model parameter bundle.
