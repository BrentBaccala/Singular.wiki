# Gap, Polymake and Singular meeting, 29-30.03.2012, Berlin

Welcome to the Gap, Polymake and Singular coding sprint in Berlin

##### Sponsored by:

[![DFG](http://www.mathematik.uni-kl.de/~motsak/dfg_logos/dfg.gif)](http://www.dfg.de/index.jsp)

[SPP-1489: Algorithmic and experimental methods in algebra, geometry and number
theory](http://www.computeralgebra.de/)


## Participants:

* Klaus Altmann (Freie Universität Berlin)
* Mohamed Barakat (Technische Universität Kaiserslautern)
* Janko Boehm (Technische Universität Kaiserslautern)
* Wolfram Decker (Technische Universität Kaiserslautern)
* Sebastian Gutsche (University of Aachen)
* Lars Kastner (Freie Universität Berlin)
* Benjamin Lorenz (Goethe Universität Frankfurt)
* Hans Schönemann (Technische Universität Kaiserslautern)
* Yue Ren (Technische Universität Kaiserslautern)
* Anna-Lena Winz (Freie Universität Berlin)

## Development

### current status

* [polymake callable library](http://polymake.org/doku.php/reference/callable)
* [libsingular](https://github.com/Singular/Sources/blob/spielwiese/HOWTO-libsingular)
* Singular <-> Polymake interface via polymake callable library and libsingular
* [in Singular](https://github.com/Singular/Sources): classes cones, fans and polytopes as shared library provided by gfanlib (see gfanlib.so)
* [in Singular](https://github.com/Singular/Sources): classes divisors, pdivisors as standard library using newstruct (see divisor.lib)
* [in Polymake](https://github.com/lkastner/polymake_algebra): Ideals introduced as objects, desired properties.

### goals of the meeting

* create a new wrapper for gfanlib and polymake callable library for Singular
* make polymake graphs available for Singular (for Hasse diagrams of the face poset of a cone/fan/polytope)
* documentation on shared libraries in Singular
* implement algorithm 2.1 of [Ilten, Kastner]
* take a Polymake matrix and create the Singular ring with the monomial ordering associated to this matrix.

## References

* [[Altmann, Hausen] Polyhedral Divisors and Algebraic Torus Actions](http://arxiv.org/abs/math/0306285)
* [[Altmann, Wisniewski] P-Divisors of Cox Rings](http://arxiv.org/abs/0911.5167)
* [[Ilten, Süß] AG Codes from Polyhedral Divisors](http://arxiv.org/abs/0811.2696)
* [Macaulay2 tutorial on divisors](http://www.math.uiuc.edu/Macaulay2/doc/Macaulay2-1.4/share/doc/Macaulay2/Macaulay2Doc/html/___Tutorial_co_sp__Divisors.html)
* [Singular meeting](http://www.mathematik.uni-kl.de/~boehm/)
* [documentation on cones, fans and polytopes in Singular](http://www.singular.uni-kl.de/Manual/latest/sing_70.htm#SEC110)
* [documentation on using polymake functions in Singular](...)
* [[Ilten, Kastner] Calculating Generators of Multigraded Algebras](http://arxiv.org/abs/1203.5382)