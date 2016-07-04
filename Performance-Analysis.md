You are here: [[Home|Home]] > [[Developer Documentation|Developer-Documentation]] > Performance Analysis

***

This page presents information on using performance analysis tools with PIConGPU.

### Score-P

**Update early 2016 (Score-P 1.X):** [Michael Sippel's Gist](https://gist.github.com/michaelsippel/dbc3af089470ef491d45)

Score-P is a measurement infrastructure combining several open-source performance analysis tools. It enables to *trace* and *profile* massively-parallel applications, including hybrid MPI+CUDA programs.

PIConGPU has cmake support for Score-P. When building and installing the measurement tool, be sure to enable support for MPI and CUDA (and CUPTI).
```bash
<user>:<scorep-build-dir>$ ./configure ... --enable-mpi --enable-cuda
```
When configuring PIConGPU, use the Score-P wrapper scripts for the C++ and NVCC compiler.
Example for Titan:
```bash
# Switch off instrumentation by setting SCOREP_WRAPPER=OFF
<user>:<pic-build-dir>$ SCOREP_WRAPPER=OFF $PICSRC/configure -a sm_35 \
                            -c "-DCMAKE_CXX_COMPILER=`which scorep-CC` \
                            -DCUDA_NVCC_EXECUTABLE=`which scorep-nvcc`" \
                            ~/paramSets/case001

# Set instrumentation flags (--user if manual instrumentation is used)
<user>:<pic-build-dir>$ export SCOREP_WRAPPER_INSTRUMENTER_FLAGS="--cuda --mpp=mpi"
<user>:<pic-build-dir>$ make -j
<user>:<pic-build-dir>$ make install
```

Solution for OpenMP error: `error: ‘_ZTW9pomp_tpd_()’ is not a variable in clause ‘copyin’`
- extend `SCOREP_WRAPPER_INSTRUMENTER_FLAGS` with `--opari=--omp-tpd:--c++:--omp-tpd-mangling='gnu'`


Before executing PIConGPU, several Score-P environment variables must be set in your batch environment template script. Some template scripts already provide these environment variables, e.g. `titan-ornl/batch_scorep_profile.tpl`. For your own script, set at least the following (buffer sizes may vary):
```
export SCOREP_ENABLE_TRACING=yes
export SCOREP_CUDA_ENABLE=yes
export SCOREP_CUDA_BUFFER=200M
export SCOREP_TOTAL_MEMORY=1G
export SCOREP_FILTERING_FILE=!TBG_dstPath/tbg/scorep.filter
```

When successfull, a new directory called `scorep-*` is created which contains the trace file `trace.otf2`. The trace can than be visualized with [Vampir](http://www.vampir.eu/).

Further information:
 - [Score-P website](http://www.score-p.org)
 - [Online documentation](https://silc.zih.tu-dresden.de/scorep-current/html/)
 - [Score-P training material slides](http://www.vi-hps.org/upload/material/tw-score-p/vi-hps-tw-scorep-08_Score_P.pdf)