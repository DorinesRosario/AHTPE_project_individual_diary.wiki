
To perform the reads alignment using STAR over TopHat, as it was previously made, the genome index file was built. It takes a while and it is a challenging step, but the advantage is that this task is only implemented once. It was originated using the improved assembly GRCh38, instead GRCh37, which has been used for the TopHat provided alignment. 

We are trying to divide the different samples alignments, but making sure that everyone uses the same parameters and flags. For this reason, a shared script was reported as the best option to avoid miss understandings. 

It is still necessary to confirm the option of multiple comparison using DESeq and DESeq2. Possibly the “multifactor function”. However, further study to understand is this approach is suitable for the present goal analysis is required. 

From this meeting, the group decided that the input for DESeq and DESeq2 and possibly LIMMA, should be the long file containing not only the lncRNA counts but also the gene, and from the obtained output, only extract the differential expression information regarding lncRNAs. From here, after the output analysis, the lncRNAs found as differential expressed will plotted and presented as results in the poster.

The group starts to define the poster details, defining methods and results that should be presented and how.
