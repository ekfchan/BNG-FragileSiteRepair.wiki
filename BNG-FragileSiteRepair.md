BNG-FragileSiteRepair wiki

## Background 
Oftentimes, a consensus genome map assembly will result in many contigs (genome maps), which upon inspection (e.g. using IrysView) suggest adjacent contigs have failed to merge due to the presence of fragile sites (co-location of several nicking sites). Bioinformatically, these disjoint contigs can be stitched together, creating a more contiguous assembly; though, arguably, the resulting assembly is no longer _de novo_. 

**BNG-FragileSiteRepair** provides a method for “repairing” these fragile sites. The underlying idea is to stitch together genome maps separated by fragile sites as predicted (_in silico_) from the reference genome. The argument here is that, contigs flanking fragile sites are more likely to have failed assembly-merging for this reason, rather than due to the presence of actual structural variations. In brief, the method first identifies all known fragile sites from the reference genome then seeks (proximally) flanking contigs at these sites and proceeds to joining contig pairs with sufficient support for repair (i.e. based on a set of user-specified parameters: `--wobble`, `--maxfill`, `--maxlab`).  

## Types of Fragile Sites
Genomic locus becomes "fragile" if it sustains multiple nicks from a restriction endonuclease, often resulting in double-stranded breakage. Thus, fragile sites can be predicted _in silico_ based on the number and proximity of neighbouring nicking motifs.  Four types of fragile sites have been define. Types I and II are thought to be most prevalent, while Types III and IV are less likely (at least in human genomes).  

[[image/likely_fsites.jpg]]  

[[image/lessLikely_fsites.jpg]]  


