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
[]() | [#922 Add ionization model ADK  feature](https://github.com/ComputationalRadiationPhysics/picongpu/pull/922)
[]() | [#1018 Particle Manipulators: Init Multi Ion Species  core feature wait-4-author/WIP](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1018)
[]() | [#1022 Ionization: update barrier suppression and energies](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1022)
[]() | [#1039 Actually set the total GPU offset](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1039)
[]() | [#1046 Calculate better seeds](https://github.com/ComputationalRadiationPhysics/picongpu/pull/1046)

So far, ionization is only used in the `LaserWakefield` example by configuring the respective test case or setting the parameters manually. To configure the test case no. 12 which contains ionization use the command:   
`$PICSRC/configure -t 12 ~/paramSets/your_parameter_set`   

It is though recommended to set up an own example and removing all unnecessary cmake flags since they are for development purposes only.

### Available ionization models

**BSI - Barrier Suppression Ionization**   
This model uses the electrical field strength in the individual cell as a threshold for ionization.  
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
(_See_ [Configure an example](https://github.com/ComputationalRadiationPhysics/picongpu/wiki/Configure-an-example) _for basic steps on setting up your simulation scenario_)

##### 1. Go to `speciesDefinition.param` and define the kinds of atomics species for your simulation
```C++
struct Nitrogen
{
    BOOST_STATIC_CONSTEXPR float_X numberOfProtons  = 7.0;
    BOOST_STATIC_CONSTEXPR float_X numberOfNeutrons = 7.0;
};

/* mass and charge ratios with respect to electrons */
value_identifier(float_X, MassRatioNitrogen, 25514.325);
value_identifier(float_X, ChargeRatioNitrogen, -7.0);
```
##### 2. Assemble the physics aspects of your species 
e.g. for your nitrogen atoms
```C++
typedef bmpl::vector<
    particlePusher<UsedParticlePusher>,
    shape<UsedParticleShape>,
    interpolation<UsedField2Particle>,
    current<UsedParticleCurrentSolver>,
    massRatio<MassRatioNitrogen>,                           /* <-- from step 1 */
    chargeRatio<ChargeRatioNitrogen>,                       /* <-- from step 1 */
    #if(PARAM_IONIZATION == 1)                              
    ionizer<particles::ionization::ADK<N_Electrons> >,      /* <-- choose ionization model and electron species */
    ionizationEnergies<AU::IONIZATION_ENERGY_NITROGEN_t>,   /* <-- we'll cover that in step 3 */
    #endif
    atomicNumbers<Nitrogen>                                 /* <-- from step 1 */
> ParticleFlagsNitrogen;

/* define PIC species: nitrogen */
typedef Particles<
    ParticleDescription<
        bmpl::string<'n'>,
        SuperCellSize,
        AttributeSeqIons,
        ParticleFlagsNitrogen
    >
> N_Ions;

```
**Remember** that you can define multiple electron species and associate them with your different ion species to track the ionisation processes separately!

##### 3. Go to `species.param` and activate ionization as well as electrons and ions
```C++
/*enable (1) or disable (0) electrons*/
#define ENABLE_ELECTRONS 1                 /* Here,... */
/*enable (1) or disable (0) ions*/
#ifndef PARAM_IONS
#define PARAM_IONS 1                       /* ... here,... */
#endif

#define ENABLE_IONS PARAM_IONS

/*enable (1) or disable (0) ionization*/
#ifndef PARAM_IONIZATION
#define PARAM_IONIZATION 1                 /* ... and here! */
#endif

```

##### 4. Go to `ionizationEnergies.param` and define all the necessary ionization potentials
```C++
/* ionization energy for nitrogen atomic units */
    PMACC_CONST_VECTOR(float_X,7,IONIZATION_ENERGY_NITROGEN, /* data type, atomic number, name of the vector */
        14.53413 * UNITCONV_eV_to_AU,   
        29.60125 * UNITCONV_eV_to_AU,
        47.4453 * UNITCONV_eV_to_AU,
        77.4735 * UNITCONV_eV_to_AU,
        97.89013 * UNITCONV_eV_to_AU,
        552.06731 * UNITCONV_eV_to_AU,
        667.04609 * UNITCONV_eV_to_AU   /* don't forget to convert each entry to atomic units */
    );
```
You can refer to http://physics.nist.gov/PhysRefData/ASD/ionEnergy.html for the energy values.

##### 5. Make sure all your species are in the initialization pipeline!
```C++
typedef mpl::vector<
    CreateGas<gasProfiles::Gaussian, startPosition::Random, N_Ions>,  /* create atom distribution */
    Manipulate<manipulators::SetBoundElectrons, N_Ions>               /* make your atoms initially neutral */
> InitPipeline;
```

#### You're good to go!