# Welcome to the sbrlmod-brew wiki!

The source code for scalable bayesian rule lists is available as a C-library, with or without R language bindings. There is a brew tap for easy installation on MacOS and a PPA for easy installation on Linux. If you want to download and install the library manually, it is available [here](https://github.com/margoseltzer/homebrew-sbrlmod/files/175070/sbrlmod-1.0.tar.gz).  The library depends on the GNU multiprecision library (GMP) and the GNU Scientific Library (gsl).

## Using brew to install on OSX
The following commands should download and install brew and all its dependencies:

    brew tap margoseltzer/sbrlmod
    brew install sbrlmod

At this point, you should find the a test program, `sbrlmod`, has been installed in `/usr/local/bin` and the library `libsbrlmod-VERSION.dylib` has been installed in `/usr/local/lib`.