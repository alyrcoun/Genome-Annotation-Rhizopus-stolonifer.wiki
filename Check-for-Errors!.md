### Check Slurm logs (`outfiles/`) for any hidden errors

Run this check from project root (/lustre/isaac24/proj/UTK0505/alyrcoun/epp_622/test3/rstol):
```
# 1. Check log list by time to see all file sizes first. A 0-byte .err file means zero warnings were printed. 
ls -lht ${BASE}/outfiles/

# 2. Check the end of your Assembly QC and Annotation QC error logs
tail -n 30 ${BASE}/outfiles/asm_qc_rstol_*.err
tail -n 30 ${BASE}/outfiles/annot_qc_rstol_*.err
```

