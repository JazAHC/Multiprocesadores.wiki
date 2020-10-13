## Algoritmo
texto
## Codigo

En el caso de arreglos bidimensionales de datos, tenemos que considerar el siguiente ejemplo:

```
for (int j=0; j<n; j++)
for (int i=0; i<n; i++)
a[i][j]=b[i][j]+1;
```
_Unrolled_

```
for(int j = 0; j < n; j += 2)
for(int i = 0; i < n; i++)
a[i][j] = b[i][j] + 1;
for(int i = 0; i < n; i++)
a[i][j+1] = b[i][j+1] + 1;
```
_Unrolled and Jammed_

```
for(int j = 0; j < n; j += 2)
for(int i = 0; i < n; i++)
a[i][j] = b[i][j] + 1;
a[i][j+1] = b[i][j+1] + 1;
```