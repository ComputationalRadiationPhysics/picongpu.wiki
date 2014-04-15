You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > HDF5




### What does this plugin do?
Stores simulation data such as fields and particles along with domain information,
conversion units etc. as [HDF5](http://www.hdfgroup.org/HDF5/) files. It uses [libSplash](https://github.com/ComputationalRadiationPhysics/libSplash) for writing HDF5 data. 
It is used for post-simulation analysis and for **restarts** of the simulation after a crash or an intended stop. 

### How to set it up?
You can use `--hdf5.period` and `--hdf5.file` to specify the output period and path and name of
the created fileset. For example, `--hdf5.period 128 --hdf5.file simData` will write the simulation data
to files of the form `simData_0.h5, simData_128.h5` in the default simulation output directory every 128 steps.
In order to restart a simulation from an existing hdf5 data dump (stored in the files specified by `--hdf5.file`), the user needs to set the flag `--hdf5.continue`.
Note that this plugin will only be available if libSplash and HDF5 is found during compile configuration.

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 

