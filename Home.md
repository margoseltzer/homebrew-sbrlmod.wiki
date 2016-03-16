# Welcome to the sbrlmod-brew wiki!

Scalable Bayesian Rule Lists is a machine learning algorithm for producing rule lists. A rule list (also called a decision list) consists of a sequence of "if-then" rules, and is a one-sided decision tree. The algorithm starts by calling a rule-mining method (arules) and then assembles the decision list from the rules. This code is designed for two-class decision problems only. 

The source code for scalable bayesian rule lists is available as a C-library, with or without R language bindings. There is a brew tap for easy installation on MacOS and a PPA for easy installation on Linux. If you want to download and install the library manually, it is available [here](https://github.com/margoseltzer/homebrew-sbrlmod/files/175070/sbrlmod-1.0.tar.gz).  The library depends on the GNU multiprecision library (GMP) and the GNU Scientific Library (gsl).

## R Language Bindings
Using the package from R requires two libraries. First, install the core C library as outlined below. Then download and install the R wrappers following the instructions in the distribution.

## Using apt-get to install the core C library on Linux

## Using brew to install the core C library on OSX
The following commands should download and install brew and all its dependencies:

    brew tap margoseltzer/sbrlmod
    brew install sbrlmod

At this point, you should find the a test program, `sbrlmod`, has been installed in `/usr/local/bin` and the library `libsbrlmod-VERSION.dylib` has been installed in `/usr/local/lib`.