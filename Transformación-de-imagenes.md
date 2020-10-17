## Original
A continuación se presenta la imagen de prueba que se utilizó.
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

