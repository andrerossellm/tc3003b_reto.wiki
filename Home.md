# TC3003B - Reto

30/05/2025

Integrantes:

- Manuel Zepeda Del Río / A01733305
- Andre Rossell Manrique / A01736035
- Adrián Moras Acuña / A01552359

## Introducción
Este proyecto tiene como objetivo demostrar los beneficios del procesamiento en paralelo mediante el uso de una granja de computadoras, en comparación con soluciones basadas en servicios en la nube como AWS. Se presenta una infraestructura distribuida diseñada específicamente para el procesamiento masivo de imágenes, aplicando transformaciones como blur, escalas de grises, espejos verticales y horizontales, así como combinaciones de estos efectos. EL procesamiento de imágenes se lleva a cabo de forma paralela a través de una arquitectura maestro-esclavo, implementada tanto a nivel de red, donde una computadora maestra distribuye las tareas entre los nodos esclavos, como a nivel interno dentro de cada nodo, donde se emplea una estructura de hilos que replica el mismo modelo jerárquico. Esta metodología permitió aprovechar al máximo los recursos disponibles, reduciendo significativamente los tiempos de ejecución y los costos operativos, y ofreciendo una solución más eficiente y sostenible a largo plazo frente a las opciones tradicionales en la nube.

## Descripción y alcance del proyecto
El proyecto tiene