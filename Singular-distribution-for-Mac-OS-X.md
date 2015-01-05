## Singular 4.0.1

---- 

We distribute Singular in a form of an [_Apple Disk Image_](http://en.wikipedia.org/wiki/Apple_Disk_Image#Data_format) `Singular4*.dmg` which, after download, yields an [_Application Bundle_](http://en.wikipedia.org/wiki/Application_bundle) `Singular.app` upon double-clicking.

Download links: 
* pure 64 bit: [**Singular401_64.dmg**](http://www.mathematik.uni-kl.de/~motsak/files/Singular401_64.dmg)
* 32 bit Singular + 64 bit tools: [**Singular401_32.dmg**](http://www.mathematik.uni-kl.de/~motsak/files/Singular401_32.dmg)

Note that `Singular.app` contains a (static, all-in-one) build of Singular (git commit id ~ ad5536d) for Mac OS X, with the following 3rd party libraries already built into the Singular executable module:

* ncurses: 5.9-20131116
* readline: 6.2
* mpfr: 3.1.2
* flint: 2.4.4
* ntl: 6.2.0
* gmp: 6.0.0
* cddlib: 094g
* python: 2.7.9

Furthermore, the following 3rd party software packages are included in
`Singular.app`:

* 4ti2: 1.6
* Normaliz: 2.7
* TOPCOM: 0.17.4
* cddlib: 094g
* gfan: 0.5
* mpir: 2.6.0 (used instead of GMP for some 3rd party 64-bit tools)
* surf, surfer, [display](https://gist.github.com/malex984/8031689#file-display-cc): static native build for Mac OS X without any need for X11!

Note that _in this release_: 
* we use GMP instead of MPIR for Singular, flint and cdd' tools!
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


-------------------------------------------------------------------------------------------------------------

## Singular 4.0.0
**This is a beta release for testers**. 

***

Download links: 
* pure 64 bit: [**Singular4_64.dmg**](http://www.mathematik.uni-kl.de/~motsak/files/Singular4_64.dmg)
* 32 bit Singular + 64 bit tools: [**Singular32.dmg**](http://www.mathematik.uni-kl.de/~motsak/files/Singular32.dmg)

Note that `Singular.app` contains a recent (static, all-in-one) build of Singular for Mac OS X, with the following  libraries built into the Singular executable module:

* ncurses: 5.9-20131116
* readline: 6.2
* Python: 2.7.5
* mpfr: 3.1.2
* mpir: 2.6.0 (used instead of GMP everywhere)
* flint: 2.4-beta1
* ntl: 6.0.0
* cddlib: 094g
* tbb: 42_20131003oss (custom static build)
* mathicgb, mathic, memtailor (outdated)

Moreover this package is quite big since it includes most of 3rd party tools, which may be used by Singular libraries.

The following standalone 3rd party tools are included:

* 4ti2: 1.6
* Normaliz: 2.7
* TOPCOM: 0.17.4
* cddlib: 094g
* gfan: 0.5
* surf, surfer, [display](https://gist.github.com/malex984/8031689#file-display-cc): static native build for Mac OS X without any need for X11!

Note that in this release MPIR was used instead of GMP!

ps: polymake-related functionality was not built-in since there exists no static build of libpolymake at the moment. 

ps: MAC OS X: 10.6+, ARCH: x86_64 & i386, GCC: 4.8