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
 * ~~Short/qhw_s.tst makes SW fail as follows due to "signal 6" (SIGABRT):~~ (fixed with `-fwrapv` for misc/intvec.cc)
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
 

# Further tasks:

## Windows build (Yue?, Janko?)
 * SW building direcftly on some Cygwin Windows machine 
 * Cross-compiling?

## Path names 
To be decided! Current installation tree:
```
<root>
├── bin
│   ├── change_cost
│   ├── ESingular
│   ├── gen_test
│   ├── libpolys-config
│   ├── libsingular-config
│   ├── LLL
│   ├── MOD
│   │   ├── bigintm_g.la
│   │   ├── bigintm_g.so -> bigintm_g.so.0.0.0
│   │   ├── bigintm_g.so.0 -> bigintm_g.so.0.0.0
│   │   ├── bigintm_g.so.0.0.0
│   │   ├── bigintm.la
│   │   ├── bigintm.so -> bigintm.so.0.0.0
│   │   ├── bigintm.so.0 -> bigintm.so.0.0.0
│   │   ├── bigintm.so.0.0.0
│   │   ├── syzextra_g.la
│   │   ├── syzextra_g.so -> syzextra_g.so.0.0.0
│   │   ├── syzextra_g.so.0 -> syzextra_g.so.0.0.0
│   │   ├── syzextra_g.so.0.0.0
│   │   ├── syzextra.la
│   │   ├── syzextra.so -> syzextra.so.0.0.0
│   │   ├── syzextra.so.0 -> syzextra.so.0.0.0
│   │   └── syzextra.so.0.0.0
│   ├── p_Procs_FieldGeneral_g.la
│   ├── p_Procs_FieldGeneral_g.so -> p_Procs_FieldGeneral_g.so.0.0.0
│   ├── p_Procs_FieldGeneral_g.so.0 -> p_Procs_FieldGeneral_g.so.0.0.0
│   ├── p_Procs_FieldGeneral_g.so.0.0.0
│   ├── p_Procs_FieldGeneral.la
│   ├── p_Procs_FieldGeneral.so -> p_Procs_FieldGeneral.so.0.0.0
│   ├── p_Procs_FieldGeneral.so.0 -> p_Procs_FieldGeneral.so.0.0.0
│   ├── p_Procs_FieldGeneral.so.0.0.0
│   ├── p_Procs_FieldIndep_g.la
│   ├── p_Procs_FieldIndep_g.so -> p_Procs_FieldIndep_g.so.0.0.0
│   ├── p_Procs_FieldIndep_g.so.0 -> p_Procs_FieldIndep_g.so.0.0.0
│   ├── p_Procs_FieldIndep_g.so.0.0.0
│   ├── p_Procs_FieldIndep.la
│   ├── p_Procs_FieldIndep.so -> p_Procs_FieldIndep.so.0.0.0
│   ├── p_Procs_FieldIndep.so.0 -> p_Procs_FieldIndep.so.0.0.0
│   ├── p_Procs_FieldIndep.so.0.0.0
│   ├── p_Procs_FieldQ_g.la
│   ├── p_Procs_FieldQ_g.so -> p_Procs_FieldQ_g.so.0.0.0
│   ├── p_Procs_FieldQ_g.so.0 -> p_Procs_FieldQ_g.so.0.0.0
│   ├── p_Procs_FieldQ_g.so.0.0.0
│   ├── p_Procs_FieldQ.la
│   ├── p_Procs_FieldQ.so -> p_Procs_FieldQ.so.0.0.0
│   ├── p_Procs_FieldQ.so.0 -> p_Procs_FieldQ.so.0.0.0
│   ├── p_Procs_FieldQ.so.0.0.0
│   ├── p_Procs_FieldZp_g.la
│   ├── p_Procs_FieldZp_g.so -> p_Procs_FieldZp_g.so.0.0.0
│   ├── p_Procs_FieldZp_g.so.0 -> p_Procs_FieldZp_g.so.0.0.0
│   ├── p_Procs_FieldZp_g.so.0.0.0
│   ├── p_Procs_FieldZp.la
│   ├── p_Procs_FieldZp.so -> p_Procs_FieldZp.so.0.0.0
│   ├── p_Procs_FieldZp.so.0 -> p_Procs_FieldZp.so.0.0.0
│   ├── p_Procs_FieldZp.so.0.0.0
│   ├── Singular
│   ├── Singularg
│   ├── solve_IP
│   ├── toric_ideal
│   └── TSingular
├── include
│   ├── factory
│   │   ├── cf_gmp.h
│   │   ├── cplusplus.h
│   │   ├── factoryconf.h
│   │   ├── factory.h
│   │   ├── libfac
│   │   │   └── libfac.h
│   │   └── templates
│   │       ├── ftmpl_array.h
│   │       ├── ftmpl_factor.h
│   │       ├── ftmpl_list.h
│   │       └── ftmpl_matrix.h
│   ├── findexec
│   │   ├── feFopen.h
│   │   ├── feResource.h
│   │   └── omFindExec.h
│   ├── omalloc
│   │   ├── mylimits.h
│   │   ├── omAllocDecl.h
│   │   ├── omAllocFunc.h
│   │   ├── omalloc.h
│   │   ├── omAllocPrivate.h
│   │   ├── omAllocSystem.h
│   │   ├── omBin.h
│   │   ├── omBinPage.h
│   │   ├── omConfig.h
│   │   ├── omDebug.h
│   │   ├── omDerivedConfig.h
│   │   ├── omError.h
│   │   ├── omGetBackTrace.h
│   │   ├── omInlineDecl.h
│   │   ├── omInline.h
│   │   ├── omList.h
│   │   ├── omMemOps.h
│   │   ├── omOpts.h
│   │   ├── omRet2Info.h
│   │   ├── omStats.h
│   │   ├── omStructs.h
│   │   └── omTables.h
│   └── singular
│       ├── coeffs
│       │   ├── bigintmat.h
│       │   ├── coeffs.h
│       │   ├── Enumerator.h
│       │   ├── ffields.h
│       │   ├── gnumpc.h
│       │   ├── gnumpfl.h
│       │   ├── longrat.h
│       │   ├── modulop.h
│       │   ├── mpr_complex.h
│       │   ├── mpr_global.h
│       │   ├── numbers.h
│       │   ├── rintegers.h
│       │   ├── rmodulo2m.h
│       │   ├── rmodulon.h
│       │   ├── shortfl.h
│       │   └── si_gmp.h
│       ├── kernel
│       │   ├── bbcone.h
│       │   ├── bbfan.h
│       │   ├── digitech.h
│       │   ├── eigenval.h
│       │   ├── f5c.h
│       │   ├── f5data.h
│       │   ├── f5gb.h
│       │   ├── f5lists.h
│       │   ├── fast_maps.h
│       │   ├── fast_mult.h
│       │   ├── febase.h
│       │   ├── fglmgauss.h
│       │   ├── fglm.h
│       │   ├── fglmvec.h
│       │   ├── gfan.h
│       │   ├── GMPrat.h
│       │   ├── hutil.h
│       │   ├── ideals.h
│       │   ├── khstd.h
│       │   ├── kInline.h
│       │   ├── kmatrix.h
│       │   ├── kstd1.h
│       │   ├── kstdfac.h
│       │   ├── kutil.h
│       │   ├── linearAlgebra.h
│       │   ├── longrat.h
│       │   ├── mod2.h
│       │   ├── modulop.h
│       │   ├── multicnt.h
│       │   ├── nc.h
│       │   ├── npolygon.h
│       │   ├── polys.h
│       │   ├── preimage.h
│       │   ├── ratgring.h
│       │   ├── ringgb.h
│       │   ├── semic.h
│       │   ├── shiftgb.h
│       │   ├── spectrum.h
│       │   ├── splist.h
│       │   ├── stairc.h
│       │   ├── structs.h
│       │   ├── syz.h
│       │   ├── tgbgauss.h
│       │   ├── tgb.h
│       │   ├── tgb_internal.h
│       │   ├── timer.h
│       │   ├── units.h
│       │   ├── walkMain.h
│       │   ├── walkProc.h
│       │   └── walkSupport.h
│       ├── misc
│       │   ├── auxiliary.h
│       │   ├── int64vec.h
│       │   ├── intvec.h
│       │   ├── mylimits.h
│       │   └── options.h
│       ├── numeric
│       │   ├── mpr_base.h
│       │   ├── mpr_inout.h
│       │   └── mpr_numeric.h
│       ├── polys
│       │   ├── clapconv.h
│       │   ├── clapsing.h
│       │   ├── coeffrings.h
│       │   ├── ext_fields
│       │   │   ├── algext.h
│       │   │   └── transext.h
│       │   ├── kbuckets.h
│       │   ├── matpol.h
│       │   ├── mod_raw.h
│       │   ├── monomials
│       │   │   ├── maps.h
│       │   │   ├── monomials.h
│       │   │   ├── p_polys.h
│       │   │   └── ring.h
│       │   ├── nc
│       │   │   ├── gb_hack.h
│       │   │   ├── nc.h
│       │   │   ├── ncSACache.h
│       │   │   ├── ncSAFormula.h
│       │   │   ├── ncSAMult.h
│       │   │   ├── sca.h
│       │   │   └── summator.h
│       │   ├── operations
│       │   │   └── pShallowCopyDelete.h
│       │   ├── PolyEnumerator.h
│       │   ├── prCopy.h
│       │   ├── sbuckets.h
│       │   ├── simpleideals.h
│       │   ├── sparsmat.h
│       │   ├── templates
│       │   │   ├── p_MemAdd.h
│       │   │   ├── p_MemCmp.h
│       │   │   └── p_Procs.h
│       │   └── weight.h
│       ├── reporter
│       │   └── reporter.h
│       └── Singular
│           ├── attrib.h
│           ├── bigintm.h
│           ├── blackbox.h
│           ├── Cache.h
│           ├── CacheImplementation.h
│           ├── cntrlc.h
│           ├── countedref.h
│           ├── distrib.h
│           ├── eigenval_ip.h
│           ├── fehelp.h
│           ├── feOpt.h
│           ├── feOptTab.h
│           ├── fglm.h
│           ├── gms.h
│           ├── grammar.h
│           ├── idrec.h
│           ├── interpolation.h
│           ├── ipconv.h
│           ├── ipid.h
│           ├── ipprint.h
│           ├── ipshell.h
│           ├── janet.h
│           ├── libparse.h
│           ├── libsingular.h
│           ├── linearAlgebra_ip.h
│           ├── links
│           │   ├── dbm_sl.h
│           │   ├── ndbm.h
│           │   ├── pipeLink.h
│           │   ├── s_buff.h
│           │   ├── sing_dbm.h
│           │   └── ssiLink.h
│           ├── lists.h
│           ├── locals.h
│           ├── maps_ip.h
│           ├── Minor.h
│           ├── MinorInterface.h
│           ├── MinorProcessor.h
│           ├── minpoly.h
│           ├── misc_ip.h
│           ├── mmalloc.h
│           ├── newstruct.h
│           ├── omSingularConfig.h
│           ├── pcv.h
│           ├── pyobject_setup.h
│           ├── run.h
│           ├── sdb.h
│           ├── silink.h
│           ├── sing_win.h
│           ├── slInit.h
│           ├── stype.h
│           ├── subexpr.h
│           ├── table.h
│           ├── tok.h
│           └── walk.h
├── lib
│   ├── libfactory-3.1.3.so
│   ├── libfactory.a
│   ├── libfactory_g-3.1.3.so
│   ├── libfactory_g.a
│   ├── libfactory_g.la
│   ├── libfactory_g.so -> libfactory_g-3.1.3.so
│   ├── libfactory.la
│   ├── libfactory.so -> libfactory-3.1.3.so
│   ├── libfindexec.a
│   ├── libfindexec_g.a
│   ├── libfindexec_g.la
│   ├── libfindexec_g.so -> libfindexec_g.so.0.0.0
│   ├── libfindexec_g.so.0 -> libfindexec_g.so.0.0.0
│   ├── libfindexec_g.so.0.0.0
│   ├── libfindexec.la
│   ├── libfindexec.so -> libfindexec.so.0.0.0
│   ├── libfindexec.so.0 -> libfindexec.so.0.0.0
│   ├── libfindexec.so.0.0.0
│   ├── libomalloc.a
│   ├── libomalloc_g.a
│   ├── libomalloc_g.la
│   ├── libomalloc_g.so -> libomalloc_g.so.0.0.0
│   ├── libomalloc_g.so.0 -> libomalloc_g.so.0.0.0
│   ├── libomalloc_g.so.0.0.0
│   ├── libomalloc.la
│   ├── libomalloc.so -> libomalloc.so.0.0.0
│   ├── libomalloc.so.0 -> libomalloc.so.0.0.0
│   ├── libomalloc.so.0.0.0
│   └── singular
│       ├── libcoeffs.a
│       ├── libcoeffs_g.a
│       ├── libcoeffs_g.la
│       ├── libcoeffs_g.so -> libcoeffs_g.so.0.0.0
│       ├── libcoeffs_g.so.0 -> libcoeffs_g.so.0.0.0
│       ├── libcoeffs_g.so.0.0.0
│       ├── libcoeffs.la
│       ├── libcoeffs.so -> libcoeffs.so.0.0.0
│       ├── libcoeffs.so.0 -> libcoeffs.so.0.0.0
│       ├── libcoeffs.so.0.0.0
│       ├── libkernel.a
│       ├── libkernel_g.a
│       ├── libkernel_g.la
│       ├── libkernel_g.so -> libkernel_g.so.0.0.0
│       ├── libkernel_g.so.0 -> libkernel_g.so.0.0.0
│       ├── libkernel_g.so.0.0.0
│       ├── libkernel.la
│       ├── libkernel.so -> libkernel.so.0.0.0
│       ├── libkernel.so.0 -> libkernel.so.0.0.0
│       ├── libkernel.so.0.0.0
│       ├── libmisc.a
│       ├── libmisc_g.a
│       ├── libmisc_g.la
│       ├── libmisc_g.so -> libmisc_g.so.0.0.0
│       ├── libmisc_g.so.0 -> libmisc_g.so.0.0.0
│       ├── libmisc_g.so.0.0.0
│       ├── libmisc.la
│       ├── libmisc.so -> libmisc.so.0.0.0
│       ├── libmisc.so.0 -> libmisc.so.0.0.0
│       ├── libmisc.so.0.0.0
│       ├── libnumeric.a
│       ├── libnumeric_g.a
│       ├── libnumeric_g.la
│       ├── libnumeric_g.so -> libnumeric_g.so.0.0.0
│       ├── libnumeric_g.so.0 -> libnumeric_g.so.0.0.0
│       ├── libnumeric_g.so.0.0.0
│       ├── libnumeric.la
│       ├── libnumeric.so -> libnumeric.so.0.0.0
│       ├── libnumeric.so.0 -> libnumeric.so.0.0.0
│       ├── libnumeric.so.0.0.0
│       ├── libpolys.a
│       ├── libpolys_g.a
│       ├── libpolys_g.la
│       ├── libpolys_g.so -> libpolys_g.so.0.0.0
│       ├── libpolys_g.so.0 -> libpolys_g.so.0.0.0
│       ├── libpolys_g.so.0.0.0
│       ├── libpolys.la
│       ├── libpolys.so -> libpolys.so.0.0.0
│       ├── libpolys.so.0 -> libpolys.so.0.0.0
│       ├── libpolys.so.0.0.0
│       ├── libreporter.a
│       ├── libreporter_g.a
│       ├── libreporter_g.la
│       ├── libreporter_g.so -> libreporter_g.so.0.0.0
│       ├── libreporter_g.so.0 -> libreporter_g.so.0.0.0
│       ├── libreporter_g.so.0.0.0
│       ├── libreporter.la
│       ├── libreporter.so -> libreporter.so.0.0.0
│       ├── libreporter.so.0 -> libreporter.so.0.0.0
│       ├── libreporter.so.0.0.0
│       ├── libSingular.a
│       ├── libSingular_g.a
│       ├── libSingular_g.la
│       ├── libSingular_g.so -> libSingular_g.so.0.0.0
│       ├── libSingular_g.so.0 -> libSingular_g.so.0.0.0
│       ├── libSingular_g.so.0.0.0
│       ├── libSingular.la
│       ├── libSingular.so -> libSingular.so.0.0.0
│       ├── libSingular.so.0 -> libSingular.so.0.0.0
│       └── libSingular.so.0.0.0
└── share
    ├── emacs
    │   ├── BUGS
    │   ├── ChangeLog
    │   ├── cmpl.pl
    │   ├── COPYING
    │   ├── ESingular.emacs21
    │   ├── lib.pl
    │   ├── Makefile.in
    │   ├── NEWS
    │   ├── singular.el
    │   ├── singular.el.decl
    │   └── singular.xpm
    ├── gftables
    │   ├── 10201
    │   ├── ...
    │   └── 961
    └── singular
        └── LIB
            ├── absfact.lib
            ├── ........lib
            └── zeroset.lib
```


