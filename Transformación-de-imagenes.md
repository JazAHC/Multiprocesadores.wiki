una imagen se puede traducir como una matriz de mxn, donde los datos representan los pixeles. A su vez cada pixel contiene la informacion de la intencidad de los colores RGB (_red, green_ and _blue_) es posible hacer la conversión de la imagen a color a una escala de grises mediante el uso de filtros. A continuación se muestran los resultados obtenidos.

## Original
La  siguiente imagen fue la que utilizó como  de prueba y su formato es `.bmp`.
![](https://raw.githubusercontent.com/JazAHC/Multiprocesadores/main/sample.bmp)

## Sin Malloc
Conversión de la imagen sin el uso Malloc ni paralelización
```C
while(!feof(image)){
   b = fgetc(image);
   g = fgetc(image);
   r = fgetc(image);

   unsigned char pixel = 0.21*r+0.72*g+0.07*b;
   fputc(pixel, outputImage);
   fputc(pixel, outputImage);
   fputc(pixel, outputImage);

   c++;
}
```
![](https://raw.githubusercontent.com/JazAHC/Multiprocesadores/main/GrayImage.bmp)
Time = 0.072155

## Malloc
El método "malloc" se utiliza para asignar dinámicamente un único bloque grande de memoria con el tamaño especificado. Devuelve un puntero de tipo void que se puede convertir en un puntero de cualquier forma. Inicializa cada bloque con el valor de basura predeterminado.

Malloc con paralelización
```C
unsigned char *in, *out;
    in = (unsigned char*)malloc(PIXELS*3*sizeof(unsigned char));
    out = (unsigned char*)malloc(PIXELS*3*sizeof(unsigned char));
    int j = 0;
```
```C
while(!feof(image)){
   *(in + j) = fgetc(image);
   j++;
}
...
#pragma omp parallel
{
  #pragma omp for ordered
    for(int i =0; i < PIXELS*3; i+=3){
       r = *(in + i);
       g = *(in + i + 1);
       b = *(in + i + 2);
       unsigned char pixel = 0.21*r+0.72*g+0.07*b;
       #pragma omp ordered
       {
         *(out + i) = pixel;
         *(out + i + 1) = pixel;
         *(out + i + 2) = pixel;
      }
    }
}
```
![](https://raw.githubusercontent.com/JazAHC/Multiprocesadores/main/malloc.bmp)
Time = 0.014320

## Paralelización
Solamente con Paralelización
```C
#pragma omp parallel
    {
      #pragma omp for schedule(guided)

        for (int i = 0; i < 927361; i++) {
           b = fgetc(image);
           g = fgetc(image);
           r = fgetc(image);

           unsigned char pixel = 0.21*r+0.72*g+0.07*b;
           fputc(pixel, outputImage);
           fputc(pixel, outputImage);
           fputc(pixel, outputImage);

         }
    }
```
![](https://raw.githubusercontent.com/JazAHC/Multiprocesadores/main/Parallel.bmp)
Time = 0.395589

