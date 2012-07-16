* development done on personal forks
* a few people with push access, who handle pull requests
* main repository hosts only _official_ master and spielwiese branches
* special repository for CI with TeamCity [(internal)](http://snork.mathematik.uni-kl.de:31111/): [Singular/spielwiese-ci](https://github.com/Singular/spielwiese-ci), see Oleksandr's [talk](http://www.mathematik.uni-kl.de/~motsak/talks/Software_development_CAS_Singular.pdf). The git commands for TC testing may look as follows: 
  * git remote add TC git@github.com:Singular/spielwiese-ci.git # initial setup
  * git push TC +HEAD:remote-run/your_TC_user_name/feature_name # testing with TC after a local commit  
  * git push TC +HEAD:remote-run**/no-ntl/**your_TC_user_name/feature_name # testing with TC after a local commit **without NTL**