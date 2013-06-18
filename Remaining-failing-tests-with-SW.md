# Remaining failing tests with SW

**Note:** please check with the latest TC build whether a test has been already fixed and report the assigment resp. the fix. status here.

**Note:**  the following is as per recent TC / **64bit** testing!

**Note:** Running `Singular` with the following arguments in oder to get all the possible trace output:
`-c 'TRACE=3;option(prot);' -teq`

## Due to SW_Build: 14 / SW_Test_Default: 18 / Static: 39 (Debug: 281...?)

### Update (fractions output):                                                                                                                   
 * New/subst_denoms.tst                                                                                                                      

### Update (`< type of i: ?unknown type?` and `> attrib(result,\"isSB\",1);`):                                                                     
 * Manual/ModEqn.tst, Manual/StabEqn.tst, Manual/StabEqnId.tst                                                                               
 * Old/m139si.tst, Old/m24si.tst                                                                                                             
                                                                                                                                             
### Check results:                                                                                                                               
 * Manual/realrad.tst                                                                                                                        
                                                                                                                                             
### Normalization:                                                                                                                               
 * Manual/fwalk.tst, Manual/qslimgb.tst, Manual/syz_BR_PLURAL_BR.tst, Buch/Example_1_9_31.tst, Plural/Syz-qso3-q3.tst, Short/gcd0_s.tst
 * Manual/ArnoldAction.tst,  Manual/KSlinear.tst (Check results!)
 * Short/ringmod2m.tst (takes a bit longer)

### Order of elements:                                                                                                                           
 * Manual/pwalk.tst                                                                                                                          
 * Manual/primeClosure.tst (32/64 bit story & also in [master]) 

###  Additional failures in static version:

 * Fail quickly: Manual/endvfilt.tst,
Manual/fouriersystem.tst, Manual/Gauss-Manin_connection_1.tst, Manual/goodBasis.tst, Manual/monodromy.tst, Manual/qepcadsystem.tst, Manual/spectrum.tst, Manual/sppairs.tst, Manual/tmatrix.tst, Manual/vfilt.tst, Manual/vwfilt.tst

 * Run out of time: Manual/Gauss-Manin_connection.tst, Manual/monodromyB.tst, Manual/bernstein.tst, Short/gaussm_ex.tst, Short/monodromy_s.tst

 * Due to missing pyobject's: Manual/pyobject.tst, Manual/pyobject_declarations.tst, Manual/pyobject_expressions.tst, Manual/pyobject_operations.tst, Manual/pyobject_related_functions.tst	


## Wrong mathematics (??!)

**Note:** it seems that most of the problems are due to no normalization, mostly in case of a transcendental 
 field extension

### Normalization (i.e. during clearing content and/or denominators)
## Legacy Singular fails (on 64 bit vs 32 bit?): 

 * Manual/normalToricRingFromBinomials.tst (randomly fails/passes on master branch / snork 64bit!!!)

## Technical/software errors: Segment faults 
## Strange errors:
## Interpreter errors or not (re-)implemented features: sqrfree syntax change
### Alarm: Too long or recursion or memory corruption (Exit Status: 36352)
### ? no conversion from bigint to this field
### `? coeff sum not yet implemented`
### `? ring with polynomial data must be the base ring or compatible`

### `? // ** no square matrix` before `? leaving linalg.lib::inverse`

 * Manual/Gauss-Manin_connection_1.tst, Manual/endvfilt.tst, Manual/monodromy.tst, Manual/spectrum.tst,  Manual/sppairs.tst, Manual/tmatrix.tst, Manual/vfilt.tst, Manual/vwfilt.tst (disabled have_eigenval, Martin) ????

### ? wrong type declaration. type 'help poly;'
### ? cannot open `template.lib`
### ? `f` is undefined in kill

## The rest of existing tests:
### *BuchDL.lst*
### *Short.lst*

### *Buch.lst*
 * Buch/Example_1_9_31.tst (normalization over K(Q)?)

### *Plural.lst*
 * Plural/Syz-qso3-q3.tst, Plural/doc-syz.tst (too slow)	
