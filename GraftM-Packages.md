# What are GraftM packages?
GraftM create requires a GraftM package to run. GraftM packages store taxonomy, databases and run-parameters that tell GraftM create how process data. Each package represents a single gene, or very closely related genes and should contain:
* One or more Hidden Markov Models (HMMs) for searching sequence data.
* One HMM for aligning sequences.
* A 'refpkg' containing a phylogenetic tree that can be used with pplacer.
* Unaligned sequences used to construct the phylogenetic tree in the refpkg.
* A CONTENTS.json file which contain various run-time parameters.
* If it is a protein, a DIAMOND database will also be included in the package. 

# How do I create my own GraftM pacakge?
Custom GraftM packages can be created using the utility [GraftM create](https://github.com/geronimp/graftM/wiki/GraftM-create)