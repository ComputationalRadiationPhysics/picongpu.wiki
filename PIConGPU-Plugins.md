You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > PIConGPU Plugins

***

| Plugin name | short description | notes |
| ------------ | ----------------- | ---- |
| [[ADIOS|Plugin: ADIOS]] | stores simulation data as ADIOS files | |
| [[BinEnergyParticles|Plugin: BinEnergyParticles]] | energy histograms for electrons and ions | <sup>1</sup> |
| [[CountParticles|Plugin: CountParticles]] | count total number of macro particles | <sup>1</sup> |
| CountPerSuperCell | count macro particles *per supercell* | |
| [[EnergyFields|Plugin: EnergyFields]] | electromagnetic field energy per time step | <sup>1</sup> |
| [[EnergyParticles|Plugin: EnergyParticles]] | kinetic and total energies summed over all electrons and/or ions | <sup>1</sup> |
| [[FieldEnergy|Plugin: FieldEnergy]] | *missing* @Heikman | <sup>1</sup> |
| [[HDF5|Plugin: HDF5]] | stores simulation data as libSplash-flavoured HDF5 files | |
| [[Insituvolvis|Plugin: Insituvolvis]] | interactiv 3D live visualization *currently not available* | |
| [[Intensity|Plugin: Intensity]] | maximum and integrated electric field along the y-direction | <sup>1?</sup> |
| [[LineSliceFields|Plugin: LineSliceFields]] | Prints out the electric field along the y-direction for cells in the middle of the simulated volume. | <sup>1?</sup> |
| [[LiveViewModule|Plugin: LiveViewModule]] | png based 2D live output | |
| ParticleDensity | @Heikman | |
| ParticleSpectrum | *same as BinEnergyParticles - remove?* @Heikman | |
| [[Phase Space|Plugin: Phase Space]] | Calculate 2D Phase Space | |
| [[PngModule|Plugin: PngModule]] | pictures of 2D slices | |
| [[PositionsParticles|Plugin: PositionsParticles]] | save trajectory, momentum, ... of a single particle (can be removed once python API is stable -> use HDF5 output) | <sup>1?</sup> |
| [[Radiation|Plugin: Radiation]] | compute emitted electromagnetic spectra | |
| [[SliceFieldPrinter|Plugin: SliceFieldPrinter]] | Print out a slice of the electric and/or magnetic field | <sup>1?</sup> |
| [[SumCurrents|Plugin: SumCurrents]] | compute the total current summed over all cells | |
| TotalDivJ | *missing* @Heikman ~~(will be deleted)~~ no, its useful -> refactor | |

### Notes

<sup>1</sup> Restart: Output of previous runs is overwritten.
             **Save** its files before restarting in the same directory.

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 


