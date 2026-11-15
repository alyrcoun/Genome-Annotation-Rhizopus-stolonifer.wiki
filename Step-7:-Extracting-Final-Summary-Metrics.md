Run directly on the login node after Steps 4 & 6 complete
```
# Set shortcut path to your project directory.
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"

# 1. Print BBMap contiguity stats (Total size, Contig count, Max contig, N50, L50, GC%).
cat ${BASE}/analysis/03_assembly_qc/rstol_PRFJ02.hic.p_ctg.stats.txt

# 2. Print Nucleotide vs. Protein compleasm summaries side-by-side (S, D, F, M, N).
cat ${BASE}/analysis/03_assembly_qc/compleasm_nucleotide/summary.txt
cat ${BASE}/analysis/05_annotation_qc/compleasm_protein/summary.txt

# 3. Filter the AGAT report (-E = extended regex) to print total gene count,
#    mean gene length (bp), and mean exons per gene (mRNA).
grep -E "Number of gene|mean gene length|mean exons per mRNA" ${BASE}/analysis/05_annotation_qc/rstol_PRFJ02.hic.p_ctg.agat_stats.txt
```