Fragile sites are genomic regions prone to double-stranded breaks caused by multiple single-stranded endonuclease cleavages (col-location of nicking motifs). There are often proportionately fewer single molecules spanning fragile sites, subsequently leading to contig breakages at the consensus genome map level [**Figure 1**](figure-1).  

_____
** Figure 1.** Predicted fragile sites coinciding with junctions of neighbouring genome maps not merged by the Irys Pipeline. Adjacent genome maps often appear to stop and start at the same label.  
[[images/example_fsites.pdf]] 
_____  


Fragile sites can be predicted _in silico_ based on the number, and proximity, of neighbouring nicking motifs.  Four types of fragile sites have been define. Types I and II (Figure 2) are thought to be most prevalent, while Types III and IV (Figure 3) are less likely (in human genomes).  
The script [`calcFragileSites.pl`] (https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/calcFragileSites.pl) can be called independently to deduce a list of fragile sites, in BED format. These BED files can be loaded into [IrysView](https://www.bionanogenomics.com/products/irysview "BioNano IrysView") and overlaid with consensus genome maps for more in-depth examination of the effects of fragile sites on genome map contiguity.    

_____
**Figure 2.** Type I and Type II fragile Sites.   
[[images/likely_fsites.pdf]]  
_____

_____
**Figure 3.** Type III and Type IV Fragile Sites.  
[[images/lessLikely_fsites.pdf]]  
_____

