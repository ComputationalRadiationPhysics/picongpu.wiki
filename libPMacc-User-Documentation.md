You are here: [[User Documentation|Home#user-documentation]] > libPMacc

Explain the Game Of Life example here.

Maybe add several stages of the GoL example, e.g. "simple stage" / "optimized/overlapped" stage with event system, ...

# @psychocoderHPC Makro Naming Conventions explained

- `identifier` what does the `_` mean and why can't I grep/goToDef for it

This syntax is used for instances of particle attributes. Instead of writing e.g. `momentum()` one would instantiate an attribute object as `momentum_`.   
The underlying code can be found in the directory:    
`picongpu/src/libPMacc/include/identifier`   
Default particle attributes are defined in:   
`picongpu/src/picongpu/include/simulation_defines/param/particleDefinition.param`

- kernel call makros
- EventSystem makros (to be replaced/refactored in #133)
- all other magic libPMacc makros