You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > ChargeConservation


### What does this plugin compute?

First the charge density of all species with respect to their shape function is computed. Then this charge density is compared to the charge density computed from the divergence of the electric field (*div E*). The maximum deviation value is printed.

**WARNING**: This plugin assumes a Yee-cell!
Do not use it together with other field solvers like `directional splitting` or `Lehe`

### How to set it up?

picongpu parameter:
```
--ChargeConservation_frequency <frequency>
```
### Output and analysis tools 

a new file named **chargeConservation.dat** is generated:
```
step: 0, max charge deviation: {0.038736} * 1.11432e-15 Coulomb 
step: 50, max charge deviation: {0.038736} * 1.11432e-15 Coulomb
step: 100, max charge deviation: {0.038736} * 1.11432e-15 Coulomb
step: 150, max charge deviation: {0.038736} * 1.11432e-15 Coulomb
step: 200, max charge deviation: {0.038736} * 1.11432e-15 Coulomb
```
It prints the maximum deviation between charge density based on *div E* and macro-particle charge density in SI-units. The number in brackets is normalized to `UNIT_CHARGE` respectively to the typical charge of *one* macro-particle.

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 

