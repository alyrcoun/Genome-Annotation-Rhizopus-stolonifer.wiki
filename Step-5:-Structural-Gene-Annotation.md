Open `04_helixer` directory
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer
```
Open `nano` and write script:
```
nano 05_helixer.qsh
#!/bin/bash
# Slurm job settings: request 1 NVIDIA V100S GPU on 'campus-gpu' for fast neural-net inference,
# with email notifications sent on BEGIN, END, and FAIL.
# (Tip: if campus-gpu queue is long, switch --partition=short, --qos=short, and delete --gpus-per-node)
#SBATCH --job-name=helixer_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=10
#SBATCH --mem=50G
#SBATCH --gpus-per-node=v100s:1
#SBATCH --partition=campus-gpu
#SBATCH --qos=campus-gpu
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=alyrcoun@utk.edu
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err

# Activate 'annotation' environment and move into 04_helixer/.
eval "$(conda shell.bash hook)"
conda activate annotation
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/04_helixer

# Copy the assembly FASTA as a real file (not a symlink) so Apptainer can read it
# inside the container without bind-path permission errors.
cp ${BASE}/analysis/02_hifiasm/rstol_PRFJ02.hic.p_ctg.fasta .

# Run Helixer inside the Apptainer container (-B $PWD mounts current folder into container)
# using pretrained fungal weights (--lineage fungi) to predict gene/exon/CDS coordinates (.gff3).
apptainer exec \
    -B $PWD \
    helixer_v0.3.2_cuda_11.8.0-cudnn8.sif \
    Helixer.py \
        --lineage fungi \
        --fasta-path $PWD/rstol_PRFJ02.hic.p_ctg.fasta \
        --species Rhizopus_stolonifer \
        --gff-output-path $PWD/rstol_PRFJ02.hic.p_ctg.gff3
```
SUBMIT & WAIT HERE BEFORE MOVING TO STEP 6
Run these commands in your terminal after saving `05_helixer.qsh`
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer

# Run script
sbatch 05_helixer.qsh
# Check queue
squeue -u alyrcoun
```
Wait until the job finishes (END email arrives)
Verify `rstol_PRFJ02.hic.p_ctg.gff3` exists inside `analysis/04_helixer/`

