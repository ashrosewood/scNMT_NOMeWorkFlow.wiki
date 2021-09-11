## Get Genes
The first step for building these profiles is to get the bed files for the genome annotations of interest. In this step you can specify the size of the window you are looking at around your annotation of choice. It also builds a gene metadata table containing The gene position and chromosome information based on the given GTF file.

## Accessibility/Methylation Profiles
This step takes the QC sample stats table, gene metadata file, and binarized methylation/accessibility files as input and produces profile plots around the annotation of choice. It looks at the methylation/accessibility across all promoters (if that is your annotation of choice) for each cell and then averages those values and produces one plot with a line for each cell and the promoter in the middle of the x axis stretching out in both directions for the length of the window. It also produces a second plot which averages over the cells to create one line with a spread to show the methylation/accessibility rates across all promoters.

## Annotate Accessibility/Methylation
This step takes in the same input as a previous step, but has different ouputs. In this case it outputs a series of annotation files, for a variety of genome annotations, that contain the acessibility/methylation information for the given annotation.

## Plot Annotation
This step takes all of the annotation files that were just created as input and outputs a summary of the variance and the means for each annotation. This summary is in the form of a series of boxplots. There are four boxplots in total, one for the accessibility mean rate, one for the methylation mean rate, one for the accessibility variance, and one for the methylation variance.

## Accessibility and Methylation Correlation
This takes all of the annotation files as input and runs correlations between the accessibility and methylation. It runs weighted pearson correlations for each site across all of the annotated sites. It also identifies which correlations are significant by their placement on the y axis.