After the group meeting, the work continued to achieve the established goals. In this way, it was necessary to start running the different algorithms for differential expression analysis and the first draft of the poster was initiated. I will be uploading the used scripts later in a common diary entry. 

As planning from the beginning, the following comparisons between the samples that the group have available are being performed:
* SW480 versus SW620 (->differences during metastatic development);
* SW620 ERbeta+E2 versus SW620 ERbeta DMSO (->ligand effects of ERbeta effect in metastatic SW620);
* SW480 ERbeta versus SW480 (->ligand independent ERbeta effect in primary SW480);
* SW620 ERbeta/ SW620 ERbeta DMSO versus SW620 without ERbeta (->ligand independent ERbeta effect in metastatic SW620).

Once the output originated from DESeq, DESeq2 and Limma were obtained, plots were performed to be included in the poster, namely Venn diagrams exposing the overlap between lncRNAs that were found differential expressed between the different algorithms and volcano plots revealing DESeq2 results for the comparisons mentioned above.

Initially, the aim of the group would be to use the counts table originated from the group alignment performed using STAR, however it was noticed that significantly lower number of reads were mapped, when compared with the alignment using Tophat, performed by The National Genomics Infrastructure (NGI). Consequently, the counts table, obtained by running HTseq, from the STAR mapping presented lower number of counted reads mapped, comparing it to the counts table from Tophat. 

To evaluate which would be the best approach to continue with the differential expression analysis, it was used Tophat and STAR counts tables to perform the analysis to follow for further comparison of output. By comparing the samples SW620 parental and SW480 parental, namely metastatic stage and primary tumor sample, it was possible to verify that Tophat, that had generated more mapped reads, generated significantly more counts and differentially expressed genes when compared with the output of STAR performing the same analysis. 

Another approach to verify this results was by performing the same kind of analysis between both Tophat and STAR, but analyzing the samples SW620 ERB and SW620 MOCK (which has no expression of ERB). STAR did not present any differentially expressed genes, while Tophat identified ERB as the only differently expressed results. In this way, it was possible to verify that STAR was not performing well considering the data in study, since it did not identify ERB as differentially expressed between samples that one has expression of ERB and the no expression of it. For this reason, all the mentioned above comparisons between samples would be performed using the counts table originated from Tophat and those will be the ones presented along the results section in the poster.

Performing an overall comparison between the three different expression analysis algorithms, DESeq, DESeq2 and Limma, respectively, the group got to the statement that given the data in study: 
* Limma gave significantly more differently expressed genes and lncRNAs;
* DESeq presents to be a more conservative approach;
* DESeq2 assumes a place between Limma and DEseq in the given output.

The group obtained some curious results when looking at the differential expression analysis between the samples mentioned above - these results will be presented in the poster:

It seems the the regulation of some genes is related with the activation of ERB. Comparing SW480 parental (primary tumor) with SW620 parental (metastatic stage) the majority of genes presented to be unregulated in the primary tumor. Some genes presented to be downregulated by ERB in the primary tumor, while none is found to the downregulated by ERB in the metastatic stage, with exception of ERB. However, a considerable number of genes presented to be downregulated on the metastatic stage upon activation by estrogen. 

Regarding lncRNAs, there was no lncRNAs found differential expressed when compared the primary tumor, SW480, and metastatic stage, SW620, when both expressing ERB compared against their respective MOCKS, no expression of ERB, SW480 MOCK and SW620 MOCK, respectively.

It was found that oncogenic lncRNAs are upregulated in the primary tumor, SW480 parental sample compared to SW620 parental sample. Namely: CASC8, NEAT1, HAGLR, CCAT1, PVT1, HAGLROS, NORAD, LINC00173 were found as differentially expressed lncRNAS in SW480 cells. In this way, it possible to state that primary tumor cells of colon cancer express considerably more oncogenic lncRNAs then cells from the metastatic stage of the tumor. Which gives the idea that oncogenic lncRNAs can assume a role in the metastasis, however, after metastization those become downregulated.

Differently expressed lncRNAS, namely: MALAT1, TUG1, KCNQ1OT1, CRNDE, CASC9, DLEU2, MIAT, LIND01021, NORAD - where found downregulated in SW620 metastatic tumor cells when expressing ERB upon estrogen treatment. These leads to the assumption that oncogenic lncRNAs present to be downregulated when undergoing estrogen treatment. In the same study and circumstances, TP53TG1 was found to be unregulated, it is known by its tumor suppression activity, while MALAT1 and TUG1, downregulated, are known by promoting proliferation and migration of colorectal cancer cells. 