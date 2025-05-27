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
Para el desarrollo e implementación de este proyecto se eligió el lenguaje de programación C, debido a su estrecha relación con el hardware y su alta eficiencia en la gestión de recursos del sistema. Esta elección no solo responde a razones de rendimiento, sino también a la compatibilidad directa que C ofrece con el hardware subyacente, lo que permite un mayor control sobre la memoria, el paralelismo y la ejecución de bajo nivel. Dado que el objetivo principal del proyecto era optimizar el procesamiento de imágenes y evaluar su desempeño frente a soluciones basadas en la nube, era fundamental contar con un lenguaje que permitiera aprovechar al máximo las capacidades del equipo físico.
Además, C es el entorno natural en el que opera OpenMP, la biblioteca principal utilizada en este proyecto para implementar procesamiento paralelo. Al estar directamente soportada por compiladores de C, como GCC, OpenMP permite integrar directivas de paralelización de forma sencilla y eficiente, sin necesidad de recurrir a bibliotecas externas complejas o lenguajes adicionales.
### Librería OpenMP
Una de las tecnologías clave utilizadas fue OpenMP (Open Multi-Processing), una API estandarizada ampliamente reconocida para la programación paralela en arquitecturas de memoria compartida. Esta herramienta permite dividir una tarea compleja en múltiples subprocesos (threads) que se ejecutan simultáneamente en los diferentes núcleos del procesador, lo que resulta en una mejora significativa del rendimiento en aplicaciones con alta carga computacional, como el procesamiento de imágenes.
En el contexto de este proyecto, OpenMP se empleó para paralelizar aquellas operaciones que representan un mayor consumo de tiempo de CPU, especialmente aquellas contenidas en bucles que recorren matrices o realizan transformaciones sobre imágenes. Para ello, se utilizó la directiva #pragma omp parallel for, la cual distribuye automáticamente las iteraciones de los bucles for entre los distintos hilos disponibles, reduciendo el tiempo de ejecución global.
El sistema fue configurado para trabajar con 10 threads, en correspondencia con los 10 núcleos físicos del equipo empleado. Esta configuración permitió maximizar el aprovechamiento del hardware disponible, incrementando notablemente la velocidad de procesamiento en comparación con una ejecución secuencial. Adicionalmente, se llevaron a cabo mediciones de rendimiento para evaluar los beneficios obtenidos mediante esta paralelización y se contrastaron los resultados con tiempos de procesamiento ofrecidos por servicios de computación en la nube, permitiendo así una valoración comparativa de ambas estrategias.
## Funciones
### Escala de grises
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

