---
titulo: "Contenedores: imágenes, capas y Docker Compose"
curso: "DevOps"
posicion: "Capítulo 04 de 12"
url: https://aaramirez.github.io/devops/04-contenedores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contenedores: imágenes, capas y Docker Compose

*La versión 1.5.0 del servicio de pedidos pasó el pipeline. Ahora Gonzalo Zambrano tiene que entregarla de una forma que corra igual en la computadora de Diego, en pruebas y en producción. Este capítulo abre un contenedor por dentro: en qué se diferencia de una máquina virtual, los espacios de nombres y los cgroups del kernel que lo sostienen, el Dockerfile y las capas con su digest, la caché que decide qué se reconstruye, la construcción en varias etapas sobre una imagen mínima, los registros y sus etiquetas, y Docker Compose para levantar el servicio con su base de datos. Sin instalar Docker: lo que corres es un constructor didáctico en Node que arma la imagen con el formato de la OCI, y curl contra un registro público.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/04-contenedores.html.

## «En mi máquina funciona»: el problema

El [capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html) terminó con la versión 1.5.0 del servicio de pedidos en verde: Diego Paz agregó el filtro `?canal=web|app`, las pruebas pasaron y el pipeline guardó el artefacto. Hasta hoy, la 1.4.0 corre en tres servidores que alguien preparó a mano: instaló Node, copió la carpeta y dejó un servicio del sistema que la arranca. Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo, sabe qué puede salir mal.

En la computadora de Diego hay Node 24; en los servidores, Node 22, y nadie recuerda qué versión exacta. Uno de los tres tiene una actualización de seguridad del sistema que los otros no. La variable `PUERTO` está en un archivo de configuración que existe en producción pero no en pruebas. Cada diferencia es una oportunidad para la frase más temida de la operación: «en mi máquina funciona».

> **Imagínalo así.** Antes de los contenedores de carga, cada barco se cargaba bulto por bulto: sacos, barriles y cajas de todos los tamaños, acomodados a mano en cada puerto. El contenedor estandarizado cambió la pregunta: al barco, al tren y al camión no les importa qué hay adentro, solo que la caja tenga las medidas y los enganches de siempre. Un contenedor de software hace lo mismo con un programa: lo que va adentro (el servicio, Node, las bibliotecas) viaja cerrado, y cualquier máquina que sepa mover la caja estándar lo corre igual.

Un **contenedor** (*container*) es un programa que corre aislado del resto de la máquina, con sus propios archivos, su propia red y sus límites de memoria y CPU, pero sin una máquina virtual completa debajo. Lo que se entrega no es el contenedor sino su molde: la **imagen** (*image*), un paquete inmutable con el servicio y todo lo que necesita para correr. De una imagen salen tantos contenedores como haga falta, en la computadora de Diego, en el pipeline o en producción, y todos arrancan con exactamente los mismos archivos.

La herramienta que hizo popular esta idea es **Docker**, que Solomon Hykes, de la empresa dotCloud, mostró en la conferencia PyCon de marzo de 2013. En 2015, Docker, CoreOS y otras empresas fundaron la **OCI** (*Open Container Initiative*, iniciativa de contenedores abiertos), dentro de la Linux Foundation, para que el formato no dependiera de un producto. Sus tres especificaciones (imágenes, entorno de ejecución y distribución) hacen que una imagen construida con Docker la corran containerd, CRI-O, Podman y Kubernetes.

Los archivos de Docker y Compose del capítulo están en el proyecto, para leer, pero no te pide instalarlos: lo que corres es Node y `curl`. El proyecto se descarga de `https://aaramirez.github.io/devops/pedidos-devops.zip`; la carpeta del capítulo es `cap04_contenedores/`.

## Contenedores frente a máquinas virtuales

La solución clásica al «en mi máquina funciona» fue la **máquina virtual** (*virtual machine*, VM): un programa llamado **hipervisor** (*hypervisor*) reparte el hardware de un servidor entre varias computadoras de mentira, y cada una arranca su propio sistema operativo completo, con su propio **kernel** (el núcleo del sistema operativo, el que maneja la memoria, los procesos y los dispositivos). Funciona, pero cada una carga un sistema operativo entero, que ocupa gigabytes, tarda en arrancar y hay que mantener actualizado.

Un contenedor no trae kernel. Es un proceso más del sistema operativo anfitrión, al que el kernel de Linux le pone anteojeras (solo ve sus propios archivos, procesos y red) y un cinturón (no puede pasarse de cierta memoria o CPU). Arranca lo que tarda en arrancar el programa, porque no hay sistema que bootear, y la imagen lleva solo lo que el programa necesita por encima del kernel.

> **Imagínalo así.** Una máquina virtual es una casa: tiene sus propios cimientos, su techo y su conexión a la red de agua. Un contenedor es un apartamento en un edificio: comparte los cimientos y las tuberías con los vecinos, pero tiene su puerta con llave y su propio medidor. Construir un apartamento es mucho más rápido que una casa; a cambio, si los cimientos fallan, fallan para todos.

*Diagrama: **Máquinas virtuales frente a contenedores.** Dos pilas sobre el mismo hardware. A la izquierda, tres máquinas virtuales sobre un hipervisor: cada una repite el sistema operativo invitado y el kernel invitado (en verde y naranja) antes de llegar a las bibliotecas, Node 22 y el servicio de pedidos. A la derecha, tres contenedores sobre un motor de contenedores y un solo kernel de Linux: cada uno lleva solo sus bibliotecas, Node 22 y el servicio, y para el kernel es un proceso más. Abajo, la nota que explica por qué Docker Desktop necesita una máquina virtual en Windows y en macOS.* ([ver el diagrama](https://aaramirez.github.io/devops/04-contenedores.html#04-diagrama-1))

Esa diferencia tiene tres consecuencias que conviene tener claras:

- **El kernel es del anfitrión.** Un contenedor de Linux necesita un kernel de Linux. En Windows y en macOS, Docker Desktop y Podman crean una máquina virtual pequeña con Linux y corren los contenedores adentro; en Windows también puede ser WSL 2, el subsistema de Windows para Linux.
- **El aislamiento es más delgado.** Entre dos máquinas virtuales está el hipervisor; entre dos contenedores, solo el kernel compartido. Un error del kernel puede dejar que un proceso se escape de su contenedor. Por eso en la nube los contenedores de clientes distintos suelen ir en máquinas virtuales distintas, y existen híbridos como gVisor o Kata Containers, que ponen una capa más entre el contenedor y el kernel.
- **No se elige uno u otro.** En producción, los contenedores corren casi siempre dentro de máquinas virtuales: la VM reparte el hardware del proveedor de nube y los contenedores reparten la VM entre servicios. Eso se verá en el [capítulo 8](https://aaramirez.github.io/devops/08-la-nube.html).

Debajo de `docker` hay dos piezas que reaparecen en Kubernetes. El **motor de contenedores** (*container engine*) es lo que recibe la orden «corre esta imagen»: Docker Engine, Podman o containerd. Debajo de él, un **entorno de ejecución de bajo nivel** (*low-level runtime*), casi siempre **runc**, que Docker donó a la OCI en 2015, es el que le pide al kernel que cree el proceso aislado. Kubernetes habla con containerd o con CRI-O, no con Docker.

## Por dentro: espacios de nombres y cgroups del kernel

Linux no tiene una llamada «crea un contenedor». Tiene dos mecanismos independientes, y un contenedor es un proceso al que se le aplican los dos.

El primero son los **espacios de nombres** (*namespaces*). Un espacio de nombres le da a un grupo de procesos su propia copia de algo que normalmente es de toda la máquina. Hay ocho, según la página de manual `namespaces(7)`:

- **pid**: los números de proceso. Dentro del contenedor, el servicio es el proceso 1.
- **net**: las interfaces, las IP, las rutas y los puertos. Cada contenedor puede usar el 8000 sin chocar.
- **mnt**: los puntos de montaje. La raíz `/` son los archivos de la imagen.
- **uts**: el nombre de la máquina (*hostname*).
- **ipc**: la memoria compartida entre procesos.
- **user**: los usuarios y grupos. Un proceso puede ser root (0) adentro y un usuario sin privilegios afuera.
- **cgroup**: la vista de los cgroups.
- **time**: los relojes de arranque del sistema.

El segundo son los **cgroups** (*control groups*, grupos de control), que entraron en Linux 2.6.24 y tienen una segunda versión, cgroups v2, desde Linux 4.5. Un cgroup agrupa procesos y les pone límites y cuentas: cuánta memoria pueden usar (`memory.max`), cuánta CPU (`cpu.max`) y cuántos procesos pueden crear (`pids.max`), entre otros. Si el servicio se pasa de la memoria, el kernel lo mata (el famoso *OOM kill*, por *out of memory*); si quiere más CPU de la permitida, el kernel lo frena, sin matarlo. Esos límites son los que Kubernetes llama `limits` en el [capítulo 5](https://aaramirez.github.io/devops/05-kubernetes.html).

*Diagrama: **Espacios de nombres y cgroups.** Arriba a la izquierda, dos contenedores sobre el mismo kernel y lo que ve cada uno: `pedidos` ve a `node servidor.mjs` como su proceso 1, su propio nombre, su interfaz con la IP 172.18.0.3 y el puerto 8000, sus archivos en `/app` y el usuario 65532; `base-de-datos` ve a `postgres` como su proceso 1 y su propia IP con el puerto 5432. Debajo, los ocho espacios de nombres y lo que aísla cada uno. A la derecha, el cgroup de `pedidos` con tres límites de ejemplo y lo que usa de cada uno. Abajo, la franja roja: un solo kernel crea los espacios con las llamadas `clone()` y `unshare()` y aplica los límites.* ([ver el diagrama](https://aaramirez.github.io/devops/04-contenedores.html#04-diagrama-2))

El motor aplica además las **capacidades** (*capabilities*), que parten los poderes de root y le quitan al contenedor los que no necesita, y **seccomp**, un filtro de llamadas al sistema. Para los archivos usa un **sistema de archivos de unión** (*union filesystem*), casi siempre **OverlayFS**, que apila las capas de la imagen de solo lectura y pone encima una capa escribible propia de cada contenedor; lo que el contenedor escribe ahí se pierde cuando se borra. Cómo funcionan por dentro del kernel es tema de [Sistemas operativos](https://aaramirez.github.io/sistemas-operativos/temario.html).

### Práctica (en la terminal): Los espacios de nombres y el cgroup de un proceso

Vas a mirar, sin cambiar nada, los espacios de nombres y el cgroup de tu terminal y de un proceso de Node. Solo funciona en Linux (o dentro de WSL en Windows), porque son del kernel de Linux; en Windows y macOS el script del proyecto te explica por qué no hay nada que mirar. Desde la carpeta `pedidos-devops`:

```
# Windows y macOS
node cap04_contenedores/proceso.mjs

# Linux
ls -l /proc/self/ns
cat /proc/self/cgroup
lsns
node cap04_contenedores/proceso.mjs
```

1. En `ls -l /proc/self/ns`, cada línea es un enlace como `net -> 'net:[4026531840]'`. El número entre corchetes identifica el espacio de nombres.
2. En la salida de `proceso.mjs`, mira la ruta del cgroup y los tres límites.

**Qué observar:** todos los procesos de tu sesión comparten los mismos números de espacio de nombres: corren directo en el sistema, no en un contenedor. `cat /proc/self/cgroup` muestra, con cgroups v2, una sola línea que empieza con `0::` seguida de la ruta, por ejemplo dentro de `user.slice`; `proceso.mjs` termina con «No hay pistas de contenedor» y, casi siempre, «sin límite» en memoria y procesos. Dentro de un contenedor, los números serían otros, la ruta del cgroup nombraría al motor (`docker`, `containerd`, `kubepods`) y aparecerían los límites que le pusieron. Los números y las rutas cambian de una máquina a otra.

## Imágenes y capas: el `Dockerfile`

Una imagen no es un solo archivo. Según la especificación de imágenes de la OCI, tiene tres partes:

- las **capas** (*layers*): cada una es un archivo `tar` con los archivos que esa capa agrega o cambia respecto de las de abajo. Para borrar un archivo de una capa inferior, la de arriba lleva una marca especial llamada *whiteout* (un archivo vacío con el prefijo `.wh.`);
- la **configuración** (*config*): un JSON con lo que hace falta para correr la imagen (el comando, las variables de entorno, el usuario, el directorio de trabajo, los puertos) y la lista de capas en orden;
- el **manifiesto** (*manifest*): otro JSON que dice qué configuración y qué capas forman la imagen, cada una con su tamaño y su **digest**.

El digest es la pieza clave. Es el resumen SHA-256 del contenido, escrito como `sha256:` y 64 caracteres hexadecimales. Si cambia un solo byte de una capa, cambia su digest; si dos imágenes tienen una capa idéntica, tienen el mismo digest y se guarda una sola vez. Por eso se dice que las imágenes son **direccionables por contenido** (*content-addressable*): cada pieza se pide por lo que es, no por cómo se llama.

Las capas se escriben con un **Dockerfile**, una receta de texto donde cada línea es una instrucción. `FROM` dice sobre qué imagen se empieza (la **imagen base**); `COPY` trae archivos del **contexto de construcción** (*build context*, la carpeta que se le pasa a `docker build`); `RUN` ejecuta un comando dentro de la imagen a medio construir; y `ENV`, `USER`, `EXPOSE`, `CMD` y las demás solo cambian la configuración. Como dice la documentación de Docker, solo las instrucciones que cambian archivos (`COPY`, `ADD` y `RUN`) crean una capa. Lo que no debe entrar al contexto se excluye con un archivo **`.dockerignore`**, con patrones como los de la terminal.

*Diagrama: **Del Dockerfile a las capas de la imagen.** A la izquierda, las líneas de la etapa final del Dockerfile del capítulo. Cada `COPY` apunta a la capa que crea en la pila del centro, que se lee de abajo arriba: la base distroless de Node 22 (22 capas, 54,7 MB comprimida), la capa de los datos, la de `package.json` y la del servicio, cada una con su digest corto y su tamaño, tal como las da el constructor del proyecto. Arriba, punteada, la configuración: no es una capa sino un JSON aparte. A la derecha, qué pasa si cambias `servidor.mjs`: las dos capas de abajo salen de la caché (en verde) y solo la del servicio se construye (en naranja), con un digest nuevo.* ([ver el diagrama](https://aaramirez.github.io/devops/04-contenedores.html#04-diagrama-3))

### La caché: qué se reconstruye cuando cambias algo

Docker guarda cada capa en una **caché de construcción** (*build cache*) y, en la construcción siguiente, revisa instrucción por instrucción si puede reusar la que ya tiene. Las reglas, según su documentación:

1. Para `COPY` y `ADD`, compara una suma de control del contenido y los permisos de los archivos copiados. **La fecha de modificación no cuenta**: guardar un archivo sin cambiarlo no rompe la caché.
2. Para `RUN`, compara el texto del comando, no su resultado. `RUN apk add curl` sale de la caché aunque haya una versión nueva de curl.
3. **Cuando una instrucción no sale de la caché, ninguna de las siguientes sale.** Cada capa se apoya en la de abajo, así que todo lo que viene después se rehace.

La tercera regla es la que define cómo se ordena un Dockerfile: **lo que casi nunca cambia, arriba; lo que cambia en cada versión, abajo**. En el servicio de pedidos, los datos de ejemplo casi no cambian, `package.json` cambia en cada versión (el número) y `servidor.mjs` cambia en cada función nueva. Con dependencias, el patrón clásico es copiar `package.json` y su archivo de bloqueo, instalar, y solo después copiar el código.

> **Laboratorio interactivo: Construye una imagen capa por capa: cambia una línea del Dockerfile y mira qué capas se reconstruyen**
>
> Elige qué cambias (`servidor.mjs`, su prueba, los datos, `package.json`, la versión o la base) y el orden de los `COPY`, y mira en cada línea del Dockerfile si la capa sale de la caché o se construye, con su digest y su tamaño. Abajo, cuántas capas hay que subir al registro y si Docker vuelve a correr las pruebas.
>
> Las capas, los tamaños y los digests son los que da el constructor didáctico del proyecto (`cap04_contenedores/construir.mjs`) con el Dockerfile del capítulo. El constructor no ejecuta RUN: aquí se marca cuándo Docker lo volvería a correr.
>
> Se usa en la página: https://aaramirez.github.io/devops/04-contenedores.html#04-lab-1

### Práctica (en la terminal): El constructor didáctico: capas, digests y caché

Vas a construir la imagen del servicio con el constructor del proyecto, que lee el mismo `Dockerfile` del capítulo, arma cada capa como un `tar` con su digest SHA-256 y aplica las reglas de la caché. No usa Docker: solo Node. No ejecuta `RUN` ni descarga la imagen base; lo avisa al final. Desde la carpeta `pedidos-devops`:

```
# Windows (PowerShell)
node cap04_contenedores/construir.mjs
node cap04_contenedores/construir.mjs
node cap04_contenedores/construir.mjs --cambiar servicio/servidor.mjs
node cap04_contenedores/construir.mjs --arg VERSION=1.5.0
Get-Content cap04_contenedores/dist/oci/index.json
tar -tvf (Get-ChildItem cap04_contenedores/dist/oci/blobs/sha256 | Sort-Object Length -Descending)[0].FullName

# macOS y Linux
node cap04_contenedores/construir.mjs
node cap04_contenedores/construir.mjs
node cap04_contenedores/construir.mjs --cambiar servicio/servidor.mjs
node cap04_contenedores/construir.mjs --arg VERSION=1.5.0
cat cap04_contenedores/dist/oci/index.json
tar -tvf "$(ls -S cap04_contenedores/dist/oci/blobs/sha256/* | head -1)"
```

1. Compara la primera construcción con la segunda: los estados y el digest del manifiesto.
2. La tercera simula una línea más al final de `servidor.mjs`, sin tocar el archivo.
3. En `index.json`, busca la etiqueta; la última línea lista el contenido de la capa más grande.

**Qué observar:** la primera construcción crea tres capas en la etapa final, `8537ac4eb4d1` (los datos, 6,1 kB), `58c18aa76b8b` (`package.json`, 3,1 kB) y `cea217a2c5e8` (el servicio, 21,5 kB), y termina con el manifiesto `sha256:5026c09a22df…`; las nueve instrucciones restantes no crean capa. La segunda sale entera `DE LA CACHÉ`, con el mismo manifiesto: misma entrada, misma imagen. La tercera reconstruye solo la capa del servicio, que pasa a `d22da9ff0b41`. Con `VERSION=1.5.0` no se construye ninguna capa: cambian la configuración y el manifiesto, y `index.json` dice `"org.opencontainers.image.ref.name": "1.5.0"`. El `tar -tvf` muestra `app/`, `app/servicio/` y `app/servicio/servidor.mjs`, con dueño 0/0 y la fecha del 1 de enero de 1970 (o el 31 de diciembre de 1969, según tu zona horaria): el constructor fija la fecha para que el mismo contenido dé siempre el mismo digest. Los digests son los de la máquina donde se escribió el curso; Docker daría otros, porque arma el tar con otros detalles y comprime las capas. `node cap04_contenedores/construir.mjs --limpiar` borra lo generado.

## Construcción en varias etapas e imágenes mínimas

El Dockerfile de un servicio tiene dos trabajos que se estorban. Para construir y probar hacen falta herramientas: npm, una shell, a veces un compilador. Para correr en producción, no: cada herramienta de más es tamaño que viaja por la red y software que puede tener una vulnerabilidad. La **construcción en varias etapas** (*multi-stage build*) los separa: el Dockerfile tiene varios `FROM`, cada uno empieza una etapa con nombre, y la última copia de las anteriores solo lo que necesita con `COPY --from`.

Este es el Dockerfile del servicio de pedidos, en `cap04_contenedores/Dockerfile`, sin sus comentarios:

```
# syntax=docker/dockerfile:1
FROM node:22.23.5-alpine3.25@sha256:4e5e4d771c83a7427bf92fa7706b43a3bb0e0374ff2583319a4af2e46e05e694 AS pruebas
WORKDIR /app
COPY datos/ datos/
COPY package.json ./
COPY servicio/ servicio/
RUN ["node", "--test", "servicio/**/*.test.mjs"]

FROM gcr.io/distroless/nodejs22-debian13:nonroot@sha256:c73ddeb03e1dc2d579aa111c83d6699c6b8b487e35c0c631d4a3a20229fc25ee AS final
WORKDIR /app
COPY --from=pruebas /app/datos/ datos/
COPY --from=pruebas /app/package.json ./
COPY --from=pruebas /app/servicio/servidor.mjs servicio/
ARG VERSION=1.4.0
LABEL org.opencontainers.image.title="pedidos" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.source="https://git.tienda.ejemplo.com/plataforma/pedidos"
ENV VERSION=${VERSION} HOST=0.0.0.0 PUERTO=8000 NODE_ENV=production
USER 65532:65532
EXPOSE 8000
HEALTHCHECK --interval=10s --timeout=2s --start-period=5s --retries=3 \
  CMD ["/nodejs/bin/node", "-e", "fetch('http://127.0.0.1:8000/salud/lista').then(r => process.exit(r.ok ? 0 : 1), () => process.exit(1))"]
ENTRYPOINT ["/nodejs/bin/node"]
CMD ["servicio/servidor.mjs"]
```

Cada decisión tiene su porqué:

- **La etapa `pruebas` corre las pruebas.** Si una falla, `docker build` se detiene y no sale ninguna imagen.
- **La etapa `final` copia tres archivos**: los datos, `package.json` (de ahí lee el servicio su versión por omisión) y `servidor.mjs`.
- **La base va fijada por etiqueta y por digest.** La documentación de Docker lo recomienda: una etiqueta como `22-alpine` puede apuntar mañana a otra imagen, y el digest no. La etiqueta queda para que una persona sepa qué es; el digest es lo que manda. Para no quedarse con una base vieja y vulnerable, herramientas como Dependabot o Renovate (ejemplos del mercado) proponen el cambio de digest como un pull request más.
- **`HOST=0.0.0.0`.** El servicio escucha por omisión en `127.0.0.1`, que dentro del contenedor es el propio contenedor: nadie de afuera podría llegar. Lo documenta el encabezado de `servicio/servidor.mjs`.
- **`USER 65532:65532`.** El usuario sin privilegios de las imágenes distroless, escrito con número para que se vea que no es root (0). Los archivos quedan con dueño root: el proceso los lee pero no puede cambiarlos.
- **`HEALTHCHECK`.** Docker y Compose lo usan para saber si el contenedor está sano, preguntando a `/salud/lista`. Como no hay `curl` ni shell, el chequeo lo hace Node. Kubernetes no lo usa: allá se declaran las *probes* en el manifiesto.
- **`ARG` y `ENV` van al final.** Cambiar la versión (`--build-arg VERSION=1.5.0`) no rehace ninguna capa, como viste en la práctica.

El archivo `Dockerfile.dockerignore`, al lado del Dockerfile, deja fuera del contexto las carpetas de los capítulos, la documentación, `.git`, `node_modules`, los `.env` y las claves. Docker lo toma porque se llama como el Dockerfile más `.dockerignore`; si no existiera, usaría un `.dockerignore` en la raíz del contexto.

*Diagrama: **Construcción en dos etapas.** A la izquierda, la etapa `pruebas`, sobre `node:22.23.5-alpine3.25`: shell, npm, 19 paquetes del sistema y el usuario root; tiene los datos, `package.json`, `servidor.mjs` y `servidor.test.mjs`, y en verde el `RUN node --test`, que detiene todo si una prueba falla. Una flecha gruesa, `COPY --from=pruebas`, lleva solo tres archivos a la derecha, a la etapa `final`, sobre distroless: sin shell, sin npm, 14 paquetes y el usuario 65532. Abajo, lo que se publica: solo la etapa final, la base más 30,7 kB propios.* ([ver el diagrama](https://aaramirez.github.io/devops/04-contenedores.html#04-diagrama-4))

### Qué imagen base elegir

Las imágenes oficiales de Node en Docker Hub vienen en varias variantes, y la diferencia es todo lo que traen debajo de Node:

- **`node:22`**: Debian completo, con compiladores y cabeceras para construir paquetes nativos. Enorme para producción.
- **`node:22-slim`**: Debian sin lo que sobra para construir.
- **`node:22-alpine`**: Alpine Linux, una distribución mínima que usa **musl** en lugar de **glibc** como biblioteca estándar de C. Casi siempre funciona igual, pero algunos módulos nativos de Node se compilan distinto.
- **distroless** (`gcr.io/distroless/nodejs22-debian13`): las imágenes «sin distribución» de Google, con Node y lo mínimo para que corra: sin shell, sin gestor de paquetes y sin npm. La variante `nonroot` corre con el usuario 65532. La contra: no hay shell para entrar a mirar; para eso existe la variante `debug`.
- **`scratch`**: la imagen vacía. Sirve para programas que se compilan en un solo binario sin dependencias, como los de Go o Rust; Node no es uno de ellos.

> **Laboratorio interactivo: Imagen completa frente a imagen mínima: tamaño, tiempo de descarga y vulnerabilidades**
>
> Elige la imagen base (`node:22`, `node:22-slim`, `node:22-alpine` o distroless) y mueve el ancho de banda de cada nodo y cuántos nodos la descargan a la vez en un despliegue. Mira el tamaño comprimido de las cuatro, el tiempo de descarga, el tráfico total, el tamaño en disco y lo que un escáner tendría que revisar: paquetes del sistema, shell, npm y el usuario por omisión.
>
> Datos medidos el 05-12-2026 en los registros públicos, para `linux/amd64`: tamaño comprimido según el manifiesto, tamaño al descomprimir las capas y paquetes del sistema contados en su base de datos de paquetes (dpkg o apk). El tiempo de descarga es un cálculo (tamaño entre ancho de banda), sin contar la descompresión. Las vulnerabilidades conocidas cambian cada día: aquí se muestra cuánto software trae cada imagen, que es lo que un escáner revisa.
>
> Se usa en la página: https://aaramirez.github.io/devops/04-contenedores.html#04-lab-2

El tamaño importa porque cada nodo sin la imagen la descarga antes de arrancar, justo cuando se escala por una carga alta. Pero importa más lo que no se ve: cada paquete del sistema es software que puede tener una **vulnerabilidad conocida** (*CVE*, por *Common Vulnerabilities and Exposures*, el catálogo público de fallas). Un **escáner de imágenes** (*image scanner*) compara los paquetes de cada capa con las bases de datos de vulnerabilidades; Trivy, Grype y Docker Scout son ejemplos del mercado, y el pipeline del [capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html) es el lugar para correrlo. El resultado cambia cada día aunque la imagen no cambie, porque se publican fallas nuevas; por eso el laboratorio muestra lo que no cambia: cuánto software trae cada imagen.

## Registros de imágenes y etiquetas

Una imagen construida en la computadora de Gonzalo no sirve en producción hasta que está en un **registro** (*registry*): un servidor que guarda imágenes y las entrega por HTTP con la API de la especificación de distribución de la OCI. Docker Hub es el público por omisión; GitHub Container Registry, los de los proveedores de nube y Harbor son otros ejemplos. Tienda Ejemplo tiene el suyo, y el nombre completo de la imagen dice dónde está:

```
registro.tienda.ejemplo.com / plataforma/pedidos : 1.5.0
        registro                repositorio      etiqueta
```

El **repositorio** (*repository*) agrupa las versiones de una imagen, y la **etiqueta** (*tag*) es un nombre legible que apunta a un manifiesto. Una etiqueta es como una rama de Git del [capítulo 2](https://aaramirez.github.io/devops/02-git.html): un puntero que se puede mover. `node:22-alpine` apuntaba el 05-12-2026 a un manifiesto creado el día anterior; dentro de un mes apuntará a otro, con las correcciones de seguridad del momento. El digest, en cambio, es como el hash de un commit: identifica un contenido exacto para siempre. Por eso en producción se despliega por digest (`pedidos@sha256:…`), aunque se hable por etiqueta.

Una etiqueta puede apuntar a un **índice de imágenes** (*image index*), una lista con un manifiesto por plataforma: `linux/amd64` para los procesadores x86 de 64 bits, `linux/arm64` para los ARM, y otros. El cliente elige el de su máquina.

*Diagrama: **Cómo se descarga una imagen de un registro.** Tres participantes: el cliente (Docker, containerd o `curl`), el servicio de tokens de Docker Hub y el registro. ① y ② piden y reciben un token de lectura, sin cuenta. ③ y ④ piden la etiqueta `22-alpine` y reciben el índice, con un manifiesto por plataforma. ⑤ y ⑥ piden el de `linux/amd64` por su digest y reciben el manifiesto: la configuración y cuatro capas. ⑦ y ⑧ traen la configuración; ⑨ y ⑩, cada capa que falta, comprimida con gzip. A la derecha, las dos fases: del nombre al digest (puede cambiar) y del digest al contenido (nunca cambia).* ([ver el diagrama](https://aaramirez.github.io/devops/04-contenedores.html#04-diagrama-5))

De ahí sale el patrón del capítulo. La imagen se construye **una sola vez**, en el pipeline, y se identifica por su digest. Pruebas, preproducción y producción reciben ese mismo digest, nunca una imagen reconstruida «igual», que podría traer otra base u otra dependencia. Lo que cambia entre ambientes es la configuración que se le pasa al arrancar (variables de entorno, secretos), no la imagen. Promover la imagen entre ambientes, y firmarla para saber que nadie la cambió en el camino, es tema del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html); los ataques que eso frena están en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

### Práctica (en la terminal): Leer una imagen pública desde su registro, sin Docker ni cuenta

Vas a recorrer con `curl` los pasos de la figura: pedir un token anónimo, leer el índice de `node:22-alpine`, el manifiesto de `linux/amd64` y su configuración. Node solo se usa para sacar campos del JSON. Hazlo en una carpeta nueva (se crean tres archivos JSON). Son ocho peticiones de lectura a Docker Hub, que limita las descargas de quien no inicia sesión: no lo repitas en un bucle.

```
# Windows (PowerShell)
$token = (Invoke-RestMethod "https://auth.docker.io/token?service=registry.docker.io&scope=repository:library/node:pull").token
curl.exe -s -o indice.json -H "Authorization: Bearer $token" -H "Accept: application/vnd.oci.image.index.v1+json" https://registry-1.docker.io/v2/library/node/manifests/22-alpine
node -p "JSON.parse(require('fs').readFileSync('indice.json')).manifests.map(m => m.platform.os + '/' + m.platform.architecture + ' ' + m.digest).join('\n')"
$digest = node -p "JSON.parse(require('fs').readFileSync('indice.json')).manifests.find(m => m.platform.architecture === 'amd64').digest"
curl.exe -s -o manifiesto.json -H "Authorization: Bearer $token" -H "Accept: application/vnd.oci.image.manifest.v1+json" "https://registry-1.docker.io/v2/library/node/manifests/$digest"
node -p "JSON.parse(require('fs').readFileSync('manifiesto.json')).layers.map(l => (l.size / 1e6).toFixed(1) + ' MB  ' + l.mediaType + '  ' + l.digest.slice(0, 19)).join('\n')"
$config = node -p "JSON.parse(require('fs').readFileSync('manifiesto.json')).config.digest"
curl.exe -s -L -o config.json -H "Authorization: Bearer $token" "https://registry-1.docker.io/v2/library/node/blobs/$config"
node -p "const c = JSON.parse(require('fs').readFileSync('config.json')); [c.config.Env.join('\n'), c.history.map(h => (h.empty_layer ? '     ' : 'CAPA ') + h.created_by.slice(0, 70)).join('\n')].join('\n')"
curl.exe -s -I -H "Authorization: Bearer $token" -H "Accept: application/vnd.oci.image.index.v1+json" https://registry-1.docker.io/v2/library/node/manifests/22-alpine | Select-String ratelimit

# macOS y Linux
TOKEN=$(curl -s "https://auth.docker.io/token?service=registry.docker.io&scope=repository:library/node:pull" | sed -E 's/.*"token":"([^"]+)".*/\1/')
curl -s -o indice.json -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.oci.image.index.v1+json" https://registry-1.docker.io/v2/library/node/manifests/22-alpine
node -p "JSON.parse(require('fs').readFileSync('indice.json')).manifests.map(m => m.platform.os + '/' + m.platform.architecture + ' ' + m.digest).join('\n')"
DIGEST=$(node -p "JSON.parse(require('fs').readFileSync('indice.json')).manifests.find(m => m.platform.architecture === 'amd64').digest")
curl -s -o manifiesto.json -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.oci.image.manifest.v1+json" "https://registry-1.docker.io/v2/library/node/manifests/$DIGEST"
node -p "JSON.parse(require('fs').readFileSync('manifiesto.json')).layers.map(l => (l.size / 1e6).toFixed(1) + ' MB  ' + l.mediaType + '  ' + l.digest.slice(0, 19)).join('\n')"
CONFIG=$(node -p "JSON.parse(require('fs').readFileSync('manifiesto.json')).config.digest")
curl -s -L -o config.json -H "Authorization: Bearer $TOKEN" "https://registry-1.docker.io/v2/library/node/blobs/$CONFIG"
node -p "const c = JSON.parse(require('fs').readFileSync('config.json')); [c.config.Env.join('\n'), c.history.map(h => (h.empty_layer ? '     ' : 'CAPA ') + h.created_by.slice(0, 70)).join('\n')].join('\n')"
curl -s -I -H "Authorization: Bearer $TOKEN" -H "Accept: application/vnd.oci.image.index.v1+json" https://registry-1.docker.io/v2/library/node/manifests/22-alpine | grep -i ratelimit
```

1. En el índice, cuenta las plataformas. Las líneas `unknown/unknown` son atestaciones sobre cómo se construyó cada imagen.
2. En la configuración, compara las líneas `CAPA` con las demás: son las instrucciones del Dockerfile de la imagen oficial.

**Qué observar:** el 05-12-2026, el índice tenía cinco plataformas (`linux/amd64`, dos `linux/arm`, `linux/arm64` y `linux/s390x`), cada una con su atestación, y el manifiesto de `amd64` era `sha256:6a0bf90f6153…`, con cuatro capas `application/vnd.oci.image.layer.v1.tar+gzip` de 3,9, 56,3, 1,3 y 0,0 MB: unos 61,4 MB en total. La configuración decía `NODE_VERSION=22.23.5` y su historia tenía cuatro líneas `CAPA` (un `ADD` con el sistema de archivos de Alpine 3.25, dos `RUN` y un `COPY`), entre instrucciones que no crean capa como `ENV` y `CMD`: la misma regla de tu constructor. La última línea muestra cuántas descargas te quedan; la documentación de Docker Hub fija el límite de quien no inicia sesión por dirección IP. Los digests y los tamaños que veas serán otros cuando se publique una versión nueva de la imagen: eso es una etiqueta que se mueve.

## Docker Compose: el servicio con su base de datos en una línea

El servicio de pedidos de producción no vive solo: guarda los pedidos en una base de datos. En el proyecto de este curso los guarda en memoria, para no pedirte una base; en «Backend y APIs» la base es SQLite, y el [capítulo 9 de ese curso](https://aaramirez.github.io/backend/09-persistencia.html) recuerda que en producción sería PostgreSQL, en otra máquina. Para que Diego desarrolle con algo parecido a producción, haría falta levantar dos contenedores, una red entre ellos, un lugar donde la base guarde sus datos y la clave de la base, en el orden correcto.

**Docker Compose** los describe en un archivo, `compose.yaml`, y los levanta con una línea: `docker compose up`. El archivo sigue la **especificación de Compose** (*Compose Specification*), abierta. Este es el del capítulo, en `cap04_contenedores/compose.yaml`, resumido:

```
name: tienda
services:
  pedidos:
    build:
      context: ..
      dockerfile: cap04_contenedores/Dockerfile
      args:
        VERSION: "1.5.0"
    image: registro.tienda.ejemplo.com/plataforma/pedidos:1.5.0
    ports:
      - "8000:8000"
    secrets:
      - clave-db
    depends_on:
      base-de-datos:
        condition: service_healthy
    read_only: true
  base-de-datos:
    image: postgres:18.7-alpine3.24@sha256:0115267ab5a509022df9319c77be365cef335adb71556c75f60f5360ee247e71
    environment:
      POSTGRES_USER: pedidos
      POSTGRES_DB: pedidos
      POSTGRES_PASSWORD_FILE: /run/secrets/clave-db
    secrets:
      - clave-db
    volumes:
      - datos-pedidos:/var/lib/postgresql
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "pedidos", "-d", "pedidos"]
      interval: 5s
      retries: 10
volumes:
  datos-pedidos:
secrets:
  clave-db:
    file: ./clave-db.ejemplo.txt
```

Cada bloque responde a uno de los problemas de arriba:

- **`services`**: `pedidos` se construye desde el Dockerfile del capítulo; `base-de-datos` usa la imagen oficial de PostgreSQL, fijada por digest.
- **La red**: Compose crea una red para el proyecto, `tienda_default`, y cada servicio se encuentra por su nombre. Desde `pedidos`, la base está en `base-de-datos:5432`, gracias al DNS interno de esa red.
- **`ports`**: `"8000:8000"` publica el puerto 8000 del contenedor en el 8000 de tu máquina. La base no tiene `ports`: solo se alcanza desde la red interna, no desde afuera.
- **`volumes`**: un **volumen** (*volume*) es almacenamiento que vive fuera del contenedor. Los datos de PostgreSQL sobreviven a borrar y recrear el contenedor, que por diseño es desechable.
- **`secrets`**: la clave de la base se lee de un archivo y aparece dentro de cada contenedor en `/run/secrets/clave-db`, en lugar de ir escrita en una variable de entorno, que cualquiera ve con `docker inspect`. La imagen de PostgreSQL acepta `POSTGRES_PASSWORD_FILE` justamente para eso. El archivo del proyecto es de ejemplo; en serio, la clave vendría de un gestor de secretos, como se verá en el [capítulo 5](https://aaramirez.github.io/devops/05-kubernetes.html).
- **`depends_on` con `condition: service_healthy`**: `pedidos` no arranca cuando la base arranca, sino cuando su chequeo de salud (`pg_isready`) dice que acepta conexiones. Sin la condición, Compose solo esperaría a que el contenedor existiera.
- **`read_only: true`**: el sistema de archivos del contenedor de `pedidos` no se puede escribir. Un atacante no podría dejar nada ahí.

El archivo no lleva la línea `version:` que aparece en muchos ejemplos viejos: la especificación de Compose la declara obsoleta, y Compose solo avisa si la encuentra. Las variables `BASE_URL` y `BASE_CLAVE_ARCHIVO` del archivo completo son las que leería el servicio con base de datos; el del proyecto no las usa todavía.

*Diagrama: **Lo que levanta `docker compose up`.** Afuera, tu navegador llega a `localhost:8000`, que Compose publica hacia el contenedor `pedidos`. Dentro del proyecto `tienda`, la red interna punteada con los dos servicios: `pedidos` (construido desde el Dockerfile, de solo lectura, que espera a la base sana) y `base-de-datos` (PostgreSQL 18.7, sin puertos publicados), unidos por la flecha `base-de-datos:5432` del DNS interno. Debajo, el volumen `datos-pedidos` de la base y el secreto `clave-db`, que llega a los dos contenedores en `/run/secrets/clave-db`. Abajo, el orden de arranque en cuatro pasos: red y volumen, base de datos, espera hasta «healthy», y recién entonces `pedidos`.* ([ver el diagrama](https://aaramirez.github.io/devops/04-contenedores.html#04-diagrama-6))

Compose brilla en la computadora del desarrollador y en el pipeline, donde levanta las dependencias para las pruebas de integración (la idea de Testcontainers del [capítulo 24 de Backend y APIs](https://aaramirez.github.io/backend/24-pruebas-del-backend.html)). Para producción le falta repartir contenedores entre varias máquinas, reemplazar una que se cae y desplegar de a poco. Eso lo hace un orquestador, y es el tema del [capítulo 5](https://aaramirez.github.io/devops/05-kubernetes.html).

> **En la práctica.** **Las reglas de las imágenes en Tienda Ejemplo.** Gonzalo escribió una página corta que todos los servicios siguen. Una imagen por servicio, construida una sola vez en el pipeline, después de las pruebas; nadie construye imágenes de producción en su computadora. Construcción en varias etapas, con la imagen final mínima, sin shell si se puede y nunca como root. Bases fijadas por digest, con un bot que propone actualizarlas cada semana y un escáner que corre en cada pull request y cada noche, porque las vulnerabilidades nuevas aparecen aunque la imagen no cambie. Etiquetas con la versión SemVer y el commit (`1.5.0` y `1.5.0-3f9a2c1`), nunca `latest` en producción; el despliegue usa el digest. Un `.dockerignore` revisado en el pull request como cualquier otro archivo, y ningún secreto dentro de una imagen: los secretos llegan al arrancar. Y Compose para desarrollar y para las pruebas de integración, no para producción.

## Lo que te llevas

**Imágenes inmutables: se construyen una vez y se promueven sin cambios entre ambientes.** Un contenedor es un proceso del kernel anfitrión con anteojeras y cinturón: los espacios de nombres deciden qué ve (procesos, red, archivos, nombre, usuarios) y los cgroups, cuánto puede usar. No trae kernel, por eso arranca rápido y en Windows y macOS necesita una máquina virtual con Linux. Lo que se entrega es la imagen: capas `tar` apiladas, una configuración y un manifiesto, cada pieza con su digest SHA-256. Solo `COPY`, `ADD` y `RUN` crean capas, y la caché las reusa hasta la primera instrucción que cambia; desde ahí, todo se rehace, por eso lo estable va arriba. La construcción en varias etapas prueba en una imagen con herramientas y publica otra mínima, sin shell, sin npm y sin root, con la base fijada por digest. El registro guarda las imágenes; la etiqueta es un puntero que se mueve y el digest, un contenido que no cambia. Compose levanta el servicio con su base, su red, su volumen y su secreto en una línea, para desarrollar. En el capítulo siguiente, esa misma imagen corre en un clúster que mantiene tres réplicas vivas aunque se caiga una máquina.

## Pruébate

### Pruébate

- **¿Por qué un contenedor de Linux no corre directo sobre Windows o macOS?**
  Respuesta: Porque no trae kernel: es un proceso del kernel anfitrión, y necesita uno de Linux. Docker Desktop y Podman crean una máquina virtual con Linux (en Windows puede ser WSL 2) y corren ahí los contenedores.
- **¿Qué diferencia hay entre un espacio de nombres y un cgroup?**
  Respuesta: El espacio de nombres decide qué ve el proceso (sus procesos, su red, sus archivos, su nombre); el cgroup decide cuánto puede usar (memoria, CPU, cantidad de procesos). Un contenedor usa los dos.
- **En el Dockerfile del capítulo, cambias solo `servidor.test.mjs`. ¿Cambia la imagen que se publica?**
  Respuesta: No. Se rehace la capa de la etapa de pruebas y Docker vuelve a correr las pruebas, pero la etapa final copia solo `servidor.mjs`, los datos y `package.json`: sus tres capas salen de la caché y el manifiesto es el mismo.
- **¿Por qué `ARG VERSION` y `ENV` van después de los `COPY`?**
  Respuesta: Porque cuando una instrucción no sale de la caché, ninguna de las siguientes sale. Si la versión estuviera arriba, cambiarla reharía todas las capas; abajo, solo cambia la configuración.
- **¿Por qué la imagen se despliega por digest y no por etiqueta?**
  Respuesta: Porque la etiqueta es un puntero que se puede mover (alguien puede volver a publicar `1.5.0` o la base puede cambiar), y el digest es el SHA-256 del contenido: garantiza que pruebas y producción corren exactamente la misma imagen.
- **¿Qué hace `condition: service_healthy` en Compose y qué pasaría sin ella?**
  Respuesta: Hace que `pedidos` espere a que el chequeo de salud de la base diga que acepta conexiones. Sin ella, Compose solo espera a que el contenedor de la base exista, y el servicio podría arrancar antes de que la base responda.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es OverlayFS y cómo resuelve que un contenedor «cambie» un archivo de una capa de solo lectura?
   Pista: busca «OverlayFS copy-up lowerdir upperdir».
2. ¿Qué son las capacidades de Linux (*capabilities*) y cuáles quita Docker por omisión a un contenedor?
   Pista: busca «capabilities(7)» y «Docker default capabilities».
3. ¿Qué diferencia hay entre gzip y zstd para comprimir las capas de una imagen, y qué registros aceptan zstd?
   Pista: busca «OCI image layer zstd».
4. ¿Qué es un contenedor *rootless* y cómo usa el espacio de nombres de usuario para correr sin root en el anfitrión?
   Pista: busca «rootless containers user namespaces».
5. ¿Qué es una atestación de una imagen (las entradas `unknown/unknown` del índice) y qué información trae?
   Pista: busca «Docker build attestations provenance SBOM».

## Para saber más

### Para saber más

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/) · todas las instrucciones del Dockerfile, en inglés
- [Build cache invalidation](https://docs.docker.com/build/cache/invalidation/) · las reglas exactas de la caché de construcción, en inglés
- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/) · la construcción en varias etapas, en inglés
- [OCI Image Format Specification](https://github.com/opencontainers/image-spec/blob/main/spec.md) · capas, configuración, manifiesto e índice, en inglés
- [Compose Specification](https://github.com/compose-spec/compose-spec/blob/main/spec.md) · la especificación de Compose, en inglés
- [namespaces(7)](https://man7.org/linux/man-pages/man7/namespaces.7.html) · los espacios de nombres de Linux, en inglés
