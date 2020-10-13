# OpenMp

OpenMP es una API que se emplea para la programacion paralela de tal modo que permite añadir concurrencia a los programas escritos en C, C++ y Fortran. Está disponible en muchas arquitecturas, incluidas las plataformas de Unix y de Microsoft Windows.

Está formado por un conjunto de directivas, funciones de librería y variables de entrorno, donde las directivas le permiten al programador comunicarse con el compilador y las funciones de librería son las que asignan o preguntan por los parámetros paralelos que se van a usar.

## Instalación
Uno de los objetivos es proporcionar un estándar entre una variedad de arquitecturas/plataformas de memoria compartida. Por esta razón, 
GCC proporciona soporte para OpenMP a partir de su versión 4.2.0. Entonces si el sistema tiene un compilador GCC con una versión superior a 4.2.0, debe tener las características de OpenMP ya configuradas con él.

## Uso
text 

### Librerias

Para llamar funciones en OpenMP se debe incluir la siguiente librería:

`#include <omp.h>`
### Número de hilos
Invocando a una función de biblioteca.
```C

#define NUM_THREADS 5

int main(){
  omp_set_num_threads(NUM_THREADS );
  #pragma omp parallel
  {
     // región paralela
  }
  ...
}
```
Utilizando directiva OpenMP.
```C
#define NUM_THREADS 5

int main(){
  #pragma omp parallel num_threads(NUM_THREADS )
  {
   // Región paralela
  }
  ...
}
```

### Directivas

`#pragma omp nombre-directiva [cláusulas]`


`#pragma omp parallel`
Con _parallel_ nos indica que la parte de código que la comprende puede ser ejecutada por varios hilos. Se crea una tarea implícita para cada hilo perteneciente al equipo de hilos creado por el parallel.



`#pragma omp sections`
 Cada _sección_ se ejecuta por un thread

```C
#pragma omp sections
{
 #pragma omp section
  //bloque sección 1
 #pragma omp section
  //bloque sección 2
 ...
}
```
`#pragma omp single`
La clausula _single_ marca un bloque que solamente se ejecuta en un hilo.

```C
#pragma omp parallel
{
 #pragma omp single
 {
  //bloque single 
 }
}
```

`#pragma omp for`
_For_ define un equipo de hilos para manejar una o más fracciones de iteraciones de un ciclo delimitado por la directiva.


```C
#pragma omp parallel
{
 #pragma omp for
  for ( i=0; i<n; ++i){
   //loop
 }
}
```

### Funciones

Fijar el número de hilos.

`#pragma omp parallel num_threads()`

Obtener el número de hilos usados.

`int n = omp_get_num_threads();`

### Compilación
En gcc es: `-fopenmp`

<https://www.openmp.org>

<https://gcc.gnu.org/projects/gomp/>

<https://computing.llnl.gov/tutorials/openMP/>
