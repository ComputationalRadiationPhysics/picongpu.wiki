You are here: [[Home|Home]] > [[Developer Documentation|Developer-Documentation]] > Ionization in PIConGPU

***

### *ChangeLog* : 
Chronological list of Issues and Pull Requests connected to the topic:   

Issues     | Pull Requests
-----------|-------------
[#614 Individual attributes for different species](https://github.com/ComputationalRadiationPhysics/picongpu/issues/614) | [#595 Ionization in PIConGPU](https://github.com/ComputationalRadiationPhysics/picongpu/pull/595)
[#650 Enable const float_X as flag type](https://github.com/ComputationalRadiationPhysics/picongpu/issues/650) | [#687 Flag for proton and neutron number](https://github.com/ComputationalRadiationPhysics/picongpu/pull/687)
[#771 Pinning ionization energies to the particle species](https://github.com/ComputationalRadiationPhysics/picongpu/issues/771) | [#706 Remove attribute chargeState, add boundElectrons](https://github.com/ComputationalRadiationPhysics/picongpu/pull/706)
 | [#768 Start simulation with neutral atoms](https://github.com/ComputationalRadiationPhysics/picongpu/pull/768)

So far, ionization is only available in the `LaserWakefield` example by configuring the respective test case or setting the parameters manually. To configure the test case no. 12 which contains ionization use the command:   
`$PICSRC/configure -t 12 ~/paramSets/your_parameter_set`

### Available ionization models

**BSI - Barrier Suppression Ionization**   
This model uses the electrical field strength in the individual cell as a threshold for ionization. 

### Particle Properties
(please find these in `speciesDefinition.param`)
- `atomicNumbers` - containing proton and neutron numbers of atoms / ions / nuclei