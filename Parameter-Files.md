You are here: [[Home|Home]] > [[PIConGPU User Documentation|PIConGPU User Documentation]] > Parameter Files

***

Parameter files, `*.param` placed in `include/simulation_defines/param/` are used to set all **compile-time options** for a PIConGPU simulation. This includes most fundamental options such as numerical solvers, floating precision, memory usage due to attributes and super-cell based algorithms, density profiles, initial conditions etc.

## Rationale

High-performance hardware comes with a lot of restrictions on how to use it, mainly memory, control flow and register limits. In order to create an efficient simulation, PIConGPU compiles to **exactly** the numerical solvers (kernels), physical attributes (fields, species) for the setup you need to run which will furthermore be specialized for a specific hardware.

This comes at a small cost: when one of those settings is changed, you need to recompile. Nevertheless, wasting about 5 minutes compiling on a single node is nothing compared to the time you save *at scale*!

All options that are less or non-critical for runtime performance, such as specific ranges observables in [[Plugins|PIConGPU-Plugins]] or how many nodes shall be used can be set in [[run time configuration files (*.cfg)|Configure-an-example]] and do not need a recompile when changed.

## Files and their Usage

If you use our `configure` script wrappers, you do not need to set *all* available parameter files since we will add the missing ones with *sane defaults*. Those defaults are:
- a standard, single-precision, well normalized PIC cycle suitable for relativistic plasmas
- no external forces (no laser, no initial density profile, no background fields, etc.)

| .param file | short description |
| ------------ | ----------------- |
| [[componentsConfig|Param: componentsConfig]] | ... |
| [[dimension|Param: dimension]] | ... |
| [[fieldBackground|Param: fieldBackground]] | ... |
| [[fieldSolver|Param: fieldSolver]] | ... |
| [[fileOutput|Param: fileOutput]] | ... |
| [[gasConfig|Param: gasConfig]] | ... |
| [[gridConfig|Param: gridConfig]] | ... |
| [[ionizationEnergies|Param: ionizationEnergies]] | ... |
| [[ionizerConfig|Param: ionizerConfig]] | ... |
| [[laserConfig|Param: laserConfig]] | ... |
| [[memory|Param: memory]] | ... |
| [[particleCalorimeter|Param: particleCalorimeter]] | ... |
| [[particleConfig|Param: particleConfig]] | ... |
| [[physicalConstants|Param: physicalConstants]] | ... |
| [[precision|Param: precision]] | ... |
| [[pusherConfig|Param: pusherConfig]] | ... |
| [[radiationConfig|Param: radiationConfig]] | ... |
| [[radiationObserver|Param: radiationObserver]] | ... |
| [[seed|Param: seed]] | ... |
| [[speciesAttributes|Param: speciesAttributes]] | ... |
| [[speciesConstants|Param: speciesConstants]] | ... |
| [[speciesDefinition|Param: speciesDefinition]] | ... |
| [[speciesInitialization|Param: speciesInitialization]] | ... |
| [[species|Param: species]] | ... |
| [[starter|Param: starter]] | ... |
| [[synchrotronPhotons|Param: synchrotronPhotons]] | ... |
| [[visColorScales|Param: visColorScales]] | ... |
| [[visualization|Param: visualization]] | ... |

## A little guide

When editing specific parameter files, you can follow along the arrows below which represent roughly the dependencies (or hierarchy) of the individual files.

[[images/paramFiles.png]]

*So easy, isn't it? ;)*