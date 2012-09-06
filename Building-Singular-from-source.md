# Build the development branch of Singular as follows:

1. get the sources with `git clone -b spielwiese git://github.com/Singular/Sources.git <directory_name>`
1. `cd <directory_name_from_above>`
1. run `./autogen.sh` (formerly known as `./for_Hans_with_love.sh`) from the root directory
1. run `./configure`
1. `make` (or `make -jN` where N is the number of the your CPU cores + 1) 
  * NOTE: using `make install` instead is **not** recommended yet, but fill free to test it.

### Build problems within `Singular/` directory

* NOTE: the directory has not been migrated to automake yet and contains at the moment only a very simple _static_ makefile. 
  
  1. if `make` process stops here saying that `feOpt.inc` is missing - please, simply run the same make command _again_.

# Test the Spielwiese Singular as follows:

* `make check` will build and run simple unit-tests in omalloc/, libpolys/, kernel/ and Singular/ 
* the test-suites from Tst/ can be run, for example, as follows:
  1. `cd Tst/`
  1. `ln -s ../Singular/LIB`
  1. `ln -s ../Singular/Singular`
  1. `ln -s ../Singular/Singularg`
  1. `ln -s ../libpolys/polys/.libs MOD`
  1. after the above symbolic-linking one can simply run `./regress.cmd something.{lst,tst}`, where .lst files are just lists of tests, which are .tst files

# Build the legacy Singular as follows:

1. get the sources with `git clone -b trunk git://github.com/Singular2/Sources.git <directory_name>`
1. `cd <directory_name_from_above>`
1. run `./configure` from the root directory
1. `make install` (or `make -jN install`, where N as above), and _yes_ it should really be `install`!
1. everything will be put to the newly created directory "$Architecture-$OS/" (e.g. x86_64-Linux, ix86-Linux etc.)


# What to look for?

1. we would like to start with the very basic Singular functionality, e.g. Tst/Old/*.tst
1. we are looking for broken features and need tests in order to check the correctness of our fixes
1. beware that some tests in test-suite take way tooooo long! 
1. furthermore, some features of the legacy Singular are commented out or switched off at the moment: we will try to get them back while testing them against the legacy Singular using existing code from test-suites or manual. 
1. in the very bad case of a feature without _any_ reflection in test-suites and manual - the guilty party will have to fix this!
