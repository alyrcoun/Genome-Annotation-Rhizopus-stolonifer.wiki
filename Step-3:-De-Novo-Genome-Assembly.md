### Assembly with `hifiasm`: uses the long HiFi reads to build the genome and the Hi-C reads to organize those pieces into full chromosomes.

Navigate to `02_hifiasm/` and open `nano` to write slurm script for `hifiasm` and `awk`
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/02_hifiasm
nano 03_hifiasm.qsh
#!/bin/bash
# Slurm job settings: request 16 CPUs and 60 GB RAM on the 'short' partition (3 hr max),
# billing hours to ISAAC-UTK0505, emailing alyrcoun@utk.edu on BEGIN/END/FAIL,
# and writing logs (%x = job name, %j = job ID) to outfiles/.
#SBATCH --job-name=hifiasm_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=60G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=03:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=alyrcoun@utk.edu
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err

# Match OpenMP thread count to the 16 Slurm CPUs requested.
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

# Initialize Conda inside the batch shell and activate your 'assembly' environment.
source $(conda info --base)/etc/profile.d/conda.sh
conda activate assembly

# Set shortcut path to project root and move into analysis/02_hifiasm/.
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/02_hifiasm

echo "Job started on $(hostname) at $(date)"

# Assemble the genome de novo by overlapping your trimmed PacBio HiFi reads from
# analysis/01_fastplong/ and integrating paired-end Illumina Hi-C reads (--h1/--h2) from raw_data/ 
#   -o rstol_PRFJ02 : Prefix for all output graph files (rstol_PRFJ02.hic.p_ctg.gfa).
#   -t 16           : Runs assembly across 16 CPU threads.
#   -l0             : Disables diploid haplotig purging (level 0) because R. stolonifer
#                     is HAPLOID (0.18% heterozygosity) and purging deletes real genes.
hifiasm -o rstol_PRFJ02 -t 16 -l0 \
  --h1 ${BASE}/raw_data/SRR35738425_1.fastq.gz \
  --h2 ${BASE}/raw_data/SRR35738425_2.fastq.gz \
  ${BASE}/analysis/01_fastplong/SRR35738426.trimmed.fastq.gz

# Convert hifiasm's primary contig graph output (.gfa) into standard FASTA format
# finds every line starting with 'S' (Segment), prints '>' + contig ID ($2),
# and prints the DNA sequence ($3) on the next line.
awk '/^S/{print ">"$2;print $3}' rstol_PRFJ02.hic.p_ctg.gfa > rstol_PRFJ02.hic.p_ctg.fasta

echo "Job finished at $(date)"
EOF
```
Save and exit nano.
Submit:
```
sbatch 02_hifiasm.qsh
```
Check queue
```
squeue -u alyrcoun
```

Once your `END` email arrives, confirm `rstol_PRFJ02.hic.p_ctg.fasta` is non-empty inside before moving to next step.
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/02_hifiasm/ 
```
