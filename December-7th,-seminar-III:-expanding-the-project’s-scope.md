Once great part of the project work was already availably performed, namely the reads mapping using [Tophat/2.0.4] (https://ccb.jhu.edu/software/tophat/index.shtml) and counting using [HTSeq/0.6.1] (http://www-huber.embl.de/users/anders/HTSeq/doc/counting.html): the group is taking into consideration the following approaches to expand the project’s scope, after a short project update presentation on the seminar III. 

1)	Using the raw data as input for another mapping algorithm, possibly [STAR] (http://bioinformatics.oxfordjournals.org/content/early/2012/10/25/bioinformatics.bts635.full.pdf), once it is faster and a reliable tool. 

2)	Perform samples multiple comparison, by comparing more than two samples at once to analyze differential expression of lncRNAs, possibly using DESeq, DESeq2 and LIMMA.

3)	Interpretation of the data, by post differential expression analysis: looking at protein functions respective to the found differential expressed genes; which protein domains are over/under presented in the respective samples, [Pfam] (http://pfam.xfam.org/search#tabview=tab1) could be a accessed for this effect; looking at gene ontology and biologic functions. 

It would be interesting to perform the gene characterization by DESeq, DESeq2 and LIMMA, using the output from the alignments performed by Tophat and STAR. Hence verify possible differences in differential expression that could be due to different alignment algorithms, Tophat vs STAR respectively, as well as how different the algorithms for differential expression analysis perform, namely DESeq vs DESeq2 vs LIMMA.  To ensure the analysis of algorithms performance, sanity check must be performed regularly between steps, such as using fastQ analysis to validate data, as a quality control. 
