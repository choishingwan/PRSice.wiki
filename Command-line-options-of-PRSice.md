# Contents
1. [General Usage](#general-usage)
2. [PRSice Binary](#prsice-binary)
3. [Base File Related Commands](#base-file-related-commands)
4. [Clumping Related Commands](#clumping-related-commands)
5. [Covariate Related Parameters](#covariate-related-parameters)

# General Usage
`usage: Rscript PRSice.R [options] <-b base_file> <-t target_file> <--prsice prsice_location>`

# PRSice Binary
- **--prsice**

  *--prsice* inform the location of the PRSice binary. You can also perform PRS using only the PRSice binary file (without the Rscript) with all non-plotting / R related parameters.

# Base File Related Commands
- **--base | -b**

  Base (i.e. GWAS) data must be provided as a whitespace delimited file containing association analysis results for SNPs on the base phenotype.
  For PRSice to run, the base file must contain the effect allele (`--A1`), effect size estimates (`--stat`), p-value for association (`--pvalue`), and the snp id (`--snp`).

- **--beta**

  This flag is used to indicate if the test statistic is in the form of BETA. When not set, test statistic is assumed to be in the form of Odd Ratios

- **--A1**

  Column header containing allele 1. This is the *effective allele* and in most case are also the minor allele.
  As this naming is not standardized, different study might have different meaning for A1 and A2.
  Please make sure you have provided the correct column.

- **--A2**

  Column header containing allele 2. This is the *reference allele* and in most case are also the major allele.
  As this naming is not standardized, different study might have different meaning for A1 and A2.
  Please make sure you have provided the correct column.

- **--bp**

  Column header containing the coordinate of the SNP. When this is provided, the coordinate the SNPs will be scrutinized between the base and target file. SNPs with mismatched information will be automatically excluded.

- **--chr**

  Column header containing the chromosome information. When this is provided, the chromosome information of the SNPs will be scrutinized between the base and target file. SNPs with mismatched information will be automatically excluded.

- **--index**

  If set, assume the base columns are INDEX instead of the name of the corresponding columns. Index should be 0-based (start counting from 0)

- **--pvalue | -p**

    Column header containing the p-value. The p-value information is required for performing clumping and this information must be provided under all circumstances.

- **--se**

  Column header containing the standard error. Originally this was required for summary statistic - summary statistic PRS analysis, implemented under the gtx package. As we no longer support this function, the SE information is no longer required.

- **--snp**

  Column header containing the SNP ID. This is required as this is the only information available for us to match SNPs between the base and target file.

- **--stat**

  Column header containing the summary statistic. If *--beta* is set, default as BETA. Otherwise, try and search for OR or BETA from the header of the base file. The summary statistic is required for the construction of PRS.

- **--info-base**

  Enable the INFO score filtering within the base file. Format should be \<Column name\>,\<Threshold\>. SNPs with info score less than \<Threshold\> will be ignored. It is useful to perform INFO score filtering to remove SNPs with low imputation confidence score. Therefore it is advice to perform INFO score filtering when the INFO information is provided.

- **--maf-base**

  Enable MAF filtering within the base file. Format should be \<Column name\>,\<Threshold\>. SNPs with MAF less than \<Threshold\> will be ignored.

# Clumping Related Commands
- **--clump-kb**

  The distance for clumping in kb. Default: 250.

  *NOTE: Currently it is known that a large clump window (250000kb+) can sometimes lead to crashing due to insufficient memory. We have roughly estimated the minimum amount of memory required is at least 0.005 byte X number of samples * **in the genotype file** *(disregarding filtering) X number of SNPs within clump region. If such memory is not provided, PRSice will terminate (most often with error code: Uncaught exception)*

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

    --cov-file      | -C    Covariate file. First column should be FID and \n
                            the second column should be IID. If --ignore-fid\n
                            is set, first column should be IID\n
    --cov-col       | -c    Header of covariates. If not provided, will use\n
                            all variables in the covariate file. By adding\n
                            @ in front of the string, any numbers within [\n
                            and ] will be parsed. E.g. @PC[1-3] will be\n
                            read as PC1,PC2,PC3. Discontinuous input are also\n
                            supported: @cov[1.3-5] will be parsed as \n
                            cov1,cov3,cov4,cov5\n
\nDosage:\n
    --hard-thres            Hard threshold for dosage data. Any call less than\n
                            this will be treated as missing. Note that if dosage\n
                            data, is used as a LD reference, it will always be\n
                            hard coded to calculate the LD\n
                            Default: 0.9\n
    --hard                  Use hard coding instead of dosage for PRS construction.\n
                            Default is to use dosage instead of hard coding\n
\nPlotting:\n
    --bar-col-high          Colour of the most predicting threshold\n
                            Default: firebrick\n
    --bar-col-lower         Colour of the poorest predicting threshold\n
                            Default: dodgerblue\n
    --bar-col-p             Change the colour of bar to p-value threshold\n
                            instead of the association with phenotype\n
    --bar-palatte           Colour palatte to be used for bar plotting when\n
                            --bar_col_p is set. Default: YlOrRd\n
    --multi-plot            Plot the top N phenotype / gene set in a\n
                            summary plot\n
    --plot                  When set, will only perform plotting.\n
    --quantile      | -q    Number of quantiles to plot. No quantile plot\n
                            will be generated when this is not provided.\n
    --quant-extract | -e    File containing sample ID to be plot on a separated\n
                            quantile e.g. extra quantile containing only \n
                            schizophrenia samples. Must contain IID. Should\n
                            contain FID if --ignore-fid isn't set.\n
    --quant-ref             Reference quantile for quantile plot\n
    --scatter-r2            y-axis of the high resolution scatter plot should be R2\n
\nPRSet:\n
    --bed           | -B    Bed file containing the selected regions.\n
                            Name of bed file will be used as the region\n
                            identifier. WARNING: Bed file is 0-based\n
    --feature               Feature(s) to be included from the gtf file.\n
                            Default: exon,CDS,gene,protein_coding.\n
    --gtf           | -g    GTF file containing gene boundaries. Required\n
                            when --msigdb is used\n
    --msigdb        | -m    MSIGDB file containing the pathway information.\n
                            Require the gtf file\n
\nPRSice:\n
    --bar-levels            Level of barchart to be plotted. When --fastscore\n
                            is set, PRSice will only calculate the PRS for \n
                            threshold within the bar level. Levels should be\n
                            comma separated without space\n
    --fastscore             Only calculate threshold stated in --bar-levels\n
    --full                  Include the full model in the analysis\n
    --interval      | -i    The step size of the threshold. Default: 0.00005\n
    --lower         | -l    The starting p-value threshold. Default: 0.0001\n
    --no-regress            Do not perform the regression analysis and simply\n
                            output all PRS.\n
    --score                 Method to handle missing genotypes. By default, \n
                            final scores are averages of valid per-allele \n
                            scores with missing genotypes contribute an amount\n
                            proportional to imputed allele frequency. To throw\n
                            out missing observations instead (decreasing the\n
                            denominator in the final average when this happens),\n
                            use the 'no_mean_imputation' modifier. Alternatively,\n
                            you can use the 'center' modifier to shift all scores\n
                            to mean zero. \n
    --upper         | -u    The final p-value threshold. Default: 0.5\n
\nPRSlice:\n
    --prslice               Perform PRSlice where the whole genome is first cut\n
                            into bin size specified by this option. PRSice will\n
                            then be performed on each bin. Bins are then sorted\n
                            according to the their R2. PRSice is then performed\n
                            again to find the best bin combination.\n
                            This cannot be performed together with PRSet
\nTarget File:\n
    --binary-target         Indicate whether the target phenotype\n
                            is binary or not. Either T or F should be\n
                            provided where T represent a binary phenotype.\n
                            For multiple phenotypes, the input should be\n
                            separated by comma without space. Default: T\n
    --keep                  File containing the sample(s) to be extracted from\n
                            the target file. First column should be FID and\n
                            the second column should be IID. If --ignore-fid is\n
                            set, first column should be IID\n
                            Mutually exclusive from --remove\n
    --remove                File containing the sample(s) to be removed from\n
                            the target file. First column should be FID and\n
                            the second column should be IID. If --ignore-fid is\n
                            set, first column should be IID\n
                            Mutually exclusive from --keep\n
    --pheno-file    | -f    Phenotype file containing the phenotype(s).\n
                            First column must be FID of the samples and\n
                            the second column must be IID of the samples.\n
                            When --ignore-fid is set, first column must\n
                            be the IID of the samples.\n
                            Must contain a header if --pheno-col is\n
                            specified\n
    --pheno-col             Headers of phenotypes to be included from the\n
                            phenotype file\n
    --prevalence    | -k    Prevalence of all binary trait. If provided\n
                            will adjust the ascertainment bias of the R2.\n
                            Note that when multiple binary trait is found,\n
                            prevalence information must be provided for\n
                            all of them (Either adjust all binary traits,\n
                            or don't adjust at all)\n
    --nonfounders           Keep the nonfounders in the analysis\n
                            Note: They will still be excluded from LD calculation\n
    --target        | -t    Target genotype file. Currently support\n
                            both BGEN and binary PLINK format. For \n
                            multiple chromosome input, simply substitute\n
                            the chromosome number with #. PRSice will\n
                            automatically replace # with 1-22\n
    --type                  File type of the target file. Support bed \n
                            (binary plink) and bgen format. Default: bed\n
\nMisc:\n
    --all                   Output PRS for ALL threshold. WARNING: This\n
                            will generate a huge file\n
    --exclude               File contains SNPs to be excluded from \n
                            analysis\n
    --extract               File contains SNPs to be included in the \n
                            analysis\n
    --ignore-fid            Ignore FID for all input. When this is set,\n
                            first column of most file will be assume to\n
                            be IID instead of FID\n
    --logit_perm            When performing permutation, still use logistic\n
                            regression instead of linear regression. This\n
                            will substantially slow down PRSice\n
    --keep-ambig            Keep ambiguous SNPs. Only use this option\n
                            if you are certain that the base and target\n
                            has the same A1 and A2 alleles\n
    --out           | -o    Prefix for all file output\n
    --perm                  Number of permutation to perform. This will\n
                            generate the empirical p-value for the BEST\n
                            threshold\n
    --seed          | -s    Seed used for permutation. If not provided,\n
    --print-snp             system time will be used as seed. When same\n
                            seed and same input is provided, same result\n
                            should be generated\n
    --thread        | -n    Number of thread use\n
    --help          | -h    Display this help message\n"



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

- **--dir \<Directory to install packages\>**

  By specifing a directory using *--dir*, PRSice can automatically install all the required packages.
  Alternatively, you can install those packages manually. The required packages are:
  - *ggplot2* : for plotting
  - *data.table* : to increase speed of reading in files
  - *optparse* : for command line parsing


- **--perm**

  Number of permutation to perform. When this parameter is provided, permutation will be performed to obtain an empirical p-value for the **best threshold** only.

- **--help**

  Display the help messages
