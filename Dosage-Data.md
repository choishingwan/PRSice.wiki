# Dosage Data
1. [Supported Format](#supported-format)
2. [For Developers](#for-developers)

## Supported Format
Currently, we support the following formats
1. [Binary PLINK (SNP major)](https://www.cog-genomics.org/plink2)
2. [BGEN v1.2 or below](http://www.well.ox.ac.uk/~gav/bgen_format/)

## BGEN Format
We currently don't support BGEN v1.3 as we don't want to include the zstd library. 
When performing PRSice with BGEN format, we require the phenotype file, which can be of the BGEN sample format or just a normal text file. 
For text file, we will check if there is any header. If there is a phenotype column provided, we assume the phenotype file contains a header whereas when pheontype column isn't provided, we will check if the first line contain "FID" or "IID" in the front. If "FID" or "IID" was located, we will assume there is a header.

## For Developers
There are a large amount of dosage format available, which is impossible for us to support every single one of them. 
As such, we implemented PRSice in an object oriented way such that it should be easy for anyone to implement a model for their own dosage format. 

You will have to implement the initialization within the **genotypefactory.hpp** file and implement the dosage class similar to the following

```c++
 class Dosage: public Genotype
{
     public:
         Dosage();
         ~Dosage();
     private:
         std::vector<Sample> load_samples(bool ignore_fid);
         std::vector<SNP> load_snps();
         void cleanup();
         inline void read_genotype(uintptr_t* genotype, const uint32_t snp_index,
                 const std::string &file_name){ };
         void read_score( std::vector<std::vector<Sample_lite> > &current_prs_score,
                 size_t start_index, size_t end_bound);
 };
```

For details of what each functions perform, please refer to the BinaryPlink class. 
In the near future, when we have time, we might write a more detail document for the implementation of dosage data handling.
