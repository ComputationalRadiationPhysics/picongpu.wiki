You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > PositionsParticles





### What does this plugin compute?
This plugin prints out the *position, momentum, mass, macro particle weighting, electric charge and relativistic gamma factor* of one electron simulated with *PIConGPU*.
**It only works with one particle.**


### How to set it up?
By setting the command line flag `--pos_e.period` to a non-zero number, the analyzer is used.
In order to get the particle trajectory for each time step the period needs to be set to `1`, meaning `--pos_e.period 1`.
If less output is needed, e.g. only every 10th time step, the period can be set to different values, e.g. `--pos_e.period 10`.


### Output
The electron trajectory is written directly to the *standard out*.
Therefore, it goes both to `./simOutput/output`as well as to the output file specified by the machine used (usually the `stdout` file in the main directory of the simulation).
The output is ASCII-text only.
It has the following format:

```
[ANALYSIS] [_rank] [COUNTER] [_analyzerName] [_currentTimeStep] _currentTime {_position.x _position.y _position.z} {_momentum.x _momentum.y _momentum.z} _mass _weighting _charge _gamma
```
| Value | Description | Unit |
| ----- | ---- | ---- |
| `_rank`| MPI rank at which prints the particle position | *none* |
| `_analyzerName`| name of the plugin | always `PositionsElectrons`|
| `_currentTimeStep` | simulation time step = number of PIC cycles | *none* |
| `_currentTime` | simulation time in SI units | seconds |
| `_position.x` `_position.y` `_position.z` | location of the particle in space | meter |
| `_momentum.x` `_momentum.y` `_momentum.z` | momentum of particle | kg* m/s |
| `_mass` | mass of macro particle | kg |
| `_weighting` | number of electrons represented by the macro particle | *none* |
| `_charge` | charge of macro particle | Coulomb |
| `_gamma` | relativistic gamma factor of particle | *none* |

```bash
# an example output line:
[ANALYSIS] [2] [COUNTER] [PositionsElectrons] [878] 1.46440742e-14 {1.032e-05 4.570851689815522e-05 5.2e-06} {0 -1.
337873603181226e-21 0} 9.109382e-31 1 -1.602176e-19 4.999998569488525
```

In order to extract only the trajectory informations from the total output stored in `stdout`, the following command on a bash command line could be used:
```bash
grep e_position stdout > trajectory.dat
```

The particle data is then stored in `trajectory.dat`.

In order to extract e.g. the position from this line the following can be used:
```bash
cat trajectory.dat | awk '{print $7}' | sed -e "s/{//g" | sed -e 's/}//g' | sed -e 's/,/\t/g' > position.dat
```

### Warning
This plugin only works correctly if a single particle is simulated.
If more than one particle is simulated, the output becomes random, because only the information of one particle is printed.
> Perhaps, with the introduction of more particle species, this plugin might be upgraded to work with multiple particles.


### Known Issues
Currently, both `output` and `stdout`are overwritten at restart. 
All data from the plugin is lost, if these file are not backuped manually.

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 

