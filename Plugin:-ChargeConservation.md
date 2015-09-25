You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU-User-Documentation]] > [[PIConGPU Plugins|PIConGPU Plugins]] > ChargeConservation


### What does this plugin compute?

First the charge density of all species with respect to their shape function is computed. Then this charge density is compared to the charge density computed from the divergence of the electric field (*div E*). The maximum deviation value multiplied by the cell's volume is printed.

**WARNING**: This plugin assumes a Yee-like divergence E stencil!
Do not use it together with other field solvers like `directional splitting` (for the `Lehe` solver it is still correct).

### How to set it up?

PIConGPU command line argument (for `.cfg` files):
```
--chargeConservation.period <periodOfSteps>
```
### Output and analysis tools 

a new file named **chargeConservation.dat** is generated:
```
#timestep max-charge-deviation[unitless charge]
0 7.59718e-06
100 9.29121e-05
200 0.000109571
300 0.000145964
400 0.000158826
```
The number in brackets is normalized to `UNIT_CHARGE` which is the typical charge of *one* macro-particle.

--------------------------
>All wiki entries describe the `dev` branch. Features may be different in the current `master` branch. 

