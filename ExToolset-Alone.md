


## In addition ExToolset can be run by itself

If you have already run AIDD and have the directories setup then you can continue with the instructions if not then you need to run AIDD by double clicking the icon and on the first promt enter the directories. This will create them and then you can move the correct files as instructed below.

* 1.) Do either of the following:
	* (A)Place the matrix files from AIDD into folder on the desktop labeled put_counts_here including:
		* gene_count_matrix.csv
		* transcript_count_matrix.csv
		* GTEX_count_matrix.csv
		* subs_count_matrix.csv
		* nucleotide_count_matrix.csv
		* impact_count_matrix.csv
		* amino_acid_count_matrix.csv
		* all_count_matrix.csv
		* VEX_count_matrix.csv
		* geneofinterest_count_matrix.csv
		* transcriptofinterest_count_matrix.csv
	* (B)Place raw_data output from AIDD into the correct directories from AIDD
		* bam files labeled with SRRXXXXXXXX.bam format into the directory ~/raw_data/bam_files/SRRXXXXXXX.bam
		* count files output from stringtie assembly labled with sampleXX.gtf into the directory ~/raw_data/ballgown/sampleXX/sampleXX.gtf
		* variant calling results from snpEffect prediction including:
			* files labeled with snpEffSRRXXXXXXXADARediting.csv
			* files labeled with snpEffSRRXXXXXXXADARediting.genes.txt
			* files labeled with snpEffSRRXXXXXXXAllediting.csv
			* files labeled with snpEffSRRXXXXXXXAllediting.genes.txt
			* files labeled with snpEffSRRXXXXXXXAPOBECediting.csv
			* files labeled with snpEffSRRXXXXXXXAPOBECediting.genes.txt
			* files labeled with SRRXXXXXXXfiltered_snps_finalAnnADARediting.vcf
			* files labeled with SRRXXXXXXXfiltered_snps_finalAnnAllediting.vcf
			* files labeled with SRRXXXXXXXfiltered_snps_finalAnnAPOBECediting.vcf
		* quality_control alignment metrics files labeled SRRXXXXXXX_alignment_metrics.txt into the directory ~/quality_control/alignment_metrics/SRRXXXXXXX_alignment_metrics.txt
		* These file names need to match the PHENO_DATA.csv file on the desktop.
* 2.) Double click the ExToolset icon on the desktop.
	* Wait for ExToolset to run a check for all the correct files if any of them are not found it will show these in the ~/quality_control/filecheck directories these files need to all be present for ExToolset to do all analysis.
	
<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/ExToolset.png">
 </p>
 
<p align="center">Run ExToolset <p align="center">	

## Parts of ExToolset can be run by themselves

If you have already run AIDD and have the directories setup then you can continue with the instructions if not then you need to run AIDD by double clicking the icon and on the first promt enter the directories. This will create them and then you can move the correct files as instructed below.

* To run ANOVA analysis for each column as a variable by up to three conditions stored in the PHENO_DATA.csv file on the desktop.
	* Step 1: Fill out pheno_data.csv file for your experiment
		* Step 2: Place count_matrix.csv file into the desktop folder put_counts_here
		* Step 3: copy and paste the following into the terminal
		```
		cd /media/sf_AIDD/path/to/AIDDresults
		bash /home/user/AIDD/AIDD/ExToolset/ExToolsetANOVA.sh name_count_matrix.csv
		```
 * To create guttman matrix by itself from vcf files (option still in beta testing)
	* Step 1: Make sure to place files labeled with SRRXXXXXXXfiltered_snps_finalAnnADARediting.vcf in the ~/raw_data/snpEff directory
		* Step 2: Fill out PHENO_DATA.csv file on desktop
		* Step 3: copy and paste the following into the terminal
		```
		bash /home/user/AIDD/AIDD/ExToolsetExcitome.sh
		```
 * To create editing frequency matrix by itself from bam files (option still in beta testing)
	* Step 1: Make sure to place files labeled with SRRXXXXXXX.bam in the ~/raw_data/bam_files directory
	* Step 2: Fill out PHENO_DATA.csv file on desktop
	* Step 3: copy and paste the following into the terminal
	```
	bash /home/user/AIDD/AIDD/ExToolsetRF.sh
	```
		
 * To run guttman (option still in beta testing)
	* Step 1: Fill out PHENO_DATA.csv file for your experiment
	* Step 2: Place count_matrix.csv file into the desktop folder put_counts_here
	* Step 3: copy and paste the following into the terminal
	```
	cd /media/sf_AIDD/path/to/AIDDresults
	bash /home/user/AIDD/AIDD/ExToolset/ExToolsetExcitome.sh name_count_matrix.csv
	```
 * to run random forest (option still in beta testing)
	* Step 1: Fill out PHENO_DATA.csv file for your experiment
	* Step 2: Place count_matrix.csv file into the desktop folder put_counts_here
	* Step 3: copy and paste the following into the terminal
	```
	cd /media/sf_AIDD/path/to/AIDDresults
	bash /home/user/AIDD/AIDD/ExToolset/ExToolsetRF.sh name_count_matrix.csv
	```		
___