You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > CountPerSuperCell

### What does this plugin compute?
This plugin counts the total number of *macro particles of aspicies* for each super cell and sstores the result in an hdf5 file. 
Only in case of constant particle density, where each macro particle describes the same number of real particles (weighting), conclusions on the plasma density can be drawn.

### How to set it up?
The *CountPerSuperCell* plugin is  complied for all species activated if hdf5 is enabled.
By specifying the perodicity of the output using the comand line argument `--e_macroParticlesPerSuperCell.period` (here for an electron species `e`) with picongpu, the plugin is enabled.
Setting `--e_macroParticlesPerSuperCell.period  100` adds the number of all electron like macro particles to the file `ElectronsCount.dat` for every 100th time step of the simulation.


### Output
The output is stores as hdf5 file in a sepearte directory. 


### Known Issues
nothing


--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 
