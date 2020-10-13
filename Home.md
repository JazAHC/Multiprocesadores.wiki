# OpenMp

OpenMP es una API que se emplea para la programacion paralela de tal modo que permite añadir concurrencia a los programas escritos en C, C++ y Fortran. Está disponible en muchas arquitecturas, incluidas las plataformas de Unix y de Microsoft Windows.

Está formado por un conjunto de directivas, funciones de librería y variables de entrorno, donde las directivas le permiten al programador comunicarse con el compilador y las funciones de librería son las que asignan o preguntan por los parámetros paralelos que se van a usar.

## Instalación
Uno de los objetivos es proporcionar un estándar entre una variedad de arquitecturas/plataformas de memoria compartida. Por esta razón, 
GCC proporciona soporte para OpenMP a partir de su versión 4.2.0. Entonces si el sistema tiene un compilador GCC con una versión superior a 4.2.0, debe tener las características de OpenMP ya configuradas con él.

## Uso
text 

### Librerias

Para el uso de OpenMP se debe agregar la siguiente librería:
`#include <omp.h>`

https://www.openmp.org
https://gcc.gnu.org/projects/gomp/
https://computing.llnl.gov/tutorials/openMP/#Introduction
