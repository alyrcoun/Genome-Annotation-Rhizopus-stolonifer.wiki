# RESULTS SUMMARY

My Annotation Summary
Total Gene Count: 23,936
Mean Gene Length: 1,764 bp
Mean Exons per Gene: 3.6

### Comparison of my `hifiasm` (HiFi + Hi-C) primary contig assembly against the published primary (`hifiasm`) and Hi-C scaffolded assemblies from Sun et al. (2026)

| Metric | Published Hi-C Scaffolded | **My `hifiasm` Assembly** |
| :--- | :---: | :---: |
| **Assembly Size (bp)** | 48,208,381 | 54,987,648 |
| **Contig / Scaffold Count** | 18 (11 chr + 7 unplaced) | 153 |
| **Max Contig / Scaffold (bp)** | 6,651,178 | 6,151,000 |
| **N50 Length (bp)**| 4,366,636 | 3,901,000 |


### Nucleotide vs. Protein Completeness Comparison(`compleasm`)

| Category | Published Assembly (BUSCO) | Nucleotide | Protein Mode |
| :--- | :---: | :---: | :---: |
| **Complete (C)** | `98.9%` (`1,596`) | `98.77%` (`2,883`) | `91.33%` (`2,666`) |
| **Complete & Single-Copy (S)** | `92.8%` (`1,497`) | `94.18%` (`2,749`) | `78.79%` (`2,300`) |
| **Complete & Duplicated (D)** | `6.1%` (`99`) | `4.59%` (`134`) | `12.54%` (`366`) |
| **Fragmented (F)** | `0.6%` (`10`) | `0.38%` (`11`) | `4.04%` (`118`) |
| **Missing (M)** | `0.5%` (`8`) | `0.86%` (`25`) | `4.62%` (`135`) |


### Structural Gene Annotation Summary (`Helixer`)

| Metric | Published Annotation | **My `Helixer` Annotation** |
| :--- | :---: | :---: |
| **Total Protein-Coding Genes** | 11,737 | 23,936 |
| **Mean Gene Length (bp)** | 1,530 bp | 1,764 bp |
| **Mean Exons per Gene** | Not reported | 3.6 |

## Reflection 
**Where do your nucleotide and protein compleasm results disagree? What does a gene that is complete at the nucleotide level but missing or fragmented at the protein level tell you — about your assembly, about Helixer, or about both?**

My genome size is a little bit larger (54.9 vs 48.2 Mb) and more fragmented (N50 of 3.9 vs 4.23 Mb) but overall, didn't differ too much. It likely is due to Helixer being more conservative and not forcing heterozygosity or counting overlapping regions.

**How reasonable does your Helixer annotation look? Use your gene count and structure summary, compared against the published annotation for your species, to support your answer.**

Nucleotide completeness scores closely matched with mine at 98.77% and the paper at 98.9%/. Protein completeness dropped to 91.33% meaning it could have missed genes or messed up somehow when translating them into proteins. Helixer predicted 23,936 genes when the paper only reported 11, 737 genes. It more than doubled the amount of genes, likely due to splitting single genes in half or marking random DNA as a gene.

**How could you use the assembly and the annotation together in your own research? Be specific about the question you would ask and which output you would actually need.**

My research investigates how nighttime UV-B and UV-C exposures impact hop downy mildew and prime the host plant's immune system. I could use gff3 to build a custom gene map for hop downy mildew that I can then use as reference when analyzing lab data and track how pathogen effectors and plant defenses respond in real time.