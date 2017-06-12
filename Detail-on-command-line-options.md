# Contents
1. [Essential Arguments](#essential-arguments)
2. [Optional arguments](#optional-arguments)
3. [Scoring options](#scoring-options)
4. [File Headers](#file-Headers)
5. [Clumping](#clumping)
6. [Dosage](#dosage)
<!---7. [PRSet](#prset)--->
<!---8. [PRSlice](#prslice)--->
8. [Plotting](#plotting)
9. [Misc](#misc)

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

  **Important: The *--keep* and *--remove* feature does not work well for this**

- **--cov-file**
 
  Covarite file. Formate should be: IID Cov1 Cov2

- **--cov-header**

  Headers of the covariate file. If not provided, will use all variable in the covariate file as the covariate.
         
- **--full**

  If specified, will include the full model in the PRSice output, i.e. P-value threshold of 1

- **--all**
 
  Output PRS for ALL threshold. **WARNING: HUGE File might be produced**

- **--no-regress**

  Do not perform the regression analysis and simply output all PRS. Can only be used together with **--fastscore** to avoid huge output files. If you must, you can modify **--bar_levels** to obtain the fine scale PRS outputs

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

  When specified, only calculate the minimum amount of threshold as required by the **--bar_levels** option

# File Headers
- **--chr**

  Column header of Chromosome **<Required>**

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

  If specified, indicate all the above options are providing the INDEX of the corresponding column. (Start counting from 0). Useful when your base file each have a different header but the column index remains the same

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

# PRSet
- **--bed**

  Bed file containing the selected regions. Name of bed file will be used as the region identifier.

- **--gtf**

  GTF file containing gene boundaries. Required when **--msigdb** is set.

- **--msigdb**
 
  MSIGDB file containing the pathway information require the gtf file. You can download this type of file [here](http://software.broadinstitute.org/gsea/msigdb/)

- **--proxy**

  Proxy threshold for index SNP to be considered as part of the region represented by the clumped SNPs. 

  e.g. --proxy 0.8 means the index SNP will represent the region of any clumped SNPs that has a R2 >= 0.8 with it even if it is not physically within these regions

- **--feature**

  Features to be included from the gtf file. Default is exon, CDS, gene and protein_coding.

# PRSlice
- **--prslice**

  Perform PRSlice where the whole genome is first cut into bin size specified by this option. PRSice will be performed on each bin. Bins are then sorted according to the their R2. PRSice is then performed again to find the best bin combination. This cannot be performed together with PRSet

  **WARNING: This is currently awaiting re-implementation, so this function will not work**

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

- **--keep**

  Samples retain for PRSice analysis, mutually exclusive from **--remove**. 

- **--remove**

  Samples exclude from PRSice analysis, mutually exclusive from **--keep**. Note: Will still generate the PRS for the excluded sample. Only that it will not be included in the regression

- **--prevalence**

  For binary traits, the result R<sup>2</sup> will be affected by ascertainment bias. By providing the prevalence of the trait, we can employ the [Lee's adjustment](http://onlinelibrary.wiley.com/doi/10.1002/gepi.21614/abstract) to adjust for the ascertainment bias. Please note that,you **must** provide the prevalence information for **all** binary traits if you would like to enable the adjustment.

- **--print-snp**

  Print all the SNPs that are included in the best threshold into the [Name].[Base Name].snp file

- **--thread**

  Number of thread use

- **--perm**

  Number of permutation to perform. When this parameter is provided, permutation will be performed to obtain an empirical p-value for the **best threshold** only.

- **--help**

  Display the help messages