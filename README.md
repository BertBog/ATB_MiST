This document describes how MLST was performed on the majority of assemblies in the
[AllTheBacteria](https://allthebacteria.org) database.

## Software

- [MiST v1.0.0](https://github.com/BioinformaticsPlatformWIV-ISP/MiST)
- [Minimap2 v2.28](https://github.com/lh3/minimap2)

## Schemes
An overview of the MLST schemes used is provided in the `schemes.tsv` file.
Each column corresponds to an argument of [mist download](https://github.com/BioinformaticsPlatformWIV-ISP/MiST/wiki/downloading-schemes)

Currently, this covers ~88% of the datasets in ATB, feel free to add DBs to the file.

All schemes were downloaded on **February 5th, 2026**, with authorization for both PubMLST and Institut Pasteur databases.

## Methodology

The workflow used to perform MLST calling was as follows:

1. Download an ATB archive.
2. Extract the archive into directories grouped by species, using sanitized species names (from the 
´species_sylph` column).
3. Iterate over each species directory and run `mist call` with the corresponding MLST database, when available.
4. Parse and aggregate the MiST output into a single result table.

The full workflow completes in under 24 hours using 32 CPU cores.
While functional, this setup is likely suboptimal and could be further optimized.

`Snakemake` was used in combination with Bash loops to avoid generating a very large DAG, at the cost of some lost 
parallelism and performance.

## Commands

```bash
wget --content-disposition {params.url} -O {output.TAR_XZ}
tar xf {input.TAR_XZ} -C {output.DIR}

# Downloading & indexing the database
mist download \
  --downloader {params.downloader} \
  --output {output.DIR} \
  --url {params.url} \
  --include-profiles \
  --dir-tokens $DIR_TOKENS

mist index \
  --fasta-list {input.DIR}/fasta_list.txt \
  --profiles {input.DIR}/profiles.tsv \
  --output {output.DIR} \
  --threads {threads}

# Calling alleles
mist call \
    --fasta "$path_fasta" \
    --db schemes/index/$species \
    --out-json "{output.DIR}/$species/$sample.json" \
    --threads {threads} \
    --multi longest
```

## Output

The output contains the following columns.

| Column      | Description                                                |
|-------------|------------------------------------------------------------|
| arhive_name | Name of the ATB archive                                    |
| name        | Dataset name (BioSample accession)                         |
| species     | Sanitized species name, based on the `species_sylph` field | 
| ST          | Best matching sequence type (ST) based on % matching loci  |
| pct_match   | Percent of loci matching the reported ST                   |
| alleles     | JSON dump of the detected alleles*                         | 

Notes:
- `-` denotes missing alleles
- a star followed by four characters denotes novel allele hashes (e.g.: `*ec46`)
