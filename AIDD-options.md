## More customizable options available in AIDD
To access double click run AIDD and answer options to the first prompt.

1. Do you need to download sequences from NCBI? Please choose from the following:
	* If you want to download sequences from SRA database by their SRAnumber enter yes
	* If you want to supply your own .fastq files and will supply those file enter no
	* If you enter option no you will be asked to supply the directory these files are located in.
 
2. Do yo have bulk RNAseq data or single cell RNAseq data? Please choose from the following:
	* If you want to use bulk RNAseq data enter bulk
	* If you want to use single cell RNA seq data enter single

3. Do you have standard mRNA library prep selecting for poly-A tails (mRNA) or microRNA (miRNA)? Please choose from the following:
	* If you have standard library prep for mRNA with your data enter mRNA
	* If you have micro RNA dataset enter miRNA

4. Please enter library layout type. Please choose one of the following
	* If you have paired end reads data enter paired
	* If you have single end reads data enter single 
		* (NOTE: variant calling cannot be run with single read data so there will be no editome analysis with single reads.)

5. Which aligner would yo like to use? Please choose one of the following:
	* If you would like to use HISAT2 for genomic alignment enter HISAT2
	* If you would like to use STAR for genomic alignemnt enter STAR 
		* (You will have to download STAR reference set when asked in later options)
		* (editome analysis will not be as accurate without STAR references set with annotated snps which is only possible on a machine with at least 100G RAM)
	* If you would like to use BOWTIE2 for genomic alingment enter BOWTIE2 
	* (This is not a recommended aligner for variant calling so it should be used with caution when uses it for more then differential expression analysis)
	* (this is recommended aligner to use for miRNA alignment)

6. Which assembler would you like to use? Please choose one of the following
	* If you would like to use stringtie for assembly enter stringtie
		* This is recommended assembler for HISAT2 alignment
	* If you would like to use cufflinks for assembly enter cufflinks
		* This is the recommended assembler for STAR and BOWTIE2

7. Would you like to do variant calling for RNAediting prediction at this time? Please choose one of the following
	* If you would like to do variant calling for editome exploration enter yes
	* If you would like to not do variant calling enter no
		* This will still prep zipped file with bam files and proper directory structure to then run variant calling at a different time.
		* This is recommended when you have single reads.

8. Do you want to start at the beginning or do you want to start with variant calling? Please choose one of the following
	* If you want to do alignemnt and asembly and are starting from raw sra or fastq files enter beginning
	* If you ran AIDD at a different time or have pre-aligned and assembled bam files enter variantcalling
		* You will then be prompted to enter the directory of those bam files 
___
