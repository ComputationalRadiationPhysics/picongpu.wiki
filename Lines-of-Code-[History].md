**Comparison of lines of code over major releases**

Commands:
```Bash
cd include
export PATH=$PATH:../src/tools/bin

# remove license header PIConGPU (only in C++ files)
for i in `echo "*.def *.h *.cpp *.cu *.hpp *.tpp *.kernel *.loader *.param *.unitless"` ; do findAndDo picongpu "$i" deleteHeadComment ; done
# remove license header libPMacc (only in C++ files)
for i in `echo "*.def *.h *.cpp *.cu *.hpp *.tpp *.kernel *.loader *.param *.unitless"` ; do findAndDo pmacc/ "$i" deleteHeadComment ; done

# count source code line for PIConGPU and libPMacc
cloc --skip-uniqueness  --force-lang="C/C++ Header",kernel --force-lang="C/C++ Header",tpp --force-lang="C/C++ Header",unitless --force-lang="C/C++ Header",param --force-lang="C/C++ Header",loader --force-lang="C/C++ Header",def --force-lang=CUDA,cu --force-lang="Bourne Shell",cfg --force-lang="Bourne Shell",tpl --exclude-dir=build,dist,target,tmp,x86_64-unknown-linux-gnu pmacc picongpu
```

release alpha:
------------
```
     546 text files.
     545 unique files.                              
      28 files ignored.

github.com/AlDanial/cloc v 1.70  T=0.83 s (631.4 files/s, 64791.2 lines/s)
--------------------------------------------------------------------------------
Language                      files          blank        comment           code
--------------------------------------------------------------------------------
C/C++ Header                    490          11224           7220          32365
Bourne Shell                     24            415            813            530
CMake                             2            103             99            265
CUDA                              2             36             24            104
C++                               1             24              7             74
Bourne Again Shell                2             31             86             39
--------------------------------------------------------------------------------
SUM:                            521          11833           8249          33377
--------------------------------------------------------------------------------
```

release 0.1.0:
------------
```
     687 text files.
     686 unique files.                              
      30 files ignored.

github.com/AlDanial/cloc v 1.70  T=1.03 s (637.0 files/s, 61988.9 lines/s)
--------------------------------------------------------------------------------
Language                      files          blank        comment           code
--------------------------------------------------------------------------------
C/C++ Header                    620          12888           8757          39079
Bourne Shell                     29            475            987            632
CMake                             2            167            179            381
CUDA                              2             34             26            109
C++                               1             24              7             75
Markdown                          2             10              0             42
Bourne Again Shell                2             31             86             39
--------------------------------------------------------------------------------
SUM:                            658          13629          10042          40357
--------------------------------------------------------------------------------
```

release 0.2.0:
------------
```
     903 text files.
     902 unique files.                              
      32 files ignored.

github.com/AlDanial/cloc v 1.70  T=1.40 s (621.5 files/s, 58813.7 lines/s)
--------------------------------------------------------------------------------
Language                      files          blank        comment           code
--------------------------------------------------------------------------------
C/C++ Header                    820          15323          12918          49530
Bourne Shell                     33            572           1198            741
CMake                             4            227            329            532
C++                               4             75             46            320
CUDA                              5             84             87            206
Markdown                          3             16              0             62
Bourne Again Shell                2             31             86             39
--------------------------------------------------------------------------------
SUM:                            871          16328          14664          51430
--------------------------------------------------------------------------------
```

release 0.3.0:
------------
```
     928 text files.
     927 unique files.                              
      14 files ignored.

github.com/AlDanial/cloc v 1.71  T=1.13 s (805.5 files/s, 79558.0 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
C/C++ Header                   864          16042          14932          54378
Bourne Shell                    34            594           1260            976
CMake                            5            242            350            517
CUDA                             6             95             82            347
C++                              5             83             46            328
-------------------------------------------------------------------------------
SUM:                           914          17056          16670          56546
-------------------------------------------------------------------------------
```


release 0.4.0:
------------
```
      976 text files.
     975 unique files.                              
       6 files ignored.

github.com/AlDanial/cloc v 1.71  T=4.05 s (239.6 files/s, 26267.6 lines/s)
-------------------------------------------------------------------------------
Language                     files          blank        comment           code
-------------------------------------------------------------------------------
C/C++ Header                   952          17631          19138          67231
C++                             14            218            131            931
CMake                            4            197            319            561
-------------------------------------------------------------------------------
SUM:                           970          18046          19588          68723
-------------------------------------------------------------------------------   
```