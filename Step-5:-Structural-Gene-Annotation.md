## Annotation with Helixer
Now that we have the full DNA text, `helixer` will scan the DNA and mark the genes. It outputs a map file called `.gff3`

Navigate to `04_helixer` directory:
 ```
cd lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer
```
* **Container & Lineage:** `helixer-docker_helixer_v0.3.2_cuda_11.8.0-cudnn8.sif` (`--lineage fungi`)

I downloaded the pretrained `fungi` neural network weights on ISAAC `login2` into `/nfs/home/alyrcoun/.local/share/Helixer/models/fungi` before submitting the job:
```bash
source $(conda info --base)/etc/profile.d/conda.sh
conda activate annotation

cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer

apptainer exec \
  -B $PWD \
  helixer-docker_helixer_v0.3.2_cuda_11.8.0-cudnn8.sif \
  fetch_helixer_models.py --lineage fungi
```

Slurm Script: Avoided `campus-gpu` queue wait times because only ~55Mb fungal assembly. 
Open `nano` in `04_helixer` directory and write script:
```
nano 04_helixer.qsh
#!/bin/bash
#SBATCH --job-name=helixer_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=50G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=alyrcoun@utk.edu
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err

# Match OpenMP thread count to the 10 Slurm CPUs requested.
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}
export CUDA_VISIBLE_DEVICES=""

# Initialize Conda inside the batch shell and activate 'annotation' environment.
source $(conda info --base)/etc/profile.d/conda.sh
conda activate annotation

# Set shortcut path to rstol and move into analysis/04_helixer/.
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/04_helixer

echo "Job started on $(hostname) at $(date)"

# Copy the assembly FASTA as a real file (not a symlink) so Apptainer can read it
cp ${BASE}/analysis/02_hifiasm/rstol_PRFJ02.hic.p_ctg.fasta .

# Run Helixer inside Apptainer container (-B $PWD mounts current folder) using pretrained fungal weights (--lineage fungi) to predict gene structures (.gff3).
apptainer exec \
    -B $PWD \
    helixer-docker_helixer_v0.3.2_cuda_11.8.0-cudnn8.sif \
    Helixer.py \
        --lineage fungi \
        --fasta-path $PWD/rstol_PRFJ02.hic.p_ctg.fasta \
        --species Rhizopus_stolonifer \
        --gff-output-path $PWD/rstol_PRFJ02.hic.p_ctg.gff3

echo "Job finished at $(date)"
EOF
```
Save, exit, then submit `04_helixer.qsh`
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer
# Run script
sbatch 04_helixer.qsh
# Check queue
squeue -u alyrcoun
```
Wait until the job finishes (END email arrives)

Verify `rstol_PRFJ02.hic.p_ctg.gff3` exists inside `analysis/04_helixer/`
```
Verification results:
(annotation) [alyrcoun@login2 04_helixer]$ ls -lh
total 3.4G
-rw-r--r-- 1 alyrcoun isaac2846 1.7K Nov 15 17:18 04_helixer.qsh
-rwxr-xr-x 1 alyrcoun isaac2846 3.3G Nov 15 12:22 helixer-docker_helixer_v0.3.2_cuda_11.8.0-cudnn8.sif
-rw-r--r-- 1 alyrcoun isaac2846  53M Nov 15 17:39 rstol_PRFJ02.hic.p_ctg.fasta
-rw-r--r-- 1 alyrcoun isaac2846  36M Nov 15 17:52 rstol_PRFJ02.hic.p_ctg.gff3
```