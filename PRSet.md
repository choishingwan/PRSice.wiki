A new feature of PRSice is the ability to perform set base/pathway based analysis. This new feature is called PRSet.
# Contents
1. [Too Long Don't Read](#tl;dr)
  1. [With MSigDB data](#with-msigdb-data)
  2. [With Bed files](#with-bed-files)
2. [Input Data](#input-data)
  1. [MSigDB](#msigdb)
  2. [Gene GTF](#gene-gtf)
  3. [Bed Files](#bed-file)
3. [Output Data](#output-data)
4. [Options](#options)

# Tl;DR
For the impatience
## With MSigDB data
Assume your PRSice binary is located in ($HOME)/PRSice/bin/ and you are working in ($HOME)/PRSice, with the msigdb file (set.txt) downloaded from [here](http://software.broadinstitute.org/gsea/msigdb/) and a gene gtf file (gene.gtf) from [Ensemble](http://www.ensembl.org/index.html)

<pre>
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice \
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--binary-target T \
--thread 1 \
--full \
<b>--gtf gene.gtf </b> \
<b>--msigdb set.txt</b> \
--fastscore 
</pre>

## With Bed Files
Assume your PRSice binary is located in ($HOME)/PRSice/bin/ and you are working in ($HOME)/PRSice, with bed files A.bed and B.bed

<pre>
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice \
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--binary-target T \
--thread 1 \
--full \
<b>--bed A.bed,B.bed</b> \
--fastscore 
</pre>


# Input Data
## MSigDB
One simple way to obtain gene sets or pathway is through the [MSigDB](http://software.broadinstitute.org/gsea/msigdb/).
After registration in [here](http://software.broadinstitute.org/gsea/login.jsp;jsessionid=EEFB5FCE8B9B285B2F789B46B388A647#msigdb), you can download different gene sets curated by the Broad Institute. 
Alternatively, you can also provide your own gene sets in the msigdb format. 

The msigdb format is simply a tab/space delimited text file where each line correspond to a single gene set following by Gene IDs:

<pre>
[Set A] [Gene 1] [Gene 2] ...
[Set B] [Gene 1] [Gene 2] ...
</pre>

Sometimes, the msigdb file might store the URL for the gene set on the second column which users can safely ignore.

e.g. Input like this are also ok
<pre>
[Set A] [url for set A] [Gene 1] [Gene 2] ...
</pre>

However, the main problem with MSigDB input is that they only provide the gene id. Therefore it is difficult to tell whether a SNPs fall within the gene set. Thus, when using the MSigDB file, a gtf file is required which will inform PRSice whether if the SNP fall within the gene region.

## Gene GTF
In order for PRSice to know whether if a SNP is within a Gene, we need information on the gene location.
A good source of gtf file will be from the Ensemble. 
You can download the gtf file for Human [here](ftp://ftp.ensembl.org/pub/release-86/gtf/homo_sapiens) (GRCh38.p7).

PRSice will look for any regions with feature **exon**, **gene**, **protein_coding** or **CDS** (*case sensitive*) and any regions without these features will be ignored. 
Or alternatively, you can specify the features using the **--feature** command.
If you are using the gtf file from Ensembl, then most likely your gtf file will be of the correct format.

> NOTE: For those who are unfamiliar, different version of the genome might differ slightly in their coordinates. Therefore it is vital to ensure all the files are originated from the same genome build

## Bed Files
Finally, it is also possible to provide a bed file. A bed file must contain a minimum of 3 columns where they must be

1. **chrom** - The name of the chromosome (e.g. chr3, chrY, chr2_random) or scaffold (e.g. scaffold10671).
2. **chromStart** - The starting position of the feature in the chromosome or scaffold. The first base in a chromosome is numbered 0.
3. **chromEnd** - The ending position of the feature in the chromosome or scaffold. The chromEnd base is not included in the display of the feature. For example, the first 100 bases of a chromosome are defined as chromStart=0, chromEnd=100, and span the bases numbered 0-99.

PRSice will read in any number of bed files (separated only by comma) and use the file names as the name of the gene set. 

>NOTE: An annoying feature of bed file is that it starts with 0. So do remember to -1 from the region start when you build your own bed file from scratch. 

# Output Data
PRSet will output the basic [PRSice | Running PRSice]] output for the base set, which is a set that contain all the SNPs. 
In addition, a file call [Name].[Base Name].prset will be provided. Which should provide the best PRS model fit information for each set. 

The file should contain six fields:

1. Region - The name of the set
2. Threshold - The best threshold for this set
3. R2 - The R2 for the set at the best threshold
4. Coefficient - The coefficient for the set at the best threshold
5. P - The p-value of the model
6. Num_SNP - Number of SNPs included in the model

However, if user used the **--print--all** option, the full set of PRSice output will be provided for each individual set 

>WARNING: When large amount of sets are included, this will generate a huge amount of files

# Options
## Proxy PRSet
>WARNING: This function is completely untested

One complication in PRSet is the definition of whether a SNP is within a region or not. 
The default option of PRSet is to only include SNPs that are physically within the target region. 
However, it is also likely for SNPs out side the region to influence functions of the set. 
Therefore we provide the **--proxy** option. Essentially, this provide a soft cutoff as to whether a SNP belongs to the region.
For example, when user define **--proxy 0.8**, if LD between SNP A and SNP B is more than 0.8, then SNP A will be considered to be within the same regions as SNP B and vice versa.

## Printing All Results
Currently, PRSet will only provide a summery result for each sets, except the *base* set which contains all the SNPs. 
If you would like to obtain the PRSice results for each individual sets, then you will need to use the **--print-all** option.
