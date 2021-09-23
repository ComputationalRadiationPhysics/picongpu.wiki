You are here: [[Home|Home]] > [[Developer Documentation|Developer-Documentation]] > Debugging

***

# Build Type

Change your build type from `Release` to `Debug`: `pic-configure -c "-DCMAKE_BUILD_TYPE=Debug" [...]`

# Add Additional Log Information

You can add additional information to your output by adding `-DPIC_VERBOSE=<N>` and `-DPMACC_VERBOSE=<M>` to your `cmake` options during compile time (or use `ccmake .` after `pic-configure [...]`).

To activate multiple levels, simply **add them**.

**Example:**

```bash
# PHYSICS (1) + CRITICAL(4) + SIMULATION_STATE(16)
pic-configure -c "-DCMAKE_BUILD_TYPE=Debug -DPIC_VERBOSE=21" ../paramSets/lwfa
```

## PIConGPU Log Levels

From [src/picongpu/include/debug/PIConGPUVerbose.hpp](https://github.com/ComputationalRadiationPhysics/picongpu/blob/f9c0a0ae9341710cddd1ab902d6a68e7152aba37/src/picongpu/include/debug/PIConGPUVerbose.hpp#L38-L44):

```c++
DEFINE_LOGLVL(0,NOTHING);
DEFINE_LOGLVL(1,PHYSICS);
DEFINE_LOGLVL(2,DOMAINS);
DEFINE_LOGLVL(4,CRITICAL);
DEFINE_LOGLVL(8,MEMORY);
DEFINE_LOGLVL(16,SIMULATION_STATE);
DEFINE_LOGLVL(32,INPUT_OUTPUT);
```

## libPMacc Log Levels

From [src/libPMacc/include/debug/PMaccVerbose.hpp](https://github.com/ComputationalRadiationPhysics/picongpu/blob/776026b12f2a327a01836fd6c636da05f65086df/src/libPMacc/include/debug/PMaccVerbose.hpp#L40-L46):

```c++
DEFINE_LOGLVL(0,NOTHING);
DEFINE_LOGLVL(1,MEMORY);
DEFINE_LOGLVL(2,INFO);
DEFINE_LOGLVL(4,CRITICAL);
DEFINE_LOGLVL(8,MPI);
DEFINE_LOGLVL(16,CUDA_RT);
DEFINE_LOGLVL(32,COMMUNICATION);
DEFINE_LOGLVL(64,EVENT);
```
## Show types during compile time

A very useful tool to find out the resolved type of an object that produces a compile time error is:
`PMACC_CASSERT_MSG_TYPE(pmacc_msg,pmacc_typeInfo,...)`, defined in `libPMacc/include/static_assert.hpp`   
Therein: 
- `pmacc_msg` can be a self-defined message but must be a valid C++ class name
- `pmacc_typeInfo` is the type to be resolved
- `...` must be a condition that returns `true` or `false`
The static assert will fail if the condition is false and return the message and the resolved type.   
*Example:*
```c++
PMACC_CASSERT_MSG_TYPE(
                        This_is_the_resolved_type_of_MyObjectType,
                        MyObjectType,
                        1==2
                      );
MyObjectType myObject; // this declaration crashed for you previously
myObject(arg1,arg2,...)
```

## Add Debug Flags to the Code

The following tools will profit from additional information in your compiled binaries, such as code lines.

Consider activating at least the following [cmake flags](https://github.com/ComputationalRadiationPhysics/picongpu/wiki/Configuration-flags) with `ccmake .` after the [configure](https://github.com/ComputationalRadiationPhysics/picongpu/wiki/Configure-an-example) step:

- `-DCUDA_SHOW_CODELINES=ON`:source code lines known in `cuda-gdb` and source code lines in ptx code (if kept via `-DCUDA_KEEP_FILES=ON`
- `-DPMACC_BLOCKING_KERNEL=ON`: no parallel kernels any more -> `cudaGetLastError()` is now at the exact right kernel that crashes
- `-DCUPLA_STREAM_ASYNC_ENABLE=OFF`: disable asynchronous streams (requires PIConGPU 0.4.0+)
- `-DCUDA_NVCC_FLAGS_DEBUG="-g;-G"`: adds full in-device symbols, very long compile time, heavy RT overhead

On more information on the flags or how to use `ccmake`, see our [documentation on available cmake flags](Configuration-flags).

*A warning on debug flags:* using `-g`/`-G` usually implies *no code optimization* or `-O0`. That might *alter* your code and can make it hard to track down *race conditions*.

***

# Parallel Debugging

This page collects some useful hints about how to debug a hybrid (CUDA + device) parallel (MPI) application.

## MPI + Valgrind

Use the [OpenMPI supressions list](https://www.open-mpi.org/faq/?category=debugging#valgrind_clean)
```bash
mpiexec <mpi flags> valgrind --suppressions=$MPI_ROOT/share/openmpi/openmpi-valgrind.supp picongpu ...
```

See also: [Valgrind Manual, section 4.9 - Debugging MPI Parallel Programs with Valgrind](http://valgrind.org/docs/manual/mc-manual.html#mc-manual.mpiwrap)

### Workflow to Create Suppression Files

Suppression files for MPI, network layers and I/O libraries are often out-of-date or not existent.
So we need to create our own in order not to drown in noise.

Assume you debug a feature that you can turn on/off (such as a plugin) where you expect to find a memory access violation of leak.

The following workflow allows to suppress all "background" noise by running the program first, silencing all existing valgrind messages, and then running again with the feature to debug turned on.

1. run PIConGPU without output, "train" suppression file
2. run again with suppression file in scenario that fails

only helps if the memory violation is runtime triggered and not already present in case 1.:
```bash
valgrind --leak-check=full --show-reachable=yes --error-limit=no --gen-suppressions=all --log-file=picongpu_all.log \
    ./bin/picongpu -d 1 1 1 -g 12 80 12 --periodic 1 1 1 -s 10
cat picongpu_all.log | ./parse_valgrind_suppressions.sh > picongpu_all.supp

# assuming you debug the HDF5 plugin, enable it now
valgrind --leak-check=full --show-reachable=yes --error-limit=no --suppressions=./picongpu_all.supp --log-file=picongpu_hdf5.log \
    ./bin/picongpu -d 1 1 1 -g 12 80 12 --periodic 1 1 1 -s 10 --hdf5.period 10 --hdf5.file simData
```

[parse_valgrind_suppressions.sh](https://github.com/ComputationalRadiationPhysics/picongpu/files/2629353/parse_valgrind_suppressions.sh.txt) ([originally from wxwidgets](https://wiki.wxwidgets.org/Parse_valgrind_suppressions.sh))

## MPI + GDB

*Multi-Node Host-Side*

Login into an interactive shell/batch session with X-forwarding `ssh -X`.
Launch PIConGPU with `gdb` and trigger start and back trace automatically:
```bash
mpiexec <mpi flags> xterm -e gdb -ex r -ex bt --args picongpu ...
```

For non-interative use, use `gdb --batch -ex r -ex bt ...` .

## MPI + CUDA-MEMCHECK

```bash
mpiexec <mpi flags> cuda-memcheck --tool <memcheck|racecheck> picongpu ...
```

## CUDA-GDB

*Single-Node device-side*

[Manual](http://docs.nvidia.com/cuda/cuda-gdb/).

(!) Compile with `nvcc -g -G <...>` if you want to set device-side breakpoints.

```bash
cd <path>/simOutput
cuda-gdb --args <path2picongpu> -d 1 1 1 -g <...> -s 100 <...> 
```
in `cuda-gdb`:
```gdb
# breakpoints before running the code (if the code lines was not optimized out)
b <FileName>:<LineNumber>
# run program
r
# alternatively: start next step
# print a variable when code stopped or crashed
print <var>
# backtrace: where is the current line of code in the program
bt
# surrounding code lines
list
```

For non-interative use, use `cuda-gdb --batch -ex r -ex bt ...` .