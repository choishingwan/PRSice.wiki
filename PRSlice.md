# Contents
1. [Introduction](#introduction)
2. [Tutorial](#tutorial)

*WARNING: No one has test run this feature yet* 

**Currently this is awaiting for re-implementation so this will not work**

# Introduction
Another new feature of PRSice is PRSlice, which perform partitioning of the genome when performing the PRS analysis

# Tutorial
Running PRSlice is very simple. All you need to do is to provide an additional parameter **--prslice**.

For example, using the binary trait toy data, we can run PRSlice with a 5MB window size using the following command

<pre>
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice \
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--binary-target T \
--thread 1 \
--full \
<b>--prslice 5000</b> \
--fastscore 
</pre>

Three output files will be generated:

1. [Name].[Base Name].best

  This file contain the PRS score for each individual at the best PRSlice threshold

2. [Name].[Base Name].prslice

  This file provide the full PRSlice result and should come with 5 fields:
  1. **Num_Windows** Number of sliced window included in the model
  2. **R2** The R2 of the model
  3. **Coefficient** The coefficient of the model
  4. **P** The P-value of the model 
  5. **Num_SNP** Total number of SNPs included in the model

3. [Name].[Base Name].window

  This file provide the best **PRSice** threshold information for each individual windows and should contain 5 fields 

  1. **Window** The name of the window (should be a composition of CHR:Start-End)
  2. **R2** The R2 of the model
  3. **Coefficient** The coefficient of the model
  4. **P** The P-value of the model 
  5. **Num_SNP** Total number of SNPs included in the model