Fragile sites are genomic regions prone to double-stranded breaks caused by co-locations of multiple single-stranded endonuclease cleavages. There are often proportionately fewer single molecules spanning fragile sites, subsequently leading to contig breakages at the consensus genome map level ([**Figure 1**]) (images/common_alignment_phenonmenon.jpg).  

Fragile sites can be predicted _in silico_ based on the number, and proximity, of neighbouring nicking motifs.  Four types of fragile sites have been define. Types I and II (Figure 1) are thought to be most prevalent, while Types III and IV are less likely (at least in human genomes).  
The script [`calcFragileSites.pl`] (https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/calcFragileSites.pl) can be called independently to deduce a list of fragile sites, in the BED format. BED files can be loaded into [IrysView] (www.bionanogenomics.com/products/irysview) and overlaid with consensus genome maps for more in-depth examination of the effects of fragile sites on genome map contiguity.    

[[images/likely_fsites.jpg]]  
**Figure 1.** Type I and Type II fragile Sites.   


[[images/lessLikely_fsites.jpg]]  
**Figure 2.** Type III and Type IV Fragile Sites.  

