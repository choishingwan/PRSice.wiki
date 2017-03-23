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