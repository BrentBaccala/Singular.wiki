## Missing (?) Commits:

 * many tests fail due to missing commits from master (see [[cherry]])!!!
    * either go through commits (a lot of commits)
    * or for each fail search missing stuff (dengerous!!!)
 * Examples of known issues which are probably due to missing commits:
   1. Manual/testNCfac.tst ?
   1. O: dump/read/write* output difference: Old/m24si.tst 
   1. missing aliases? Short/alias.tst
   1. mlee: signed/positive 'mod' (different to master). Examples: Manual/chineseRem.tst (&Manual/coeffmod.tst?)
   1. O: missing Interpreter update: different indentation output during package/variables listing (e.g. Manual/{Dynamic_modules,Loading_a_library,Miscellaneous_oddities_4,exportto,importfrom,listvar,load,package_declarations}.tst)
   1. O: "chinrem/extgcd"? Short/paraplan_s.tst, Manual/rationalPointConic.tst: probably due to missing Hans's commits from master: 10912c588c406e6aab9dd2342c3d0c200096cb22 and 4b8a660ce83e9c109ec9eae1f413ab721fea2fd4 (see also paraplanecurves.lib::squareRoot)
   1. ~~missing Interpreter update: '// ** SOME_VARIABLE_NAME is already global': see Manual/{allprint.tst,texobj.tst,closureFrac.tst,KSconvert.tst,texmap.tst,morsesplit.tst}~~
   1. ~~mlee: ebf3a465 "primeFactorization"?  see: Manual/primefactors.tst~~
   1. mlee: f25cc9241 seems to affect option handling
   1. mlee: 125f6587 see Short/bug_tr300.tst
   1. ~~O.: the following bug has been fixed in master but not in SW:```ring r = integer,(x),dp;ideal i=0;qring q=i; // segfault !```~~~

# Bugs:

## Differences in GB-engine:
 * possibly different degree functions and/or
 * possibly different option selected

Example tests: 
 1. Manual/Tracing_of_procedures.tst (!)
 1. Old/weight2.tst
 
 1. ~~Old/res.tst, Old/res2.tst, Old/std_test.tst, Old/Example_3_2_3.tst~~ (fixed already) 

## Maps between different rings
 * imap/fetch
 * map
 
## stuff modifying the ring structure
 * Groebner walk: currently completely broken 
   1. Manual/frwalk.tst
 * ringsum 
   1. Short/ring*.tst
 * ring.lib
 * ringlist
 * introducing a new type for "coeff" ?
 
## integer as coeff
 * ~~ringtype versus cf->type~~ mlee: got rid of ringtype 
 1. minAssZ, ringz, ...
 
## tranzedental/algebraic extensions

 * what is the "normal form"
 * when to normalize
 * general tests
 
see also: [[Remaining failing tests with SW]]
 
 1. Old/agnes.tst
 1. Old/algnorm.tst,...
 1. Old/Zahlen0.tst
 
## integer linear algebra

 * qhweight/weights: overflow checks and/or use bigintmat 
 
 1. Short/qhw_s.tst (mlee: seems to fail only on 32-bit now)
 
 
## Check Python-related stuff (TODO: A.Dreyer?)
 1. pyobject*
 1. polybori*
 
NOTE/TODO: SW currently fails without '--without-python' in case of building a 32-bit version on 64-bit machine :-/
(configured with `CFLAGS=-m32 CXXFLAGS=-m32 LDFLAGS=-m32` using appropriate 32-bit builds of GMP/NTL...)
AD: https://github.com/Singular/Sources/pull/261 should fix this issue.

# General

## update libraries

 * ~~needs to be ported from master~~ (Done by O. not easy...)
 
## loading modules/libs

 * needs to be ported from master
 * needs discussions about standard paths
 
## parallel.lib/signal handling/ssi-links

 * needs to be ported from master
 
## modstd.lib.loc (?),normal.lib,modnormal.lib

 * needs to be based on waitfirst/waitall/parallel.lib (?!)
 
 
## Adapt Sage/lmonade (TODO: Burcin?)

 * create a SW package 
 * use SW (libSingular +....) instead of late libsingular in cython library layer (?)


## Warnings elimination (easy task for people with a bit of C/C++ understanding)
 1. choose a single simple warning occurring in multiple places and assign it to you (e.g. by writing about it here)
 1. investigate the issue 
 1. find the best solution 
 1. in a non-trivial case: discuss it with others 
 1. fix it everywhere (e.g. using the multiple-search-and-replace tool)

here are some tips to make the hunt easier:

 * configure with ```"CFLAGS=-Wno-unused-function -Wno-unused-parameter -Wno-unused-variable" "CXXFLAGS=-Wno-unused-function -Wno-unused-parameter -Wno-unused-variable"```
 * make with something like ```make -j -l 5 LIBTOOLFLAGS=--silent QUIET=yes -s V=0``` (substitute that 5 with the number of cores on your CPU)
 * best to use clang - configure with ```'CC=clang' 'CXX=clang++'```



# Currently failing tests (69):


## 'New' probably due to missing commits (see above):

 1. Manual/CornacchiaModified.tst
 1. Manual/Dynamic_modules.tst
 1. Manual/KSconvert.tst
 1. Manual/Loading_a_library.tst
 1. Manual/Miscellaneous_oddities_4.tst
 1. Manual/Schoof.tst
 1. Manual/Tracing_of_procedures.tst
 1. Manual/allprint.tst
 1. Manual/bigint_operations.tst
 1. Manual/chineseRem.tst
 1. Manual/closureFrac.tst
 1. Manual/coeffmod.tst
 1. Manual/exportto.tst
 1. Manual/facFirstShift.tst
 1. Manual/facSubWeyl.tst
 1. Manual/importfrom.tst
 1. Manual/listvar.tst
 1. Manual/load.tst
 1. Manual/morsesplit.tst
 1. Manual/package_declarations.tst
 1. Manual/powerpolyX.tst
 1. Manual/primefactors.tst
 1. Manual/rationalPointConic.tst
 1. Manual/texmap.tst
 1. Manual/texobj.tst
 1. Old/m24si.tst
 1. Short/alias.tst
 1. Short/bug_tr300.tst
 1. Short/bug_tr329.tst
 1. Short/bug_tr357.tst
 1. Short/ncfactor_example2_7FromMaster_s.tst
 1. Short/ncfactor_koepfShift_s.tst
 1. Short/ncfactor_koepf_s.tst
 1. Short/ncfactor_tsai_s.tst
 1. Short/paraplan_s.tst
 1. Short/primefactors.tst

 
## the rest: 

 * see also [[Remaining failing tests with SW]] for an older list (with additional details?)
 

 1. Buch/Example_1_9_31.tst
 1. BuchDL/Ex_L6.tst (update the test for SW and regenerate. easy todo!)
 1. BuchDL/Ex_L9.tst
 1. Manual/AGcode_Omega.tst
 1. Manual/frwalk.tst
 1. Manual/intersectZ.tst
 1. Manual/minAssZ.tst
 1. Manual/multiDegBasis.tst
 1. Manual/paraPlaneCurve.tst
 1. Manual/primdecZ.tst
 1. Manual/primeClosure.tst
 1. Manual/radicalZ.tst
 1. Manual/syz_BR_PLURAL_BR.tst
 1. Manual/testNCfac.tst
 1. New/bigints.tst
 1. Old/agnes.tst
 1. Old/algnorm.tst
 1. Old/longalg.tst
 1. Old/palg.tst
 1. Old/weight2.tst
 1. Old/zahlen0.tst
 1. Plural/Syz-qso3-q3.tst
 1. Plural/doc-std.tst
 1. Plural/doc-syz.tst
 1. Short/brnoeth_s.tst
 1. Short/equising_s.tst
 1. Short/gcdp_s.tst
 1. Short/imap.tst
 1. Short/ncfactor_example_all_procedures_s.tst
 1. Short/ncfactor_inhomog_s.tst
 1. Short/rInit.tst
 1. Short/ringmod2m.tst
 1. Short/ringz.tst

# Special cases: 
 
## Some tests that fail together with normaliz 2.8 (e.g. on wawa):
 1. Manual/diagInvariants.tst
 1. Manual/ehrhartRing.tst
 1. Manual/exportNuminvs.tst 
 1. Manual/finiteDiagInvariants.tst
 1. Manual/intclMonIdeal.tst
 1. Manual/intclToricRing.tst
 1. Manual/intersectionValRingIdeals.tst
 1. Manual/intersectionValRings.tst
 1. Manual/normalToricRing.tst
 1. Manual/normaliz.tst
 1. Manual/readNmzData.tst
 1. Manual/showNuminvs.tst
 1. Manual/torusInvariants.tst

## On any 32-bit machine: 
 * Short/qhw_s.tst makes SW fail as follows due to "signal 6" (SIGABRT):
```
STDIN  50>  intvec vv=qhweight(id);
Singular : signal 6 (v: 0/ spielwiese ):
current line:>> intvec vv=qhweight(id);<<
Segment fault/Bus error occurred (r:12345678)
please inform the authors
trying to restart...
```

my gdb backtrace:
```
...
#3  0xf7db25ea in __mulvsi3 () from /usr/lib32/libgcc_s.so.1
#4  0x08344992 in ivReduce (imat=0x8727c98, rpiv=31, colpos=31, ready=99, all=129) at ../../../libpolys/misc/intvec.cc:541
#5  0x08343df0 in ivTriangIntern (imat=0x8727c98, ready=@0xffffa5fc: 99, all=@0xffffa5f8: 142)
    at ../../../libpolys/misc/intvec.cc:418
#6  0x082a7da6 in id_QHomWeight (id=0xf7b7c0e8, r=0xf7bf9118) at ../../../libpolys/polys/simpleideals.cc:1577
#7  0x08124f4e in kQHWeight (res=0xffffa6f0, v=0xffffa9a0) at ../../Singular/ipshell.cc:2887
#8  0x0810ae97 in iiExprArith1 (res=0xffffa6f0, a=0xffffa9a0, op=325) at ../../Singular/iparith.cc:7951
#9  0x080eaccb in yyparse () at grammar.y:661
#10 0x080e2fec in main (argc=2, argv=0xffffd404) at ../../Singular/tesths.cc:243
```

the problem is in #4 above:
```
539	      for (i=imat->cols();i>colpos;i--)
540	      {
541	        IMATELEM(*imat,j,i) = IMATELEM(*imat,j,i)*m1-    ///////// <------ BUG???
542	                              IMATELEM(*imat,rpiv,i)*m2;
543	      }
```

where `i = 99 & j = 124 & rpiv = 31` and `m1 = -1 & m2 = -1610612736`, besides `imat->cols(): 100`, `colpos: 31`...

The overflow is in the following code: `IMATELEM(*imat,rpiv,i)*m2 =  2 * (-1610612736)`

After fixing this code with a cast to unsigned int we come to:

```
#3  0xf7db2833 in __negvsi2 () from /usr/lib32/libgcc_s.so.1
#4  0x0834775d in ivGcd (a=3, b=-2147483648) at ../../../libpolys/misc/intvec.cc:646
#5  0x08347217 in ivRowContent (imat=0x872d5a8, rowpos=124, colpos=33) at ../../../libpolys/misc/intvec.cc:598
#6  0x08346e74 in ivReduce (imat=0x872d5a8, rpiv=32, colpos=32, ready=99, all=129) at ../../../libpolys/misc/intvec.cc:550
#7  0x08346274 in ivTriangIntern (imat=0x872d5a8, ready=@0xffffa5cc: 99, all=@0xffffa5c8: 142)
    at ../../../libpolys/misc/intvec.cc:419
#8  0x082aa908 in id_QHomWeight (id=0xf79fc0f8, r=0xf7a8d118) at ../../../libpolys/polys/simpleideals.cc:1585
#9  0x081258af in kQHWeight (res=0xffffa6c0, v=0xffffa970) at ../../Singular/ipshell.cc:2900
#10 0x0810b135 in iiExprArith1 (res=0xffffa6c0, a=0xffffa970, op=325) at ../../Singular/iparith.cc:7952
#11 0x080eaf4f in yyparse () at grammar.y:661
#12 0x080e3332 in main (argc=2, argv=0xffffd3d4) at ../../Singular/tesths.cc:249
```

the problem is than in :
```
641	static int ivGcd(int a,int b)
642	{
643	  int x;
644	
645	  if (a<0) a=-a;
646	  if (b<0) b=-b; //// <------ HERE!!!
647	  if (b>a)
648	  {
649	    x=b;
650	    b=a;
```
since `b = -2147483648`

## Only on flammo (not on mamawutz!!!): 

see the comments to (https://github.com/Singular/Sources/pull/236). Examples:

  * Manual/Cornacchia.tst
  * Manual/CornacchiaModified.tst
  * Manual/ShanksMestre.tst
  * Manual/ellipticAllPoints.tst
  * Manual/ellipticRandomCurve.tst
  * Manual/ellipticRandomPoint.tst
  * Manual/factorLenstraECM.tst
  * Manual/rootsModp.tst
  * Manual/squareRoot.tst

## There are some tests failing randomly already in master:

 1. Manual/normalToricRingFromBinomials.tst
 1. Manual/primeClosure.tst (TODO: Janko???)
 
## And only on 32-bit machines:

 1. Eliminations (order of output elements)
    * Manual/Elimination.tst, Old/m8ex.tst 
 