# Contents
1. [Essential Arguments](#essential-arguments)
2. [Optional arguments](#optional-arguments)
3. [Scoring options](#scoring-options)
4. [File Headers](#file-Headers)
5. [Clumping](#clumping)
6. [Dosage](#dosage)
8. [Plotting](#plotting)
9. [Misc](#misc)
<!---7. [PRSet](#prset)--->
<!---8. [PRSlice](#prslice)--->

# Essential Arguments
- **--prsice**

  Path to the PRSice c++ executable. This is required to perform PRSice

- **--base** 

  Location and full name of the GWAS results for the base data set. 

- **--target** 

  Location of the PLINK data used for the target data set. This must be supplied without the file’s extension (i.e. bed bim fam). For multiple target phenotypes, user should use the **--pheno-file** option together with the **--pheno-col** option. For multiple chromosome input, one should substitute the chromosome number with **#**. 

  For example, if you files are genotype_chr1_test, genotype_chr2_test, genotype_chr3_test e.t.c, then you can use `--target genotype_chr#_test` 

- **--type**
    Type of file. Currently support bim (binary plink format) and bgen (binary gen format)

- **--binary-target**

  Indicate whether the target sample has binary phenotype. For each phenotype, user need to provide either T or F, where T means the phenotype is binary.

- **--beta**

  Indicate whether the test statistic is beta instead of OR. When set, assume test statistic is beta.


# Optional arguments

- **--pheno-file**

  Phenotype file containing the target phenotype(s). If provided, phenotypes in the target fam file is ignored. First column must be the family id (FID), follow by individual id (IID) of the samples. Must contain a header if **--pheno-col** is specified. You can skip the family ID by using the *--ignore-fid* flag

- **--pheno-col**

  Headers of phenotypes from phenotype file

- **--ignore-fid**
  
  Indicate the phenotype file and the covariate file both *does not* contain the FID field  

- **--ld**
 
  PLINK binary file prefix for the reference file used for LD calculation. If not provided, will use the target genotype for the LD calculation. Can also use multiple chromosome PLINK file. Please see **--target** for details. 

- **--keep**

  Samples retain for PRSice analysis, mutually exclusive from **--remove**. 

- **--remove**

  Samples exclude from PRSice analysis, mutually exclusive from **--keep**. 

- **--keep-ld**

  Samples retain for LD calculation, mutually exclusive from **--remove--ld**. 

- **--remove-ld**

  Samples exclude from LD calculation, mutually exclusive from **--keep-ld**.

- **--cov-file**
 
  Covarite file. Formate should be: IID Cov1 Cov2

- **--cov-header**

  Headers of the covariate file. If not provided, will use all variable in the covariate file as the covariate.  For repetitive covariates such as PC1, PC2, PC3..., PC15, you can use @PC[1-15] to generate all the PC in one go.
         
- **--full**

  If specified, will include the full model in the PRSice output, i.e. P-value threshold of 1

- **--all**
 
  Output PRS for ALL threshold. **WARNING: HUGE File might be produced**

- **--no-regress**

  Do not perform the regression analysis and simply output all PRS. Can only be used together with **--fastscore** to avoid huge output files. If you must, you can modify **--bar-levels** to obtain the fine scale PRS outputs

- **--out**

  Prefix of all output. *Default: PRSice*

# Scoring options
- **--lower**

  The starting p-value threshold. *Default: 0.000100*
    
- **--upper**

  The final p-value threshold. *Default: 0.500000*

- **--interval**

  The step size of the threshold. *Default: 0.000050*

- **--fastscore**

  When specified, only calculate the minimum amount of threshold as required by the **--bar-levels** option

# File Headers
- **--chr**

  Column header of Chromosome

- **--A1**  

  Column header of Reference Allele **<Required>**

- **--A2**

  Column header of Alternative Allele

- **--stat**

  Column header of test statistic **<Required>**
         
- **--snp**

  Column header of SNP id **<Required>**

- **--bp**

  Column header of SNP location

- **--se**

  Column header of Standard Error

- **--pvalue**

  Column header of p-value **<Required>**

- **--index**

  If specified, indicate all the above options are providing the INDEX of the corresponding column. (Start counting from 0)

# Clumping
- **--clump-p**
 
  The p-value threshold use for clumping. *Default: 1.000000*

- **--clump-r2**

  The R2 threshold for clumping. Please note that as we did not implement the maximum likelihood R2 calculation, the clumping result can differ slightly from PLINK. *Default: 0.100000*
         
- **--clump-kb**      

  The distance for clumping in kb. *Default: 250*

# Dosage
- **--hard-thres**
    
    Hard threshold for dosage data. Any call less than this will be treated as missing. Note that if dosage data, is used as a LD reference, it will always be hard coded to calculate the LD. Default: 0.9

- **--hard**
    Use hard coding instead of dosage for PRS construction. Default is to use dosage instead of hard coding\n

# Plotting
- **--bar-levels**

  Level of barchart to be plotted. When **--fastscore** is set, PRSice will only calculate the PRS for threshold within the bar level

- **--quantile**

  Number of quantiles to be included on the quantile plot. 0 = Not producing the quantile plot

- **--quant-extract**
  
  File containing sample ID to be plot on a separated quantile e.g. extra quantile containing only schizophrenia samples

- **--quant-ref**

  Reference quantile for quantile plot. Default is the number of quantile divided by 2.

- **--scatter-r2**

  y-axis of the high resolution scatter plot should be $R^2$ instead

- **--bar-col-p**

  Change the colour of bar to p-value threshold instead of the association with phenotype

- **--bar-col-low**
  
  Colour of the poorest predicting threshold. Default is doggerblue

- **--bar-col-high**

  Colour of the most predicting threshold. Default is firebrick

- **--bar-palatte**

  Colour palette to be used for bar plotting when **--bar_col_p** is set. Default is YlOrRd

- **--plot**

  An experimental option. Indicate that only plotting is required. (Will not invoke the C++ programme)

# Misc

- **--prevalence**

  For binary traits, the result R<sup>2</sup> will be affected by ascertainment bias. By providing the prevalence of the trait, we can employ the [Lee's adjustment](http://onlinelibrary.wiley.com/doi/10.1002/gepi.21614/abstract) to adjust for the ascertainment bias. Please note that,you **must** provide the prevalence information for **all** binary traits if you would like to enable the adjustment.

- **keep-ambig**

  Retain ambiguous SNPs. Should only use it when the base and target are originated from the same chip.

- **--print-snp**

  Print all the SNPs that are included in the best threshold into the [Name].[Base Name].snp file

- **--score**
 
  Method to handle missing genotypes. By default, final scores are averages of valid per-allele scores with missing genotypes contribute an amount proportional to imputed allele frequency. To throw out missing observations instead (decreasing the denominator in the final average when this happens), use the **no_mean_imputation** modifier. Alternatively, you can use the **center** modifier to shift all scores to mean zero.

- **--thread**

  Number of thread use

- **--perm**

  Number of permutation to perform. When this parameter is provided, permutation will be performed to obtain an empirical p-value for the **best threshold** only.

- **--help**

  Display the help messages