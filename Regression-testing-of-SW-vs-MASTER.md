# Testing on 64-bit ArchLinux (dilbert): master vs SW: default build vs SW: static build

## Flags:

 * Master:

```
> Singular for x86_64-Linux version 3-1-7 (3170)  Sep 13 2013 14:43:29 #3a9ffaf with
>> factory(@(#) factoryVersion = 3.1.6),libfac(3.1.6,December 2012),
>> GMP(5.1),NTL(5.5.2),FLINT(2.3),64bit,static readline,Plural,DBM,
>> dynamic modules,dynamic p_Procs,OM_CHECK=0,OM_TRACK=0,random=1380045847
>> CC= gcc -g -O2 -pipe -DNDEBUG -DOM_NDEBUG -Dx86_64_Linux -DHAVE_CONFIG_H,
>> CXX= g++ -O2 -w -fomit-frame-pointer -fno-rtti -I.. -I/GITHUB/w/MASTER -pipe -DNDEBUG -DOM_NDEBUG -Dx86_64_Linux -DHAVE_CONFIG_H (4.8.1 20130725 (prerelease))
```

 * SW static:

```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Sep 23 2013 20:21:20 #a50d4f8 with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){'','-lgmp'},NTL(5.5.2){'','-lntl'},FLINT(2.3){'',' -lflint -lmpfr -lmpir'},64bit,static readline,Plural,DBM,
>> random=1379991316
>> built-in modules: { staticdemo pyobject syzextra}
>> AC_CONFIGURE_ARGS =  '--with-readline=static' '--disable-shared' '--enable-static' '--enable-p-procs-static' '--without-pic' '--with-python=embed' '--enable-omalloc' '--with-omalloc-dir=/GITHUB/w/SW/B.static/..' '--with-omalloc-extra-dir=/GITHUB/w/SW/B.static' '--enable-omalloc-trust' --with-omalloc-dir=/GITHUB/w/SW/B.static/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.static --enable-omalloc-trust,
>> CC = gcc,FLAGS : -g -O2  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -funroll-loops,
>> CXX = g++,FLAGS :  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics -fno-enforce-eh-specs -fconserve-space -funroll-loops,
>> DEFS : ,CPPFLAGS : ,
>> LDFLAGS :  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -funroll-loops,LIBS : -lreadline -lncurses -lpthread -lrt  (ver: 4.8.1 20130725 (prerelease))
```

 * SW default:

```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Sep 23 2013 20:14:58 #a50d4f8 with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){'','-lgmp'},NTL(5.5.2){'','-lntl'},FLINT(2.3){'',' -lflint -lmpfr -lmpir'},64bit,static readline,Plural,DBM,
>> dynamic modules,dynamic p_Procs,random=1379997823
>> built-in modules: { staticdemo}
>> AC_CONFIGURE_ARGS =  '--enable-omalloc' '--with-omalloc-dir=/mnt/DATA/GITHUB/w/SW/B.default/..' '--with-omalloc-extra-dir=/mnt/DATA/GITHUB/w/SW/B.default' '--with-omalloc-dir=/GITHUB/w/SW/B.default/..' '--with-omalloc-extra-dir=/GITHUB/w/SW/B.default' '--enable-omalloc-trust' --with-omalloc-dir=/GITHUB/w/SW/B.default/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.default --enable-omalloc-trust,
>> CC = gcc,FLAGS : -g -O2  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -funroll-loops,
>> CXX = g++,FLAGS :  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics -fno-enforce-eh-specs -fconserve-space -funroll-loops,
>> DEFS : ,CPPFLAGS : ,
>> LDFLAGS :  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -funroll-loops -rdynamic -Wl,-undefined,dynamic_lookup,LIBS : -lreadline -lncurses -lpthread -lrt  (ver: 4.8.1 20130725 (prerelease))
```

## BM (all 2411 tests): 
 
 * Master (different to SW in 54 tests):
5769.10, 5794.24, 5767.82
 * SW static: 
5960.53, 5972.51, 5958.29
 * SW default: 
6018.68, 6023.01, 6025.64

## SDIFFs `-r tst_timer_1%3` (static and default among all 2411 tests): 30

```
pAddManyVarsManyL_l (default) :: new:863 old:873 diff:-10 %:-1
pAddManyVarsManyL_l (default) :: new:1016 old:873 diff:143 %:16
pAddManyVarsManyL_l (default) :: new:1059 old:873 diff:186 %:21

pAddManyVarsManyL_l (static) :: new:1008 old:873 diff:135 %:15
pAddManyVarsManyL_l (static) :: new:1017 old:873 diff:144 %:16
pAddManyVarsManyL_l (static) :: new:1058 old:873 diff:185 %:21

pAddManyVarsManyL_s (default) :: new:532 old:526 diff:6 %:1
pAddManyVarsManyL_s (default) :: new:632 old:526 diff:106 %:20
pAddManyVarsManyL_s (default) :: new:647 old:526 diff:121 %:23

pAddManyVarsManyL_s (static) :: new:532 old:526 diff:6 %:1
pAddManyVarsManyL_s (static) :: new:567 old:526 diff:41 %:7
pAddManyVarsManyL_s (static) :: new:640 old:526 diff:114 %:21
pAddManyVarsManyL_s (static) :: new:666 old:526 diff:140 %:26

AnnFD-sl2-10 (default) :: new:169 old:111 diff:58 %:52
AnnFD-sl2-10 (default) :: new:171 old:111 diff:60 %:54
AnnFD-sl2-10 (static) :: new:171 old:111 diff:60 %:54
AnnFD-sl2-10 (static) :: new:174 old:111 diff:63 %:56
AnnFD-sl2-15 (default) :: new:5206 old:3117 diff:2089 %:67
AnnFD-sl2-15 (default) :: new:5299 old:3117 diff:2182 %:70
AnnFD-sl2-15 (static) :: new:5191 old:3117 diff:2074 %:66
AnnFD-sl2-15 (static) :: new:5282 old:3117 diff:2165 %:69
ask (default) :: new:3460 old:3390 diff:70 %:2
ask (default) :: new:3549 old:3390 diff:159 %:4
ask (static) :: new:3463 old:3390 diff:73 %:2
ask (static) :: new:3570 old:3390 diff:180 %:5
bern5_slimgb (default) :: new:2203 old:1389 diff:814 %:58
bern5_slimgb (default) :: new:2211 old:1389 diff:822 %:59
bern5_slimgb (static) :: new:2157 old:1389 diff:768 %:55
bern5_slimgb (static) :: new:2172 old:1389 diff:783 %:56
bfctAnn (default) :: new:1069 old:363 diff:706 %:194
bfctAnn (default) :: new:1085 old:363 diff:722 %:198
bfctAnn (static) :: new:1096 old:363 diff:733 %:201
bfctAnn (static) :: new:1203 old:363 diff:840 %:231
bfctOneGB (default) :: new:139 old:89 diff:50 %:56
bfctOneGB (default) :: new:143 old:89 diff:54 %:60
bfctOneGB (static) :: new:141 old:89 diff:52 %:58
bfctOneGB (static) :: new:146 old:89 diff:57 %:64
bug_tr276 (default) :: new:1519 old:1283 diff:236 %:18
bug_tr276 (default) :: new:1534 old:1283 diff:251 %:19
bug_tr276 (static) :: new:1516 old:1283 diff:233 %:18
bug_tr276 (static) :: new:1529 old:1283 diff:246 %:19
cyclic_8_32003_dp_slimgb (default) :: new:3208 old:2914 diff:294 %:10
cyclic_8_32003_dp_slimgb (default) :: new:3241 old:2914 diff:327 %:11
cyclic_8_32003_dp_slimgb (static) :: new:3212 old:2914 diff:298 %:10
cyclic_8_32003_dp_slimgb (static) :: new:3218 old:2914 diff:304 %:10
det_minor (default) :: new:308 old:67 diff:241 %:359
det_minor (default) :: new:312 old:67 diff:245 %:365
det_minor (static) :: new:309 old:67 diff:242 %:361
det_minor (static) :: new:312 old:67 diff:245 %:365
Ex_L3 (default) :: new:4713 old:4518 diff:195 %:4
Ex_L3 (default) :: new:4725 old:4518 diff:207 %:4
Ex_L3 (static) :: new:4719 old:4518 diff:201 %:4
Ex_L3 (static) :: new:4785 old:4518 diff:267 %:5
finvar_l (default) 4:: new:8675 old:8300 diff:375 %:4
finvar_l (default) 4:: new:8689 old:8300 diff:389 %:4
finvar_l (static) 4:: new:8696 old:8300 diff:396 %:4
finvar_l (static) 4:: new:8796 old:8300 diff:496 %:5
gcd_univar_p_create (default) :: new:3837 old:3478 diff:359 %:10
gcd_univar_p_create (default) :: new:3856 old:3478 diff:378 %:10
gcd_univar_p_create (static) :: new:3829 old:3478 diff:351 %:10
gcd_univar_p_create (static) :: new:3856 old:3478 diff:378 %:10
hnoether_l (default) :: new:636 old:445 diff:191 %:42
hnoether_l (default) :: new:645 old:445 diff:200 %:44
hnoether_l (static) :: new:634 old:445 diff:189 %:42
hnoether_l (static) :: new:636 old:445 diff:191 %:42
locnormal (default) :: new:29838 old:23149 diff:6689 %:28
locnormal (default) :: new:29867 old:23149 diff:6718 %:29
locnormal (static) :: new:29850 old:23149 diff:6701 %:28
locnormal (static) :: new:29977 old:23149 diff:6828 %:29
modnormal (default) :: new:8813 old:8342 diff:471 %:5
modnormal (default) :: new:8844 old:8342 diff:502 %:6
modnormal (static) :: new:8692 old:8342 diff:350 %:4
modnormal (static) :: new:8727 old:8342 diff:385 %:4
monodromy_l (default) 2:: new:581 old:516 diff:65 %:12
monodromy_l (default) 2:: new:587 old:516 diff:71 %:13
monodromy_l (static) 2:: new:583 old:516 diff:67 %:12
monodromy_l (static) 2:: new:592 old:516 diff:76 %:14
noon8_32003_dp_slimgb (default) :: new:1084 old:1028 diff:56 %:5
noon8_32003_dp_slimgb (default) :: new:1090 old:1028 diff:62 %:6
noon8_32003_dp_slimgb (static) :: new:1078 old:1028 diff:50 %:4
noon8_32003_dp_slimgb (static) :: new:1092 old:1028 diff:64 %:6
noon9_32003_dp_slimgb (default) :: new:12419 old:11744 diff:675 %:5
noon9_32003_dp_slimgb (default) :: new:12457 old:11744 diff:713 %:6
noon9_32003_dp_slimgb (static) :: new:12371 old:11744 diff:627 %:5
noon9_32003_dp_slimgb (static) :: new:12402 old:11744 diff:658 %:5
noon9_32003_dp_std (default) :: new:3123 old:2982 diff:141 %:4
noon9_32003_dp_std (default) :: new:3142 old:2982 diff:160 %:5
noon9_32003_dp_std (static) :: new:3138 old:2982 diff:156 %:5
noon9_32003_dp_std (static) :: new:3153 old:2982 diff:171 %:5
paraplan (default) :: new:26748 old:21824 diff:4924 %:22
paraplan (default) :: new:26756 old:21824 diff:4932 %:22
paraplan (static) :: new:26660 old:21824 diff:4836 %:22
paraplan (static) :: new:27276 old:21824 diff:5452 %:24
primdec3 (default) :: new:11566 old:8782 diff:2784 %:31
primdec3 (default) :: new:11638 old:8782 diff:2856 %:32
primdec3 (static) :: new:11563 old:8782 diff:2781 %:31
primdec3 (static) :: new:11609 old:8782 diff:2827 %:32
rcyclic_17_32003_lp (default) :: new:1501 old:1302 diff:199 %:15
rcyclic_17_32003_lp (default) :: new:1508 old:1302 diff:206 %:15
rcyclic_17_32003_lp (static) :: new:1496 old:1302 diff:194 %:14
rcyclic_17_32003_lp (static) :: new:1506 old:1302 diff:204 %:15
resol1 (default) :: new:49157 old:40019 diff:9138 %:22
resol1 (default) :: new:49413 old:40019 diff:9394 %:23
resol1 (static) :: new:46860 old:40019 diff:6841 %:17
resol1 (static) :: new:47076 old:40019 diff:7057 %:17
resol6 (default) :: new:1295 old:1105 diff:190 %:17
resol6 (default) :: new:1296 old:1105 diff:191 %:17
resol6 (static) :: new:1214 old:1105 diff:109 %:9
resol6 (static) :: new:1218 old:1105 diff:113 %:10
SannfsBFCT (default) :: new:1144 old:322 diff:822 %:255
SannfsBFCT (default) :: new:1156 old:322 diff:834 %:259
SannfsBFCT (static) :: new:1185 old:322 diff:863 %:268
SannfsBFCT (static) :: new:1239 old:322 diff:917 %:284
sheafcoh_l (default) :: new:2228 old:2184 diff:44 %:2
sheafcoh_l (default) :: new:2251 old:2184 diff:67 %:3
sheafcoh_l (static) :: new:2340 old:2184 diff:156 %:7
sheafcoh_l (static) :: new:2358 old:2184 diff:174 %:7
triang_l (default) :: new:1085 old:990 diff:95 %:9
triang_l (default) :: new:1098 old:990 diff:108 %:10
triang_l (static) :: new:1104 old:990 diff:114 %:11
triang_l (static) :: new:1114 old:990 diff:124 %:12
TwoGB-g2-3 (default) :: new:397 old:294 diff:103 %:35
TwoGB-g2-3 (default) :: new:403 old:294 diff:109 %:37
TwoGB-g2-3 (static) :: new:405 old:294 diff:111 %:37
TwoGB-g2-3 (static) :: new:412 old:294 diff:118 %:40
```

### Memory(2) changes (`-r tst_memory_2%2`):

 * SW > Master: 31
 
```
bern5_slimgb (default) :: new:19063848 old:12747336 diff:6316512 %:49
bern5_slimgb (static) :: new:19063704 old:12747336 diff:6316368 %:49
bfctSyz (default) :: new:2453504 old:2372856 diff:80648 %:3
bfctSyz (static) :: new:2449408 old:2372856 diff:76552 %:3
bug_40 (default) :: new:9449472 old:5308416 diff:4141056 %:78
bug_40 (static) :: new:9424896 old:5308416 diff:4116480 %:77
classify_l (default) :: new:5689344 old:5500752 diff:188592 %:3
classify_l (static) :: new:5689080 old:5500752 diff:188328 %:3
det_minor (default) :: new:14249984 old:12005376 diff:2244608 %:18
det_minor (static) :: new:14245888 old:12005376 diff:2240512 %:18
eliminate_8 (default) :: new:5857952 old:5491160 diff:366792 %:6
eliminate_8 (static) :: new:5857952 old:5491160 diff:366792 %:6
Ex_L9 (default) :: new:8802304 old:8486912 diff:315392 %:3
finduni (default) :: new:29630464 old:4512640 diff:25117824 %:556
finduni (static) :: new:29626368 old:4512640 diff:25113728 %:556
irred_secondary_char0 (default) :: new:2465792 old:2390896 diff:74896 %:3
jmsconst (default) :: new:3862900736 old:1488977920 diff:2373922816 %:159
jmsconst (static) :: new:3862974464 old:1488977920 diff:2373996544 %:159
modnormal (default) :: new:281083904 old:167747584 diff:113336320 %:67
modnormal (static) :: new:281116672 old:167747584 diff:113369088 %:67
monodromy_l (default) :: new:17588224 old:16851520 diff:736704 %:4
monodromy_l (static) :: new:17534976 old:16851520 diff:683456 %:4
monomial_l (default) :: new:6492160 old:6123520 diff:368640 %:6
monomial_l (static) :: new:6598656 old:6123520 diff:475136 %:7
pyobject (default) :: new:3444736 old:2256632 diff:1188104 %:52
pyobject (static) :: new:3436544 old:2256632 diff:1179912 %:52
pyobject_declarations (default) :: new:3444736 old:2256632 diff:1188104 %:52
pyobject_declarations (static) :: new:3436544 old:2256632 diff:1179912 %:52
pyobject_expressions (default) :: new:3444736 old:2256632 diff:1188104 %:52
pyobject_expressions (static) :: new:3436544 old:2256632 diff:1179912 %:52
pyobject_operations (default) :: new:3444736 old:2256632 diff:1188104 %:52
pyobject_operations (static) :: new:3436544 old:2256632 diff:1179912 %:52
pyobject_related_functions (default) :: new:3444736 old:2256632 diff:1188104 %:52
pyobject_related_functions (static) :: new:3436544 old:2256632 diff:1179912 %:52
python_eval (default) :: new:3444736 old:2256632 diff:1188104 %:52
python_eval (static) :: new:3436544 old:2256632 diff:1179912 %:52
python_import (default) :: new:3444736 old:2256632 diff:1188104 %:52
python_import (static) :: new:3436544 old:2256632 diff:1179912 %:52
python_run (default) :: new:3444736 old:2256632 diff:1188104 %:52
python_run (static) :: new:3436544 old:2256632 diff:1179912 %:52
resol2 (default) :: new:55713792 old:43094016 diff:12619776 %:29
resol2 (static) :: new:55693312 old:43094016 diff:12599296 %:29
resol3 (default) :: new:64161320 old:49455864 diff:14705456 %:29
resol3 (default) :: new:64161328 old:49455864 diff:14705464 %:29
resol3 (static) :: new:64161072 old:49455864 diff:14705208 %:29
resol4 (default) :: new:36765696 old:15761408 diff:21004288 %:133
resol4 (static) :: new:36757504 old:15761408 diff:20996096 %:133
resol5 (default) :: new:72228864 old:55345152 diff:16883712 %:30
resol5 (static) :: new:72040448 old:55345152 diff:16695296 %:30
resol6 (default) :: new:30555632 old:28256264 diff:2299368 %:8
resol6 (static) :: new:30555376 old:28256264 diff:2299112 %:8
resol7 (default) :: new:78880640 old:57883480 diff:20997160 %:36
resol7 (static) :: new:78880384 old:57883480 diff:20996904 %:36
slim_invariant_elim (static) :: new:17104896 old:16314368 diff:790528 %:4
std_l (default) :: new:2740224 old:2535424 diff:204800 %:8
std_l (static) :: new:2736128 old:2535424 diff:200704 %:7
TwoGB-g2-3 (default) :: new:4814736 old:4664240 diff:150496 %:3
TwoGB-g2-3 (static) :: new:4814576 old:4664240 diff:150336 %:3
zetaDL (default) :: new:13542000 old:9338880 diff:4203120 %:45
zetaDL (static) :: new:13557760 old:9338880 diff:4218880 %:45

``` 

 * SW < Master: 21
 
```
AlgDep-qso3-dp (default) :: new:6475976 old:65174896 diff:-58698920 %:-90
AlgDep-qso3-dp (static) :: new:6475800 old:65174896 diff:-58699096 %:-90
bardet_probl_l (default) :: new:88956928 old:172810240 diff:-83853312 %:-48
bardet_probl_l (static) :: new:88952832 old:172810240 diff:-83857408 %:-48
bernsteinLift (default) :: new:2291240 old:4364112 diff:-2072872 %:-47
bernsteinLift (static) :: new:2291240 old:4364112 diff:-2072872 %:-47
brnoeth_l (default) :: new:8212480 old:10268672 diff:-2056192 %:-20
brnoeth_l (static) :: new:8208384 old:10268672 diff:-2060288 %:-20
brnoeth_s (default) :: new:36556800 old:44912640 diff:-8355840 %:-18
brnoeth_s (static) :: new:36540416 old:44912640 diff:-8372224 %:-18
cohn3_0_dp_std (default) :: new:17227776 old:34693120 diff:-17465344 %:-50
cohn3_0_dp_std (static) :: new:17403904 old:34693120 diff:-17289216 %:-49
Ex_L3 (default) :: new:18448384 old:39120896 diff:-20672512 %:-52
Ex_L3 (static) :: new:18513920 old:39120896 diff:-20606976 %:-52
finvar_l (default) :: new:7127040 old:8122368 diff:-995328 %:-12
finvar_l (static) :: new:7090176 old:8122368 diff:-1032192 %:-12
groebner_l (default) :: new:4489216 old:8626176 diff:-4136960 %:-47
groebner_l (static) :: new:4485120 old:8626176 diff:-4141056 %:-48
hairer_2_0_dp_std (default) :: new:22175744 old:26177536 diff:-4001792 %:-15
hairer_2_0_dp_std (static) :: new:22179840 old:26177536 diff:-3997696 %:-15
hnoether_l (default) :: new:149790848 old:252530688 diff:-102739840 %:-40
hnoether_l (static) :: new:149811200 old:252530688 diff:-102719488 %:-40
locnormal (default) :: new:48713728 old:55873536 diff:-7159808 %:-12
locnormal (static) :: new:50679808 old:55873536 diff:-5193728 %:-9
minor_l (default) :: new:21284384 old:40148944 diff:-18864560 %:-46
minor_l (static) :: new:21284240 old:40148944 diff:-18864704 %:-46
mult_general1 (default) :: new:4378704 old:6451336 diff:-2072632 %:-32
mult_general1 (static) :: new:4378536 old:6451336 diff:-2072800 %:-32
mult_skew1 (default) :: new:2281264 old:4354064 diff:-2072800 %:-47
mult_skew1 (static) :: new:2281264 old:4354064 diff:-2072800 %:-47
paraplan (default) :: new:76996608 old:100548608 diff:-23552000 %:-23
paraplan_s (default) :: new:2542976 old:2646016 diff:-103040 %:-3
paraplan_s (static) :: new:2542976 old:2646016 diff:-103040 %:-3
paraplan (static) :: new:78155776 old:100548608 diff:-22392832 %:-22
primdec3 (default) :: new:44195840 old:50196480 diff:-6000640 %:-11
primdec3 (static) :: new:44617728 old:50196480 diff:-5578752 %:-11
resol1 (default) :: new:151773184 old:214777856 diff:-63004672 %:-29
resol1 (static) :: new:153870336 old:214777856 diff:-60907520 %:-28
ringmod2m (default) :: new:2518216 old:2695816 diff:-177600 %:-6
ringmod2m (static) :: new:2518216 old:2695816 diff:-177600 %:-6
versal (default) :: new:17227776 old:34693120 diff:-17465344 %:-50
```


## With Martin's changes: 

 * Default_slimgb:
```
Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Sep 25 2013 18:57:21 #3df6c01 with
> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){'','-lgmp'},NTL(5.5.2){'','-lntl'},FLINT(2.3){'',' -lflint -lmpfr -lmpir'},64bit,static readline,Plural,DBM,
> dynamic modules,dynamic p_Procs,random=1380134818
> built-in modules: { staticdemo}
> AC_CONFIGURE_ARGS =  --enable-omalloc --with-omalloc-dir=/GITHUB/w/SW/B.slimgb/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.slimgb --enable-omalloc-trust,
> CC = gcc,FLAGS : -g -O2  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -funroll-loops,
> CXX = g++,FLAGS :  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics -fno-enforce-eh-specs -fconserve-space -funroll-loops,
> DEFS : ,CPPFLAGS : ,
> LDFLAGS :  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -funroll-loops -rdynamic -Wl,-undefined,dynamic_lookup,LIBS : -lreadline -lncurses -lpthread -lrt  (ver: 4.8.1 20130725 (prerelease))
```

 * 24 regressions (min/max after 3 rounds):

```
pAddManyVarsManyL_l :: new:1012 old:873 diff:139 %:15

AnnFD-sl2-10 :: new:167 old:111 diff:56 %:50
AnnFD-sl2-10 :: new:170 old:111 diff:59 %:53
AnnFD-sl2-15 :: new:5153 old:3117 diff:2036 %:65
AnnFD-sl2-15 :: new:5257 old:3117 diff:2140 %:68
ask :: new:3455 old:3390 diff:65 %:1
ask :: new:3500 old:3390 diff:110 %:3
bfctAnn :: new:1067 old:363 diff:704 %:193
bfctAnn :: new:1068 old:363 diff:705 %:194
bfctOneGB :: new:140 old:89 diff:51 %:57
bfctOneGB :: new:143 old:89 diff:54 %:60
bug_tr276 :: new:1511 old:1283 diff:228 %:17
bug_tr276 :: new:1522 old:1283 diff:239 %:18
det_minor :: new:308 old:67 diff:241 %:359
det_minor :: new:314 old:67 diff:247 %:368
Ex_L3 :: new:4684 old:4518 diff:166 %:3
Ex_L3 :: new:4754 old:4518 diff:236 %:5
finvar_l 4:: new:8666 old:8300 diff:366 %:4
finvar_l 4:: new:8783 old:8300 diff:483 %:5
gcd_univar_p_create :: new:3813 old:3478 diff:335 %:9
gcd_univar_p_create :: new:3836 old:3478 diff:358 %:10
hnoether_l :: new:638 old:445 diff:193 %:43
hnoether_l :: new:640 old:445 diff:195 %:43
locnormal :: new:29786 old:23149 diff:6637 %:28
locnormal :: new:29840 old:23149 diff:6691 %:28
modnormal :: new:8805 old:8342 diff:463 %:5
modnormal :: new:8869 old:8342 diff:527 %:6
monodromy_l 2:: new:583 old:516 diff:67 %:12
monodromy_l 2:: new:591 old:516 diff:75 %:14
noon9_32003_dp_std :: new:3147 old:2982 diff:165 %:5
noon9_32003_dp_std :: new:3159 old:2982 diff:177 %:5
paraplan :: new:26640 old:21824 diff:4816 %:22
paraplan :: new:26942 old:21824 diff:5118 %:23
primdec3 :: new:11551 old:8782 diff:2769 %:31
primdec3 :: new:11566 old:8782 diff:2784 %:31
resol1 :: new:49195 old:40019 diff:9176 %:22
resol1 :: new:49281 old:40019 diff:9262 %:23
resol6 :: new:1286 old:1105 diff:181 %:16
resol6 :: new:1296 old:1105 diff:191 %:17
SannfsBFCT :: new:1146 old:322 diff:824 %:255
SannfsBFCT :: new:1151 old:322 diff:829 %:257
sheafcoh_l :: new:2229 old:2184 diff:45 %:2
sheafcoh_l :: new:2240 old:2184 diff:56 %:2
triang_l :: new:1087 old:990 diff:97 %:9
triang_l :: new:1098 old:990 diff:108 %:10
TwoGB-g2-3 :: new:399 old:294 diff:105 %:35
TwoGB-g2-3 :: new:406 old:294 diff:112 %:38
```


# Older parts:



## MASTER build:
 * Last (9c3ef7e on 2013-08-20 16:39:26 +0200 by Hans Schoenemann: "fix: typo"):
```
> Singular for x86_64-Linux version 3-1-7 (3170)  Aug 20 2013 17:55:26 with
>> factory(@(#) factoryVersion = 3.1.6),libfac(3.1.6,December 2012),
>> GMP(5.1),NTL(5.5.2),64bit,static readline,Plural,DBM,
>> dynamic modules,dynamic p_Procs,OM_CHECK=0,OM_TRACK=0,random=1377018892
>> CC= gcc -O2 -w -fomit-frame-pointer -pipe -DNDEBUG -DOM_NDEBUG -Dx86_64_Linux -DHAVE_CONFIG_H,
>> CXX= g++ -O2 -w -fomit-frame-pointer -fno-rtti -I.. -I/GITHUB/w/MASTER -pipe -DNDEBUG -DOM_NDEBUG -Dx86_64_Linux -DHAVE_CONFIG_H (4.8.1 20130725 (prerelease))
```

 * 280998e "fix: add rp in ordering description":
```
> Singular for x86_64-Linux version 3-1-6 (3160)  Aug 16 2013 01:51:32 with
>> factory(@(#) factoryVersion = 3.1.6),libfac(3.1.6,December 2012),
>> GMP(5.1),NTL(5.5.2),64bit,static readline,Plural,DBM, 
>> dynamic modules,dynamic p_Procs,OM_CHECK=0,OM_TRACK=0,random=1376854067
>> CC= gcc -O2 -w -fomit-frame-pointer -pipe -DNDEBUG -DOM_NDEBUG -Dx86_64_Linux -DHAVE_CONFIG_H,
>> CXX= g++ -O2 -w -fomit-frame-pointer -fno-rtti -I.. -I/GITHUB/w/MASTER -pipe -DNDEBUG -DOM_NDEBUG -Dx86_64_Linux -DHAVE_CONFIG_H (4.8.1 20130725 (prerelease))
```


## SW builds:

* Last (90df7cf on 2013-08-20 13:30:50 +0200 by Hans Schoenemann: "fix: by gpfister: extractZ"):

Default build flags: 
```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Aug 20 2013 14:32:17, SHA1: $Id$ with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){' -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions','-lpthread -lrt  -lgmp'},NTL(5.5.2){'','-lntl'},64bit,static readline,Plural,DBM,
>> dynamic modules,dynamic p_Procs,random=1377017308
>> AC_CONFIGURE_ARGS= '--enable-omalloc' '--with-omalloc-dir=/mnt/DATA/GITHUB/w/SW/B.default/..' '--with-omalloc-extra-dir=/mnt/DATA/GITHUB/w/SW/B.default' '--with-omalloc-dir=/GITHUB/w/SW/B.default/..' '--with-omalloc-extra-dir=/GITHUB/w/SW/B.default' '--enable-omalloc-trust' --with-omalloc-dir=/GITHUB/w/SW/B.default/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.default --enable-omalloc-trust,
>> CC=gcc,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions,
>> CXX=g++,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics -fno-enforce-eh-specs -fconserve-space,
>> DEFS:,CPPFLAGS:,
>> LDFLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -rdynamic -Wl,-undefined,dynamic_lookup,LIBS:-lreadline -lncurses -lpthread -lrt  (ver: 4.8.1 20130725 (prerelease))
```

Static build flags:
```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Aug 20 2013 14:20:00, SHA1: $Id$ with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){' -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions','-lpthread -lrt  -lgmp'},NTL(5.5.2){'','-lntl'},64bit,static readline,Plural,DBM,
>> random=1377017322
>> AC_CONFIGURE_ARGS= '--with-readline=static' '--disable-shared' '--enable-static' '--enable-p-procs-static' '--without-pic' '--with-python=embed' '--enable-omalloc' '--with-omalloc-dir=/GITHUB/w/SW/B.static/..' '--with-omalloc-extra-dir=/GITHUB/w/SW/B.static' '--enable-omalloc-trust' --with-omalloc-dir=/GITHUB/w/SW/B.static/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.static --enable-omalloc-trust,
>> CC=gcc,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions,
>> CXX=g++,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics -fno-enforce-eh-specs -fconserve-space,
>> DEFS:,CPPFLAGS:,
>> LDFLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions,LIBS:-lreadline -lncurses -lpthread -lrt  (ver: 4.8.1 20130725 (prerelease))
```

I also tested a SW built with clang (with was a bit worse than corresponding gcc-builds):

 1. Default: 
```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Aug 21 2013 00:18:22, SHA1: $Id$ with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){' -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics','-lpthread -lrt  -lgmp'},NTL(5.5.2){'','-lntl'},64bit,static readline,Plural,DBM,
>> dynamic modules,dynamic p_Procs,random=1377101953
>> AC_CONFIGURE_ARGS= 'CC=clang' 'CXX=clang++' --enable-omalloc --with-omalloc-dir=/GITHUB/w/SW/B.llvm/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.llvm --enable-omalloc-trust,
>> CC=clang,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics,
>> CXX=clang++,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics,
>> DEFS:,CPPFLAGS:,
>> LDFLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics -rdynamic -Wl,-undefined,dynamic_lookup,LIBS:-lreadline -lncurses -lpthread -lrt  (ver: 4.2.1 Compatible Clang 3.3 (tags/RELEASE_33/final))
```

 1. Static:
```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Aug 21 2013 13:24:42, SHA1: $Id$ with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){' -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics','-lpthread -lrt  -lgmp'},NTL(5.5.2){'','-lntl'},64bit,static readline,Plural,DBM, 
>> random=1377101813
>> AC_CONFIGURE_ARGS= 'CC=clang' 'CXX=clang++' '--with-readline=static' '--disable-shared' '--enable-static' '--enable-p-procs-static' '--without-pic' '--with-python=embed' '--enable-omalloc' '--with-omalloc-dir=/GITHUB/w/SW/B.static_clang/..' '--with-omalloc-extra-dir=/GITHUB/w/SW/B.static_clang' '--enable-omalloc-trust' --with-omalloc-dir=/GITHUB/w/SW/B.static_clang/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.static_clang --enable-omalloc-trust,
>> CC=clang,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics,
>> CXX=clang++,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics,
>> DEFS:,CPPFLAGS:,
>> LDFLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics,LIBS:-lreadline -lncurses -lpthread -lrt  (ver: 4.2.1 Compatible Clang 3.3 (tags/RELEASE_33/final))
```

 A SW version using FLINT 2.3 was a bit better (than any other SW built without FLINT):

```
> Singular for x86_64-Linux version spielwiese (3.1.3.sw, 64 bit) Aug 22 2013 18:00:23, SHA1: $Id$ with
>> factory(@(#) factoryVersion = 3.1.3){'','-lfactory'}+libfac,GMP(5.1){'','-lgmp'},NTL(5.5.2){'','-lntl'},FLINT(??){'-I/usr/include/flint','-L/usr/lib -lflint -lmpfr -lmpir'},64bit,static readline,Plural,DBM,
>> dynamic modules,dynamic p_Procs,random=1377211940
>> AC_CONFIGURE_ARGS= '--with-mathicgb=no' '--with-flint=/usr' '--with-ntl=/usr' '--with-gmp=/usr' --enable-omalloc --with-omalloc-dir=/GITHUB/w/SW/B.NEW/.. --with-omalloc-extra-dir=/GITHUB/w/SW/B.NEW --enable-omalloc-trust,
>> CC=gcc,FLAGS:-g -O2  -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -funroll-loops,
>> CXX=g++,FLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -fno-rtti -fno-threadsafe-statics -fno-enforce-eh-specs -fconserve-space -funroll-loops,
>> DEFS:,CPPFLAGS:,
>> LDFLAGS: -pipe -DOM_NDEBUG -DNDEBUG -O3 -Wno-unused-function -Wno-trigraphs -Wno-unused-parameter -Wno-unused-variable -fomit-frame-pointer -fwrapv -fvisibility=default -finline-functions -fno-exceptions -funroll-loops -rdynamic -Wl,-undefined,dynamic_lookup,LIBS:-lreadline -lncurses -lpthread -lrt  (ver: 4.8.1 20130725 (prerelease))
```

Note that using FLINT failed `Manual/Long_coefficients.tst:`, but this will be fixed with https://github.com/Singular/Sources/pull/347 (under testing right now).


* 5a4e17de "chg: improve ntNormalize etc."

Default build flags: 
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

Static build flags:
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

### GB-benchmarks: 

#### MASTER results: 
 * 364.92 
 * 364.26, 365.02, 364.85, 364.91 (same build) 
 * 365.12, 365.17, 365.46, 367.95 (updated) 

```
cohn3_0_dp_std          74.68 
cohn3_32003_dp_slimgb   0.25 
cohn3_32003_dp_std      0.24 
cyclic_7_HOMOG_32003_dp_slimgb 0.84 
cyclic_7_HOMOG_32003_dp_std 1.16 
cyclic_8_32003_dp_slimgb 29.06 
cyclic_8_32003_dp_std   32.78 
ecyclic_7_0_dp_slimgb   1.88 
ecyclic_7_0_dp_std      1.09 
ecyclic_7_32003_dp_slimgb 12.92 
ecyclic_7_32003_dp_std  0.97 
ecyclic_7_HOMOG_0_dp_slimgb 1.92 
ecyclic_7_HOMOG_0_dp_std 1.04 
ecyclic_7_HOMOG_32003_dp_slimgb 13.42 
ecyclic_7_HOMOG_32003_dp_std 0.93 
hairer_2_0_dp_slimgb    3.81 
hairer_2_0_dp_std       26.15 
katsura_8_HOMOG_32003_dp_slimgb 0.63 
katsura_8_HOMOG_32003_dp_std 0.86 
noon8_32003_dp_slimgb   10.26 
noon8_32003_dp_std      3.12 
noon9_32003_dp_slimgb   116.57 
noon9_32003_dp_std      29.80 
```

#### SW-default diffs (>3%): 
 * 394.43 
 * (with new/delete & some opt. flags) 380.31, 381.47, 380.49, 380.72, 381.75, 380.73, 380.49, 380.84, 380.37, 380.76, 381.14, 380.57, 380.96, 380.69, 380.36, 380.22, 380.89
 * 379.81, 380.59, 381.56, 381.68

Last:

> cyclic_8_32003_dp_slimgb 1 :: new:3421 old:2900 diff:521 %:17                                                                                
> cyclic_8_32003_dp_slimgb 1 :: new:3434 old:2900 diff:534 %:18                                                                                
> cyclic_8_32003_dp_slimgb 1 :: new:3445 old:2900 diff:545 %:18                                                                                
> cyclic_8_32003_dp_slimgb 1 :: new:3468 old:2900 diff:568 %:19                                                                                
>
> noon8_32003_dp_slimgb 1 :: new:1074 old:1019 diff:55 %:5                                                                                     
> noon8_32003_dp_slimgb 1 :: new:1074 old:1019 diff:55 %:5                                                                                     
> noon8_32003_dp_slimgb 1 :: new:1075 old:1019 diff:56 %:5                                                                                     
> noon8_32003_dp_slimgb 1 :: new:1078 old:1019 diff:59 %:5                                                                                     
>
> noon9_32003_dp_slimgb 1 :: new:12256 old:11649 diff:607 %:5                                                                                  
> noon9_32003_dp_slimgb 1 :: new:12277 old:11649 diff:628 %:5                                                                                  
> noon9_32003_dp_slimgb 1 :: new:12285 old:11649 diff:636 %:5                                                                                  
> noon9_32003_dp_slimgb 1 :: new:12285 old:11649 diff:636 %:5                                                                                  
>
> noon9_32003_dp_std 1 :: new:3090 old:2970 diff:120 %:4                                                                                       
> noon9_32003_dp_std 1 :: new:3090 old:2970 diff:120 %:4                                                                                       
> noon9_32003_dp_std 1 :: new:3096 old:2970 diff:126 %:4                                                                                       

Before:

> cyclic_8_32003_dp_slimgb :: new:3428 old:2900 diff:528 %:18
> cyclic_8_32003_dp_slimgb :: new:3435 old:2900 diff:535 %:18
> cyclic_8_32003_dp_slimgb :: new:3445 old:2900 diff:545 %:18
>
> noon8_32003_dp_slimgb :: new:1071 old:1019 diff:52 %:5
> noon8_32003_dp_slimgb :: new:1075 old:1019 diff:56 %:5
> noon8_32003_dp_slimgb :: new:1077 old:1019 diff:58 %:5
>
> noon9_32003_dp_slimgb :: new:12257 old:11649 diff:608 %:5
> noon9_32003_dp_slimgb :: new:12276 old:11649 diff:627 %:5
> noon9_32003_dp_slimgb :: new:12297 old:11649 diff:648 %:5
>
> noon9_32003_dp_std :: new:3089 old:2970 diff:119 %:4
> noon9_32003_dp_std :: new:3095 old:2970 diff:125 %:4
> noon9_32003_dp_std :: new:3096 old:2970 diff:126 %:4

Before:

> cyclic_8_32003_dp_slimgb :: new:3681 old:2900 diff:781 %:26
> ecyclic_7_32003_dp_slimgb :: new:1503 old:1284 diff:219 %:17
> ecyclic_7_HOMOG_32003_dp_slimgb :: new:1560 old:1334 diff:226 %:16
> noon8_32003_dp_slimgb :: new:1120 old:1019 diff:101 %:9
> noon9_32003_dp_slimgb :: new:12706 old:11649 diff:1057 %:9

#### SW-static diffs (>3%): 
 * 394.68 
 * (with new/delete & some opt. flags) 382.90, 382.97, 383.35, 382.43, 383.89, 382.94, 382.62, 382.74, 382.45, 382.98, 382.74, 383.00, 382.53, 382.78, 382.32, 383.53
 * 382.88, 382.99, 383.38, 384.19

Last:

> cyclic_8_32003_dp_slimgb 1 :: new:3457 old:2900 diff:557 %:19                                                                                
> cyclic_8_32003_dp_slimgb 1 :: new:3461 old:2900 diff:561 %:19                                                                                
> cyclic_8_32003_dp_slimgb 1 :: new:3464 old:2900 diff:564 %:19                                                                                
> cyclic_8_32003_dp_slimgb 1 :: new:3473 old:2900 diff:573 %:19                                                                                
>
> noon8_32003_dp_slimgb 1 :: new:1082 old:1019 diff:63 %:6                                                                                     
> noon8_32003_dp_slimgb 1 :: new:1083 old:1019 diff:64 %:6                                                                                     
> noon8_32003_dp_slimgb 1 :: new:1087 old:1019 diff:68 %:6                                                                                     
> noon8_32003_dp_slimgb 1 :: new:1089 old:1019 diff:70 %:6                                                                                     
>
> noon9_32003_dp_slimgb 1 :: new:12413 old:11649 diff:764 %:6                                                                                  
> noon9_32003_dp_slimgb 1 :: new:12417 old:11649 diff:768 %:6                                                                                  
> noon9_32003_dp_slimgb 1 :: new:12417 old:11649 diff:768 %:6                                                                                  
> noon9_32003_dp_slimgb 1 :: new:12454 old:11649 diff:805 %:6                                                                                  
>
> noon9_32003_dp_std 1 :: new:3101 old:2970 diff:131 %:4                                                                                       
> noon9_32003_dp_std 1 :: new:3102 old:2970 diff:132 %:4                                                                                       
> noon9_32003_dp_std 1 :: new:3106 old:2970 diff:136 %:4                                                                                       
> noon9_32003_dp_std 1 :: new:3110 old:2970 diff:140 %:4                                                                                       

Before:

> cyclic_8_32003_dp_slimgb :: new:3460 old:2900 diff:560 %:19
> cyclic_8_32003_dp_slimgb :: new:3469 old:2900 diff:569 %:19
> cyclic_8_32003_dp_slimgb :: new:3476 old:2900 diff:576 %:19
> 
> noon8_32003_dp_slimgb :: new:1081 old:1019 diff:62 %:6
> noon8_32003_dp_slimgb :: new:1086 old:1019 diff:67 %:6
> noon8_32003_dp_slimgb :: new:1089 old:1019 diff:70 %:6
> 
> noon9_32003_dp_slimgb :: new:12387 old:11649 diff:738 %:6
> noon9_32003_dp_slimgb :: new:12399 old:11649 diff:750 %:6
> noon9_32003_dp_slimgb :: new:12419 old:11649 diff:770 %:6
> 
> noon9_32003_dp_std :: new:3090 old:2970 diff:120 %:4
> noon9_32003_dp_std :: new:3099 old:2970 diff:129 %:4
> noon9_32003_dp_std :: new:3108 old:2970 diff:138 %:4


Before:
> cyclic_8_32003_dp_slimgb :: new:3686 old:2900 diff:786 %:27
> ecyclic_7_32003_dp_slimgb :: new:1498 old:1284 diff:214 %:16
> ecyclic_7_HOMOG_0_dp_std :: new:104 old:96 diff:8 %:8
> ecyclic_7_HOMOG_32003_dp_slimgb :: new:1575 old:1334 diff:241 %:18
> noon8_32003_dp_slimgb :: new:1112 old:1019 diff:93 %:9
> noon8_32003_dp_std :: new:329 old:305 diff:24 %:7
> noon9_32003_dp_slimgb :: new:12694 old:11649 diff:1045 %:8


# Test-suite: all runnable tests (master AND SW) in common: 2289 (TST/22.lst)

## Total Benchmark Time: 

### MASTER build:
 * 892.27, 878.55, 883.47
 * 892.70, 894.24, 893.28, 894.06 (same build)
 * 894.45, 892.90, 893.30, 892.13 (update)


### default SW build: 
 * 968.28, 968.19, 968.17, 970.39, 971.95, 973.47
 * 828.78, 812.78 (in ||)?
 * 968.41, 967.98, 966.35, 968.13, 965.97, 967.88, 969.62, 967.48, 964.67, 965.56, 965.83, 964.53, 968.73, 966.94, 966.64, 965.66 (with new/delete & some opt. flags)
 * 965.28, 966.09, 962.98, 965.61
 
### static SW build:
 * 964.75, 963.66, 963.44, 969.21, 967.47
 * 899.68 (in ||)?
 * 960.13, 962.73, 961.34, 963.48, 964.09, 962.63, 965.56, 967.15, 960.58, 962.32, 961.74, 964.40, 961.35, 960.43, 963.62, 961.48 (with new/delete & some opt. flags)
 * 958.39, 961.65, 960.52, 959.18

### SW is slower on the following 24 tests:

Before:
> abusalem, factorizep_s, factorizeQa_s
> ask
> bug_40
> bug_tr276
> Ex_L3
> mult_general1
> primdec3
> ringz
> bern5_slimgb, gerhard_1_32003_lp, Gonnet-83_1_32003_dp_slim, rcyclic_15_32003_lp, rcyclic_16_32003_lp, rcyclic_17_32003_lp (GB/slimgb?)
> AlgDep-qso3-dp, AnnFD-sl2-10, AnnFD-sl2-15, bfctAnn, bfctOneGB, SannfsBFCT, sheafcoh_s, TwoGB-g2-3 (NC?)

### default SW build, tests with a difference in tst_timer_1 >3/4%: 


Last:

```
AlgDep-qso3-dp 1 :: new:2953 old:2775 diff:178 %:6
AlgDep-qso3-dp 1 :: new:2990 old:2775 diff:215 %:7
AlgDep-qso3-dp 1 :: new:3000 old:2775 diff:225 %:8
AlgDep-qso3-dp 1 :: new:3012 old:2775 diff:237 %:8

AnnFD-sl2-10 1 :: new:170 old:114 diff:56 %:49
AnnFD-sl2-10 1 :: new:172 old:114 diff:58 %:50
AnnFD-sl2-10 1 :: new:174 old:114 diff:60 %:52
AnnFD-sl2-10 1 :: new:176 old:114 diff:62 %:54

AnnFD-sl2-15 1 :: new:5251 old:3188 diff:2063 %:64
AnnFD-sl2-15 1 :: new:5252 old:3188 diff:2064 %:64
AnnFD-sl2-15 1 :: new:5267 old:3188 diff:2079 %:65
AnnFD-sl2-15 1 :: new:5278 old:3188 diff:2090 %:65

bern5_slimgb 1 :: new:2167 old:1375 diff:792 %:57
bern5_slimgb 1 :: new:2174 old:1375 diff:799 %:58
bern5_slimgb 1 :: new:2180 old:1375 diff:805 %:58
bern5_slimgb 1 :: new:2180 old:1375 diff:805 %:58

bfctAnn 1 :: new:1164 old:364 diff:800 %:219
bfctAnn 1 :: new:1170 old:364 diff:806 %:221
bfctAnn 1 :: new:1175 old:364 diff:811 %:222
bfctAnn 1 :: new:1182 old:364 diff:818 %:224

bfctOneGB 1 :: new:137 old:90 diff:47 %:52
bfctOneGB 1 :: new:137 old:90 diff:47 %:52
bfctOneGB 1 :: new:137 old:90 diff:47 %:52
bfctOneGB 1 :: new:138 old:90 diff:48 %:53

bug_40 1 :: new:158 old:130 diff:28 %:21
bug_40 1 :: new:161 old:130 diff:31 %:23
bug_40 1 :: new:161 old:130 diff:31 %:23
bug_40 1 :: new:162 old:130 diff:32 %:24

bug_tr276 1 :: new:1518 old:1310 diff:208 %:15
bug_tr276 1 :: new:1535 old:1310 diff:225 %:17
bug_tr276 1 :: new:1541 old:1310 diff:231 %:17
bug_tr276 1 :: new:1544 old:1310 diff:234 %:17

Ex_L3 1 :: new:4974 old:4777 diff:197 %:4

factorizep_s 2 :: new:3099 old:2979 diff:120 %:4
factorizep_s 2 :: new:3115 old:2979 diff:136 %:4
factorizep_s 2 :: new:3119 old:2979 diff:140 %:4
factorizep_s 2 :: new:3129 old:2979 diff:150 %:5

factorizeQa_s 1 :: new:188 old:175 diff:13 %:7
factorizeQa_s 1 :: new:189 old:175 diff:14 %:8
factorizeQa_s 1 :: new:189 old:175 diff:14 %:8
factorizeQa_s 1 :: new:191 old:175 diff:16 %:9

fermat_gcd_2var 6 :: new:314 old:290 diff:24 %:8
fermat_gcd_2var 6 :: new:314 old:290 diff:24 %:8
fermat_gcd_2var 6 :: new:316 old:290 diff:26 %:8
fermat_gcd_2var 6 :: new:321 old:290 diff:31 %:10

fermat_gcd_3var 5 :: new:730 old:666 diff:64 %:9
fermat_gcd_3var 5 :: new:739 old:666 diff:73 %:10
fermat_gcd_3var 5 :: new:741 old:666 diff:75 %:11
fermat_gcd_3var 5 :: new:742 old:666 diff:76 %:11

fermat_gcd_4var 6 :: new:727 old:684 diff:43 %:6
fermat_gcd_4var 6 :: new:727 old:684 diff:43 %:6
fermat_gcd_4var 6 :: new:728 old:684 diff:44 %:6
fermat_gcd_4var 6 :: new:731 old:684 diff:47 %:6

gerhard_1_32003_lp 1 :: new:230 old:200 diff:30 %:14
gerhard_1_32003_lp 1 :: new:230 old:200 diff:30 %:14
gerhard_1_32003_lp 1 :: new:232 old:200 diff:32 %:15
gerhard_1_32003_lp 1 :: new:233 old:200 diff:33 %:16

mult_general1 1 :: new:599 old:434 diff:165 %:38
mult_general1 1 :: new:601 old:434 diff:167 %:38
mult_general1 1 :: new:603 old:434 diff:169 %:38
mult_general1 1 :: new:607 old:434 diff:173 %:39

primdec3 1 :: new:11488 old:9629 diff:1859 %:19
primdec3 1 :: new:11496 old:9629 diff:1867 %:19
primdec3 1 :: new:11525 old:9629 diff:1896 %:19
primdec3 1 :: new:11539 old:9629 diff:1910 %:19

rcyclic_15_32003_lp 1 :: new:128 old:112 diff:16 %:14
rcyclic_15_32003_lp 1 :: new:129 old:112 diff:17 %:15
rcyclic_15_32003_lp 1 :: new:133 old:112 diff:21 %:18
rcyclic_15_32003_lp 1 :: new:133 old:112 diff:21 %:18

rcyclic_16_32003_lp 1 :: new:324 old:281 diff:43 %:15
rcyclic_16_32003_lp 1 :: new:325 old:281 diff:44 %:15
rcyclic_16_32003_lp 1 :: new:325 old:281 diff:44 %:15
rcyclic_16_32003_lp 1 :: new:330 old:281 diff:49 %:17

rcyclic_17_32003_lp 1 :: new:1589 old:1305 diff:284 %:21
rcyclic_17_32003_lp 1 :: new:1592 old:1305 diff:287 %:21
rcyclic_17_32003_lp 1 :: new:1601 old:1305 diff:296 %:22
rcyclic_17_32003_lp 1 :: new:1648 old:1305 diff:343 %:26

ringz 1 :: new:198 old:176 diff:22 %:12
ringz 1 :: new:202 old:176 diff:26 %:14
ringz 1 :: new:202 old:176 diff:26 %:14
ringz 1 :: new:204 old:176 diff:28 %:15

SannfsBFCT 1 :: new:1252 old:325 diff:927 %:285
SannfsBFCT 1 :: new:1256 old:325 diff:931 %:286
SannfsBFCT 1 :: new:1263 old:325 diff:938 %:288
SannfsBFCT 1 :: new:1263 old:325 diff:938 %:288

sheafcoh_s 1 :: new:351 old:317 diff:34 %:10
sheafcoh_s 1 :: new:352 old:317 diff:35 %:11
sheafcoh_s 1 :: new:353 old:317 diff:36 %:11
sheafcoh_s 1 :: new:356 old:317 diff:39 %:12

TwoGB-g2-3 1 :: new:405 old:300 diff:105 %:35
TwoGB-g2-3 1 :: new:406 old:300 diff:106 %:35
TwoGB-g2-3 1 :: new:408 old:300 diff:108 %:36
TwoGB-g2-3 1 :: new:409 old:300 diff:109 %:36
```

Before:
```
AlgDep-qso3-dp :: new:2958 old:2775 diff:183 %:6
AlgDep-qso3-dp :: new:2968 old:2775 diff:193 %:6
AlgDep-qso3-dp :: new:2991 old:2775 diff:216 %:7

AnnFD-sl2-10 :: new:170 old:114 diff:56 %:49
AnnFD-sl2-10 :: new:172 old:114 diff:58 %:50
AnnFD-sl2-10 :: new:172 old:114 diff:58 %:50

AnnFD-sl2-15 :: new:5232 old:3188 diff:2044 %:64
AnnFD-sl2-15 :: new:5259 old:3188 diff:2071 %:64
AnnFD-sl2-15 :: new:5276 old:3188 diff:2088 %:65

bern5_slimgb :: new:2166 old:1375 diff:791 %:57
bern5_slimgb :: new:2170 old:1375 diff:795 %:57
bern5_slimgb :: new:2178 old:1375 diff:803 %:58

bfctAnn :: new:1162 old:364 diff:798 %:219
bfctAnn :: new:1171 old:364 diff:807 %:221
bfctAnn :: new:1174 old:364 diff:810 %:222

bfctOneGB :: new:134 old:90 diff:44 %:48
bfctOneGB :: new:138 old:90 diff:48 %:53
bfctOneGB :: new:139 old:90 diff:49 %:54

bug_40 :: new:161 old:130 diff:31 %:23
bug_40 :: new:163 old:130 diff:33 %:25
bug_40 :: new:165 old:130 diff:35 %:26

bug_tr276 :: new:1527 old:1310 diff:217 %:16
bug_tr276 :: new:1537 old:1310 diff:227 %:17
bug_tr276 :: new:1541 old:1310 diff:231 %:17

Ex_L3 :: new:4975 old:4777 diff:198 %:4
Ex_L3 :: new:4977 old:4777 diff:200 %:4
Ex_L3 :: new:4981 old:4777 diff:204 %:4

factorizep_s :: new:3112 old:2979 diff:133 %:4
factorizep_s :: new:3120 old:2979 diff:141 %:4
factorizep_s :: new:3128 old:2979 diff:149 %:5

factorizeQa_s :: new:187 old:175 diff:12 %:6
factorizeQa_s :: new:189 old:175 diff:14 %:8
factorizeQa_s :: new:190 old:175 diff:15 %:8

fermat_gcd_3var :: new:735 old:666 diff:69 %:10
fermat_gcd_3var :: new:739 old:666 diff:73 %:10
fermat_gcd_3var :: new:743 old:666 diff:77 %:11

gerhard_1_32003_lp :: new:232 old:200 diff:32 %:15
gerhard_1_32003_lp :: new:235 old:200 diff:35 %:17
gerhard_1_32003_lp :: new:237 old:200 diff:37 %:18

mult_general1 :: new:594 old:434 diff:160 %:36
mult_general1 :: new:602 old:434 diff:168 %:38
mult_general1 :: new:603 old:434 diff:169 %:38

primdec3 :: new:11471 old:9629 diff:1842 %:19
primdec3 :: new:11493 old:9629 diff:1864 %:19
primdec3 :: new:11507 old:9629 diff:1878 %:19

rcyclic_15_32003_lp :: new:128 old:112 diff:16 %:14
rcyclic_15_32003_lp :: new:130 old:112 diff:18 %:16
rcyclic_15_32003_lp :: new:131 old:112 diff:19 %:16

rcyclic_16_32003_lp :: new:325 old:281 diff:44 %:15
rcyclic_16_32003_lp :: new:327 old:281 diff:46 %:16
rcyclic_16_32003_lp :: new:328 old:281 diff:47 %:16

rcyclic_17_32003_lp :: new:1578 old:1305 diff:273 %:20
rcyclic_17_32003_lp :: new:1582 old:1305 diff:277 %:21
rcyclic_17_32003_lp :: new:1587 old:1305 diff:282 %:21

ringz :: new:202 old:176 diff:26 %:14
ringz :: new:203 old:176 diff:27 %:15
ringz :: new:205 old:176 diff:29 %:16

SannfsBFCT :: new:1254 old:325 diff:929 %:285
SannfsBFCT :: new:1256 old:325 diff:931 %:286
SannfsBFCT :: new:1268 old:325 diff:943 %:290

sheafcoh_s :: new:349 old:317 diff:32 %:10
sheafcoh_s :: new:353 old:317 diff:36 %:11
sheafcoh_s :: new:356 old:317 diff:39 %:12

TwoGB-g2-3 :: new:403 old:300 diff:103 %:34
TwoGB-g2-3 :: new:409 old:300 diff:109 %:36
TwoGB-g2-3 :: new:415 old:300 diff:115 %:38
```


Before:
```
abusalem :: new:488 old:master:316 diff:172 %:54
abusalem :: new:488 old:master:316 diff:172 %:54
abusalem :: new:474 old:master:316 diff:158 %:50
abusalem :: new:482 old:master:316 diff:166 %:52

AlgDep-qso3-dp :: new:3033 old:master:2775 diff:258 %:9
AlgDep-qso3-dp :: new:3051 old:master:2775 diff:276 %:9
AlgDep-qso3-dp :: new:3066 old:master:2775 diff:291 %:10

AnnFD-sl2-10 :: new:167 old:master:114 diff:53 %:46
AnnFD-sl2-10 :: new:169 old:master:114 diff:55 %:48
AnnFD-sl2-10 :: new:169 old:master:114 diff:55 %:48
AnnFD-sl2-10 :: new:166 old:master:114 diff:52 %:45

AnnFD-sl2-15 :: new:5185 old:master:3188 diff:1997 %:62
AnnFD-sl2-15 :: new:5196 old:master:3188 diff:2008 %:62
AnnFD-sl2-15 :: new:5175 old:master:3188 diff:1987 %:62
AnnFD-sl2-15 :: new:5210 old:master:3188 diff:2022 %:63

ask :: new:3744 old:master:3666 diff:78 %:2
ask :: new:3806 old:master:3666 diff:140 %:3
ask :: new:3815 old:master:3666 diff:149 %:4
ask :: new:3785 old:master:3666 diff:119 %:3

bern5_slimgb :: new:2194 old:master:1375 diff:819 %:59
bern5_slimgb :: new:2191 old:master:1375 diff:816 %:59
bern5_slimgb :: new:2193 old:master:1375 diff:818 %:59
bern5_slimgb :: new:2198 old:master:1375 diff:823 %:59

bfctAnn :: new:1182 old:master:364 diff:818 %:224
bfctAnn :: new:1176 old:master:364 diff:812 %:223
bfctAnn :: new:1194 old:master:364 diff:830 %:228
bfctAnn :: new:1184 old:master:364 diff:820 %:225

bfctOneGB :: new:137 old:master:90 diff:47 %:52
bfctOneGB :: new:138 old:master:90 diff:48 %:53
bfctOneGB :: new:136 old:master:90 diff:46 %:51
bfctOneGB :: new:137 old:master:90 diff:47 %:52

bug_40 :: new:161 old:master:130 diff:31 %:23
bug_40 :: new:159 old:master:130 diff:29 %:22
bug_40 :: new:161 old:master:130 diff:31 %:23
bug_40 :: new:164 old:master:130 diff:34 %:26

bug_tr276 :: new:1546 old:master:1310 diff:236 %:18
bug_tr276 :: new:1552 old:master:1310 diff:242 %:18
bug_tr276 :: new:1544 old:master:1310 diff:234 %:17
bug_tr276 :: new:1536 old:master:1310 diff:226 %:17

Ex_L3 :: new:5013 old:master:4777 diff:236 %:4
Ex_L3 :: new:4960 old:master:4777 diff:183 %:3
Ex_L3 :: new:4964 old:master:4777 diff:187 %:3
Ex_L3 :: new:4987 old:master:4777 diff:210 %:4

factorizep_s :: new:3073 old:master:2979 diff:94 %:3
factorizep_s :: new:3072 old:master:2979 diff:93 %:3
factorizep_s :: new:3085 old:master:2979 diff:106 %:3
factorizep_s :: new:3090 old:master:2979 diff:111 %:3

factorizeQa_s :: new:189 old:master:175 diff:14 %:8
factorizeQa_s :: new:189 old:master:175 diff:14 %:8
factorizeQa_s :: new:192 old:master:175 diff:17 %:9
factorizeQa_s :: new:189 old:master:175 diff:14 %:8

gerhard_1_32003_lp :: new:257 old:master:200 diff:57 %:28
gerhard_1_32003_lp :: new:257 old:master:200 diff:57 %:28
gerhard_1_32003_lp :: new:255 old:master:200 diff:55 %:27
gerhard_1_32003_lp :: new:261 old:master:200 diff:61 %:30

Gonnet-83_1_32003_dp_slim :: new:232 old:master:215 diff:17 %:7
Gonnet-83_1_32003_dp_slim :: new:230 old:master:215 diff:15 %:6
Gonnet-83_1_32003_dp_slim :: new:233 old:master:215 diff:18 %:8
Gonnet-83_1_32003_dp_slim :: new:232 old:master:215 diff:17 %:7

mult_general1 :: new:603 old:master:434 diff:169 %:38
mult_general1 :: new:593 old:master:434 diff:159 %:36
mult_general1 :: new:596 old:master:434 diff:162 %:37
mult_general1 :: new:603 old:master:434 diff:169 %:38

primdec3 :: new:11491 old:master:9629 diff:1862 %:19
primdec3 :: new:11517 old:master:9629 diff:1888 %:19
primdec3 :: new:11525 old:master:9629 diff:1896 %:19
primdec3 :: new:11497 old:master:9629 diff:1868 %:19

rcyclic_15_32003_lp :: new:143 old:master:112 diff:31 %:27
rcyclic_15_32003_lp :: new:146 old:master:112 diff:34 %:30
rcyclic_15_32003_lp :: new:145 old:master:112 diff:33 %:29
rcyclic_15_32003_lp :: new:143 old:master:112 diff:31 %:27

rcyclic_16_32003_lp :: new:368 old:master:281 diff:87 %:30
rcyclic_16_32003_lp :: new:371 old:master:281 diff:90 %:32
rcyclic_16_32003_lp :: new:372 old:master:281 diff:91 %:32
rcyclic_16_32003_lp :: new:371 old:master:281 diff:90 %:32

rcyclic_17_32003_lp :: new:1786 old:master:1305 diff:481 %:36
rcyclic_17_32003_lp :: new:1792 old:master:1305 diff:487 %:37
rcyclic_17_32003_lp :: new:1788 old:master:1305 diff:483 %:37
rcyclic_17_32003_lp :: new:1801 old:master:1305 diff:496 %:38

ringz :: new:206 old:master:176 diff:30 %:17
ringz :: new:201 old:master:176 diff:25 %:14
ringz :: new:204 old:master:176 diff:28 %:15
ringz :: new:202 old:master:176 diff:26 %:14

SannfsBFCT :: new:1272 old:master:325 diff:947 %:291
SannfsBFCT :: new:1267 old:master:325 diff:942 %:289
SannfsBFCT :: new:1278 old:master:325 diff:953 %:293
SannfsBFCT :: new:1272 old:master:325 diff:947 %:291

sheafcoh_s :: new:348 old:master:317 diff:31 %:9
sheafcoh_s :: new:348 old:master:317 diff:31 %:9
sheafcoh_s :: new:356 old:master:317 diff:39 %:12
sheafcoh_s :: new:348 old:master:317 diff:31 %:9

TwoGB-g2-3 :: new:412 old:master:300 diff:112 %:37
TwoGB-g2-3 :: new:407 old:master:300 diff:107 %:35
TwoGB-g2-3 :: new:412 old:master:300 diff:112 %:37
TwoGB-g2-3 :: new:409 old:master:300 diff:109 %:36
```

### static SW build, tests with a difference in tst_timer_1 > 3/4%: 

Last:

```
AlgDep-qso3-dp 1 :: new:2967 old:2775 diff:192 %:6
AlgDep-qso3-dp 1 :: new:2976 old:2775 diff:201 %:7
AlgDep-qso3-dp 1 :: new:2986 old:2775 diff:211 %:7
AlgDep-qso3-dp 1 :: new:2996 old:2775 diff:221 %:7

AnnFD-sl2-10 1 :: new:168 old:114 diff:54 %:47
AnnFD-sl2-10 1 :: new:170 old:114 diff:56 %:49
AnnFD-sl2-10 1 :: new:173 old:114 diff:59 %:51
AnnFD-sl2-10 1 :: new:175 old:114 diff:61 %:53

AnnFD-sl2-15 1 :: new:5195 old:3188 diff:2007 %:62
AnnFD-sl2-15 1 :: new:5198 old:3188 diff:2010 %:63
AnnFD-sl2-15 1 :: new:5218 old:3188 diff:2030 %:63
AnnFD-sl2-15 1 :: new:5249 old:3188 diff:2061 %:64

bern5_slimgb 1 :: new:2180 old:1375 diff:805 %:58
bern5_slimgb 1 :: new:2182 old:1375 diff:807 %:58
bern5_slimgb 1 :: new:2192 old:1375 diff:817 %:59
bern5_slimgb 1 :: new:2211 old:1375 diff:836 %:60

bfctAnn 1 :: new:1163 old:364 diff:799 %:219
bfctAnn 1 :: new:1164 old:364 diff:800 %:219
bfctAnn 1 :: new:1168 old:364 diff:804 %:220
bfctAnn 1 :: new:1171 old:364 diff:807 %:221

bfctOneGB 1 :: new:142 old:90 diff:52 %:57
bfctOneGB 1 :: new:145 old:90 diff:55 %:61
bfctOneGB 1 :: new:145 old:90 diff:55 %:61
bfctOneGB 1 :: new:146 old:90 diff:56 %:62

bug_40 1 :: new:158 old:130 diff:28 %:21
bug_40 1 :: new:158 old:130 diff:28 %:21
bug_40 1 :: new:161 old:130 diff:31 %:23
bug_40 1 :: new:161 old:130 diff:31 %:23

bug_tr276 1 :: new:1539 old:1310 diff:229 %:17
bug_tr276 1 :: new:1545 old:1310 diff:235 %:17
bug_tr276 1 :: new:1546 old:1310 diff:236 %:18
bug_tr276 1 :: new:1546 old:1310 diff:236 %:18

Ex_L3 1 :: new:4991 old:4777 diff:214 %:4
Ex_L3 1 :: new:5021 old:4777 diff:244 %:5
Ex_L3 1 :: new:5734 old:4777 diff:957 %:20

factorizep_s 2 :: new:3104 old:2979 diff:125 %:4
factorizep_s 2 :: new:3117 old:2979 diff:138 %:4
factorizep_s 2 :: new:3142 old:2979 diff:163 %:5
factorizep_s 2 :: new:3200 old:2979 diff:221 %:7

factorizeQa_s 1 :: new:185 old:175 diff:10 %:5
factorizeQa_s 1 :: new:190 old:175 diff:15 %:8
factorizeQa_s 1 :: new:190 old:175 diff:15 %:8
factorizeQa_s 1 :: new:194 old:175 diff:19 %:10

fermat_gcd_2var 6 :: new:317 old:290 diff:27 %:9
fermat_gcd_2var 6 :: new:318 old:290 diff:28 %:9
fermat_gcd_2var 6 :: new:319 old:290 diff:29 %:10
fermat_gcd_2var 6 :: new:320 old:290 diff:30 %:10

fermat_gcd_3var 5 :: new:730 old:666 diff:64 %:9
fermat_gcd_3var 5 :: new:733 old:666 diff:67 %:10
fermat_gcd_3var 5 :: new:735 old:666 diff:69 %:10
fermat_gcd_3var 5 :: new:735 old:666 diff:69 %:10

fermat_gcd_4var 6 :: new:716 old:684 diff:32 %:4
fermat_gcd_4var 6 :: new:719 old:684 diff:35 %:5
fermat_gcd_4var 6 :: new:719 old:684 diff:35 %:5
fermat_gcd_4var 6 :: new:720 old:684 diff:36 %:5

fermat_gcd_mod_2var 6 :: new:159 old:150 diff:9 %:6
fermat_gcd_mod_2var 6 :: new:159 old:150 diff:9 %:6
fermat_gcd_mod_2var 6 :: new:160 old:150 diff:10 %:6
fermat_gcd_mod_2var 6 :: new:161 old:150 diff:11 %:7

gcd_univar_p_alpha_s 1 :: new:287 old:271 diff:16 %:5
gcd_univar_p_alpha_s 1 :: new:287 old:271 diff:16 %:5
gcd_univar_p_alpha_s 1 :: new:288 old:271 diff:17 %:6
gcd_univar_p_alpha_s 1 :: new:295 old:271 diff:24 %:8

gerhard_1_32003_lp 1 :: new:233 old:200 diff:33 %:16
gerhard_1_32003_lp 1 :: new:236 old:200 diff:36 %:17
gerhard_1_32003_lp 1 :: new:240 old:200 diff:40 %:19
gerhard_1_32003_lp 1 :: new:249 old:200 diff:49 %:24

mult_general1 1 :: new:600 old:434 diff:166 %:38
mult_general1 1 :: new:600 old:434 diff:166 %:38
mult_general1 1 :: new:601 old:434 diff:167 %:38
mult_general1 1 :: new:601 old:434 diff:167 %:38

primdec3 1 :: new:11484 old:9629 diff:1855 %:19
primdec3 1 :: new:11492 old:9629 diff:1863 %:19
primdec3 1 :: new:11540 old:9629 diff:1911 %:19
primdec3 1 :: new:11564 old:9629 diff:1935 %:20

rcyclic_15_32003_lp 1 :: new:130 old:112 diff:18 %:16
rcyclic_15_32003_lp 1 :: new:130 old:112 diff:18 %:16
rcyclic_15_32003_lp 1 :: new:131 old:112 diff:19 %:16
rcyclic_15_32003_lp 1 :: new:134 old:112 diff:22 %:19

rcyclic_16_32003_lp 1 :: new:327 old:281 diff:46 %:16
rcyclic_16_32003_lp 1 :: new:331 old:281 diff:50 %:17
rcyclic_16_32003_lp 1 :: new:331 old:281 diff:50 %:17
rcyclic_16_32003_lp 1 :: new:336 old:281 diff:55 %:19

rcyclic_17_32003_lp 1 :: new:1596 old:1305 diff:291 %:22
rcyclic_17_32003_lp 1 :: new:1597 old:1305 diff:292 %:22
rcyclic_17_32003_lp 1 :: new:1598 old:1305 diff:293 %:22
rcyclic_17_32003_lp 1 :: new:1608 old:1305 diff:303 %:23

ringz 1 :: new:201 old:176 diff:25 %:14
ringz 1 :: new:204 old:176 diff:28 %:15
ringz 1 :: new:205 old:176 diff:29 %:16
ringz 1 :: new:205 old:176 diff:29 %:16

SannfsBFCT 1 :: new:1262 old:325 diff:937 %:288
SannfsBFCT 1 :: new:1264 old:325 diff:939 %:288
SannfsBFCT 1 :: new:1279 old:325 diff:954 %:293
SannfsBFCT 1 :: new:1329 old:325 diff:1004 %:308

sheafcoh_s 1 :: new:348 old:317 diff:31 %:9
sheafcoh_s 1 :: new:351 old:317 diff:34 %:10
sheafcoh_s 1 :: new:351 old:317 diff:34 %:10
sheafcoh_s 1 :: new:353 old:317 diff:36 %:11

TwoGB-g2-3 1 :: new:400 old:300 diff:100 %:33
TwoGB-g2-3 1 :: new:402 old:300 diff:102 %:34
TwoGB-g2-3 1 :: new:404 old:300 diff:104 %:34
TwoGB-g2-3 1 :: new:405 old:300 diff:105 %:35
```

Before:
```
AlgDep-qso3-dp :: new:2941 old:2775 diff:166 %:5
AlgDep-qso3-dp :: new:2960 old:2775 diff:185 %:6
AlgDep-qso3-dp :: new:2983 old:2775 diff:208 %:7

AnnFD-sl2-10 :: new:170 old:114 diff:56 %:49
AnnFD-sl2-10 :: new:171 old:114 diff:57 %:50
AnnFD-sl2-10 :: new:173 old:114 diff:59 %:51

AnnFD-sl2-15 :: new:5184 old:3188 diff:1996 %:62
AnnFD-sl2-15 :: new:5231 old:3188 diff:2043 %:64
AnnFD-sl2-15 :: new:5239 old:3188 diff:2051 %:64

bern5_slimgb :: new:2163 old:1375 diff:788 %:57
bern5_slimgb :: new:2169 old:1375 diff:794 %:57
bern5_slimgb :: new:2181 old:1375 diff:806 %:58

bfctAnn :: new:1157 old:364 diff:793 %:217
bfctAnn :: new:1162 old:364 diff:798 %:219
bfctAnn :: new:1169 old:364 diff:805 %:221

bfctOneGB :: new:139 old:90 diff:49 %:54
bfctOneGB :: new:144 old:90 diff:54 %:60
bfctOneGB :: new:146 old:90 diff:56 %:62

bug_tr276 :: new:1538 old:1310 diff:228 %:17
bug_tr276 :: new:1546 old:1310 diff:236 %:18
bug_tr276 :: new:1552 old:1310 diff:242 %:18

Ex_L3 :: new:4969 old:4777 diff:192 %:4
Ex_L3 :: new:4984 old:4777 diff:207 %:4
Ex_L3 :: new:4994 old:4777 diff:217 %:4

factorizep_s :: new:3114 old:2979 diff:135 %:4
factorizep_s :: new:3121 old:2979 diff:142 %:4
factorizep_s :: new:3122 old:2979 diff:143 %:4

fermat_gcd_3var :: new:728 old:666 diff:62 %:9
fermat_gcd_3var :: new:734 old:666 diff:68 %:10
fermat_gcd_3var :: new:736 old:666 diff:70 %:10

gerhard_1_32003_lp :: new:234 old:200 diff:34 %:16
gerhard_1_32003_lp :: new:237 old:200 diff:37 %:18
gerhard_1_32003_lp :: new:238 old:200 diff:38 %:18

mult_general1 :: new:595 old:434 diff:161 %:37
mult_general1 :: new:600 old:434 diff:166 %:38
mult_general1 :: new:603 old:434 diff:169 %:38

primdec3 :: new:11468 old:9629 diff:1839 %:19
primdec3 :: new:11491 old:9629 diff:1862 %:19
primdec3 :: new:11492 old:9629 diff:1863 %:19

rcyclic_15_32003_lp :: new:129 old:112 diff:17 %:15
rcyclic_15_32003_lp :: new:130 old:112 diff:18 %:16
rcyclic_15_32003_lp :: new:132 old:112 diff:20 %:17

rcyclic_16_32003_lp :: new:326 old:281 diff:45 %:16
rcyclic_16_32003_lp :: new:330 old:281 diff:49 %:17
rcyclic_16_32003_lp :: new:331 old:281 diff:50 %:17

rcyclic_17_32003_lp :: new:1594 old:1305 diff:289 %:22
rcyclic_17_32003_lp :: new:1599 old:1305 diff:294 %:22
rcyclic_17_32003_lp :: new:1602 old:1305 diff:297 %:22

ringz :: new:200 old:176 diff:24 %:13
ringz :: new:204 old:176 diff:28 %:15
ringz :: new:204 old:176 diff:28 %:15

SannfsBFCT :: new:1252 old:325 diff:927 %:285
SannfsBFCT :: new:1258 old:325 diff:933 %:287
SannfsBFCT :: new:1260 old:325 diff:935 %:287

sheafcoh_s :: new:349 old:317 diff:32 %:10
sheafcoh_s :: new:352 old:317 diff:35 %:11
sheafcoh_s :: new:355 old:317 diff:38 %:11

TwoGB-g2-3 :: new:403 old:300 diff:103 %:34
TwoGB-g2-3 :: new:406 old:300 diff:106 %:35
TwoGB-g2-3 :: new:407 old:300 diff:107 %:35
```


Before:
```
abusalem :: new:489 old:master:316 diff:173 %:54
abusalem :: new:500 old:master:316 diff:184 %:58
abusalem :: new:479 old:master:316 diff:163 %:51

AlgDep-qso3-dp :: new:3018 old:master:2775 diff:243 %:8
AlgDep-qso3-dp :: new:3048 old:master:2775 diff:273 %:9
AlgDep-qso3-dp :: new:3036 old:master:2775 diff:261 %:9

AnnFD-sl2-10 :: new:168 old:master:114 diff:54 %:47
AnnFD-sl2-10 :: new:170 old:master:114 diff:56 %:49
AnnFD-sl2-10 :: new:170 old:master:114 diff:56 %:49

AnnFD-sl2-15 :: new:5212 old:master:3188 diff:2024 %:63
AnnFD-sl2-15 :: new:5197 old:master:3188 diff:2009 %:63
AnnFD-sl2-15 :: new:5252 old:master:3188 diff:2064 %:64

ask :: new:3767 old:master:3666 diff:101 %:2
ask :: new:3749 old:master:3666 diff:83 %:2
ask :: new:3900 old:master:3666 diff:234 %:6

bern5_slimgb :: new:2201 old:master:1375 diff:826 %:60
bern5_slimgb :: new:2196 old:master:1375 diff:821 %:59
bern5_slimgb :: new:2197 old:master:1375 diff:822 %:59

bfctAnn :: new:1223 old:master:364 diff:859 %:235
bfctAnn :: new:1181 old:master:364 diff:817 %:224
bfctAnn :: new:1173 old:master:364 diff:809 %:222

bfctOneGB :: new:142 old:master:90 diff:52 %:57
bfctOneGB :: new:146 old:master:90 diff:56 %:62
bfctOneGB :: new:145 old:master:90 diff:55 %:61

bug_40 :: new:162 old:master:130 diff:32 %:24
bug_40 :: new:160 old:master:130 diff:30 %:23
bug_40 :: new:160 old:master:130 diff:30 %:23

bug_tr276 :: new:1547 old:master:1310 diff:237 %:18
bug_tr276 :: new:1547 old:master:1310 diff:237 %:18
bug_tr276 :: new:1545 old:master:1310 diff:235 %:17

Ex_L3 :: new:4994 old:master:4777 diff:217 %:4
Ex_L3 :: new:4951 old:master:4777 diff:174 %:3
Ex_L3 :: new:4963 old:master:4777 diff:186 %:3

factorizep_s :: new:3085 old:master:2979 diff:106 %:3
factorizep_s :: new:3084 old:master:2979 diff:105 %:3
factorizep_s :: new:3086 old:master:2979 diff:107 %:3

factorizeQa_s :: new:194 old:master:175 diff:19 %:10
factorizeQa_s :: new:187 old:master:175 diff:12 %:6
factorizeQa_s :: new:193 old:master:175 diff:18 %:10

gerhard_1_32003_lp :: new:257 old:master:200 diff:57 %:28
gerhard_1_32003_lp :: new:259 old:master:200 diff:59 %:29
gerhard_1_32003_lp :: new:254 old:master:200 diff:54 %:27

Gonnet-83_1_32003_dp_slim :: new:232 old:master:215 diff:17 %:7
Gonnet-83_1_32003_dp_slim :: new:233 old:master:215 diff:18 %:8
Gonnet-83_1_32003_dp_slim :: new:228 old:master:215 diff:13 %:6

mult_general1 :: new:598 old:master:434 diff:164 %:37
mult_general1 :: new:602 old:master:434 diff:168 %:38
mult_general1 :: new:606 old:master:434 diff:172 %:39

primdec3 :: new:11522 old:master:9629 diff:1893 %:19
primdec3 :: new:11538 old:master:9629 diff:1909 %:19
primdec3 :: new:11550 old:master:9629 diff:1921 %:19

rcyclic_15_32003_lp :: new:145 old:master:112 diff:33 %:29
rcyclic_15_32003_lp :: new:145 old:master:112 diff:33 %:29
rcyclic_15_32003_lp :: new:145 old:master:112 diff:33 %:29

rcyclic_16_32003_lp :: new:371 old:master:281 diff:90 %:32
rcyclic_16_32003_lp :: new:371 old:master:281 diff:90 %:32
rcyclic_16_32003_lp :: new:369 old:master:281 diff:88 %:31

rcyclic_17_32003_lp :: new:1799 old:master:1305 diff:494 %:37
rcyclic_17_32003_lp :: new:1793 old:master:1305 diff:488 %:37
rcyclic_17_32003_lp :: new:1799 old:master:1305 diff:494 %:37

ringz :: new:204 old:master:176 diff:28 %:15
ringz :: new:201 old:master:176 diff:25 %:14
ringz :: new:204 old:master:176 diff:28 %:15

SannfsBFCT :: new:1278 old:master:325 diff:953 %:293
SannfsBFCT :: new:1280 old:master:325 diff:955 %:293
SannfsBFCT :: new:1295 old:master:325 diff:970 %:298

sheafcoh_s :: new:349 old:master:317 diff:32 %:10
sheafcoh_s :: new:346 old:master:317 diff:29 %:9
sheafcoh_s :: new:348 old:master:317 diff:31 %:9

TwoGB-g2-3 :: new:414 old:master:300 diff:114 %:37
TwoGB-g2-3 :: new:411 old:master:300 diff:111 %:37
TwoGB-g2-3 :: new:418 old:master:300 diff:118 %:39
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
