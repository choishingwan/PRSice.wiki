# Content [![Build Status](https://travis-ci.org/choishingwan/PRSice.svg?branch=beta_testing)](https://travis-ci.org/choishingwan/PRSice)
1. [Development Decisions](#development-decisions)

1. [Prerequisites](#prerequisites)
2. [Getting Binaries](#getting-binaries)
3. [Building](#building)

# Development Decisions
Here outline some of our decisions during the development of PRSice

1. While it is straightforward to support BGEN v1.3, we on purposely disabled its support to avoid the inclusion of the zstd library. This is because
   1. UKBB is v1.2
   2. I am not familiar with the licensing of zstd library

## Prerequisites
For the C++ executable
1. GCC version 4.8.1 or higher
2. CMake version 3.1 or higher (Optional)

*Note: The Boost and Eigen C++ libraries are included in the source code.*

For plotting, you will require

1. R
2. ggplot2
3. data.table
4. optparse

*NOTE: If you provide the --dir <directory> option, the Rscript will try to install the required packages in <director> automatically, providing that you've got the internet access*

## Getting Binaries
The easiest way to use PRSice will be to download the binary file from [here](https://github.com/choishingwan/PRSice/releases/)

## Building
You only need to build the c++ binary file

###Unix/Linux/Mac
If you have **cmake** version 3.1 or higher:
```bash
git clone https://github.com/choishingwan/PRSice.git
cd PRSice
git checkout beta_testing
mkdir build
cd build
cmake ../
make
```
And the binary will be located under *PRSice/bin/*

If you don't have **cmake**, you can run

## Mac
```bash
git clone https://github.com/choishingwan/PRSice.git
git checkout beta_testing
cd PRSice
g++ -Wall -Wno-c++11-narrowing -lz  -std=c++11 -I inc/ -isystem lib/ -pthread src*.c* -o PRSice
```
and the binary will be located under *PRSice/*

## Linux
```bash
git clone https://github.com/choishingwan/PRSice.git
git checkout beta_testing
cd PRSice
g++ -Wall -std=c++11 -lz -I inc/ -isystem lib/ -pthread src*.c* -o PRSice
```

> Note: Because of the inclusion of bgen_lib, we also need the zlib installed, which is linked to our program using -lz. It should come with most Linux distribution and mac. If not, you can install it from [here](https://zlib.net/)

### Windows
Currently not supported