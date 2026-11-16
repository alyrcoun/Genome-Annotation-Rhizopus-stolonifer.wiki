# * **Target Organism & Isolate:** *Rhizopus stolonifer* isolate PRFJ02 (isolated from passion fruit).

## *Rhizopus stolonifer* Genome Assembly & Annotation Guide

### Genome Publication:
Preprint Citation: Sun, J., Chen, G., Gardiner, D. M., Zhang, X., Aitken, E. A. B., Yang, L., & Chen, A. (2025). A Chromosome-Level Genome Assembly of Rhizopus stolonifer from Passion Fruit. Preprints.org. doi: 10.20944/preprints202510.0516.v1

Published Dataset/Version Citation: Sun, J., Chen, G., Gardiner, D., Morrison, S., Zhang, X., Aitken, E., Yang, L., & Chen, A. (2026). A chromosome-level genome assembly of Rhizopus stolonifer from passion fruit. Zenodo. https://doi.org/10.5281/zenodo.18521605

### Accessions for the SRA/ENA run IDs and BioProject: Download raw sequencing files from NCBI Sequence Read Archive (SRA) using the project's unique identifiers.
* NCBI BioProject: `PRJNA1337812`
* NCBI SRA Run IDs: 
* **`SRR35738425`:** PacBio HiFi long-read sequencing library.
* **`SRR35738426`:** Illumina NovaSeq paired-end Hi-C sequencing library.


* **Completed Workflow Overview:** Every step of this pipeline has been executed on ISAAC inside `/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/`:
  1. Trimmed PacBio HiFi long reads (`SRR35738426`) with `fastplong` in `analysis/01_fastplong`.
  2. Assembled the genome *de novo* with Hi-C integration using `hifiasm` (`rstol_PRFJ02.hic.p_ctg.fasta`) in `analysis/02_hifiasm`.
  3. Evaluated contiguity (`rstol_PRFJ02.hic.p_ctg.stats.txt`) and nucleotide completeness (`compleasm_nucleotide/`) in `analysis/03_assembly_qc`.
  4. Predicted gene models (`rstol_PRFJ02.hic.p_ctg.gff3`) using the `Helixer` Apptainer container in `analysis/04_helixer`.
  5. Extracted translated proteins (`rstol_PRFJ02.hic.p_ctg.PROTEINS.fasta`), ran protein-mode completeness (`compleasm_protein/`), and summarized GFF3 structure (`rstol_PRFJ02.hic.p_ctg.agat_stats.txt`) in `analysis/05_annotation_qc`.


### Notes:

* **PacBio HiFi Long Reads:** Traditional short DNA sequencing reads (like Illumina) are too short to span repetitive regions, making it hard to assemble genomes. PacBio HiFi reads are thousands of base pairs long with very high accuracy, allowing us to span repeats and piece together continuous stretches of DNA (contigs).
* **Hi-C Data:** Hi-C is a technique that measures which pieces of DNA physically touch each other inside the cell nucleus. By feeding Hi-C data into our assembler, we can connect contigs into full, chromosome-scale scaffolds.
