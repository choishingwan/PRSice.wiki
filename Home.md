#PRSice: Polygenic Risk Score software
1. [What is PRSice?](#what-is-prsice)
2. [Support](#support)
3. [Citation](#citation)
4. [Authors](#authors)
5. [Acknowledgement](#acknowledgement)

##What is PRSice
PRSice (pronounced 'precise') is a software package for calculating, applying, evaluating and plotting the results of polygenic risk scores (PRS). PRSice can run at high-resolution to provide the best-fit PRS as well as provide results calculated at broad P-value thresholds, illustrating results corresponding to either (see below), can thin SNPs according to linkage disequilibrium and P-value ("clumping"), handles genotyped and imputed data, can calculate and incorporate ancestry-informative variables, and can be applied across multiple traits in a single run.

Based on a permutation study we estimate a significance threshold of P = 0.001 for high-resolution PRS analyses - the work on this is included in our [Bioinformatics paper](http://bioinformatics.oxfordjournals.org/content/31/9/1466.full) on PRSice.

##Support
This wiki should contain all the basic instruction for the use of PRSice. 
Shall you have any problems, please feel free to start an issue [here](https://github.com/choishingwan/PRSice/issues) or visit our [google group](https://groups.google.com/forum/#!forum/prsice)

##Citation
If you use PRSice, then please cite:
```
PRSice: Polygenic Risk Score software, Euesden, Lewis, O'Reilly, Bioinformatics (2015) 31 (9):1466-1468 
```

##Authors
For more details on the authors, see: 

- [Dr Jack Euesden](https://kclpure.kcl.ac.uk/portal/en/persons/jack-euesden(972d61b2-89c6-4777-8969-7d88b0c0ece5).html)

- [Professor Cathryn Lewis](http://www.kcl.ac.uk/lsm/research/divisions/gmm/departments/mmg/researchgroups/clewis/index.aspx)

- [Dr Paul O'Reilly](http://www.pauloreilly.info/)

The new version of PRSice has a dramatic speed-up (mainly due to C++ code), reduced storage requirements, and was written by:

- [Dr Shing Wan Choi](https://github.com/choishingwan)

##Acknowledgement
PRSice is a software package written in C++ (main) and R (plotting). 
The code for clumping is based on code by [Shaun Purcell](http://pngu.mgh.harvard.edu/~purcell/plink/) and [Christopher Chang](https://github.com/chrchang/plink-ng).
[Boost library](http://www.boost.org/) and [Eigen C++](eigen.tuxfamily.org) are also used. 