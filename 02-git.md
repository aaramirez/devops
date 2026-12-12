---
titulo: "Git a fondo"
curso: "DevOps"
posicion: "Capítulo 02 de 12"
url: https://aaramirez.github.io/devops/02-git.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Git a fondo

*Todo cambio que llega a producción empieza como un commit. Diego Paz ya escribió el filtro por canal de la versión 1.5.0, pero antes de que Gonzalo Zambrano lo lleve por el pipeline hay que entender qué guardó Git, por qué una rama no cuesta nada, qué pasa cuando dos ramas tocan la misma línea y cómo sale la versión 1.5.0 de los mensajes de los commits. Este capítulo abre la carpeta .git por dentro, compara la fusión con el rebase, resuelve un conflicto de verdad, elige un modelo de ramas, calcula versiones con Conventional Commits y SemVer, sigue una pull request y deshace errores con revert, reset y reflog.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/02-git.html.

## Cómo guarda Git: objetos, árboles, commits y referencias

Es martes 1 de diciembre de 2026 y Diego Paz, el desarrollador del servicio de pedidos de Tienda Ejemplo, acaba de terminar el filtro `?canal=web|app` que piden el panel de Olga Montoya y la app de Esteban Arango. Funciona en su computadora. Gonzalo Zambrano, el ingeniero de plataforma que lleva ese servicio hasta producción, le pide una sola cosa antes de empezar: que el cambio esté en Git, en una rama, con un mensaje que diga qué es. Desde ahí arranca todo lo que viene en el curso: el pipeline del [capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html), la imagen del [capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html) y el despliegue del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html). Si el commit está mal hecho, todo lo que sigue hereda el problema.

> **Imagínalo así.** Git se parece a un álbum de fotos de tu proyecto más que a un registro de cambios. Cada commit es una foto completa de todos los archivos en un momento, con una nota al pie y una flecha a la foto anterior. Si un archivo no cambió, la foto nueva no guarda otra copia: señala la que ya estaba. Y las ramas son pósits pegados en una foto, que dicen «aquí va main» o «aquí va el trabajo de Diego».

Git nació en 2005, escrito por Linus Torvalds y la comunidad del núcleo de Linux, y es **distribuido** (*distributed*): cada copia del repositorio tiene la historia completa. Por eso puedes hacer commits sin red, y por eso el servidor de la empresa es un repositorio más, el que el equipo acordó como referencia.

Por dentro, Git es una base de datos muy simple de **objetos** (*objects*), guardados en `.git/objects`. Hay cuatro tipos:

- un **blob** (*binary large object*, objeto binario grande) guarda el contenido de un archivo, sin su nombre;
- un **árbol** (*tree*) es una carpeta: una lista de nombres, cada uno con su modo y el objeto que le corresponde (un blob u otro árbol);
- un **commit** apunta a un árbol, el del proyecto completo, y guarda el autor, la fecha, el mensaje y el commit o los commits **padre** (*parent*) de los que viene;
- una **etiqueta anotada** (*annotated tag*) apunta a un commit con un nombre fijo, como `v1.4.0`, quién la puso y un mensaje.

El nombre de cada objeto es el **hash** de su contenido: una huella de 40 caracteres hexadecimales calculada con SHA-1. Si cambia una letra del archivo, cambia el hash del blob; entonces cambia el árbol que lo lista, el árbol de arriba y el commit. Por eso un hash de commit identifica la historia entera hasta ese punto, y por eso no se puede alterar un commit viejo sin que todos los hashes que vienen después cambien. A esto se le llama almacenamiento **direccionado por contenido** (*content-addressable storage*). Git ya puede usar SHA-256 (`git init --object-format=sha256`), y la lista de cambios previstos para Git 3.0 lo vuelve el formato por omisión, aunque esa versión todavía no tiene fecha.

Lo que no es un objeto es una **referencia** (*reference*, o *ref*): un archivo pequeño con un nombre legible que contiene un hash. `refs/heads/main` es la rama `main`; `refs/tags/v1.4.0`, la etiqueta. Y `HEAD` es la referencia especial que dice dónde estás: casi siempre no contiene un hash sino el nombre de una rama, `ref: refs/heads/main`.

Entre tus archivos y la base de objetos hay un paso intermedio. Git distingue tres lugares: el **directorio de trabajo** (*working directory*), los archivos que ves y editas; el **índice** (*index* o *staging area*, área de preparación), la lista de lo que irá en el próximo commit; y el **repositorio**, la carpeta `.git`. `git add` guarda el contenido del archivo como blob y lo anota en el índice; `git commit` arma los árboles a partir del índice, crea el objeto commit y mueve la rama actual para que apunte a él.

*Diagrama: **Los objetos de Git y las referencias, en el repositorio de práctica.** A la derecha, las referencias: `HEAD` contiene `ref: refs/heads/main`, y la rama `main` contiene el hash `17682ad…`; la etiqueta `v1.4.0` apunta a un objeto etiqueta. En el centro, el commit `17682ad`, con su árbol `b9c3671`, sus dos padres (`35349fb` y `b4478dd`, porque es una fusión), el autor y el mensaje. A la izquierda, el árbol raíz lista `README.md` (un blob) y `src` (otro árbol), y el árbol `src` lista `pedidos.mjs` (el blob `5ff2825`). Abajo, en gris, los tres lugares: directorio de trabajo, índice y repositorio, con `git add` y `git commit` entre ellos.* ([ver el diagrama](https://aaramirez.github.io/devops/02-git.html#02-diagrama-1))

El proyecto del curso trae un guion que arma, en una carpeta temporal, un repositorio de práctica con la historia de este capítulo. Como el autor, el correo y las fechas son fijos, **sus hashes son los mismos en tu máquina que en la del libro**: el nombre de un objeto depende solo de su contenido.

### Práctica (en la terminal): Mira los objetos de Git por dentro

Vas a crear el repositorio de práctica y a leer sus objetos con `git cat-file`, que muestra el tipo (`-t`) o el contenido (`-p`) de cualquier objeto. Necesitas Node 22.18 o más nuevo y Git; si ya tienes la carpeta `pedidos-devops`, empieza en la cuarta línea. El guion no toca tu configuración global de Git: crea una carpeta nueva fuera de cualquier repositorio y guarda su ruta en una variable.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
tar -xf pedidos-devops.zip
cd pedidos-devops
$repo = node cap02_git/armar-repo.mjs
git -C $repo log --oneline --graph --decorate --all
git -C $repo cat-file -p main
git -C $repo cat-file -p "main^{tree}"
git -C $repo cat-file -p "main:src"
git -C $repo cat-file -p v1.4.0
Get-Content "$repo/.git/HEAD"

# macOS y Linux
curl -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
unzip pedidos-devops.zip
cd pedidos-devops
repo=$(node cap02_git/armar-repo.mjs)
git -C "$repo" log --oneline --graph --decorate --all
git -C "$repo" cat-file -p main
git -C "$repo" cat-file -p "main^{tree}"
git -C "$repo" cat-file -p "main:src"
git -C "$repo" cat-file -p v1.4.0
cat "$repo/.git/HEAD"
```

1. En el grafo, encuentra la etiqueta `v1.4.0`, la fusión de `fix/limite-maximo` y la rama `feat/filtro-canal`, que sale de la 1.4.0 por otro camino.
2. En la salida de `cat-file -p main`, cuenta las líneas `parent`. Copia el hash de `tree` y pásalo a `git -C` con `cat-file -p`: es lo mismo que pedir `main^{tree}`.
3. No borres la carpeta todavía: la práctica de los conflictos sigue con ella.

**Qué observar:** el commit de `main` es `17682ad` y tiene dos padres, `35349fb…` (la 1.4.0) y `b4478dd…` (el arreglo); su árbol es `b9c3671…`. El árbol raíz lista un blob (`README.md`) y un árbol (`src`), y `src` lista el blob `5ff2825…` de `pedidos.mjs`. La etiqueta es un objeto aparte, con `type commit`, `tag v1.4.0` y quien la puso. `.git/HEAD` dice `ref: refs/heads/main`: HEAD apunta a una rama, no a un commit.

## Ramas: punteros baratos

Una **rama** (*branch*) en Git no es una copia de los archivos. Es una referencia: el archivo `.git/refs/heads/feat/filtro-canal`, con un hash de 40 caracteres y un salto de línea, 41 bytes. Crear una rama es escribir ese archivo; borrarla, borrarlo. Cuando haces un commit estando en una rama, Git crea el objeto commit y reescribe el archivo de la rama con el hash nuevo: la rama avanza sola, siempre en la punta de su línea de trabajo.

> **Imagínalo así.** Una rama es un marcador de libro. No copias el libro para marcar dónde vas; pones una tira de papel. Puedes tener tres marcadores en el mismo libro, moverlos y quitarlos sin tocar una sola página.

Como una rama cuesta lo mismo que un archivo de texto, se crea una para cada cambio, por pequeño que sea. Diego abrió `fix/limite-maximo` para un arreglo de una línea y `feat/filtro-canal` para la 1.5.0. El prefijo no significa nada para Git; es una convención del equipo que repite el tipo del commit principal.

`git switch feat/filtro-canal` (o el más viejo `git checkout`) hace dos cosas: cambia `HEAD` para que apunte a esa rama y pone en el directorio de trabajo los archivos del commit donde está la rama. Si en cambio le das un hash o una etiqueta (`git switch --detach v1.4.0`), `HEAD` queda apuntando directo a un commit: es el estado de **HEAD separado** (*detached HEAD*). Sirve para mirar una versión vieja; un commit que hagas ahí no queda en ninguna rama, y se pierde de vista en cuanto te cambias a otra.

Hasta aquí todo pasa en la computadora de Diego. El repositorio de referencia está en `git.tienda.ejemplo.com/plataforma/pedidos`, y Git lo conoce como un **remoto** (*remote*), por omisión llamado `origin`. Tres comandos lo conectan:

- `git fetch` trae los objetos nuevos del remoto y actualiza las **ramas de seguimiento remoto** (*remote-tracking branches*) como `origin/main`, que dicen dónde estaba `main` en el servidor la última vez que preguntaste; no toca tus ramas;
- `git pull` hace un `fetch` y después integra `origin/main` en tu rama actual, con una fusión o con un rebase, según la configuración;
- `git push origin feat/filtro-canal` sube tus commits y mueve la rama en el servidor; si alguien subió algo antes, Git rechaza el envío hasta que integres lo nuevo.

*Diagrama: **Las ramas son punteros, aquí y en el servidor.** Arriba, la computadora de Diego: una fila de commits (`5edab4c`, `35349fb` con la etiqueta `v1.4.0`, `b4478dd`, `17682ad`) y una segunda línea que sale de la 1.4.0 (`f02d13b`, `05f758a`). Sobre las puntas, rótulos: `main` y `HEAD → main` en `17682ad`, y `feat/filtro-canal` en `05f758a`. Al costado, el archivo `.git/refs/heads/feat/filtro-canal` con su contenido: un hash y nada más, 41 bytes. Abajo, el servidor `git.tienda.ejemplo.com/plataforma/pedidos` con su propio `main`, y en la computadora el rótulo `origin/main`, que recuerda dónde estaba. Flechas: `git fetch` baja objetos y mueve `origin/main`; `git push` sube y mueve la rama del servidor.* ([ver el diagrama](https://aaramirez.github.io/devops/02-git.html#02-diagrama-2))

## Fusionar y hacer rebase, y cuándo usar cada uno

Tarde o temprano, el trabajo de una rama vuelve a `main`. Git ofrece dos formas de juntar líneas de trabajo, y producen historias distintas.

La **fusión** (*merge*) busca el último commit que las dos ramas tienen en común, la **base de la fusión** (*merge base*). Si `main` no avanzó desde que saliste, no hay nada que mezclar: Git mueve `main` hasta la punta de tu rama y listo. Es un **avance rápido** (*fast-forward*). Si las dos avanzaron, Git hace una **fusión de tres vías** (*three-way merge*): compara la base con cada punta, junta los cambios de los dos lados y crea un **commit de fusión** (*merge commit*) con dos padres. Así entró `fix/limite-maximo` en el repositorio de práctica: el commit `17682ad`, que viste en la práctica con sus dos líneas `parent`. Desde Git 2.34, de 2021, la estrategia que hace ese trabajo por omisión se llama `ort`.

El **rebase** (de *re-base*, cambiar la base) hace otra cosa. Toma los commits propios de tu rama, los que no están en `main`, y los vuelve a aplicar uno por uno encima de la punta de `main`, como si hubieras empezado hoy. Cada commit reaplicado es un objeto nuevo, con otro padre y por lo tanto **otro hash**, aunque traiga el mismo cambio y el mismo mensaje. Los originales quedan sin rama que los alcance. Después, integrar en `main` es un avance rápido y la historia queda en una sola línea.

> **Imagínalo así.** Fusionar es unir dos caminos con un cruce: el mapa muestra que hubo dos rutas y dónde se juntaron. Hacer rebase es volver a trazar tu camino como si hubieras salido más tarde, desde el punto donde ya llegó el otro: el mapa queda en línea recta, pero tu ruta original ya no aparece.

¿Cuál conviene? Hay una regla que no se discute, y el libro Pro Git la escribe en una línea: **no hagas rebase de commits que existen fuera de tu repositorio y sobre los que otras personas pueden haber trabajado**. Como el rebase crea commits nuevos y abandona los viejos, quien ya tenía los viejos se encuentra con dos versiones de la misma historia. Con esa regla, la práctica habitual es:

- **rebase** para poner al día tu propia rama con lo último de `main` mientras es solo tuya, y para ordenar tus commits antes de pedir revisión (`git rebase -i` deja juntar, reordenar o reescribir mensajes);
- **fusión** para integrar algo compartido, y cuando el equipo quiere que la historia muestre cuándo entró cada rama.

Las plataformas de revisión, como GitHub, ofrecen además el aplastado (*squash and merge*), que junta todos los commits de la rama en uno solo: cómodo de revertir, pero pierde los pasos intermedios. Lo importante es elegir un método y escribirlo en las reglas del repositorio.

*Diagrama: **Fusión frente a rebase, con la rama de Diego.** Tres filas. Arriba, el punto de partida: `main` con la 1.4.0, el arreglo y la fusión (`17682ad`), y `feat/filtro-canal` con `f02d13b` y `05f758a`, que salen de la 1.4.0. En el medio, la fusión: un commit nuevo con dos padres une las dos líneas; los hashes de Diego no cambian y el grafo muestra el cruce. Abajo, el rebase: los dos commits de Diego aparecen copiados después de `17682ad` con hashes nuevos (marcados con una prima), los originales en gris punteado («solo en el reflog») y `main` avanza por avance rápido, en línea recta. A la derecha de cada fila, lo que se gana y lo que se pierde: la fusión conserva cómo pasó; el rebase deja una historia fácil de leer, pero reescribe commits y no se usa sobre lo que ya compartiste.* ([ver el diagrama](https://aaramirez.github.io/devops/02-git.html#02-diagrama-3))

> **Laboratorio interactivo: Visualizador de ramas: crea ramas, fusiona y haz rebase, y mira el grafo de commits cambiar**
>
> El grafo empieza como el repositorio de práctica. Cámbiate a `feat/filtro-canal` y prueba las dos formas de integrarla en `main`: fusionar directamente, o hacer rebase primero y después fusionar. Mira qué hashes cambian, qué commits quedan en gris y cuándo la historia queda en línea recta. Agrega commits, crea ramas y deshaz el último con reset para ver qué recuerda el reflog.
>
> El grafo empieza igual que el repositorio de práctica de `cap02_git/armar-repo.mjs`, con sus hashes reales. Los commits que agregas aquí llevan hashes inventados, y los conflictos se resuelven solos combinando las dos líneas, como harías tú a mano.
>
> Se usa en la página: https://aaramirez.github.io/devops/02-git.html#02-lab-1

## Conflictos y cómo resolverlos

Git junta solo los cambios que no se pisan. Si una rama tocó el comienzo de un archivo y la otra el final, la fusión de tres vías los combina sin preguntar. Pero si las dos cambiaron las mismas líneas, o líneas pegadas, Git no adivina cuál quieres: se detiene y marca un **conflicto** (*merge conflict*).

Es exactamente lo que le pasa a Diego. El arreglo `fix(pedidos): no aceptar un límite mayor que 100` cambió la línea que calcula el límite. Su rama de la 1.5.0, que salió antes de ese arreglo, agregó el filtro por canal justo encima de esa misma línea. Al hacer rebase de `feat/filtro-canal` sobre `main`, Git se detiene en el primer commit y deja el archivo así:

```
  if (filtros.clienteId) lista = lista.filter((p) => p.clienteId === Number(filtros.clienteId));
<<<<<<< HEAD
  const limite = Math.min(Number(filtros.limite ?? 10), 100);
=======
  if (filtros.canal) lista = lista.filter((p) => p.canal === filtros.canal);
  const limite = Number(filtros.limite ?? 10);
>>>>>>> f02d13b (feat(pedidos): filtrar la lista por canal)
  return lista.slice(0, limite);
```

Entre `<<<<<<<` y `=======` está el lado de `HEAD`: durante un rebase, eso es `main` con el arreglo, la base sobre la que Git está reaplicando. Entre `=======` y `>>>>>>>`, el commit de Diego que no pudo aplicar. (En una fusión, `HEAD` es tu rama actual.) Ninguno de los dos lados es «el correcto»: el arreglo y el filtro son cambios distintos y los dos tienen que quedar. La resolución es escribir la versión que hace las dos cosas:

```
  if (filtros.canal) lista = lista.filter((p) => p.canal === filtros.canal);
  const limite = Math.min(Number(filtros.limite ?? 10), 100);
```

Después se borran las marcas, se corren las pruebas, se marca el archivo como resuelto con `git add` y se sigue con `git rebase --continue` (o con `git commit`, en una fusión). Si te pierdes, `git rebase --abort` o `git merge --abort` vuelven todo a como estaba antes de empezar. Ayuda pedirle a Git que muestre también la versión de la base, con el estilo `zdiff3` (`git config merge.conflictStyle zdiff3`): así se ve qué había antes de que cada uno cambiara la línea.

Un conflicto no es un error de nadie: es la señal de que dos personas trabajaron en el mismo lugar. Lo evitable es que sean grandes: cuanto más vive una rama separada de `main`, peor es el conflicto.

### Práctica (en la terminal): Un conflicto de verdad: rebase, resolución y avance rápido

Vas a hacer el rebase de la rama de Diego sobre `main`, a resolver el conflicto en `src/pedidos.mjs` y a integrar con un avance rápido. Sigue con el repositorio de la práctica anterior y desde la carpeta `pedidos-devops`; si cerraste la terminal, vuelve a crear la variable con la línea `armar-repo.mjs` de esa práctica. El tercer comando abre el archivo en un editor: Bloc de notas en Windows, TextEdit en macOS y nano en Linux.

```
# Windows (PowerShell)
git -C $repo switch feat/filtro-canal
git -C $repo rebase main
notepad "$repo\src\pedidos.mjs"
git -C $repo add src/pedidos.mjs
git -C $repo -c core.editor=true rebase --continue
git -C $repo switch main
git -C $repo merge --ff-only feat/filtro-canal
git -C $repo log --oneline --graph --decorate --all

# macOS
git -C "$repo" switch feat/filtro-canal
git -C "$repo" rebase main
open -e "$repo/src/pedidos.mjs"
git -C "$repo" add src/pedidos.mjs
git -C "$repo" -c core.editor=true rebase --continue
git -C "$repo" switch main
git -C "$repo" merge --ff-only feat/filtro-canal
git -C "$repo" log --oneline --graph --decorate --all

# Linux
git -C "$repo" switch feat/filtro-canal
git -C "$repo" rebase main
nano "$repo/src/pedidos.mjs"
git -C "$repo" add src/pedidos.mjs
git -C "$repo" -c core.editor=true rebase --continue
git -C "$repo" switch main
git -C "$repo" merge --ff-only feat/filtro-canal
git -C "$repo" log --oneline --graph --decorate --all
```

1. Después de `rebase main`, lee el mensaje: dice en qué commit se detuvo y qué archivo tiene el conflicto.
2. En el editor, deja las dos líneas de la resolución de arriba (el filtro por canal y el límite con `Math.min`), borra las tres líneas de marcas y guarda.
3. La opción `-c core.editor=true` solo evita que Git abra un editor para el mensaje: el commit conserva el de Diego.

**Qué observar:** el rebase se detiene con `CONFLICT (content): Merge conflict in src/pedidos.mjs` y `could not apply f02d13b...`. Al continuar, Git aplica sin problema el segundo commit, el de la prueba. El grafo final es una sola línea: `test(pedidos)` y `feat(pedidos)` arriba, con hashes nuevos distintos de `f02d13b` y `05f758a`; debajo, la fusión `17682ad`. `merge --ff-only` no creó ningún commit: `main` solo avanzó. Si algo sale mal antes de continuar, `rebase --abort` deja todo como estaba.

## Modelos de ramas: GitFlow, GitHub Flow y desarrollo en el tronco (*trunk-based*)

Un **modelo de ramas** (*branching model*) es el acuerdo del equipo sobre qué ramas existen, cuánto viven, de dónde salen y adónde vuelven. Git no impone ninguno. Tres son los más conocidos.

**GitFlow** lo publicó Vincent Driessen el 5 de enero de 2010 en su blog, con el título «A successful Git branching model». Tiene dos ramas permanentes, `main` (lo publicado, con una etiqueta por versión) y `develop` (lo que se integra para la próxima), y tres tipos de ramas temporales: `feature/*`, que salen de `develop` y vuelven a ella; `release/*`, donde se estabiliza una versión antes de publicarla; y `hotfix/*`, que salen de `main` para corregir producción y vuelven a las dos. Es ordenado, y se volvió muy popular. El 5 de marzo de 2020, el mismo Driessen agregó al artículo una nota: el modelo se pensó para software con versiones explícitas o con varias versiones en uso a la vez; para una aplicación web que se entrega de forma continua, recomienda un flujo mucho más simple, como GitHub Flow.

**GitHub Flow** tiene una sola rama permanente, `main`, que siempre se puede desplegar. Para cada cambio se crea una rama corta desde `main`, se hacen commits, se abre una pull request, se revisa y se fusiona; la documentación de GitHub lo describe en esos pasos. No hay `develop` ni ramas de versión.

El **desarrollo en el tronco** (*trunk-based development*) lleva la idea al extremo: todos integran sus cambios pequeños en el **tronco** (*trunk*, la rama principal) al menos una vez al día, ya sea directamente o con ramas que viven unas horas. Lo que no está terminado entra apagado detrás de una *feature flag*, un interruptor que el [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html) explica a fondo. La página de DORA sobre esta práctica resume lo que encontró en sus datos de 2016 y 2017: los equipos que tienen tres ramas activas o menos, integran en el tronco al menos una vez al día y no tienen congelamientos de código ni fases de integración logran mejor desempeño de entrega y de operación.

*Diagrama: **Tres modelos de ramas, con el tiempo hacia la derecha.** Arriba, GitFlow: cinco carriles (`main` con etiquetas, `hotfix/*`, `release/*`, `develop` y `feature/*`) y flechas que van y vienen entre ellos; una rama de funcionalidad que vive semanas. En el medio, GitHub Flow: el carril `main` y ramas cortas que salen y vuelven, cada una con su pull request. Abajo, desarrollo en el tronco: un solo carril con muchos commits pequeños y ramas de horas, y un interruptor apagado que representa una *feature flag*. A la derecha, una regla por modelo: GitFlow para software con versiones que conviven; GitHub Flow para entregar seguido con revisión; tronco para integrar varias veces al día. El de Tienda Ejemplo, marcado: ramas cortas y pull requests sobre el tronco.* ([ver el diagrama](https://aaramirez.github.io/devops/02-git.html#02-diagrama-4))

Tienda Ejemplo eligió el tronco con ramas cortas y pull requests: hay una sola versión del servicio en producción a la vez. La rama `feat/filtro-canal` vivió una mañana, y por eso el conflicto fue de dos líneas.

## Conventional Commits y SemVer: versiones que se calculan solas

Cuando Gonzalo publique el cambio de Diego, ¿se llamará 1.4.1, 1.5.0 o 2.0.0? La respuesta no debería depender del humor de nadie. El **versionado semántico** (*Semantic Versioning*, SemVer), en su especificación 2.0.0, le da significado a cada número de `MAYOR.MENOR.PARCHE`:

- el **mayor** (*major*) sube con un cambio incompatible: quien usa la API tiene que cambiar su código;
- el **menor** (*minor*) sube con funcionalidad nueva compatible: lo que funcionaba sigue funcionando;
- el **parche** (*patch*) sube con correcciones compatibles.

Al subir uno, los de la derecha vuelven a cero. En una API eso se traduce así: agregar el filtro `?canal=` no rompe a nadie, así que es un cambio menor; quitar el campo `total` de la respuesta rompería al panel y a la app, así que sería mayor. Por eso «Backend y APIs» pone solo el número mayor en la ruta, `/api/v1`, como explica su [capítulo 14 sobre los lineamientos](https://aaramirez.github.io/backend/14-lineamientos.html): los cambios menores y los parches no cambian la ruta.

Falta saber qué tipo de cambio trae cada commit, y para eso está **Conventional Commits**, una convención para los mensajes de commit cuya especificación 1.0.0 está traducida al español. La primera línea tiene la forma `tipo(ámbito): descripción`. El tipo `fix` corresponde a un parche de SemVer y `feat` a un menor; un `!` antes de los dos puntos, o un pie `BREAKING CHANGE:` en el cuerpo, marca un cambio que rompe y corresponde a un mayor. Se permiten otros tipos; la configuración más usada, la de commitlint basada en la convención de Angular, agrega `build`, `chore`, `ci`, `docs`, `perf`, `refactor`, `revert`, `style` y `test`.

```
feat(pedidos): filtrar la lista por canal

La lista acepta ?canal=web|app. Sin el parámetro, responde como antes.

Refs: #48
```

Con mensajes así, una herramienta lee los commits desde la última etiqueta y calcula la siguiente versión. semantic-release y release-please son dos ejemplos del mercado; además de la versión, escriben las notas de cada publicación a partir de los mismos mensajes. Las reglas por omisión de semantic-release suben el parche también con `perf` y `revert`, y ningún otro tipo publica versión. `cap02_git/version.mjs` hace ese cálculo con esas reglas, en unas 40 líneas:

```
export function saltoDe(info) {
  if (!info.valido || (info.ignorado && info.tipo !== "revert")) return null;
  if (info.rompe) return "major";
  if (info.tipo === "feat") return "minor";
  if (["fix", "perf", "revert"].includes(info.tipo)) return "patch";
  return null;
}
```

Desde `v1.4.0`, el repositorio de práctica tiene un `fix` en `main`: la siguiente versión sería la 1.4.1. Cuando entra la rama de Diego, con un `feat` y un `test`, gana el salto mayor de todos los commits: la 1.5.0, y el parche vuelve a cero. No hay una 1.4.1 intermedia; se publica una sola versión con todo lo que entró.

*Diagrama: **Del mensaje de commit a la versión.** Una línea de izquierda a derecha. ① Diego escribe el mensaje y el hook `commit-msg` lo revisa en su computadora: si no sigue la convención, el commit no se crea. ② Los commits llegan a `main` por la pull request. ③ La herramienta de versiones lee los mensajes desde `v1.4.0`: `fix(pedidos)` → parche, `feat(pedidos)` → menor, `test(pedidos)` → nada. ④ Gana el mayor salto: menor. ⑤ Etiqueta `v1.5.0` y notas de la versión. ⑥ El pipeline construye la imagen `pedidos:1.5.0`. Debajo, la tabla de SemVer: `BREAKING CHANGE` o `!` → mayor, `feat` → menor, `fix`, `perf` y `revert` → parche, el resto → sin versión.* ([ver el diagrama](https://aaramirez.github.io/devops/02-git.html#02-diagrama-5))

Para que esto funcione, los mensajes tienen que seguir la convención siempre. Git permite correr programas propios en momentos del ciclo de un commit, los **hooks** (ganchos). El hook `commit-msg` recibe el archivo con el mensaje y, si termina con un código distinto de cero, Git no crea el commit. El repositorio de práctica ya trae uno instalado en `.git/hooks/commit-msg`, que llama a `cap02_git/commit-msg.mjs`. Un hook vive en la computadora de cada uno y se salta con `git commit --no-verify`, así que no alcanza: el pipeline del [capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html) vuelve a revisar los mensajes en el servidor, donde nadie se lo salta.

### Práctica (en la terminal): El hook que rechaza un mensaje y la versión que sale de los commits

Vas a intentar dos commits que el hook no deja pasar, uno que sí, y a calcular la versión antes y después de la rama de Diego. Sigue desde la carpeta `pedidos-devops`, con el repositorio de las prácticas anteriores ya integrado.

```
# Windows (PowerShell)
git -C $repo commit --allow-empty -m "arreglos varios"
git -C $repo commit --allow-empty -m "Docs: explicar el filtro."
git -C $repo commit --allow-empty -m "docs: explicar el filtro por canal"
node cap02_git/version.mjs $repo
node cap02_git/version.mjs --desde 1.4.0 "fix(pedidos): no aceptar un límite mayor que 100"
node cap02_git/version.mjs --desde 1.5.0 "feat(pedidos)!: quitar el campo total"
Remove-Item -Recurse -Force $repo

# macOS y Linux
git -C "$repo" commit --allow-empty -m "arreglos varios"
git -C "$repo" commit --allow-empty -m "Docs: explicar el filtro."
git -C "$repo" commit --allow-empty -m "docs: explicar el filtro por canal"
node cap02_git/version.mjs "$repo"
node cap02_git/version.mjs --desde 1.4.0 "fix(pedidos): no aceptar un límite mayor que 100"
node cap02_git/version.mjs --desde 1.5.0 "feat(pedidos)!: quitar el campo total"
rm -rf "$repo"
```

1. Lee los motivos de cada rechazo. `--allow-empty` crea commits sin cambios en los archivos, solo para probar el mensaje.
2. Compara la lista de `version.mjs` con el grafo de la práctica anterior: aparecen los commits desde la etiqueta, en orden.
3. La última línea borra la carpeta temporal del repositorio de práctica.

**Qué observar:** el primer commit se rechaza porque falta «tipo: descripción»; el segundo, porque el tipo va en minúsculas y la descripción no termina en punto. El tercero entra. `version.mjs` sobre el repositorio lista el `fix`, la fusión (que no publica), el `feat`, el `test` y el `docs`, y termina en `1.4.0 -> 1.5.0 (sube el menor)`. Con solo el arreglo, el resultado sería `1.4.0 -> 1.4.1`, y el `!` lleva la 1.5.0 a la `2.0.0`. Las pruebas de estas reglas están en `cap02_git/version.test.mjs` y corren con `npm test`.

> **Laboratorio interactivo: Del mensaje de commit a la versión: escribe commits convencionales y mira qué versión SemVer resulta**
>
> Empieza con los commits de la 1.5.0 de Diego y cambia la última etiqueta. Escribe tus propios mensajes, uno por línea, y mira cuál publica qué, cuál rechazaría el hook y qué versión resulta. Prueba un `!`, un pie `BREAKING CHANGE:` en la línea de abajo y un mensaje que no siga la convención.
>
> Un commit por línea. Una línea que empieza con `BREAKING CHANGE:` es el pie del commit de arriba. Las reglas son las de `cap02_git/version.mjs`: las de Conventional Commits 1.0.0 y las de semantic-release por omisión.
>
> Se usa en la página: https://aaramirez.github.io/devops/02-git.html#02-lab-2

## Pull requests y revisión. La revisión de código como práctica está en Ingeniería de software

Diego no fusiona `feat/filtro-canal` en `main` desde su computadora. Sube la rama con `git push` y abre la **pull request** #48 en el servidor (GitLab lo llama *merge request*): un pedido para fusionar su rama, con un título, una descripción y una conversación sobre las líneas que cambian. El arreglo del límite había entrado por la #47. Qué hace que una pull request se pueda revisar, qué mira el revisor y cómo se comenta sin herir está en [Ingeniería de software, cap. 10 «Revisión de código»](https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html). Aquí importa lo que la plataforma hace cumplir.

La rama `main` del servicio de pedidos es una **rama protegida** (*protected branch*): el servidor no acepta `git push` directos ni reescrituras de su historia, y solo deja fusionar una pull request cuando se cumplen unas reglas. En GitHub se configuran como reglas de protección o como conjuntos de reglas (*rulesets*); en GitLab, como ramas protegidas y aprobaciones de *merge request*. Las de Tienda Ejemplo son cuatro:

1. el pipeline del capítulo 3 terminó en verde sobre el último commit de la rama;
2. al menos una persona distinta del autor aprobó; si cambia un archivo de la carpeta de despliegue, tiene que aprobar alguien de plataforma, y eso lo dice un archivo `CODEOWNERS` que asigna dueños por ruta;
3. la rama está al día con `main` (Diego hizo el rebase de la práctica justo por esto);
4. el método de fusión es uno solo para todos.

Esas reglas tienen una consecuencia que se verá en el [capítulo 11](https://aaramirez.github.io/devops/11-cambios-en-produccion.html): cada cambio que llega a `main` queda con quién lo escribió, quién lo aprobó y qué pruebas pasó, sin que nadie llene un formulario. Esa es la evidencia que hoy piden muchas auditorías. Git también puede **firmar** commits y etiquetas con una clave SSH o GPG; la firma de los artefactos es tema del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html), y el cifrado por dentro, de [Criptografía](https://aaramirez.github.io/criptografia/temario.html).

*Diagrama: **El viaje de la rama de Diego hasta `main`.** Cuatro participantes con líneas de vida: Diego, el servidor de Git (`git.tienda.ejemplo.com`), el pipeline y Gonzalo como revisor. ① Diego hace `git push` de `feat/filtro-canal`. ② Abre la pull request #48. ③ El servidor dispara el pipeline, que responde en verde. ④ `CODEOWNERS` pide la revisión de plataforma y avisa a Gonzalo. ⑤ Gonzalo comenta y aprueba. ⑥ El servidor comprueba las reglas de la rama protegida (pipeline verde, una aprobación, rama al día) y deja fusionar. ⑦ `main` avanza y la herramienta de versiones etiqueta `v1.5.0`. A la derecha, en gris, lo que queda registrado sin formularios: autor, revisor, pruebas y hora.* ([ver el diagrama](https://aaramirez.github.io/devops/02-git.html#02-diagrama-6))

## Deshacer: `revert`, `reset` y `reflog`

Git casi nunca pierde algo que se guardó en un commit. Lo que cambia, según el comando, es si deshacer reescribe la historia o agrega a ella. Tres comandos cubren casi todos los casos.

**`git revert <commit>`** crea un commit nuevo que hace lo contrario del indicado: si el original agregó una línea, el nuevo la quita. La historia no se reescribe; solo crece. Por eso es la forma de deshacer algo que ya está en `main` o en el servidor: nadie se encuentra con commits que desaparecieron. Si la 1.5.0 tuviera que retirar el filtro por canal, Gonzalo no tocaría la historia: Diego haría `git revert` del commit del filtro, el mensaje empezaría con `Revert "feat(pedidos): filtrar la lista por canal"` y la herramienta de versiones publicaría un parche. Volver rápido a la versión anterior en producción, sin esperar a un commit, es otra cosa: es revertir el despliegue, y se ve en el [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html).

**`git reset`** mueve la rama actual a otro commit. Con `--soft` solo mueve la rama y deja los cambios en el índice, listos para un commit nuevo; con `--mixed`, el modo por omisión, los deja en el directorio de trabajo; con `--hard`, descarta también los archivos. Sirve para rehacer commits locales que todavía no compartiste: juntar tres commits en uno, sacar un archivo que no debía ir. Usado sobre commits ya publicados, tiene el mismo problema que el rebase.

**`git reflog`** es el diario local de Git: anota cada vez que `HEAD` o una rama cambió de lugar, con commits, cambios de rama, rebases y resets. Si un `reset --hard` o un rebase dejaron un commit sin rama, el reflog todavía lo nombra, y `git reset --hard <hash>` o `git switch -c rescate <hash>` lo traen de vuelta. Tiene un límite: la documentación de `git gc` dice que las entradas se borran a los 90 días por omisión, y a los 30 las de commits que ya no alcanza ninguna rama. Y es local: el reflog de Diego no está en el servidor ni en la computadora de Gonzalo.

> **Imagínalo así.** `revert` es una fe de erratas: el libro queda como estaba y se agrega una página que corrige. `reset` es arrancar las últimas páginas del cuaderno antes de que alguien lo lea. Y el reflog es la papelera: lo arrancado sigue ahí un tiempo, hasta que se vacía.

*Diagrama: **Tres formas de deshacer.** Tres columnas sobre la misma historia `A → B → C`, con `main` en `C`. `git revert C`: aparece `C'` después de `C`, que deshace su cambio; `main` avanza a `C'`, nada se borra y es seguro en una rama compartida. `git reset --hard B`: `main` vuelve a `B` y `C` queda en gris, sin rama; es solo para commits locales. `git reflog`: una lista con `HEAD@{0}` y `HEAD@{1}`, donde `C` todavía aparece; `git reset --hard C` lo recupera durante 90 días (30 si ninguna rama lo alcanza). Abajo, la regla: lo publicado se revierte; lo local se puede reescribir.* ([ver el diagrama](https://aaramirez.github.io/devops/02-git.html#02-diagrama-7))

> **En la práctica.** **Las reglas del repositorio de pedidos.** Gonzalo las dejó escritas en el `README.md` del repositorio. Una rama por cambio, con el prefijo de su tipo, que vive menos de un día; si va a vivir más, el cambio se parte o entra detrás de una *feature flag*. Mientras la rama es solo tuya, se pone al día con `git rebase main`; una vez revisada, ya no se reescribe. Cada mensaje sigue Conventional Commits, revisado por el hook y por el pipeline. `main` está protegida y se integra por avance rápido. Nadie hace `push --force` a `main`, lo publicado se deshace con `revert` y nadie edita un número de versión a mano.

## Lo que te llevas

**Ramas cortas que se integran seguido al tronco.** Git guarda fotos completas del proyecto como objetos direccionados por su contenido, y las ramas son referencias de 41 bytes: crear una no cuesta nada, y un hash identifica toda la historia que lleva detrás. La fusión conserva cómo pasó; el rebase reescribe tus commits con hashes nuevos y se usa solo en lo que no compartiste. Un conflicto se resuelve entendiendo las dos intenciones, como el filtro y el límite de Diego. GitFlow sirve para software con versiones que conviven; para un servicio que se entrega seguido, el tronco con ramas de horas y pull requests. Con Conventional Commits y SemVer la versión se calcula sola: el `fix` y el `feat` de Diego dan la 1.5.0. La rama protegida deja registrado quién escribió, quién aprobó y qué pruebas pasaron, y lo publicado se deshace con `revert`. En el capítulo siguiente, el commit de Diego dispara el pipeline que lo prueba en cada paso.

## Pruébate

### Pruébate

- **¿Por qué el repositorio de práctica tiene los mismos hashes en cualquier computadora?**
  Respuesta: Porque el nombre de cada objeto es el hash de su contenido, y el contenido de un commit incluye el árbol, los padres, el autor, el correo, las fechas y el mensaje. El guion fija todo eso, así que los objetos salen idénticos.
- **¿Qué hay dentro del archivo de una rama y qué cambia cuando haces un commit en ella?**
  Respuesta: Un hash de 40 caracteres y un salto de línea. Al hacer el commit, Git crea el objeto commit con la punta anterior como padre y reescribe ese archivo con el hash nuevo.
- **Después del rebase de `feat/filtro-canal`, ¿por qué los commits de Diego tienen otros hashes si traen el mismo cambio?**
  Respuesta: Porque su padre es otro (la fusión del arreglo y no la 1.4.0), y su fecha de commit también; como el hash depende de todo el contenido del objeto, son objetos nuevos. Los originales quedan sin rama.
- **En una fusión de tres vías, ¿qué papel tiene la base de la fusión?**
  Respuesta: Es el último commit común de las dos ramas. Git compara cada punta con la base para saber qué cambió de cada lado; si los dos cambiaron las mismas líneas, hay conflicto.
- **Desde `v1.4.0` entraron un `fix`, una fusión, un `feat`, un `test` y un `docs`. ¿Qué versión resulta y por qué no es la 1.4.1?**
  Respuesta: La 1.5.0. Gana el salto mayor de todos los commits, el menor del `feat`; el parche vuelve a cero. Se publica una sola versión con todo lo que entró.
- **La 1.5.0 ya está en `main` y en el servidor, y hay que quitar el filtro. ¿`revert` o `reset`?**
  Respuesta: `revert`: agrega un commit que deshace el cambio sin reescribir la historia que otros ya tienen. `reset` solo se usa en commits locales que nadie más tiene.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los archivos de paquete (*packfiles*) de Git y cómo guardan solo las diferencias entre versiones parecidas de un archivo?
   Pista: busca «Git Internals Packfiles» en el libro Pro Git.
2. ¿Qué fue SHAttered (2017) y por qué Git agregó una detección de colisiones antes de pensar en SHA-256?
   Pista: busca «SHAttered SHA-1 collision» y «sha1collisiondetection».
3. ¿Cómo encuentra `git bisect` el commit que introdujo un error con una búsqueda binaria?
   Pista: busca «git bisect run».
4. ¿Qué hace `git rerere` y por qué ayuda cuando el mismo conflicto aparece una y otra vez?
   Pista: busca «git rerere reuse recorded resolution».
5. ¿Qué es un monorepo y qué herramientas de Git, como el *sparse checkout*, ayudan cuando un repositorio tiene millones de archivos?
   Pista: busca «git sparse-checkout» y «monorepo».

## Para saber más

### Para saber más

- [Pro Git, en español](https://git-scm.com/book/es/v2) · el libro de Scott Chacon y Ben Straub, gratis en línea; los capítulos de ramas y de los internos de Git
- [Git Internals: Git Objects](https://git-scm.com/book/en/v2/Git-Internals-Git-Objects) · blobs, árboles y commits creados a mano, en inglés
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/es/v1.0.0/) · la especificación, en español
- [Versionado Semántico 2.0.0](https://semver.org/lang/es/) · la especificación de SemVer, en español
- [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/) · el artículo original de GitFlow, con la nota de 2020, en inglés
- [Trunk-based development](https://dora.dev/capabilities/trunk-based-development/) · la práctica según la investigación de DORA, en inglés
- [Learn Git Branching](https://learngitbranching.js.org/?locale=es_ES) · ejercicios interactivos de ramas, fusión y rebase en el navegador, sin registro, en español
