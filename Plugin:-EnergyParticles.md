You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > EnergyParticles





### What does this plugin compute?
This plugin computes the **kinetic and total energy summed over all particles** of a species (electrons and/or ions) for time steps specified. 


### How to set it up?
Only the time steps at which the total kinetic energy of all particles should be specified needs to be set via command line argument.

| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--energy_e.period ` | Sets the time step period at which the energy of all **electrons** in the simulation should be simulated. If set to e.g. `100`, the energy is computed for time steps *0, 100, 200, ...*. The default value is `0`, meaning that the plugin does not compute the particle energy. |
| `--energy_i.period` | Same as above, but for **ions**. |

### Output
The plugin create the file `EnergyElectrons.dat` for the electron energies and `EnergyIons.dat` for the ions energies. The file contains a header describing the columns.
```bash
#step Ekin_Joule E_Joule
```
Following the header, each line is the output of one time step. The time step is given as first value. The second value is the kinetic energy of all particles at that time step. And the last value is the total energy (kinetc+rest energy) of all particles at that time step.


### Known Issues
Currently, the output file is overwritten after restart.

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 