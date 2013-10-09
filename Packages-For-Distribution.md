TODO: create script for automatic generation of all the packages (below)

Steps: 

1. configure (use --prefix=...?)
1. make dist: generates source package
1. make install (use DESTDIR=...?): build tree
1. cut the treee into separate packages according to the following:
  * minimal binary (/bin/Singular, ..., including a dummy heml-index?): required for the rest of packages
  * devel  (/lib/*, /include/*) 
  * emacs (ESingular, .emacs*, ...)
  * shared (LIB/*.lib, help-index) - this one should be widely advertised as requires **minimal binary** and thus satisfies most of anybody's needs
1. optionally: if additional tools for generation are present, generate the following package:
  * doc (generated manual) - html manual pages + help index + ...?

TODO: fix naming schemata for all the packages
