You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > ParticleMerger


### What does this plugin?

The particle merger implements a macro particle merging algorithm based on:
 >    Luu, P. T., Tueckmantel, T., & Pukhov, A. (2016).
 Voronoi particle merging algorithm for PIC codes.
 Computer Physics Communications, 202, 165-174.

### How to set it up?

The particle calorimeter plugin is configured by command line options. Additionally, in [particleMerging.param]() there is currently one compile-time parameter.

#### Command line options

| PIConGPU command line option | description |
| ---------------------------- | ----------- |
| `--<species>_merger.period` | The ouput periodicity of the plugin. A value of `100` would mean an output at simulation time step *0, 100, 200, ...*. |
| `--<species>_merger.minParticlesToMerge` | minimal number of macroparticles needed to merge the macroparticle collection into a single macroparticle.|
| `--<species>_merger.posSpreadThreshold` | Below this threshold of spread in position macroparticles can be merged [unit: cell edge length]. |
| `--<species>_merger.absMomSpreadThreshold` | Below this absolute threshold of spread in momentum macroparticles can be merged [unit: m_el * c]. Disabled for -1 (default). |
| `--<species>_merger.relMomSpreadThreshold` | Below this relative (to mean momentum) threshold of spread in momentum macroparticles can be merged [unit: none]. Disabled for -1 (default). |
| `--<species>_merger.minMeanEnergy` | minimal mean kinetic energy needed to merge the macroparticle collection into a single macroparticle [unit: keV]. |

Notes:
 - `absMomSpreadThreshold` and `relMomSpreadThreshold` are mutually exclusive
 - `absMomSpreadThreshold` is always given in [electron mass * speed of light]!

#### Compile-time options in particleMerging.param

| compile-time option | description |
| ------------------- | ----------- |
| `MAX_VORONOI_CELLS` | maximum number of active Voronoi cells per supercell. If the number of active Voronoi cells reaches this limit merging events are dropped. |