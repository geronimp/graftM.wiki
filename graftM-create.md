create is a subcommand which allows you to make your very own graftM package. You will need to supply unaligned sequences to the –sequences flag, and a taxonomic description of these sequences to the –taxonomy flag. The taxonomy file will need to be in GreenGenes taxonomy format, one entry per line, for example: 

```
229854  k__Bacteria; p__Proteobacteria; c__Gammaproteobacteria; o__Legionellales; f__Legionellaceae; g__Legionella; s__
426860  k__Archaea; p__[Parvarchaeota]; c__[Parvarchaea]; o__YLA114; f__; g__; s__
4363563 k__Bacteria; p__Proteobacteria; c__Alphaproteobacteria; o__Rickettsiales; f__mitochondria; g__; s__
4336814 k__Bacteria; p__Proteobacteria; c__Alphaproteobacteria; o__Rickettsiales; f__Pelagibacteraceae; g__; s__
```

And so on. the space between the gene ID and the taxonomy string needs to be a tab.

You can optionally supply the following flags 
 And so on. the space between the gene ID and the taxonomy string needs to be a tab.

You can optionally supply the following flags

* **–alignment** - This is an alignment of the sequences which is used to create a HMM from. This HMM is used as both the search and alignment HMM when the GraftM package is completed.
* **–hmm** - A HMM to use rather than create one automatically
* **–tree** - specify a pre-made tree in Newick format to use, rather than create one automatically. A log file must also be provided. A log file will be generated for any tree provided.
* **–verbosity** - How loud you want create to be: 1 is silent, 5 giving debug information.
* **–output** - Specify the output GraftM package
* **–log** - Output logging information to this file

A standard run would look like this:

`
$ graftM create --sequences /srv/db/gg/2013_08/gg_13_8_otus/rep_set/61_otus.fasta --taxonomy /srv/db/gg/2013_08/gg_13_8_otus/taxonomy/61_otu_taxonomy.txt --alignment /srv/db/gg/2013_08/gg_13_8_otus/rep_set_aligned/61_otus.fasta
`

GraftM create will automatically detect if the input sequence is in amino acid or nucleotide sequence format, and run the appropriate pipeline. When run, GraftM create will first produce an alignment using hmmer with a HMM created form the alignment or the user-specified HMM. These alignments are the built into a tree using fasttree, and compiled into a refpkg using taxtastic. Finally, the gpkg is formatted by GraftM.