Use `BBMap` & `compleasm` to assemble contigs and check nucletotide completeness.

Make sure you are in `03_assembly_qc`
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/03_assembly_qc
```
Then write `nano` script:
```
nano 04_asm_qc.qsh
#!/bin/bash
# Slurm job settings: request 10 CPUs and 30 GB RAM on the 'short' partition,
# with email notifications sent on BEGIN, END, and FAIL.
#SBATCH --job-name=asm_qc_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --cpus-per-task=10
#SBATCH --mem=30G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=alyrcoun@vols.utk.edu
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err

# Activate 'assembly' environment and move into 03_assembly_qc/.
eval "$(conda shell.bash hook)"
conda activate assembly
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/03_assembly_qc

# Create a symlink (shortcut) to your assembled FASTA without duplicating disk space.
ln -sf ${BASE}/analysis/02_hifiasm/rstol_PRFJ02.hic.p_ctg.fasta .

# Measure structural contiguity (total bp, contig count, max contig, N50, L50, GC%)
# using BBMap's stats.sh with an 8 GB Java memory cap (-Xmx8g).
stats.sh -Xmx8g in=rstol_PRFJ02.hic.p_ctg.fasta > rstol_PRFJ02.hic.p_ctg.stats.txt

# Switch to 'compleasm' and search the raw DNA contigs (genome mode) against the
# conserved Mucorales ortholog database (-l mucorales_odb10) to count Single-copy (S),
# Duplicated (D), Fragmented (F), and Missing (M) genes.
conda activate compleasm
compleasm genome \
  -a rstol_PRFJ02.hic.p_ctg.fasta \
  -o compleasm_nucleotide \
  -l mucorales_odb10 \
  -t 10
```
### SUBMIT STEP 4 HERE (CAN RUN AT THE SAME TIME AS STEP 5)

Run these commands after saving 04_asm_qc.qsh:
```
# Open 03_assembly_qc directory
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/03_assembly_qc
# Submit 
sbatch 04_asm_qc.qsh
# Check queue   
squeue -u alyrcoun
```