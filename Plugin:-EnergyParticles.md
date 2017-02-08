You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > EnergyParticles

### What does this plugin compute?
This plugin computes the **kinetic and total energy summed over all particles** of a species for time steps specified. 

### How to set it up?
Only the time steps at which the total kinetic energy of all particles should be specified needs to be set via command line argument.

| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--e_energy.period 100` | Sets the time step period at which the energy of all **electrons** in the simulation should be simulated. If set to e.g. `100`, the energy is computed for time steps *0, 100, 200, ...*. The default value is `0`, meaning that the plugin does not compute the particle energy. |
| `--<species>_energy.period 42`  | Same as above, for any other species available. |

### Output
The plugin creates files prefixed with the species' name, e.g. `e_energy.dat` for the electron energies and `p_energy.dat` for proton energies. The file contains a header describing the columns.
```bash
#step Ekin_Joule E_Joule
```
Following the header, each line is the output of one time step. The time step is given as first value. The second value is the kinetic energy of all particles at that time step. And the last value is the total energy (kinetic + rest energy) of all particles at that time step.