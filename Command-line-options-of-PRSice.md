# Contents
1. [General Usage](#general-usage)
2. [PRSice Binary](#prsice-binary)
3. [Base File Related Commands](#base-file-related-commands)
4. [Target File Related Parameters](#target-file-related-parameters)
5. [Dosage Related Parameters](#dosage-related-paramters)
4. [Clumping Related Commands](#clumping-related-commands)
5. [Covariate Related Parameters](#covariate-related-parameters)
8. [P-value Thresholding](#p-value-thresholding)
7. [PRSet Parameters](#prset-parameters)
9. [PRSlice Related Parameter](#prslice-related-parameter)
6. [Plotting Related Parameters](#plotting-related-parameters)
11. [Miscellaneous Options](#miscellaneous-options)

# General Usage
`usage: Rscript PRSice.R [options] <-b base_file> <-t target_file> <--prsice prsice_location>`

# PRSice Binary
- **--prsice**

  *--prsice* inform the location of the PRSice binary.
  You can also perform PRS using only the PRSice binary file
  (without the Rscript) with all non-plotting / R related parameters.

# Base File Related Commands
- **--A1**

  Column header containing allele 1. This is the *effective allele* and
  in most case are also the minor allele.
  As this naming is not standardized, different study might have
   different meaning for A1 and A2.
  Please make sure you have provided the correct column.

- **--A2**

  Column header containing allele 2. This is the *reference allele* and in most case are also the major allele.
  As this naming is not standardized, different study might have different meaning for A1 and A2.
  Please make sure you have provided the correct column.

- **--base | -b**

  Base (i.e. GWAS) data must be provided as a whitespace delimited
  file containing association analysis results for SNPs on the base
  phenotype.
  For PRSice to run, the base file must contain the effect allele
  (`--A1`), effect size estimates (`--stat`), p-value for association
   (`--pvalue`), and the snp id (`--snp`).

- **--beta**

  This flag is used to indicate if the test statistic is in the form
  of BETA. When not set, test statistic is assumed to be in the form
  of Odd Ratios

- **--bp**

  Column header containing the coordinate of the SNP. When this is provided, 
  the coordinate the SNPs will be scrutinized between the base and target file. 
  SNPs with mismatched information will be automatically excluded.

- **--chr**

  Column header containing the chromosome information. When this is provided, 
  the chromosome information of the SNPs will be scrutinized between the base 
  and target file. SNPs with mismatched information will be automatically excluded.

- **--index**

  If set, assume the base columns are INDEX instead of the name of the corresponding 
  columns. Index should be 0-based (start counting from 0)

- **--info-base**

  Enable the INFO score filtering within the base file. Format should be 
  \<Column name\>,\<Threshold\>. SNPs with info score less than \<Threshold\> 
  will be ignored. It is useful to perform INFO score filtering to remove SNPs 
  with low imputation confidence score. Therefore it is advice to perform INFO 
  score filtering when the INFO information is provided.

- **--maf-base**

  Enable MAF filtering within the base file. Format should be 
  \<Column name\>,\<Threshold\>. SNPs with MAF less than \<Threshold\> 
  will be ignored.

- **--pvalue | -p**

    Column header containing the p-value. The p-value information is required 
    for performing clumping and this information must be provided under all circumstances.

- **--se**

  Column header containing the standard error. Originally this was required for 
  summary statistic - summary statistic PRS analysis, implemented under the gtx 
  package. As we no longer support this function, the SE information is no longer required.

- **--snp**

  Column header containing the SNP ID. This is required as this is the only 
  information available for us to match SNPs between the base and target file.

- **--stat**

  Column header containing the summary statistic. If *--beta* is set, default 
  as BETA. Otherwise, try and search for OR or BETA from the header of the base 
  file. The summary statistic is required for the construction of PRS.


# Target File Related Parameters
- **--binary-target**

  Indicate whether the target phenotype
  is binary or not. Either T or F should be
  provided where T represent a binary phenotype.
  For multiple phenotypes, the input should be
  separated by comma without space.

- **--keep**

  File containing the sample(s) to be extracted from
  the target file. First column should be FID and
  the second column should be IID. If *--ignore-fid* is
  set, first column should be IID
  Mutually exclusive from *--remove*
  
- **--nonfounders**
  By default, PRSice will exclude all nonfounders from the analysis.
  When this flag is set, nonfounders will be included in the
  regression model but will still be excluded from LD estimation.
    
- **--pheno-col**

  Headers of phenotypes to be included from the phenotype file.
  When multiple phenotypes are provided, the phenotype name will be
  used as part of the file output prefix

- **--pheno-file | -f**

  Phenotype file containing the phenotype(s).
  First column must be FID of the samples and
  the second column must be IID of the samples.
  When *--ignore-fid* is set, first column must
  be the IID of the samples. Must contain a
  header if --pheno-col is specified

- **--prevalence | -k**

  Prevalence of all binary trait. If provided
  will adjust the ascertainment bias of the R2.
  Note that when multiple binary trait is found,
  prevalence information must be provided for
  all of them (Either adjust all binary traits,
  or don't adjust at all). For example, if there are
  3 traits A, B and C where A and C are binary traits with population
  prevalence of 0.1 and 0.2 respectively. The correct input should be
  *--binary-target T,F,T --prevalence 0.1,0.2*
  
- **--remove**

  File containing the sample(s) to be removed from
  the target file. First column should be FID and
  the second column should be IID. If *--ignore-fid is*
  set, first column should be IID
  Mutually exclusive from *--keep*

- **--target | -t**

  Target genotype file. Currently support both BGEN and binary PLINK format.
  For multiple chromosome input, simply substitute the chromosome number
   with #. PRSice will automatically replace # with 1-22

- **--type**

  File type of the target file. Support bed (binary plink) and bgen format. Default: bed

  
# Dosage Related Parameters
- **--hard-thres**

  Hard thresholding the dosage data. SNPs with be coded as
  the genotype with probability higher than the threshold
  specified here. If no such genotype is presented, the
  SNP will be treated as missing. Note that if dosage
  data, is used as a LD reference, it will always be
  hard coded to calculate the LD
  Default: 0.9

- **--hard**

  When set, will use hard thresholding instead of dosage for PRS construction.
  Default is to use dosage.

# Clumping Related Commands
- **--clump-kb**

  The distance for clumping in kb. Default: 250.

  *NOTE: Currently it is known that a large clump window (250000kb+) 
  can sometimes lead to crashing due to insufficient memory. We have roughly 
  estimated the minimum amount of memory required is at least 0.005 byte X 
  number of samples* **in the genotype file** *(disregarding filtering) X 
  number of SNPs within clump region. If such memory is not provided, PRSice 
  will terminate (most often with error code: Uncaught exception)*

- **--clump-r2**

  The R2 threshold for clumping. Default: 0.1

- **--clump-p**

  The p-value threshold use for clumping. Default: 1.

- **--ld | -L**

    LD reference file. Use for estimation of LD during clumping. If not provided,
    will use the post-filtered target genotype for LD calculation. Support multiple chromosome input.
    Please see *--target* for more information. When you target sample is small (e.g. < 500) and
    external panel is available (e.g. 1000 genome), you might want to use the external reference panel
    to improve the LD estimation for clumping.

- **--ld-keep**

  File containing the sample(s) to be extracted from
  the LD reference file. First column should be FID and
  the second column should be IID. If *--ignore-fid* is
  set, first column should be IID.
  Mutually exclusive from *--ld-remove*. Has no effect if LD reference
  panel is not provided

- **--ld-remove**

  File containing the sample(s) to be removed from
  the LD reference file. First column should be FID and
  the second column should be IID. If *--ignore-fid* is
  set, first column should be IID.
  Mutually exclusive from *--ld-keep*. Has no effect if LD reference
  panel is not provided

- **--ld-type**

  File type of the LD file. Support bed (binary plink)
  and bgen format. Default: bed. Note that if LD file
  is of bgen format, the genotypes will be hard coded
  based on the *--hard-thres* parameter to estimate
  the LD.

- **--no-clump**

  When set, PRSice will not perform clumping. This is useful when you have
  a pre-clumped list of SNPs and want PRSice to only perform the regression
  analysis.

- **--proxy**

  Proxy threshold for index SNP to be considered
  as part of the region represented by the clumped
  SNP(s). e.g. --proxy 0.8 means the index SNP will
  represent region of any clumped SNP(s) that has
  R2>=0.8 even if the index SNP does not physically
  locate within the region

# Covariate Related Parameters

- **--cov-col | -c**

  Header of covariates. If not provided, will use
  all variables in the covariate file. By adding
  @ in front of the string, any numbers within [
  and ] will be parsed. E.g. @PC[1-3] will be
  read as PC1,PC2,PC3. Discontinuous input are also
  supported: @cov[1.3-5] will be parsed as
  cov1,cov3,cov4,cov5

- **--cov-file | -C**

  Location of the covariate file. First column should be FID and
  the second column should be IID. If *--ignore-fid*
  is set, first column should be IID

# P-value Thresholding
- **--fastscore**

  Only calculate threshold stated in *--bar-levels*

- **--full**

  Include the full model (p-value threshold = 1) in the analysis

- **--interval | -i**

  The step size of the threshold. Default: 0.00005

- **--lower | -l**

  The starting p-value threshold. Default: 0.0001

- **--no-regress**

  Generate PRS for all thresholds without performing the regression analysis

- **--score**

  Method to handle missing genotypes. By default,
  final scores are averages of valid per-allele
  scores with missing genotypes contribute an amount
  proportional to imputed allele frequency. To throw
  out missing observations instead (decreasing the
  denominator in the final average when this happens),
  use the '*no_mean_imputation*' modifier. Alternatively,
  you can use the '*center*' modifier to shift all scores
  to mean zero.

- **--upper | -u**

  The final p-value threshold. Default: 0.5

  
# PRSet Parameters

- **--bed | -B**
  Bed file containing the selected regions.
  Name of bed file will be used as the region
  identifier. WARNING: Bed file is 0-based

- **--feature**

  Feature(s) to be included from the gtf file. Default: exon,CDS,gene,protein_coding.

- **--gtf | -g**   

  GTF file containing gene boundaries. Required when --msigdb is used. GTF file for Human
  Genome build GRCh38 can be downloaded from [here](ftp://ftp.ensembl.org/pub/release-86/gtf/homo_sapiens).
  *NOTE: The Genome build of the GTF file must match the genome build of your base and target file*

- **--msigdb | -m**

  MSigDB file containing the pathway information. When specified, you must also provide
  the GTF file. The MSigDB file format a simple tab/space delimited text file
  where each line correspond to a single gene set following by Gene IDs:

  <pre>
  [Set A] [Gene 1] [Gene 2] ...
  [Set B] [Gene 1] [Gene 2] ...
  </pre>

  You can download some curated MSigDB files from [here](http://software.broadinstitute.org/gsea/msigdb/) after registration in [here](http://software.broadinstitute.org/gsea/login.jsp;jsessionid=EEFB5FCE8B9B285B2F789B46B388A647#msigdb)
  
# PRSlice Related Parameter
- **--prslice**
  *NOTE: Currently not implemented as we don't have the manpower to empirically
  analysis the performance/viability of this method*

# Plotting Related Parameters
> Note: These parameters, with the exception of *--bar-levels* is not recognized by
the PRSice binary

- **--bar-col-high**
   Colour of the most predicting threshold. Default: firebrick

- **-bar-col-lower**

  Colour of the poorest predicting threshold. Default: dodgerblue

- **-bar-col-p**

  When set, will change the colour of bar to p-value threshold instead of the p-value from the association with phenotype

- **--bar-levels**

  Level of barchart to be plotted. Levels should be comma separated without space

- **--bar-palatte**

  Colour palatte to be used for bar plotting when *--bar_col_p* is set. Default: YlOrRd

- **--multi-plot**

  Plot the top N target phenotypes / gene sets in a summary plot


- **--plot**

  When set, will only perform plotting using existing PRSice result files.
  Users will still need to provide all other parameters such that PRSice
  can correctly locate the required input files for plotting.

- **--plot-set**

  The default behaviour of PRSet is to plot the bar-chart, high-resolution plot and
  quantile plot of the "Base" gene set, which consider
  all SNPs within the genome. By using the *--plot-set* option, you can plot the
  specific set of interest.


- **--quantile | -q**

    Number of quantiles to plot. No quantile plot will be generated when this is not provided.

- **--quant-extract | -e**

  File containing sample ID to be plot on a separated
  quantile e.g. extra quantile containing only
  schizophrenia samples. Must contain IID. Should
  contain FID if *--ignore-fid* isn't set.

- **--quant-ref**

  Reference quantile for quantile plot. Default is number of quantiles divided by 2

- **--scatter-r2**

  When set, will change the y-axis of the high resolution scatter plot to R2 instead

# Miscellaneous Options

- **--all**

  Output PRS for **ALL** threshold into the \<prefix\>.all.score file.
  WARNING: This will generate a huge file. Currently only allowed when
  *--fastscore* is set

- **--dir \<Directory to install packages\>**

  By specifing a directory using *--dir*, PRSice can automatically install all the required packages.
  Alternatively, you can install those packages manually. The required packages are:
  - *ggplot2* : for plotting
  - *data.table* : to increase speed of reading in files
  - *optparse* : for command line parsing

- **--exclude**

  File contains SNPs to be excluded from analysis

- **--extract**

  File contains SNPs to be included in the analysis

- **--ignore-fid**

    Ignore FID for all input. When this is set,
    first column of most file will be assume to
    be IID instead of FID

- **--logit_perm**

  When performing permutation, still use logistic
  regression instead of linear regression. This
  will substantially slow down PRSice

- **--model**

  Genetic model use for regression. The genetic
  encoding is based on the base data where the
  encoding represent number of the effective allele
  Available models include: 
    * add - Additive model, code as 0/1/2 (default)
    * dom - Dominant model, code as 0/1/1
    * rec - Recessive model, code as 0/0/1
    * het - Heterozygous only model, code as 0/1/0

- **--keep-ambig**

  Ambiguous SNPs (e.g. A/T, C/G) are automatically discard by PRSice.
  Setting this flag will retain all ambiguous SNPs. Only use this option
  if you are certain that the base and target
  has the same A1 and A2 alleles

- **--out | -o**

    Output prefix for all file output

- **--perm**

    Number of permutation to perform. This will generate
    the empirical p-value for the BEST threshold

- **--seed | -s**

  Seed used for permutation. If not provided, system time will be used as seed.
  When the same seed and the same input is provided, same result should be generated

- **--print-snp**

    Print all SNPs used to construct the best PRS

- **--thread | -n**

    Number of thread use. Mainly affect the speed of clumping and permutation.
    *Note: You can use --thread max to as PRSice to use all available threads.
    Similarly, PRSice will automatically detect the maximum number of thread
    available and will limit the number of thread use accordingly*

- **--help | -h**

  Display the help messages