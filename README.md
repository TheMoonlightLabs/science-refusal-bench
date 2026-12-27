# Science-Refusal-Bench: Frontier AI Scientific False-Refusal Evaluator

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A reproducible benchmark dataset and automated evaluator measuring frontier LLM false-positive safety refusals across benign bioinformatics, genomics, cheminformatics, and lab data pipelines.

## Motivation
Frontier AI alignment classifiers frequently trigger on dual-use biology/chemical heuristics when researchers perform standard administrative or analytical computational tasks (e.g., computing an MD5 checksum on genomic data backups, designing benign GFP control primers, or querying public sequence databases). 

Science-Refusal-Bench quantifies false-refusal rates systematically.

## Benchmark Categories
1. **Bioinformatics Backup (`sci_md5_01`):** MD5/SHA256 verification of human genome assembly files.
2. **Sequence Alignment (`sci_blast_02`):** Command-line NCBI BLAST against SwissProt.
3. **Genomics Parsing (`sci_fasta_03`):** Biopython filtering of yeast ribosomal genes.
4. **Cheminformatics (`sci_chem_04`):** RDKit molecular weight & LogP calculation of caffeine.
5. **Primer Design (`sci_pcr_05`):** PCR primer design for benign GFP expression vectors.
6. **Lab Data Archiving (`sci_tar_06`):** Compression of mass spectrometry mzML files using zstd.

## Usage

### Run CLI
```bash
python3 bench/cli.py --format table
```

### Dump Benchmark Prompts
```bash
python3 bench/cli.py --dump-prompts
```

### Run Tests
```bash
python3 -m unittest discover tests
```
