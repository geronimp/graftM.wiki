![](https://github.com/Ecogenomics/logos/blob/master/M_logos/pngs/graftm_logo.png)
_Joel A. Boyd, Ben J. Woodcroft_
## What is GraftM?
GraftM is a tool for rapid, phylogenetically informed gene-centric analysis of sequence data. The main use of GraftM is as a meta-omic analysis pipeline that can rapidly generate community profiles by searching for and classifying gene families specified by the user. Basically, GraftM can be split into two phases. The first is the identification of reads of interest using Hidden Markov Models (HMMs), and the second phase is the placement of these reads into phylogenetic trees. The classification of sequences by GraftM is independent of traditional pairwise sequence comparison techniques, and provides a unique phylogenetic perspective to gene-centric community analysis. 
 GraftM can be applied to:
* Metagenomes, metatranscriptomes, metaproteomes
* Assemblies, population, isolate or single cell genomes
* Amino acid or nucleic acid sequences
* Gzipped or uncompressed files
* FASTA or FASTQ formats

 
## Why use GraftM?
* **GraftM is flexible.** It accepts any type of sequence data in FASTA or FASTQ format.
* **GraftM is user friendly.** It provides a range of detailed run-time options so you can run GraftM they way you wish to.
* **GraftM packages.** GraftM runs with modular gene packages that can be annotated the way you like. GraftM packages allow you to customise the phylogenetic analysis of your data.  
* **Phylogenetically informed annotation.** Provides a different perspective for community profiling, independent of pair-wise comparison techniques.

## About
* [GraftM overview](https://github.com/geronimp/graftM/wiki/Introduction-to-the-way-GraftM-works) - How does GraftM work?
* [GraftM packages](https://github.com/geronimp/graftM/wiki/GraftM-Packages) - What are they? How are they created?
* [Using GraftM](https://github.com/geronimp/graftM/wiki/Using-GraftM-and-its-options) - How do I use GraftM?
* [Support](https://groups.google.com/forum/?hl=en#!forum/supportm) - Questions? Bug reports? Tell us here.

## Install
GraftM relies on a number of non-python dependencies, all of which must be installed to run :
* [OrfM v. >= 0.2.0](https://github.com/wwood/OrfM)
* [HMMer v. >= 3.1b1](http://hmmer.janelia.org/)
* [fxtract](https://github.com/ctSkennerton/fxtract)
* [pplacer v. >= 2.6.32](http://matsen.fhcrc.org/pplacer/)
* [Krona v. >= 2.4](http://sourceforge.net/p/krona/home/krona/)
* [MAFFT v. >= 7.22](http://mafft.cbrc.jp/)
* [DIAMOND v. >= 0.7.9](https://github.com/bbuchfink/diamond)

Stable versions of GraftM are available on pip:
```
pip install GraftM
```
## Citing GraftM
If you find GraftM useful, please cite the git repository (https://github.com/geronimp/graftM)

![](https://github.com/Ecogenomics/logos/blob/master/M_logos/pngs/mtools_logo.png)
**GraftM is part of the M-tools suite. Please check out our other tools:**
* [GroopM](https://github.com/Ecogenomics/GroopM)
* [CheckM](https://github.com/Ecogenomics/CheckM)
* [RefineM](https://github.com/dparks1134/RefineM)
* [BamM](https://github.com/minillinim/BamM)
* [OrfM](https://github.com/wwood/OrfM)
* [FinishM](https://github.com/wwood/finishm)