You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > HDF5


### What does this plugin do?
Stores simulation data such as fields and particles along with domain information,
conversion units etc. as [HDF5](http://www.hdfgroup.org/HDF5/) files. It uses [libSplash](https://github.com/ComputationalRadiationPhysics/libSplash) for writing HDF5 data. 
It is used for post-simulation analysis and for **restarts** of the simulation after a crash or an intended stop. 

### What is the format of the created HDF5 files?

We write our fields and particles in an open markup called **openPMD**.
You can investigate your files via a large collection of [tools and frameworks](https://github.com/openPMD/openPMD-projects) or your use the native HDF5 bindings of your [favourite programming language](https://en.wikipedia.org/wiki/Hierarchical_Data_Format#Interfaces).

**Resources for a quick-start:**
- [online tutorial](http://www.openPMD.org)
- [example files](https://github.com/openPMD/openPMD-example-datasets)
- [written standard](https://github.com/openPMD/openPMD-standard) of the openPMD standard
- [list of projects](https://github.com/openPMD/openPMD-projects) supporting openPMD files

### Corresponding .param file

The corresponding `.param` file is `fileOutput.param` (**before beta-rc6**: `unitless/fileOutput.unitless`).

One can e.g. disable the output of particles by setting:
```c++
/* output all species */
typedef VectorAllSpecies FileOutputParticles;
/* disable */
typedef bmpl::vector0< > FileOutputParticles;
```

### How to set it up?
You can use `--hdf5.period` and `--hdf5.file` to specify the output period and path and name of
the created fileset. For example, `--hdf5.period 128 --hdf5.file simData` will write the simulation data
to files of the form `simData_0.h5, simData_128.h5` in the default simulation output directory every 128 steps.
Note that this plugin will only be available if libSplash and HDF5 is found during compile configuration.

| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--hdf5.period`| Period after which simulation data should be stored on disk. Default is `0`, which means that no data is stored. |
| `--hdf5.file` | Relative or absolute fileset prefix for simulation data. If relative, files are stored under `simOutput`. Default is `h5`. |
| `--hdf5.checkpoint-file` | Relative or absolute fileset prefix for writing checkpoints. If relative, checkpoint files are stored under `simOutput/<checkpoint-directory>`. Default is `h5_checkpoint`. |
| `--hdf5.restart-file` | Relative or absolute fileset prefix for reading checkpoints. If relative, checkpoint files are searched under `simOutput/<checkpoint-directory>`. Default is `<checkpoint-file>`. |

### Additional tools

To work with the produced files, a variety of tools is available, see [this article](https://github.com/ComputationalRadiationPhysics/picongpu/wiki/HDF5).

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 

