# Content
1. [Differences from previous version of PRSice](#comparing-with-previous-version)
2. [New Features](#new-features)
3. [Depreciated Features](#depreciated-features)
4. [Update Log](#update-log)

# Differences from previous version
We have completely overhaul the code of PRSice and there are some important differences when
compared to previous version:

1. Parameter now starts with `--` or `-`. e.g. previous you can specify the base file as `base base_file`, now you will have to write `--base base_file` instead.
2. `.` in parameters are changed to `-` instead. e.g. `binary.target` becomes `binary-target`
3. Parameters that take only a single **T** or **F** is now treated as a flag. For example, *fastscore T* is now replaced by *--fastscore*, where the use of *--fastscore* will set fastscore to T. Some other examples includes *--beta* and *--all-score*.
4. We now follow the default of PLINK. All file should contain both `FID` and `IID` information. You can return to the behaviour of old PRSice using the *--ignore-fid* option.
5. Some parameter's name was changed. i.e. *covary*, *user.covariate.file*, *covariates* are now replaced by *--cov-file* *--cov-col*. *pheno.header* is replaced by *--pheno-col*
6. We currently filter out the Sex chromosome from the analysis due to the added complexity of handling haploid chromosomes


# New Features

1. PRSet - Pathway / Gene Set based PRS analysis tool
2. We now support the [bgen v1.2](http://www.well.ox.ac.uk/~gav/bgen_format/) format. You just need to add *--type bgen* to your command
3. Allow for *--keep* or *--remove* of samples directly. You can also select samples on the LD reference file by using *--ld-keep* or *--ld-remove*
4. Also allow for *--exclude* or *--extract* to select SNPs directly
5. The list of SNPs used for the construction of the best PRS can be obtained using *--print-snp*
6. Empirical p-value, accounting for multiple testing and over-fitting, can be obtained using *--perm*
7. Ascertainment bias can now be adjusted using *--prevalence* option
8. A extra quantile containing specific samples can be formed using *--quant-extract* (Only possible for quantitative traits and/or for cross trait analysis)
9. More flexible file input (specify different column names for base file)
10. Allow specification of different genetic models (v2.0.14.beta) 
11. Allow direct SNP filtering of target data (v2.1.0.beta)
12. Allow different PRS to be calculated (v2.1.0.beta)
13. Directly read in GZ base files (v2.1.0.beta)

# Depreciated Features

1. PCA/MDS calculation 
   - Please use flashPCA or PLINK to generate the required PCs as of now
2 Supports of non-binary plink files (e.g. ped, map). *IMHO, you should always use the binary files*

  > NOTE: A simple, *plink --file PREFIX --make-bed --out PREFIX* using plink should give you the binary files

3. We no longer support multiple base input. You can use simple bash script to achieve the same results. This allow a better organization of the PRSice code.

> For example, you can do
```
for i in {"Base_1" "Base_2"};
do
  RScript PRSice.R --prsice PRSice --base ${i} --out ${i}.out --target ${target}
done
```
> to automatically run all base analysis

4. We did not implemented summary statistic base PRS analysis. You can simply use the **gtx** library from R to do that
5. No longer support pruning
6. Did not implement the *mend.score* feature

# Update Log
## 19/1/2018
* Released v2.1.0.beta, the first major update of PRSice
* Add in SNP filtering function
* Can now read gz base file
* Allow different type of PRS to be calculated
* Replace clumping algorithm by the PLINK clumping algorithm to avoid random glibc error caused by memory problem
* Rename some parameters

## 27/10/2017
* Released v2.0.14.beta
* Now include support for multiple different genetic model
* Clean most unused function from PRSice - should be easier to compile
* Can now run even if user cannot install *ggplot2* and *data.table*
  * will use base functions
* Did not manage to implement support for *--no-regress* + *--cov-file*
* Milestone for official release:
  - Support of sex chromosomes
  - PRSlice
  - Target file filtering (allow different order of operation?)
    - Definitely won't include anything that requires pruning (e.g. relatedness check)
  - Support for *--no-regress* + *--cov-file*
    - What's with the popularity of *--no-regress*???

## 24/10/2017
* Continue update of the WIKI
* Deleted all release before v2.0.12.beta as they are buggy
* v2.0.14.beta should be coming
  - will include support for multiple different genetic model
  - Hopefully also include support for adjusted PRS when *--no-regress* and *--cov-file* are used (by regressing out the covariates from the PRS)
  - Heatmap for multiple target phenotype and/or PRSet?
* We will wait until the following are completed before an official release:
  - Support of sex chromosomes (perhaps the most difficult? The among of codes required...)
  - PRSlice? (Only if I really have time)
  - Target file filtering (Now, talk about the order of operation...)

## 27/02/2016
* Add in sex chromosome check - Currently will filter the sex chromosome to avoid complication.

## 24/02/2016
### **Major Update**
* Update the LD calculation method - Now use Maximum Likelihood, similar to what PLINK does
* Update all parameters. Replace all **_** with **-** (to save a key stroke)
* Implemented 3 additional functions
    * **--print-snp** To print all the SNPs use for calculating the best PRS score
    * **--perm** Allow permutation analysis for the best threshold. Will provide empirical p-value
    * **--ignore-fid** Some users asked whether they can use proper plink format. In response to that, we now follow the PLINK format, requiring the phenotype file and covariate file to include the **FID** column. To return to previous PRSice's behavior, one can set the **--ignore-fid** flag

## 24/01/2016
* Update Covariate handling. Will now remove samples with invalid covariate instead of setting them to 0
* Exclude samples without covariate information from the analysis

## 20/11/2016
* PRSice no longer depends on PLINK
* PRSice will not produce a large amount of intermediate files and should therefore run faster
* PRSet function is added
* PRSlice function is added
* PRSice now also provide the coeffcient in the output