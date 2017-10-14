# Content
1. [Input Data](#input-data)
    1. [MSigDB](#msigdb)
    2. [Gene GTF](#gene-gtf)
    3. [Bed files](#bed-files)
2. [P-value Threshold and Proxy Clumping](#p-value-threshold-and-proxy-clumping)
3. [Outputs](#outputs)
   1. [Figures](#figures)
   2. [PRS Model Fit](#prs-model-fit)
   3. [Individual PRS](#scores-for-each-individual)
   4. [Summary Information](#summary-information)
   5. [Log File](#log-file)

# Input Data
## MSigDB
One simple way to obtain gene sets or pathway is through the [MSigDB](http://software.broadinstitute.org/gsea/msigdb/).
After registration in [here](http://software.broadinstitute.org/gsea/login.jsp;jsessionid=EEFB5FCE8B9B285B2F789B46B388A647#msigdb), you can download different gene sets curated by the Broad Institute.
Alternatively, you can also generate your own gene sets in the MSigDB format:

<pre>
[Set A] [Gene 1] [Gene 2] ...
[Set B] [Gene 1] [Gene 2] ...
</pre>

Sometimes, the MSigDB file might store the URL for the gene set on the second column

<pre>
[Set A] [url for set A] [Gene 1] [Gene 2] ...
</pre>

And PRSet can properly handle that.


## Gene GTF
As MSigDB file does not contain the genome boundary of the genes within the gene set,
one must also provide a GTF file. A GTF file contains the genome boundary of the genetic
elements within the human genome and PRSet can use the information from GTF to determine if
a SNP falls within a specific gene.
One can download the GTF file file Human (Genome build GTCh38.p7)[here](ftp://ftp.ensembl.org/pub/release-86/gtf/homo_sapiens).

PRSet will look for any regions with feature  of **exon**, **gene**, **protein_coding** or **CDS** (*case sensitive*).
Any genomic regions without these features will be ignored.
Alternatively, you can specify the features using the **--feature** command.

> NOTE: For those who are unfamiliar, different version of the genome might differ slightly in their coordinates. Therefore it is vital to ensure all the files are originated from the same genome build

## Bed Files
In addition, PRSet also accept bed file(s) as an input.
A bed file **must** contain a minimum of 3 columns:

1. **chrom** - The name of the chromosome (e.g. chr3, chrY, chr2_random) or scaffold (e.g. scaffold10671).
2. **chromStart** - The starting position of the feature in the chromosome or scaffold. The first base in a chromosome is numbered 0.
3. **chromEnd** - The ending position of the feature in the chromosome or scaffold. The chromEnd base is not included in the display of the feature. For example, the first 100 bases of a chromosome are defined as chromStart=0, chromEnd=100, and span the bases numbered 0-99.

PRSet will read in any number of bed files (comma separated) and use the file names as the name of the gene set.

>NOTE: An annoying feature of bed file is that it starts with 0 whereas for example, the plink formats starts the coordinates at 1. So do remember to -1 from the region start when you build your own bed file from scratch.

# P-value Threshold and Proxy Clumping

# Output Data
PRSet will output the basic [PRSice | Running PRSice]] output for the base set, which is a set that contain all the SNPs.
In addition, a file call [Name].[Set Name].prset will be provided. Which should provide the best PRS model fit information for each set.

The file should contain six fields:

1. Region - The name of the set
2. Threshold - The best threshold for this set
3. R2 - The R2 for the set at the best threshold
4. Coefficient - The coefficient for the set at the best threshold
5. P - The p-value of the model
6. Num_SNP - Number of SNPs included in the model

# Options
## Proxy PRSet
>WARNING: This function is completely untested

One complication in PRSet is the definition of whether a SNP is within a region or not.
The default option of PRSet is to only include SNPs that are physically within the target region.
However, it is also likely for SNPs outside the region to influence functions of the set.
Therefore we provide the **--proxy** option. Essentially, this provide a soft cutoff as to whether a SNP belongs to the region.
For example, when user define **--proxy 0.8**, if LD between SNP A and SNP B is more than 0.8, then SNP A will be considered to be within the same regions as SNP B and vice versa.
