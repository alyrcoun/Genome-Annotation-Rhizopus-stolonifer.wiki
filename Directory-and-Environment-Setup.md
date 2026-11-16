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

