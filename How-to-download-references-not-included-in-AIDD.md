
## Downloading references

* To download references if you are not using the default ones already installed in the static VM or if you setup your own VM you need to manually download references before your first run of AIDD


<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/Refset.png">
 </p>
 
<p align="center">Download Reference sets <p align="center">
	
Here are the options explained
<p align="center">
<img src="https://raw.githubusercontent.com/RNAdetective/AIDD/master/steps/Refset2.png">
 </p>
 
<p align="center">Download Reference sets options <p align="center">
	
1. Would you like to download references at this time? yes or no
	* If you already have references located in the ~/AIDD/references directory enter no and it will close
	* If you need to download references enter yes
		* This is needed if you are installing AIDD for the first time without downloading the pre-made VM from github.
		* This is recommended if you want to use something other then GRCh37.75 build (note this is the recommended build for the most accurate editome mapping)

2. Which aligner will you be using? Please select one of the following:
HISAT2, STAR, or BOWTIE2

3. Do you have poly-A tail prepped mRNA or are you using miRNA? Please chooes one of the following:
mRNA or miRNA

4. Which organism would you like to use Please responw with one of the following choices:
	* If you have human data enter human.
		* Please choose a build to download and prepare references files for the while pipeline: 1=GRCh37 2=GRCh38 3=hg19
			* It is recommended to use GRCh37 for accurate variant calling.
			* GRCh38 is the option for the newest build but the variant calling is not as accurate since the reference build for HISAT does not have snp annotation available
	* If you have mouse rat C. elegans, D. melanogaster, or S. cerevisiae enter the correct choice.

* If you have an organisms not listed it is still possible to use AIDD you just have to download the correct reference set for you organism which includes:
	* 1.fa
	* 2.fa
	* .gtf
	* snps.vcf
	* **These can manually be placed in the ~/AIDD/referencs directory and then run AIDD as if you already have references


___