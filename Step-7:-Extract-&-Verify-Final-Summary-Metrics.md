### Getting the Final Results
When `05_annotation_qc.qsh is complete, the entire assembly and annotation pipeline is finished. Summary metrics across `03_assembly_qc` and 05_annotation_qc` are ready to extract!

Run these commands directly on the login node `login2` to pull the assembly contig stats, nucleotide vs. protein completeness scores, and structural gene metrics from directories.
```
# Open project directory
cd BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"

# Or set shortcut path to it
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
{
# 1. BBMap Assembly Contiguity Metrics (03_assembly_qc)
# Prints total genome length (bp), contig count, longest contig, N50, L50, and GC%
echo "=== 1. BBMAP ASSEMBLY CONTIGUITY ==="
cat ${BASE}/analysis/03_assembly_qc/rstol_PRFJ02.hic.p_ctg.stats.txt

# 2. Nucleotide vs. Protein compleasm Completeness (03_assembly_qc vs. 05_annotation_qc)
# Prints Single-copy (S), Duplicated (D), Fragmented (F), Missing (M), and Total markers (N)
# against mucorales_odb10 for both the raw DNA assembly and translated proteome
echo "=== 2A. COMPLEASM: NUCLEOTIDE (GENOME) ==="
cat ${BASE}/analysis/03_assembly_qc/compleasm_nucleotide/summary.txt

echo "=== 2B. COMPLEASM: PROTEIN (ANNOTATION) ==="
cat ${BASE}/analysis/05_annotation_qc/compleasm_protein/summary.txt

# 3. AGAT Structural Gene Annotation Summary (05_annotation_qc)
# Prints total gene count, mRNA count, mean gene length (bp), and mean exons per transcript and tee saves a copy to rstol
echo "=== 3. AGAT STRUCTURAL ANNOTATION STATS ==="
head -n 45 ${BASE}/analysis/05_annotation_qc/rstol_PRFJ02.hic.p_ctg.agat_stats.txt
} | tee ${BASE}/final_metrics_summary.txt
```
## RESULTS
1. BBMap Assembly Contiguity Metrics (03_assembly_qc) for total genome length (bp), contig count, longest contig, N50, L50, and GC%
```
=== 1. BBMAP ASSEMBLY CONTIGUITY ===
(annotation) [alyrcoun@login2 rstol]$ cat ${BASE}/analysis/03_assembly_qc/rstol_PRFJ02.hic.p_ctg.stats.txt
A       C       G       T       N       IUPAC   Other   GC      GC_stdev
0.3128  0.1870  0.1876  0.3126  0.0000  0.0000  0.0000  0.3746  0.0941

Main genome scaffold total:             153
Main genome contig total:               153
Main genome scaffold sequence total:    54.988 Mb
Main genome contig sequence total:      54.988 Mb       0.000% gap
Main genome scaffold N/L50:             6/3.901 Mbp
Main genome contig N/L50:               6/3.901 Mbp
Main genome scaffold N/L90:             28/105.45 Kbp
Main genome contig N/L90:               28/105.45 Kbp
Max scaffold length:                    6.151 Mbp
Max contig length:                      6.151 Mbp
Number of scaffolds > 50 KB:            67
% main genome in scaffolds > 50 KB:     94.84%


Minimum         Number          Number          Total           Total           Scaffold
Scaffold        of              of              Scaffold        Contig          Contig  
Length          Scaffolds       Contigs         Length          Length          Coverage
--------        --------------  --------------  --------------  --------------  --------
    All                    153             153      54,987,648      54,987,648   100.00%
 10 Kbp                    153             153      54,987,648      54,987,648   100.00%
 25 Kbp                    139             139      54,681,582      54,681,582   100.00%
 50 Kbp                     67              67      52,151,021      52,151,021   100.00%
100 Kbp                     29              29      49,632,689      49,632,689   100.00%
250 Kbp                     13              13      47,505,496      47,505,496   100.00%
500 Kbp                     12              12      47,014,280      47,014,280   100.00%
  1 Mbp                     12              12      47,014,280      47,014,280   100.00%
2.5 Mbp                     11              11      45,787,061      45,787,061   100.00%
  5 Mbp                      3               3      16,323,092      16,323,092   100.00%
```

2. Nucleotide vs. Protein compleasm Completeness (03_assembly_qc vs. 05_annotation_qc) for Single-copy (S), Duplicated (D), Fragmented (F), Missing (M), and Total markers (N) against mucorales_odb10 for both the raw DNA assembly and translated proteome
```
=== 2A. COMPLEASM: NUCLEOTIDE (GENOME) ===
(annotation) [alyrcoun@login2 rstol]$ cat ${BASE}/analysis/03_assembly_qc/compleasm_nucleotide/summary.txt
## lineage: mucorales_odb12
S:94.18%, 2749
D:4.59%, 134
F:0.38%, 11
I:0.00%, 0
M:0.86%, 25
N:2919
(annotation) [alyrcoun@login2 rstol]$ echo "=== 2B. COMPLEASM: PROTEIN (ANNOTATION) ==="
=== 2B. COMPLEASM: PROTEIN (ANNOTATION) ===
(annotation) [alyrcoun@login2 rstol]$ cat ${BASE}/analysis/05_annotation_qc/compleasm_protein/summary.txt
## lineage: mucorales_odb12
S:78.79%, 2300
D:12.54%, 366
F:4.04%, 118
M:4.62%, 135
N:2919
```

3. AGAT Structural Gene Annotation Summary (05_annotation_qc) for total gene count, mRNA count, mean gene length (bp), and mean exons per transcript 
```
=== 3. AGAT STRUCTURAL ANNOTATION STATS ===
(annotation) [alyrcoun@login2 rstol]$ head -n 45 ${BASE}/analysis/05_annotation_qc/rstol_PRFJ02.hic.p_ctg.agat_stats.txt
BASE}/final_metrics_summary.txt--------------------------------------------------------------------------------

------------------------------------- mrna -------------------------------------
Number of gene                                              23936
Number of mrna                                              23936
Number of mrnas with utr both sides                         23891
Number of mrnas with at least one utr                       23936
Number of cds                                               23936
Number of exon                                              85211
Number of five_prime_utr                                    23936
Number of three_prime_utr                                   23891
Number of exon in cds                                       81602
Number of exon in five_prime_utr                            25718
Number of exon in three_prime_utr                           25548
Number of intron in cds                                     57666
Number of intron in exon                                    61275
Number of intron in five_prime_utr                          1782
Number of intron in three_prime_utr                         1657
Number gene overlapping                                     4694
Number of single exon gene                                  5812
Number of single exon mrna                                  5812
mean mrnas per gene                                         1.0
mean cdss per mrna                                          1.0
mean exons per mrna                                         3.6
mean five_prime_utrs per mrna                               1.0
mean three_prime_utrs per mrna                              1.0
mean exons per cds                                          3.4
mean exons per five_prime_utr                               1.1
mean exons per three_prime_utr                              1.1
mean introns in cdss per mrna                               2.4
mean introns in exons per mrna                              2.6
mean introns in five_prime_utrs per mrna                    0.1
mean introns in three_prime_utrs per mrna                   0.1
Total gene length (bp)                                      42215861
Total mrna length (bp)                                      42215861
Total cds length (bp)                                       28836117
Total exon length (bp)                                      37747192
Total five_prime_utr length (bp)                            2991335
Total three_prime_utr length (bp)                           5919740
Total intron length per cds (bp)                            4094758
Total intron length per exon (bp)                           4468669
Total intron length per five_prime_utr (bp)                 182118
Total intron length per three_prime_utr (bp)                171592
mean gene length (bp)                                       1764
mean mrna length (bp)                                       1764
```