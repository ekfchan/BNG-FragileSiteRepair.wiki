
Theoretically, structural variations (SV) can be called on fragile site repaired consensus maps. This can either be calculated from `EXP_REFINEFINAL1_fragileSiteRepaired.cmap` (result of `fragileSiteRepair.pl`) or `FSITEREPAIRED_FINAL.cmap` (result from a further call to `mergeUnmapped.pl`).  The former contains only fragile-site-repaired maps alignable to the reference, while the latter includes maps that did not align to the reference.  

The standalone script `callSV.pl` is a wrapper for calling the Pipeline module `runSV.py`.  

``` 
Usage: callSV.pl --ref <reference.cmap> --cmap <input.cmap> --errbin <input.errbin> --optarg <optArguments.xml> --outdir <output_folder> [--prefix <contig_prefix>] [--mres <pixels_to_reduce_ref> [--force]
```
```
Options
    --ref <reference.cmap> 
          Required. Reference CMAP as used in the Pipeline or one that has been appropriately resolution-
          reduced, as used in the Detect SV module of the Pipeline. If --mres is supplied, de-resolution
          will be performed on <reference.cmap>, otherwise, <reference.cmap> is assumed to have been 
          appropriately de-resolutioned. 
    --cmap <input.cmap> 
          Required. Technically, any consensus genome map set can be used. For BNG-FragileSiteRepair,
          either EXP_REFINEFINAL1_fragileSiteRepaired.cmap (from fragileSiteRepair.pl) or 
          FSITEREPAIRED_FINAL.cmap (from mergeUnmapped.pl) is appropriate. 
    --errbin <input.errbin> 
          Required. This is the noise parameters to be used for calling SV. 
          This should be exp_refineFinal1/alignref_final/EXP_REFINEFINAL1.errbin or from an 
          alignment between <reference.cmap> and <input.cmap> using -BestRef 1
    --optarg <optArguments.xml> 
          Required. This should be the original optArguments.xml used in the Pipeline, appropriate
          for the dataset (genome size). 
    --outdir <output_folder> 
          Required. Directory where results are to be written. Two results folders will be created: 
          output_folder and output_folder_sv. 
          Use --force to overwrite if they already exist. 
    --prefix <contig_prefix> 
          Optional. Prefix for the <input.cmap> contigs, which will be extracted into 
          output_folder. Defaults to "FSITEREPAIRED_FINAL" 
    --mres <pixels_to_reduce_ref> 
          Optional. The number of pixels to reduce the resolution of <reference.cmap>. 
          If not supplied <reference.cmap> is assumed to have been appropriately de-resolutioned
          and will be used in SV calling. 
    --force
          Optional. Flag to overwrite output_folder and output_folder_sv. 
```


_Add more info on output please_

