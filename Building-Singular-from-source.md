# Build the development branch of Singular as follows:

1. get the sources with `git clone -b spielwiese git://github.com/Singular/Sources.git <directory_name>`
1. `cd <directory_name_from_above>`
1. run `./autogen.sh` (formerly known as `./for_Hans_with_love.sh`) from the root directory
1. run `./configure`
1. `make` (or `make -jN` where N is the number of the your CPU cores + 1) 
1. `make install DESTDIR=<destination path>` (optional)
1. one can also 

# Test the Spielwiese Singular as follows:

*. `make check` (or `make -jN check` where N is as above) will build and run simple unit-tests for most units
* the test-suites from Tst/ can be run, for example, as follows:
  1. `cd Tst/`
  1. `ln -s <destination path>/bin/Singular`
  1. after the above symbolic-linking one can simply run `./regress.cmd something.{lst,tst}`, where .lst files are just lists of tests, which are .tst files

# Build the old ```master``` Singular as follows:

1. get the sources with `git clone -b trunk git://github.com/Singular2/Sources.git <directory_name>`
1. `cd <directory_name_from_above>`
1. run `./configure` from the root directory
1. `make install` (or `make -jN install`, where N as above), and _yes_ it should really be `install`!
1. everything will be put to the newly created directory "$Architecture-$OS/" (e.g. x86_64-Linux, ix86-Linux etc.)
