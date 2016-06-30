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

# PMacc Const Vector Usage

```C++
/* possible struct elements
*
* - PMACC_C_VECTOR_DIM(type,dim,name,...)
*   create static const member vector that needs no memory inside of the struct
*   @param type type of on element
*   @param dim number of vector components
*   @param name member variable name
*   @param ... enumeration of init values (number of components must be greater or equal than dim)
*   \example `PMACC_C_VECTOR_DIM(float_64, simDim, center_SI, 1.134e-5, 1.134e-5, 1.134e-5)`
*            is the compile time equivalent of
*            `static const Vector<float_64,simDim> center_SI = Vector<float_64,simDim>(1.134e-5, 1.134e-5, 1.134e-5);`
*
* - PMACC_VECTOR_DIM(type,dim,name,...)  //runtime
*   create changeable member vector
*   @param type type of on element
*   @param dim number of vector components
*   @param name member variable name
*   @param ... enumeration of init values (number of components must be equal to dim)
*   \example `PMACC_VECTOR_DIM(float_64, simDim, center_SI, 1.134e-5, 1.134e-5, 1.134e-5)`
*            is the equivalent of
*            `Vector<float_64,3> center_SI(1.134e-5, 1.134e-5, 1.134e-5);`
*
* - PMACC_C_VECTOR(type,name,...)
*   create static const member vector that needs no memory inside of the struct
*   @param type type of on element
*   @param name member variable name
*   @param ... enumeration of init values
*   \example `PMACC_C_VECTOR(float2_64, center_SI, 1.134e-5, 1.134e-5)`
*            is the compile time equivalent of
*            `static const float2_64 center_SI = float2_64(1.134e-5, 1.134e-5);`
*
* - PMACC_VECTOR(type,name,...)          //runtime
*   create changeable member vector
*   @param type type of on element
*   @param name member variable name
*   @param ... enumeration of init values
*   \example `PMACC_VECTOR(float2_64, center_SI, 1.134e-5, 1.134e-5)`
*            is the equivalent of
*            `float2_64 center_SI(1.134e-5, 1.134e-5);`
*
* - PMACC_C_VALUE(type,name,value)
*   create static const member
*   @param type type of the member
*   @param name member variable name
*   @param value init value
*   \example `PMACC_C_VALUE(float_64, power_SI, 2.0)`
*            is the compile time equivalent of
*            `static const float_64 power_SI = float_64(2.0);`
*
* PMACC_VALUE(type,name,value)         //runtime
*   create changeable member
*   @param type type of the member
*   @param name member variable name
*   @param value init value
*   \example `PMACC_VALUE(float_64, power_SI, 2.0)`
*            is the equivalent of
*            `float_64 power_SI(2.0);`
*
* PMACC_C_STRING(name,char_string)
*   create static const character string
*   @param name member variable name
*   @param char_string character string
*   \example `PMACC_C_STRING(filename, "fooFile.txt")`
*            is the compile time equivalent of
*            `static const char* filename = (char*)"fooFile.tyt";`
*
* PMACC_EXTENT(...)
*   create any code extension
*   @param ... any code
*   \example `PMACC_EXTENT(typedef float FooFloat;))`
*            is the equivalent of
*            `typedef float FooFloat;`
*/
```