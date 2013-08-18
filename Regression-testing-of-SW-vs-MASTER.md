Test-suite: all runnable tests (master AND SW) in common: 2289 (TST/22.lst)

# Testing on 64-bit ArchLinux (dilbert)










## Note that

 * on 46 of which MASTER disagree: 
```
Buch/Example_1_9_31.tst, Plural/Syz-qso3-q3.tst, Short/ringmod2m.tst, Manual/equidimZ.tst, Manual/fwalk.tst Manual/primdecZ.tst, Manual/pwalk.tst, Manual/syz_BR_PLURAL_BR.tst &
New/bigints.tst New/print_minpoly.tst New/print_nc_relations.tst New/print_qring.tst New/subst_denoms.tst Old/algnorm.tst Old/longalg.tst Old/m139si.tst Old/m24si.tst Old/m35si.tst Old/zahlen0.tst Plural/AlgDep-qso3-dp.tst Short/brnoeth_s.tst Short/bug_div.tst Short/bug_newstruct.tst Short/bug_tr161.tst Short/bug_tr316.tst Short/elimlib_s.tst Short/equising_s.tst Short/gcd_univar_p_alpha_s.tst Short/gcdp_s.tst Short/ncfactor_example_all_procedures_s.tst Short/pyobject.tst Manual/AGcode_Omega.tst Manual/Long_coefficients.tst Manual/divideUnits.tst Manual/elim.tst Manual/facFirstShift.tst  Manual/gauss_col.tst Manual/gauss_row.tst Manual/listvar.tst Manual/number_declarations.tst Manual/number_expressions.tst Manual/pyramid.tst Manual/qslimgb.tst Manual/system.tst Manual/trapezoid.tst Manual/wurzel.tst 
```
 * whereas the following 10 are the current SW fails 
```
Buch/Example_1_9_31.tst, Plural/Syz-qso3-q3.tst, Short/ringmod2m.tst, Manual/equidimZ.tst, Manual/fwalk.tst,  Manual/primdecZ.tst, Manual/pwalk.tst, Manual/syz_BR_PLURAL_BR.tst &
Manual/realrad.tst, Manual/primeClosure.tst
```

It is also known that 
 * some tests produce random results: `Manual/normalToricRingFromBinomials.tst`
 * `Manual/primeClosure.tst` produce different results for 32 & 64 bit machines
