To create a Singular Debian package proceed as follows. This instruction was tested with version `3.1.3.sw`. Replace this in the following by the current version string. We assume that you followed the [instructions to compile Singular](Installation from GitHub on Debian).

1. Install the necessary packages:
   * `sudo apt-get install devscripts`
   * `sudo apt-get install dist`

2. Create the source tar-file, name properly and unpack:
   * `cd $HOME/git/Singular4/Sources`
   * `make dist`
   * `mv singular-3.1.3.sw.tar.gz singular_3.1.3.sw.orig.tar.gz`
   * `tar xzvf singular_3.1.3.sw.orig.tar.gz`

3. Build the package:
   * `cd singular-3.1.3.sw`
   * `debuild -us -uc`
