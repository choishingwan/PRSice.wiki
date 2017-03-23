# NOTE: This page is under construction!

# Contents
1. [Disclaimer](#disclaimer)
1. [Preparation](#preparation)
  1. [Before you start](#before-you-start)
  2. [Required Input](#required-input)
    1. [Base file(s)](#base-files)
    2. [Target file](#target-file)
  3. [Quality Control](#quality-control)
    1. [Genome Build](#genome-build)
    2. [Target QC](#target-qc)
    3. [Reference Panel](#reference-panel)
2. 

# Disclaimer
This will be a very very long document. 
However, by going through this whole document, you will most likely be able to run the whole analysis without problem (I hope). 
So if you have time, do go over this step by step tutorial

# Preparation
In this chapter, we will go through a check list of what data you should provide for PRSice
##Before you start
Before you start, we need to make sure you have all the required files for PRSice to run:

1. **Are you using Linux / Mac or Windows?**
  - **Linux** You can download the binary file directly from [here](https://github.com/choishingwan/PRSice/releases)

  - **Mac** You can download the source code from [here](https://github.com/choishingwan/PRSice/releases)

  - **Windows** Sorry, we currently does not support windows. 

  > NOTE: If you are good with computer, e.g. know how to setup MinGW in windows, then in theory you can still use PRSice in windows. It is just that the setup is too complicated for us to cover it in the tutorial.

2. **Do you download the source code or binary file?**
  - **Binary File** - you don't have to do anything
  - **Source Code** - you will need to compile the executable following instructions [[here | Getting Started]]

  > NOTE: if you download the tar file, you can decompress it using *tar -xzvf PRSice.tar.gz*

3. **Do you have R installed?**

   You can find out by typing `R --version`. If you get the R messages, then you are good to go.
   > NOTE: If you don't want any plots, then you can directly use the PRSice executable instead of the Rscript as the Rscript is only for plotting.

## Required Input
Now you have make R and PRSice setup, you will need to check your input

First, we will start off with the command and as we go through the check list, we will append each additional option to the command
``` bash
Rscript PRSice.R \
--dir . \
--prsice PRSice
```
Here, we assume you are working in the directory which contain both the PRSice Rscript (PRSice.R) and the PRSice C++ executable (PRSice). The above command told the Rscript where the script are located. The **--dir** option is used such that any missing packages will be installed in the current directory.

### Base file(s)
1. **Read your base file, and record down the header of the base file, you must have the following columns for PRSice to work**
  1. **SNP ID** - This is required to match the base file to the target file and should be provided to the **--snp** option
  2. **P-value** - This is required for clumping and should be provided to the **--pvalue** option
  3. **Stat** - This is required for calculating the Polygenic Score and should be provided to the **--stat** option
  4. **Effect Allele** - This is required so that we can perform flipping. The column name should be provided to the **--A1** option
  5. **Chromosome** - This is required for PRSet and PRSlice but also for chromosome coding. Without this option, we won't be able to tell what are the chromosome codings. User should provide this information using the **--chr** option.
  6. *BP* - This is only required if PRSet or PRSlice is used as they provide information of the location of the SNP. It should be provided using the **--bp** option.

2. **Do you have multiple base files?**

  If you have multiple base files, it might be a good idea to use the **--index** option as this allow you to have slightly different header name for each case file. However, it does require all the base files have the same column position. 
  > NOTE: IMHO, it is usually better for you to run each base files separately. This not only allow you a bigger flexibility as to the base file formatting, it might also speed up the analysis as you can run multiple instance of PRSice in parallel. 

3. **Is your base file based on quantitative or case control study?**

  - **Quantitative** - Use **--beta T**
  - **Case Control** - Use **--beta F**

Now after performing the above checks, your command will become (Do replace anything within the [] to the appropriate information)

``` bash
Rscript PRSice.R \
--dir . \
--prsice PRSice \
--base [base file] \
--beta [T/F] \
--snp [Name of column containing the SNP id] \
--A1 [Name of column containing the effect allele] \
--stat [Name of column containing the statistics] \
--pvalue [Name of column containing the p-value]
```

if you have multiple base file (let's say 2), the command should be 

``` bash
Rscript PRSice.R \
--dir . \
--prsice PRSice \
--base [base file],[base file] \
--beta [T/F],[T/F] \
--snp [Index of column containing the SNP id] \
--A1 [Index of column containing the effect allele] \
--stat [Index of column containing the statistics] \
--pvalue [Index of column containing the p-value] \
--index
```

### Target file
1. **Do you have the PLINK binary files?**

  They should have a suffix of **.bed** **.bim** **.fam**

2. **Do you have per chromosome PLINK file or a single PLINK file?**

  If your PLINK files were separated into different chromosomes, then your input should replace the chromosome number with **#** in your input. So for example, if your file prefix are genotype_chr1, genotype_chr2 e.t.c., your input should be **--target genotype_chr#** (if chromosomes are coded as 1,2,3 in the base file) or **--target genotype_#** (if chromosomes are coded as chr1, chr2, chr3 in the base file).

3. **Do you want to use a separate phenotype file instead of the fam file of the target?**

  You can specify a separate phenotype file instead. This can be achieved by using the **--pheno-file** command. 
  The phenotype file must contain at least two fields:

  1. **Individual ID** This allow us to match the phenotype file to the target file 
  2. Any number phenotypes. We will ignores all NA for quantitative traits and all non 1/2 coding for case control

4. **Do you have multiple phenotypes to test for the target file?**

  If you have multiple target phenotypes to test, then you **MUST** provide the phenotype file, which should contain all the phenotype that you would like to test. In addition, you might also provide a vector indicating which column from the phenotype file that should be included using the **--pheno-col** option. 
  If **--pheno-col** isn't provided, we will include all phenotype from the phenotype file. 

  >NOTE: When multiple phenotypes are provided, the phenotype name will be appended to the PRSice output prefix. So for example, the base prsice file will become [Name].[Base Name].[Phenotype Name].prsice

5. **Do you have binary or quantitative phenotype(s)?**

  You will need to use the **--binary-target** option to tell PRSice whether binary or quantitative input is provided. So for example, if the first phenotype is binary and the second one is quantitative, you should set **--binary-target T,F**

6. **How many target samples do you have?**

  By default, PRSice calculate the LD from the target data when performing clumping. However, if you have a small target sample size (e.g. < 500), then it might be a good idea for you to provide a reference panel for the calculation of LD instead. You can specify the LD reference using **--ld**. 

## Quality Control
### Genome Build
One very common yet fatal mistake in bioinformatic analysis is that sometimes a different genome build might be used. Take human genome as an example, you can use hg18, hg19 or the latest GRCh38. If all the files are originate from the same build, then you should have no problem. However, more often than not, the files can be from different genome build. So it is important for you to check the genome build.

In PRSice, we have an internal check to ensure the information of the SNPs (e.g. location) should be consistent across different files (e.g. base file, target file and the LD reference). If you see error regarding mismatch SNPs when running PRSice, you might want to check if your files are from the same genome build. 
> TL;DR Check your genome build so that the coordinates of your SNPs match

### Target QC
1. **Minor Allele Frequency**
  
  You might want to filter rare SNPs from your analysis. Especially for LD calculation (e.g. for the reference panel if provided) as LD calculation can be inaccurate for rare SNPs.

2. **Individual Missingness**
 
  Individual with high missingness might cause problem with the PRS analysis. Take an extreme example where all SNPs from an individual is missing, then the PRS for this individual will always be 0, thus reducing the power of our analysis. Internally, we filter out samples with missingness more than 0.01 

3. **Genotyping Missingness**
 
  If there is a high level of genotyping missingness for a particular SNP, it might not be a good candidate for the calculation of PRS. Therefore we usually filter SNPs with genotype missingness more than 0.02

**Short summary**
 
You can perform the QC with (providing that you have plink installed)
```
plink --bfile <TARGET> \
--maf 0.05 \
--geno 0.02 \
--mind 0.01 \
--make-bed \
--hwe 1e-6 \
--out <TARGET>.qc
```

Where **--mind** is for individual missingness, **--geno** is for genotype missingness, **--maf** is for MAF filtering and **--hwe** is for filtering of Hardy Weinberg Equilibrium (Optional?). The output will be plink binary files with prefix of <TARGET>.qc

(In near future, we might implement the **--maf** and **--geno** options in PRSice.

### Reference Panel
1. **Do you have a large target data?**
   If your target data is small (e.g. less than 500), and your target are from a population represented by the reference panel (e.g. 1000 genome), then it might be a good idea to use the reference panel as that might provide better power in the calculation of the LD.

> NOTE: QC of the reference panel is the same as the target files. Please refer to the above section for information

   
