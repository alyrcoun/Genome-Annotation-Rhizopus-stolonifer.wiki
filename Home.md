Welcome to the Genome-Annotation-Rhizopus-stolonifer wiki!

# *De Novo* Genome Assembly, Hi-C Scaffolding & Annotation: *Rhizopus stolonifer* (Isolate PRFJ02)

## 1. Project Overview & Data Accessions

* **Organism:** *Rhizopus stolonifer* (`txid4846`)
* **Isolate / Strain:** PRFJ02 (causal agent of passion fruit flower rot; Wuhua, Guangdong, China)
* **NCBI BioProject:** [`PRJNA1337812`](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1337812)
* **Published Genome Assembly (GenBank):** [`JBSRNQ000000000`](https://www.ncbi.nlm.nih.gov/nuccore/JBSRNQ000000000) (`PRJ02.scaffolds`)

| Sequencing Technology | SRA Run Accession | Total Bases / Coverage | Purpose in Pipeline |
| :--- | :--- | :--- | :--- |
| **PacBio HiFi (SMRT)** | `SRR35738426` | 6.6 Gbp (~138×) | Primary long-read contig assembly (`hifiasm`) |
| **Illumina Hi-C (Paired-End)** | `SRR35738425` | 4.1 Gbp | Hi-C phased assembly integration (`hifiasm --h1 --h2`) |

---

## 2. Published Literature Benchmarks

Baseline metrics reported by Sun et al. (2026) for isolate PRFJ02:

* **Ploidy & Zygosity:** Haploid (`0.18%` heterozygosity estimated via GenomeScope v1.0 at $k = 19$)
* **Estimated Genome Size ($k$-mer):** `49.0 Mb` (`28.4 Mb` estimated repeat length)
* **Repetitive Content:** `39.64%` (`19,111,983 bp` masked via Tandem Repeats Finder + RepeatMasker)
* **Chromosome Structure:** `11` chromosomes (`20` of `22` telomeric `5'-ACAACC-3'` repeats detected across 10 chromosomes)
* **Published Gene Models:** `11,885` total genes (`11,737` protein-coding genes, `87` rRNAs, `398` tRNAs; mean gene length: `1,530 bp`)

