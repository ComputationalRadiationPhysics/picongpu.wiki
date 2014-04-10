You are here: [[Home|Home]] > [[Developer Documentation|Home#wiki-developer-documentation]] > Debugging

***

This page collects some useful hints about how to debug a hybrid (CUDA + device) parallel (MPI) application.

### MPI + Valgrind

Use the [OpenMPI supressions list](https://www.open-mpi.org/faq/?category=debugging#valgrind_clean)
```bash
mpiexec ... valgrind --suppressions=$MPI_ROOT/share/openmpi/openmpi-valgrind.supp picongpu ...
```

### MPI + GDB

Trigger start and back trace afterwards:
```bash
mpiexec ... gdb -ex r -ex tb --args picongpu ...
```
(might need X11 and `xterm -e` before the gdb call?)

### CUDA + Valgrind

Check this [thread](https://devtalk.nvidia.com/default/topic/404607/valgrind-3-4-suppressions-a-little-howto/) (cuda 2.0) and [cudagrind](http://www.hlrs.de/organization/av/spmt/research/cudagrind/) (-> `cuda-memcheck`)