When `05_annotation_qc.qsh is complete, the entire assembly and annotation pipeline is finished. Summary metrics across `03_assembly_qc` and 05_annotation_qc` are ready to extract!

Run these commands directly on the login node `login2` to pull the assembly contig stats, nucleotide vs. protein completeness scores, and structural gene metrics from directories.
```
# Open project directory
cd BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"

# Or set shortcut path to it
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"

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