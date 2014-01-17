# TODOs:

Current Singular4 package/library inclusion/usage diagram:

![S4 Diagramm](http://www.mathematik.uni-kl.de/~motsak/files/S4.png)

## Further separation of packages from *kernel*: 

 * *numeric* (`mpr_{base,inout,numeric}.{cc,h}`) done 
 * *GB engine* with GB + syzygies, resolutions, ratgbring and tgb (aka slimgb) 
 * *enumerative geometry* with `hilb`, `vdim`, Newton-polygon, semic, spectrum, splist
 * *linear algebra* with eigenval, Minor 
 * Groebner *walks*
 * *FGLM*
 * *Fast Maps*?

### Plan: 
 # find related files/parts of code for each package
 # separate packages:
  * one-by-one
  * simplest first
  * keep Singular functional all the time

