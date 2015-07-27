In order to retain as much information as possible, a call to [`fragileSiteRepair.pl`](https://github.com/ekfchan/BNG-FragileSiteRepair/blob/master/fragileSiteRepair.pl) produces many output files, in addition to many more intermediary files that are removed after the call.  The aim of this wiki page is to provide a detailed description of the `output_folder` directory specified with `--output <output_folder>`.  

For instance, the following call: 
```bash
/path/to/fragileSiteRepair.pl --fasta /path/to/hg19_chromosome.fa --xmap ~/data/DATASET/output/contigs/exp_refineFinal1/alignref_final/EXP_REFINEFINAL1.xmap --qcmap ~/data/DATASET/output/contigs/exp_refineFinal1/alignref_final/EXP_REFINEFINAL1_q.cmap --rcmap ~/data/DATASET/output/contigs/exp_refineFinal1/alignref_final/EXP_REFINEFINAL1_r.cmap --errbin ~/data/DATASET/output/contigs/exp_refineFinal1/alignref_final/EXP_REFINEFINAL1.errbin --output /path/to/output_folder > fsite_call.log
```
... will produce the following files:  
```bash
fsite_call.log
output_folder/  
  |---> reference_GCTCTTC.fsites.bed  
  |---> EXP_REFINEFINAL1_fragileSiteRepaired.cmap  
  |---> EXP_REFINEFINAL1_fragileSiteRepaired_stitchPositions.bed  
  |---> contigs/  
          |---> mergeList.txt  
          |---> EXP_REFINEFINAL1_contigN_fragileSiteRepaired_log.txt
          |---> EXP_REFINEFINAL1_contigN_fragileSiteRepaired_q.cmap
          |---> EXP_REFINEFINAL1_contigN_fragileSiteRepaired_r.cmap
          |---> EXP_REFINEFINAL1_contigN_fragileSiteRepaired.stdout
          |---> EXP_REFINEFINAL1_contigN_fragileSiteRepaired_stitchPositions.bed
          |---> EXP_REFINEFINAL1_contigN_fragileSiteRepaired.xmap
          |---> EXP_REFINEFINAL1_contigN_q.cmap
          |---> EXP_REFINEFINAL1_contigN_r.cmap
          |---> EXP_REFINEFINAL1_contigN.xmap
          |--->  ...
```

-----  

**fsite_call.log**  

The above call can be called without piping to a log file, in which case, the log will be printed to `stdout`.  
Obviously, this log file contains the log of the call, and include information such as the time of the analysis, the input parameters and files, the number of fragile sites found and contigs merged for each reference contig, as well as the summary statistics on the original and fragile-site-repaired cmaps.   

-----

**reference_GCTCTTC.fsites.bed**  

This is a BED file of predicted fragile sites present in the reference genome. This file is only created when `--fasta <reference.fasta>` is supplied and `--bed` is not.  The types of fragile sites are also indicated; see [Types of Fragile Sites](Types-of-Fragile-Sites).  
```bash
$ head reference_GCTCTTC.fsites.bed
#Nickase: GCTCTTC
#CMapId	Start	End	Type
1	135440	135815	TypeI
1	135815	135998	TypeII
1	327355	327538	TypeII
1	327538	327913	TypeI
1	433949	434003	TypeIV
1	661806	662181	TypeI
1	662181	662364	TypeII
1	785723	785946	TypeIV
```

-----

**EXP_REFINEFINAL1_fragileSiteRepaired.cmap**  

The final fragile-site-repaired conensus genome map.  
Note that it does not contain cmaps not aligned to the reference genome.  

```bash
$ head -n15 EXP_REFINEFINAL1_fragileSiteRepaired.cmap
# hostname=phihost.local.net
# $ cd /path/to/output_folder; /home/user/tools/RefAligner -if /path/to/contigs/mergeList.txt -merge -o EXP_REFINEFINAL1_fragileSiteRepaired -minsites 0
# CompileDir= /home/users2/vdergachev/tools/tools.3625.3827/3625 SVNversion=3827 $Header: http://svn.bnm.local:81/svn/Informatics/RefAligner/branches/3625/RefAligner.cpp 3617 2015-03-06 23:19:53Z tanantharaman $
# FLAGS: USE_SSE=1 USE_AVX=1 USE_MIC=0 USE_PFLOAT=1 USE_RFLOAT=1 DEBUG=1 VERB=1
# CMAP File Version:	0.1
# Label Channels:	1
# Nickase Recognition Site 1:	unknown
# Number of Consensus Maps:	699
#h CMapId	ContigLength	NumSites	SiteID	LabelChannel	Position	StdDev	Coverage	Occurrence
#f int	float	int	int	int	float	float	float	float
64	12680866.0	1386	1	1	20.0	67.4	70.0	70.0
64	12680866.0	1386	2	1	3169.1	64.8	81.0	70.0
64	12680866.0	1386	3	1	5513.9	85.1	87.0	80.0
64	12680866.0	1386	4	1	15149.2	65.4	91.0	86.0
64	12680866.0	1386	5	1	17669.6	113.2	94.0	82.0
```

-----

**EXP_REFINEFINAL1_fragileSiteRepaired_stitchPositions.bed**

A BED file of the stitched positions.  This file can be loaded into IrysView to be overlaid with the original or fragile-site-repaired consensus maps to evaluate stitched contigs.  

```bash
$ head EXP_REFINEFINAL1_fragileSiteRepaired_stitchPositions.bed
#CMapId	Start	End
1	1132749	1132751
1	2184094	2184096
1	5973194	5973196
1	8016546	8016548
1	12992897	12992899
1	15150731	15150733
1	17585444	17585446
1	18930417	18930419
1	25391935	25391937
```

-----

**contigs/mergeList.txt**  
The list of fragile-site-repaired cmaps corresponding to all reference contigs.  This list is used to perform Step 4 of the pipeline, i.e. in generating `EXP_REFINEFINAL1_fragileSiteRepaired.cmap`.  

-----

**contigs/EXP_REFINEFINAL_N_contigN.xmap**  
**contigs/EXP_REFINEFINAL_N_contigN_q.cmap**  
**contigs/EXP_REFINEFINAL_N_contigN_r.cmap**  

These are subsets of the input `--xmap`, `--qcmap`, and `--rcmap`, where **N** correspond to the reference contig number.  

-----

**contigs/EXP_REFINEFINAL1_contigN_fragileSiteRepaired_stitchPositions.bed**

BED file of stitched positions corresponding to reference contig **N**.  Merging of all `contigs/EXP_REFINEFINAL1_contigN_fragileSiteRepaired_stitchPositions.bed` creates `EXP_REFINEFINAL1_fragileSiteRepaired_stitchPositions.bed`.  

-----

**contigs/EXP_REFINEFINAL1_contigN_fragileSiteRepaired_log.txt**

These are log files from calls to `gapFill.pl` for the corresponding reference contig **N**. 

-----

**contigs/EXP_REFINEFINAL1_contigN_fragileSiteRepaired.xmap**  
**contigs/EXP_REFINEFINAL1_contigN_fragileSiteRepaired_q.cmap**  
**contigs/EXP_REFINEFINAL1_contigN_fragileSiteRepaired_r.cmap**  
**contigs/EXP_REFINEFINAL1_contigN_fragileSiteRepaired.stdout**

These are alignment (`xmap`, `_q.cmap`, `_r.cmap`) and stdout (`stdout`) files from a call to `RefAligner` on the resulting fragile-site-repaired genome maps, for reference contig **N**.   

-----


If you are wondering what you can do with these, check out:  
[**Adding Unaligned CMAPs to Fragile Site Repaired Consensus Genome Maps**](Adding-Unaligned-Maps) and  
[**Calling Structural Variations**](CCalling-SV).  




