

Currently, **BNG-FragileSiteRepair** outputs a CMAP (`EXP_REFINEFINAL1_fragileSiteRepaired.cmap`) that contains only genome maps alignable to the reference, i.e. from `exp_refineFinal1/alignred_final/`.  This is because fragile site prediction is dependent on the reference, and **BNG-FragileSiteRepair** works off the alignment to the reference (i.e. `exp_refineFinal1/alignred_final/EXP_REFINEFINAL1.xmap`).  For a more "complete"  assembly, one may want to combine the resulting fragile-site-repaired CMAP with any unmapped CMAP (not included in **BNG-FragileSiteRepair**). 

The steps to do this are:  
1. Obtain unmapped maps from the original cmap, `exp_refineFinal1/EXP_REFINEFINAL1.cmap`, via an alignment to `reference.cmap` using `RefAligner` with the `--unmapped` option.  
2. Merge the resulting `unmapped.cmap` with `EXP_REFINEFINAL1_fragileSiteRepaired.cmap` from a call to `fragileSiteRepair.pl`.  

The standalone script `mergeUnmapped.pl` does exactly this.  
```
Usage: mergeUnmapped.pl --ref <reference.cmap> --oricmap <original.cmap> --xmap <original.xmap> --errbin <original.errbin> --fsrcmap <fsiteRepaired.cmap> [--outdir <output_folder>]
```  
```  
Options:
    --ref <reference.cmap>
          Required. A genome map of the reference. Ideally, this should be identical to that  
          used in the Pipeline and generation of exp_refineFinal1/EXP_REFINEFINAL1.cmap and 
          exp_refineFinal1/alignref_final/EXP_REFINEFINAL1.xmap
   --oricmap <original.cmap> 
          Required. Consensus genome map from which Fragile Site Repair was performed. 
          This should be exp_refineFinal1/EXP_REFINEFINAL1.cmap  
   --xmap <original.xmap>
          Required. Alignments between <original.cmap> and <reference.cmap>. 
          This is needed to determine the correct hashing parameters. 
          This should be exp_refineFinal1/alignref_final/EXP_REFINEFINAL1.cmap  
   --errbin <original.errbin>
          Required. Noise parameters from Pipeline. 
          This is needed to determine the correct noise parameters. 
          This should be exp_refineFinal1/alignref_final/EXP_REFINEFINAL1.errbin
   --fsrcmap <fsiteRepaired.cmap> 
          Required. Output CMAP from fragileSiteRepair.pl 
          This is should be EXP_REFINEFINAL1_fragileSiteRepaired.cmap
   --outdir <output_folder>
          Optional. Output folder for the results. 
          If not supplied, a folder named fsiterepaired_final will be created in the 
          current working directory. 
```  

**Output Folder Contents**  
- `RefAligner` alignment outputs. 
    * Most of these files should be identical to the content of `output/contigs/exp_refineFinal1/alignref_final/` with prefix identical to `--oricmap <original.cmap>`. e.g.   
        + `EXP_REFINEFINAL1.xmap`
        + `EXP_REFINEFINAL1_q.cmap`
        + `EXP_REFINEFINAL1_r.cmap`
        + `EXP_REFINEFINAL1.indel`
        + `EXP_REFINEFINAL1.stdout`
    * A `<prefix>_unmapped.cmap` (e.g. `EXP_REFINEFINAL1_unmapped.cmap`) of all maps not aligned to the reference.   
- `FSITEREPAIRED_FINAL.cmap`: resulting `--fsrcmap <fsiteRepaired.cmap>` merged with `EXP_REFINEFINAL1_unmapped.cmap`.   
    * Also outputs `FSITEREPAIRED_FINAL.stdout`, the `RefAligner -merge` standard output  
- A `FSITEREPAIRED_FINAL.idmap` file may be produced if there are conflicting map IDs during the merge.   


   

