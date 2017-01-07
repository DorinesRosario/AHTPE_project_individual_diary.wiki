_****---> To generate the genome index file:****_

****#!/bin/bash****

****mkdir myNGSdir****
****cd myNGSdir****

****mkdir -p data/GRCh38/sequence****
****cd data/GRCh38/sequence/****
****wget ftp://ftp.ensembl.org/pub/release-77/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{1..22}.fa.gz****
****wget ftp://ftp.ensembl.org/pub/release-77/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.chromosome.{MT,X,Y}.fa.gz****
****gunzip -c Homo_sapiens.GRCh38.dna.chromosome.* > GRCh38_r77.all.fa****
****cd ../../../****
****mkdir -p data/GRCh38/annotation****
****cd data/GRCh38/annotation/****
****wget ftp://ftp.ensembl.org/pub/release-77/gtf/homo_sapiens/Homo_sapiens.GRCh38.77.gtf.gz****
****gunzip Homo_sapiens.GRCh38.77.gtf.gz****
****cd ../../../****

****mkdir -p data/GRCh38/star_indices_overhang100****

****cd data/GRCh38/star_indices_overhang100****

****module load bioinfo-tools ****
****module load star****

****STAR --runThreadN 8 --runMode genomeGenerate --genomeDir data/GRCh38/star_indices_overhang100/ --genomeFastaFiles data/GRCh38/sequence/GRCh38_r77.all.fa --sjdbGTFfile data/GRCh38/annotation/Homo_sapiens.GRCh38.77.gtf --sjdbOverhang 99****



****_________________________________________________________****

_****---> using STAR for reads mapping:****_

****#!/bin/bash****

****# script to run STAR to perform alignment of the datasets using the index genome file previously created****

****# which the following parameters mean:****
****# --runThreadN: number of threads****
****# --genomeDir: genome index pathway****
****# --readFilesIn: pathway to files with reads to be aligned, RNA-seq fastq files****
****#  --readFilesCommand: un-compression parameter that will take the file name as input parameter, and sends the uncom- pressed output to stdout****
****#  --outFileNamePrefix: directory pathway to the log and output files****
****# --quantMode: with option "GeneCounts" it counts the number of reads per gene while mapping****
****# --sjdbGTFtagExonParentGene: ****


****module load bioinfo-tools****
****module load star/2.5.0a****
****module load FASTQC/0.11.5****

****# cd to the directory where the data is (of course, use your own user name):****
****cd /home/dorines/project****


****# following parameters indications from STAR manual to run it****
****STAR --runThreadN 8 --genomeDir /pica/h1/dorines/project --readFilesIn /proj/b2015354/INBOX/C.Williams_16_02/P5501_202/160914_AH3C3JBCXY/P5501_202_S5_L001_R1_001.fastq.gz --readFilesCommand zcat --outFileNamePrefix /home/dorines/project/log_files/ --quantMode GeneCounts --sjdbGTFtagExonParentGene transcript_id****



****_________________________________________________________****

_****---> R script to run DESeq:****_

****#!/usr/bin/Rscript****

****# R script to run DESeq****

****#source("http://www.bioconductor.org/biocLite.R")****
****#biocLite("DESeq")****

****library(DESeq)****

****datafile = read.table("counts_lncRNAs.txt", header = TRUE)****
****data = data [, -1]****
****datafile = datafile[, -1]****
****data1=datafile[,-5:-18]****
****conds = c("cond1", "cond1", "cond2", "cond2")****
****cds = newCountDataSet(data1,conds)****
****cds = estimateSizeFactors(cds)****
****cds = estimateDispersions(cds)****
****res = nbinomTest(cds,"cond1", "cond2")****
****res****
****write.csv( res, file="DESeq_output.csv" )****

