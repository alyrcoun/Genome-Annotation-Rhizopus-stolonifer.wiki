Move into `01_fastplong` directory:
```
 cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/01_fastplong
```

Open `nano` in `01_fastplong` directory and enter:
```
#!/bin/bash
# Slurm job settings: request 16 CPUs and 40 GB RAM on the 'short' partition,
# billing hours to ISAAC-UTK0505, emailing alyrcoun@utk.edu on BEGIN/END/FAIL,
# and writing logs (%x = job name, %j = job ID) to outfiles/.
#SBATCH --job-name=fastplong_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=40G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=alyrcoun@utk.edu
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err

# Match OpenMP thread count to the 16 Slurm CPUs requested.
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

# Initialize Conda inside the batch shell and activate your 'assembly' environment.
source $(conda info --base)/etc/profile.d/conda.sh
conda activate assembly

# Set shortcut path to project root and move into 01_fastplong/.
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/01_fastplong

echo "Job started on $(hostname) at $(date)"

# Run fastplong to trim leftover adapters from PacBio HiFi reads (SRR35738426.fastq.gz)
# and generate HTML/JSON quality reports (read length distribution, GC%, Q-scores).
# --disable_quality_filtering keeps all reads regardless of mean Q-score because
# HiFi reads are already circular-consensus error-corrected (>99% base accuracy).
fastplong \
  --in ${BASE}/raw_data/SRR35738426.fastq.gz \
  --out SRR35738426.trimmed.fastq \
  --disable_quality_filtering \
  --thread 16 \
  --json SRR35738426.fastplong-report.json \
  --html SRR35738426.fastplong-report.html

# Block-gzip the trimmed reads into .fastq.gz so hifiasm can stream them in Step 3.
bgzip SRR35738426.trimmed.fastq

echo "Job finished at $(date)"
```
Save, exit `nano` and submit:
```
sbatch 02_fastplong.qsh
```
Check queue:
```
squeue -u alyrcoun
```

Verify that SRR35738426.trimmed.fastq.gz finished generating and is non-empty inside `analysis/01_fastplong/` before moving to Step 3.
```
ls -lh /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/01_fastplong/SRR35738426.trimmed.fastq.gz
```