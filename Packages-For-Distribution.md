TODO: create script for automatic generation of all the packages (below)

Steps: 

1. configure (use --prefix=...?)
1. make dist: generates _source package_
1. make install (use DESTDIR=...?): build tree
1. cut the tree into separate packages according to the following:
  * _minimal binary_ (/bin/Singular, ..., including a dummy heml-index?): required for the rest of packages
  * _devel_  (/lib/*, /include/*) 
  * _emacs_ (ESingular, .emacs*, ...)
  * _shared_ (LIB/*.lib, help-index) - this one should be widely advertised as requires **minimal binary** and thus satisfies most of anybody's needs
1. optionally: if additional tools for generation are present, generate the following package:
  * _doc_ (generated manual) - html manual pages + help index + ...?

ps: note that _shared_ needs help-index from _doc_

TODO: fix naming schemata for all the packages
