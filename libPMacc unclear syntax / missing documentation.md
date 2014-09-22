# **This is a list of unclear or missing documentation in libPMacc.**
**PMACC_AUTO**
```c++
#define PMACC_AUTO(var,...) BOOST_AUTO(var,(__VA_ARGS__))
```

*What it does:*  
It emulates the `auto` specifier that deduces the type of a variable **by its initialization**.

*Why it looks like that:*  
The keyword `auto` is only available since C++11. BOOST_AUTO does exactly that and PMACC_AUTO is the PIConGPU-internal implementation.

*Syntax:*
- first argument: variable name that you want to use
- second argument: initialization

***
**Usage of `[...]` brackets**  
*What does that do exactly and when is it used?*