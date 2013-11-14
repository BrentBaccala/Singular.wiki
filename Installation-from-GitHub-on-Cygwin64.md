This page describes the installation of Singular from the latest sources from GitHub on Windows 64-bit systems using Cygwin64.

Use this if you need a feature introduced after the last relaese or if you want to develop for Singular.

This version of the instructions was tested on Windows 7 with Singular 4.

1. Run `setup-x86_64.exe` and install (in addition to the standard selection) the following packages (you will be asked to resolve dependencies, answer yes):

   a. Tools used to download Singular and other packages:
      * `git`
      * `wget`

   b. Tools necessary to compile Singular:
      * `gcc-core`
      * `gcc-g++`
      * `automake`
      * `make`
      * `libtool`
      * `libreadline7`

   c. Scientific libraries used by Singular
      * `libgmp-devel`
      * `libmpfr-devel`
      * `mpfr`

   
   