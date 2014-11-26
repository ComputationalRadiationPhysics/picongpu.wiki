You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > PIConGPU Plugins

***

| Plugin name | short description |
| ------------ | ----------------- |
| [[ADIOS|Plugin: ADIOS]] | stores simulation data as ADIOS files |
| [[BinEnergyParticles|Plugin: BinEnergyParticles]] | energy histograms for electrons and ions |
| [[CountParticles|Plugin: CountParticles]]<sup>1</sup> | count total number of macro particles |
| CountPerSuperCell | count macro particles *per supercell* |
| [[EnergyFields|Plugin: EnergyFields]]<sup>1</sup> | electromagnetic field energy per time step |
| [[EnergyParticles|Plugin: EnergyParticles]]<sup>1</sup> | kinetic and total energies summed over all electrons and/or ions |
| [[FieldEnergy|Plugin: FieldEnergy]]<sup>1</sup> | *missing* @Heikman |
| [[HDF5|Plugin: HDF5]] | stores simulation data as libSplash-flavoured HDF5 files |
| [[Insituvolvis|Plugin: Insituvolvis]] | interactiv 3D live visualization *currently not available* |
| [[Intensity|Plugin: Intensity]]<sup>1?</sup> | maximum and integrated electric field along the y-direction |
| [[LineSliceFields|Plugin: LineSliceFields]]<sup>1?</sup> | Prints out the electric field along the y-direction for cells in the middle of the simulated volume. |
| [[LiveViewModule|Plugin: LiveViewModule]] | png based 2D live output |
| ParticleDensity | @Heikman |
| ParticleSpectrum<sup>1?</sup> | *same as BinEnergyParticles - remove?* @Heikman |
| [[Phase Space|Plugin: Phase Space]] | Calculate 2D Phase Space |
| [[PngModule|Plugin: PngModule]] | pictures of 2D slices |
| [[PositionsParticles|Plugin: PositionsParticles]]<sup>1?</sup> | save trajectory, momentum, ... of a single particle (can be removed once python API is stable -> use HDF5 output) |
| [[Radiation|Plugin: Radiation]] | compute emitted electromagnetic spectra |
| [[SliceFieldPrinter|Plugin: SliceFieldPrinter]] | Print out a slice of the electric and/or magnetic and/or current field |
| [[SumCurrents|Plugin: SumCurrents]] | compute the total current summed over all cells |
| TotalDivJ | *missing* @Heikman ~~(will be deleted)~~ no, its useful -> refactor |

### Notes

<sup>1</sup> Restart: Output of previous runs is overwritten.
             **Save** its files before restarting in the same directory.

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 


