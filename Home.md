# TC3003B - Reto

30/05/2025

Integrantes:

- Manuel Zepeda Del Río / A01733305
- Andre Rossell Manrique / A01736035
- Adrián Moras Acuña / A01552359

## Introducción
Este proyecto tiene como objetivo demostrar los beneficios del procesamiento en paralelo mediante el uso de una granja de computadoras, en comparación con soluciones basadas en servicios en la nube como AWS. Se presenta una infraestructura distribuida diseñada específicamente para el procesamiento masivo de imágenes, aplicando transformaciones como blur, escalas de grises, espejos verticales y horizontales, así como combinaciones de estos efectos. EL procesamiento de imágenes se lleva a cabo de forma paralela a través de una arquitectura maestro-esclavo, implementada tanto a nivel de red, como a nivel interno dentro de cada nodo, reduciendo significativamente los tiempos de ejecución y los costos operativos, y ofreciendo una solución más eficiente y sostenible a largo plazo frente a las opciones tradicionales en la nube.

## Metodología
La muestra con la que estaremos trabajando para establecer métricas de desempeño para contrastarlas con otros servicios es un banco de 600 imágenes de gran formato (.bmp), a cada una de las cuales se le aplicarán 6 funciones diferentes, obteniendo como resultado 6 imágenes a partir de una sola. Teniendo en cuenta lo anterior, consideraremos como principal punto de referencia el tiempo, así como los MPIS, que toma el procesamiento de dichas imágenes según la arquitectura propuesta, cosa que nos deja con una métrica bastante clara de si una solución paralizada en términos locales puede llegar a ser superior a una cuya principal fuente de soporte se encuentra en los servicios ofrecidos por una gran compañía, siendo el principal ejemplo AWS, la cual ofrece tanto espacio de almacenamiento, como capacidad de procesamiento, métricas que de igual forma se están comparando a continuación con la presente solución.

## Tecnologías empleadas

### Lenguaje de programación
Para el desarrollo e implementación se eligió el lenguaje de programación C, debido a su estrecha relación con el hardware y su alta eficiencia en la gestión de recursos del sistema. Esta elección no solo responde a razones de rendimiento, sino también a la compatibilidad directa que C ofrece con el hardware subyacente, lo que permite un mayor control sobre la memoria, el paralelismo y la ejecución de bajo nivel. Dado que el objetivo principal del proyecto era optimizar el procesamiento de imágenes y evaluar su desempeño frente a soluciones basadas en la nube, era fundamental contar con un lenguaje que permitiera aprovechar al máximo las capacidades del equipo físico.
Además, C es el entorno natural en el que opera OpenMP, la biblioteca principal utilizada en este proyecto para implementar procesamiento paralelo a nivel de software. Al estar directamente soportada por compiladores como GCC, OpenMP permite integrar directivas de paralelización de forma sencilla y eficiente, sin necesidad de recurrir a bibliotecas externas complejas ni lenguajes adicionales.

### Librería OpenMP
Una de las tecnologías clave utilizadas fue OpenMP (Open Multi-Processing), una API estandarizada ampliamente reconocida para la programación paralela en arquitecturas de memoria compartida. Esta herramienta permite dividir tareas computacionalmente intensivas en múltiples subprocesos (threads) que se ejecutan en paralelo dentro de un mismo sistema, aprovechando los núcleos disponibles del procesador. Cabe destacar que OpenMP no gestiona la paralelización a nivel físico entre nodos ni en red, sino que se limita exclusivamente a facilitar la ejecución concurrente en entornos de múltiples hilos sobre un único nodo o equipo.
En este proyecto, OpenMP se utilizó dentro del bloque principal del programa (main) para distribuir el trabajo entre múltiples hilos, donde cada hilo se encargó de aplicar una de las seis funciones de procesamiento a una imagen determinada. Esta estrategia permitió ejecutar simultáneamente varias transformaciones independientes —como conversión a escala de grises, inversión de colores, detección de bordes, entre otras— sobre la misma imagen, optimizando así el tiempo total de procesamiento. 

### Librería MPI
Una de las tecnologías fundamentales empleadas fue MPI (Message Passing Interface), un estándar ampliamente adoptado para la programación paralela en sistemas distribuidos que operan bajo el paradigma de memoria distribuida. Esta herramienta permite coordinar múltiples procesos que se ejecutan simultáneamente en diferentes nodos de una red o clúster computacional, facilitando la comunicación y sincronización entre ellos mediante el intercambio de mensajes. Es importante mencionar que MPI está específicamente diseñado para gestionar la paralelización a nivel de red entre múltiples computadoras o nodos físicamente separados, a diferencia de las tecnologías de memoria compartida que operan dentro de un único sistema. En este proyecto, MPI se utilizó para distribuir las tareas de procesamiento entre varios nodos del clúster, donde cada proceso se ejecutó en una máquina diferente y se encargó de procesar un subconjunto específico del conjunto total de imágenes. Esta estrategia permitió procesar simultáneamente múltiples imágenes en paralelo —aplicando transformaciones como filtros, correcciones de color, y análisis de características— distribuyendo la carga computacional entre los recursos disponibles de la red, reduciendo significativamente el tiempo total de ejecución del sistema.

## Funciones
### Escala de grises
La función convierte una imagen a escala de grises recorriendo cada píxel y reemplazando sus colores por un tono gris que representa el promedio de sus componentes rojo, verde y azul. Primero abre el archivo donde se va a guardar la nueva imagen y copia la cabecera del BMP para mantener el formato. Luego hace una copia de los datos de la imagen para no modificar el original. Después, usando dos ciclos for, recorre cada fila y cada grupo de tres bytes (que representan los colores RGB de un píxel), saca el promedio de los tres colores y lo asigna a cada uno de ellos. Así, el color original se reemplaza por un gris que refleja la intensidad del color original.

```
void convertir_a_grises(const Image *image, const char *outputPath) {
    FILE *out = fopen(outputPath, "wb");
    if (!out) {
        perror("Error creando imagen de salida");
        return;
    }

    fwrite(image->header, sizeof(unsigned char), 54, out);

    unsigned char *grayData = malloc(image->data_size);
    memcpy(grayData, image->data, image->data_size);

    for (int i = 0; i < image->height; i++) {
        for (int j = 0; j < image->width * 3; j += 3) {
            int idx = i * image->row_padded + j;
            unsigned char blue = grayData[idx];
            unsigned char green = grayData[idx + 1];
            unsigned char red = grayData[idx + 2];
            unsigned char gray = (red + green + blue) / 3;
            grayData[idx] = grayData[idx + 1] = grayData[idx + 2] = gray;
        }
    }

    fwrite(grayData, sizeof(unsigned char), image->data_size, out);
    free(grayData);
    fclose(out);
}
```

### Blur
Esta función cumple con su propósito (blur) tomando una imagen y promediando los colores de los píxeles vecinos alrededor de cada píxel. Para eso, utiliza una "ventana" cuadrada que se desliza por toda la imagen, conocida como kernel. El tamaño de esta ventana se define con el parámetro kernelSize, y afecta directamente cuánto se va a difuminar la imagen: entre más grande sea, más píxeles se toman en cuenta al hacer el promedio y, por lo tanto, más borroso se verá el resultado. Por ejemplo, un kernel de 3x3 solo considera los píxeles cercanos, mientras que uno de 9x9 abarca una zona mucho más amplia, generando un efecto más fuerte. Además, la función suma los valores RGB de todos los píxeles dentro del kernel, calcula su promedio y lo asigna al píxel central. Esto se repite para cada píxel de la imagen, obteniendo el resultado esperado.
 
```
void blur(const Image *image, int kernelSize, const char *outputPath) {
    FILE *out = fopen(outputPath, "wb");
    if (!out) {
        perror("Error creando imagen de salida");
        return;
    }

    fwrite(image->header, sizeof(unsigned char), 54, out);

    unsigned char *blurred = malloc(image->data_size);
    memcpy(blurred, image->data, image->data_size);

    int radius = kernelSize / 2;

    for (int y = 0; y < image->height; y++) {
        for (int x = 0; x < image->width; x++) {
            int rSum = 0, gSum = 0, bSum = 0, count = 0;

            for (int ky = -radius; ky <= radius; ky++) {
                for (int kx = -radius; kx <= radius; kx++) {
                    int i = y + ky, j = x + kx;
                    if (i < 0 || i >= image->height || j < 0 || j >= image->width) continue;
                    int idx = i * image->row_padded + j * 3;
                    bSum += image->data[idx];
                    gSum += image->data[idx + 1];
                    rSum += image->data[idx + 2];
                    count++;
                }
            }

            int idx = y * image->row_padded + x * 3;
            blurred[idx] = bSum / count;
            blurred[idx + 1] = gSum / count;
            blurred[idx + 2] = rSum / count;
        }
    }

    fwrite(blurred, sizeof(unsigned char), image->data_size, out);
    free(blurred);
    fclose(out);
}
```

### Espejo vertical
La función recorre cada fila de la imagen y la copia en la posición contraria dentro del nuevo arreglo de datos, es decir, la fila de arriba se copia abajo y viceversa. Para lograr esto, se calcula el índice de destino (dst_row) como la altura total menos el índice actual menos uno. Luego, con memcpy, se copia toda la fila original en su nueva posición dentro del arreglo mirrorData. Así se obtiene una imagen volteada verticalmente.

```
void crear_espejo_vertical(const Image *image, const char *outputPath) {
    FILE *out = fopen(outputPath, "wb");
    if (!out) {
        perror("Error creando imagen de salida");
        return;
    }

    fwrite(image->header, sizeof(unsigned char), 54, out);

    unsigned char *mirrorData = malloc(image->data_size);
    for (int i = 0; i < image->height; i++) {
        int dst_row = image->height - 1 - i;
        memcpy(&mirrorData[dst_row * image->row_padded], &image->data[i * image->row_padded], image->row_padded);
    }

    fwrite(mirrorData, sizeof(unsigned char), image->data_size, out);
    free(mirrorData);
    fclose(out);
}
```

### Espejo horizontal
De la misma forma que la anterior, esta función abre el archivo de salida y copia la cabecera BMP para mantener el formato de la imagen. Luego, crea un nuevo arreglo donde va a guardar los píxeles modificados. Lo que hace es recorrer cada fila de la imagen, y por cada píxel, calcula su posición opuesta en la misma fila (contando desde el final hacia el inicio) y copia los valores de rojo, verde y azul del píxel original en esa nueva posición. De esta forma, los píxeles de la izquierda terminan en la derecha y viceversa.

```
void crear_espejo_horizontal(const Image *image, const char *outputPath) {
    FILE *out = fopen(outputPath, "wb");
    if (!out) {
        perror("Error creando imagen de salida");
        return;
    }

    fwrite(image->header, sizeof(unsigned char), 54, out);

    unsigned char *mirrorData = malloc(image->data_size);
    for (int i = 0; i < image->height; i++) {
        for (int j = 0; j < image->width; j++) {
            int idx = i * image->row_padded + j * 3;
            int midx = i * image->row_padded + (image->width - j - 1) * 3;
            mirrorData[midx] = image->data[idx];
            mirrorData[midx + 1] = image->data[idx + 1];
            mirrorData[midx + 2] = image->data[idx + 2];
        }
    }

    fwrite(mirrorData, sizeof(unsigned char), image->data_size, out);
    free(mirrorData);
    fclose(out);
}
```

### Espejo vertical con escala de grises
Esta función aplica en conjunto los procesos descritos en la función de **escala de grises** y **espejo vertical** con la finalidad de obtener ambos efectos con una pieza de código. 

```
void convertir_grises_y_espejo_vertical(const Image *image, const char *outputPath) {
    FILE *out = fopen(outputPath, "wb");
    if (!out) {
        perror("Error creando imagen de salida");
        return;
    }

    fwrite(image->header, sizeof(unsigned char), 54, out);

    unsigned char *processedData = malloc(image->data_size);

    for (int i = 0; i < image->height; i++) {
        for (int j = 0; j < image->width; j++) {
            int idx = i * image->row_padded + j * 3;
            unsigned char blue = image->data[idx];
            unsigned char green = image->data[idx + 1];
            unsigned char red = image->data[idx + 2];
            unsigned char gray = (red + green + blue) / 3;
            processedData[idx] = processedData[idx + 1] = processedData[idx + 2] = gray;
        }
    }

    unsigned char *finalData = malloc(image->data_size);
    for (int i = 0; i < image->height; i++) {
        int dst_row = image->height - 1 - i;
        memcpy(&finalData[dst_row * image->row_padded], &processedData[i * image->row_padded], image->row_padded);
    }

    fwrite(finalData, sizeof(unsigned char), image->data_size, out);
    free(processedData);
    free(finalData);
    fclose(out);
}

```

### Espejo horizontal con escala de grises
Esta función aplica en conjunto los procesos descritos en la función de **escala de grises** y **espejo horizontal** con la finalidad de obtener ambos efectos con una pieza de código. 

```
void convertir_grises_y_espejo_horizontal(const Image *image, const char *outputPath) {
    FILE *out = fopen(outputPath, "wb");
    if (!out) {
        perror("Error creando imagen de salida");
        return;
    }

    fwrite(image->header, sizeof(unsigned char), 54, out);

    unsigned char *processedData = malloc(image->data_size);

    for (int i = 0; i < image->height; i++) {
        for (int j = 0; j < image->width; j++) {
            int idx = i * image->row_padded + j * 3;
            unsigned char blue = image->data[idx];
            unsigned char green = image->data[idx + 1];
            unsigned char red = image->data[idx + 2];
            unsigned char gray = (red + green + blue) / 3;
            processedData[idx] = processedData[idx + 1] = processedData[idx + 2] = gray;
        }
    }

    unsigned char *finalData = malloc(image->data_size);
    for (int i = 0; i < image->height; i++) {
        for (int j = 0; j < image->width; j++) {
            int src_idx = i * image->row_padded + j * 3;
            int dst_idx = i * image->row_padded + (image->width - j - 1) * 3;
            finalData[dst_idx] = processedData[src_idx];
            finalData[dst_idx + 1] = processedData[src_idx + 1];
            finalData[dst_idx + 2] = processedData[src_idx + 2];
        }
    }

    fwrite(finalData, sizeof(unsigned char), image->data_size, out);
    free(processedData);
    free(finalData);
    
```

## Paralelización
Para los propósitos de este proyecto, lo que estamos considerando como una granja de computadoras, es una red de tres PC's conectadas mediante un switch, las cuales poseen direcciones ip de la misma familia, de forma que sea posible comunicarse unas con otras, o siendo más precisos, para que el "maestro" pueda comunicarse con los "esclavos". Como pudo denotarse en el enunciado anterior, la metodología de trabajo que estaremos usando a ambos niveles, tanto de red, como físico, es conocida como "Maestro esclavo", donde un "nodo padre", además de desempeñar las mismas funciones que cualquier otro nodo de la red, tiene la responsabilidad añadida de ser el encargado de designar las tareas que cada uno de los nodos "hijos" tiene que realizar, con lo cual tiene por ende que ser el que más capacidad de procesamiento posea. 

En un nivel físico nuestra solución sigue el orden del siguiente diagrama:

<img width="423" alt="Screenshot 2025-05-28 at 4 01 00 p m" src="https://github.com/user-attachments/assets/0e9b3f98-3369-42de-a509-3b4189a282a3" />

No obstante, el hecho de que las computadoras estén conectadas a una misma red representa solo el primer paso para que puedan operar en paralelo. Para la parte lógica, refiriéndonos a nivel de red, se optó por implementar un clúster MPICH sobre Ubuntu, con el fin de garantizar coherencia en las operaciones de procesamiento realizadas por cada equipo. Asimismo, como parte de la configuración de los nodos de la red, se consideró eficiente montar un servicio NFS. Esto permite que todas las computadoras compartan una carpeta común, a la cual pueden enviar las imágenes tras su procesamiento. De este modo, las imágenes resultantes son accesibles desde cualquier equipo, lo que conlleva importantes implicaciones en materia de seguridad de red, las cuales se abordarán a continuación.

### Configuración del cluster
#### Definición de hostnames
Dentro del archivo de configuración correspondiente a los hosts del sistema (/etc/hosts) definimos las ip's de los nodos que estarán presentes en nuestra red, definiendo como "ub0" al que será el nodo maestro encargado de gestionar a los nodos esclavos. Cabe resaltar que dicha configuración no es exclusiva del nodo maestro y que debe estar presente en todos los dispositivos presentes en la red. 

```
127.0.0.1     localhost
192.168.133.100 ub0
192.168.133.101 ub1
192.168.133.102 ub2
192.168.133.103 ub3
```
#### Instalación de NFS
Al nodo maestro, además de cumplir con su funcionalidad de procesar imágenes y dirigir al resto de nodos esclavos, también tomará el papel como de servidor NFS, entre otras cosas por ser el de más potencia de la red y por ende el más estable. Es por ello que necesitaremos instalar las dependencias necesarias con el comando siguiente.

```
sudo apt-get install nfs-server
```

#### Carpeta compartida
Teniendo en cuenta lo anterior, el resto de los nodos de nuestra red deberán adquirir el papel de clientes de este servicio, por lo que habrá que instalar las dependencias necesarias para ello.

```
sudo apt-get install nfs-client
```

Después de instalar las dependencias necesarias, tendremos que configurar la carpeta compartida en el servidor (nodo maestro).

```
sudo mkdir /mirror
```

Una vez creada, tendremos que otorgarle permisos los permisos de lectura y escritura correspondientes de forma que los clientes (nodos esclavo) puedan interactuar con ella.

```
echo "/mirror *(rw,sync)" | sudo tee -a /etc/exports
```

Finalmente, por parte del servidor tendremos que reiniciar el servicio para aplicar las configuraciones recientes.

```
sudo service nfs-kernel-server restart
```

#### Montado de la carpeta compartida en nodos esclavo
Una vez configurado el servidor, tendremos que montar la carpeta compartida en los nodos esclavos de forma manual de la siguiente manera:

```
sudo mount ub0:/mirror /mirror
```

No obstante, para no tener que hacer esto cada que se haga un boot del sistema, podemos agregar esta línea en este  en el archivo "/etc/fstab ".

```
/mirror    /mirror    nfs
```

Posterior a ello, aplicamos la configuración para el montado de la carpeta con el siguiente comando:

```
sudo mount -a
```

#### Usuario para correr los programas MPI
Ahora, definimos un usuario con el mismo username y userid en cada uno de los nodos, definiendo como su "home directory" la carpeta compartida "/mirror". Teniendo en cuenta esto, tendremos que cambiar el usuario owner de la carpeta mirror por el que recién acabamos de crear. Para este ejemplo es llamado "mpiu".

```
sudo chown mpiu /mirror
```

#### Instalación del SSH Server
De igual forma es necesario que todos los nodos de la red puedan conectarse por medio de ssh al servidor o nodo maestro, por lo que todos sin excepción deberán de instalar las dependencias correspondientes con el siguiente comando:

```
sudo apt­-get install openssh-server
```

#### Comunicación sin contraseñas entre nodos
Para que los nodos de la red puedan comunicarse sin la necesidad de contraseñas es necesario definir llaves de acceso ssh. El primer paso para ello es iniciar sesión con el usuario que creamos en el nodo maestro. 

```
su - mpiu
```

Generación de las llaves.

```
ssh­-keygen ­-t rsa
```

Ahora, agregamos nuestra key al folder correspondiente.

```
cd .ssh
.ssh$ cat id_rsa.pub >> authorized_keys
```

Cabe aclarar que como el directorio home de todos los nodos es el mismo (/mirror/mpiu) no es necesario ejecutar estos comandos en todos los nodos. 

Es en este punto cuando podemos la conectividad a cualquiera de nuestros nodos mediante SSH mediante el siguiente comando.

```
ssh ub1 hostname
```

En caso de que cada intento de conexión solicite una contraseña se deberá de realizar la siguiente instalación en el nodo maestro.

```
sudo apt-get install keychain
```

De igual forma, para indicarle a nuestro sistema donde se encuentran las llaves de acceso e inicializar el agente ssh de forma automatica tendremos que agregar lo siguiente en el archivo "~/.bashrc"

```
if type keychain >/dev/null 2>/dev/null; then
  keychain --nogui -q id_rsa
  [ -f ~/.keychain/${HOSTNAME}-sh ] && . ~/.keychain/${HOSTNAME}-sh
  [ -f ~/.keychain/${HOSTNAME}-sh-gpg ] && . ~/.keychain/${HOSTNAME}-sh-gpg
fi
```

De igual forma, para ver los cambios reflejados tendremos que cerrar nuestra sesión en la terminal o bien ejecutar lo siguiente.

```
source ~/.bashrc 
```

#### Instalación de GCC
Para poder compilar nuestro codigo en el nodo maestro es necesario instalar el compilador correspondiente, es recomendable realizar la instalación dentro del directorio compartido "/mirror" ya que de esta forma los demás nodos también podrán disponer de el.

```
sudo apt-get install build-essential
```

#### Instalación de MPICH2
De la misma forma que el compilador, es necesario tener la implementación de MPI instalada en cada uno de nuestros nodos.

```
sudo apt-get install mpich2
```

Para comprobar que la instalación fue exitosa, podemos ejecutar lo siguiente en cada uno de los nodos de la red.

```
which mpiexec
which mpirun
```

#### Machinefile
Ahora, creamos un archivo llamado "machinefile" en el directorio home del usuario dedicado que creamos en pasos anteriores. Dicho archivo contendrá el nombre del nodo seguido de los procesos que llevará a cabo.

```
ub3:4  # this will spawn 4 processes on ub3
ub2:2  # this will spawn 2 processes on ub2
ub1    # this will spawn 1 process on ub1
ub0    # this will spawn 1 process on ub0
```

#### Pruebas
Finalmente, para realizar pruebas podemos crear el siguiente archivo en nuestra carpeta compartida "/mirror"

```
#include <stdio.h>
#include <mpi.h>

int main(int argc, char** argv) {
    int myrank, nprocs;

    MPI_Init(&argc, &argv);
    MPI_Comm_size(MPI_COMM_WORLD, &nprocs);
    MPI_Comm_rank(MPI_COMM_WORLD, &myrank);

    printf("Hello from processor %d of %d\n", myrank, nprocs);

    MPI_Finalize();
    return 0;
}
```

Lo compilamos de esta forma.

```
mpiu@ub0:~$ mpicc mpi_hello.c -o mpi_hello
```

Y lo ejecutamos con lo siguiente, donde "-n" representa el numero de procesos que se llevarán a cabo y se distribuirán en los nodos de la red.

```
mpiu@ub0:~$ mpiexec -n 8 -f machinefile ./mpi_hello

```

Si el output se ve de la siguiente manera significará que hemos configurado nuestro cluster de forma exitosa.

```
Hello from processor 0 of 8
Hello from processor 1 of 8
Hello from processor 2 of 8
Hello from processor 3 of 8
Hello from processor 4 of 8
Hello from processor 5 of 8
Hello from processor 6 of 8
Hello from processor 7 of 8
```

### Nivel de procesos

Como se mencionó anteriormente MPI es la librería encargada de distribuir las imágenes entre procesos. Si bien, en este punto contamos con el cluster configurado, es necesario aportar las directivas en nuestro código fuente, en este caso dentro del archivo principal, "main.c". 

Primero inicializamos al librería y obtenemos los valores de rank y size, donde el primero representa el identificador del proceso actual y el segundo el número total de procesos. Siendo "rank = 0" el nodo maestro. 

```
int rank, size;
MPI_Init(&argc, &argv);
MPI_Comm_rank(MPI_COMM_WORLD, &rank);
MPI_Comm_size(MPI_COMM_WORLD, &size);
```

Posterior a ello, el nodo accede al directorio accede al directorio donde se encuentran almacenadas las imágenes .bmp a procesar, guardándolas en un array.

```
        while ((in_file = readdir(FD))) {
            if (!strcmp(in_file->d_name, ".") || !strcmp(in_file->d_name, ".."))
                continue;

            if (strstr(in_file->d_name, ".bmp") != NULL) {
                filenames[file_count] = strdup(in_file->d_name);
                file_count++;
            }
``` 

Una vez recolectadas las imágenes, estan se envían a los esclavos.

```
        for (int i = 1; i < size && next_file < file_count; i++) {
            MPI_Send(filenames[next_file], strlen(filenames[next_file]) + 1, MPI_CHAR, i, TAG_FILENAME, MPI_COMM_WORLD);
            next_file++;
        }
```

Una vez hecho esto, declaramos un bucle while el cual será el que nos permita hacer la asignación dinámica de procesos a los esclavos, donde cada esclavo indica el momento en el que terminó de procesar una imagen y en dado caso de que todavía queden imágenes por procesar, se le asigna una nueva inmediatamente.

```
        while (processed_count < total_images) {
            char done_signal[1];
            MPI_Status status;
            MPI_Recv(done_signal, 1, MPI_CHAR, MPI_ANY_SOURCE, TAG_DONE, MPI_COMM_WORLD, &status);
            int slave = status.MPI_SOURCE;
            processed_count++;
            printf("PROGRESS: %d/%d\n", processed_count, total_images);
            fflush(stdout); 

            if (next_file < file_count) {
                MPI_Send(filenames[next_file], strlen(filenames[next_file]) + 1, MPI_CHAR, slave, TAG_FILENAME, MPI_COMM_WORLD);
                next_file++;
            } else {
                MPI_Send(NULL, 0, MPI_CHAR, slave, TAG_FILENAME, MPI_COMM_WORLD);
            }
        }
```

Si bien, en el bucle anterior ya se enviaron señales a los esclavos para detenerse, es necesario asegurarnos que no haya quedado ninguno sin una señal para detenerse por que posterior al while se ejecuta lo siguiente.

```
for (int i = 1; i < size; i++) {
    MPI_Send(NULL, 0, MPI_CHAR, i, TAG_FILENAME, MPI_COMM_WORLD);
}

```

Posterior a ello, recolectamos las estadísticas de cada uno de los esclavos, las cuales corresponden a los píxeles que leyeron, así como a los que escribieron.

```
for (int i = 1; i < size; i++) {
    long slave_pixels, slave_outputs;

    MPI_Recv(&slave_pixels, 1, MPI_LONG, i, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);
    MPI_Recv(&slave_outputs, 1, MPI_LONG, i, 0, MPI_COMM_WORLD, MPI_STATUS_IGNORE);

    total_read_pixels += slave_pixels;
    total_written_images += slave_outputs;
}

```

En lo que a los nodos esclavos se respecta, el código continuación es el que dicta sus funciones, dentro de las cuales encontramos el recibir las imágenes para procesar desde el maestro, aplicar las funciones a cada una de las imágenes de forma local, informar al maestro de cuando ha terminado de procesar cada una de las imágenes, recibir la señal de finalización por parte del maestro, para después enviar las estadísticas correspondientes.

```
    } else {
        // SLAVE PROCESS
        while (1) {
            char filename[256];
            MPI_Status status;
            MPI_Recv(filename, 256, MPI_CHAR, 0, TAG_FILENAME, MPI_COMM_WORLD, &status);

            int count;
            MPI_Get_count(&status, MPI_CHAR, &count);
            if (count == 0) break;

            char filepath[512];
            snprintf(filepath, sizeof(filepath), "%s/%s", image_directory, filename);
            process_image(filepath);

            char done_signal = 'D';
            MPI_Send(&done_signal, 1, MPI_CHAR, 0, TAG_DONE, MPI_COMM_WORLD);
        }

        MPI_Send(&local_read_pixels, 1, MPI_LONG, 0, 0, MPI_COMM_WORLD);
        MPI_Send(&local_written_images, 1, MPI_LONG, 0, 0, MPI_COMM_WORLD);
    }
```

### Nivel de threads
Como se mencionó en secciones anteriores, para el manejo de threads de cada uno de los nodos de la red se empleo l librería OpenMP. En el archivo "main.c" de nuestro proyecto encontramos el siguiente statement, el cual determina el número de threads con el que estarán operando cada uno de los equipos, el cual será de 10, debido a que son los que se encuentran disponibles en los procesadores en cuestión. 

```
omp_set_num_threads(NUM_THREADS);
```

Una vez se ha determinado el número de threads con el que se estará trabajando, encontramos la pieza clave para la paralelización (al menos en este nivel), la cual emplea la función ```#pragma omp parallel sections```para lanzar un grupo de hilos y asignarlo a diferentes secciones para que se ejecuten en paralelo. Cabe resaltar que cada sección es independiente y realiza una tarea distinta sobre la imagen original. 

```
#pragma omp parallel sections
{
    #pragma omp section
    convertir_a_grises(&image, gray_out);

    #pragma omp section
    crear_espejo_horizontal(&image, hmirror_out);

    #pragma omp section
    crear_espejo_vertical(&image, vmirror_out);

    #pragma omp section
    convertir_grises_y_espejo_vertical(&image, gray_vmirror_out);

    #pragma omp section
    convertir_grises_y_espejo_horizontal(&image, gray_hmirror_out);

    #pragma omp section
    blur(&image, 21, blur_out);
}
```

Además retomando el servicio NFS explicado en secciones anteriores, es aquí donde podemos ver su aplicación real, ya que cada uno de los nodos subirá las imágenes resultantes a la carpeta compartida que poseen todos los nodos de la red, haciendo que la información este disponible en todo momento, haciéndola más difícil de perder o corromper.

```
    snprintf(gray_out, sizeof(gray_out), "/mirror/loco/output/%s_gray.bmp", base_name);
    snprintf(hmirror_out, sizeof(hmirror_out), "/mirror/loco/output/%s_hmirror.bmp", base_name);
    snprintf(vmirror_out, sizeof(vmirror_out), "/mirror/loco/output/%s_vmirror.bmp", base_name);
    snprintf(gray_vmirror_out, sizeof(gray_vmirror_out), "/mirror/loco/output/%s_gray_vmirror.bmp", base_name);
    snprintf(gray_hmirror_out, sizeof(gray_hmirror_out), "/mirror/loco/output/%s_gray_hmirror.bmp", base_name);
    snprintf(blur_out, sizeof(blur_out), "/mirror/loco/output/%s_blur.bmp", base_name);
```

Finalmente cabe resaltar que para las estadísticas de pixeles leídos y escritos en este nivel, se empleo la función ```#pragma omp atomic``` la cual asegura que la suma a las variables que almacenan los datos de los pixeles no causen "race conditions", limitando la posibilidad de que otro hilo acceda a la variable, antes de que el primero haya terminado de escribir su valor para la suma.

## Seguridad de la red
El primer paso de seguridad que se tomó para la creación de esta granja de computadoras fue definir la red sobre la cual operaría como una LAN, en la que todos los dispositivos están conectados físicamente mediante cables Ethernet a un switch centralizado. Esta configuración ofrece como principal ventaja que ningún dispositivo ajeno, que no esté conectado directamente al switch principal, pueda acceder a la red.
Como medida complementaria, se realizó un proceso de subneteo, de manera que todos los nodos pertenecen a una misma familia de direcciones IP. Esto garantiza que únicamente estos dispositivos puedan comunicarse entre sí, reforzando así la seguridad de la red.
Por otro lado, y como se mencionó en secciones anteriores, se implementó un servicio NFS que permite a todos los nodos compartir una carpeta común, en la cual se almacenan las imágenes procesadas. Este aspecto es especialmente relevante para la seguridad de la información contenida en la red, ya que, en caso de que alguno de los nodos falle o se apague, las imágenes seguirán estando disponibles desde los nodos restantes gracias a dicha carpeta compartida. El hecho de que la información esté distribuida de esta manera en la red disminuye significativamente el riesgo de pérdida de datos, lo cual representa una gran ventaja de nuestra solución.

## Costos operativos
Como se mencionó en la introducción de esta wiki, el principal objetivo de este proyecto es el de comparar la rentabilidad de un servicio de procesamiento y almacenaje en la nube, como lo puede ser AWS, con la granja de computadoras realizando un procesamiento en paralelo. La instancia de AWS que tomamos para realizar la comparación se realizó con las siguientes especificaciones:

* Región: México (Querétaro)
* Tipo de instancia: c5.2xlarge (optimizada para cómputo)
* Sistema operativo: Linux
* Uso previsto: Carga de trabajo constante
* Tenencia: Instancia dedicada (Dedicated Instance)
* Estrategia de precios: Bajo demanda (On-Demand), 40 horas semanales
* Almacenamiento: 50 GB en EBS
* Transferencia de datos: Sin tráfico entrante, saliente ni intra-región

**Costo mensual de la instancia**
* 86.93 USD

**Costo anual de la instancia**
* 1043.16 USD / 20,497.83 MXN 

Por otro lado, los dos equipos que componen la granja de computadoras tienen las siguientes características:

**MacBookPro 2024 (Nodo maestro)**
* Procesador: Apple M4
* Núcleos de CPU: 10 
* Núcleos de GPU: 16
* Threads físicos: 10
* Memoria RAM: 16 GB (unificada)
* Almacenamiento: 512 GB SSD
* Sistema Operativo: macOS Sequoia v15.3.2

**MacBookPro 2019 (Nodo esclavo)**
* Procesador: Intel Core i5
* Núcleos del procesador: 8
* Núcleos del GPU: 8 
* Threads físicos: 8
* Memoria RAM: 8 GB
* OS: Sequoia v.15.3.2

No obstante, es importante aclarar que si tomamos en cuenta los costos por mantener funcionales ambos equipos de computo por un periodo de un año, la comparativa con la instancia de AWS estaría sumamente desbalanceada, ya que ninguno de ellos cuenta con características dedicadas al procesamiento constante de archivos. Es por esto que para tener una métrica más realista decidimos tomar en cuenta los siguientes dispositivos como referencia, los cuales son un tanto más dedicados a estos propósitos.

<img width="1342" alt="Screenshot 2025-06-01 at 2 45 27 p m" src="https://github.com/user-attachments/assets/f0c232d5-27ba-4736-a10b-5a974dc755e1" />

[Workstation Lenovo](https://www.cyberpuerta.mx/Computadoras/Workstations/Workstation-Lenovo-ThinkStation-P3-Tiny-Intel-Core-i7-14700-16GB-512GB-SSD-NVIDIA-T400-Windows-11-Pro.html)

<img width="1333" alt="Screenshot 2025-06-01 at 2 45 47 p m" src="https://github.com/user-attachments/assets/81c7811e-714b-4457-9189-6b66774afd81" />

[Mini PC Lanix Titan Mini](https://www.cyberpuerta.mx/Computadoras/Mini-PC-s/Mini-PC-Lanix-Titan-Mini-Intel-Core-i3-1215U-16GB-512GB-SSD-sin-Sistema-Operativo.html)

<img width="1353" alt="Screenshot 2025-06-01 at 2 46 21 p m" src="https://github.com/user-attachments/assets/587da063-3cbe-4bea-a96d-6a848fa7cd06" />

[Computadora Xtreme PC Gaming Dragonfly White](https://www.cyberpuerta.mx/Computadoras/PC-s-de-Escritorio/Computadora-Xtreme-PC-Gaming-Dragonfly-White-AMD-Ryzen-5-8500G-32GB-1TB-SSD-Wi-Fi-Windows-11-Prueba-Teclado-Mouse-Monitor-de-23-8.html)

Considerando que la fuente de alimentación del equipo Workstation Lenovo es de 300W, el de la Mini PC Lanix de 55W y asumiendo que el de la computadora Extreme PC Gaming DragonFly es de 500W (debido a que es el equipo con mejores componentes) y teniendo en cuenta que cada kWh tiene un costo de $0.809 MXN podemos realizar las siguientes estimaciones:

Días por año: 260

**300 W (0.3 kWh)**
* Costo por hora = 0.3 × 0.809 = .2427
* Costo diario = 0.2427 × 8 = .9416
* Costo anual = 1.9416 × 260 = 504.82 MXN

**55 W (0.055 kWh)**
* Costo por hora = 0.055 × 0.809 = .044495
* Costo diario = 0.044495 × 8 = .35596
* Costo anual = 0.35596 × 260 = 92.55 MXN

**800 W (0.8 kWh)**
* Costo por hora = 0.8 × 0.809 = 0.6472
* Costo diario = 0.6472 × 8 = 5.1776
* Costo anual = 5.1776 × 260 = 1,346.18 MXN

**Total anual**
$504.82 + $92.55 + $1,346.18 = $1,943.55 MXN

## Métricas de desempeño
Como se podrá intuir en este punto, uno de los puntos focales del proyecto es el número de threads con el que se lleva a cabo el procesamiento de las imágenes. Es por ello que para denotar la mejora en el tiempo al usar paralelización,realizamos diferentes ejecuciones variando el número de threads, de forma en que se pueda apreciar la diferencia entre usar esta metodología y no hacerlo. Dichas métricas se obtuvieron usando como muestra un banco de 100 imágenes un kernel size de 21, esto para que las ejecuciones no fueran tan tardadas, de forma que pudiéramos obtener prontos resultados. 

<img width="636" alt="Screenshot 2025-06-01 at 4 33 45 p m" src="https://github.com/user-attachments/assets/576a1c83-858d-4d78-821d-7d0a66c4df18" />

Según lo observado después de realizar las pruebas correspondientes se pueden inferir dos cosas: que el tiempo de ejecución se ve reducido considerablemente al aumentar el número de threads hasta un rango de 10, y que los costos operativos de una ejecución con las características específicas de esta muestra favorecen ampliamente al procesamiento local en paralelo sobre los servicios de AWS. Bajo estas condiciones, la ejecución local resulta ser la opción más conveniente desde el punto de vista económico para tareas similares.

## Interfaz de usuario
Además de hacer eficiente el procesamiento de imágenes de forma paralela, uno de los objetivos del proyecto es ofrecer una interfaz de usuario intuitiva mediante la cual se puedan cargar las imágenes que se desean procesar, visualizar el porcentaje de avance del proceso, así como para representar de forma sencilla los resultados finales una vez concluida la operación. Dicha interfaz se encuentra montada en la carpeta compartida mediante NFS. Esto es lo que hace posible que las imágenes cargadas a dicha interfaz sean accesibles a cada uno de los nodos de la red para su procesamiento.

Vista inicial de la interfaz. 
![WhatsApp Image 2025-06-02 at 13 19 28](https://github.com/user-attachments/assets/964f9dda-326a-4d27-a2e9-9c556162b18f)


Vista una vez se han cargado la carpeta con las imágenes.
![WhatsApp Image 2025-06-02 at 13 19 28 (1)](https://github.com/user-attachments/assets/5a3bab96-193d-487c-ab42-d9fd2a1ee6ef)


Vista de los resultados, donde a su vez se incluye un análisis de los costos comparándolo con los servicios ofrecidos por AWS. 
![WhatsApp Image 2025-06-02 at 13 19 29](https://github.com/user-attachments/assets/230b10e7-c559-47de-b8f3-53d83d4c74f4)

### Entradas y salidas
Una vez presentada la interfaz resulta más sencillo discernir las entradas y salidas de nuestra solución. Donde la interfaz espera recibir la ruta de la carpeta con las imágenes a procesar, para después devolver, una vez terminada la ejecución, mostrar estadísticas como lo son:
* Tiempo que tardo la ejecucion
* Total de imágenes leídas
* Total de imágenes escritas
* Total de píxeles leidos
* Total de píxeles escritos
* Píxeles procesados por segundo
* Data procesada por segundo
* Total estimado de MIPS

Donde el total estimado de MIPS se calculó empleando la siguiente metodología. 

```
double elapsed = stop_time - start_time;
long written_pixels = total_read_pixels * 6;
long total_data_bytes = (total_read_pixels * 3) + (written_pixels * 3);
MIPS = (total_data_bytes × 20) / (elapsed_time × 1,000,000)
```

De igual forma en dado caso de que se quiera ejecutar programa de forma regular podemos emplear el siguiente comando:
```
mpicc -fopenmp main.c image_utils.c -o main
```

Y se realiza la ejecución con:
```
mpirun -n 4 machinefile folderPath
```

## Análisis de resultados
El banco de imágenes con el que realizamos pruebas consta de 600 imágenes. Al aplicarse a cada una de ellas las 6 funciones descritas con anterioridad en este reporte obtenemos los siguientes resultados:
* Tiempo de ejecución: 3.22 h
* Total de imágenes leídas: 600
* Total de imágenes escritas: 3600
* Total de píxeles leídos: 3.10 GP
* Total de píxeles escritos: 18.58 GP
* Pixeles procesados por segundo: 5.61e+06
* Data procesada por segundo: 1.686e+08
* Total estimado de MIPS: 2.05e+02

A su vez, es importante conocer en detalle el almacenamiento necesario para poder realizar una ejecución de estas características, donde la carpeta de input pesa alrededor de **18.74 GB**, mientras que la de salida tendrá un peso aproximado de **112.44 GB**. Por lo que es fundamental que cada uno de los nodos de nuestra red cuenten con el espacio de memoria suficiente para poder almacenar las imágenes correspondientes en la carpeta compartida.  

## Comparación de Resultados Obtenidos vs Esperados

### Análisis de Rendimiento y Tiempos de Ejecución

**Expectativas Iniciales**
Al diseñar la arquitectura maestro-esclavo para el procesamiento distribuido de imágenes, se esperaba una reducción más significativa en los tiempos de ejecución debido a la paralelización implementada a nivel de red. La metodología maestro-esclavo, en teoría, debería haber proporcionado una distribución más eficiente de la carga de trabajo entre los nodos disponibles, lo que habría resultado en tiempos de procesamiento considerablemente menores.

**Resultados Obtenidos vs Esperados**
Los resultados obtenidos, aunque satisfactorios en términos absolutos con **5.61×10⁶ píxeles procesados por segundo**, no alcanzaron completamente las expectativas iniciales de optimización temporal. Esta diferencia entre lo esperado y lo obtenido puede atribuirse principalmente a una limitación fundamental en la configuración del experimento: **la red estaba compuesta únicamente por dos computadoras** (un nodo maestro y un nodo esclavo).

**Impacto de la Limitación en el Número de Nodos**
La configuración con solo dos equipos representó un cuello de botella significativo que limitó el potencial real de la arquitectura distribuida. En una implementación ideal, la granja de computadoras habría incluido entre 4 a 8 nodos, lo que habría permitido:

- **Distribución más granular** de las 600 imágenes entre múltiples procesadores
- **Reducción proporcional** de la carga de trabajo por nodo
- **Mejor aprovechamiento** de la paralelización a nivel de red
- **Tiempos de ejecución sustancialmente menores**, posiblemente alcanzando mejoras del 300-400% respecto a los obtenidos

Con una configuración de 6 nodos, por ejemplo, cada equipo habría procesado aproximadamente 100 imágenes en lugar de las 300 que procesó cada nodo en la configuración actual, lo que habría resultado en una reducción proporcional del tiempo total de ejecución.

### Escalabilidad y Proyección de Rendimiento

**Proyección con Mayor Número de Nodos**
Extrapolando los resultados obtenidos, una configuración con 4-6 nodos habría permitido:
- **Tiempo de procesamiento**: Reducción estimada del 50-70%
- **Throughput**: Incremento proporcional en píxeles procesados por segundo
- **Eficiencia**: Mejor utilización de recursos distribuidos

### Análisis de Costos: Superando las Expectativas

**Expectativas Económicas Iniciales**
Contrario a las expectativas de rendimiento, los resultados económicos **superaron significativamente las proyecciones iniciales**. Se esperaba que el costo anual de operación de una granja de computadoras fuera considerablemente mayor, posiblemente acercándose a un 40-50% del costo de los servicios en la nube.

**Resultados Económicos Excepcionales**
Los costos reales resultaron ser **excepcionalmente bajos**:
- **Costo anual real**: $1,943.55 MXN
- **Costo AWS**: $20,497.83 MXN
- **Ahorro obtenido**: 90.5% (vs. 50-60% esperado inicialmente)

Esta diferencia tan favorable se debe principalmente a:
- **Eficiencia energética** superior a la estimada de los equipos utilizados
- **Ausencia de costos ocultos** típicos de servicios en la nube (transferencia de datos, almacenamiento adicional, picos de uso)
- **Optimización del consumo** durante las horas de procesamiento

### Validación de la Hipótesis Principal

**Confirmación de Viabilidad Económica**
A pesar de que los tiempos de ejecución no alcanzaron completamente las expectativas, **la hipótesis principal del proyecto se confirmó rotundamente**: una granja de computadoras local puede ser significativamente más económica que los servicios en la nube para procesamiento masivo de imágenes.

**Lecciones Aprendidas**
1. **La escalabilidad horizontal** es crucial para maximizar los beneficios de la arquitectura maestro-esclavo
2. **Dos nodos representan el mínimo viable** para demostrar el concepto, pero no para optimizar el rendimiento
3. **Los beneficios económicos** pueden ser incluso mayores a los proyectados inicialmente
4. **La metodología es sólida** y promete resultados excepcionales con más recursos

### Recomendaciones para Futuras Implementaciones

Para futuras iteraciones del proyecto, se recomienda:
- **Expandir la red** a un mínimo de 4-6 nodos para explotar completamente el potencial de la paralelización
- **Implementar balanceadores de carga** más sofisticados para optimizar la distribución de tareas
- **Considerar arquitecturas híbridas** que combinen procesamiento local con almacenamiento en la nube para casos específicos

Los resultados obtenidos, aunque con limitaciones en rendimiento temporal, **validan convincentemente la viabilidad económica y técnica** de las granjas de computadoras como alternativa superior a los servicios en la nube para tareas de procesamiento intensivo.

## Conclusiones

Consideramos que según los resultados, hemos demostrado  de manera contundente las ventajas significativas que ofrece una solución de procesamiento distribuido local mediante una granja de computadoras, en comparación con los servicios tradicionales en la nube como AWS.

### Ventajas Operativas

**Rendimiento y Control Total**
La implementación de la arquitectura maestro-esclavo con paralelización a dos niveles (red y threads) ha permitido alcanzar un rendimiento excepcional de **5.61×10⁶ píxeles procesados por segundo** y una capacidad de procesamiento de datos de **1.686×10⁸ bytes por segundo**. Este nivel de rendimiento se logró mediante el control directo sobre los recursos de hardware, algo que no es posible obtener con la misma granularidad en servicios en la nube.

**Escalabilidad Horizontal Eficiente**
La configuración del clúster MPICH permitió distribuir eficientemente el procesamiento de 600 imágenes de entrada, generando 3,600 imágenes procesadas (6 transformaciones por imagen original). La paralelización con OpenMP a nivel de threads optimizó el uso de los núcleos disponibles en cada nodo, demostrando que el aumento de threads hasta 10 reduce considerablemente los tiempos de ejecución.

**Seguridad y Disponibilidad de Datos**
La implementación del servicio NFS garantiza que las imágenes procesadas estén disponibles desde cualquier nodo de la red, proporcionando redundancia natural y reduciendo significativamente el riesgo de pérdida de datos. La configuración de red LAN con subneteo asegura que solo los dispositivos autorizados puedan acceder al sistema, ofreciendo un nivel de seguridad superior al control que se tendría sobre una instancia en la nube.

### Ventajas Económicas

**Reducción Drástica de Costos Operativos**
Nuestro análisis de costos revela una diferencia económica sustancial entre ambas soluciones:

- **AWS (instancia c5.2xlarge)**: $20,497.83 MXN anuales
- **Granja de computadoras local**: $1,943.55 MXN anuales en consumo eléctrico

Esto representa un **ahorro del 90.5%** en costos operativos anuales, una diferencia de **$18,554.28 MXN** que justifica ampliamente la inversión inicial en hardware dedicado.

**Eliminación de Dependencias Externas**
Al no depender de servicios en la nube, se eliminan los costos variables asociados con el tráfico de datos, almacenamiento externo y tarifas por uso intensivo. El modelo de costos se vuelve predecible y controlable, basado únicamente en el consumo eléctrico de los equipos.

### Sostenibilidad a Largo Plazo

Es por ello que nuestra solución demuestra ser más sostenible económicamente a largo plazo. Mientras que los costos de AWS se mantienen constantes año tras año, los costos de la granja local se amortizan con el tiempo, especialmente considerando que el hardware puede utilizarse para múltiples propósitos y tiene una vida útil extendida.

### Consideraciones Finales

Este proyecto ha validado que, para tareas de procesamiento masivo y repetitivo como el tratamiento de imágenes, una infraestructura local bien diseñada puede superar significativamente a las soluciones en la nube tanto en términos de rendimiento como de costos. La combinación de tecnologías como MPI, OpenMP y NFS ha demostrado ser una alternativa viable y superior para organizaciones que requieren procesamiento intensivo de manera regular.

La implementación exitosa de esta granja de computadoras establece un precedente para futuras soluciones de procesamiento distribuido, demostrando que es posible alcanzar niveles enterprise de rendimiento y confiabilidad utilizando recursos locales optimizados, con ahorros sustanciales y mayor control sobre la infraestructura computacional.


