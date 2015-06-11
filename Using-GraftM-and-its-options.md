#graft
graftM graft is the standard analysis pipeline
##Inputs
Inputs may be provided as in fasta (.fa) or fastq, gzipped (.fq.gz). Protein or nucleotide sequence may be provided. Multiple datasets may be used in one run, just comma separate the files as follows:
    
    $ GraftM graft --forward reads1.fa,reads2.fa --graftM_package mcrA.gpkg 

##Running options	
* **--forward** The reads you wish to run through GraftM, either in fasta (.fa) or fastq, gzipped format (.fq.gz). If you would like to run multiple samples at once, GraftM can handle this. Just provide it with a comma separated list of the file names, with no spaces.
* **--reverse** If your data are paired end, you may wish to provide the reverse reads. If you are running more than one dataset through, please ensure that _the order of the files passed to the --forward and --reverse flags is preserved_.
* **--eval** Here you can specify the evalue cutoff for the hmmsearch if you would like to use a cutoff different to the default (1e-05) or the trusted cutoff (TC) within the HMM.
* **--threads** Here you can specify the number of threads used. **note** - The number of threads will be multiplied by the number of search HMMs within the GraftM package (e.g. in the case of ssu.gpkg which contains HMMs for Eukaryotes, Bacteria, and Archaea if you provide 5 cpus, 5 * 3 = 15 cpus used in the search step)
* **--placements_cutoff** This flag allows you to change the likelihood cutoff for phylogenetic placement of reads (0 – 1). It should be mentioned that while using a likelihood cutoff below the default (0.75) may yield more resolved taxonomic placement, too much confidence should not be placed in these results.
* **--graftm_package** This is the GraftM package containing the HMM, reference package.
* **--force** Use this flag if you wish to overwrite a previous run with the same name.  
* **--input_sequence_type** Specify if you are providing protein or nucleotide sequence data. If this flag is not provided, graftM will attempt to auto predict the sequence type. In the off chance that GraftM mis-interprets a file, you may overwrite this prediction with this flag.
* **--hmm_file** This flag is to specify the HMM used to search the data with - _note you cannot change the HMM that is used to align the sequences. This is because alignments **must** match the alignment length of the sequences used in the placement tree, otherwise the placement step will fail_
* **--euk_hmm_file** Use this flag to specify the HMM that is used in the Eukaryotic contamination screen
* **--search_only** Use this flag to stop before the placement, and after the search and alignment step. This will provide hits from the Phase I of GraftM, both unaligned and aligned to the HMM. 
* **--check_total_euks** Use this flag to run an 18S specific HMM on the sample, to provide an estimation of the eukaryote abundance in the sample. Note it will not classify the 18S reads found. 
* **--merge_reads** When this flag is specified, The alignment of the forward and reverse reads will be merged and placed. As the placement step has more sequence to work with, the classifications provided by pplacer will be better, so try to use this flag if you can.
* **--output_directory** Here you can specify the name of the output directory provided by GraftM when it runs. 
* **--version** Return the version of the GraftM you are using.

##Outputs
The output of GraftM will be a main directory containing sub-directories named after the input file (e.g. results from a file named my_reads.fq.gz will be placed in a sub-directory named my_reads). Unless a name was specified with --output_directory flag, this main directory will be named GraftM_proc. The contents of this main directory will be:

* **command_log.txt** This will contain a record of all the commands run by GraftM on the command line.

* **krona.html** A krona plot (Ondov et al. 2011) providing a graphic presentation of your community structure, as determined by GraftM with the marker gene used. 

* **basic_stats.txt** A table with basic run statistics, such as a breakdown of the runtime for each step in GraftM, total number of reads detected and extent of 18S contamination detected. If anything would be useful to you to add to this table, please request it via the GitHub page (https://github.com/geronimp/graftM) 

In each of the sub-directories, the following will be provided:

* **my_reads_count_table.txt** A tally of reads for each lineage detected within your sample

* **my_reads_coverage_table.txt** The average coverage of each lineage detected of the HMM, based off the average length of each read

* **my_reads_relative_table.txt** The read counts in the above count table, normalised by total reads detected

* **my_reads_hits.fa** Reads that were detected as hits at the search phase of GraftM

* **my_reads_hits.aln.fa** The reads above, aligned to the HMM used for searching

* **my_reads_placements.jplace** A .jplace file produced by pplacer in Phase II of graftM. This file may be used for further analysis, such as the visualisation of placements, or running edge PCAs with guppy.

* **my_reads_placements.guppy** A tabulated format of the placements in the .jplace file.

* **my_reads_orf.fa** The ORFs of each nucleotide sequence detected (found in my_reads_hits.fa) - _protein pipeline only_

* **my_reads.aln.fa** If the protein pipeline was run, this file will contain the aligned ORFs only. - _protein pipeline only_

# manage
This simple utility is, as of the moment, simple a subcommand that allows you to extract the sequences that were assigned to a lineage by GraftM. Say, you’re interested in Betaproteobacteria and you wanted all the the sequences that were classified within this class.  You would need to run the following program to retrieve the reads corresponding to this lineage:
    
    $ graftM manage --seq Betaproteobacteria  --profile <graft_output>

And this will create a file within each run within the main graftM folder containing all sequences assigned at the Betaproteobacteria Class, or at a lower rank. If you’re interested in more than one lineage, you may either provide a comma separated list to the --seq flag, or you can provide a file containing one lineage per line, like so:
    
    $ cat methanogens.txt
      Methanosaeta
      Methanosarcina
      Methanoflorens
      ...

You will have to supply the --file flag, so manage knows how to interpret this input:
    
    $ graftM manage --seq methanogens.txt --file --profile <GRAFT_OUTPUT>

Finally, if you wish to obtain the reads that were assigned at a given taxonomic rank, but for whatever reason, could not be classified at a lower rank (for example, reads that were assigned at the Betaproteobacteria level, and no lower) you can supply the --non_cumil flag, and the fasta file with just those reads will be written.

#create
GraftM create is a sub-command that allows you to construct your very own GraftM packages. At the moment, it requires you have some sort of taxonomy for the input sequences in the following format:

ID  <tab>  taxonomy_string
##Running options:
###--sequences
Here are your unaligned sequences that you wish to build your 
###--alignment 
Here is an aligned version of the **--sequences**. These are provided if you with to have a HMM created manually from these sequences. You may provide your own HMM of you wish, and ignore this flag. graftM create will not align sequences for you, as it is best for the user to use an alignment of the sequence that the user trusts.
###--taxonomy
A taxonomic description of each sequence file provided to the **--sequences** flag
###--hmm
A HMM used to align each sequence. This HMM will also be compiled into the resulting gpkg and will act as the HMM used for searching.
###--tree
If you would like to add your own, pre-built tree, provide it to this flag. You will be required to also provide aligned sequences and a HMM.
###--log
A log file for when the tree above was created 
###--output
What you would like your output refpkg to be named.