Background:
Public sequencing datasets on NCBI's Sequence Read Archive (SRA) are stored in a compressed .sra archive format. This step downloads the Rhizopus stolonifer strain PRFJ02 (PRJNA1337812) PacBio HiFi long reads (SRR35738426) and Illumina Hi-C paired-end reads (SRR35738425), unpacks them into standard FASTQ text files (which hold both the nucleotide sequence and per-base Phred quality scores), and compresses them with parallel gzip so they consume ~75% less disk space on /lustre.

Write the following slurm script in raw_data directory and name it 01_download.qsh in nano
### Save as: /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data/01_download.qsh
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data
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
```

# Move into raw_data/ so downloaded files land in the right directory.
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data
```
# Download PacBio HiFi long reads (SRR35738426) from NCBI SRA using 8 CPU threads.
````
fasterq-dump --split-files --threads 8 SRR35738426
```
# Download Illumina Hi-C paired-end reads (SRR35738425); --split-files separates forward and reverse mates into _1.fastq and _2.fastq.
```
fasterq-dump --split-files --threads 8 SRR35738425
``` 
# Compress all extracted .fastq text files into .fastq.gz across 8 CPU cores (-p 8)
# to save ~75% of your /lustre storage quota.
```
pigz -p 8 SRR35738426*.fastq SRR35738425*.fastq
```

Submit: sbatch 01_download.qsh before moving to Step 2

# Run these commands in terminal after saving 01_download.qsh:
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data
sbatch 01_download.qsh
squeue -u alyrcoun
```
# Wait until the job finishes (END email arrives)

# Verify SRR35738426.fastq.gz, SRR35738425_1.fastq.gz, and SRR35738425_2.fastq.gz are inside raw_data/
```
ls -lh /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data/*.fastq.gz
```