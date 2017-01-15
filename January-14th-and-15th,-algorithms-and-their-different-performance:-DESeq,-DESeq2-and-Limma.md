To better understand how each algorithm is built and consequently why it outputs differently the same input data when performing differential expression analysis, I have been reading (and re-reading) some pages that I found in the beginning of, when starting, the project. I am able to recognize that now, after execute the project and the several tasks, I can understand things that I have read before and that I did not have enough background to fully understand them, specially regarding the algorithms performance considering how they are built.

Here I will present some notes that I have been collecting, presenting the respective webpages and papers from where I read it. This notes also has the aim of better preparation of myself for any interesting question that can possibly come up on the present presentation, regarding the algorithms performance and the results that the group obtained using them.



--> DESeq vs DESeq2

["How many biological replicates are needed in an RNA-seq experiment and which differential expression tool should you use?"](http://rnajournal.cshlp.org/content/early/2016/03/28/rna.053959.115.full.pdf+html?sid=9574bcdf-13ab-47a0-909b-1dfbb4dcf9ee) - paper:

* “RNA-seq is now the technology of choice for genome-wide differential gene expression experiments, but it is not clear how many biological replicates are needed to ensure valid biological interpretation of the results or which statistical tools are best for analyzing the data.”

* “For future RNA-seq experiments, these results suggest that more than six biological replicates should be used, rising to more than 12 when it is important to identify SDE genes for all fold changes. If less than 12 replicates are used, a superior combination of true positive and false positive performances makes edgeR the leading tool. For higher replicate numbers, minimizing false positives is more important and DESeq marginally outperforms the other tools.”

* DESeq2 seems to perform similar to DESeq in this context, RNAseq data: “DESeq2 FDR perf. similar to DESeq/edgeR, not worse”;

* from https://support.bioconductor.org/p/80216/




[“Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2”] (http://genomebiology.biomedcentral.com/articles/10.1186/s13059-014-0550-8)

* “Small replicate numbers, discreteness, large dynamic range and the presence of outliers require a suitable statistical approach. We present DESeq2, a method for differential analysis of count data, using shrinkage estimation for dispersions and fold changes to improve stability and interpretability of estimates. This enables a more quantitative analysis focused on the strength rather than the mere presence of differential expression.”




[“RNA-seq workflow: gene-level exploratory analysis and differential expression”] (http://www.bioconductor.org/help/workflows/rnaseqGene/)

* approach from Bioconductor that uses DESeq for the analysis of RNA-seq data

* how to prepare count matrices; how to use and settle data info for DESeq analysis using the originates count matrix; analysis of output results and visualization, how to plot them; how to save and export the obtained results; 

* “DESeq2’s heuristics for outlier detection help to recognize genes for which the modeling assumptions are unsuitable and so avoids type-I errors caused by these.”

* DESeq2 has available a rlog transformation, that uses shrinkage of fold changes in each sample, this will turn the differences visualization easier of being noticed by using heat maps;

* The shrinkage of fold changes is also an advantage for differential expression analysis for fold change comparisons across experiments, which is a benefit for genes ranking and follow-up studies, including fold changes association with some other variables of interest;

* from http://www.bioconductor.org/help/workflows/rnaseqGene/



---> DESeq vs DESeq2 - filtering:

While in the old version available from DESeq it is required by the user to settle a filter, in DESeq2 no pre-filter is necessary, once the filtering is performed automatically when used the formula results(), this function will optimize the filtering for the best value, meaning: the considered most adjusted for p-values less than a threshold. 
* from https://support.bioconductor.org/p/59601/



---> some more notes from DESeq vs DESeq2 performance - why do we get different DE genes?!

* performing differential expression using DESeq and DESeq2, DESeq2 gives more considerable more DE genes, when compared to DESeq, by using default settings in both algorithms and a FDR 0.05 (5%);

* several different projects reported that gave the same kind of results;

* reason for DESeq to be a more conservative approach has to do with its higly tough algorithm that ensures the control of type-I error, consequently this leads to the lost of power; find a way that would work around this leaded to DESeq2 development; 

* DESeq presents to have tighter constriction on false positives than DESeq2;

* following the advices given by a senior member, the analysis considered more robust is the one using DESeq2, being the one more likely to be closer to the truth; 

* !! some genes found as DE using DESeq, were no longer DE when used DESeq2: it can be due to log2FC (log2 fold change) from DESeq and DESeq2; 

* log2FC from DESeq performs a shrinkage considering the gene counts; in this way, genes with lower gene counts can appear DE in DESeq but not DESeq2; 

* in the tutorial for MA plot: "... shows the shrinkage of log2 fold changes resulting from the incorporation of zero-centered normal prior. The shrinkage is greater for the log2 fold change estimates from genes with low counts and high dispersion, as can be seen by the narrowing of spread of leftmost points in the right plot."

* from http://seqanswers.com/forums/showthread.php?t=30907



---> DESeq and Limma:

[“Comparison of software packages for detecting differential expression in RNA-seq studies”] (http://bib.oxfordjournals.org/content/early/2013/12/02/bib.bbt086.long)

* DESeq: algorithm based on the similar negative binomial model, like edgeR, however it models the mean-variance relationship considering dispersion estimation, in this way, it provides a more general data-driven parameter estimation. It will provide a balanced DE genes selection considering a dynamic range data. The scaling factor normalization performance takes into consideration variation in sequencing depths within samples in study. FDR estimation is performed using Benjamini-Hochberg approach. It is more suitable for experiments that are executed on a small number of replicates. 

* Limma: algorithm constructed based on linear modeling approach. Recommendations say to use TMM normalization from edgeR package and “voom” conversion as well, which basically transforms normalized counts into log2 scale, from here it estimates mean-variance with the aim of determining the weight that would correspond to each observation prior to linear modeling. FDR is estimated with Benjamini-Hochberg, when default parameters are selected;

* Limma shows to be the algorithm with the lowest proportion of false discoveries considering the number of samples, with DESeq presenting similar results, in 8 tested algorithms using human data for mock comparisons; however, when used mouse data for the same comparison approach, both mentioned algorithms went down on the raking, assuming 4th and 5th positions;

* Limma appears as the fastest algorithm for DE analysis, while DESeq is the 3rd fastest, in 8 tested ones;

* from http://bib.oxfordjournals.org/content/early/2013/12/02/bib.bbt086.long
 