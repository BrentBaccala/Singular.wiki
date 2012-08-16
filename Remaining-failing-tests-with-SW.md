# Remaining failing tests with SW

**Note:** please check with the latest TC build whether a test has been already fixed and report the assigment resp. the fix. status here.

**Note:**  the following is as per recent TC / **64bit** testing!

## Wrong mathematics (??!)

**Note:** it seems that most of the problems are due to no normalization, mostly in case of a transcendental 
 field extension

 * Old/algnorm.tst (normalization!: solving this will probably have a lot of impact on most others, anyone?)
 * Old/agnes.tst
 * Old/h4.tst (different tail terms in the result of `std` over F_{32003})
 * Old/palg.tst (alg. ext. of F_5 - wrong normalization after elim + std!)
 * Old/res.tst, Old/weight2.tst, Manual/Groebner_basis_conversion.tst (different prot-output of std/res/...)
 * Old/res2.tst
 * Old/std_test.tst
 * Manual/AGcode_Omega.tst
 * Manual/Qso3Casimir.tst, Manual/annfsParamBM.tst (-normalization!)
 * Manual/cgs.tst
 * Manual/divideUnits.tst
 * Manual/fitting.tst
 * Manual/flatteningStrat.tst
 * Manual/gauss_col.tst
 * Manual/groebner_and_std.tst
 * Manual/intersectZ.tst
 * Manual/leftInverse.tst
 * Manual/minAssZ.tst
 * Manual/primdecZ.tst
 * Manual/radicalZ.tst
 * Manual/realzero.tst
 * Manual/reduce_BR_PLURAL_BR.tst
 * Manual/rightInverse.tst
 * Manual/scheme.tst
 * Manual/stdhilb.tst
 * Manual/syz_BR_PLURAL_BR.tst
 * Manual/facFirstWeyl.tst, Manual/testNCfac.tst - wrong result (missing an item?) at ncfactor.lib::facFirstWeyl
 * Manual/primeClosure.tst

 * Manual/findifs_example.tst
 * Manual/grobcovold.tst (-normalization! + timing)
 * Manual/buildtreetoMaple.tst, Manual/cgsdrold.tst, Manual/qepcad.tst, Manual/qepcadsystem.tst (-normalization!)
 * Manual/fouriersystem.tst (-normalization!?)


 * Manual/CurveRes.tst: missing leading term: "x(1)*x(2)"!? (not a normalization issue??!)

 * ~~Manual/imageLattice.tst, Manual/int_operations.tst, Manual/integralSection.tst
Manual/preimageLattice.tst~~ were broken by 6993c8371c2a089de1e05f7e0a7e9ab0f8c76145: "fix: mod -> %, removed INTMOD_CMD (from master)" and fixed by 1d579f645ed6a1c4f08c80546ec23f4e273a7dde (fix: use c-% for mod and % for int)


 * ~~Manual/Deformations.tst, Manual/T_1.tst, Manual/deform.tst, Manual/matrixT1.tst, Manual/semiCMcod2.tst, Manual/versal.tst, Manual/primary_charp.tst, Manual/primary_charp_random.tst, Old/err5.tst, Old/moralex.tst, Old/mre.tst, Old/regul.tst~~ ??? (O.)

 * ~~Old/sre.tst~~ ??? (Hannes, https://github.com/Singular/Sources/issues/73)
 * ~~Manual/goodBasis.tst~~ (???)
 * ~~Manual/par2varRing.tst &=> Manual/groebner.tst~~ (poly Minpoly = minpoly; + map, Martin, O.)
 * ~~Manual/cantreetoMaple.tst, Manual/ParToVar.tst~~ (Martin + O.)

## Legacy Singular fails (on 64 bit vs 32 bit?): 

 * Manual/normalToricRingFromBinomials.tst

## Technical/software errors: Segment faults 

 * Manual/mp_res_mat.tst
 * Manual/frwalk.tst
 * ~~Manual/closureFrac.tst~~ (O.)
 * ~~Manual/Resolution_of_singularities.tst~~ (n_Int / ext. fields, O.)
 * ~~Manual/intersectionDiv.tst~~ (alg.ext, O)
 * ~~Manual/size.tst, Manual/texring.tst~~ (ederc)

## Strange errors:

 * Manual/sysNewton.tst: S(2)+sigma(1)*S(1) -->>> S(2)+sigma(1)*S(1)+0*sigma(2)??
 * ~~Manual/elimRing.tst~~ (?)

## Interpreter errors or not (re-)implemented features: sqrfree syntax change

 * ~~Manual/cgsdr.tst:~~ (O.) *NOTE: WHY was it fixed in MASTER but not here!??*

### Alarm: Too long or recursion or memory corruption (Exit Status: 36352)

 * Manual/paraPlaneCurve.tst
 * Manual/realrad.tst
 * Old/longalg.tst
 * Old/zahlen0.tst
 * ~~Manual/Gauss-Manin_connection.tst, Manual/bernstein.tst, Manual/monodromyB.tst~~ (minpoly?, algext?, rSum?)

### ? no conversion from bigint to this field

 * ~~New/bigints.tst~~ (Martin Lee) + TODO: test result has to be updated since legacy Singular was wrong there!

### `? coeff sum not yet implemented`

 * ~~Manual/grobcov.tst, ~~Manual/linear_relations.tst~~

### `? ring with polynomial data must be the base ring or compatible`

 * ~~Manual/assPrimes.tst, Manual/jungfib.tst, Manual/jungnormal.tst, Manual/jungresolve.tst~~ (tensor product of rings, Matrin & O.)



### `? // ** no square matrix` before `? leaving linalg.lib::inverse`
 * ~~Manual/Gauss-Manin_connection_1.tst, Manual/endvfilt.tst, Manual/monodromy.tst, Manual/spectrum.tst,  Manual/sppairs.tst, Manual/tmatrix.tst, Manual/vfilt.tst, Manual/vwfilt.tst~~ (disabled have_eigenval, Martin)

### ? wrong type declaration. type 'help poly;'

 * ~~Manual/hilbertSeries.tst,Manual/normalI.tst,Manual/multiDegResolution.tst~~ (denominator/numerator, O. + Martin)

### ? cannot open `template.lib`

 * ~~Manual/mdouble.tst,Manual/msum.tst,Manual/mtriple.tst~~ (need template.lib, O.)

### ? `f` is undefined in kill
 * ~~Manual/molien.tst, Manual/reynolds_molien.tst, Manual/secondary_charp.tst~~ (the map `f` was killed while setting `minpoly`, O.) ???


## The rest of existing tests:

*Note*: some of these tests are due to `minpoly`-related chage (missing objects after setting minpoly, e.g. `BuchDL/Ex_L6.tst`)

### *Buch.lst*
 * Buch/Example_1_9_31.tst (normalization over K(Q)?)
 * Buch/Example_3_2_3.tst, Buch/Example_7_3_14.tst (missing terms in the output!?)
 * Buch/Example_7_2_6.tst, Buch/Example_7_3_12.tst (different results...?)
 * Buch/Proc_4_6.tst -- an issue in cleardenom over trans. field ext. Q(x)! Short test is as follows:
```
ring s=(0,x),(e,g),lp; // ring over a trans. field ext. of Q: Q(x)!
poly p = 5*e-g2; simplify(p,1); p = _;
p; // e-1/5*g2
cleardenom(p);// WRONG result: e-1/5*g2, CORRECT: 5*e-g2!
```

### *BuchDL.lst*
 * BuchDL/Ex_L6.tst (minpoly=...;!) *easy to approach*
 * BuchDL/Sol_Exe_1.tst	(normalization/content/cleardenom?)	
 * BuchDL/Ex_App.tst, BuchDL/Ex_L9.tst, BuchDL/Sol_Exe_5.tst (too slow)

### *Plural.lst*
 * Plural/Syz-qso3-q3.tst, Plural/doc-syz.tst (too slow)	
 * Plural/dmod_lib.tst (different sorting of output elements)
 * Plural/doc-std.tst (normalization/content/cleardenom?)	

### *Short.lst*
 * Short/finvar_s.tst : easy printing error, e.g. 1*x or -1*x instead of x or -x...

 * Short/Zdim_s.tst : Segment fault (dim or std over arith. rings )
 * Short/allres_s.tst, Short/brnoeth_s.tst (too long)
 * ~~Short/bug_10.tst~~ (O.) alg. ext of Q with non-irreducible minpoly, simple test is as follows:
```
ring S=(0,m),x,dp;minpoly=m7-1;S; // alg. ext. of Q with 'm' s.th. m7-1 == 0
1/(m-1); // MUST produce 'zero divisor found - your minpoly is not irreducible'!
```
this is another Frank's bug, which is due to his assumption that minpoly is irreducible: 
see 'libpolys/polys/ext_fields/algext.cc' 
```
/* the gcd must be 1 since naMinpoly is irreducible and a != NULL: */
assume(naIsOne((number)theGcd, cf));
```
which is wrong here... 

 * Short/bug_15.tst	
 * Short/bug_17.tst	
 * Short/bug_31.tst	
 * Short/bug_42.tst	
 * Short/bug_46.tst	
 * Short/bug_50.tst	
 * Short/bug_51.tst	
 * Short/bug_c_dp.tst	
 * Short/bug_chinrem_mat.tst	
 * Short/bug_sres.tst	
 * Short/bug_tr224.tst	
 * Short/bug_tr300.tst	
 * Short/bug_tr357.tst: would not handle `~` in library file names (easy?)
 * Short/cyc5_lp.tst	
 * Short/decodegb.tst	
 * Short/equising_s.tst	
 * Short/finvarlb.tst	
 * Short/gcd0_s.tst	
 * Short/gcdp_s.tst	
 * Short/hilb_weights.tst	
 * Short/homolog_s.tst	
 * Short/imap.tst	
 * Short/modstd.tst	
 * Short/ncfactor_example_all_procedures_s.tst	
 * Short/ncfactor_inhomog_s.tst	
 * Short/normal.tst	
 * Short/polylib_s.tst	
 * Short/primdec_s.tst	
 * Short/primitiv_s.tst	
 * Short/qhw_s.tst	
 * Short/rInit.tst	
 * Short/rcyclic_17_32003_lp.tst	
 * Short/res_s.tst	
 * Short/resultantp_s.tst	
 * Short/ringlist-z.tst	
 * Short/ringmaps.tst	
 * Short/ringmod2m.tst	
 * Short/ringz.tst	
 * Short/solve_s.tst	
 * Short/std_s.tst	
 * Short/test_c_dp.tst