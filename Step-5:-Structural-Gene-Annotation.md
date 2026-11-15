Open `04_helixer` directory
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer
```
Open `nano` and write script:
```
nano 04_helixer.qsh
#!/bin/bash
# Slurm job settings: request 1 NVIDIA V100S GPU on 'campus-gpu' for fast neural-net inference.
# (Tip: if campus-gpu has a long queue, switch --partition=short, --qos=short, and delete
# the --gpus-per-node=v100s:1 line—a ~55 Mb genome runs on 10 CPUs in ~15-20 min.)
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

# Match OpenMP thread count to the 10 Slurm CPUs requested.
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

# Initialize Conda inside the batch shell and activate your 'annotation' environment.
source $(conda info --base)/etc/profile.d/conda.sh
conda activate annotation

# Set shortcut path to project root and move into analysis/04_helixer/.
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/04_helixer

echo "Job started on $(hostname) at $(date)"

# Copy the assembly FASTA as a real file (not a symlink) so Apptainer can read it
# inside the container without bind-mount path errors.
cp ${BASE}/analysis/02_hifiasm/rstol_PRFJ02.hic.p_ctg.fasta .

# Run Helixer inside your Apptainer container (-B $PWD mounts current folder) using
# pretrained fungal weights (--lineage fungi) to predict gene structures (.gff3).
apptainer exec \
    -B $PWD \
    helixer-docker_helixer_v0.3.2_cuda_11.8.0-cudnn8.sif \
    Helixer.py \
        --lineage fungi \
        --fasta-path $PWD/rstol_PRFJ02.hic.p_ctg.fasta \
        --species Rhizopus_stolonifer \
        --gff-output-path $PWD/rstol_PRFJ02.hic.p_ctg.gff3

echo "Job finished at $(date)"
```
SUBMIT & WAIT HERE BEFORE MOVING TO STEP 6
Run these commands in your terminal after saving `05_helixer.qsh`
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer

# Run script
sbatch 04_helixer.qsh
# Check queue
squeue -u alyrcoun
```
Wait until the job finishes (END email arrives)
Verify `rstol_PRFJ02.hic.p_ctg.gff3` exists inside `analysis/04_helixer/`

