## More customizable options available in AIDD
To access double click run AIDD and answer options to the first prompt.

1. Do you need to download sequences from NCBI? Please choose from the following:
	* If you want to download sequences from SRA database by their SRAnumber enter yes
	* If you want to supply your own .fastq files and will supply those file enter no
	* If you enter option no you will be asked to supply the directory these files are located in.

2. Whould you like to save intermediate sra files? Please choose from the following. Yes or No

3. Would you like to save intermediate fastq files? Please choose from the following. Yes or No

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

7. Which organism are you using
	* You can choose between human or mouse.

___
