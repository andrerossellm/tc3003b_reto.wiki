# TC3003B - Reto

30/05/2025

Integrantes:

- Manuel Zepeda Del Río / A01733305
- Andre Rossell Manrique / A01736035
- Adrián Moras Acuña / A01552359

## Introducción
Este proyecto tiene como objetivo demostrar los beneficios del procesamiento en paralelo mediante el uso de una granja de computadoras, en comparación con soluciones basadas en servicios en la nube como AWS. Se presenta una infraestructura distribuida diseñada específicamente para el procesamiento masivo de imágenes, aplicando transformaciones como blur, escalas de grises, espejos verticales y horizontales, así como combinaciones de estos efectos. EL procesamiento de imágenes se lleva a cabo de forma paralela a través de una arquitectura maestro-esclavo, implementada tanto a nivel de red, como a nivel interno dentro de cada nodo, reduciendo significativamente los tiempos de ejecución y los costos operativos, y ofreciendo una solución más eficiente y sostenible a largo plazo frente a las opciones tradicionales en la nube.

## Descripción
La muestra con la que estaremos trabajando para establecer métricas de desempeño para contrastarlas con otros servicios es un banco de 600 imágenes de gran formato (.bmp), a cada una de las cuales se le aplicarán 6 funciones diferentes, obteniendo como resultado 6 imágenes a partir de una sola. Teniendo en cuenta lo anterior, consideraremos como principal punto de referencia el tiempo, así como los MPIS, que toma el procesamiento de dichas imágenes según la arquitectura propuesta, cosa que nos deja con una métrica bastante clara de si una solución paralizada en términos locales puede llegar a ser superior a una cuya principal fuente de soporte se encuentra en los servicios ofrecidos por una gran compañía, siendo el principal ejemplo AWS, la cual ofrece tanto espacio de almacenamiento, como capacidad de procesamiento, métricas que de igual forma se están comparando a continuación con la presente solución.

## Tecnologías empleadas

### Lenguaje de programación
Para el desarrollo e implementación se eligió el lenguaje de programación C, debido a su estrecha relación con el hardware y su alta eficiencia en la gestión de recursos del sistema. Esta elección no solo responde a razones de rendimiento, sino también a la compatibilidad directa que C ofrece con el hardware subyacente, lo que permite un mayor control sobre la memoria, el paralelismo y la ejecución de bajo nivel. Dado que el objetivo principal del proyecto era optimizar el procesamiento de imágenes y evaluar su desempeño frente a soluciones basadas en la nube, era fundamental contar con un lenguaje que permitiera aprovechar al máximo las capacidades del equipo físico.
Además, C es el entorno natural en el que opera OpenMP, la biblioteca principal utilizada en este proyecto para implementar procesamiento paralelo a nivel de software. Al estar directamente soportada por compiladores como GCC, OpenMP permite integrar directivas de paralelización de forma sencilla y eficiente, sin necesidad de recurrir a bibliotecas externas complejas ni lenguajes adicionales.

### Librería OpenMP
Una de las tecnologías clave utilizadas fue OpenMP (Open Multi-Processing), una API estandarizada ampliamente reconocida para la programación paralela en arquitecturas de memoria compartida. Esta herramienta permite dividir tareas computacionalmente intensivas en múltiples subprocesos (threads) que se ejecutan en paralelo dentro de un mismo sistema, aprovechando los núcleos disponibles del procesador. Cabe destacar que OpenMP no gestiona la paralelización a nivel físico entre nodos ni en red, sino que se limita exclusivamente a facilitar la ejecución concurrente en entornos de múltiples hilos sobre un único nodo o equipo.
En este proyecto, OpenMP se utilizó dentro del bloque principal del programa (main) para distribuir el trabajo entre múltiples hilos, donde cada hilo se encargó de aplicar una de las seis funciones de procesamiento a una imagen determinada. Esta estrategia permitió ejecutar simultáneamente varias transformaciones independientes —como conversión a escala de grises, inversión de colores, detección de bordes, entre otras— sobre la misma imagen, optimizando así el tiempo total de procesamiento. 

## Funciones
### Escala de grises
La función convierte una imagen a escala de grises recorriendo cada píxel y reemplazando sus colores por un tono gris que representa el promedio de sus componentes rojo, verde y azul. Primero abre el archivo donde se va a guardar la nueva imagen y copia la cabecera del BMP para mantener el formato. Luego hace una copia de los datos de la imagen para no modificar el original. Después, usando dos ciclos for, recorre cada fila y cada grupo de tres bytes (que representan los colores RGB de un píxel), saca el promedio de los tres colores y lo asigna a cada uno de ellos. Así, el color original se reemplaza por un gris que refleja la intensidad del color original. Al final, guarda los nuevos datos en el archivo y libera la memoria usada.

`    for (int i = 0; i < image->height; i++) {
        for (int j = 0; j < image->width * 3; j += 3) {
            int idx = i * image->row_padded + j;
            unsigned char blue = grayData[idx];
            unsigned char green = grayData[idx + 1];
            unsigned char red = grayData[idx + 2];
            unsigned char gray = (red + green + blue) / 3;
            grayData[idx] = grayData[idx + 1] = grayData[idx + 2] = gray;
        }
    }`

### Blur
### Espejo vertical
### Espejo horizontal
### Espejo vertical con escala de grises
### Espejo horizontal con escala de grises

## Arquitectura de la solución

### Paralelización
#### Físico
#### Interno

## Métricas de desempeño
## Análisis de resultados
## Conclusiones

