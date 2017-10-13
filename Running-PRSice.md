# Contents
1. [Differences from previous version of PRSice](#comparing-with-previous-version)
2. [New Features](#new-features)
3. [Preparation](#preparation)
  1. [Binary Traits](#binary-traits)
  2. [Quantitative Traits](#quantitative-traits)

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

## Binary Traits
For binary traits, you can use the following command
<pre>
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice \
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--thread 1 \
--full \
<b>--stat OR</b> \
<b>--binary-target T</b>
</pre>

## Quantitative Traits
For quantitative traits, you can use
<pre>
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice \
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--thread 1 \
--full \
<b>--stat BETA</b> \
<b>--binary-target F</b>
</pre>

>Note: The default of PRSice is based on the header of your base file:
> 1. When *BETA* (case insensitive) is found in the header and *--stat* was not provided, *--beta* will be added to your command.
and if *--binary-target* was not provided, *--binary-target F* will be added to your command
> 2. When *OR* (case insensitive) is found in the header and *--binary-target* was not provided, *--binary-target T* will be added to your command
> Most importantly, PRSice will detail all effective option in its log file where you can simply copy and paste it to get the same output
