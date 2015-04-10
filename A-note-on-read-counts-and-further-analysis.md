When running GraftM on short read metagenomic data a few considerations must be met if you are considering comparisons between multiple samples, or across different marker genes on the same, or different samples.
###Across samples
The size of metagenome datasets vary across run. While a given organism may not be any more abundant across two samples, the one that was sequenced deeper (i.e. more sequence data)
###Across marker genes
The length of genes differ considerably, and this is reflected in the length of HMM used by GraftM. It is intuitive then, that genes that comprise more sequence will attract more reads when GraftM is run on Metagenomic data. Consider normalising for the length of the gene you used, before drawing comparisons between marker genes.
Another, age old consideration is copy number variation between species. More copies mean more reads, and while some programs exist that predict 16S copy number (Angly et al, 2014), other marker genes are relatively unaccounted for. 
