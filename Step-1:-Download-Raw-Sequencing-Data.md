## Background: 
### Public sequencing datasets on NCBI's Sequence Read Archive (SRA) are stored in a compressed .sra archive format. This step downloads the Rhizopus stolonifer strain PRFJ02 (PRJNA1337812) PacBio HiFi long reads (SRR35738426) and Illumina Hi-C paired-end reads (SRR35738425), unpacks them into standard FASTQ text files (which hold both the nucleotide sequence and per-base Phred quality scores), and compresses them with parallel gzip so they consume ~75% less disk space on /lustre.
```
Write the following slurm script in raw_data directory and name it 01_download.qsh in nano

cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data
nano 01_download.qsh
#!/bin/bash
#SBATCH --job-name=download_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=20G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err
```
```
eval "$(conda shell.bash hook)"
conda activate assembly

cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/raw_data

fasterq-dump --split-files --threads 8 SRR35738426
fasterq-dump --split-files --threads 8 SRR35738425
pigz -p 8 SRR35738426*.fastq SRR35738425*.fastq
```