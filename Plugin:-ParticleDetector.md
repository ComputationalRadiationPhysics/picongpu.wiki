You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > ParticleDetector


### What does this plugin compute?
A histogram of the amount of energy for a **massless** (WIP for arbitrary species) particle species per solid angle and energy-per-particle. The term *histogram* may be a bit misleading here, because it's not counting particles but collecting energy, so a bin holds a certain *amount of energy*.

The solid angle bin is solely determined by the particle's momentum vector and not by its position, so we are emulating a detector at infinite distance.

The detector takes into account all existing particles as well as optionally all particles which have already left the global simulation volume.

### How to set it up?
The particle detector plugin is configured by command line options. Additionally, in [particleDetector.param]() the spatial detector resolution can be customized and in [speciesDefinition.param](https://github.com/ComputationalRadiationPhysics/picongpu/blob/dev/src/picongpu/include/simulation_defines/param/speciesDefinition.param) a species can be marked for detecting outgoing particles.

#### Command line options

All options are denoted for the photon species here.

| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--ph_detector.period` | The ouput periodicity of the histogram. A value of `100` would mean an output at simulation time step *0, 100, 200, ...*. |
| `--ph_detector.numBinsTheta` | Specifies the number of bins used for the theta axis of the histogram. Defaults to `64`. |
| `--ph_detector.numBinsPhi` | Specifies the number of bins used for the theta axis of the histogram. Defaults to `64`. |
| `--ph_detector.numBinsEnergy` | Specifies the number of bins used for the energy axis of the histogram. Defaults to `1`, i.e. there is no energy binning. |
| ``--ph_detector.minEnergy`` | minimal detectable energy in keV. Ignored if `numBinsEnergy` is `1`. Defaults to `0`. |
| ``--ph_detector.maxEnergy`` | maximal detectable energy in keV. Ignored if `numBinsEnergy` is `1`. Defaults to `1000`. |
| ``--ph_detector.logScale`` | if set to `1` the energy binning is logarithmic to the base of 10. Ignored if `numBinsEnergy` is `1`. Defaults to `0`. |
| ``--ph_detector.openingTheta`` | opening angle theta of the detector in degrees. Defaults to the maximum value: `360`.
| ``--ph_detector.openingPhi`` | opening angle phi of the detector in degrees. Defaults to the maximum value: `360`.
| ``--ph_detector.posTheta`` | theta coordinate of the detector position in degrees. Defaults to the +y direction: `0`. |
| ``--ph_detector.posPhi`` | phi coordinate of the detector position in degrees. Defaults to the +y direction: `0`. |

**Coordinate System:** Theta and phi are orthogonal ordinates on a sphere's surface reaching both from `-180...+180` where the origin `(0,0)` points along the `+y` direction. In vicinity of the origin, theta points to `+x` and phi to `+z`.

#### Tuning the spatial resolution
By default, the spatial bin size is chosen by dividing the opening angle by the number of bins for theta and phi respectively. In order to tune the bin size, the mapping function in [particleDetector.param]() can be customized.

#### Detection of outgoing particles
In order to detect particles which are leaving the global simulation volume, the detector plugin has to be triggered whenever this happens. This is established by adding the `DetectGuardParticles` template argument to `ParticleDescription` (see [speciesDefinition.param](https://github.com/ComputationalRadiationPhysics/picongpu/blob/dev/src/picongpu/include/simulation_defines/param/speciesDefinition.param)):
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
The histograms are stored in hdf5-files in the `simOutput/<species>_detector` directory. The dataset within the hdf5-file is located at `/data/<timestep>/detector`. Depending on whether energy binning is enabled the dataset is two or three dimensional. The dataset has the following attributes:

| Attribute | description |
| --------- | ----------- |
| `unitSI` | conversion factor from histogram value to Joule. |
| `maxTheta[deg]` | half of the opening angle theta. |
| `maxPhi[deg]` | half of the opening angle phi. |
| `posTheta[deg]` | theta coordinate of the detector. |
| `posPhi[deg]` | phi coordinate of the detector. |
| If energy binning is enabled: |
| `minEnergy[keV]` | minimal detectable energy. |
| `maxEnergy[keV]` | maximal detectable energy. |
| `logScale` | boolean indicating logarithmic scale. |

#### Analysis Tools

The first bin of the energy histogram contains all particle energy less than the minimal detectable energy whereas the last bin contains all particle energy greater than the maximal detectable energy. The inner bins map to the actual energy range of the detector.

Sample script for plotting the spatial distribution and the energy histogram.
```python
f = h5.File("<path-to-hdf5-file>")
detector = np.array(f["/data/<timestep>/detector"])

# spatial energy distribution
# sum up the energy spectrum
plt.imshow(np.sum(detector, axis=0))
plt.show()

# energy spectrum
# sum up all solid angles
plt.plot(np.sum(detector, axis=(1,2)))
plt.show()
```