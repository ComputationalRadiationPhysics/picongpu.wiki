You are here: [[Home|Home]] > [[Developer Documentation|Developer-Documentation]] > Ionization in PIConGPU

***

### *ChangeLog* : 
Chronological list of Issues and Pull Requests connected to the topic:   

Issues     | Pull Requests
-----------|-------------
[#614 Individual attributes for different species](https://github.com/ComputationalRadiationPhysics/picongpu/issues/614) | [#595 Ionization in PIConGPU](https://github.com/ComputationalRadiationPhysics/picongpu/pull/595)
[#650 Enable const float_X as flag type](https://github.com/ComputationalRadiationPhysics/picongpu/issues/650) | [#687 Flag for proton and neutron number](https://github.com/ComputationalRadiationPhysics/picongpu/pull/687)
[#771 Pinning ionization energies to the particle species](https://github.com/ComputationalRadiationPhysics/picongpu/issues/771) | [#706 Remove attribute chargeState, add boundElectrons](https://github.com/ComputationalRadiationPhysics/picongpu/pull/706)
[#925 Add list of ionization models for combination](https://github.com/ComputationalRadiationPhysics/picongpu/issues/925) | [#768 Start simulation with neutral atoms](https://github.com/ComputationalRadiationPhysics/picongpu/pull/768)
[#963 Renaming Ionization Framework](https://github.com/ComputationalRadiationPhysics/picongpu/issues/963) | [#865 close #853 Relocate ionizationEnergies.param](https://github.com/ComputationalRadiationPhysics/picongpu/pull/865)
[#1019 Ionization: check & keep track of regions of applicability plugin](https://github.com/ComputationalRadiationPhysics/picongpu/issues/1019) | [#874 Refactor ionization: remove from `Particles` class member functions](https://github.com/ComputationalRadiationPhysics/picongpu/pull/874)
[#1444 Implementing Thomas-Fermi pressure ionization](https://github.com/ComputationalRadiationPhysics/picongpu/issues/1444) | [#922 Add ionization model ADK  feature](https://github.com/ComputationalRadiationPhysics/picongpu/pull/922)
[]() | [#1018 Particle Manipulators: Init Multi Ion Species  core feature wait-4-author/WIP](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1018)
[]() | [#1022 Ionization: update barrier suppression and energies](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1022)
[]() | [#1039 Actually set the total GPU offset](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1039)
[]() | [#1046 Calculate better seeds](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1046)
[]() | [#1423 Generalize BSI model and add two variants](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1423)
[]() | [#1490 Fix the invalid read access for fully ionized ions in the ADK implementation](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1490)
[]() | [#1541 Specialize ADK for linear or circular laser polarization](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1541)
[]() | [#1542 Make use of faster RNG implementation for ionization](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1542)
[]() | [#1543 Add Keldysh ionization model](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1543)
[]() | [#1754 Thomas-Fermi impact ionization model](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1754)
[]() | [#1804 Ionization Configs: Add He, C, O, Al, Cu](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1804)

So far, ionization is only used in the `LaserWakefield` example by configuring the respective test case or setting the parameters manually. To configure the test case no. 12 which contains ionization use the command:   
`$PICSRC/configure -t 12 ~/paramSets/your_parameter_set`   

It is though recommended to set up an own example and removing all unnecessary cmake flags since they are for development purposes only.

### Available ionization models

**BSI - Barrier Suppression Ionization**   
This model uses the electrical field strength in the individual cell as a threshold for ionization.  
**Keldysh**   
Tunneling ionization model derived by [Keldysh in 1965](http://www.jetp.ac.ru/cgi-bin/dn/e_020_05_1307.pdf).   
**ADK - Ammosov, Delone, Krainov**
Well-known tunneling ionization model. The implementation is based on [DOI:10.1103/PhysRevA.59.569](http://journals.aps.org/pra/abstract/10.1103/PhysRevA.59.569) by Bauer and Mulser.


The ionization implementation is currently undergoing extensive testing to achieve verification and validation of the models. More detailed documentation will follow.

### Particle Properties
`speciesDefinition.param`   
- `atomicNumbers` - containing proton and neutron numbers of atoms / ions / nuclei
 
`ionizationEnergies.param`
- contains constant vectors for ionization potentials

Better modeling of atomic physics on GPU, especially atomic shell structure with orbitals and quantum numbers will also follow soon.

-------------------------

### HowTo: Set up a parameter set with activated ionization
_See_ [[Configure ionization in an example|Configure-ionization-in-an-example]]