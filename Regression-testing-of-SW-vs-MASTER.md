# Testing on 64-bit ArchLinux (dilbert): master vs SW: default build vs SW: static build

## MASTER build:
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


# GB-benchmarks (mostly due to Gert-Martin Greuel): 

## MASTER results: 364.92
```
--- cohn3_0_dp_std          74.68 
--- cohn3_32003_dp_slimgb   0.25 
--- cohn3_32003_dp_std      0.24 
--- cyclic_7_HOMOG_32003_dp_slimgb 0.84 
--- cyclic_7_HOMOG_32003_dp_std 1.16 
--- cyclic_8_32003_dp_slimgb 29.06 
--- cyclic_8_32003_dp_std   32.78 
--- ecyclic_7_0_dp_slimgb   1.88 
--- ecyclic_7_0_dp_std      1.09 
--- ecyclic_7_32003_dp_slimgb 12.92 
--- ecyclic_7_32003_dp_std  0.97 
--- ecyclic_7_HOMOG_0_dp_slimgb 1.92 
--- ecyclic_7_HOMOG_0_dp_std 1.04 
--- ecyclic_7_HOMOG_32003_dp_slimgb 13.42 
--- ecyclic_7_HOMOG_32003_dp_std 0.93 
--- hairer_2_0_dp_slimgb    3.81 
--- hairer_2_0_dp_std       26.15 
--- katsura_8_HOMOG_32003_dp_slimgb 0.63 
--- katsura_8_HOMOG_32003_dp_std 0.86 
--- noon8_32003_dp_slimgb   10.26 
--- noon8_32003_dp_std      3.12 
--- noon9_32003_dp_slimgb   116.57 
--- noon9_32003_dp_std      29.80 
```

## SW-default diffs (>3%): 394.43

```
--- cyclic_8_32003_dp_slimgb 1 >> tst_timer_1 :: new:3681 old:2900 diff:781 %:26
--- ecyclic_7_32003_dp_slimgb 1 >> tst_timer_1 :: new:1503 old:1284 diff:219 %:17
--- ecyclic_7_HOMOG_32003_dp_slimgb 1 >> tst_timer_1 :: new:1560 old:1334 diff:226 %:16
--- noon8_32003_dp_slimgb 1 >> tst_timer_1 :: new:1120 old:1019 diff:101 %:9
--- noon9_32003_dp_slimgb 1 >> tst_timer_1 :: new:12706 old:11649 diff:1057 %:9
```

## SW-static diffs (>3%): 394.68

```
--- cyclic_8_32003_dp_slimgb 1 >> tst_timer_1 :: new:3686 old:2900 diff:786 %:27
--- ecyclic_7_32003_dp_slimgb 1 >> tst_timer_1 :: new:1498 old:1284 diff:214 %:16
--- ecyclic_7_HOMOG_0_dp_std 1 >> tst_timer_1 :: new:104 old:96 diff:8 %:8
--- ecyclic_7_HOMOG_32003_dp_slimgb 1 >> tst_timer_1 :: new:1575 old:1334 diff:241 %:18
--- noon8_32003_dp_slimgb 1 >> tst_timer_1 :: new:1112 old:1019 diff:93 %:9
--- noon8_32003_dp_std 1 >> tst_timer_1 :: new:329 old:305 diff:24 %:7
--- noon9_32003_dp_slimgb 1 >> tst_timer_1 :: new:12694 old:11649 diff:1045 %:8
```


# Test-suite: all runnable tests (master AND SW) in common: 2289 (TST/22.lst)

## Total Benchmark Time: 

### MASTER build:
 * 892.27, 878.55, 883.47

### default SW build: 
 * 968.28, 968.19, 968.17, 970.39, 971.95, 973.47
 * 828.78, 812.78 (in ||)?
 
### static SW build:
 * 964.75, 963.66, 963.44, 969.21, 967.47
 * 899.68 (in ||)?

### SW is slower on the following 24 tests:

 1. abusalem.stat.sdiff
 1. ask.stat.sdiff
 1. bug_40.stat.sdiff
 1. bug_tr276.stat.sdiff
 1. Ex_L3.stat.sdiff
 1. factorizep_s.stat.sdiff
 1. factorizeQa_s.stat.sdiff
 1. mult_general1.stat.sdiff
 1. primdec3.stat.sdiff
 1. ringz.stat.sdiff
 1. bern5_slimgb.stat.sdiff  (GB/slimgb?)
 1. gerhard_1_32003_lp.stat.sdiff
 1. Gonnet-83_1_32003_dp_slim.stat.sdiff
 1. rcyclic_15_32003_lp.stat.sdiff
 1. rcyclic_16_32003_lp.stat.sdiff
 1. rcyclic_17_32003_lp.stat.sdiff
 1. AlgDep-qso3-dp.stat.sdiff  (NC?)
 1. AnnFD-sl2-10.stat.sdiff
 1. AnnFD-sl2-15.stat.sdiff
 1. bfctAnn.stat.sdiff
 1. bfctOneGB.stat.sdiff
 1. SannfsBFCT.stat.sdiff
 1. sheafcoh_s.stat.sdiff
 1. TwoGB-g2-3.stat.sdiff

### default SW build, tests with a difference in tst_timer_1 >3/4%: 

```
abusalem.stat.sdiff:1 >> tst_timer_1 :: new:488 old:1376748821:3160:3-1-6:x86_64-Linux:316 diff:172 %:54
abusalem.stat.sdiff:1 >> tst_timer_1 :: new:488 old:1376748821:3160:3-1-6:x86_64-Linux:316 diff:172 %:54
abusalem.stat.sdiff:1 >> tst_timer_1 :: new:474 old:1376748821:3160:3-1-6:x86_64-Linux:316 diff:158 %:50
abusalem.stat.sdiff:1 >> tst_timer_1 :: new:482 old:1376748821:3160:3-1-6:x86_64-Linux:316 diff:166 %:52
AlgDep-qso3-dp.stat.sdiff:1 >> tst_timer_1 :: new:3033 old:1376748821:3160:3-1-6:x86_64-Linux:2775 diff:258 %:9
AlgDep-qso3-dp.stat.sdiff:1 >> tst_timer_1 :: new:3051 old:1376748821:3160:3-1-6:x86_64-Linux:2775 diff:276 %:9
AlgDep-qso3-dp.stat.sdiff:1 >> tst_timer_1 :: new:3066 old:1376748821:3160:3-1-6:x86_64-Linux:2775 diff:291 %:10
AnnFD-sl2-10.stat.sdiff:1 >> tst_timer_1 :: new:167 old:1376748821:3160:3-1-6:x86_64-Linux:114 diff:53 %:46
AnnFD-sl2-10.stat.sdiff:1 >> tst_timer_1 :: new:169 old:1376748821:3160:3-1-6:x86_64-Linux:114 diff:55 %:48
AnnFD-sl2-10.stat.sdiff:1 >> tst_timer_1 :: new:169 old:1376748821:3160:3-1-6:x86_64-Linux:114 diff:55 %:48
AnnFD-sl2-10.stat.sdiff:1 >> tst_timer_1 :: new:166 old:1376748821:3160:3-1-6:x86_64-Linux:114 diff:52 %:45
AnnFD-sl2-15.stat.sdiff:1 >> tst_timer_1 :: new:5185 old:1376748821:3160:3-1-6:x86_64-Linux:3188 diff:1997 %:62
AnnFD-sl2-15.stat.sdiff:1 >> tst_timer_1 :: new:5196 old:1376748821:3160:3-1-6:x86_64-Linux:3188 diff:2008 %:62
AnnFD-sl2-15.stat.sdiff:1 >> tst_timer_1 :: new:5175 old:1376748821:3160:3-1-6:x86_64-Linux:3188 diff:1987 %:62
AnnFD-sl2-15.stat.sdiff:1 >> tst_timer_1 :: new:5210 old:1376748821:3160:3-1-6:x86_64-Linux:3188 diff:2022 %:63
ask.stat.sdiff:1 >> tst_timer_1 :: new:3744 old:1376748821:3160:3-1-6:x86_64-Linux:3666 diff:78 %:2
ask.stat.sdiff:1 >> tst_timer_1 :: new:3806 old:1376748821:3160:3-1-6:x86_64-Linux:3666 diff:140 %:3
ask.stat.sdiff:1 >> tst_timer_1 :: new:3815 old:1376748821:3160:3-1-6:x86_64-Linux:3666 diff:149 %:4
ask.stat.sdiff:1 >> tst_timer_1 :: new:3785 old:1376748821:3160:3-1-6:x86_64-Linux:3666 diff:119 %:3
bern5_slimgb.stat.sdiff:1 >> tst_timer_1 :: new:2194 old:1376748821:3160:3-1-6:x86_64-Linux:1375 diff:819 %:59
bern5_slimgb.stat.sdiff:1 >> tst_timer_1 :: new:2191 old:1376748821:3160:3-1-6:x86_64-Linux:1375 diff:816 %:59
bern5_slimgb.stat.sdiff:1 >> tst_timer_1 :: new:2193 old:1376748821:3160:3-1-6:x86_64-Linux:1375 diff:818 %:59
bern5_slimgb.stat.sdiff:1 >> tst_timer_1 :: new:2198 old:1376748821:3160:3-1-6:x86_64-Linux:1375 diff:823 %:59
bfctAnn.stat.sdiff:1 >> tst_timer_1 :: new:1182 old:1376748821:3160:3-1-6:x86_64-Linux:364 diff:818 %:224
bfctAnn.stat.sdiff:1 >> tst_timer_1 :: new:1176 old:1376748821:3160:3-1-6:x86_64-Linux:364 diff:812 %:223
bfctAnn.stat.sdiff:1 >> tst_timer_1 :: new:1194 old:1376748821:3160:3-1-6:x86_64-Linux:364 diff:830 %:228
bfctAnn.stat.sdiff:1 >> tst_timer_1 :: new:1184 old:1376748821:3160:3-1-6:x86_64-Linux:364 diff:820 %:225
bfctOneGB.stat.sdiff:1 >> tst_timer_1 :: new:137 old:1376748821:3160:3-1-6:x86_64-Linux:90 diff:47 %:52
bfctOneGB.stat.sdiff:1 >> tst_timer_1 :: new:138 old:1376748821:3160:3-1-6:x86_64-Linux:90 diff:48 %:53
bfctOneGB.stat.sdiff:1 >> tst_timer_1 :: new:136 old:1376748821:3160:3-1-6:x86_64-Linux:90 diff:46 %:51
bfctOneGB.stat.sdiff:1 >> tst_timer_1 :: new:137 old:1376748821:3160:3-1-6:x86_64-Linux:90 diff:47 %:52
bug_40.stat.sdiff:1 >> tst_timer_1 :: new:161 old:1376748821:3160:3-1-6:x86_64-Linux:130 diff:31 %:23
bug_40.stat.sdiff:1 >> tst_timer_1 :: new:159 old:1376748821:3160:3-1-6:x86_64-Linux:130 diff:29 %:22
bug_40.stat.sdiff:1 >> tst_timer_1 :: new:161 old:1376748821:3160:3-1-6:x86_64-Linux:130 diff:31 %:23
bug_40.stat.sdiff:1 >> tst_timer_1 :: new:164 old:1376748821:3160:3-1-6:x86_64-Linux:130 diff:34 %:26
bug_tr276.stat.sdiff:1 >> tst_timer_1 :: new:1546 old:1376748821:3160:3-1-6:x86_64-Linux:1310 diff:236 %:18
bug_tr276.stat.sdiff:1 >> tst_timer_1 :: new:1552 old:1376748821:3160:3-1-6:x86_64-Linux:1310 diff:242 %:18
bug_tr276.stat.sdiff:1 >> tst_timer_1 :: new:1544 old:1376748821:3160:3-1-6:x86_64-Linux:1310 diff:234 %:17
bug_tr276.stat.sdiff:1 >> tst_timer_1 :: new:1536 old:1376748821:3160:3-1-6:x86_64-Linux:1310 diff:226 %:17
Ex_L3.stat.sdiff:1 >> tst_timer_1 :: new:5013 old:1376748821:3160:3-1-6:x86_64-Linux:4777 diff:236 %:4
Ex_L3.stat.sdiff:1 >> tst_timer_1 :: new:4960 old:1376748821:3160:3-1-6:x86_64-Linux:4777 diff:183 %:3
Ex_L3.stat.sdiff:1 >> tst_timer_1 :: new:4964 old:1376748821:3160:3-1-6:x86_64-Linux:4777 diff:187 %:3
Ex_L3.stat.sdiff:1 >> tst_timer_1 :: new:4987 old:1376748821:3160:3-1-6:x86_64-Linux:4777 diff:210 %:4
factorizep_s.stat.sdiff:2 >> tst_timer_1 :: new:3073 old:1376748821:3160:3-1-6:x86_64-Linux:2979 diff:94 %:3
factorizep_s.stat.sdiff:2 >> tst_timer_1 :: new:3072 old:1376748821:3160:3-1-6:x86_64-Linux:2979 diff:93 %:3
factorizep_s.stat.sdiff:2 >> tst_timer_1 :: new:3085 old:1376748821:3160:3-1-6:x86_64-Linux:2979 diff:106 %:3
factorizep_s.stat.sdiff:2 >> tst_timer_1 :: new:3090 old:1376748821:3160:3-1-6:x86_64-Linux:2979 diff:111 %:3
factorizeQa_s.stat.sdiff:1 >> tst_timer_1 :: new:189 old:1376748821:3160:3-1-6:x86_64-Linux:175 diff:14 %:8
factorizeQa_s.stat.sdiff:1 >> tst_timer_1 :: new:189 old:1376748821:3160:3-1-6:x86_64-Linux:175 diff:14 %:8
factorizeQa_s.stat.sdiff:1 >> tst_timer_1 :: new:192 old:1376748821:3160:3-1-6:x86_64-Linux:175 diff:17 %:9
factorizeQa_s.stat.sdiff:1 >> tst_timer_1 :: new:189 old:1376748821:3160:3-1-6:x86_64-Linux:175 diff:14 %:8
gerhard_1_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:257 old:1376748821:3160:3-1-6:x86_64-Linux:200 diff:57 %:28
gerhard_1_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:257 old:1376748821:3160:3-1-6:x86_64-Linux:200 diff:57 %:28
gerhard_1_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:255 old:1376748821:3160:3-1-6:x86_64-Linux:200 diff:55 %:27
gerhard_1_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:261 old:1376748821:3160:3-1-6:x86_64-Linux:200 diff:61 %:30
Gonnet-83_1_32003_dp_slim.stat.sdiff:1 >> tst_timer_1 :: new:232 old:1376748821:3160:3-1-6:x86_64-Linux:215 diff:17 %:7
Gonnet-83_1_32003_dp_slim.stat.sdiff:1 >> tst_timer_1 :: new:230 old:1376748821:3160:3-1-6:x86_64-Linux:215 diff:15 %:6
Gonnet-83_1_32003_dp_slim.stat.sdiff:1 >> tst_timer_1 :: new:233 old:1376748821:3160:3-1-6:x86_64-Linux:215 diff:18 %:8
Gonnet-83_1_32003_dp_slim.stat.sdiff:1 >> tst_timer_1 :: new:232 old:1376748821:3160:3-1-6:x86_64-Linux:215 diff:17 %:7
mult_general1.stat.sdiff:1 >> tst_timer_1 :: new:603 old:1376748821:3160:3-1-6:x86_64-Linux:434 diff:169 %:38
mult_general1.stat.sdiff:1 >> tst_timer_1 :: new:593 old:1376748821:3160:3-1-6:x86_64-Linux:434 diff:159 %:36
mult_general1.stat.sdiff:1 >> tst_timer_1 :: new:596 old:1376748821:3160:3-1-6:x86_64-Linux:434 diff:162 %:37
mult_general1.stat.sdiff:1 >> tst_timer_1 :: new:603 old:1376748821:3160:3-1-6:x86_64-Linux:434 diff:169 %:38
primdec3.stat.sdiff:1 >> tst_timer_1 :: new:11491 old:1376748821:3160:3-1-6:x86_64-Linux:9629 diff:1862 %:19
primdec3.stat.sdiff:1 >> tst_timer_1 :: new:11517 old:1376748821:3160:3-1-6:x86_64-Linux:9629 diff:1888 %:19
primdec3.stat.sdiff:1 >> tst_timer_1 :: new:11525 old:1376748821:3160:3-1-6:x86_64-Linux:9629 diff:1896 %:19
primdec3.stat.sdiff:1 >> tst_timer_1 :: new:11497 old:1376748821:3160:3-1-6:x86_64-Linux:9629 diff:1868 %:19
rcyclic_15_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:143 old:1376748821:3160:3-1-6:x86_64-Linux:112 diff:31 %:27
rcyclic_15_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:146 old:1376748821:3160:3-1-6:x86_64-Linux:112 diff:34 %:30
rcyclic_15_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:145 old:1376748821:3160:3-1-6:x86_64-Linux:112 diff:33 %:29
rcyclic_15_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:143 old:1376748821:3160:3-1-6:x86_64-Linux:112 diff:31 %:27
rcyclic_16_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:368 old:1376748821:3160:3-1-6:x86_64-Linux:281 diff:87 %:30
rcyclic_16_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:371 old:1376748821:3160:3-1-6:x86_64-Linux:281 diff:90 %:32
rcyclic_16_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:372 old:1376748821:3160:3-1-6:x86_64-Linux:281 diff:91 %:32
rcyclic_16_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:371 old:1376748821:3160:3-1-6:x86_64-Linux:281 diff:90 %:32
rcyclic_17_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:1786 old:1376748821:3160:3-1-6:x86_64-Linux:1305 diff:481 %:36
rcyclic_17_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:1792 old:1376748821:3160:3-1-6:x86_64-Linux:1305 diff:487 %:37
rcyclic_17_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:1788 old:1376748821:3160:3-1-6:x86_64-Linux:1305 diff:483 %:37
rcyclic_17_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:1801 old:1376748821:3160:3-1-6:x86_64-Linux:1305 diff:496 %:38
ringz.stat.sdiff:1 >> tst_timer_1 :: new:206 old:1376748821:3160:3-1-6:x86_64-Linux:176 diff:30 %:17
ringz.stat.sdiff:1 >> tst_timer_1 :: new:201 old:1376748821:3160:3-1-6:x86_64-Linux:176 diff:25 %:14
ringz.stat.sdiff:1 >> tst_timer_1 :: new:204 old:1376748821:3160:3-1-6:x86_64-Linux:176 diff:28 %:15
ringz.stat.sdiff:1 >> tst_timer_1 :: new:202 old:1376748821:3160:3-1-6:x86_64-Linux:176 diff:26 %:14
SannfsBFCT.stat.sdiff:1 >> tst_timer_1 :: new:1272 old:1376748821:3160:3-1-6:x86_64-Linux:325 diff:947 %:291
SannfsBFCT.stat.sdiff:1 >> tst_timer_1 :: new:1267 old:1376748821:3160:3-1-6:x86_64-Linux:325 diff:942 %:289
SannfsBFCT.stat.sdiff:1 >> tst_timer_1 :: new:1278 old:1376748821:3160:3-1-6:x86_64-Linux:325 diff:953 %:293
SannfsBFCT.stat.sdiff:1 >> tst_timer_1 :: new:1272 old:1376748821:3160:3-1-6:x86_64-Linux:325 diff:947 %:291
sheafcoh_s.stat.sdiff:1 >> tst_timer_1 :: new:348 old:1376748821:3160:3-1-6:x86_64-Linux:317 diff:31 %:9
sheafcoh_s.stat.sdiff:1 >> tst_timer_1 :: new:348 old:1376748821:3160:3-1-6:x86_64-Linux:317 diff:31 %:9
sheafcoh_s.stat.sdiff:1 >> tst_timer_1 :: new:356 old:1376748821:3160:3-1-6:x86_64-Linux:317 diff:39 %:12
sheafcoh_s.stat.sdiff:1 >> tst_timer_1 :: new:348 old:1376748821:3160:3-1-6:x86_64-Linux:317 diff:31 %:9
TwoGB-g2-3.stat.sdiff:1 >> tst_timer_1 :: new:412 old:1376748821:3160:3-1-6:x86_64-Linux:300 diff:112 %:37
TwoGB-g2-3.stat.sdiff:1 >> tst_timer_1 :: new:407 old:1376748821:3160:3-1-6:x86_64-Linux:300 diff:107 %:35
TwoGB-g2-3.stat.sdiff:1 >> tst_timer_1 :: new:412 old:1376748821:3160:3-1-6:x86_64-Linux:300 diff:112 %:37
TwoGB-g2-3.stat.sdiff:1 >> tst_timer_1 :: new:409 old:1376748821:3160:3-1-6:x86_64-Linux:300 diff:109 %:36
```

### static SW build, tests with a difference in tst_timer_1 > 3/4%: 

```
abusalem.stat.sdiff:1 >> tst_timer_1 :: new:489 old:1376748821:3160:3-1-6:x86_64-Linux:316 diff:173 %:54
abusalem.stat.sdiff:1 >> tst_timer_1 :: new:500 old:1376748821:3160:3-1-6:x86_64-Linux:316 diff:184 %:58
abusalem.stat.sdiff:1 >> tst_timer_1 :: new:479 old:1376748821:3160:3-1-6:x86_64-Linux:316 diff:163 %:51
AlgDep-qso3-dp.stat.sdiff:1 >> tst_timer_1 :: new:3018 old:1376748821:3160:3-1-6:x86_64-Linux:2775 diff:243 %:8
AlgDep-qso3-dp.stat.sdiff:1 >> tst_timer_1 :: new:3048 old:1376748821:3160:3-1-6:x86_64-Linux:2775 diff:273 %:9
AlgDep-qso3-dp.stat.sdiff:1 >> tst_timer_1 :: new:3036 old:1376748821:3160:3-1-6:x86_64-Linux:2775 diff:261 %:9
AnnFD-sl2-10.stat.sdiff:1 >> tst_timer_1 :: new:168 old:1376748821:3160:3-1-6:x86_64-Linux:114 diff:54 %:47
AnnFD-sl2-10.stat.sdiff:1 >> tst_timer_1 :: new:170 old:1376748821:3160:3-1-6:x86_64-Linux:114 diff:56 %:49
AnnFD-sl2-10.stat.sdiff:1 >> tst_timer_1 :: new:170 old:1376748821:3160:3-1-6:x86_64-Linux:114 diff:56 %:49
AnnFD-sl2-15.stat.sdiff:1 >> tst_timer_1 :: new:5212 old:1376748821:3160:3-1-6:x86_64-Linux:3188 diff:2024 %:63
AnnFD-sl2-15.stat.sdiff:1 >> tst_timer_1 :: new:5197 old:1376748821:3160:3-1-6:x86_64-Linux:3188 diff:2009 %:63
AnnFD-sl2-15.stat.sdiff:1 >> tst_timer_1 :: new:5252 old:1376748821:3160:3-1-6:x86_64-Linux:3188 diff:2064 %:64
ask.stat.sdiff:1 >> tst_timer_1 :: new:3767 old:1376748821:3160:3-1-6:x86_64-Linux:3666 diff:101 %:2
ask.stat.sdiff:1 >> tst_timer_1 :: new:3749 old:1376748821:3160:3-1-6:x86_64-Linux:3666 diff:83 %:2
ask.stat.sdiff:1 >> tst_timer_1 :: new:3900 old:1376748821:3160:3-1-6:x86_64-Linux:3666 diff:234 %:6
bern5_slimgb.stat.sdiff:1 >> tst_timer_1 :: new:2201 old:1376748821:3160:3-1-6:x86_64-Linux:1375 diff:826 %:60
bern5_slimgb.stat.sdiff:1 >> tst_timer_1 :: new:2196 old:1376748821:3160:3-1-6:x86_64-Linux:1375 diff:821 %:59
bern5_slimgb.stat.sdiff:1 >> tst_timer_1 :: new:2197 old:1376748821:3160:3-1-6:x86_64-Linux:1375 diff:822 %:59
bfctAnn.stat.sdiff:1 >> tst_timer_1 :: new:1223 old:1376748821:3160:3-1-6:x86_64-Linux:364 diff:859 %:235
bfctAnn.stat.sdiff:1 >> tst_timer_1 :: new:1181 old:1376748821:3160:3-1-6:x86_64-Linux:364 diff:817 %:224
bfctAnn.stat.sdiff:1 >> tst_timer_1 :: new:1173 old:1376748821:3160:3-1-6:x86_64-Linux:364 diff:809 %:222
bfctOneGB.stat.sdiff:1 >> tst_timer_1 :: new:142 old:1376748821:3160:3-1-6:x86_64-Linux:90 diff:52 %:57
bfctOneGB.stat.sdiff:1 >> tst_timer_1 :: new:146 old:1376748821:3160:3-1-6:x86_64-Linux:90 diff:56 %:62
bfctOneGB.stat.sdiff:1 >> tst_timer_1 :: new:145 old:1376748821:3160:3-1-6:x86_64-Linux:90 diff:55 %:61
bug_40.stat.sdiff:1 >> tst_timer_1 :: new:162 old:1376748821:3160:3-1-6:x86_64-Linux:130 diff:32 %:24
bug_40.stat.sdiff:1 >> tst_timer_1 :: new:160 old:1376748821:3160:3-1-6:x86_64-Linux:130 diff:30 %:23
bug_40.stat.sdiff:1 >> tst_timer_1 :: new:160 old:1376748821:3160:3-1-6:x86_64-Linux:130 diff:30 %:23
bug_tr276.stat.sdiff:1 >> tst_timer_1 :: new:1547 old:1376748821:3160:3-1-6:x86_64-Linux:1310 diff:237 %:18
bug_tr276.stat.sdiff:1 >> tst_timer_1 :: new:1547 old:1376748821:3160:3-1-6:x86_64-Linux:1310 diff:237 %:18
bug_tr276.stat.sdiff:1 >> tst_timer_1 :: new:1545 old:1376748821:3160:3-1-6:x86_64-Linux:1310 diff:235 %:17
Ex_L3.stat.sdiff:1 >> tst_timer_1 :: new:4994 old:1376748821:3160:3-1-6:x86_64-Linux:4777 diff:217 %:4
Ex_L3.stat.sdiff:1 >> tst_timer_1 :: new:4951 old:1376748821:3160:3-1-6:x86_64-Linux:4777 diff:174 %:3
Ex_L3.stat.sdiff:1 >> tst_timer_1 :: new:4963 old:1376748821:3160:3-1-6:x86_64-Linux:4777 diff:186 %:3
factorizep_s.stat.sdiff:2 >> tst_timer_1 :: new:3085 old:1376748821:3160:3-1-6:x86_64-Linux:2979 diff:106 %:3
factorizep_s.stat.sdiff:2 >> tst_timer_1 :: new:3084 old:1376748821:3160:3-1-6:x86_64-Linux:2979 diff:105 %:3
factorizep_s.stat.sdiff:2 >> tst_timer_1 :: new:3086 old:1376748821:3160:3-1-6:x86_64-Linux:2979 diff:107 %:3
factorizeQa_s.stat.sdiff:1 >> tst_timer_1 :: new:194 old:1376748821:3160:3-1-6:x86_64-Linux:175 diff:19 %:10
factorizeQa_s.stat.sdiff:1 >> tst_timer_1 :: new:187 old:1376748821:3160:3-1-6:x86_64-Linux:175 diff:12 %:6
factorizeQa_s.stat.sdiff:1 >> tst_timer_1 :: new:193 old:1376748821:3160:3-1-6:x86_64-Linux:175 diff:18 %:10
gerhard_1_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:257 old:1376748821:3160:3-1-6:x86_64-Linux:200 diff:57 %:28
gerhard_1_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:259 old:1376748821:3160:3-1-6:x86_64-Linux:200 diff:59 %:29
gerhard_1_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:254 old:1376748821:3160:3-1-6:x86_64-Linux:200 diff:54 %:27
Gonnet-83_1_32003_dp_slim.stat.sdiff:1 >> tst_timer_1 :: new:232 old:1376748821:3160:3-1-6:x86_64-Linux:215 diff:17 %:7
Gonnet-83_1_32003_dp_slim.stat.sdiff:1 >> tst_timer_1 :: new:233 old:1376748821:3160:3-1-6:x86_64-Linux:215 diff:18 %:8
Gonnet-83_1_32003_dp_slim.stat.sdiff:1 >> tst_timer_1 :: new:228 old:1376748821:3160:3-1-6:x86_64-Linux:215 diff:13 %:6
mult_general1.stat.sdiff:1 >> tst_timer_1 :: new:598 old:1376748821:3160:3-1-6:x86_64-Linux:434 diff:164 %:37
mult_general1.stat.sdiff:1 >> tst_timer_1 :: new:602 old:1376748821:3160:3-1-6:x86_64-Linux:434 diff:168 %:38
mult_general1.stat.sdiff:1 >> tst_timer_1 :: new:606 old:1376748821:3160:3-1-6:x86_64-Linux:434 diff:172 %:39
primdec3.stat.sdiff:1 >> tst_timer_1 :: new:11522 old:1376748821:3160:3-1-6:x86_64-Linux:9629 diff:1893 %:19
primdec3.stat.sdiff:1 >> tst_timer_1 :: new:11538 old:1376748821:3160:3-1-6:x86_64-Linux:9629 diff:1909 %:19
primdec3.stat.sdiff:1 >> tst_timer_1 :: new:11550 old:1376748821:3160:3-1-6:x86_64-Linux:9629 diff:1921 %:19
rcyclic_15_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:145 old:1376748821:3160:3-1-6:x86_64-Linux:112 diff:33 %:29
rcyclic_15_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:145 old:1376748821:3160:3-1-6:x86_64-Linux:112 diff:33 %:29
rcyclic_15_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:145 old:1376748821:3160:3-1-6:x86_64-Linux:112 diff:33 %:29
rcyclic_16_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:371 old:1376748821:3160:3-1-6:x86_64-Linux:281 diff:90 %:32
rcyclic_16_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:371 old:1376748821:3160:3-1-6:x86_64-Linux:281 diff:90 %:32
rcyclic_16_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:369 old:1376748821:3160:3-1-6:x86_64-Linux:281 diff:88 %:31
rcyclic_17_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:1799 old:1376748821:3160:3-1-6:x86_64-Linux:1305 diff:494 %:37
rcyclic_17_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:1793 old:1376748821:3160:3-1-6:x86_64-Linux:1305 diff:488 %:37
rcyclic_17_32003_lp.stat.sdiff:1 >> tst_timer_1 :: new:1799 old:1376748821:3160:3-1-6:x86_64-Linux:1305 diff:494 %:37
ringz.stat.sdiff:1 >> tst_timer_1 :: new:204 old:1376748821:3160:3-1-6:x86_64-Linux:176 diff:28 %:15
ringz.stat.sdiff:1 >> tst_timer_1 :: new:201 old:1376748821:3160:3-1-6:x86_64-Linux:176 diff:25 %:14
ringz.stat.sdiff:1 >> tst_timer_1 :: new:204 old:1376748821:3160:3-1-6:x86_64-Linux:176 diff:28 %:15
SannfsBFCT.stat.sdiff:1 >> tst_timer_1 :: new:1278 old:1376748821:3160:3-1-6:x86_64-Linux:325 diff:953 %:293
SannfsBFCT.stat.sdiff:1 >> tst_timer_1 :: new:1280 old:1376748821:3160:3-1-6:x86_64-Linux:325 diff:955 %:293
SannfsBFCT.stat.sdiff:1 >> tst_timer_1 :: new:1295 old:1376748821:3160:3-1-6:x86_64-Linux:325 diff:970 %:298
sheafcoh_s.stat.sdiff:1 >> tst_timer_1 :: new:349 old:1376748821:3160:3-1-6:x86_64-Linux:317 diff:32 %:10
sheafcoh_s.stat.sdiff:1 >> tst_timer_1 :: new:346 old:1376748821:3160:3-1-6:x86_64-Linux:317 diff:29 %:9
sheafcoh_s.stat.sdiff:1 >> tst_timer_1 :: new:348 old:1376748821:3160:3-1-6:x86_64-Linux:317 diff:31 %:9
TwoGB-g2-3.stat.sdiff:1 >> tst_timer_1 :: new:414 old:1376748821:3160:3-1-6:x86_64-Linux:300 diff:114 %:37
TwoGB-g2-3.stat.sdiff:1 >> tst_timer_1 :: new:411 old:1376748821:3160:3-1-6:x86_64-Linux:300 diff:111 %:37
TwoGB-g2-3.stat.sdiff:1 >> tst_timer_1 :: new:418 old:1376748821:3160:3-1-6:x86_64-Linux:300 diff:118 %:39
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
