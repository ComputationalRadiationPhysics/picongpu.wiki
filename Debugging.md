You are here: [[Home|Home]] > [[Developer Documentation|Developer-Documentation]] > Debugging

***

This page collects some useful hints about how to debug a hybrid (CUDA + device) parallel (MPI) application.

### MPI + Valgrind

Use the [OpenMPI supressions list](https://www.open-mpi.org/faq/?category=debugging#valgrind_clean)
```bash
mpiexec <mpi flags> valgrind --suppressions=$MPI_ROOT/share/openmpi/openmpi-valgrind.supp picongpu ...
```

### MPI + GDB

Login into an interactive shell/batch session with X-forwarding `ssh -X`.
Launch PIConGPU with `gdb` and trigger start and back trace automatically:
```bash
mpiexec <mpi flags> xterm -e gdb -ex r -ex tb --args picongpu ...
```

### CUDA + Valgrind

Check this [thread](https://devtalk.nvidia.com/default/topic/404607/valgrind-3-4-suppressions-a-little-howto/) (cuda 2.0) and [cudagrind](http://www.hlrs.de/organization/av/spmt/research/cudagrind/) (-> `cuda-memcheck`)