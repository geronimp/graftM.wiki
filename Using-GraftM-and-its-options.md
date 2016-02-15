GraftM subcommands
=====================================================================================================
COMMUNITY PROFILING

    graft       -       Search for and phylogenetically classify reads associated with a single
                        marker gene, and construct a community profile
                     
=====================================================================================================
UTILITIES

    create      -       Create and update a graftM packages from sequence alignments and 
                        classifications. 
                      
    bootstrap   -       Create new HMMs from a base HMM and an assembly or genome. 
    
    decorate    -       Decorate a tree with provided taxonomy, and attempt to re-root the tree
                        (if needed) using a reference rooted tree.

=====================================================================================================

#graft
_graft_ is the main analysis pipeline of GraftM. To run a GraftM package (gpkg) is required. This contains HMMs for searching, and aligning sequences, tree for their placement and other related files. Input sequence data may be provided in fasta (.fa) or fastq format, either gzipped (.fq.gz) or uncompressed. Protein or nucleotide sequence may be provided. Multiple datasets may be used in one run, just space separate the files as in the following usage example:
    
    $ GraftM graft --forward reads1.fa reads2.fa --graftM_package mcrA.gpkg 

#####Input options	
* **--forward** The path to the reads you wish to run through GraftM, either in fasta (.fa) or fastq, gzipped format (.fq.gz). If you would like to run multiple samples at once, GraftM can handle this. Just provide it with a space separated list of the file paths.
* **--reverse** If your data are paired end, you may wish to provide the reverse reads. If you are running more than one dataset through, please ensure that _the order of the files passed to the --forward and --reverse flags is preserved_.
* **--graftm_package** The path to the GraftM package containing the HMM, reference package etc.

#####Running options
* **--threads** Here you can specify the number of threads used during the pplacer and hmmsearch steps
* **--input_sequence_type** Specify if you are providing protein or nucleotide sequence data. If this flag is not provided, graftM will attempt to auto predict the sequence type. In the off chance that GraftM mis-interprets a file, you may overwrite this prediction with this flag.
* **--filter_minimum** Here you can specify the minimum number of positions within an alignment for a sequence to qualify for phylogenetic placement. You can set this to as higher stringency if you are searching full length gene to filter out poorly aligned genes.

#####Searching options
* **--evalue** Here you can specify the evalue cutoff for the hmmsearch if you would like to use a cutoff different to the default (1e-05) or the trusted cutoff (TC) within the HMM.
* **--search_and_align_only** Stop GraftM running after reads have neem identified and aligned (no placement step).
* **--search_only** Stop GraftM running after reads have been identified (no alignment or placement steps).
* **--euk_check** Use this flag to run an 18S specific HMM on the sample, to provide an estimation of the eukaryote abundance in the sample. Note it will not classify the 18S reads found. 
* **--maximum_range** Range to use when determining if hmmsearch hits within the same sequence are linked are not.
* **--bootstrap_contigs** Provide an alignment of the sample being searched. This alignment will initially be searched for full length genes, from which a sample specific HMM model will be created. 
 
#####Taxonomic assignment
* **--assignment_method** Provide either "pplacer" or "diamond" to specify the method of taxonomic assignment. 

#####Pplacer assignment options
* **--placements_cutoff** This flag allows you to change the likelihood cutoff for phylogenetic placement of reads (0 – 1). It should be mentioned that while using a likelihood cutoff below the default (0.75) may yield more resolved taxonomic placement, too much confidence should not be placed in these results.
* **--resolve_placements** Ignore the placements cutoff and simply use the best placement assigned to the read.
* **--merge_reads** When this flag is specified, The alignment of the forward and reverse reads will be merged and placed. As the placement step has more sequence to work with, the classifications provided by pplacer will be better, so try to use this flag if you can.
* **--no_clustering** Reads are initially clustered to remove redundant reads from the placement step (useful for amplicon data sets). To prevent this from happening, use this flag.

#####Nucleotide search specific options
* **--search_hmm_files** This flag is to specify the HMM(s) used to search the data with - _note you cannot change the HMM that is used to align the sequences. This is because alignments **must** match the alignment length of the sequences used in the placement tree, otherwise the placement step will fail_. If providing more than one HMM, separate with a space.
* **--search_hmm_list_file** If you have many hmms you would wish to search with, put the path to each HMM file in a file, one per line and provide it to this flag.
* **--search_diamond_file** Specify a diamond database with which to search/classify the reads.
* **--aln_hmm_file** This option can only be used if no placement is required. Reads will be aligned to this HMM after identification.
* **--euk_hmm_file** Use this flag to specify the HMM that is used in the Eukaryotic contamination screen

#####Protein search specific options
* **--min_orf_length** Minimum number of nucleotides in an open reading frame
* **--restrict_read_length** Only use this many base pairs at the start of each sequence searched

#####Logging options
* **--verbosity** 1 - 5, 1 being silent, 5 being noisy indeed.
* **--log** Output logging information to file

#####Output options
* **--force** Use this flag if you wish to overwrite a previous run with the same name.  
* **--output_directory** Here you can specify the name of the output directory provided by GraftM when it runs. 
* **--version** Return the version of the GraftM you are using.

##Outputs
The output of GraftM will be a main directory containing sub-directories named after the input file (e.g. results from a file named my_reads.fq.gz will be placed in a sub-directory named my_reads). Unless a name was specified with --output_directory flag, this main directory will be named `GraftM_output`. The contents of this main directory will be:

* **basic_stats.txt** A breakdown of the time taken to process each sample. Also reports the number of reads detected, including 18S rRNA if the `--euk_check` flag was selected. If you find something would be useful to you to add to this table, please request it via the [GraftM issues page](https://github.com/geronimp/graftM/issues) 
* **combined_alignment.aln.fa** The alignment of all sequences from all samples used by pplacer for phylogenetic placement. 
* **combined_count_table.txt** A tab separated table formatted similar to an OTU table. First column is the OTU id, second column is the number of reads and third column is the classification.
* **graftm.biom** A .biom version of the `combined_count_table.txt`
* **krona.html** A [krona plot](https://github.com/marbl/Krona/wiki) providing a graphic presentation of your community structure, as determined by GraftM with the marker gene used. 
* **search_otu_table.txt** The number of hits per HMM used by GraftM in the searching step. First column is the name of the HMM, the second column is the count of reads.

In each of the sample sub-directories, the following will be provided:

* **placements.jplace** A .jplace file produced by pplacer in Phase II of GraftM. This file may be used for further analysis, such as the visualisation of placements, or running edge PCAs with guppy.
* **my_reads_clustered.fa** A FASTA file containing the representatives of the 100% clustering that GraftM uses before phylogenetic placement (to remove redundant workload for pplacer)
* **my_reads_hits.aln.fa** The full set of aligned sequences detected within the sample.
* **my_reads_hits.fa** The full set of unaligned sequences detected within the sample.
* **my_reads.hmmout.csv** The output of hmmsearch or nhmmer, depending on whether gene family being searched for is in nucleic acid or amino acid format.
* **my_reads_read_tax.tsv** breakdown of the classifications, one line per read. First column is the read name, second column is the classification.

#create
GraftM create is a sub-command that allows you to construct and update your very own GraftM packages. At the moment, it requires you have some sort of taxonomic or functional classification for the input sequences, one entry per line, and tab separated. As follows:
```
296752  k__Bacteria; p__Spirochaetes; c__Spirochaetes; o__Spirochaetales; f__Spirochaetaceae; g__Treponema; s__
1963518 k__Bacteria; p__Proteobacteria; c__Gammaproteobacteria; o__Enterobacteriales; f__Enterobacteriaceae; g__; s__
201026  k__Bacteria; p__Planctomycetes; c__Planctomycetia; o__Pirellulales; f__Pirellulaceae; g__; s__
```

#####Common options:
* **--taxonomy** A taxonomic description of each sequence file provided to the **--sequences** flag
* **--alignment** Here is an aligned version of the **--sequences**. These are provided if you with to have a HMM created manually from these sequences. You may provide your own HMM of you wish, and ignore this flag. graftM create will not align sequences for you, as it is best for the user to use an alignment of the sequence that the user trusts.
* **--sequences** Sequences (unaligned) with which to create the GraftM package
* **--rerooted_tree** If you would like to add your own, pre-built tree, provide it to this flag. You will be required to also provide aligned sequences and a HMM.

#####Lesser options:
* **--rerooted_annotated_tree** You can provide your own tree that has been decorated using this flag. The annotation on this tree will be used to create the GraftM package, so no --taxonomy flag is required
* **--hmm** A HMM used to align each sequence. This HMM will also be compiled into the resulting gpkg and will act as the HMM used for searching.
* **--dereplication_level** Taxonomic rank at which sequences will be dereplicated (removed from the search HMM). 
* **--search_hmm_files** Space separated list of paths to HMM files which will be compiled into the GraftM package.
* **--min_aligned_percent** When filtering out poorly aligned sequences, this cutoff is used as the minimum number of bases aligned to the HMM to be considered as well aligned (If not sequences will be removed and the HMM re-built). 
* **--output** What you would like your output gpkg to be named.
* **--tree_log** Log file corresponding to the --rerooted_tree or --rerooted_decorated_tree that was provided (not required, but if you have one handy GraftM create run a little faster)
* **--taxtastic_taxonomy** Taxtastic formatted taxonomy file corresponding to the sequences within the tree (A seqinfo file is also required when using this flag)
* **--taxtastic_seqinfo** Taxtastic formatted seqinfo file corresponding to the sequences within the tree
* **--force** Use this flag if you wish to overwrite a previous run with the same name.  
* **--threads** Number of threads to use when aligning (mafft) and building the tree (FastTreeMP)
* **--graftm_package** Providing a previously created GraftM package to this flag will trigger the "update" pipeline. When this pipeline is run, the sequences provided to the --sequences flag will be added to the sequences from the old graftM package. The alignment, tree, and search and align HMMs will also be re-created.  

#####Logging options
* **--verbosity** 1 - 5, 1 being silent, 5 being noisy indeed.
* **--log** A log file for when the tree above was created 
