# Ideas for Singular on top of _libpolys_:
1. svn rebase!
1. make script
1. eliminate `mod2.h` (replace by `aux...h`)
1. reintroduce currRing/rSetCurrRing()
1. try _compiling_ a **.cc** with _all_ the _headerh_ `#included inside! (mostly done)
1. try _compiling_ a **.cc** with _all_ the _sources_ `#included inside! (mostly done)
1. deal with structs.h!

1. install `coeffs/mpr_complex.h` and `factory/templates/ftmpl_list.h`
1. what about `longrat.h` `modulop.h` (i placed dummy including coeffs/number for now)
1. deal with other dummy's (re-introduced stubs instead of correcting lots of code)

# Ideas for improving _libpolys_:

* we have a lot of **easy** to-get-get-rid-of-warnings (in compile time): eliminate them.

* create a single libpolys.a (and libpolys.so!?) 
  out of all our libraries (libpolys/misc.a .... etc)

* try to make use of **clang** and **Sun-Studio-compiler** for _libpolys_: don't work as of now :( 
* no `n_InpAdd`/`n_InpDiv`: only `n_InpMult`!

* Moreover we have 3 (!) variants of division **WITHOUT ANY DESCRIPTIONS!!!**:
  1. `number n_Div(number a, number b, const coeffs r)`
  1. `number n_IntDiv(number a, number b, const coeffs r)`
  1. `number n_ExactDiv(number a, number b, const coeffs r)`

* Writing/reading/conversion-to-string OF polynomials/numbers is 
  **very** inconsistent and misleading:
 `n_Write`/`p_Write` should take reporter as an argument (can be optionally = standard reporter)
* number output (`n_Write`) _MUST NOT_ change a number!
* same goes for the conversion to integer by `n_Int`!
* Only n_Test(NUMBER, COEFFS): no way to test a domain consistency... same for polys/rings?

### Errors in _libpolys_:

* 
*





### Note: Frank will take a look!

* In the face of brand new extension fields by Frank: the following seem to be _obsolete_ together with the corresponding `n_Par/n_ParDeg`...right??? 

  1. `number ndPar(int, const coeffs r) { return n_Init(0,r); }`
  1. `int    ndParDeg(number, const coeffs) { return 0; }`

TODO: search for their usage and switch to the new interface by Frank?

* Ring-interface is scarcely documented... 

TODO: add more doxygen there 
