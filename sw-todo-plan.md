Commits:
  - many tests fail due to missing commits from master (see [[cherry]])!!!
    * either go through commits (a lot of commits)
    * or for each fail search missing stuff (dengerous!!!)
    
  = Examples of known failing tests and possibly missing commits:
  
  
  
    



Bugs:
Differences in GB-engine:
  - possibly different degree functions
  and/or
  - possibly different option selected
  (Tst/Old/res.tst,Tst/Old/res2.tst, Tst/Old/std_test.tst,
  Tst/Old/weight2.tst, Tst/Old/Zahlen0.tst(also (*))
  Tst/Old/Example_3_2_3.tst,
Maps between different rings
  - imap/fetch
  - map
stuff modifying the ring structure
  - Groebner walk: currently completely broken (Tst/Short/frwalk.tst)
  - ringsum (Tst/Short/ring*)
  - ring.lib
  - ringlist
  - introducing a new type for "coeff" ?
integer as coeff
  - ringtype versus cf->type
  (minAssZ, ringz, ...)
tranzedental extensions (*)
  - what is the "normal form"
  - when to normalize
  - general tests
  (Tst/Old/agnes.tst, Tst/Old/algnorm.tst,...)
integer linear algebra
  - qhweight/weights: overflow checks and/or use bigintmat
  (Tst/Short/qhw_s.tst)
--------------------------------------------------------
General
update libraries
  - needs to be ported from master, should be easy
loading modules/libs
  - needs to be ported from master
  - needs discussions about standard paths
parallel.lib/signal handling/ssi-links
  - needs to be ported from master
modstd.lib.loc,normal.lib,modnormal.lib
  - needs to be based on waitfirst/waitall/parallel.lib


