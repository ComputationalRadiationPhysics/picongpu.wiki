You are here: [[Home|Home]] > [[Developer Documentation|Developer-Documentation]] > Performance Analysis

***

This page presents information on using performance analysis tools with PIConGPU.

### Score-P

**Update early 2016:** [Michael Sippel's Gist](https://gist.github.com/michamimosa/dbc3af089470ef491d45)

Score-P is a measurement infrastructure combining several open-source performance analysis tools. It enables to *trace* and *profile* massively-parallel applications, including hybrid MPI+CUDA programs.

PIConGPU has cmake support for Score-P. When building and installing the measurement tool, be sure to enable support for MPI and CUDA (and CUPTI)
```bash
<user>:<scorep-build-dir>$ ./configure ... --enable-mpi --enable-cuda
```
and set the `SCOREP_ROOT` environment variable to the Score-P installation directory. When configuring PIConGPU, pass the `-DSCOREP_ENABLE=ON` as a configuration flag:
```bash
# important for the linker to keep CUDA instrumentation in
<user>:<pic-build-dir>$ export SCOREP_WRAPPER_INSTRUMENTER_FLAGS="--mpp=mpi --cuda --verbose"
<user>:<pic-build-dir>$ <pic-src-dir>/configure <pic-paramset> -c "-DSCOREP_ENABLE=ON"
```

Before executing PIConGPU, several Score-P environment variables must be set in your batch environment template script. Some template scripts already provide these environment variables, e.g. `jaguar/batch_scorep_profile.tpl`. For your own script, set at least the following (buffer sizes may vary):
```
export SCOREP_ENABLE_TRACING=yes
export SCOREP_CUDA_ENABLE=yes,flushatexit
export SCOREP_CUDA_BUFFER=200M
export SCOREP_TOTAL_MEMORY=1G
export SCOREP_FILTERING_FILE=!TBG_dstPath/tbg/scorep.filter
```

When successfull, a new directory called `scorep-*` is created which contains the trace file `trace.otf2`. The trace can than be visualized with [Vampir](http://www.vampir.eu/).

Further information:
 - [Score-P website](http://www.score-p.org)
 - [Online documentation](https://silc.zih.tu-dresden.de/scorep-current/html/)
 - [Score-P training material slides](http://www.vi-hps.org/upload/material/tw-score-p/vi-hps-tw-scorep-08_Score_P.pdf)