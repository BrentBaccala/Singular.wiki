The [shell script for Debian based systems](http://www.mathematik.uni-kl.de/~boehm/Singular/installSingularDebian.sh) will do the following:

* Install the required packages.

* If not exist, create inside you home directory directories:
  * tmp
  * git/Singular4
  * git/Singular4/flint
  * git/Singular4/4ti2

* Download (or update if exist):
  * Singular via git into the directory Sources in git/Singular4/Sources
  * Flint via git into the directory flint2 in git/Singular4/flint

* Download if not exists:
  * 4ti2 into git/Singular4/4ti2/4ti2-1.6

* If a file tmp/lib/lib

* Compile:
  * 4ti2 and install into standard system locations (requires sudo)
  * Flint and install into tmp
  * Singular
