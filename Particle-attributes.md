You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU User Documentation]] > Particle attributes

***

### Available Particle Attributes
The attributes of all particles can be found in `$PICSRC/src/picongpu/include/simulation_defines/param/particleDefinition.param`.

| Attribute name | Description |
| ------------ | ----------------- |
| position_pic | |
| momentum | |
| momentumPrev | (only with the Radiation plugin) |
| weighting | |
| radiationFlag | (only with the Radiation plugin) |
| globalCellIdx_pic | |

Continue with "[[Plugins|Plugins]]".

***
From [#142](https://github.com/ComputationalRadiationPhysics/picongpu/issues/142)
> What particle attributes are there and how can they be accessed?
> - a picturesque "tree" of all the available namespaces,a short explanation of their substructure and where to find what