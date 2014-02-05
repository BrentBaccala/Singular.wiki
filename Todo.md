# Further separation of sub-packages within *kernel* 

Possible sub-packages (higher level mathematical algorithms): 

 * *numeric* (`mpr_{base,inout,numeric}.{cc,h}`) done 
 * *GB engine* with GB + syzygies, resolutions, ratgbring, F5 (`sba`?) and `slimgb` (also known as `F4` and `tgb`) 
 * *combinatorics* with `hilb`, `vdim` (+Newton-polygon?)
 * *spectrum* with `semic`, `splist`
 * *linear algebra* with eigenval, Minor 
 * Groebner *walks*
 * *FGLM*
 * *maps*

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