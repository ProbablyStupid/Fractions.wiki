## Concept
The idea behind the Fractions Core Standard is to develop an abstraction layer so that different rendering APIs can easily be implemented and hot-swapped. This is achieved through the Fractions Core Standard which is really just a very robust and simplistic header file, with one or more back-end files to implement the rendering API. This also allows (in theory) for better performance as Fractions Core can be optimized through its simplicity, with the layers above it benefiting from it.

## Standard
### Dependencies
#### Internal
The fractions core itself only depends on the **fractions standard implementation**.
#### External
The fractions core may have multiple versions in the future using different APIs, and that's what it's built for.
In its current form, the fractions core depends on:
- GLFW
- GLEW
### Fractions Core
