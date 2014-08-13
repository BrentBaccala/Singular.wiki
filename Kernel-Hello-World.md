* We assume that you have installed Singular from the sources as described in [[Step by Step Installation Instructions for Singular]]. 

* We first describe to add a debugging screen output to a given arithmetic function.

  * In the file `libpolys/coeffs/coeffs.h` we add a screen output to the function n_Add (which adds two numbers): Change

       `static inline number n_Add(number a, number b, const coeffs r) 
       { assume(r != NULL); assume(r->cfAdd!=NULL); return r->cfAdd(a, b, r); }`

    into

       `static inline number n_Add(number a, number b, const coeffs r)
       { assume(r != NULL); assume(r->cfAdd!=NULL); Print("n_Add(a,b,r), a: "); n_Print(a,r); PrintLn(); return r->cfAdd(a, b, r); }`

  * Compile Singular by `make`
  * Start Singular by `./Singular/Singular`
  * Try out the screen output by
    `ring r;`
    `number n=1;`
    `number m=2;`
    `n+m;`
* Contribute your changes to the Singular repository as described in [[Step by Step Instructions for Contributing to Singular]].