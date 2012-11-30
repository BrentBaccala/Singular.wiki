Welcome to the 3rd Singular-Polymake-GAP meeting (27-31 August 2012, St Andrews).
This meeting is a continuation of an ongoing effort to coordinate the rapid development of the three major computer algebra systems involved in the DFG Special Priority Program 1489 (http://www.computeralgebra.de/). During this meeting we will follow three goals.

[![DFG](http://www.mathematik.uni-kl.de/~motsak/dfg_logos/dfg.gif)](http://www.dfg.de/index.jsp)

This workshop has been sponsored by [the **DFG Special Priority Program SPP-1489**: Algorithmic and experimental methods in algebra, geometry and number theory](http://www.computeralgebra.de/) 

[![DFG](http://www.mathematik.uni-kl.de/~motsak/dfg_logos/dfg.gif)](http://www.dfg.de/index.jsp)
This workshop has been sponsored by [the **DFG Special Priority Program SPP-1489**: Algorithmic and experimental methods in algebra, geometry and number theory](http://www.computeralgebra.de/) 

This workshop has been sponsored by [the **DFG Special Priority Program SPP-1489**: Algorithmic and experimental methods in algebra, geometry and number theory](http://www.computeralgebra.de/) 
[![DFG](http://www.mathematik.uni-kl.de/~motsak/dfg_logos/dfg.gif)](http://www.dfg.de/index.jsp)

# Sponsors
[![DFG](http://www.mathematik.uni-kl.de/~motsak/dfg_logos/dfg.gif)](http://www.dfg.de/index.jsp)
[SPP-1489: Algorithmic and experimental methods in algebra, geometry and number
theory](http://www.computeralgebra.de/)

#Parallelization:

Coordinate the parallelization of GAP (http://www-circa.mcs.st-andrews.ac.uk/hpcgap.php) and Singular.

Topics (parallelization):
* new developments in Singular and GAP
* Memory management
* Signal handling
* Thread safety for data structures and algorithms and multi-threaded parallelization:
  * omalloc (todo by Christian)
  * factory (too difficult according to Hans!)
  * introduce TLS and move global variables into TLS (or eliminate them), e.g. due to ```xthread``` 

Status: Oleksandr made the example code by Reimer Behrends into a new stand-alone (autotoolized) library [xthread](https://github.com/Singular/xthread), which can now be further extended for the purpose of Singular-spielwiese (and its interdependent libraries).

People (parallelization):
* Reimer Behrends <rb@cs.st-andrews.ac.uk>
* Christian Eder <ederc@mathematik.uni-kl.de>
* Steve Linton <sal@cs.st-andrews.ac.uk>
* Max Neunhöffer <neunhoef@mcs.st-and.ac.uk>
* Hans Schönemann <hannes@mathematik.uni-kl.de>
* Andreas Steenpaß <steenpass@mathematik.uni-kl.de>
* Oleksandr Motsak <http://goo.gl/mcpzY>

#libsing:

Continue the development of the GAP-package libsing which links Singular as a library into GAP.

Structure: GAP-package libsing.so -> C -> C++ -> libsingular.so
* call Singular interpreter (access objects in global variables, involves copying)
* table-based access to Singular functions
* low-level access
* some constructors (GAP <-> Sing)

Topics (libsing):
* wrap Singular's data structures available in GAP
* automatic population of tables
* ...

People (libsing):
* Mohamed Barakat <barakat@mathematik.uni-kl.de>
* Max Horn <mhorn@tu-bs.de>
* Frank Lübeck <frank.luebeck@math.rwth-aachen.de>
* Oleksandr Motsak <http://goo.gl/mcpzY>
* Max Neunhöffer <neunhoef@mcs.st-and.ac.uk>
* Hans Schönemann <hannes@mathematik.uni-kl.de>


#libsing (based on spielwiese):

Continue the adaptation of the GAP-package libsing (which links Singular as a library into GAP) on Singular-```spielwiese```.

People:
* Oleksandr Motsak <http://goo.gl/mcpzY>

Status: Oleksandr continued updating the mercurial branch ```spielwiese``` by merging the new ```default''-developments in there. It is fully functional and seems to be equivalent to the default ```branch``` of libsing now.

#lmonade:

lmonade (http://www.lmona.de/) is a common distribution including Singular, Polymake, and GAP; the computer algebra systems involved in the DFG Special Priority Program 1489.

Topics (lmonade):
* include the GAP-package libsing
* Yue's Singular -> polymake interface
* Sebastian's GAP -> polymake interface
* Benjamin's polymake -> Singular interface (stable?)
* the newest version of Singular 3-1-5, Polymake 2.12, and GAP 4.5.5.
* a virtual machine for Windows
* **produce convincing showcases simultaneously using several systems in lmonade.**

[Status report](http://wiki.lmona.de/events/Singular-Polymake-GAP_meeting_Aug2012) is available on the lmonade wiki.

People (lmonade):
* Volker Braun <vbraun.name@gmail.com>
* Burcin Erocal <burcin@erocal.org>
* Sebastian Gutsche <sebastian.gutsche@rwth-aachen.de>
* Simon King <simon.king@uni-jena.de>
* Alexander Konovalov <alexk@mcs.st-andrews.ac.uk>
* Benjamin Lorenz <blorenz@math.uni-frankfurt.de>
* Yue Ren <yue.ren.kl@googlemail.com>
* Flavia Stan <flavia.stan@gmail.com>

#libGAP

LibGAP is a project to build the GAP kernel as a C shared library. This then allows 3rd party code to use GAP from C code. It includes:
* New (pure autotools) buildsystem for the GAP kernel.
* Added hooks for input, output, and errors in the GAP kernel.
* A Cython wrapper for use in Sage.
A repository of the current status is here: https://bitbucket.org/vbraun/libgap

People (libGAP):
* Volker Braun <vbraun.name@gmail.com>

#Mathematical applications for the interaction of Gap, Polymake and Singular

(see https://github.com/Singular/Sources/wiki/Gap-Polymake-Singular-Applications)

People:
* Janko Boehm
* Yue Ren


#Talks:
* Oleksandr Motsak: [Spielwiese SINGULAR - cutting SINGULAR into pieces](http://www.singular.uni-kl.de/gap-meeting-2012/SW.Aug.12.motsak.2.pdf) ([version kept up to date](http://www.mathematik.uni-kl.de/~motsak/files/2012.Aug.Motsak_SW.pdf))
* Burcin Erocal: [lmonade - a platform for development and distribution of mathematical software](http://www.singular.uni-kl.de/gap-meeting-2012/erocal-talk-20120828.pdf)
* Volker Braun: [libGAP - GAP kernel as a C shared library](http://www.singular.uni-kl.de/gap-meeting-2012/libGAP.pdf)
* Sebastian Gutsche: [ToricVarieties - A GAP-package using polymake and Singular](http://www.singular.uni-kl.de/gap-meeting-2012/talk-simon-king/slides.pdf)
* Simon King: [Computing Modular Group Cohomology
A would-have-been use case of libSing(ular) and libGAP](http://www.singular.uni-kl.de/gap-meeting-2012/talk-simon-king/FiniteGroupModularCohomology.pdf)

#Appendices:
* [GAP-libsing in Sage](GAP-libsing-in-Sage)
* [GAP-libsing in Sage with patches](GAP-libsing-in-Sage-with-Patches)