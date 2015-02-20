You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > ADIOS


### What does this plugin do?
Stores simulation data such as fields and particles as [ADIOS](https://www.olcf.ornl.gov/center-projects/adios) files. Files can be used for post-mortem analysis of the simulation data and for restarts of the simulation after a crash or an intended stop. 

### Corresponding .param file

The corresponding `.param` file is `fileOutput.param`.

One can e.g. disable the output of particles by setting:
```c++
/* output all species */
typedef VectorAllSpecies FileOutputParticles;
/* disable */
typedef bmpl::vector0< > FileOutputParticles;
```

### How to set it up?
You can use `--adios.period` and `--adios.file` to specify the output period and path and name of
the created fileset. For example, `--adios.period 128 --adios.file simData` will write the simulation data
to files of the form `simData_0.bp, simData_128.bp` in the default simulation output directory every 128 steps.
Note that this plugin will only be available if ADIOS is found during compile configuration.

| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--adios.period`| Period after which simulation data should be stored on disk. Default is `0`, which means that no data is stored. |
| `--adios.file` | Relative or absolute fileset prefix for simulation data. If relative, files are stored under `simOutput`. Default is `simDataAdios`. |
| `--adios.compression` | For ADIOS 1.7.0+, set data transform compression method. See `adios_config -m` for which compression methods are available. This flag also influences compression for checkpoints. |
| `--adios.aggregators` | Set number of I/O aggregator nodes for ADIOS `MPI_AGGREGATE` transport method. |
| `--adios.ost` | Set number of I/O OSTs for ADIOS `MPI_AGGREGATE` transport method. |

### Additional tools

To work with the produced files, a variety of tools is available, see [this article on our HDF5 tools](https://github.com/ComputationalRadiationPhysics/picongpu/wiki/HDF5).