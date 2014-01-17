# Further separation of sub-packages within *kernel* 

Possible sub-packages

 * *numeric* (`mpr_{base,inout,numeric}.{cc,h}`) done 
 * *GB engine* with GB + syzygies, resolutions, ratgbring and tgb (aka slimgb) 
 * *combinatorics* with `hilb`, `vdim` (+Newton-polygon?)
 * *spectrum* with `semic`, `splist`
 * *linear algebra* with eigenval, Minor 
 * Groebner *walks*
 * *FGLM*
 * *maps*

### Plan: 

1. find related files/parts of code for each package
  * ?
1. separate packages:
  * one-by-one
  * simplest first
  * keep Singular functional all the time

## Current Singular4 package/library inclusion/usage diagram:
![S4 Diagramm](http://www.mathematik.uni-kl.de/~motsak/files/S4.png)
