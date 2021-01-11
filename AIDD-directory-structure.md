~/AIDD directory contains all the scripts used to run AIDD.
~/quality_control contains all the quality control files including
1. ~~/AIDD directory contains all the scripts used to run AIDD:

2. ~/quality_control contains all the quality control files including
	* ~/quality_control/alignment_metrics has both the output from HISAT2 and output from variant calling with read depth.
	* ~/quality_control/fastqc has the quality control sheets from original fastq files including read per base sequence guality,quality scores, sequence content, GC content, N content, length distribution, duplication levels,overrepresented sequences, adapter content and Kmer content.  
	* ~/quality_control/filecheck and file_checkVC are individual file_check csv files telling you which files are missing to run ExToolset.
        * ~/quality_control/file_size and ~/quality_control/time_check are used to calculate how long it took for AIDD to run.
        * ~/quality_control/logs shows all the messages printed out during AIDD this is where you can find error messages that describe what you need to do to run AIDD if it fails.
        * ~/quality_control/recalibration_plots are a summary of sites filtered by vcf files.

2. ~/raw_data contains all the quality control files including
	* ~/raw_data/ballgown is where gtf files are stored to create count matrix.
	* ~/ballgown_in these files can be used for other processing tools to create count matrix files.  
	* ~/raw_data/bam_files this is where aligned bam files are located .
        * ~/raw_data/counts contains raw counts in a csv format.
        * ~/raw_data/snpEff contains annotated vcf files from snpEffect tool described location and impact on protein structure and function.
        * ~/raw_data/vcf_files contains raw, filtered and final vcf files from variant calling and these have been filtered to ADAR editing and APOBEC editing files.

3. ~/Results contains all the quality control files including
	* ~/Results/guttman has folders containing guttman profiles for each sample and folder with stack depth for each excitome position for the guttman profile. The guttman count matrix is located here. 
	* ~/Results/random_forest contains files for individual samples with frequencies at each exctiome site. The final matrix is also located in this file excitomefreq_count_matrixDESeq2.csv which is used for random forest analysis to predict biomarkers.  
	* ~/Results/variant_calling contains folders for each category found in snpEffect output.
        * ~/Results main folder has all the final matrix csv files. There is a matrix for each gene list in the folder on the desktop. The gene_count_matrixDESeq2.csv file is used for differential expression analysis with DESeq2. The *ANOVA.csv files are ready for ANOVA or other statistical testing with R. There are scripts located in ~/AIDD/AIDD/ExToolset/scripts/extra that can be used as a template to do statistical analysis and make graphs.

2. ~/quality_control contains all the quality control files including
	* ~/quality_control/alignment_metrics has both the output from HISAT2 and output from variant calling with read depth.
	* ~/quality_control/fastqc has the quality control sheets from original fastq files including read per base sequence guality,quality scores, sequence content, GC content, N content, length distribution, duplication levels,overrepresented sequences, adapter content and Kmer content.  
	* ~/quality_control/filecheck and file_checkVC are individual file_check csv files telling you which files are missing to run ExToolset.
        * ~/quality_control/file_size and ~/quality_control/time_check are used to calculate how long it took for AIDD to run.
        * ~/quality_control/logs shows all the messages printed out during AIDD this is where you can find error messages that describe what you need to do to run AIDD if it fails.
        * ~/quality_control/recalibration_plots are a summary of sites filtered by vcf files.
