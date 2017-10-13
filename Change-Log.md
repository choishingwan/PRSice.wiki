
# Content
1. [Differences from previous version of PRSice](#comparing-with-previous-version)
2. [New Features](#new-features)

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


# 27/02/2016
* Add in sex chromosome check - Currently will filter the sex chromosome to avoid complication.

# 24/02/2016
## **Major Update**
* Update the LD calculation method - Now use Maximum Likelihood, similar to what PLINK does
* Update all parameters. Replace all **_** with **-** (to save a key stroke)
* Implemented 3 additional functions
    * **--print-snp** To print all the SNPs use for calculating the best PRS score
    * **--perm** Allow permutation analysis for the best threshold. Will provide empirical p-value
    * **--ignore-fid** Some users asked whether they can use proper plink format. In response to that, we now follow the PLINK format, requiring the phenotype file and covariate file to include the **FID** column. To return to previous PRSice's behavior, one can set the **--ignore-fid** flag

# 24/01/2016
* Update Covariate handling. Will now remove samples with invalid covariate instead of setting them to 0
* Exclude samples without covariate information from the analysis

# 20/11/2016
* PRSice no longer depends on PLINK
* PRSice will not produce a large amount of intermediate files and should therefore run faster
* PRSet function is added
* PRSlice function is added
* PRSice now also provide the coeffcient in the output
