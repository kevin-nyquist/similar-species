## Biodiversity & Genomic Discovery Platform

The idea: Build a platform that analyzes publicly available genetic sequencing data to identify genetic similarities between organisms, track biodiversity, and discover interesting links between species that may appear entirely unrelated

# Background
My fascination with ecology started during my Junior year of college exploring the campus investigating the details that I had largely ignored during my first three years there. With each exploration into a different species, I found the topic increasingly fascinating, and I continue to find myself delving into the endless world of taxonomy and genealogy. There is so much yet to be discovered, and there are so many amazing discoveries happening every day despite biodiversity shrinking. With modern tools in data analysis, I can use this ever-expanding bank of information to tell stories about the world and the various species that surround us.

# Sequencing Types Explored
Amplicon Sequencing (16S/COI)
- Reads from selected genetic markers

Metagenomic sequencing
- DNA from many organisms in a a sample

# Data sources:
- NCBI Sequence Read Archive — large public sequencing repository
- NCBI GenBank — assembled genomes and nucleotide sequences
- GBIF — species observations and occurrence records

# Goal:
Use AI to explain relationships and discover interesting similarities between species.

Answer the Questions:
You're not just trying to identify whether two trees are related. You want to understand:
1. How genetically similar are two species or subspecies?
2. Which genetic differences distinguish their populations?
3. Do populations of the same subspecies exhibit different gene-expression patterns in different habitats?
**Future**Are those expression differences associated with environmental adaptation, such as drought tolerance, soil composition, temperature, or elevation?

## Technology/Infrastructure:

NCBI → Bioinformatics → Databricks
1. NCBI SRA
   
   Retrieve run accessions, sample metadata, sequencing type, and FASTQ data.

2. SRA Toolkit
   
   prefetch → fasterq-dump
   
   Convert sequencing data into FASTQ files.

3. Bioinformatics processing
   
   Use FastQC(Seq quality assessment), Salmon(transcript quantification), and DESeq2(Differential gene expression) for an RNA-seq experiment or a reference-based SNP workflow for genomic comparisons.
   
   Generate taxonomic classifications and sequence similarity results.

4. Databricks Bronze / Silver / Gold
   
   Store raw metadata, normalized sample information, taxonomic classifications, and aggregated results.

5. AI discovery agent
   
   Query the processed results, identify interesting relationships, compare samples, and explain potential discoveries.