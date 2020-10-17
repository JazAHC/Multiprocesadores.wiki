# Acceso a organización de la memoria
Es imporatnte recordar que los datos de cómputo son almacenados en la
memoria cache y de ahı́ se alamcenan en alguna memoria, si ası́ es
requerido. Por lo tanto, se debe hacer un uso eficiente del acceso a la
memoria.

## Loop Unrolling 
Loop Unrolling es una técnica que optimizar el tiempo de ejecución de un programa. Permite reducir el numero de iteraciones.

En el caso de arreglos bidimensionales de datos, tenemos que considerar elsiguiente ejemplo:

### Natural
```C
for (int j=0; j<n; j++)
for (int i=0; i<n; i++)
a[i][j]=b[i][j]+1;
```
### Unrolled

```C
for(int j = 0; j < n; j += 2)
for(int i = 0; i < n; i++)
a[i][j] = b[i][j] + 1;
for(int i = 0; i < n; i++)
a[i][j+1] = b[i][j+1] + 1;
```
### Unrolled and Jammed

```C
for(int j = 0; j < n; j += 2)
for(int i = 0; i < n; i++)
a[i][j] = b[i][j] + 1;
a[i][j+1] = b[i][j+1] + 1;
```
## Multiplicación de Matrices
### Unrolled
```C
double t1, t2, time;
int m=200, n=200, q=200;
double a[m*n], b[n*q], c[m*q];       
...
//multiplicación con método unrolled
for(int j = 0; j < q; j+=2){
	for(int i = 0; i < m; i++){
		c[(i*q)+j] = 0;
		for(int k = 0; k < n; k++){
		    c[(i*q)+j] += (a[(i*n)+k]*b[(k*q)+j]);
		}
	}
	for(int i = 0; i < m; i++){
		c[(i*q)+j+1] = 0;
		for(int k = 0; k < n; k++){
			c[(i*q)+j+1] += (a[(i*n)+k]*b[(k*q)+j+1]);
		}
	}
}
```
Total time = 0.060726
### Unrolled and Jammed
```C
double t1, t2, time;
int m=200, n=200, q=200;
double a[m*n], b[n*q], c[m*q];       
...
//multiplicación con método unrolled and jammed
	for(int j = 0; j < q; j+=2){
		for(int i = 0; i < m; i++){
			c[(i*q)+j] = 0;
			c[(i*q)+j+1] = 0;
			for(int k = 0; k < n; k++){
				c[(i*q)+j] += (a[(i*n)+k]*b[(k*q)+j]);
				c[(i*q)+j+1] += (a[(i*n)+k]*b[(k*q)+j+1]);
			}
		}
	}
```
Total time = 0.059476
