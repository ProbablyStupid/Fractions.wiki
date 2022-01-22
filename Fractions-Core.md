## Concept
The idea behind the Fractions Core Standard is to develop an abstraction layer so that different rendering APIs can easily be implemented and hot-swapped. This is achieved through the Fractions Core Standard which is really just a very robust and simplistic header file, with one or more back-end files to implement the rendering API. This also allows (in theory) for better performance as Fractions Core can be optimized through its simplicity, with the layers above it benefiting from it.

## Standard
### Macros and custom types
|  Macro/Type        | Definition                                                                                         |
|--------------------|----------------------------------------------------------------------------------------------------|
|t `dimension`       | A pair of unsigned integers, used for expressing width and height of an element                    |
|t `boolean`         | A type that can hold `true`, `false`, or `undefined` in order to support but not rely on features. |
|m `undef`           | `boolean::Undefined` i.e. neither true or false.                                                   |
|t `uuid`            | `uint64_t`, used for the "uuid"/"universal unique identifier" system                               |
|t `function_pointer`| A basic function pointer without any arguments                                                     |
|--------------------|----------------------------------------------------------------------------------------------------|
### Fractions Core 