# Tarea 3 – Simulador de asignación de archivos en disco

**Sistemas Operativos – Universidad Diego Portales**

**Integrantes:** Luciano Olivieri, Lukas Díaz

Programa en C que simula cómo un sistema operativo asigna archivos en un disco dividido en bloques. Implementa tres métodos de asignación (**contigua**, **enlazada** e **indexada**), crea y elimina archivos de forma periódica, simula accesos lógicos y, al terminar, muestra estadísticas de uso y fragmentación.

---

## Contenido del repositorio

| Archivo | Descripción |
|---|---|
| `Tarea3SO.c` | Código fuente completo del simulador |
| `README.md` | Este documento |

---

## Compilación

Requiere un ambiente UNIX (Linux) con `gcc`.

```bash
gcc -Wall -Wextra -std=c17 -lpthread Tarea3SO.c
./a.out
```

- `-lm` es necesario porque el código usa `ceil` de `<math.h>`; sin él falla al enlazar (`undefined reference to 'ceil'`).
- `-lpthread` se incluye por la compilación estricta pedida en la rúbrica. El programa **no usa hilos**.

## Ejecución

```bash
./sim
```

El programa pide los datos por teclado, en este orden:

1. Tamaño del disco (MB)
2. Tamaño de cada bloque (KB)
3. Método de asignación (1, 2 o 3)
4. Tamaño mínimo de archivo (KB)
5. Tamaño máximo de archivo (KB)

Ejemplo de ingreso (disco de 2 MB, bloques de 4 KB, contigua, archivos de 20 a 120 KB):

```
Tamaño de disco en MB:
3
Tamaño de bloques en KB:
5
Elige un método de asignación
1. Contigua
2. Enlazada
3. Indexada
1
Mínimo del archivo en KB?
10
Máximo del archivo en KB    ?
100
```

La simulación corre en tiempo real (1 segundo por vuelta) hasta que un archivo no se puede asignar. Con los parámetros del ejemplo dura poco más de un minuto.

---

## Parámetros y validación

| Parámetro | Unidad | Condición válida | Mensaje si no se cumple |
|---|---|---|---|
| Disco | MB | `1 ≤ disco ≤ 1048576` | `Error, tamaño de disco o de bloque inválido` |
| Bloque | KB | `1 ≤ bloque ≤ 1048576` y `disco × 1024 ≥ bloque` | `Error, tamaño de disco o de bloque inválido` |
| Método | – | 1, 2 o 3 | `Método inválido, debe ser 1, 2 o 3` |
| Mínimo | KB | `> 0` | `Rango mal especificado` |
| Máximo | KB | `≥ mínimo` | `Rango mal especificado` |
| Cantidad de bloques | – | `≤ 16.777.216` | `Son demasiados bloques, usar bloques más grandes` |

Aparte de esto:

- Se verifica que cada uso de `malloc` y `realloc` tenga éxito antes de usar la memoria (`Error al reservar memoria`).
- Detiene la simulación si un archivo generado es más grande que el disco entero (`El tamaño del archivo supera al del disco`).

---

## Funcionamiento

### Representación del disco

El disco es un arreglo de estructuras `Bloque`, que funciona como un **bitmap**:

```c
typedef struct {
    int ocupado;    // 0 = libre, 1 = ocupado
    int fileid;     // id del archivo dueño del bloque (-1 si está libre)
    int siguiente;  // enlazada: bloque que sigue; indexada: siguiente bloque índice; -1 si no hay
} Bloque;
```

La cantidad de bloques es `(disco en MB × 1024) / tamaño de bloque en KB`. Al iniciar, todos los bloques están libres, sin dueño y sin puntero. El programa también lleva la cuenta de bloques libres en una variable (`libres`).

### Representación de los archivos

```c
typedef struct {
    int id;            // identificador único
    int size;          // tamaño en KB
    int *bloques;      // bloques de datos que ocupa
    int nBloques;      // cantidad de bloques de datos
    int bloqueIndice;  // solo indexada: primer bloque índice (-1 si no tiene)
    int nIndices;      // solo indexada: cuántos bloques índice usa
} Archivo;
```

Los archivos se guardan en un **arreglo dinámico** que empieza con capacidad 10 y se duplica con `realloc` cuando se llena, se decidió hacer esto en vez de un arreglo fijo.

### Ciclo de simulación y eventos periódicos

Un único ciclo `while (1)` da **una vuelta por segundo** (`sleep(1)`), con un contador de tiempo `t`. En cada vuelta ocurre, en este orden:

1. **Eliminación** de un archivo al azar, si `t ≥ 30` y `(t − 30) % 5 == 0` (es decir, en t = 30, 35, 40) hasta lo que dure el programa.
2. **Acceso lógico** a un archivo al azar, en los mismos segundos que la eliminación.
3. **Creación** de un archivo de tamaño aleatorio dentro del rango, solo en los segundos pares (cada 2 s). En los segundos impares se salta al siguiente ciclo.

Si en un instante de eliminación o acceso no hay archivos en el disco, el programa lo informa y continúa.

**Eliminación:** se libera cada bloque de datos del archivo (`ocupado`, `fileid` y `siguiente` vuelven a su valor inicial). En indexada se recorre además la cadena de bloques índice y se liberan también. Luego se mide la fragmentación externa, y el último archivo del arreglo pasa a ocupar el lugar del eliminado.

**Término de la simulación:** el ciclo termina (con `break`) cuando ocurre alguna de estas situaciones:

- El archivo no se puede asignar (no hay espacio, o en contigua no hay un hueco suficiente).
- El archivo es más grande que el disco.
- Falla una reserva de memoria.

### Asignación contigua

- Bloques necesarios: `⌈tamaño del archivo / tamaño del bloque⌉`.
- Se recorre el disco una vez, detectando huecos (tramos de bloques libres seguidos), y se elige el hueco más pequeño donde quepa el archivo (**best fit**). Después del recorrido se revisa el último tramo por separado, porque si el disco termina en bloques libres ningún bloque ocupado lo cierra.
- Se informa dónde empieza el hueco elegido, su tamaño y el rango de bloques que ocupa el archivo.
- Si no hay hueco suficiente se distinguen dos casos:
  - `libres ≥ bloques necesarios`: **fragmentación externa** (hay espacio, pero no seguido).
  - En otro caso: `No cabe el archivo`.
- **Acceso:** bloque físico = bloque inicial + bloque lógico. Cuesta **1 acceso**.

### Asignación enlazada

- Cada bloque reserva **4 bytes** para el puntero al siguiente, por lo que guarda `tamaño de bloque × 1024 − 4` bytes de datos.
- Bloques necesarios: `⌈(tamaño del archivo × 1024) / (tamaño de bloque × 1024 − 4)⌉`.
- Se toman los **primeros bloques libres** desde el inicio del disco; no necesitan ser contiguos. Antes de asignar se verifica que alcancen los libres.
- Los bloques se encadenan con el campo `siguiente` (el último queda en −1). La cadena se imprime siguiendo los punteros del disco, por ejemplo `269->270->271->500`.
- **Acceso:** se parte del primer bloque y se siguen los punteros hasta el bloque lógico buscado. Cuesta **bloque lógico + 1 accesos**.

### Asignación indexada

- Cada bloque índice guarda punteros de **4 bytes**, así que caben `tamaño de bloque × 1024 / 4` punteros por bloque. Por ejemplo, con bloques de 4 KB caben 1024.
- Un puntero de cada índice se reserva para enlazar con el siguiente índice, así que cada uno apunta a `punteros − 1` bloques de datos (1023 con bloques de 4 KB). Si el archivo no cabe en un índice, se **encadenan varios**.
- Bloques necesarios: bloques de datos + bloques índice.
- Con un único recorrido del disco, los primeros bloques libres quedan como índices y el resto como datos. Los índices se encadenan con el campo `siguiente`.
- Se imprimen la cadena de índices y los bloques de datos.
- **Acceso:** se lee el primer índice (1 acceso), se salta por la cadena hasta el índice que contiene el puntero (+1 acceso por cada salto) y se lee el dato (+1 acceso). Con un solo índice cuesta **2 accesos**; si el puntero está en el segundo índice, **3**. El programa informa en qué índice estaba el puntero.

### Acceso lógico

En cada instante de acceso se elige un archivo al azar y una **posición lógica** dentro de él (un byte entre 0 y su tamaño en bytes − 1). Se calcula:

- `bloque lógico = posición / datos por bloque`
- `desplazamiento = posición % datos por bloque`
- `bloque físico` y cantidad de `accesos`, según el método.

Los datos por bloque son `tamaño de bloque × 1024`, o ese valor menos 4 en enlazada. Se imprime la posición lógica, el bloque lógico, el byte, el bloque físico y los accesos.

### Fragmentación

La función `fragmentacionExterna` recorre el disco y calcula la cantidad de huecos, el mayor hueco y el porcentaje de fragmentación externa:

```
fragmentación externa = (1 − mayor hueco / bloques libres) × 100
```

Esta fórmula solo se aplica en **contigua**. En enlazada e indexada cualquier bloque libre sirve, por lo que la fragmentación externa es 0 %. Se mide en cada creación y en cada eliminación de archivo, y de esas mediciones salen el promedio y el máximo.

La **fragmentación interna** se calcula al final como los bytes que sobran en el último bloque de cada archivo que quedó en disco:

```
suma de (bloques del archivo × datos por bloque − tamaño del archivo en bytes)
```

### Estadísticas finales

Al terminar la simulación el programa primero verifica que los bloques ocupados del bitmap coincidan con `bloques − libres`, y luego muestra:

- Tiempo en que terminó, método, cantidad y tamaño de bloques.
- Archivos creados, eliminados y presentes en el disco.
- Bloques ocupados (cantidad y porcentaje) y datos guardados.
- Fragmentación interna en bytes.
- Fragmentación externa: valor final, promedio, máxima y cantidad de mediciones, más huecos libres y mayor hueco.
- Cantidad de accesos y promedio de accesos por acceso. Si la simulación termina antes de los 30 s, informa que no hubo accesos.

Por último, se libera toda la memoria dinámica.

---

## Funciones implementadas

| Función | Descripción |
|---|---|
| `fragmentacionExterna(disco, bloques, metodo, &mayorHueco, &huecos)` | Recorre el bitmap, devuelve el porcentaje de fragmentación externa (solo contigua) y entrega por puntero el mayor hueco y la cantidad de huecos |
| `main` | Lee y valida los parámetros, inicializa el disco, ejecuta el ciclo de simulación (eliminación, acceso, creación y asignación según el método) y muestra las estadísticas |

---

## Decisiones de diseño

- **Bitmap con dueño y puntero.** Cada bloque guarda si está ocupado, a qué archivo pertenece y un `siguiente`. Ese mismo campo sirve para la cadena de enlazada y para encadenar los índices en indexada.
- **Arreglo dinámico de archivos.** Se eligió en vez de una lista enlazada para mantener el código simple. Se duplica con `realloc`, guardando el resultado en una variable aparte para no perder el arreglo si falla.
- **Un solo ciclo de un segundo, sin hilos.** Los eventos ocurren cada 2 y cada 5 segundos, así que una vuelta por segundo con un contador `t` basta para coordinarlos. Mientras duerme, el proceso no consume CPU.
- **Best fit en asignación contigua.** Deja el menor sobrante en el hueco elegido y conserva los huecos grandes para archivos futuros.
- **Primeros bloques libres en enlazada e indexada.** Como no necesitan ser contiguos, se toman los primeros libres desde el inicio del disco. Antes de reservar memoria se verifica que alcance el espacio.
- **Punteros de 4 bytes.** Se asume un puntero de 32 bits, que alcanza para numerar la cantidad de bloques permitida.
- **Cálculo en bytes.** En enlazada se pasa todo a bytes para descontar correctamente los 4 bytes del puntero. En el acceso la posición se maneja como `long long` para que `tamaño × 1024` no provoque un overflow en un `int` con archivos grandes.
- **Ids únicos.** El id de cada archivo es `creados + 1`; usar la cantidad actual repetiría ids al momento de borrar archivos.
- **Eliminación sin huecos en el arreglo.** El último archivo se mueve al lugar del eliminado. El orden no importa porque cada archivo tiene su id.
- **Fragmentación medida en cada cambio.** Se mide al crear y al eliminar, para obtener un promedio y un máximo representativos.
- **Tope de bloques.** Con discos grandes y bloques muy pequeños la cantidad de bloques crecería hasta agotar la memoria al recorrerlos, por lo que se limita a 16.777.216.
- **Chequeo de consistencia.** Al final se compara el conteo del bitmap con el contador de libres para detectar errores de contabilidad.

## Limitaciones

- La simulación corre en tiempo real, por lo que con discos grandes puede demorar más en llenarse.
- La contigua termina por fragmentación externa; la enlazada e indexada terminan cuando faltan bloques libres.
- El sorteo de la posición lógica asume `RAND_MAX = 2147483647`.
- No muestra un mapa visual del disco: el estado se informa por bloques y contadores.
