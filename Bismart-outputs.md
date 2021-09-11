## Trimming
The first rule is trimming which outputs trimmed samples, a trimming report which summarizes how the trimming went, as well as an html outputted from FastQC.

For more information on FastQC and how to interpret its output go to, https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

## Mapping_R1/Mapping_R2
Although these cells are paired-end sequenced, we map them as two individual single end reads. This is due to poor mapping efficiency when they are mapped as paired end reads. We use Bismark to map these reads which runs bowtie2 under the hood. It outputs a BAM file for each read as well as a mapping report for each read. This mapping report shows the mapping efficiency, which we hope to be above 30%, as well as the percentage of methylated C’s in different contexts. Ideally the majority of methylated C’s are in CpG context. If the percentage of methylated C’s in CHG or CHH context is above 20%, then there may be issues.

## Deduplicate
This step is to get rid of PCR duplicates in the BAM file, so we don’t overcount certain reads.

## Methylation Extractor
The first step of this rule is to merge the R1 and R2 bam files into one. Then, it takes the merged bam file and runs it through Bismark’s methylation extractor. This step extracts the methylation information for every cytosine in the read. It creates a different file for each type of cytosine methylation site for each cell. These files contain the read label for the corresponding read, whether or not it is methylated, and its location on the chromosome. It also outputs a bedGraph for every cell containing the location of each site and whether or not it is methylated. It also outputs a coverage file which looks at each site and tells the methylation percentage, number of times the site is methylated, and number of times the site is unmethylated. It also outputs an M-bias file which outputs the position, count methylated, count unmethylated, percent methylation, and coverage values for each site. Finally, it ouputs a splitting report that gives an overall report of the process.

## Coverage2cytosine
This step takes the coverage report from the last step and splits it into the methylation and chromatin accessibility information we are interested in. It outputs a coverage file and a report for CpG and GpC individually. The coverage file contains the location of each site, the percentage of times it is methylated/accessible, the number of methylated/accessible sites, and the number of unmethylated/non-accessible sites. The report is similar in that it shows the location and number of sites methylated/accessible vs. unmethylated/non-accessible. The extra piece it has is that it lists the specific context of each site as well.

## C2C Coverage Filter
This step takes the CpG and GpC coverage files from the previous step and filters them. It removes sites that were not covered by any read.

## Binarize
This step takes the filtered coverage file and binarizes the rates. It removes sites which are methylated in 50% of the reads and then rounds the rest either down to zero or up to 100% resulting in either a 0 or a 1. This is done because a site is either methylated or unmethylated, any site that is methylated in only a percentage of reads is due to a read error.

## Create Reports
This is the final step in the alignment process and takes all of the cell coverage reports we have created and merges them into one report file. This report has the cells as rows (2 rows for each cell, one for R1 and one for R1) and then a number of statistics as columns. The columns are total number of reads, total number of mapped reads, percentage of mapped reads, total C’s, percentage of CpG’s, percentage of CHG’s, and percentage of CHH’s. This report is useful to look at to check the range of depths that your cells were sequenced to as well as the breakdown of the methylation sites. Having a percentage of CHG and CHH above 20% for a cell is a red flag, so this is a good place to look and see if any of your cells fall into this category.