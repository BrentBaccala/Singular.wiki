The [shell script for Debian based systems](http://www.mathematik.uni-kl.de/~boehm/Singular/installSingularFromSourcesDebian.sh) (run at your own risk) will do the following (once it finishes you can start Singular by doing in your home directory `Singular4/bin/Singular`):


* Install the required packages (requires sudo).

* If not exist, create inside you home directory directories:
  * `Singular4`
  * `tmp`
  * `sources/Singular4`
  * `sources/Singular4/flint`
  * `sources/Singular4/4ti2`

* Download if not exists:
  * Singular via git into the directory `Sources` in `sources/Singular4`
  * Flint via git into the directory `flint2` in `sources/Singular4/flint`
  * 4ti2 into `git/Singular4/4ti2/4ti2-1.6`

* If a file `tmp/lib/libflint.so` exists, delete it to make Singular include flint statically

* Compile (and write some log files into `tmp`):
  * 4ti2 and install into standard system locations (requires sudo)
  * Flint and install into `tmp`
  * Singular and install into `Singular4`
