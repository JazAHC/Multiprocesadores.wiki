# **OpenMp**
OpenMP es una API que se emplea para la programacion paralela de tal modo que permite añadir concurrencia a los programas escritos en C, C++ y Fortran. Está disponible en muchas arquitecturas, incluidas las plataformas de Unix y de Microsoft Windows.

# Instalación
Uno de los objetivos es proporcionar un estándar entre una variedad de arquitecturas/plataformas de memoria compartida. Por esta razón, 
GCC proporciona soporte para OpenMP a partir de su versión 4.2.0. Entonces si el sistema tiene un compilador GCC con una versión superior a 4.2.0, debe tener las características de OpenMP ya configuradas con él.

# Uso
OpenMP está formado por un conjunto de directivas, funciones de librería y variables de entrorno. A continuación se muestra el uso básico de está API.

## Librerias
Para llamar funciones en OpenMP se debe incluir la siguiente librería:
 
`#include <omp.h>`

## Número de hilos
Es necesario establecer número de threads a utilizar en las  paralelizacion(es) del programa. Se puede invocar el numero de threads utilizando una función de biblioteca.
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
O también se puede hacer mediante una directiva OpenMP.
```C
#define NUM_THREADS 5

int main(){
  #pragma omp parallel num_threads(NUM_THREADS )
  {
   // región paralela
  }
  ...
}
```

## Directivas
La sintaxis básica en una directiva de OpenMP para C/C++ es:
`#pragma omp nombre-directiva [cláusulas]`

A continuación se presentan algunas de las directivas básicas.

`#pragma omp parallel`
Con _parallel_ nos indica que la parte de código que la comprende puede ser ejecutada por varios hilos. Se crea una tarea implícita para cada hilo perteneciente al equipo de hilos creado por el parallel.

```C
#pragma omp parallel
{
  //bloque 
}
```

`#pragma omp sections`
 Cada _sección_ se ejecuta por un unico thread.

```C
#pragma omp parallel
{
 #pragma omp sections
 {
  #pragma omp section
   //bloque sección 1
  #pragma omp section
   //bloque sección 2
  ...
 }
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

## Cláusulas
Cada directiva puede seguir una o más cláusulas para especificar aún más la visibilidad, planificación o dependencias de los datos.

### Cláusulas de visibilidad de datos
_shared_

_private_
### Cláusulas de planificación 
_ordered_

_schedule_
`#pragma omp for schedule(guided)`

## Funciones
La API de OpenMP dispone de una serie de funciones para obtener información y configurar el entorno paralelo, a continuación se presentan algunas:

`omp_set_num_threads()` Fijar el número de hilos.

`omp_get_num_threads();`Obtiene el número de hilos usados.
 
`omp_get_max_threads()` Obtiene la máxima cantidad posible de threads.

`omp_get_wtime()`Obtener el tiempo del cronómetro.
```C
double  total, t1, t2;

int main(){
   t1 = omp_get_wtime();
     //bloque de codigo
   t2 = omp_get_wtime();
   total = t2 - t1;
}
```
## Compilación
En gcc es: `-fopenmp`

## Referencias
<https://www.openmp.org>

<https://gcc.gnu.org/projects/gomp/>

<https://computing.llnl.gov/tutorials/openMP/>
