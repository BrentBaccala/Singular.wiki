Here we discuss how to add debugging screen output to an already present Singular function.

We assume that you are in the `Sources` directory.

* In the file `libpolys/coeffs/coeffs.h` we add a screen output to the function `n_Add` (which adds two numbers): 

  To do this, change

  ```c
  static inline number n_Add(number a, number b, const coeffs r) 
     { 
         assume(r != NULL); 
         assume(r->cfAdd!=NULL);  
         return r->cfAdd(a, b, r); 
     }
   ```

    into

   ```c
   static inline number n_Add(number a, number b, const coeffs r)
      { 
           assume(r != NULL);
           assume(r->cfAdd!=NULL);
           Print("n_Add(a,b,r) called with argument a = ");
           n_Print(a,r); 
           PrintLn(); 
           return r->cfAdd(a, b, r); 
       }
    ```

* Compile Singular by doing `make` 
* Start Singular by `./Singular/Singular`
* Try out the screen output by doing
  ```c
  static inline number n_Add(number a, number b, const coeffs r) 
     { 
         assume(r != NULL); 
         assume(r->cfAdd!=NULL);  
         return r->cfAdd(a, b, r); 
     }
  ```

  ```python
    ring r;
    number n=1;
    number m=2;
    n+m;
  ```
