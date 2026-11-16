## Assmebly Contiguityand Nucleotide Completeness

Use `BBMap` & `compleasm` to assemble contigs and check nucletotide completeness.

Make sure you are in `03_assembly_qc`
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/03_assembly_qc
```
Then write `nano` script:
```
nano 03_assembly_qc.qsh
#!/bin/bash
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

export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
source $(conda info --base)/etc/profile.d/conda.sh
conda activate assembly

BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/03_assembly_qc

echo "Job started on $(hostname) at $(date)"

ln -sf ${BASE}/analysis/02_hifiasm/rstol_PRFJ02.hic.p_ctg.fasta .
# Measure contiguity using BBMap stats.sh
stats.sh -Xmx8g in=rstol_PRFJ02.hic.p_ctg.fasta > rstol_PRFJ02.hic.p_ctg.stats.txt

# Use 'compleasm run' and point --library_path to the mb_downloads
# folder created during 05_annotation_qc so no internet access is needed on the compute node.
conda activate compleasm
compleasm run \
  -a rstol_PRFJ02.hic.p_ctg.fasta \
  -o compleasm_nucleotide \
  -l mucorales_odb10 \
  --library_path ${BASE}/analysis/05_annotation_qc/compleasm_protein/mb_downloads \
  -t 10

echo "Job finished at $(date)"
EOF
```
Save, exit, and submit:
```
# Open 03_assembly_qc directory
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/03_assembly_qc
# Submit 
sbatch 03_assembly_qc.qsh
# Check queue   
squeue -u alyrcoun
```