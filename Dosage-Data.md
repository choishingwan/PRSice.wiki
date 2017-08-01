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
For text file, we will check if there is any header. If there is a phenotype column provided, we assume the phenotype file contains a header whereas when pheontype column isn't provided, we will check if the first line contain `FID` or `IID` in the front. If `FID` or `IID` was located, we will assume there is a header.

## For Developers
There are a large amount of dosage format available, which is impossible for us to support every single one of them. 
As such, we implemented PRSice in an object oriented way such that it should be easy for anyone to implement a model for their own dosage format. 

There are a few steps to include your own format
1. In the **supported_types** variable of **inc/commander.hpp** file, add in a token for your own format e.g.
    
    `std::vector<std::string> supported_types = {"bed", "ped", "bgen", "something"};`
2. In the **inc/genotypefactory.hpp** file, you need to do the followings:
    - add in your file type token to the **file_type** variable with a unique int behind
        i.e. 

        `std::unordered_map<std::string, int> file_type { { "bed", 0 }, { "ped", 1 }, { "bgen", 2 }, {"something", 3} };`
    - add in the class switch to call your own class constructor
        i.e. 

        ````
        switch (code)
            {
                case 2:
                    fprintf(stderr, "(bgen)\n");
                    if(commander.pheno_file().empty() && !commander.no_regress())
                    {
                        throw std::runtime_error("ERROR: You must provide a phenotype file for bgen format!\n");
                    }

                    return new BinaryGen(prefix,
                            commander.pheno_file(),
                            commander.has_pheno_col(),
                            commander.remove_sample_file(),
                            commander.keep_sample_file(),
                            commander.ignore_fid(), commander.num_auto(),
                            commander.no_x(), commander.no_y(),
                            commander.no_xy(), commander.no_mt(),
                            commander.thread(), verbose);
                case 3:

                    return new Something(prefix,
                            commander.pheno_file(),
                            commander.has_pheno_col(),
                            commander.remove_sample_file(),
                            commander.keep_sample_file(),
                            commander.ignore_fid(), commander.num_auto(),
                            commander.no_x(), commander.no_y(),
                            commander.no_xy(), commander.no_mt(),
                            commander.thread(), verbose);
                default:
                case 0:
                    fprintf(stderr, "(bed)\n");
                    return new BinaryPlink(prefix,
                            commander.remove_sample_file(),
                            commander.keep_sample_file(),
                            commander.ignore_fid(), commander.num_auto(),
                            commander.no_x(), commander.no_y(),
                            commander.no_xy(), commander.no_mt(),
                            commander.thread(), verbose);

            }
        ````        

3. Implement your own class. Please refer to **template/dosagetemplate.h** and **template/dosagetemplate.cpp** for detail instructions. 