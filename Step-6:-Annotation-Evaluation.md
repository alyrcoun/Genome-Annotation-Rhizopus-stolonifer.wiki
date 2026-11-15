Make your way to `05_annotation_qc` directory
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/05_annotation_qc
```
Open `nano` and write script:
```
nano 06_annot_qc.qsh
#!/bin/bash
# Slurm job settings: request 10 CPUs and 20 GB RAM on the 'short' partition,
# with email notifications sent on BEGIN, END, and FAIL.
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

# Activate 'annotation' environment and move into 05_annotation_qc/.
eval "$(conda shell.bash hook)"
conda activate annotation
BASE="/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol"
cd ${BASE}/analysis/05_annotation_qc

# Symlink the assembly FASTA and Helixer GFF3 annotation into the QC folder.
ln -sf ${BASE}/analysis/04_helixer/rstol_PRFJ02.hic.p_ctg.fasta .
ln -sf ${BASE}/analysis/04_helixer/rstol_PRFJ02.hic.p_ctg.gff3 .

# Extract coding sequences (CDS) from the genome FASTA (-g) using the GFF3 coordinates
# and translate them into amino acid sequences (-y) so we can evaluate predicted proteins.
gffread \
    rstol_PRFJ02.hic.p_ctg.gff3 \
    -g rstol_PRFJ02.hic.p_ctg.fasta \
    -y rstol_PRFJ02.hic.p_ctg.PROTEINS.fasta

# Switch to 'compleasm' and evaluate proteome completeness against the exact same
# mucorales_odb10 lineage used in Step 4 to compare assembly vs. annotation completeness.
conda activate compleasm
compleasm protein \
    -a rstol_PRFJ02.hic.p_ctg.PROTEINS.fasta \
    -o compleasm_protein \
    -l mucorales_odb10 \
    -t 10

# Switch to 'agat' and parse the GFF3 feature hierarchy (gene -> mRNA -> exon)
# to compute total gene count, mean gene length, and mean exons per gene.
conda activate agat
agat_sp_statistics.pl \
    --gff rstol_PRFJ02.hic.p_ctg.gff3 \
    -o rstol_PRFJ02.hic.p_ctg.agat_stats.txt
```
SUBMIT & WAIT HERE BEFORE MOVING TO STEP 7
Run these commands in your terminal after saving 06_annot_qc.qsh:
```
cd /lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol/analysis/05_annotation_qc

# Run script
sbatch 06_annot_qc.qsh
# Check queue
squeue -u alyrcoun
```
Wait until both Step 4 and Step 6 finish (END emails arrive) before running Step 7.

