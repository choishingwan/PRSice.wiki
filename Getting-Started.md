# PRSice: Polygenic Risk Score software
PRSice (pronounced 'precise') is a software package for calculating, applying, evaluating and plotting the results of polygenic risk scores (PRS).
Features includes

1. Calculate PRS under large number of P-value thresholds
2. Identify best-fit PRS
3. Illustrate results of PRS thresholds and best fit PRS
4. Thin SNPs according to linkage disequilibrium and P-value ("clumping")
5. Handle Genotyped (PLINK binary) and imputed (Oxford bgen v1.2) data
6. Can incorporate covariates in calculation
7. Can be applied across multiple traits / gene sets in a single run
8. Calculate empirical p-value for the adjustment of multiple testing and overfitting

# Binary downloads
| Operating System | Link |
| -----------------|:----:|
| Linux 64-bit | [download](https://github.com/choishingwan/PRSice/releases/download/2.0.12.beta/PRSice_linux) |
| Linux 32-bit | download |
| OS X 64-bit | download |
*Note: We currently do not support windows.*

# Content
1. [Prerequisites](#prerequisites)
2. [Citation](#citation)
3. [Support](#support)
4. [Authors](#authors)
5. [Acknowledgement](#acknowledgement)


## Prerequisites

You will need [R](https://www.r-project.org/) for plotting the graphs. (We have tested on R 3.2.3+).

*NOTE: All required packages can be automatically downloaded by PRSice using the --dir <directory> option.*


## Citation
If you use PRSice, then please cite:
> PRSice: Polygenic Risk Score software, Euesden, Lewis, O'Reilly, Bioinformatics (2015) 31 (9):1466-1468

## Support
This wiki should contain all the basic instruction for the use of PRSice.
Shall you have any problems, please feel free to start an issue [here](https://github.com/choishingwan/PRSice/issues) or visit our [google group](https://groups.google.com/forum/#!forum/prsice)

## Authors
For more details on the authors, see:

- [Dr Jack Euesden](https://kclpure.kcl.ac.uk/portal/en/persons/jack-euesden(972d61b2-89c6-4777-8969-7d88b0c0ece5).html)

- [Professor Cathryn Lewis](http://www.kcl.ac.uk/lsm/research/divisions/gmm/departments/mmg/researchgroups/clewis/index.aspx)

- [Dr Paul O'Reilly](http://www.pauloreilly.info/)

The new version of PRSice has a dramatic speed-up (mainly due to C++ code), reduced storage requirements, and was written by:

- [Dr Shing Wan Choi](https://choishingwan.github.io)

## Acknowledgement
PRSice is a software package written in C++ (main) and R (plotting).
The code for clumping is based on code by [Shaun Purcell](http://research.mssm.edu/statgen/) and [Christopher Chang](https://www.cog-genomics.org/software).
[Boost library](http://www.boost.org/) and [Eigen C++](eigen.tuxfamily.org) are also used.
