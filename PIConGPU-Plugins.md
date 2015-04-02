You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > PIConGPU Plugins

***

| Plugin name | short description |
| ------------ | ----------------- |
| [[ADIOS|Plugin: ADIOS]]<sup>2</sup> | stores simulation data as ADIOS files |
| [[BinEnergyParticles|Plugin: BinEnergyParticles]] | energy histograms for electrons and ions |
| [[ChargeConservation|Plugin: ChargeConservation]] | *Heiko please add a description* |
| [[CountParticles|Plugin: CountParticles]] | count total number of macro particles |
| CountPerSuperCell | count macro particles *per supercell* |
| [[EnergyFields|Plugin: EnergyFields]] | electromagnetic field energy per time step |
| [[EnergyParticles|Plugin: EnergyParticles]] | kinetic and total energies summed over all electrons and/or ions |
| [[FieldEnergy|Plugin: FieldEnergy]]<sup>1</sup> | *missing* @Heikman |
| [[HDF5|Plugin: HDF5]]<sup>2</sup> | stores simulation data as libSplash-flavoured HDF5 files |
| [[Insituvolvis|Plugin: Insituvolvis]] | interactive 3D live visualization *currently not available* |
| [[Intensity|Plugin: Intensity]]<sup>1?</sup> | maximum and integrated electric field along the y-direction |
| [[LiveViewModule|Plugin: LiveViewModule]] | png based 2D live output |
| ParticleDensity | @Heikman |
| ParticleSpectrum<sup>1?</sup> | *same as BinEnergyParticles - remove?* @Heikman |
| [[Phase Space|Plugin: Phase Space]]<sup>2</sup> | Calculate 2D Phase Space |
| [[PngModule|Plugin: PngModule]] | pictures of 2D slices |
| [[PositionsParticles|Plugin: PositionsParticles]]<sup>1?</sup> | save trajectory, momentum, ... of a single particle (can be removed once python API is stable -> use HDF5 output) |
| [[Radiation|Plugin: Radiation]]<sup>2</sup> | compute emitted electromagnetic spectra |
| [[SliceFieldPrinter|Plugin: SliceFieldPrinter]] | Print out a slice of the electric and/or magnetic and/or current field |
| [[SumCurrents|Plugin: SumCurrents]] | compute the total current summed over all cells |
| TotalDivJ | *missing* @Heikman ~~(will be deleted)~~ no, its useful -> refactor |

### Notes

<sup>1</sup> Restart: Plugins with that flag overwrite their output of previous runs.
             **Save** the created files of these plugins before restarting in the same directory.

<sup>2</sup> Either **ADIOS** or **HDF5** is required for simulation restarts. If both are available, writing checkpoints with ADIOS is automatically preferred by the simulation.