#### PROJECT STEPS ####


----> CREATE GENOME INDEX FILE

the output will be an input of the following step - mapping the RNA-seq reads

- sbatch script "runSTAR_originate_index_genome.sh"


----> TO PERFORM THE MAPPING/ASSEMBLY BY STAR

it is needed:

1) index of the reference genome;
2) fasta file of the referece genome;
3) RNA-seq reads;
4) gene annotation file *optinal
5) extra options of interest *optinal

	1) previous generated output from "runSTAR_originate_index_genome.sh"
	2) <reference_genome>.fa
	3) <rnaseq-reads>.fastq

	- check the [STAR manual] (http://labshare.cshl.edu/shares/gingeraslab/www-data/dobin/STAR/STAR.posix/doc/STARmanual.pdf) for parameters and options
	- ex. of the sbatch script from lab3 to start the mapping ("/proj/g2016025/LAB3/Lab3_sbatch_template.sh")
	- add modules to run the sbatch script
	- the output from the sbatch mapping script will be .bam file ---> convert to .sam file using the command: "samtools view -h -o out.sam in.bam"


----> RUN HTSeq - to generate counts for genes/lncRNA

- this output will be the input to perform differential expression analysis with DESeq, DESeq2 and possibly LIMMA.
