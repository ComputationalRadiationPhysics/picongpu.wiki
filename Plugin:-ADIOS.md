You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > ADIOS


### What does this plugin do?
Stores simulation data such as fields and particles as [ADIOS](https://www.olcf.ornl.gov/center-projects/adios) files. Files can be used for post-mortem analysis of the simulation data.

### How to set it up?
You can use `--adios.period` and `--adios.file` to specify the output period and path and name of
the created fileset. For example, `--adios.period 128 --adios.file simData` will write the simulation data
to files of the form `simData_0.bp, simData_128.bp` in the default simulation output directory every 128 steps.
Note that this plugin will only be available if ADIOS is found during compile configuration.

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 