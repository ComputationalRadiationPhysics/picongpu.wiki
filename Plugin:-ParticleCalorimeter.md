You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > ParticleCalorimeter


### What does this plugin compute?
A binned calorimeter of the amount of energy for a **massless** (WIP for arbitrary species) particle species per solid angle and energy-per-particle.

The solid angle bin is solely determined by the particle's momentum vector and not by its position, so we are emulating a calorimeter at infinite distance.

The calorimeter takes into account all existing particles as well as optionally all particles which have already left the global simulation volume.

### How to set it up?
The particle calorimeter plugin is configured by command line options. Additionally, in [particleCalorimeter.param]() the spatial calorimeter resolution can be customized and in [speciesDefinition.param](https://github.com/ComputationalRadiationPhysics/picongpu/blob/dev/src/picongpu/include/simulation_defines/param/speciesDefinition.param) a species can be marked for detecting outgoing particles.

#### Command line options

All options are denoted for the photon species here.

| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--ph_calorimeter.period` | The ouput periodicity of the plugin. A value of `100` would mean an output at simulation time step *0, 100, 200, ...*. |
| `--ph_calorimeter.numBinsTheta` | Specifies the number of bins used for the theta axis of the calorimeter. Defaults to `64`. |
| `--ph_calorimeter.numBinsPhi` | Specifies the number of bins used for the theta axis of the calorimeter. Defaults to `64`. |
| `--ph_calorimeter.numBinsEnergy` | Specifies the number of bins used for the energy axis of the calorimeter. Defaults to `1`, i.e. there is no energy binning. |
| ``--ph_calorimeter.minEnergy`` | minimal detectable energy in keV. Ignored if `numBinsEnergy` is `1`. Defaults to `0`. |
| ``--ph_calorimeter.maxEnergy`` | maximal detectable energy in keV. Ignored if `numBinsEnergy` is `1`. Defaults to `1000`. |
| ``--ph_calorimeter.logScale`` | if given the energy binning is logarithmic. |
| ``--ph_calorimeter.openingTheta`` | opening angle theta of the calorimeter in degrees. Defaults to the maximum value: `360`.
| ``--ph_calorimeter.openingPhi`` | opening angle phi of the calorimeter in degrees. Defaults to the maximum value: `360`.
| ``--ph_calorimeter.posTheta`` | theta coordinate of the calorimeter position in degrees. Defaults to the +y direction: `0`. |
| ``--ph_calorimeter.posPhi`` | phi coordinate of the calorimeter position in degrees. Defaults to the +y direction: `0`. |

**Coordinate System:** Theta and phi are orthogonal ordinates on a sphere's surface reaching both from `-180...+180` where the origin `(0,0)` points along the `+y` direction. In vicinity of the origin, theta points to `+x` and phi to `+z`.

**Orientation detail:** Since the calorimeters's 3D orientation is given by two parameters (`posTheta` and `posPhi`) there is one degree of freedom left which has to be fixed. Here, this is achieved by eliminating the roll in terms of Euler angles. However, when `posPhi` is exactly `+90` or `-90` degrees, ...

#### Tuning the spatial resolution
By default, the spatial bin size is chosen by dividing the opening angle by the number of bins for theta and phi respectively. The bin size can be tuned by customizing the mapping function in [particleCalorimeter.param]().

#### Detection of outgoing particles
In order to detect particles which are leaving the global simulation volume, the calorimeter plugin has to be triggered whenever this happens. This is established by adding the `DetectGuardParticles` template argument to `ParticleDescription` (see [speciesDefinition.param](https://github.com/ComputationalRadiationPhysics/picongpu/blob/dev/src/picongpu/include/simulation_defines/param/speciesDefinition.param)):
```
typedef Particles<
    ParticleDescription<
        bmpl::string<'p', 'h'>,
        SuperCellSize,
        DefaultAttributesSeq,
        ParticleFlagsPhotons,
        DetectGuardParticles
    >
> PIC_Photons;
```
Please make sure to have [DetectGuardParticles.def]() included.

### Output and analysis tools

#### Output
The calorimeters are stored in hdf5-files in the `simOutput/<species>_calorimeter` directory. The dataset within the hdf5-file is located at `/data/<timestep>/calorimeter`. Depending on whether energy binning is enabled the dataset is two or three dimensional. The dataset has the following attributes:

| Attribute | description |
| --------- | ----------- |
| `unitSI` | conversion factor from calorimeter value to Joule. |
| `maxTheta[deg]` | half of the opening angle theta. |
| `maxPhi[deg]` | half of the opening angle phi. |
| `posTheta[deg]` | theta coordinate of the calorimeter. |
| `posPhi[deg]` | phi coordinate of the calorimeter. |
| If energy binning is enabled: |
| `minEnergy[keV]` | minimal detectable energy. |
| `maxEnergy[keV]` | maximal detectable energy. |
| `logScale` | boolean indicating logarithmic scale. |

#### Analysis Tools

The first bin of the energy axis of the calorimeter contains all particle energy less than the minimal detectable energy whereas the last bin contains all particle energy greater than the maximal detectable energy. The inner bins map to the actual energy range of the calorimeter.

Sample script for plotting the spatial distribution and the energy distribution:
```python
f = h5.File("<path-to-hdf5-file>")
calorimeter = np.array(f["/data/<timestep>/calorimeter"])

# spatial energy distribution
# sum up the energy spectrum
plt.imshow(np.sum(calorimeter, axis=0))
plt.show()

# energy spectrum
# sum up all solid angles
plt.plot(np.sum(calorimeter, axis=(1,2)))
plt.show()
```