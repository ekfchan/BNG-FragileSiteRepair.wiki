
[Fragile sites] (Types-of-Fragile-Sites) can prevent adjacent contigs from merging, reducing the contiguity of consensus genome maps and lowering overall map N50. As fragile sites can be predicted _in silico_ from the reference genome, disjoint contigs co-locating with fragile sites can be bioinformatically stitched together, creating a more contiguous assembly; though, arguably, the resulting consensus maps are no longer _de novo_. 

**BNG-FragileSiteRepair** provides a method fro stitching together genome maps separated by fragile sites. The argument here is that, contigs flanking fragile sites are more likely to have failed assembly-merging for this reason, than from the presence of actual structural variations. In brief, **BNG-FragileSiteRepair** has the following steps (invoked with the wrapper script [`fragileSiteRepair.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/fragileSiteRepair.pl)):

1. Optional step to identify all known fragile sites from the reference genome: [`calcFragileSites.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/calcFragileSites.pl)
    * This requires the provision of a reference genome in FASTA format, via the `--fasta` option   
    * It outputs a list of predicted fragile sites in BED format   
    * If fragile sites are already known (e.g. previously predicted from a call to [`calcFragileSites.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/calcFragileSites.pl)), this step can be skipped by providing the BED file with the `--bed` option in [`fragileSiteRepair.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/fragileSiteRepair.pl)  

2. For computation speed, the data (xmap) is first split into individual reference contigs: [`split_xmap_standalone.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/split_xmap_standalone.pl)  

3. Seek (proximally) flanking genome maps (contigs) at predicted fragile sites, joining map pairs with sufficient support for repair, based on a set of user-specified parameters: `--wobble`, `--maxfill`, `--maxlab`  
    * [`gapFill.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/gapFill.pl) is the key script in this step.   
    * It relies on [`extractContigs.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/extractContigs.pl) for pulling out pairs of adjacent contigs overlapping fragile sites, and [`mergeContigs.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/mergeContigs.pl) for merging them.   
    * Key options are: 
        - `--wobble`: The number of bases around defined fragile sites to be considered for merging.  
        - `--maxfill`: The maximum bases to fill in between adjacent genome maps.   
        - `--maxlab`: The maximum number of labels allowed between adjacent genome maps.  

4. Merge individual fragile-site-repaired anchor maps and output BED files of stitched sites.  

5. Calculate summary cmap statistics on original and fragile-site-repaired consensus genome maps. 

~~ Many files are created from a call to [`fragileSiteRepair.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/fragileSiteRepair.pl). The content of the `--output <output folder>` is explained [here](Output-Structure). 

### ** TO DO **
* An additional step to merge the resulting fragile-site-repaired consensus cmap with the list of unaligned cmaps from the original consensus map will be included.  
* Additional workflow to call SV on the final fragile-site-repaird cmap will be included.   

