I spent the last two days working on a script to run DESeq2, which I am uploading bellow:

----> Script to run DESeq2

#!/usr/bin/Rscript

#R script to run DESeq2 on counts matrix originated by STAR+HTSeq

library("DESeq2")
#countData representing the count matrix
#colData representing info about the sample (condition)
countData <- read.table("counts_lncRNAs.txt", header = TRUE, row.names = 1)
countData <- countData[ ,-5:-18]
#necessary to define condition
condition <- factor(c(rep("SW620_ER", 2), rep("SW620_MOCK", 2)))
#DataFrame to give samples info
colData <- DataFrame(row.names = colnames(countData), condition)
#function DESeqDataSetFromMatrix: matrix of read counts prepared
dds <- DESeqDataSetFromMatrix(countData = countData, colData = colData, design = ~ condition)
dds <- DESeq(dds)
res <- results(dds)
res <- res[order(res$padj), ]
write.csv(res, file = "DESeq2_output.csv")