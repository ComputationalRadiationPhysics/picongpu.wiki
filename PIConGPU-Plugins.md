You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > PIConGPU Plugins

| Plugin name | short description |
| ------------ | ----------------- |
| [[ADIOS|Plugin: ADIOS]] | stores simulation data as ADIOS files |
| [[BinEnergyParticles|Plugin: BinEnergyParticles]] | energy histograms for electrons and ions |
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
| [[PositionsParticles|Plugin: PositionsParticles]] | save trajectory, momentum, ... of a single particle |
| [[Radiation|Plugin: Radiation]] | compute emitted electromagnetic spectra |
| SliceFieldPrinter | *missing* |
| SliceFieldPrinterMulti | *missing* |
| [SumCurrents](PIConGPU-Plugins#wiki-sumcurrents) | compute the total current summed over all cells |
| TotalDivJ | *missing* @Heikman (will be deleted) |










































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
