#Contents
1. [Introduction](#introduction)
2. [Tutorial](#tutorial)

#Introduction
Another new feature of PRSice is PRSlice, which perform partitioning of the genome when performing the PRS analysis

#Tutorial
Running PRSlice is very simple. All you need to do is to provide an additional parameter **--prslice**.

For example, using the binary trait toy data, we can run PRSlice with a 5MB window size using the following command
``` bash
Rscript PRSice.R --dir . \
--prsice ./bin/PRSice
--base TOY_BASE_GWAS.assoc \
--target TOY_TARGET_DATA \
--target_is_binary T \
--thread 1 \
--full \
<pre>
<b>--prslice 5000</b> \
</pre>
--fastscore 
```