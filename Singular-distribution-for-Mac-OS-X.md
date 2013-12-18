We distribute Singular in a form of an [Apple Disk Images](http://en.wikipedia.org/wiki/Apple_Disk_Image#Data_format): `Singular.dmg`
containing an [Application Bundle](http://en.wikipedia.org/wiki/Application_bundle): `Singular.app`, which
contains a recent (static) build of Singular for Mac OS X, with the following  libraries built into the Singular executable module:

* ncurses: 5.9-20131116
* readline: 6.2
* Python: 2.7.5
* mpfr: 3.1.2
* mpir: 2.6.0
* flint: 2.4-beta1
* ntl: 6.0.0
* cddlib: 094g
* tbb: 42_20131003oss
* mathicgb, mathic, memtailor

We also include the following standalone 3rd party tools, which are used via Singular libraries:

* 4ti2: 1.6
* Normaliz: 2.7
* TOPCOM: 0.17.4
* cddlib: 094g
* gfan: 0.5
* surf, surfer, display: static with native GTK+ without X11

Purpose: Singular.app will start Singular within a new Terminal window

Note: in order to start Singular within EMacs (which is thus required) just rename Singular.app into ESingular.app. 

Note2: for staring Singular inside an X11 terminal (X11 is required for this) please navigate inside Singular.app to Contents/bin and start TSingular

ps: `Singular.app` can be moved to any (writeable) location, but please do not rename it into anything else than ESingular.app.

ps: MAC OS X: 10.6+, ARCH: x86_64

ps: polymake-related functionality has been excluded since there exists no static build of libpolymake at the moment. 
