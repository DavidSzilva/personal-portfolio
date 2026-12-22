# Bioinformatics projects

I have run bioinformatics pipelines across four areas: genomics, metabarcoding, shotgun metagenomics and metagenome-assembled genomes (MAGs). The work focuses on host-associated microbiomes.

- **Scale:** more than 50 host-associated samples, with multiple replicates per sample
- **Environment:** Bash and R, on a high-performance computing (HPC) server

> **Status:** most of the results are still unpublished, so this page describes the methods and tools only. See my [publications](../../README.md#publications) for the work that is already public.

| Area | What I have done | Main tools and databases |
| --- | --- | --- |
| **Genomics** | Read cleaning, mapping, variant calling, kinship analysis | BBMap, SAMtools, GATK, ANGSD, NGSrelate |
| **Metabarcoding** (16S rRNA gene) | Read cleaning, ASV calling, taxonomic identification, alpha and beta diversity | DADA2, SILVA, phyloseq |
| **Shotgun metagenomics** | Taxonomic identification, diversity analysis | Kraken2, Bracken |
| **MAGs** | Genome assembly from metagenomes, diversity and functional analysis | metaSPAdes, anvi'o |

These are the main steps and tools, not a full list.

## Genomics

I have taken sequencing data from raw reads to population-level results: cleaning the reads, mapping them to a reference genome, calling variants and estimating how closely related individuals are.

## Metabarcoding

I have processed 16S rRNA gene amplicon data into amplicon sequence variants (ASVs), identified the taxa present, and compared diversity within samples (alpha) and between them (beta).

## Shotgun metagenomics

I have identified the taxa present in whole-community sequencing data, estimated their abundance, and analysed the diversity of the communities.

## Metagenome-assembled genomes

I have reconstructed microbial genomes directly from metagenomic data, then used them to study the diversity and functions of the community.

[Back to the main page](../../README.md)
