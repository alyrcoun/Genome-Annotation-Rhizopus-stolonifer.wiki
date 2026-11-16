Welcome to the Genome-Annotation-Rhizopus-stolonifer wiki!

# *Rhizopus stolonifer* Genome Assembly & Annotation Guide

## Find a published genome for -Rhizopus-stolonifer. It must have both long read and Hi-C data. Assemble, evaluate the assemblies, and annotate.

* **Target Organism & Isolate:** *Rhizopus stolonifer* isolate PRFJ02 (isolated from passion fruit).
* **Data Types Available:** Both PacBio HiFi long-read sequencing and Illumina paired-end Hi-C chromatin conformation capture data are publicly available under this project.
* **Overview of Workflow:** Download and trim the raw PacBio HiFi and Hi-C reads, assemble the genome *de novo* with `hifiasm`, check assembly contiguity with `bbmap` and completeness with `compleasm` (nucleotide mode), predict genes with `Helixer`, translate proteins with `gffread`, check protein completeness with `compleasm` (protein mode), and summarize gene structure with `AGAT`.