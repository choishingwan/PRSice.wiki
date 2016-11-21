A new feature of PRSice is the ability to perform set base/pathway based analysis. This new feature is called PRSet.
# Contents
1. [Too Long Don't Read](#tl;dr)
  1. [With MSigDB data](#with-msigdb-data)
  2. [With Bed files](#with-bed-files)
2. [Step by Step Tutorial](#tutorial)
  1. [Input Data](#input-data)
    1. [MSigDB](#msigdb)
    2. [Gene GTF](#gene-gtf)
    3. [Bed Files](#bed-file)
  2. [Options](#options)
  3. [Output Data](#output-data)


#Tl;DR
For the impatience
## With MSigDB data
Assume your PRSice binary is located in ($HOME)/PRSice/bin/ and you are working in ($HOME)/PRSice, with the msigdb file (set.txt) downloaded from [here](http://software.broadinstitute.org/gsea/msigdb/) and a gene gtf file (gene.gtf) from [Ensemble](http://www.ensembl.org/index.html)

<pre>
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--target_is_binary T \
--thread 1 \
--full \
<b>--gtf gene.gtf </b> \
<b>--msigdb set.txt</b> \
--fastscore 
</pre>

## With Bed Files
Assume your PRSice binary is located in ($HOME)/PRSice/bin/ and you are working in ($HOME)/PRSice, with bed files A.bed and B.bed

<pre>
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--target_is_binary T \
--thread 1 \
--full \
<b>--bed A.bed,B.bed</b> \
--fastscore 
</pre>

#Tutorial
Here, we will focus on the msigdb scenario as we believe that should be the most common use case. 
