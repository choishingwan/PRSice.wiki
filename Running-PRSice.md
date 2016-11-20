#Contents
1. [Comparing with previous version](#comparing-with-previous-version)
1. [Binary Traits](#binary-traits)
2. [Quantitative Traits](#quantitative-traits)

##Comparing with previous version
We have updated the code of PRSice. Here are a list of important changes when compared to previous version:

1. Parameter now starts with `--` or `-`. e.g. previous you can specify the base file as `base base_file`, now you will have to write `--base base_file` instead.
2. `.` in parameters are changed to `_` instead. e.g. `binary.target` becomes `binary_target`
3. We have not implemented the PCA/MDS function

##Binary Traits
For the impatience:
###TL;DR
Assume your PRSice binary is located in `($HOME)/PRSice/bin/` and you are working in `($HOME)/PRSice`
``` bash
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--target_is_binary T \
--thread 1 \
--full \
--fastscore 
```

##Quantitative Traits
For the impatience:
###TL;DR
Assume your PRSice binary is located in `($HOME)/PRSice/bin/` and you are working in `($HOME)/PRSice`
``` bash
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--pheno_file TOY_TARGET_QUANTITATIVE.pheno \
--target_is_binary F \
--thread 1 \
--full \
--fastscore 
```
