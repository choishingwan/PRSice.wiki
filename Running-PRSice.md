# Contents
1. [Differences from previous version of PRSice](#comparing-with-previous-version)
2. [New Features](#new-features)
3. [Preparation](#preparation)
2. [Too long; Don't Read](#tldr)
  1. [Binary Traits](#binary-traits)
  2. [Quantitative Traits](#quantitative-traits)
3. [Input Data](#input-data)
  1. [Base Data set](#base-data-set)
  2. [Target Data set](#target-dataset)
  3. [PRSice Executable File](#prsice-executable-file)
4. [Outputs](#outputs)
  1. [Figures](#figures)
  2. [PRS model-fit](#prs-model-fit)
  3. [Scores for each Individual](#scores-for-each-individual)

# Differences from previous version
We have completely overhaul the code of PRSice and there are some important differences when
compared to previous version:

1. Parameter now starts with `--` or `-`. e.g. previous you can specify the base file as `base base_file`, now you will have to write `--base base_file` instead.
2. `.` in parameters are changed to `-` instead. e.g. `binary.target` becomes `binary-target`
3. Parameters that take only a single **T** or **F** is now treated as a flag. For example, *fastscore T* is now replaced by *--fastscore*, where the use of *--fastscore* will set fastscore to T. Some other examples includes *--beta* and *--all*.
4. We have not implemented the PCA/MDS function
5. We do not support non-binary plink files (e.g. ped, map). *IMHO, you should always use the binary files*

  > NOTE: A simple, *plink --file PREFIX --make-bed --out PREFIX* using plink should give you the binary files

6. We now support the [bgen v1.2](http://www.well.ox.ac.uk/~gav/bgen_format/) format. You just need to add *--type bgen* to your command
7. We now follow the default of PLINK. All file should contain both `FID` and `IID` information. You can return to the behaviour of old PRSice using the *--ignore-fid* option.
8. Allow for *--keep* or *--remove* of samples directly. You can also select samples on the LD reference file by using *--keep-ld* or *--remove-ld*
9. Also allow for *--exclude* or *--extract* to select SNPs directly
10. Some parameter's name was changed. i.e. *covary*, *user.covariate.file*, *covariates* are now replaced by *--cov-file* *--cov-col*. *pheno.header* is replaced by *--pheno-col*
11. We currently filter out the Sex chromosome from the analysis due to the added complexity of handling haploid chromosomes
12. We no longer support multiple base input. You can use simple bash script to achieve the same results. This allow a better organization of the PRSice code.

> For example, you can do
```
for i in {"Base_1" "Base_2"};
do
  RScript PRSice.R --prsice PRSice --base ${i} --out ${i}.out --target ${target}
done
```
> to automatically run all base analysis

13. The list of SNPs used for the construction of the best PRS can be obtained using *--print-snp*
14. Empirical p-value, accounting for multiple testing and over-fitting, can be obtained using *--perm*
15. Ascertainment bias can now be adjusted using *--prevalence** option
16. A extra quantile containing specific samples can be formed using *--quant-extract*

# Preparation
To perform PRSice, you will need
## Input
- PRSice.R file: A wrapper for the PRSice binary and for plotting
- PRSice binary file: Perform all analysis except plotting
- Base data set: GWAS summary results, which the PRS is based on
- Target data set: Raw genotype data of "target phenotype". Can be in the form of  [PLINK binary](https://www.cog-genomics.org/plink2/formats#bed) or [BGEN](http://www.well.ox.ac.uk/~gav/bgen_format/)

## Outputs
- Figures illustrating the model fit of the PRS analyses
- Data on the model-fit of the PRS analyses
- PRS for each individual in the target data (for best-fit PRS as default)

# Running PRSice
In most case, you can simply run PRSice using the following command, assuming your
PRSice binary is located in `($HOME)/PRSice/bin/` and you are working in `($HOME)/PRSice`

## Binary Trait
For binary traits, you can use the following command
``` bash
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice \
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--thread 1 \
--full \
<b>--stat OR</b> \
<b>--binary-target T</b>
```
## Quantitative Trait
For quantitative traits, you can use
``` bash
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice \
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--thread 1 \
--full \
<b>--stat BETA</b> \
<b>--binary-target F</b>
```

>Note: The default of PRSice is based on the header of your base file:
> 1. When *BETA* (case insensitive) is found in the header and *--stat* was not provided, *--beta* will be added to your command.
and if *--binary-target* was not provided, *--binary-target F* will be added to your command
> 2. When *OR* (case insensitive) is found in the header and *--binary-target* was not provided, *--binary-target T* will be added to your command

# Input Data
## Base Data set
Base (i.e. GWAS) data must be provided as a whitespace delimited file containing association analysis results for SNPs on the base phenotype.
If you are using output from PLINK, then please make sure there is a column for the effect allele (A1) and specify it with `--A1` option.
On the other hand, if you are using another form of output, then you can provide the column headers using the `--chr`, `--A1`, `--A2`, `--stat`, `--snp`, `--bp`, `--se`, `--pvalue` options (or else change the headers in the file directly).
For PRSice to run, the base file must contain the effect allele (--A1), effect size estimates (--stat), p-value for association (--pvalue), and the snp id (--snp).

If the input file does not contain the column header, then you can specify the column using their index (start counting from 0) with the `--index` flag.

e.g. if the first column of the file contains the p-value information, you can use:
``
--pvalue 0 --index
``

Below is an example input file:

|SNP|CHR|BP|A1|A2|OR|SE|P
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|rs3094315|1|752566|A|G|0.9912|0.0229|0.7009|
|rs3131972|1|752721|A|G|1.007|0.0228|0.769|
|rs3131971|1|752894|T|C|1.003|0.0232|0.8962|

and the parameters can either be

``
--snp SNP --chr CHR --bp BP --A1 A1 --A2 A2 --stat OR --se SE --pvalue P
``

or

``
--snp 0 --chr 1 --bp 2 --A1 3 --A2 4 --stat 5 --se 6 --pvalue 7 --index
``

*Note: PRSice currently only supports autosomal SNPs.*

Strand flips are automatically detected and accounted for

## Target Data set
The target data set must be supplied in PLINK binary format, with the extensions .bed .bim .fam - where bed contains compressed genotype data. Missing phenotype data can be coded as NA, or -9 for binary traits and NA for quantitative traits.

>NOTE: -9 will NOT be considered as missing for quantitative traits

## PRSice Executable File
You must provide the path to the PRSice executable file.


# Outputs
## Figures
* A bar plot [Name]\_BARPLOT\_[date].png , where [date] is today’s date and [Name] is the output name specified using `--output`, is generated, displaying the model fit of the PRS at different broad P-value threshold.
* A high-resolution plot named [Name]\_HIGH-RES_PLOT\_[date].png , where [date] is today’s date, displaying the model fit of PRS calculated at a large number Pvalue thresholds. A green line connects points showing the model fit at the broad
P-value thresholds used in the corresponding bar plot.
* Quantile plots may also be optionally drawn to illustrate the effect of increasing score on predicted risk of phenotype. These will be named [Name]\_QUANTILES\_PLOT.png; To output the quantile plot, please use the `--quantile [number of quantile]` option.

## PRS model-fit
A file containing the PRS model fit across thresholds is named [Name].prsice; this is stored as
Threshold, R2, P-value, Coefficient, Number of SNPs at this threshold

## Scores for each individual
A file containing PRS for each individual at the best-fit PRS named

[Name].best;

[Name].all.score (if `--all` is used);

Please note, if `--all options is used, the PRS for each individual at all threshold will be given.
In the event where the target sample size is large and a lot of threshold are tested, this file can be large.

*Note: PRSice also supports multiple phenotypes for target data. For more details on the options used to implement this, see [[here|Detail on command line options]].*
