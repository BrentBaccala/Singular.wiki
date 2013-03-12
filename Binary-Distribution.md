# Stuff related to binary distribution:

## Default Instalation Tree:

```
<PREFIX>
|
├── bin
│   ├── ESingular
│   ├── Singular
│   └── TSingular
|
├── libexec
│   └── singular
│       ├── bigintm.la
│       ├── bigintm.so -> bigintm.so.0.0.0
│       ├── bigintm.so.0 -> bigintm.so.0.0.0
│       ├── bigintm.so.0.0.0
│       ├── change_cost
│       ├── gen_test
│       ├── LLL
│       ├── p_Procs_FieldGeneral.la
│       ├── p_Procs_FieldGeneral.so -> p_Procs_FieldGeneral.so.0.0.0
│       ├── p_Procs_FieldGeneral.so.0 -> p_Procs_FieldGeneral.so.0.0.0
│       ├── p_Procs_FieldGeneral.so.0.0.0
│       ├── p_Procs_FieldIndep.la
│       ├── p_Procs_FieldIndep.so -> p_Procs_FieldIndep.so.0.0.0
│       ├── p_Procs_FieldIndep.so.0 -> p_Procs_FieldIndep.so.0.0.0
│       ├── p_Procs_FieldIndep.so.0.0.0
│       ├── p_Procs_FieldQ.la
│       ├── p_Procs_FieldQ.so -> p_Procs_FieldQ.so.0.0.0
│       ├── p_Procs_FieldQ.so.0 -> p_Procs_FieldQ.so.0.0.0
│       ├── p_Procs_FieldQ.so.0.0.0
│       ├── p_Procs_FieldZp.la
│       ├── p_Procs_FieldZp.so -> p_Procs_FieldZp.so.0.0.0
│       ├── p_Procs_FieldZp.so.0 -> p_Procs_FieldZp.so.0.0.0
│       ├── p_Procs_FieldZp.so.0.0.0
│       ├── pyobject.la
│       ├── pyobject.so
│       ├── solve_IP
│       ├── syzextra.la
│       ├── syzextra.so -> syzextra.so.0.0.0
│       ├── syzextra.so.0 -> syzextra.so.0.0.0
│       ├── syzextra.so.0.0.0
│       └── toric_ideal
|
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
    |
    ├── gftables
    │   ├── 10201
    │   ├── 1024
    │   ├── 10609
    │   ├── 11449
    │   ├── 11881
    │   ├── 121
    │   ├── 12167
    │   ├── 125
    │   ├── 12769
    │   ├── 128
    │   ├── 1331
    │   ├── 1369
    │   ├── 14641
    │   ├── 15625
    │   ├── 16
    │   ├── 16129
    │   ├── 16384
    │   ├── 16807
    │   ├── 1681
    │   ├── 169
    │   ├── 17161
    │   ├── 1849
    │   ├── 18769
    │   ├── 19321
    │   ├── 19683
    │   ├── 2048
    │   ├── 2187
    │   ├── 2197
    │   ├── 2209
    │   ├── 22201
    │   ├── 22801
    │   ├── 2401
    │   ├── 243
    │   ├── 24389
    │   ├── 24649
    │   ├── 25
    │   ├── 256
    │   ├── 26569
    │   ├── 27
    │   ├── 27889
    │   ├── 2809
    │   ├── 28561
    │   ├── 289
    │   ├── 29791
    │   ├── 29929
    │   ├── 3125
    │   ├── 32
    │   ├── 32041
    │   ├── 32761
    │   ├── 32768
    │   ├── 343
    │   ├── 3481
    │   ├── 361
    │   ├── 36481
    │   ├── 3721
    │   ├── 37249
    │   ├── 38809
    │   ├── 39601
    │   ├── 4
    │   ├── 4096
    │   ├── 44521
    │   ├── 4489
    │   ├── 49
    │   ├── 4913
    │   ├── 49729
    │   ├── 5041
    │   ├── 50653
    │   ├── 512
    │   ├── 51529
    │   ├── 52441
    │   ├── 529
    │   ├── 5329
    │   ├── 54289
    │   ├── 57121
    │   ├── 58081
    │   ├── 59049
    │   ├── 6241
    │   ├── 625
    │   ├── 63001
    │   ├── 64
    │   ├── 6561
    │   ├── 6859
    │   ├── 6889
    │   ├── 729
    │   ├── 7921
    │   ├── 8
    │   ├── 81
    │   ├── 8192
    │   ├── 841
    │   ├── 9
    │   ├── 9409
    │   └── 961
    |
    └── singular
        └── LIB
            ├── absfact.lib
            ├── ainvar.lib
            ├── aksaka.lib
            ├── alexpoly.lib
            ├── algebra.lib
            ├── all.lib
            ├── arcpoint.lib
            ├── assprimeszerodim.lib
            ├── atkins.lib
            ├── bfun.lib
            ├── brnoeth.lib
            ├── central.lib
            ├── cisimplicial.lib
            ├── classify.lib
            ├── compregb.lib
            ├── control.lib
            ├── crypto.lib
            ├── curvepar.lib
            ├── decodegb.lib
            ├── decomp.lib
            ├── deform.lib
            ├── derham.lib
            ├── dmodapp.lib
            ├── dmod.lib
            ├── dmodvar.lib
            ├── elim.lib
            ├── equising.lib
            ├── ffsolve.lib
            ├── findifs.lib
            ├── finitediff.lib
            ├── finvar.lib
            ├── fpadim.lib
            ├── freegb.lib
            ├── general.lib
            ├── gkdim.lib
            ├── gmspoly.lib
            ├── gmssing.lib
            ├── graphics.lib
            ├── grobcov.lib
            ├── groups.lib
            ├── grwalk.lib
            ├── help.cnf
            ├── hnoether.lib
            ├── homolog.lib
            ├── hyperel.lib
            ├── inout.lib
            ├── integralbasis.lib
            ├── intprog.lib
            ├── involut.lib
            ├── jacobson.lib
            ├── JMBTest.lib
            ├── JMSConst.lib
            ├── kskernel.lib
            ├── latex.lib
            ├── linalg.lib
            ├── lll.lib
            ├── locnormal.lib
            ├── makedbm.lib
            ├── matrix.lib
            ├── modnormal.lib
            ├── modstd.lib
            ├── mondromy.lib
            ├── monomialideal.lib
            ├── mprimdec.lib
            ├── mregular.lib
            ├── multigrading.lib
            ├── ncalg.lib
            ├── ncall.lib
            ├── ncdecomp.lib
            ├── ncfactor.lib
            ├── nctools.lib
            ├── noether.lib
            ├── normaliz.lib
            ├── normal.lib
            ├── ntsolve.lib
            ├── oldpolymake.lib
            ├── parallel.lib
            ├── paraplanecurves.lib
            ├── perron.lib
            ├── phindex.lib
            ├── pointid.lib
            ├── polybori.lib
            ├── poly.lib
            ├── presolve.lib
            ├── primdecint.lib
            ├── primdec.lib
            ├── primitiv.lib
            ├── qhmoduli.lib
            ├── qmatrix.lib
            ├── random.lib
            ├── realclassify.lib
            ├── realizationMatroids.lib
            ├── realrad.lib
            ├── reesclos.lib
            ├── resbinomial.lib
            ├── resgraph.lib
            ├── resjung.lib
            ├── resolve.lib
            ├── reszeta.lib
            ├── ringgb.lib
            ├── ring.lib
            ├── rinvar.lib
            ├── rootsmr.lib
            ├── rootsur.lib
            ├── sagbi.lib
            ├── schreyer.lib
            ├── sheafcoh.lib
            ├── signcond.lib
            ├── sing4ti2.lib
            ├── sing.lib
            ├── solve.lib
            ├── spcurve.lib
            ├── spectrum.lib
            ├── standard.lib
            ├── stratify.lib
            ├── surfacesignature.lib
            ├── surfex.lib
            ├── surf.lib
            ├── symodstd.lib
            ├── teachstd.lib
            ├── template.lib
            ├── toric.lib
            ├── triang.lib
            ├── tropical.lib
            ├── tst.lib
            ├── weierstr.lib
            └── zeroset.lib
```

Total: 8 directories, 264 files



