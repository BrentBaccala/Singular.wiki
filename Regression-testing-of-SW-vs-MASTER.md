Test-suite: all runnable tests (master AND SW) in common: 2289 (TST/22.lst)

# Testing on 64-bit ArchLinux (dilbert): master vs SW: default build vs SW: static build

## master build:
 * git commit: 280998e1dd86af9fa75d125474aeffebe461900e (fix: add rp in ordering description)
 * flags:

```
> Singular for x86_64-Linux version 3-1-6 (3160)  Aug 16 2013 01:51:32 with
>> factory(@(#) factoryVersion = 3.1.6),libfac(3.1.6,December 2012),
>> GMP(5.1),NTL(5.5.2),64bit,static readline,Plural,DBM, 
>> dynamic modules,dynamic p_Procs,OM_CHECK=0,OM_TRACK=0,random=1376854067
>> CC= gcc -O2 -w -fomit-frame-pointer -pipe -DNDEBUG -DOM_NDEBUG -Dx86_64_Linux -DHAVE_CONFIG_H,
>> CXX= g++ -O2 -w -fomit-frame-pointer -fno-rtti -I.. -I/GITHUB/w/MASTER -pipe -DNDEBUG -DOM_NDEBUG -Dx86_64_Linux -DHAVE_CONFIG_H (4.8.1 20130725 (prerelease))
```

## SW builds:
 * git commit: 5a4e17def42b997c5643711c5553f5008753b451 (chg: improve ntNormalize etc.)
 * default flags:
```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Aug 15 2013 02:32:44, SHA1: $Id$ with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){' -pipe -DOM_NDEBUG -DNDEBUG -O2 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default','-lpthread -lrt  -lgmp'},NTL(5.5.2){'','-lntl'},64bit,static readline,Plural,DBM,
>> dynamic modules,dynamic p_Procs,random=1376854212
>> AC_CONFIGURE_ARGS= --enable-omalloc --with-omalloc-dir=/mnt/DATA/GITHUB/w/SW/B.default/.. --with-omalloc-extra-dir=/mnt/DATA/GITHUB/w/SW/B.default --enable-omalloc-trust,
>> CC=gcc,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O2 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default,
>> CXX=g++,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O2 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fpermissive -fvisibility=default -fno-exceptions -fno-rtti,
>> DEFS:,CPPFLAGS:,
>> LDFLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O2 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -fno-exceptions -rdynamic -Wl,-undefined,dynamic_lookup,LIBS:-lreadline -lncurses -lpthread -lrt  (ver: 4.8.1 20130725 (prerelease))
```

 * static flags:
```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Aug 15 2013 14:01:43, SHA1: $Id$ with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){' -pipe -DOM_NDEBUG -DNDEBUG -O2 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default','-lpthread -lrt  -lgmp'},NTL(5.5.2){'','-lntl'},64bit,static readline,Plural,DBM,
>> random=1376854331
>> AC_CONFIGURE_ARGS= '--with-readline=static' '--disable-shared' '--enable-static' '--enable-p-procs-static' '--without-pic' '--with-python=embed' --enable-omalloc --with-omalloc-dir=/GITHUB/w/SW/B.static/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.static --enable-omalloc-trust,
>> CC=gcc,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O2 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default,
>> CXX=g++,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O2 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fpermissive -fvisibility=default -fno-exceptions -fno-rtti,
>> DEFS:,CPPFLAGS:,
>> LDFLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O2 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -fno-exceptions,LIBS:-lreadline -lncurses -lpthread -lrt  (ver: 4.8.1 20130725 (prerelease))
```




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
