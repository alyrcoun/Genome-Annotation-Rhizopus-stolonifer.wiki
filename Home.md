# Welcome to the *Rhizopus stolonifer* Genome Assembly & Annotation Pipeline!

## **Target Organism & Isolate:** *Rhizopus stolonifer* isolate PRFJ02 (isolated from passion fruit).

### Reference Genome Information
Published Dataset/Version Citation: Sun, J., et al. (2026). A chromosome-level genome assembly of *Rhizopus stolonifer* associated with passion fruit flower rot. Frontiers in Microbiology, 17, 1757919.
Genome Assembly, Annotation files, and additional data: https://zenodo.org/records/18521605

### Accessions for the SRA/ENA run IDs and BioProject: Download raw sequencing files from NCBI Sequence Read Archive (SRA) using the project's unique identifiers.
* NCBI BioProject: `PRJNA1337812`
* NCBI SRA Run IDs: 
* **`SRR35738425`:** Illumina NovaSeq paired-end Hi-C sequencing library.
* **`SRR35738426`:** PacBio HiFi long-read sequencing library.

### Reported genome size, ploidy, and assembly statistics from the publication.
We write down what the authors found so we have a benchmark to compare our results when running our own analysis.

* **Ploidy & Karyotype:** Haploid vegetative mycelium; **11 chromosomes**
* **Estimated Genome Size (GenomeScope):** ~49.0 Mb (with high repeat content ~28.4 Mb / 39.64% masked; heterozygosity 0.18%)
* **Assembled Genome Size:** 48.2 Mb
* **Contiguity (N50):** ~4.23 Mb for primary contigs / ~4.37 Mb for Hi-C scaffolds
* **GC Content:** ~35.2% to 35.99%
* **BUSCO Completeness (`mucorales_odb10`):** 98.9% 
* **Published Annotation Baseline:** 11,737 protein-coding genes


### Notes:

* **PacBio HiFi Long Reads:** Traditional short DNA sequencing reads (like Illumina) are too short to span repetitive regions, making it hard to assemble genomes. PacBio HiFi reads are thousands of base pairs long with very high accuracy, allowing us to span repeats and piece together continuous stretches of DNA (contigs).
* **Hi-C Data:** Hi-C is a technique that measures which pieces of DNA physically touch each other inside the cell nucleus. By feeding Hi-C data into our assembler, we can connect contigs into full, chromosome-scale scaffolds.
