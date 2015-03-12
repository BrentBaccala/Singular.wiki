## Singular 4.0.2

---- 

We distribute Singular in a form of an [_Apple Disk Image_](http://en.wikipedia.org/wiki/Apple_Disk_Image#Data_format) `Singular4*.dmg` which, after download, yields an [_Application Bundle_](http://en.wikipedia.org/wiki/Application_bundle) `Singular.app` upon double-clicking.

Download links: 
* pure 64 bit: [**Singular402_64.dmg**](http://www.mathematik.uni-kl.de/~motsak/files/Singular402_64.dmg)
* 32 bit Singular + 64 bit tools: [**Singular402_32.dmg**](http://www.mathematik.uni-kl.de/~motsak/files/Singular402_32.dmg)

Note that `Singular.app` contains a (static, all-in-one) build of Singular (git commit id ~ [#542f92f1](https://github.com/Singular/Sources/commit/542f92f10705ed215900e20693f2325f35ffec54)) for Mac OS X, with the following 3rd party libraries already built into the Singular executable module:

* ncurses: 5.9-20131116
* readline: 6.2
* mpfr: 3.1.2
* flint: 2.4.4
* ntl: 6.2.1
* gmp: 6.0.0
* cddlib: 094g
* python: 2.7.9

Furthermore, the following 3rd party software packages are included in
`Singular.app`:

* 4ti2: 1.6.2
* Normaliz: 2.7
* TOPCOM: 0.17.4
* cddlib: 094g
* gfan: 0.5
* mpir: 2.6.0 (used instead of GMP for some 3rd party 64-bit tools)
* surf, surfer, [display](https://gist.github.com/malex984/8031689#file-display-cc): static native build for Mac OS X without any need for X11!

Note that _in this release_: 
* we use GMP instead of MPIR for Singular and cdd' tools!
* syzextra, gfanlib and *pyobject* dynamic modules are built-in
* polymake-related functionality was not built-in since there exists no static build of libpolymake at the moment 
* pyobject dynamic module embedds Python into Singular
* we include no mathicgb dynamic module & tbb, mathic, memtailor in favour of `mgb` command line tool

Purpose: Singular.app will start Singular within a new Terminal window

Note: in order to start Singular within EMacs (which is then required), just rename (a copy of) Singular.app into ESingular.app. 

Note: in order to start Singular inside an X11 terminal (X11 is required for this), just rename (a copy of) Singular.app into TSingular.app. 

ps: `Singular.app` can be moved to any (writeable) location (e.g. /Applications), but please do not rename it into anything else than ESingular.app or TSingular.app. **Note that dragging an application into your Dock does NOT copy it but creates a link to its _original_ location!**  

ps2: Known to work on MAC OS X: 10.6 & 10.8, ARCH: x86_64 & i386, was mostly build with GCC: 4.8

ps3: Alternatively one can either build Singular from sources as described with many details on this Wiki or use a fink package.

Any feedback is welcome!
