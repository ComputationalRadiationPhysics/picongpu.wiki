You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > PIConGPU Plugins

***

**PLEASE DO NOT EDIT THESE PAGES ANYMORE!!**

THE NEW PLUGINS WILL SOON BE HERE: http://picongpu.readthedocs.io/en/latest/usage/plugins.html

| Plugin name | short description |
| ------------ | ----------------- |
| [[ADIOS|Plugin: ADIOS]]<sup>2</sup> | stores simulation data as ADIOS files |
| [[energyHistogram|Plugin: energyHistogram]] | energy histograms for electrons and ions |
| [[ChargeConservation|Plugin: ChargeConservation]] | maximum difference between electron charge density and div E |
| [[CountParticles|Plugin: CountParticles]] | count total number of macro particles |
| [[CountPerSuperCell|Plugin: CountPerSuperCell]] | count macro particles *per supercell* |
| [[EnergyFields|Plugin: EnergyFields]] | electromagnetic field energy per time step |
| [[EnergyParticles|Plugin: EnergyParticles]] | kinetic and total energies summed over all electrons and/or ions |
| [[HDF5|Plugin: HDF5]]<sup>2</sup> | stores simulation data as libSplash-flavoured HDF5 files |
| [[ISAAC|Plugin: ISAAC]] | interactive 3D live visualization |
| [[Intensity|Plugin: Intensity]]<sup>1?</sup> | maximum and integrated electric field along the y-direction |
| [[LiveViewModule|Plugin: LiveViewModule]] | png based 2D live output |
| [[ParticleCalorimeter|Plugin: ParticleCalorimeter]]<sup>3</sup> | spatially resolved, particle energy detector in infinite distance |
| [[ParticleMerger|Plugin: ParticleMerger]] | macro particle merging |
| [[Phase Space|Plugin: Phase Space]]<sup>2</sup> | Calculate 2D Phase Space |
| [[PngModule|Plugin: PngModule]] | pictures of 2D slices |
| [[PositionsParticles|Plugin: PositionsParticles]]<sup>1</sup> | save trajectory, momentum, ... of a single particle (can be removed once python API is stable -> use HDF5 output) |
| [[Radiation|Plugin: Radiation]]<sup>2</sup> | compute emitted electromagnetic spectra |
| [[ResourceLog|Plugin: ResourceLog]] | monitor used hardware resources & memory |
| [[SliceFieldPrinter|Plugin: SliceFieldPrinter]] | print out a slice of the electric and/or magnetic and/or current field |
| [[SumCurrents|Plugin: SumCurrents]] | compute the total current summed over all cells |
| [[ResourceLog|Plugin: ResourceLog]] | writes resource information to output streams |

### Notes

<sup>1</sup> Restart: Plugins with that flag overwrite their output of previous runs.
             **Save** the created files of these plugins before restarting in the same directory.

<sup>2</sup> Either **ADIOS** or **HDF5** is required for simulation restarts. If both are available, writing checkpoints with ADIOS is automatically preferred by the simulation.

<sup>3</sup> Can remember particles that left the box at a certain time step.