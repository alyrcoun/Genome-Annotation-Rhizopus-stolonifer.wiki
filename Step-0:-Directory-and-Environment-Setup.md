Directory layout and setup:
```bash
# 1. Log in to Isaac workspace
ssh alyrcoun@login.isaac.utk.edu
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622
# 2. Make directory for test 3, species, and create subdirectories for each step of the pipeline:
mkdir -p test3 
cd test3
mkdir -p rstol
cd rstol
mkdir -p analysis/{raw_data,analysis/{01_fastplong,02_hifiasm,03_assembly_qc,04_pairtools,05_yahs,06_helixer,07_annotation_qc},outfiles}
```
Make sure you have the following conda environments downloaded
```
conda create -n assembly -y sra-tools pigz fastplong hifiasm bbmap
conda create -n compleasm -y compleasm=0.2.8
conda create -n annotation -y apptainer gffread
conda create -n agat -y agat
```

Pull the Helixer AI tool into a container
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer
eval "$(conda shell.bash hook)"
conda activate annotation
apptainer pull docker://quay.io/biocontainers/helixer-docker:helixer_v0.3.2_cuda_11.8.0-cudnn8
```
