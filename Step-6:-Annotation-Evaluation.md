### Annotation QC
Now that we have the map (from `.gff3`), `gffread` will translate any highlighted DNA sections into protein sequences. Run `compleasm` to check the proteins again and then use `AGAT` to count up total number of genes.

Make your way to `05_annotation_qc` directory
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/05_annotation_qc
```
Open `nano` and write script:
```
nano 05_annotation_qc.qsh
#!/bin/bash
# Slurm job settings: request 10 CPUs and 20 GB RAM on the 'short' partition,
# billing hours to ISAAC-UTK0505, emailing alyrcoun@utk.edu on BEGIN/END/FAIL,
# and writing logs (%x = job name, %j = job ID) to outfiles/.
#SBATCH --job-name=annot_qc_rstol
#SBATCH --account=ISAAC-UTK0505
#SBATCH --nodes=1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=10
#SBATCH --mem=20G
#SBATCH --partition=short
#SBATCH --qos=short
#SBATCH --time=02:00:00
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=alyrcoun@utk.edu
#SBATCH -o /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.out
#SBATCH -e /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/outfiles/%x_%j.err

# Match OpenMP thread count to the 10 Slurm CPUs requested.
export OMP_NUM_THREADS=${SLURM_CPUS_PER_TASK}

# Initialize Conda inside the batch shell and activate your 'annotation' environment.
source $(conda info --base)/etc/profile.d/conda.sh
conda activate annotation

# Set shortcut path to project root and move into analysis/05_annotation_qc/.
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/05_annotation_qc

echo "Job started on $(hostname) at $(date)"

# Create symlinks to assembly FASTA and Helixer GFF3 annotation in analysis/04_helixer/
ln -sf ${BASE}/analysis/04_helixer/rstol_PRFJ02.hic.p_ctg.fasta .
ln -sf ${BASE}/analysis/04_helixer/rstol_PRFJ02.hic.p_ctg.gff3 .

# Use gffread to extract the coding sequences (CDS) from the genome FASTA (-g) using
# the GFF3 exon coordinates and translate them into amino acid sequences (-y) so we
# can evaluate predicted proteins in the next step.
gffread \
    rstol_PRFJ02.hic.p_ctg.gff3 \
    -g rstol_PRFJ02.hic.p_ctg.fasta \
    -y rstol_PRFJ02.hic.p_ctg.PROTEINS.fasta

# Switch to 'compleasm' and run in protein mode (-a) against the exact same
# mucorales_odb10 lineage used in 03_assembly_qc. Comparing nucleotide vs. protein
# compleasm scores shows how many conserved genes in your assembly were successfully
# predicted by Helixer.
conda activate compleasm
compleasm protein \
    -a rstol_PRFJ02.hic.p_ctg.PROTEINS.fasta \
    -o compleasm_protein \
    -l mucorales_odb10 \
    -t 10

# Switch to 'agat' and parse the GFF3 parent-child hierarchy (gene -> mRNA -> exon)
# to calculate total gene count, mean gene length (bp), and mean exons per gene.
conda activate agat
agat_sp_statistics.pl \
    --gff rstol_PRFJ02.hic.p_ctg.gff3 \
    -o rstol_PRFJ02.hic.p_ctg.agat_stats.txt

echo "Job finished at $(date)"
EOF
```
Save, exit, submit `05_annotation_qc.qsh`:
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/05_annotation_qc

# Submit to Slurm
sbatch 05_annotation_qc.qsh
# Check queue
squeue -u alyrcoun
```
```
Folder contents:
(annotation) [alyrcoun@login2 05_annotation_qc]$ ls -lh
total 11M
-rw-r--r-- 1 alyrcoun isaac2846 2.6K Nov 15 17:59 05_annotation_qc.qsh
drwxr-sr-x 2 alyrcoun isaac2846 4.0K Nov 15 18:03 agat_log_rstol_PRFJ02.hic.p_ctg
drwxr-sr-x 3 alyrcoun isaac2846 4.0K Nov 15 19:24 compleasm_protein
-rw-r--r-- 1 alyrcoun isaac2846  11M Nov 15 18:01 rstol_PRFJ02.hic.p_ctg.PROTEINS.fasta
-rw-r--r-- 1 alyrcoun isaac2846 6.6K Nov 15 18:03 rstol_PRFJ02.hic.p_ctg.agat_stats.txt
lrwxrwxrwx 1 alyrcoun isaac2846  106 Nov 15 18:01 rstol_PRFJ02.hic.p_ctg.fasta -> /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer/rstol_PRFJ02.hic.p_ctg.fasta
-rw-r--r-- 1 alyrcoun isaac2846 5.8K Nov 15 18:01 rstol_PRFJ02.hic.p_ctg.fasta.fai
lrwxrwxrwx 1 alyrcoun isaac2846  105 Nov 15 18:01 rstol_PRFJ02.hic.p_ctg.gff3 -> /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/04_helixer/rstol_PRFJ02.hic.p_ctg.gff3
-rw-r--r-- 1 alyrcoun isaac2846  885 Nov 15 19:38 run_compleasm_prot.qsh
```
