# Further separation of sub-packages within *kernel* 

Possible sub-packages (higher level mathematical algorithms): 

 * *spectrum* with `semic`, `splist`: 
    * {semic,spectrum,splist}.{cc,h}, 
    * GMPrat.cc (due to```HAVE_SPECTRUM```), KMatrix.h, 
    * {npolygon,multicnt}.{h,cc}
 * *combinatorics* with `hilb`, `vdim`: 
    * {hdegree,hilb}.cc 
    * hutil.{cc,h}
 * *linear algebra*: 
    * eigenval.{h,cc}, linearAlgebra.{cc,h}, ```Singular/eigenval_ip.{h,cc}```
    * ```Singular/{Minor,MinorInterface,MinorProcessor,linearAlgebra_ip}.{h,cc}``` (??)
 * Groebner *walks*: {walkMain,walkProc,walkSupport}.{cc,h}
 * *FGLM*: fglmcomb.cc  fglmgauss.cc  fglmgauss.h  fglm.h  fglmhom.cc  fglmvec.cc  fglmvec.h  fglmzero.cc
 * *GB engine* with GB + syzygies, resolutions, ratgbring, F5 (`sba`?) and `slimgb` (also known as `F4` and `tgb`):
    * F4.cc  F4.h  f5c.cc  f5c.h  f5data.cc  f5data.h  f5gb.cc  f5gb.h  f5lists.cc  f5lists.h
    * gr_kstd2.cc, nc.*, sca.cc, shiftgb.{cc,h}
    * khstd.{h,cc}, kInline.h, kpolys.cc, kspoly.cc
    * kstd1.cc  kstd1.h  kstd2.cc  kstdfac.cc  kstdfac.h
    * kutil.{cc,h}, stairc.h
    * ratgring.{cc,h} (TODO ```HAVE_RATGRING``` seems to be forgotten)
    * syz0.cc  syz1.cc  syz2.cc  syz3.cc  syz.cc  syz.h
    * tgb.cc  tgbgauss.cc  tgbgauss.h  tgb.h  tgb_internal.h
    * units.{cc,h} (??)
    * Singular/janet.{cc,h}
 * *maps*: fast_maps.{cc,h}
 * misc -- candidates for ```kernelUtils``` (TODO): 
    * {digitech,fast_mult,ideals}.{cc,h}
    * misc.cc, timer.{cc,h}
    * polys.{cc,h}, tmult.cc
    * unused at the moment: IIntvec.h, old.* (old.CCRing.h old.Ideal.h old.lplist.cc old.lplist.h old.Number.h old.Poly.h old.PowerSeries.h old.si_gmp.h old.testpoly.cc old.testpoly.h)
    * for Windows: htmlhelp.{h,lib}, ```Singular/sing_win.cc```
    * preimage.{h,cc} (high level algorithm)    
    * mod2.h, structs.h (?!)
    * ```Singular/fehelp.cc``` (?)
    * ```Singular/links: ndbm.{cc,h}, sing_dbm.cc``` (???)
 * ~~*numeric*~~ (O: done -- to be used as an example)
    *  `mpr_{base,inout,numeric}.{cc,h}`

TODO: Find parts of Singular which should be moved to kernel: e.g. Cache.h  CacheImplementation.h, Minor*, linearAlgebra_ip.*, janet.*, interpolation.*, fe*, eigenval_ip.* 

These sub-packages are to be placed instead of `...` under `libSingular/kernel` on the Singular4 
[diagram](https://github.com/Singular/Sources/wiki/Todo#current-singular4-packagelibrary-inclusionusage-diagram) below.

### Plan/TODOs: 

1. find related files/parts of code for each package
1. assign people
1. separate packages:
  * one-by-one
  * keep Singular functional all the time
  * simplest (most independent) first
1. the left-overs (`kernelUtils`) should not contain significant mathematical parts (at the end):
  * polys.{h,cc} (with `ring currRing`)
  * ...???

## Current Singular4 package/library inclusion/usage diagram:
![S4 Diagramm](http://www.mathematik.uni-kl.de/~motsak/files/S4.png)