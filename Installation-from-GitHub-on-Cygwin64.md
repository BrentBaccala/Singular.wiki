Latest Singular release 4.0.2 is available as package on both 32 bit and 64 bit Cygwin.

https://cygwin.com/ml/cygwin-announce/2015-05/msg00041.html

Also available at that date were:

* 4ti2-1.6.2-1
* cddlib-094g-1
* ntl-8.1.2-1
* flint-2.4.5-1
* surf-1.0.6-1 

---------------- old info ---------------------------------

This page describes the installation of Singular from the latest sources from GitHub on Windows 64-bit systems using Cygwin64.

Use this if you need a feature introduced after the last release or if you want to develop for Singular.

This version of the instructions was tested on Windows 7 with Singular 4.

1. Run `setup-x86_64.exe` and install (in addition to the standard selection) the following packages (you will be asked to resolve dependencies, answer yes):

   a. Tools used to download Singular and other packages:

      `git`, `wget`

   b. Tools necessary to compile Singular:

      `gcc-core`, `gcc-g++`, `automake`, `make`, `libtool`, `libreadline7`, `libreadline-devel`

   c. Scientific libraries used by Singular:

      `libgmp-devel`, `libmpfr-devel`, `mpfr`

2. Clone Singular from the git repository:

   Create a directory for the Singular binaries we use here Singular4 in your home directory:
   * `cd /home`
   * `mkdir Singular4`

   Create a directory for the Singular sources and a temporary directory for third party libraries we use here /home/git/Singular4 and /home/tmp:
   * `mkdir tmp`
   * `mkdir git`
   * `cd git`
   * `mkdir Singular4`
   * `cd Singular4`

   Download Singular from the git repository:
   * `git clone https://github.com/Singular/Sources.git`

   If you want to update to the latest version in the future use `git pull` and do step 6 (compiling Singular) again.

   Although you can now compile Singular, we strongly recommend to install some more scientific packages (otherwise some features will not be available).
   
3. Install the static version of GMP:

   * wget https://gmplib.org/download/gmp/gmp-6.0.0a.tar.xz
   * tar xf gmp-6.0.0a.tar.xz
   * cd gmp-6.0.0
   * ./configure --prefix=/usr --disable-shared
   * make && make install

4. Install the static version of readline:

   * wget http://ftp.gnu.org/gnu/readline/readline-6.3.tar.gz
   * tar xf readline-6.3.tar.gz
   * cd readline-6.3
   * ./configure --prefix=/usr --disable-shared
   * make && make install

5  Download NTL:
   * `mkdir ntl`
   * `cd ntl`
   * `wget http://www.shoup.net/ntl/ntl-6.0.0.tar.gz`
   * `tar -xvf ntl-6.0.0.tar.gz`
   * `cd ntl-6.0.0`
   * `cd src`

   Compile NTL and install into the folder tmp in your home directory:
   * `./configure DEF_PREFIX=/home/tmp NTL_GMP_LIP=on`
   * `make`
   * `make install`
  
   Return to the folder Singular4
   * `cd ../../../`

6. Install CDDLIB:

   Download CDDLIB:
   * `mkdir cddlib`
   * `cd cddlib`
   * `wget ftp://ftp.ifor.math.ethz.ch/pub/fukuda/cdd/cddlib-094g.tar.gz`
   * `tar -xvf cddlib-094g.tar.gz`
   * `cd cddlib-094g`

   Compile cddlib and install into the folder tmp in your home directory:
   * `./configure --prefix=/home/tmp`
   * `make -j 2`
   * `make install`

   Return to the folder Singular4:
   * `cd ../../`

7. Install FLINT:

   Create a directory and download FLINT:
   * `mkdir flint`
   * `cd flint`
   * `git clone git://github.com/wbhart/flint2.git flint2`
   * `cd flint2`

   Compile flint and install into the folder tmp in your home directory
   * `./configure --with-gmp=/usr --prefix=/home/tmp --disable-shared --with-mpfr=/usr`
   * `make -j 2`
   * `make install`

   Return to the folder Singular4
   * `cd ../../`

8. Download and install 4ti2 (used by some Singular commands for lattice computations):

   Create a directory and download 4ti2:
   * `mkdir 4ti2`
   * `cd 4ti2`
   * `wget http://www.4ti2.de/version_1.6/4ti2-1.6.tar.gz`
   * `tar xvfz 4ti2-1.6.tar.gz`
   * `cd 4ti2-1.6`

   Compile 4ti2:
   * `./configure`
   * `make`
   * `make install` (requires root permissions, if you don't have ask your administrator to install 4ti2)

   Return to the folder Singular4:
   * `cd ../../`

9. Compile Singular:

  We specify the location of NTL, FLINT and the location to install the Singular binaries.
   * `cd Sources`
   * `./autogen.sh`
   * `./configure --without-python --with-ntl=/home/tmp --with-flint=/home/tmp --prefix=/home/Singular4`
   * `make -j 2`
   * `make install`

10. Run the Singular binary
  (this should now be located in the folder Singular4 in your home directory):
   * `cd /home`
   * `./Singular4/bin/Singular`





