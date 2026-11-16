Background:
Before writing code, pull the raw sequencing files for target organism, *Rhizopus stolonifer* (isolate PRFJ02, isolated from passion fruit), from the NCBI Sequence Read Archive (SRA) using the project's unique identifiers. Execute via SLURM batch script to avoid crashing the system or hitting download limits when downloading multi-gigabyte files

* **NCBI BioProject:** `PRJNA1337812`
* **NCBI SRA Run IDs:**
  * **`SRR35738426`:** The PacBio HiFi long-read sequencing library.
  * **`SRR35738425`:** The Illumina NovaSeq paired-end Hi-C sequencing library (`_1.fastq.gz` and `_2.fastq.gz`).

```
# 1. Create a directory in `rstol` folder for `raw_data`
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol
mkdir raw_data

# 2. Write the following SLURM script to download raw sequencing data. Save and run.
nano 01_download.qsh
#!/bin/bash
# Slurm job settings: request 8 CPUs and 20 GB RAM on the fast 'short' queue,
# billing hours to ISAAC-UTK0505, emailing alyrcoun@utk.edu on start/end/fail,
# and writing logs (%x = job name, %j = job ID) to outfiles/.
#SBATCH --job-name=download_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=20G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=alyrcoun@utk.edu
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err

# Initialize Conda inside the batch script and activate the 'assembly' environment.
eval "$(conda shell.bash hook)"
conda activate assembly

# Make sure downloaded files land in the right directory
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data

# Download PacBio HiFi long reads (SRR35738426) from NCBI SRA using 8 CPU threads
fasterq-dump --split-files --threads 8 SRR35738426

# Download Illumina Hi-C paired-end reads (SRR35738425); `--split-files` separates forward and reverse mates into `_1.fastq` and `_2.fastq`
fasterq-dump --split-files --threads 8 SRR35738425

# Compress all extracted .fastq text files into .fastq.gz across 8 CPU cores (-p 8) to save storage
pigz -p 8 SRR35738426*.fastq SRR35738425*.fastq
EOF
```

Run these commands in terminal after saving 01_download.qsh:
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data

# Submit Slurm script 
sbatch 01_download.qsh

# Check queue
squeue -u alyrcoun
```

Wait until the job finishes (END email arrives)

Verify SRR35738426.fastq.gz, SRR35738425_1.fastq.gz, and SRR35738425_2.fastq.gz are inside `raw_data/`
```
ls -lh /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data/*.fastq.gz
```
```
Verification Results
(annotation) [alyrcoun@login2 raw_data]$ ls -lh
total 37G
-rw-r--r-- 1 alyrcoun isaac2846  901 Nov 15 14:19 01_download.qsh
-rw-r--r-- 1 alyrcoun isaac2846 9.5G Nov 15 14:33 SRR35738425_1.fastq
-rw-r--r-- 1 alyrcoun isaac2846 1.5G Nov 15 12:42 SRR35738425_1.fastq.gz
-rw-r--r-- 1 alyrcoun isaac2846 9.5G Nov 15 14:33 SRR35738425_2.fastq
-rw-r--r-- 1 alyrcoun isaac2846 1.5G Nov 15 12:42 SRR35738425_2.fastq.gz
-rw-r--r-- 1 alyrcoun isaac2846  13G Nov 15 14:27 SRR35738426.fastq
-rw-r--r-- 1 alyrcoun isaac2846 2.1G Nov 15 12:37 SRR35738426.fastq.gz
```