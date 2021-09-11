The first step to setting up this pipeline is to link your samples. To do this, make a samples directory in your working directory. Then, in that samples directory create a directory called `raw`. You can then symlink your raw fastqs file into this directory.

```ln -s /path/to/fastqs/* samples/raw/```
This will create a symlink for each FASTQ file located in the samples/raw directory. Make sure your symlinks follow the naming conventions in the Snakefile:

```"samples/raw/{sample}_R1.fastq.gz"```

IMPORTANT

There is a gene metadata file in the data directory. This is an example metadata.txt file. YOU MUST CREATE A NEW METADATA FILE WITH YOUR SAMPLE INFORMATION

You should then run a snakemake dry run to ensure there are no errors and that all of your samples will be processed.

```
snakemake -np --verbose
```