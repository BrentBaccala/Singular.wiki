##  Polymake - Singular projects

- Normalization of monomial ideals <br/>_People:_ Christian Eder.  <br/>_Abstract:_ Christian, please drop a couple of lines on the theory here. <br/> _Implementation:_ Please comment on how Polymake is used and what is the benefit. <br/> _System:_ Singular with polymake.so <br/>_References:_ C. Eder, https://github.com/ederc/Sources/tree/int-clos<br/> More references?

- Computation of GIT fans <br/>_People:_ Simon Keicher (to be contacted), Janko Boehm, Yue Ren<br/>_Abstract:_ Using Groebner bases and polyhedral techniques an algorithm is given to compute the GIT-fan of algebraic torus actions on affine varieties. Simon, please put some more lines on the mathematical background of the algorithm and possible future developments.<br/> _Implementation:_  The plan is to invite Simon to Kaiserslautern and to convert Simon's implementation, which uses Maple/convex and Groebner bases in Maple to Singular+Polymake. Simon, please put more some details. <br/>_System:_ Singular with polymake.so<br/>_References:_ S. Keicher: Computing the GIT-fan, http://arxiv.org/abs/1205.4204)

- Computation of Groebner fans <br/>_People:_ Janko Boehm, Anders Jensen, Thomas Markwig, Martin Monerjan, Yue Ren<br/>_Abstract:_  Bases on a definition of the Groebner fan that applies to both homogeneous and non-homogeneous ideals the Groebner fan can be computed by enumerating all reduced Groebner bases in a reverse search procedure. <br/> _Implementation:_ The goal is to provide a native Singular+Polymake implementation. Reuse M. Monerjan's code for Groebner fan computation of polynomial ideal over more general ground fields.<br/> For the moment, there is a new interface package gfaninterface.lib which calls Gfan to compute the Groebner fan for polynomial ideals over prime fields and stores the data in the fan/cone structure provided by gfanlib in Singular. <br/> extend the functionality of gfanlib by Anders.
<br/> _System:_ Singular with polymake.so
<br/> _References:_ Fukuda, Jensen, Thomas: Computing Groebner Fans, http://arxiv.org/abs/math.AC/0509544 <br/>Bogart, Jensen, Speyer, Sturmfels, Thomas: Computing Tropical Varieties, http://arxiv.org/abs/math/0507563

- Computation of tropical varieties <br/>_People:_ Janko Boehm, Anders Jensen, Thomas Markwig, Martin Monerjan, Yue Ren <br/> _Abstract:_ The tropical variety of a d-dimensional prime ideal in a polynomial ring with complex coefficients is a pure d-dimensional polyhedral fan connected in codimension one. It sits in the space of weight orderings and consists of those faces of the Groebner fan such that the corresponding initial ideals do not contain a monomial. <br/> _Implementation:_ The goal is to provide a native Singular+Polymake implementation (possibly over valued fields). Reuse M. Monerjan's code for Groebner fan computation of polynomial ideal over more general ground fields. <br/> For the moment, there is a new interface package gfaninterface.lib which calls Gfan to compute the tropical variety for polynomial ideals over prime fields and stores the data in the fan/cone structure provided by gfanlib in Singular. <br/> Extend the functionality of gfanlib by Anders.
<br/> _System:_ Singular with polymake.so, Singular interfacing to gfanlib <br/> _References:_ Bogart, Jensen, Speyer, Sturmfels, Thomas: Computing Tropical Varieties, http://arxiv.org/abs/math/0507563) 

- Framework for polyhedral divisors <br/> _People:_ Janko Boehm, Lars Kastner, Benjamin Lorenz, Yue Ren, Hans Schoenemann.<br/> _Abstract:_ <br/> _Implementation:_ The basic framework is available in the library divisors.lib<br/> _System:_ Singular with polymake.so <br/>_References:_ Altmann, Hausen: Polyhedral Divisors and Algebraic Torus Actions, http://arxiv.org/abs/math/0306285)<br/>

- Generators of multigraded algebras <br/>(Ilten, Kastner: Generators of multigraded algebras, http://arxiv.org/abs/1203.5382)
- Regularity of semigroup algebras <br/>(Boehm, Eisenbud, Nitsche: Decomposition of semigroup algebras, http://arxiv.org/abs/1110.3653)
- Ring theoretic properties of semigroup algebras <br/>(Boehm, Eisenbud, Nitsche: Decomposition of Monomial Algebras: Applications and Algorithms, http://arxiv.org/abs/1206.1735)

- Deformations with constant Milnor number <br/>_People:_ Hans Schönemann, Janko Boehm<br/>_Abstract:_ Hans, please put some lines on the mathematical background here<br/>_Implemenation:_  Hans, please put some lines on the specific algorithm here.<br/>_System:_ Singular with polymake.so <br/>_References:_  

- Computation of Weyl Algebras of line bundles over toric varieties: <br/>_People:_ Michael Cuntz, Yue Ren, Guenther Trautmann<br/>_Abstract:_ Yue, please put some lines on the mathematical background here<br/>_Implementation:_ Yue, please put some lines on the specific algorithm here. <br/>_System:_ Singular with polymake.so <br/>_References:_ Cunz, Ren, Trautmann: Strongly symmetric smooth toric varieties, http://arxiv.org/abs/1108.1886

##Gap - Singular projects

- Homalg project<br/>_People:_ Mohamed Barakat<br/>_Abstract:_ please drop some lines on the mathematical background here<br/>_Implementation:_ please write some short lines what is available, how it is implemented and what is planned<br/>
<br/> _System:_ GAP interfacing to Singular <br/> _References:_ http://homalg.math.rwth-aachen.de/

- Computation of cohomology rings<br/>_People:_ Probably a student could redo the sage implementation using GAP and Singular/Plural for the Groebner computations <br/>_Abstract:_ <br/> _References:_ Green, King: The computation of the cohomology rings of all groups of order 128, http://arxiv.org/abs/1001.2577

