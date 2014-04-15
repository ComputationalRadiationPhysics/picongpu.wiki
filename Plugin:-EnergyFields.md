You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > EnergyFields



### What does this plugin compute?
This plugin computes the total energy contained in the electric and magnetic field of the entire volume simulated.
The energy is computed for user specified time steps.

### How to set it up?
 By setting the PIConGPU command line flag `--energy_fields.period` to a non-zero value the plugin computes the total field energy. 
The default value is `0`, meaning that the total field energy is not stored.
By setting e.g. `--energy_fields.period 100` the total field energy is computed for time steps *0, 100, 200, ...*.


### Output
The data ist stored in `EnergyFields.dat`.
There are two columns.
The first gives the time step.
The second is the total field energy in **Joule**.
The first row is a comment describing the columns:
```bash
#step Joule
```

### Known Issues
Currently, the output file is overwritten after restart.


--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 