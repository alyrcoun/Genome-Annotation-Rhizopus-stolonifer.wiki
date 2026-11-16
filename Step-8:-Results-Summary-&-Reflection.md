### RESULTS SUMMARY

Stats Table (Nucleotide vs. Protein Completeness)
Metric | Nucleotide Assembly (compleasm genome) | Protein Annotation (compleasm protein)
-- | -- | --
Complete (C) | 98.77% | 91.33%
Single-copy (S) | 94.18% | 78.79%
Duplicated (D) | 4.59% | 12.54%
Fragmented (F) | 0.38% | 4.04%
Missing (M) | 0.86% | 4.62%
Total BUSCO groups | 2919 | 2919

Annotation Summary
Total Gene Count: 23,936
Mean Gene Length: 1,764 bp
Mean Exons per Gene: 3.6

## Reflection 
### Where do your nucleotide and protein compleasm results disagree? What does a gene that is complete at the nucleotide level but missing or fragmented at the protein level tell you — about your assembly, about Helixer, or about both?


### How reasonable does your Helixer annotation look? Use your gene count and structure summary, compared against the published annotation for your species, to support your answer.


### How could you use the assembly and the annotation together in your own research? Be specific about the question you would ask and which output you would actually need.

## 2. Published Literature Benchmarks

Baseline metrics reported by Sun et al. (2026) for isolate PRFJ02:

* **Ploidy & Zygosity:** Haploid 
* **Estimated Genome Size ($k$-mer):** `49.0 Mb`
* **Repetitive Content:** `39.64%` 
* **Chromosome Structure:** `11` chromosomes (`20` of `22` telomeric `5'-ACAACC-3'` repeats detected across 10 chromosomes)
* **Published Gene Models:** `11,885` total genes (`11,737` protein-coding genes, `87` rRNAs, `398` tRNAs; mean gene length: `1,530 bp`)

---

## 3. Comparison of my `hifiasm` (HiFi + Hi-C) primary contig assembly against the published primary (`hifiasm`) and Hi-C scaffolded assemblies from Sun et al. (2026)

| Metric | Published Primary (`hifiasm`) | Published Hi-C Scaffolded | **Our `hifiasm` Assembly** |
| :--- | :---: | :---: | :---: |
| **Assembly Size (bp)** | `48,208,123` | `48,208,381` | `54,987,648` |
| **Contig / Scaffold Count** | `21` | `18` (`11` chr + `7` unplaced) | `153` |
| **Max Contig / Scaffold (bp)** | `6,159,681` | `6,651,178` | `6,151,000` |
| **N50 Length (bp)** | `4,233,866` | `4,366,636` | `3,901,000` |
| **L50 / L90** | `5` / `10` | `5` / `10` | `6` / `28` |
| **GC Content (%)** | `35.9%` | `35.9%` | `37.46%` |

---

## 4. Completeness Evaluation: Nucleotide vs. Protein (`compleasm`)

| Completeness Category | Published Assembly (BUSCO) | **Assembly — Nucleotide Mode (`compleasm genome`)** | **Annotation — Protein Mode (`compleasm protein`)** |
| :--- | :---: | :---: | :---: |
| **Complete (C)** | `98.9%` (`1,596`) | `98.77%` (`2,883`) | `91.33%` (`2,666`) |
| **Complete & Single-Copy (S)** | `92.8%` (`1,497`) | `94.18%` (`2,749`) | `78.79%` (`2,300`) |
| **Complete & Duplicated (D)** | `6.1%` (`99`) | `4.59%` (`134`) | `12.54%` (`366`) |
| **Fragmented (F)** | `0.6%` (`10`) | `0.38%` (`11`) | `4.04%` (`118`) |
| **Missing (M)** | `0.5%` (`8`) | `0.86%` (`25`) | `4.62%` (`135`) |

---

## 5. Structural Gene Annotation Summary (`Helixer`)

| Annotation Metric | Published Annotation (Sun et al., 2026) | **Our `Helixer` Annotation** |
| :--- | :---: | :---: |
| **Total Protein-Coding Genes** | `11,737` | `23,936` |
| **Mean Gene Length (bp)** | `1,530 bp` | `1,764 bp` |
| **Mean Exons per Gene** | Not reported | `3.6` |