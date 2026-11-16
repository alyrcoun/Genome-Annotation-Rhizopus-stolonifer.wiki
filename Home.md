# *Rhizopus stolonifer* Genome Assembly & Annotation Guide

Find a published genome for *Rhizopus-stolonifer*.  It must have both long read and Hi-C data.  Assemble, evaluate the assemblies, and annotate.

### Genome Publication:
Preprint Citation: Sun, J., Chen, G., Gardiner, D. M., Zhang, X., Aitken, E. A. B., Yang, L., & Chen, A. (2025). A Chromosome-Level Genome Assembly of Rhizopus stolonifer from Passion Fruit. Preprints.org. doi: 10.20944/preprints202510.0516.v1

Published Dataset/Version Citation: Sun, J., Chen, G., Gardiner, D., Morrison, S., Zhang, X., Aitken, E., Yang, L., & Chen, A. (2026). A chromosome-level genome assembly of Rhizopus stolonifer from passion fruit. Zenodo. https://doi.org/10.5281/zenodo.18521605

### Accessions for the SRA/ENA run IDs and BioProject:
* NCBI BioProject: PRJNA1337812
* NCBI SRA Run IDs: SRR35738425 and SRR35738426 (one is the single-end PacBio HiFi library and the other is the paired-end Illumina NovaSeq 6000 Hi-C library


* **Target Organism & Isolate:** *Rhizopus stolonifer* isolate PRFJ02 (isolated from passion fruit).
* **Data Types Available:** Both PacBio HiFi long-read sequencing and Illumina paired-end Hi-C chromatin conformation capture data are publicly available under this project.
* **Overview of Workflow:** Download and trim the raw PacBio HiFi and Hi-C reads, assemble the genome *de novo* with `hifiasm`, check assembly contiguity with `bbmap` and completeness with `compleasm` (nucleotide mode), predict genes with `Helixer`, translate proteins with `gffread`, check protein completeness with `compleasm` (protein mode), and summarize gene structure with `AGAT`.

