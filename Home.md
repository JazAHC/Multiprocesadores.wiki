# OpenMp

OpenMP es un Api para programación multiproceso o multihilo de memoria compartida, que se fundamenta en el modelo fork/join.
Está formado por un conjunto de directivas, funciones de librería y variables de entrorno, donde las directivas le permiten al programador comunicarse con el compilador y las funciones de librería son las que asignan o preguntan por los parámetros paralelos que se van a usar.
OpenMP es uno de los programas para programación paralela más usados hoy en día que trabaja en C/C++ y Fortran.

## Instalación
GCC proporciona soporte para OpenMP a partir de su versión 4.2.0. Entonces, si el sistema tiene un compilador GCC con una versión superior a 4.2.0, entonces debe tener las características de OpenMP configuradas con él.

## Uso
### Librerias
`#include <omp.h>`