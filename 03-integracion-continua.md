---
titulo: "Integración continua"
curso: "DevOps"
posicion: "Capítulo 03 de 12"
url: https://aaramirez.github.io/devops/03-integracion-continua.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Integración continua

*Diego Paz ya tiene en una rama corta el filtro por canal de la versión 1.5.0, y Gonzalo Zambrano no quiere que nadie tenga que acordarse de probarlo. Este capítulo arma el pipeline que revisa solo cada cambio del servicio de pedidos: por qué conviene integrar seguido, de qué está hecho un pipeline, cómo se escribe en GitHub Actions y en GitLab CI, las compuertas de calidad que frenan el código roto, las claves pegadas y las dependencias con avisos, cómo se acorta con caché, paralelismo y matrices, y por qué el pipeline vive en el mismo repositorio que el servicio.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/03-integracion-continua.html.

## Integrar seguido para fallar pequeño

En el [capítulo 2](https://aaramirez.github.io/devops/02-git.html), Diego Paz hizo el commit `feat(pedidos): filtrar la lista por canal` en una rama corta de `git.tienda.ejemplo.com/plataforma/pedidos` y abrió un pull request hacia `main`. Antes, lo que seguía era una espera: alguien de calidad bajaba la rama, corría las pruebas a mano cuando tenía tiempo y, si todo iba bien, el cambio entraba días después junto con otros. Gonzalo Zambrano, el ingeniero de plataforma, quiere que esa revisión ocurra sola, en minutos, en cada push.

> **Imagínalo así.** Integrar seguido se parece a cuadrar la caja de una tienda cada noche en lugar de una vez al mes. Si cada noche falta un billete, se sabe de qué día es y quién atendió; si se cuadra a fin de mes y faltan cuarenta, ya nadie puede reconstruir dónde se fueron. La diferencia no es lo que cuesta contar, sino lo que cuesta encontrar el error.

La **integración continua** (*continuous integration*, CI) es la práctica de juntar el trabajo de cada persona con la rama principal varias veces por semana o por día, y de verificar cada una de esas uniones con una revisión automática: compilar si hace falta, correr las pruebas y analizar el código. Martin Fowler publicó la descripción más citada en septiembre de 2000 y la reescribió en 2006 y en enero de 2024; ahí cuenta que la práctica nació dentro de la programación extrema (*Extreme Programming*, XP) de Kent Beck, y que a Grady Booch se le atribuye a veces el nombre por una sola frase de su libro de diseño orientado a objetos.

El problema que resuelve tiene nombre: el **infierno de la integración** (*integration hell*). Tres personas trabajan tres semanas cada una en su rama. Al final juntan todo y aparecen decenas de conflictos a la vez, pruebas que fallan por combinaciones que nadie probó y la pregunta sin respuesta de qué cambio rompió qué. Cuanto más tiempo pasa sin integrar, más crece lo desconocido. Integrar seguido no elimina los conflictos; los vuelve pequeños, de a uno y fáciles de atribuir: si el pipeline se pone rojo, el culpable es el último cambio.

*Diagrama: **Integrar al final frente a integrar seguido.** Dos franjas sobre el mismo eje de tres semanas. Arriba, tres ramas largas salen de `main` al principio y vuelven todas juntas al final: en el punto de encuentro, en naranja, una integración grande con muchos conflictos a la vez y días de arreglos antes de entregar. Abajo, muchas ramas de horas vuelven a `main` cada día; cada vuelta pasa por el pipeline (visto verde) y la única que falla, en naranja, se arregla en minutos porque el culpable es el último cambio.* ([ver el diagrama](https://aaramirez.github.io/devops/03-integracion-continua.html#03-diagrama-1))

Para que funcione hacen falta tres cosas, y ninguna es una herramienta. Primero, ramas cortas que vuelven a `main` cada día, el **desarrollo en el tronco** (*trunk-based development*) del capítulo 2; la página de capacidades de DORA cita el informe «State of DevOps» de 2015, según el cual los equipos rinden mejor cuando cada desarrollador une su trabajo al tronco al menos una vez al día. Segundo, pruebas automáticas en las que el equipo confía: qué probar y cómo está en [Ingeniería de software, cap. 8 «Pruebas»](https://aaramirez.github.io/desarrollo-de-aplicaciones/08-pruebas.html), y las del backend en [Backend y APIs, cap. 24](https://aaramirez.github.io/backend/24-pruebas-del-backend.html). Tercero, un acuerdo: cuando `main` se pone roja, arreglarla es lo primero, antes que cualquier función nueva. Fowler lo escribe como «arregla las compilaciones rotas de inmediato».

La herramienta que hace la revisión automática se llama **servidor de integración continua** o, más a menudo hoy, servicio de CI, y lo que corre es un **pipeline**. Jenkins, GitHub Actions, GitLab CI, CircleCI o Azure Pipelines son ejemplos del mercado. Este capítulo usa las dos que viven junto al repositorio, GitHub Actions y GitLab CI, y un ejecutor propio, solo con Node, que corre lo mismo en tu máquina.

## Anatomía de un pipeline: disparadores, etapas, trabajos y artefactos

Un **pipeline** (*pipeline*, tubería) es la lista ordenada de verificaciones y tareas que se corre sobre un cambio, desde que llega hasta que queda empaquetado. Tiene siempre las mismas piezas, aunque cada producto las llame distinto:

- El **disparador** (*trigger*): el evento que lo arranca. Un push a una rama, un pull request, un horario (por ejemplo, cada noche) o un botón para correrlo a mano.
- Los **trabajos** (*jobs*): grupos de pasos que corren enteros en una misma máquina. Cada trabajo empieza en una máquina limpia, el **runner** (*runner*, ejecutor), que no recuerda nada de la ejecución anterior. Eso es lo que hace al pipeline confiable: si pasa ahí, no pasa por algo que quedó instalado en la laptop de Diego.
- Los **pasos** (*steps*): cada comando o acción dentro de un trabajo. Si un paso falla, el trabajo se detiene.
- Las **etapas** (*stages*): grupos de trabajos que pueden correr a la vez. Una etapa espera a que termine la anterior.
- Los **artefactos** (*artifacts*): lo que el pipeline produce y guarda para después, como el paquete del servicio, un informe de cobertura o el registro de las pruebas.
- El **registro** (*log*): lo que imprimió cada paso, para leer por qué falló.

*Diagrama: **Anatomía de un pipeline.** A la izquierda, los disparadores: pull request, push, horario o a mano. En el centro, una ejecución del flujo de trabajo: en la etapa 1, en paralelo, el trabajo `revisar` (en un runner con Ubuntu, con sus pasos: checkout, setup-node, sintaxis, análisis, secretos y dependencias) y el trabajo `pruebas`, en una matriz de cuatro copias; en la etapa 2, el trabajo `artefacto`, que necesita a los dos (`needs`). A la derecha, lo que sale: el estado verde o rojo en el pull request, el registro de cada paso y el artefacto `pedidos-1.5.0.tgz` con su `.sha256`. Abajo, qué es cada pieza.* ([ver el diagrama](https://aaramirez.github.io/devops/03-integracion-continua.html#03-diagrama-2))

El resultado más visible de un pipeline es una marca junto al commit: verde si todo pasó, roja si algo falló. Esa marca es la que mira la persona que revisa el pull request y la que puede impedir que se fusione, como se ve al final del capítulo.

Gonzalo diseñó el pipeline de `pedidos` con siete etapas, en este orden:

| Etapa | Qué revisa | Con qué, en el proyecto del curso |
|---|---|---|
| 1. Sintaxis | Que cada archivo de JavaScript se pueda leer | `node --check` sobre cada `.mjs` |
| 2. Análisis estático | Errores comunes sin ejecutar el código | Reglas propias: un `debugger` olvidado, una prueba con `.only` |
| 3. Secretos | Claves y contraseñas escritas en el código | Patrones y entropía, con lista de permitidos |
| 4. Dependencias | Paquetes con avisos de seguridad conocidos | `avisos-ejemplo.json` o la API pública de OSV |
| 5. Pruebas | Que el servicio haga lo que debe | `npm test` |
| 6. Cobertura | Cuánto del código ejecutan las pruebas | `npm run cobertura`, con umbral de 80 % de líneas |
| 7. Artefacto | Empaquetar el servicio y calcular su huella | Un `.tgz` reproducible y su SHA-256 |

El orden tiene una razón: **lo barato primero**. Las cuatro primeras etapas tardan poco y no levantan el servicio; si Diego dejó una clave pegada, no tiene sentido esperar a las pruebas para enterarse. El artefacto va al final porque solo se empaqueta lo que pasó todo lo demás.

El **artefacto** merece una línea más. Es el paquete que se va a desplegar: `pedidos-1.5.0.tgz`, con `package.json`, el código del servicio sin sus pruebas y los datos. Junto a él va su **SHA-256**, una huella de 64 caracteres hexadecimales que cambia por completo si cambia un solo byte del paquete. La página de DORA sobre integración continua lo dice así: los paquetes que produce el pipeline deben ser la referencia que usan todos los procesos siguientes, numerados y repetibles. Por eso el ejecutor del capítulo arma el `.tgz` de forma **reproducible** (*reproducible build*): los archivos en orden alfabético, sin dueño ni fecha de modificación, y con fin de línea LF. Dos corridas sobre el mismo código dan el mismo SHA-256, en Windows, en macOS y en Linux. En el [capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html) el artefacto será una imagen, y en el [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html) esa huella se firma y se verifica antes de promoverla.

### Práctica (en la terminal): El pipeline del servicio en tu máquina

Vas a correr las siete etapas sobre el proyecto, como lo haría el servicio de CI, y a comprobar la huella del artefacto. Necesitas Node 22.18 o más nuevo; si no tienes el proyecto `pedidos-devops` del capítulo 1, descárgalo con las tres primeras líneas.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
tar -xf pedidos-devops.zip
cd pedidos-devops
node cap03_integracion_continua/pipeline.mjs
Get-FileHash cap03_integracion_continua/dist/pedidos-1.4.0.tgz
Get-Content cap03_integracion_continua/dist/pedidos-1.4.0.tgz.sha256

# macOS
curl -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
unzip pedidos-devops.zip
cd pedidos-devops
node cap03_integracion_continua/pipeline.mjs
shasum -a 256 cap03_integracion_continua/dist/pedidos-1.4.0.tgz
cat cap03_integracion_continua/dist/pedidos-1.4.0.tgz.sha256

# Linux
curl -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
unzip pedidos-devops.zip
cd pedidos-devops
node cap03_integracion_continua/pipeline.mjs
sha256sum cap03_integracion_continua/dist/pedidos-1.4.0.tgz
cat cap03_integracion_continua/dist/pedidos-1.4.0.tgz.sha256
```

1. En la salida del pipeline, mira el orden de las etapas, el tiempo de cada una y cuál se lleva casi todo.
2. Compara el hash que calcula tu sistema con el del archivo `.sha256`.
3. Corre otra vez la línea del pipeline y vuelve a calcular el hash.

**Qué observar:** las siete etapas terminan con ✔ y la última línea dice «Pipeline en verde: 7 de 7 etapas.». En la máquina donde se escribió el curso, las cuatro primeras tardaron unos segundos, casi todos en la sintaxis, que lanza un `node --check` por archivo, y las pruebas se llevaron la mayor parte, porque `npm test` corre las de todos los capítulos. La cobertura de líneas del servicio es 92,23 %, sobre un umbral de 80 %. El artefacto `pedidos-1.4.0.tgz` lleva 3 archivos, y el hash de tu sistema coincide con el del `.sha256` (PowerShell lo escribe en mayúsculas). La segunda corrida da exactamente el mismo hash: el paquete es reproducible.

## GitHub Actions y GitLab CI

Las dos plataformas más usadas para alojar repositorios traen su propio servicio de CI, y los dos se configuran con un archivo YAML dentro del repositorio.

En **GitHub Actions**, cada archivo de `.github/workflows/` es un **flujo de trabajo** (*workflow*). Este es el de `pedidos`, `cap03_integracion_continua/.github/workflows/ci.yml`, recortado; el archivo completo lleva comentarios que explican cada parte:

```
name: CI
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
permissions:
  contents: read
concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}
jobs:
  revisar:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0
        with:
          node-version: 24
      - run: node cap03_integracion_continua/pipeline.mjs --solo sintaxis
      # … análisis, secretos y dependencias
  pruebas:
    runs-on: ${{ matrix.os }}
    strategy:
      matrix:
        os: [ubuntu-latest, windows-latest]
        node: ["22.18", "24"]
    steps:
      # … checkout y setup-node con node-version de la matriz
      - run: node cap03_integracion_continua/pipeline.mjs --solo pruebas
  artefacto:
    needs: [revisar, pruebas]
    runs-on: ubuntu-latest
    steps:
      # … checkout y setup-node
      - run: node cap03_integracion_continua/pipeline.mjs --solo artefacto
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: pedidos-${{ github.sha }}
          path: cap03_integracion_continua/dist/pedidos-*.tgz*
```

Se lee de arriba abajo. `on` dice cuándo corre: en cada pull request hacia `main` y en cada push a `main`. `permissions` limita lo que puede hacer el token del flujo: solo leer el repositorio. `concurrency` cancela la ejecución vieja de un pull request cuando llega un push nuevo a la misma rama. En `jobs` están los tres trabajos; los dos primeros no dependen de nadie y corren a la vez, y `needs` hace que `artefacto` espere a los dos. Cada paso es un `run`, un comando, o un `uses`, una **acción** (*action*): un paso ya hecho que alguien publicó, como `actions/checkout`, que trae el código, o `actions/setup-node`, que instala Node. Las expresiones entre `${{` y `}}` se evalúan en GitHub: el nombre de la rama, la combinación de la matriz, el commit.

En el repositorio real, este archivo va en `.github/workflows/ci.yml`, en la raíz. En el proyecto del curso está dentro de la carpeta del capítulo para que no se active solo. Si tienes cuenta de GitHub y quieres verlo correr, copia la carpeta `.github` a la raíz de tu copia del proyecto y súbela a un repositorio tuyo: en los repositorios públicos, los runners estándar de GitHub son gratuitos. Es opcional; nada del curso lo necesita.

En **GitLab CI**, el pipeline vive en un solo archivo, `.gitlab-ci.yml`, en la raíz (puede traer otros con `include`). La carpeta del capítulo trae el equivalente para comparar:

```
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
default:
  image: node:24-alpine
stages: [revisar, probar, empaquetar]
pruebas:
  stage: probar
  needs: []
  image: node:${NODE_VERSION}-alpine
  parallel:
    matrix:
      - NODE_VERSION: ["22", "24"]
  script:
    - node cap03_integracion_continua/pipeline.mjs --solo pruebas
artefacto:
  stage: empaquetar
  needs: [revisar, pruebas, cobertura]
  script:
    - node cap03_integracion_continua/pipeline.mjs --solo artefacto
  artifacts:
    paths: [cap03_integracion_continua/dist/]
    expire_in: 30 days
```

La idea de fondo cambia un poco. En GitLab, las **etapas** van en fila y los trabajos de una misma etapa corren en paralelo, como dice su documentación; `needs` permite saltarse ese orden y armar un grafo, como en GitHub. Y cada trabajo corre por lo general dentro de un **contenedor** con la imagen que dice `image`, aquí la imagen oficial de Node: el entorno del trabajo queda escrito en el archivo. Los contenedores son el tema del capítulo 4; para leer este archivo no hace falta tenerlos.

*Diagrama: **GitHub Actions y GitLab CI, pieza por pieza.** Una tabla con diez filas: dónde vive el archivo, cuándo corre, cómo se ordenan los trabajos, cómo se escriben los pasos, cómo se reutiliza lo hecho, dónde corre, el entorno, la matriz (hasta 256 trabajos en GitHub y 200 en GitLab), los artefactos y los secretos. Abajo, la nota: las mismas ideas con otras palabras.* ([ver el diagrama](https://aaramirez.github.io/devops/03-integracion-continua.html#03-diagrama-3))

Las dos piezas de afuera que este pipeline no tiene, y un servicio real casi siempre sí, son la caché de dependencias y los secretos. Se ven más adelante.

## *Quality gates*: pruebas, cobertura, análisis estático, dependencias vulnerables y detección de secretos

Una **compuerta de calidad** (*quality gate*) es un conjunto de condiciones que un cambio debe cumplir para avanzar: si una falla, el cambio se detiene ahí. En la práctica, es la lista de verificaciones del pipeline que el repositorio exige en verde antes de fusionar. Cada condición tiene un umbral, y elegir esos umbrales es una decisión del equipo, no de la herramienta.

*Diagrama: **La compuerta de calidad del servicio de pedidos.** El pull request de Diego pasa por siete puertas en fila, cada una con su criterio: sintaxis (`node --check`, 0 errores), análisis (sin `debugger` ni `.only`), secretos (0 claves en el código), dependencias (sin avisos altos), pruebas (0 fallan), cobertura (al menos 80 % de las líneas) y artefacto (SemVer y su SHA-256). La versión con la clave de la pasarela se detiene en la tercera, en naranja, y vuelve a Diego. Con las siete en verde, el botón de fusionar se habilita.* ([ver el diagrama](https://aaramirez.github.io/devops/03-integracion-continua.html#03-diagrama-4))

**Pruebas.** La compuerta más obvia: todas pasan o el cambio no sigue. Tiene una trampa que se ve enseguida: una prueba marcada como saltada no falla.

**Cobertura.** La **cobertura de código** (*code coverage*) es la fracción del código que las pruebas ejecutaron: por líneas, por ramas de cada `if` o por funciones. El script `cobertura` del proyecto usa la medición que trae Node (`--experimental-test-coverage`) y falla si las líneas cubiertas de `servicio/` bajan de 80 % (`--test-coverage-lines=80`). La cobertura dice qué código no se probó nunca; no dice que el código probado esté bien, porque una prueba puede ejecutar una línea sin comprobar nada. Por eso sirve como piso, no como meta: un umbral de 100 % empuja a escribir pruebas vacías para llegar al número. Y tiene un punto ciego que conviene conocer: un archivo que ninguna prueba importa no aparece en el informe de Node, así que no baja el porcentaje.

**Análisis estático.** El **análisis estático** (*static analysis*) revisa el código sin ejecutarlo. Lo hacen los **linters** como ESLint, que encuentran errores probables y estilo inconsistente, y herramientas más grandes como SonarQube o CodeQL, que buscan también fallas de seguridad (ejemplos del mercado). El ejecutor del capítulo trae solo dos reglas, para no necesitar `npm install`: un `debugger` olvidado y una prueba marcada con `.only`, que en marcos como Mocha o Jest hace que corra solo esa y las demás queden en silencio.

**Secretos.** Un **secreto** (*secret*) es cualquier dato que da acceso: una contraseña, una clave de API, un token, una clave privada. Una vez que llega a un commit, queda en la historia de Git aunque se borre en el commit siguiente, y cualquiera con una copia del repositorio la tiene. Por eso la regla es doble: el detector frena el cambio, y una clave que llegó a un commit se **revoca** y se cambia por otra, aunque el commit nunca se haya fusionado. Los detectores combinan patrones de formatos conocidos (cada proveedor tiene el suyo) con la **entropía**, una medida de cuán desordenado es un texto: `secreto-de-ejemplo` tiene poca; una clave generada al azar, mucha. gitleaks, TruffleHog y el escaneo de secretos de GitHub son ejemplos del mercado. El del capítulo busca las claves de la Pasarela Ejemplo (`pe_live_` y `pe_test_` seguidas de letras y números), los encabezados de claves privadas y las asignaciones a variables con nombre de secreto y valor de alta entropía. Nunca imprime el secreto completo, solo el principio, y acepta una lista de permitidos revisada por una persona, porque todo detector tiene falsos positivos.

**Dependencias vulnerables.** Un **aviso de seguridad** (*security advisory*) dice que una versión de un paquete tiene una falla conocida, desde qué versión y en cuál se corrigió, con un identificador como `GHSA-r5fr-rjxr-66jc` y a veces un **CVE** (*Common Vulnerabilities and Exposures*, el catálogo público de vulnerabilidades). La base abierta **OSV** (*Open Source Vulnerabilities*) junta los avisos de muchos ecosistemas y tiene una API pública sin cuenta. Herramientas como `npm audit`, Dependabot u OSV-Scanner los cruzan con las dependencias del proyecto (ejemplos del mercado). El servicio de pedidos no tiene dependencias, así que esta compuerta pasa sola; los cambios de práctica le agregan **lodash**, una biblioteca muy usada, para verla trabajar. Cómo se ataca una cadena de suministro está en [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html) (cap. 11).

Con los avisos aparece un fenómeno que sorprende la primera vez: un pipeline que ayer estaba verde hoy se pone rojo sin que nadie toque el código, porque se publicó un aviso nuevo. La versión 4.17.21 de lodash fue durante años «la versión sin avisos»; en la copia de OSV del 5 de diciembre de 2026 que trae el capítulo tiene dos, uno de severidad alta publicado en abril de 2026 y otro de severidad media, de enero de 2026. Por eso muchos equipos corren también el análisis de dependencias cada noche, con un disparador por horario, y no solo en cada cambio.

Para ver cada compuerta en acción, `romper.mjs` copia el proyecto a una carpeta temporal, le aplica una versión del cambio 1.5.0 de Diego y corre el pipeline sobre la copia. Hay una versión buena y una que rompe cada etapa: un paréntesis sin cerrar, un `debugger`, una clave de la pasarela, lodash 4.17.21, el filtro al revés, siete pruebas saltadas y la versión «1.5». El proyecto original no se toca.

> **Laboratorio interactivo: Un pipeline que falla y se arregla: mira cada etapa, lee el registro y corrige el cambio hasta que quede verde**
>
> El primer push de Diego trae cuatro problemas. Corre el pipeline, mira en qué etapa se detiene y qué dice el registro, corrige lo que falló y vuelve a hacer push hasta que las siete etapas queden en verde. Marca o desmarca los problemas para armar otro cambio, y compara detenerse en la primera etapa roja con correrlas todas.
>
> Simulado con las mismas reglas y los mismos mensajes de `cap03_integracion_continua/pipeline.mjs`. Los tiempos de cada etapa son los que midió `romper.mjs` en la máquina donde se escribió el curso; en un servicio de CI se suma el arranque de cada máquina.
>
> Se usa en la página: https://aaramirez.github.io/devops/03-integracion-continua.html#03-lab-1

### Práctica (en la terminal): Romper el pipeline a propósito y arreglarlo

Vas a aplicar el cambio con la clave de la pasarela pegada, leer el registro, arreglar la copia y volver a correr el pipeline. Después vas a subir el umbral de cobertura. Desde la carpeta `pedidos-devops`:

```
node cap03_integracion_continua/romper.mjs
node cap03_integracion_continua/romper.mjs secretos
```

1. Abre el archivo que indica la salida (la copia de `servicio/canal.mjs`, en la carpeta temporal `pedidos-ci/secretos`), borra las dos líneas de `CLAVE_PASARELA` y guarda.
2. Copia y corre la línea que empieza con `node cap03_integracion_continua/pipeline.mjs --raiz`, tal como la imprimió `romper.mjs`.
3. Ahora sube el umbral de cobertura del proyecto real:

```
node cap03_integracion_continua/pipeline.mjs --solo cobertura --umbral 95
node cap03_integracion_continua/romper.mjs cobertura
```

**Qué observar:** la primera línea lista los nueve cambios. Con `secretos`, las etapas 1 y 2 pasan y la 3 se pone roja con `servicio/canal.mjs:4 clave-pasarela: pe_test_00…`: el registro muestra solo el principio de la clave. Las etapas 4 a 7 dicen «no corrió». Después de borrar la clave, el pipeline de la copia queda en verde, con la versión 1.5.0 y 13 pruebas (las 9 del servicio y las 4 del filtro). Con `--umbral 95`, la cobertura del servicio (92,23 %) no llega y la etapa sale con código 1. Con `cobertura`, las pruebas pasan («13 pruebas, 6 pasan, 0 fallan, 7 saltadas») y es la cobertura la que frena el cambio: 74,84 %, con la lista de las líneas que quedaron sin ejecutar.

> **Laboratorio interactivo: Ajusta el umbral de cobertura y las reglas del *quality gate*, y mira qué cambios pasan**
>
> Las nueve versiones del cambio 1.5.0 que arma `romper.mjs`, con las cifras que midió el pipeline. Mueve el umbral de cobertura, elige desde qué severidad un aviso detiene el cambio y decide si un secreto o un hallazgo del análisis detienen o solo avisan. Mira cuántos cambios pasan, cuáles con problemas se cuelan y cuáles sanos quedan frenados.
>
> `compuerta.mjs` tiene las mismas cifras y las mismas reglas. La raya de color a la izquierda de cada fila dice si el cambio es sano (verde) o trae un problema (naranja): eso lo sabe una persona, no la compuerta.
>
> Se usa en la página: https://aaramirez.github.io/devops/03-integracion-continua.html#03-lab-2

### Práctica (en la terminal): Los avisos de una dependencia, en vivo

Vas a cruzar lodash con la base pública de OSV, sin cuenta, y a comparar con la copia de ejemplo del capítulo. Desde la carpeta `pedidos-devops`, con conexión a internet:

```
node cap03_integracion_continua/romper.mjs dependencias --solo dependencias --osv
node cap03_integracion_continua/romper.mjs dependencias --solo dependencias
node cap03_integracion_continua/romper.mjs dependencias-media --solo dependencias --bloquear-desde media
```

1. Abre en el navegador `https://osv.dev/list?q=lodash&ecosystem=npm` y busca los identificadores que imprimió la primera línea.
2. En la copia de la segunda o la tercera línea, cambia lodash a `4.18.1` en `package.json` y vuelve a correr el pipeline con `--raiz`, `--solo dependencias` y `--osv`.

**Qué observar:** el 5 de diciembre de 2026, la consulta a OSV y la copia de ejemplo coincidían: lodash 4.17.21 tiene `GHSA-r5fr-rjxr-66jc` (alta, corregido en 4.18.0) y `GHSA-xxjr-mmjv-4gpg` (media, corregido en 4.17.23), y la etapa se pone roja por el alto. Si hoy aparecen más, se publicaron después: la base cambia todos los días. La tercera línea muestra que lodash 4.18.0 tiene un solo aviso medio, que no detiene con la regla por omisión y sí con `--bloquear-desde media`. Con 4.18.1, la consulta responde «1 dependencia, 0 avisos». Sin internet, `--osv` avisa que no pudo consultar y usa la copia de ejemplo.

## Pipelines rápidos: caché, paralelismo y matrices

Un pipeline lento cambia la conducta del equipo: si tarda una hora, nadie espera el resultado, se apilan cambios sin verificar y se vuelve a integrar en lotes. La programación extrema puso la vara en diez minutos, y Fowler escribe que para la mayoría de los proyectos esa guía sigue siendo razonable. Hay cuatro técnicas para bajar el tiempo.

**Paralelismo.** Los trabajos que no dependen entre sí corren a la vez, cada uno en su runner. En `ci.yml`, `revisar` y `pruebas` arrancan juntos y `artefacto` espera a los dos. El tiempo total pasa de ser la suma de todo a ser el trabajo más largo, más el artefacto. Tiene un costo: cada trabajo paga de nuevo el arranque de su máquina, traer el código e instalar Node. Un trabajo de dos segundos en paralelo puede costar más de lo que ahorra.

**Caché.** Instalar las dependencias suele ser lo más lento del principio. Una **caché** (*cache*) guarda la carpeta descargada al final de un trabajo y la restaura al principio del siguiente. La **clave de caché** (*cache key*) suele ser el hash del archivo de bloqueo, `package-lock.json`: si no cambió, las dependencias son las mismas y se reusa la carpeta; si cambió, se descargan de nuevo. En GitHub Actions lo hace `actions/cache` o la opción `cache` de `setup-node`; en GitLab, la palabra `cache`. El proyecto del curso no tiene dependencias, así que `ci.yml` la apaga (`package-manager-cache: false`). Una caché no es un artefacto: puede desaparecer en cualquier momento y el pipeline tiene que funcionar sin ella.

**Matrices.** Una **matriz** (*matrix*) corre el mismo trabajo con combinaciones de valores. La de `pedidos` prueba en Ubuntu y en Windows, con Node 22.18 (la mínima que pide el proyecto) y 24: cuatro trabajos a la vez desde una sola definición. Así se encuentra el error que solo aparece en Windows sin que nadie lo pruebe a mano. La documentación de GitHub pone un máximo de 256 trabajos por matriz en cada ejecución; la de GitLab, 200 combinaciones.

**Fallar pronto.** El orden de las etapas, lo barato primero, ya es una forma. `fail-fast` cancela el resto de una matriz cuando una combinación falla, y `concurrency` cancela la ejecución vieja de una rama cuando llega un push nuevo, que la vuelve inútil. Y una más, que no es técnica sino de diseño: el ejecutor del capítulo corre las pruebas dos veces, una en la etapa de pruebas y otra al medir la cobertura. Es más claro para aprender, pero un pipeline real las correría una sola vez, midiendo la cobertura en la misma pasada.

*Diagrama: **Cuatro formas de acortar un pipeline**, como barras de tiempo ilustrativas y sin escala. En fila: siete etapas una detrás de otra, el total es la suma. En paralelo: `revisar` y `pruebas` a la vez, cada uno con el arranque de su máquina, y el artefacto al final. Con caché: el paso de instalar se vuelve «restaurar» si el `package-lock.json` no cambió. Matriz: una definición, cuatro trabajos a la vez, el total es el de la combinación más lenta. Abajo, cancelar lo viejo (`concurrency`) y fallar pronto (`fail-fast`).* ([ver el diagrama](https://aaramirez.github.io/devops/03-integracion-continua.html#03-diagrama-5))

Lo primero, igual, es medir. El registro de cada ejecución dice cuánto tardó cada paso, y las plataformas muestran el tiempo por trabajo. Casi siempre una o dos cosas se llevan la mayor parte, como las pruebas en la corrida del proyecto de la primera práctica.

## El pipeline como código, versionado junto al servicio

Durante años, los pipelines se configuraban con clics en la interfaz web del servidor de CI. Funcionaba hasta que alguien cambiaba una opción sin avisar, nadie sabía por qué el pipeline de una rama vieja ya no corría o el servidor se perdía con toda su configuración. El **pipeline como código** (*pipeline as code*) resuelve eso escribiendo el pipeline en un archivo que vive en el mismo repositorio que el servicio, como `ci.yml`.

Las consecuencias son las mismas que tiene versionar el código:

- **Cada commit trae su pipeline.** El servicio de CI corre el `ci.yml` del commit que prueba. Si Diego cambia el servicio y el pipeline en el mismo pull request, se prueban juntos, y una rama vieja sigue usando el pipeline con el que nació.
- **Los cambios al pipeline se revisan.** Bajar el umbral de cobertura o quitar la etapa de secretos es un cambio en un archivo, con diff, autor y revisión, como cualquier otro. Cómo se revisa un cambio está en [Ingeniería de software, cap. 10](https://aaramirez.github.io/desarrollo-de-aplicaciones/10-revision-de-codigo.html).
- **Se puede deshacer.** Si un cambio al pipeline lo rompe, se revierte el commit.
- **Corre igual en tu máquina.** El `ci.yml` del capítulo no reimplementa nada: cada paso llama a `pipeline.mjs`, el mismo que corres tú. Cuando algo falla en el servicio de CI, se reproduce localmente con el mismo comando.

Para que el pipeline sea de verdad una compuerta, falta una pieza fuera del archivo: la **protección de rama** (*branch protection*), o las reglas del repositorio que la reemplazan. En GitHub, la opción «exigir verificaciones de estado» (*require status checks*) hace que las verificaciones marcadas como requeridas tengan que pasar antes de fusionar en `main`; GitLab tiene la opción equivalente para los merge requests. Gonzalo marcó como requeridos los tres trabajos de `ci.yml` y una aprobación de otra persona. Desde entonces, nadie fusiona en `main` con el pipeline en rojo, ni siquiera él.

*Diagrama: **El camino de un cambio por el pipeline.** Cuatro participantes con sus líneas de vida: Diego, el repositorio, el pipeline y Gonzalo. ① Diego hace push de la rama y abre el pull request. ② El repositorio dispara el `ci.yml` del mismo commit. ③ El pipeline responde rojo en «secretos». ④ El pull request no se puede fusionar. ⑤ Diego corrige y hace push. ⑥ Corre de nuevo y la ejecución vieja se cancela. ⑦ Las siete verificaciones en verde. ⑧ Gonzalo revisa y aprueba. ⑨ La protección de rama comprueba verde y aprobación. ⑩ Con el push a `main`, el pipeline corre otra vez y guarda el artefacto. A la derecha, las fases.* ([ver el diagrama](https://aaramirez.github.io/devops/03-integracion-continua.html#03-diagrama-6))

El pipeline como código también es código que corre con permisos, y se cuida como tal. La guía de uso seguro de GitHub Actions recomienda dos cosas que `ci.yml` sigue. Dar al token del flujo el mínimo permiso: `permissions: contents: read`. Fijar cada acción de terceros al **SHA completo de su commit** y no a una etiqueta como `v7`, porque una etiqueta se puede mover a otro código; la misma página presenta ahora los archivos de bloqueo de las dependencias del flujo como la protección más fuerte, para los repositorios que puedan adoptarlos. Y una tercera sale de la propia acción de checkout: con `persist-credentials: false`, el token no queda guardado en la configuración de Git de la copia, al alcance de los pasos siguientes. Los secretos que sí necesita un pipeline, como la clave para publicar una imagen, se guardan en la plataforma (los *secrets* de GitHub o las variables protegidas de GitLab), nunca en el archivo. Y la documentación de GitHub aclara que, salvo el token del flujo, los secretos no se pasan a las ejecuciones disparadas desde un *fork*: el pull request de un desconocido no puede leerlos.

Las versiones que fija `ci.yml` (checkout 7.0.1, setup-node 7.2.0 y upload-artifact 7.0.2) se tomaron de los repositorios públicos de cada acción el 5 de diciembre de 2026. Fijar al SHA tiene un costo: las versiones no se actualizan solas. Herramientas como Dependabot o Renovate abren un pull request cuando sale una versión nueva, y ese pull request pasa por el mismo pipeline.

> **Un caso real.** **El primer mes del pipeline de pedidos.** Al principio, Gonzalo puso el pipeline en modo de solo aviso: corría en cada pull request, pero no impedía fusionar. Dos semanas después, con las pruebas que fallaban al azar ya corregidas, lo volvió obligatorio. El primer rojo de verdad fue el de la clave de la pasarela que Diego había pegado para probar un cobro: el pipeline lo frenó en el pull request, Diego la quitó y Gonzalo revocó esa clave de prueba en la consola de la pasarela, porque ya estaba en un commit de la rama. Desde entonces, cuando `main` se pone roja, lo primero del día es arreglarla.

## Lo que te llevas

**Ningún cambio llega a la rama principal sin pasar el pipeline.** Integrar seguido vuelve pequeños los conflictos y deja claro quién rompió qué; el pipeline es la revisión automática que lo hace posible. Tiene disparadores, trabajos que corren en máquinas limpias, pasos, etapas y artefactos, y se escribe igual en el fondo en GitHub Actions y en GitLab CI. La compuerta de calidad del servicio de pedidos tiene siete puertas, lo barato primero: sintaxis, análisis estático, secretos, dependencias, pruebas, cobertura con un piso de 80 % y un artefacto reproducible con su SHA-256. Cada umbral es una decisión: muy bajo deja pasar las siete pruebas saltadas, muy alto frena el cambio sano y enseña a saltarse la compuerta. Un pipeline rápido usa paralelismo, caché y matrices, y se mide antes de optimizar. Y el pipeline es código: vive junto al servicio, se revisa, se protege con permisos mínimos y acciones fijadas al SHA, y la protección de rama lo vuelve obligatorio. En el capítulo siguiente, el artefacto se vuelve una imagen de contenedor que corre igual en cualquier parte.

## Pruébate

### Pruébate

- **¿Por qué integrar al final de tres semanas es más caro que integrar cada día, si el código es el mismo?**
  Respuesta: Porque los conflictos y las fallas aparecen todos juntos y combinados, y nadie sabe qué cambio rompió qué. Integrando cada día, cada falla es pequeña y su culpable es el último cambio.
- **¿Por qué el pipeline de pedidos revisa los secretos antes de correr las pruebas?**
  Respuesta: Porque es una etapa barata que no levanta el servicio: si falla, no tiene sentido esperar a las pruebas para enterarse. Lo barato y rápido va primero.
- **Diego marca siete pruebas con `skip` y el pipeline sigue en verde en la etapa de pruebas. ¿Qué etapa lo frena y por qué?**
  Respuesta: La de cobertura: las pruebas saltadas no fallan, pero dejan de ejecutar el servicio, y la cobertura de líneas baja a 74,84 %, debajo del umbral de 80 %.
- **Una clave de la pasarela llegó a un commit de una rama que nunca se fusionó. ¿Basta con borrarla en el commit siguiente?**
  Respuesta: No. Queda en la historia de Git, en cada copia del repositorio. Hay que revocarla y crear otra.
- **¿Por qué `ci.yml` fija `actions/checkout` a un SHA de 40 caracteres y no a la etiqueta `v7.0.1`?**
  Respuesta: Porque una etiqueta puede moverse para apuntar a otro código, mientras que el SHA identifica un commit exacto. Si alguien compromete el repositorio de la acción, no puede cambiar lo que ese SHA contiene.
- **¿Qué gana un equipo con que el pipeline viva en el mismo repositorio que el servicio?**
  Respuesta: Cada commit trae su propio pipeline, los cambios al pipeline se revisan y se pueden revertir como cualquier código, y lo que corre el servicio de CI se puede reproducir en la máquina de cada persona.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un *merge queue* (cola de fusión) y qué problema resuelve cuando muchos pull requests verdes se fusionan a la vez?
   Pista: busca «merge queue GitHub» o «merge trains GitLab».
2. ¿Cómo se calcula la cobertura de ramas, y por qué el servicio tiene 92,23 % de líneas pero menos de 75 % de ramas?
   Pista: busca «branch coverage vs line coverage».
3. ¿Qué es una prueba inestable (*flaky test*) y por qué destruye la confianza en un pipeline?
   Pista: busca «flaky tests quarantine».
4. ¿Cómo funciona un runner propio (*self-hosted runner*) y qué riesgos tiene en un repositorio público?
   Pista: busca «self-hosted runners security public repositories».
5. ¿Qué es CVSS y cómo se decide si un aviso es de severidad media o alta?
   Pista: busca «CVSS v3.1 calculator».
6. ¿Qué es OIDC en un pipeline y cómo evita guardar claves de la nube como secretos?
   Pista: busca «GitHub Actions OpenID Connect».

## Para saber más

### Para saber más

- [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html) · Martin Fowler, la descripción clásica de la práctica, revisada en 2024, en inglés
- [Capabilities: Continuous integration](https://dora.dev/capabilities/continuous-integration/) · la capacidad de integración continua según DORA, con cómo medirla, en inglés
- [Workflow syntax for GitHub Actions](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · cada palabra de un flujo de trabajo de GitHub, en inglés
- [CI/CD YAML syntax reference](https://docs.gitlab.com/ci/yaml/) · cada palabra de .gitlab-ci.yml, en inglés
- [Secure use reference](https://docs.github.com/en/actions/reference/security/secure-use) · permisos mínimos, acciones fijadas al SHA y secretos en GitHub Actions, en inglés
- [OSV API](https://google.github.io/osv.dev/api/) · cómo consultar la base pública de vulnerabilidades, en inglés
