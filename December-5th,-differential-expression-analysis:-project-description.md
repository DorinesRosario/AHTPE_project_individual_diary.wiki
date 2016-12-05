Additional and fundamental information regarding description of the project:

As mentioned in the first diary entry, the project’s goal is to perform gene expression characterization, mainly focused on long non-coding RNAs, as well as in the estrogenic signaling in two distinct colon cancer cell lines, originated from primary and metastatic tumors, respectively, from the same patient.  Now, answering to a question that remained unclear during the previous group presentation, a [cancer cell line] (https://www.cancer.gov/publications/dictionaries/cancer-terms?cdrid=695994)  is considered as an immortalized cell line, derived from a multicellular organism, that by mutation gets enable to proliferate indefinitely, once it keeps undergoing cellular division. 

The emerging interest of studying the estrogenic signaling is due to the fact that hormone-replacement therapy with estrogen have shown to decrease the risk of colorectal cancer (CRC) in about 20%. Hence, the transcription factor estrogen receptor β (ERβ) is seen as a potential target in CRC treatment, supported by in vitro and in vivo data analysis. However, its role in the disease is poorly understood. Previous studies also indicate a regulation of long non-coding RNA (lncRNAs) by the transcript ERβ, still the contribution of these lncRNAs in CRC requires further understanding. Taking all of this into account, the aim of this project is to perform differential expression analysis of lnc RNAs in the different cell lines in study, namely: in presence and absence of the estrogen ligand. 

Samples in study:
• SW620 ERβ expression;
• SW620 no ERβ expression;
• SW620 ERβ expression + DMSO (control);
• SW620 ERβ expression + E2 (treatment);
• SW480 ERβ expression;
• SW480 no ERβ expression.

Where SW620 are representative of the metastatic colon cancer cell line, while SW480 representative of the primary tumor cell line.

The following comparisons between samples regarding differential expression, ordered by preference of interest, are the main aim of the project:
1. SW480 vs SW620, with interest of studying differences during metastatic development of the colon cancer;
2. SW620 ERβ expression + E2 vs SW620 ERβ expression + DMSO, with interest of studying the ligand effect, E2 treatment, on the metastatic stage;
3. SW480 ERβ expression vs SW480 no ERβ expression, with interest of studying the ligand independent ERβ effect in primary tumor cells;
4. SW620 ERβ expression / SW620 ERβ expression + DMSO vs SW620 no ERβ expression, with interest of studying the ligand independent ERβ effect in metastatic stage of disease. 

The RNA-seq data is available from all the above samples and in duplicates. A deeper analysis and understanding of the differences between the algorithms [DESeq] (http://download.springer.com/static/pdf/596/art%253A10.1186%252Fgb-2010-11-10-r106.pdf?originUrl=http%3A%2F%2Fgenomebiology.biomedcentral.com%2Farticle%2F10.1186%2Fgb-2010-11-10-r106&token2=exp=1480711454~acl=%2Fstatic%2Fpdf%2F596%2Fart%25253A10.1186%25252Fgb-2010-11-10-r106.pdf*~hmac=3322de27ac901f8123a7ba20274f94eeb0ff2ea929652eb4607a8603aa5d4adf) and [DESeq2] (http://download.springer.com/static/pdf/68/art%253A10.1186%252Fs13059-014-0550-8.pdf?originUrl=http%3A%2F%2Fgenomebiology.biomedcentral.com%2Farticle%2F10.1186%2Fs13059-014-0550-8&token2=exp=1480770704~acl=%2Fstatic%2Fpdf%2F68%2Fart%25253A10.1186%25252Fs13059-014-0550-8.pdf*~hmac=7f481b611018c329dd7db97cf0a01fe8727e33f88e7c90167b56ea974b42e879) is still being required to decide which of them would be more suitable for the data and project context. 

Until now, DESeq running was fine giving an csv output file with baseMean, baseMeanA, baseMeanB, fold-change, log2 fold-change, p-value and pads, as required by the used commands. The same analysis is required using DESeq2 for further output comparison between algorithms to find significant differences in performance and how it can affect the differential expression analysis.