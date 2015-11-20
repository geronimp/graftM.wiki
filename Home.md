# GraftM 
_Joel A. Boyd, Ben J. Woodcroft_

GraftM is software for rapid, gene-centric analysis of sequence data. GraftM was initially targeted toward the analysis of short sequence data (100 - 200 bp) but can be applied to assemblies, metatranscriptomes, and metaproteomes as well.

If you just want to know how to get a basic run going, an [impatient peoples](https://github.com/geronimp/graftM/wiki/For-impatient-peoples) guide is where you want to go. If you're totally new to GraftM, you may be interested in an [introduction to the way GraftM works](https://github.com/geronimp/graftM/wiki/Introduction-to-the-way-GraftM-works) or a little info on [GraftM Packages](https://github.com/geronimp/graftM/wiki/GraftM-Packages). But for a real how-to guide on GraftM and its options, go to [Using GraftM and its options](https://github.com/geronimp/graftM/wiki/Using-GraftM-and-its-options). When you plan on taking a look at the data, it may be worth reading [these notes on further analysis](https://github.com/geronimp/graftM/wiki/A-note-on-read-counts-and-further-analysis).

You may also be interested in creating their own GraftM packages. This can be managed using [graftM create](https://github.com/geronimp/graftM/wiki/graftM-create).

**Installation of GraftM**

To install GraftM:
```
pip install GraftM
```
However, GraftM relies on a few other non-python dependencies:
* [OrfM](https://github.com/wwood/OrfM)
* [hmmer](http://hmmer.janelia.org/)
* [fxtract](https://github.com/ctSkennerton/fxtract)
* [pplacer](http://matsen.fhcrc.org/pplacer/)
* [krona](http://sourceforge.net/p/krona/home/krona/)
* [mafft](http://mafft.cbrc.jp/alignment/software/)