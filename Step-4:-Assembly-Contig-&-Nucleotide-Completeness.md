Use `BBMap` & `compleasm` to assemble contigs and check nucletotide completeness.

Make sure you are in `03_assembly_qc`
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/03_assembly_qc
```
Then write `nano` script:
```
nano 03_assembly_qc.qsh
#!/bin/bash
# Slurm job settings: request 10 CPUs and 30 GB RAM on the 'short' partition,
# billing hours to ISAAC-UTK0505, emailing alyrcoun@utk.edu on BEGIN/END/FAIL,
# and writing logs (%x = job name, %j = job ID) to outfiles/.
#SBATCH --job-name=asm_qc_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=10
#SBATCH --mem=30G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=alyrcoun@utk.edu
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err

# Match OpenMP thread count to the 10 Slurm CPUs requested.
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

# Initialize Conda inside the batch shell and activate your 'assembly' environment.
source $(conda info --base)/etc/profile.d/conda.sh
conda activate assembly

# Set shortcut path to project root and move into analysis/03_assembly_qc/.
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/03_assembly_qc

echo "Job started on $(hostname) at $(date)"

# Create a symlink (shortcut) to your assembled FASTA in 02_hifiasm/ without duplicating it.
ln -sf ${BASE}/analysis/02_hifiasm/rstol_PRFJ02.hic.p_ctg.fasta .

# Measure structural contiguity using BBMap's stats.sh (-Xmx8g caps Java RAM at 8 GB).
# Outputs total genome size (bp), contig count, max contig length, N50, L50, and GC%.
stats.sh -Xmx8g in=rstol_PRFJ02.hic.p_ctg.fasta > rstol_PRFJ02.hic.p_ctg.stats.txt

# Switch to 'compleasm' and evaluate nucleotide completeness by aligning conserved
# Mucorales orthologs (-l mucorales_odb10) directly to your DNA contigs (-a).
conda activate compleasm
compleasm genome \
  -a rstol_PRFJ02.hic.p_ctg.fasta \
  -o compleasm_nucleotide \
  -l mucorales_odb10 \
  -t 10

echo "Job finished at $(date)"
```
SUBMIT STEP 4 HERE (CAN RUN AT THE SAME TIME AS STEP 5)

Run these commands after saving 04_asm_qc.qsh:
```
# Open 03_assembly_qc directory
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/03_assembly_qc
# Submit 
sbatch 03_assembly_qc.qsh
# Check queue   
squeue -u alyrcoun
```