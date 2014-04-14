You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > PIConGPU Plugins

| Plugin name | short description |
| ------------ | ----------------- |
| [ADIOS](https://github.com/ComputationalRadiationPhysics/picongpu/wiki/Plugin:-ADIOS) | stores simulation data as ADIOS files |
| [BinEnergyParticles](https://github.com/ComputationalRadiationPhysics/picongpu/wiki/Plugin:-BinEnergyParticles) | energy histograms for electrons and ions |
| [[CountParticles|Plugin: CountParticles]] | count macro particles |
| [[EnergyFields|Plugin: EnergyFields]] | electromagnetic field energy per time step |
| [[EnergyParticles|Plugin: EnergyParticles]] | kinetic and total energies summed over all electrons and/or ions |
| [[FieldEnergy|Plugin: FieldEnergy]] | *missing* @Heikman |
| [[HDF5|Plugin: HDF5]] | stores simulation data as libSplash-flavoured HDF5 files | 
| [[Insituvolvis|Plugin: Insituvolvis]] | 3D live visualisation |
| [[Intensity|Plugin: Intensity]] | maximum and integrated electric field along the y-direction |
| LineSliceFields | *missing* |
| [[LiveViewModule|Plugin: LiveViewModule]] | png based 2D live output |
| ParticleDensity | @Heikman |
| ParticleSpectrum | *same as BinEnergyParticles - remove?* @Heikman |
| [[PngModule|Plugin: PngModule]] | pictures of 2D slices |
| [PositionsParticles](PIConGPU-Plugins#wiki-positionsparticles) | save trajectory, momentum, ... of a single particle |
| [Radiation](https://github.com/ComputationalRadiationPhysics/picongpu/wiki/Plugin:-Radiation) | compute emitted electromagnetic spectra |
| SliceFieldPrinter | *missing* |
| SliceFieldPrinterMulti | *missing* |
| [SumCurrents](PIConGPU-Plugins#wiki-sumcurrents) | compute the total current summed over all cells |
| TotalDivJ | *missing* @Heikman (will be deleted) |
















## PositionsParticles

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
| `_position.x` `_position.y` `_position.z` | location of the particle in space | meter |
| `_momentum.x` `_momentum.y` `_momentum.z` | momentum of particle | kg* m/s |
| `_mass` | mass of macro particle | kg |
| `_weighting` | number of electrons represented by the macro particle | *none* |
| `_charge` | charge of macro particle | Coulomb |
| `_gamma` | relativistic gamma factor of particle | *none* |

```bash
# an example output line:
[ANALYSIS] [2] [COUNTER] [PositionsElectrons] [878] 1.46440742e-14 {1.032e-05 4.570851689815522e-05 5.2e-06} {0 -1.
337873603181226e-21 0} 9.109382e-31 1 -1.602176e-19 4.999998569488525
```

In order to extract only the trajectory informations from the total output stored in `stdout`, the following command on a bash command line could be used:
```bash
grep PositionsElectrons stdout > trajectory.dat
```

The particle data is then stored in `trajectory.dat`.


### Warning
This plugin only works correctly if a single particle is simulated.
If more than one particle is simulated, the output becomes random, because only the information of one particle is printed.
> Perhaps, with the introduction of more particle species, this plugin might be upgraded to work with multiple particles.


### Known Issues
Currently, both `output` and `stdout`are overwritten at restart. 
All data from the plugin is lost, if these file are not backuped manually.




























## SumCurrents

### What does this plugin compute?
This plugin computes the total current integrated/added over the entire volume simulated.


### How to set it up?
The plugin can be activated by setting a non-zero value with the command line flag `--sumcurr.period`.
The value set with `--sumcurr.period` is the periodicity, at which the total current is computed.
E.g. `--sumcurr.period 100` computes and prints the total current for time step *0, 100, 200, ...*.

### Output
The result is printed to *standard output*. 
Therefore, it goes both to `./simOutput/output`as well as to the output file specified by the machine used (usually the `stdout` file in the main directory of the simulation).
The output is ASCII-text only.
It has the following format:

```
[ANALYSIS] [_rank] [COUNTER] [SumCurrents] [_currentTimeStep] {_current.x _current.y _current.z} Abs:_absCurrent
```

| Value | Description | Unit |
| ----- | ---- | ---- |
| `_rank`| MPI rank at which prints the particle position | *none* |
| `_currentTimeStep` | simulation time step = number of PIC cycles | *none* |
| `_current.x` `_current.y` `_current.z` | electric current | Ampere per second |
| `_absCurrent` | magnitude of current | Ampere per second |

In order to extract only the total current information from the output stored in `stdout`, the following command on a bash command line could be used:
```bash
grep SumCurrents stdout > totalCurrent.dat
```

The plugin data is then stored in `totalCurrent.dat`.

### Known Issues
Currently, both `output` and `stdout`are overwritten at restart. 
All data from the plugin is lost, if these file are not backuped manually. 
