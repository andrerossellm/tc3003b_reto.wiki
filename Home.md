# TC3003B - Reto

30/05/2025

Integrantes:

- Manuel Zepeda Del Río / A01733305
- Andre Rossell Manrique / A01736035
- Adrián Moras Acuña / A01552359

## Introducción
Este proyecto tiene como objetivo demostrar los beneficios del procesamiento en paralelo mediante el uso de una granja de computadoras, en comparación con soluciones basadas en servicios en la nube como AWS. Se presenta una infraestructura distribuida diseñada específicamente para el procesamiento masivo de imágenes, aplicando transformaciones como blur, escalas de grises, espejos verticales y horizontales, así como combinaciones de estos efectos. EL procesamiento de imágenes se lleva a cabo de forma paralela a través de una arquitectura maestro-esclavo, implementada tanto a nivel de red, como a nivel interno dentro de cada nodo, reduciendo significativamente los tiempos de ejecución y los costos operativos, y ofreciendo una solución más eficiente y sostenible a largo plazo frente a las opciones tradicionales en la nube.

## Descripción
La muestra con la que estaremos trabajando para establecer métricas de desempeño para contrastarlas con otros servicios es un banco de 600 imágenes de gran formato (.bmp), a cada una de las cuales se le aplicarán 6 funciones diferentes, obteniendo como resultado 6 imágenes a partir de una sola. Teniendo en cuenta lo anterior, consideraremos como principal punto de referencia el tiempo de procesamiento de dichas imágenes según la arquitectura propuesta, cosa que nos tiene que dejar una referencia bastante clara de si una solución paralizada en términos locales puede llegar a ser superior a una cuya principal fuente de soporte se encuentra en los servicios ofrecidos por una gran compañía, siendo el principal ejemplo AWS, la cual ofrece tanto espacio de almacenamiento, como capacidad de procesamiento, métricas que de igual forma se están comparando a continuación con la presente solución.

## Tecnologías empleadas
### Librería OpenMPI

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

