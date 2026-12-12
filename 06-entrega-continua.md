---
titulo: "Entrega y despliegue continuo"
curso: "DevOps"
posicion: "Capítulo 06 de 12"
url: https://aaramirez.github.io/devops/06-entrega-continua.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Entrega y despliegue continuo

*La versión 1.5.0 del servicio de pedidos pasó la integración continua, ya es una imagen y el clúster sabe correrla. Falta el paso que da miedo: llevarla a los usuarios. Este capítulo recorre la diferencia entre entregar y desplegar, la promoción de un mismo artefacto entre ambientes, la firma, el SBOM y la procedencia que prueban de dónde salió, los despliegues gradual, azul y verde y canario, las feature flags que separan desplegar de lanzar, GitOps con Argo CD y Flux, las formas de revertir en segundos y las migraciones de base de datos que no impiden volver atrás. Gonzalo Zambrano despliega la 1.5.0 como canario, el análisis automático la revierte en el 25 % y la 1.5.1 llega a todos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/06-entrega-continua.html.

## Entrega continua frente a despliegue continuo

Diego Paz fusionó en `main` el commit `feat(pedidos): filtrar la lista por canal`. El pipeline del [capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html) corrió las pruebas, la cobertura y el análisis de secretos; el [capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html) dejó la imagen `registro.tienda.ejemplo.com/plataforma/pedidos:1.5.0`, y el [capítulo 5](https://aaramirez.github.io/devops/05-kubernetes.html) explicó cómo la corre el clúster. Ahora le toca a Gonzalo Zambrano: que Olga Montoya pueda filtrar los pedidos de la app en su panel sin que Renata Ortiz note nada raro al comprar.

Durante años, ese paso era una «noche de pase a producción»: una vez al mes, con una lista de cuarenta cambios, un documento de veinte páginas y gente despierta hasta las tres. Si algo fallaba, nadie sabía cuál de los cuarenta cambios era el culpable. Este capítulo trata de lo contrario: pasar a producción tan seguido y en pasos tan pequeños que deje de ser un evento.

> **Imagínalo así.** En la cocina de un restaurante, el plato terminado se deja en el pase, la repisa entre la cocina y el salón. En una cocina, el plato espera ahí hasta que el jefe de sala decide llevarlo; en otra, una cinta lo lleva a la mesa apenas sale. En las dos el plato está listo y probado. Lo que cambia es si alguien decide el último tramo.

La **entrega continua** (*continuous delivery*) es la práctica de mantener cada cambio que pasa el pipeline listo para ir a producción en cualquier momento. El último paso existe, pero es un botón: una persona decide cuándo. Jez Humble y David Farley la describieron en su libro *Continuous Delivery*, de 2010. El **despliegue continuo** (*continuous deployment*) quita el botón: todo cambio que pasa las etapas automáticas llega a producción solo, sin intervención.

Ninguna de las dos significa «sin control». El control se mueve de una reunión al pipeline: las pruebas, los análisis, las firmas y los criterios de reversión deciden con las mismas reglas cada vez. Tienda Ejemplo hace entrega continua hacia producción, con la aprobación de Gonzalo, y despliegue continuo hacia `desarrollo` y `pruebas`.

*Diagrama: **Entrega continua y despliegue continuo.** Dos franjas con las mismas etapas, de izquierda a derecha: commit, integración continua, imagen firmada, `pruebas`, `preproduccion` y `produccion`. En la franja de arriba, la entrega continua, entre `preproduccion` y `produccion` hay un botón con la mano de Gonzalo: «aprobar». En la de abajo, el despliegue continuo, la misma flecha es automática. Debajo de las dos, una barra común: «el control está en el pipeline: pruebas, firmas, análisis y reversión». Al pie, dónde vive esto hoy: los ambientes con aprobación de GitHub Actions y GitLab, y la etapa de entrada manual de Jenkins (ejemplos del mercado).* ([ver el diagrama](https://aaramirez.github.io/devops/06-entrega-continua.html#06-diagrama-1))

Una tercera palabra completa el vocabulario: **desplegar** (*deploy*) es poner el código nuevo a correr en producción; **lanzar** (*release*) es que los usuarios vean la función. Se pueden separar, y ese es el tema de las feature flags, más adelante. La frecuencia de despliegue y el tiempo de entrega son dos de las métricas DORA del [capítulo 1](https://aaramirez.github.io/devops/01-que-es-devops.html); la entrega continua es la forma de mover las dos sin subir la tasa de fallos.

## Promover el mismo artefacto entre ambientes

Tienda Ejemplo tiene cuatro ambientes: `desarrollo`, `pruebas`, `preproduccion` y `produccion`. La tentación es construir la imagen de nuevo en cada uno, «con su configuración». Es un error: si la imagen de producción se construyó otro día, una dependencia pudo cambiar de versión y lo que se probó no es lo que se despliega.

La regla es **construir una vez y promover muchas**. La **promoción** (*promotion*) es mover el mismo artefacto, byte por byte, de un ambiente al siguiente cuando pasa las verificaciones del anterior. Lo que cambia entre ambientes no va dentro de la imagen: la dirección de la base, el nivel de los logs y los secretos llegan desde afuera, por variables de entorno, el *ConfigMap* y el *Secret* del capítulo 5.

Para que «el mismo» sea verificable, la imagen se nombra por su **digest** (*digest*), el SHA-256 de su manifiesto. Una etiqueta como `:1.5.0` es un nombre que alguien puede volver a apuntar a otra imagen; el digest no, porque cambia si cambia un solo byte:

```
registro.tienda.ejemplo.com/plataforma/pedidos:1.5.0
registro.tienda.ejemplo.com/plataforma/pedidos@sha256:df0053031c9bb3273b0f4efb0e3fa8ec5a4cc7bb48115d559b45f3a140bfa8a3
```

Promover, entonces, es cambiar una referencia: el archivo de despliegue de `preproduccion` pasa a decir ese digest. Ese archivo vive en Git, y de ahí sale GitOps, dos secciones más abajo.

*Diagrama: **Un artefacto, cuatro ambientes.** Arriba, el pipeline construye una sola vez la imagen 1.5.0, con su digest `sha256:df00…`. De izquierda a derecha, cuatro ambientes: `desarrollo`, `pruebas`, `preproduccion` y `produccion`. En los cuatro está la misma imagen, con el mismo digest; entre uno y otro, debajo de la flecha, lo que se verifica para pasar: pruebas automáticas, pruebas de humo, y la firma con la aprobación. En la parte baja de cada ambiente, en otro color, lo único que cambia: la configuración que llega de afuera (la base, los datos de prueba, los secretos). Abajo, tachado en naranja, el antipatrón: construir de nuevo para producción.* ([ver el diagrama](https://aaramirez.github.io/devops/06-entrega-continua.html#06-diagrama-2))

## Firmar y verificar en el pipeline: el SBOM, las firmas con Sigstore y los niveles SLSA

El digest garantiza que la imagen no cambió, pero no dice *quién* la hizo. Si alguien con acceso al registro sube otra imagen y cambia la etiqueta, o si un paso del pipeline queda comprometido, producción correría código que nadie revisó. Cómo son esos ataques a la cadena de suministro (dependencias falsas, constructores comprometidos, casos reales) está en [Seguridad informática, cap. 11 «Ataques a la cadena de suministro»](https://aaramirez.github.io/seguridad-informatica/temario.html); aquí va lo que el pipeline hace para frenarlos.

> **Imagínalo así.** Una caja de medicamentos trae tres cosas: la lista de componentes, el lote con la planta donde se fabricó y un sello que se rompe si alguien la abre. La farmacia no la recibe si falta alguna. El SBOM es la lista de componentes, la procedencia es el lote y la planta, y la firma es el sello.

Un **SBOM** (*Software Bill of Materials*, lista de materiales del software) enumera todo lo que trae un artefacto: bibliotecas, versiones, paquetes de la imagen base y sus sumas. Sirve el día que se publica una vulnerabilidad en una biblioteca: en lugar de preguntar a cada equipo, se busca en los SBOM qué imágenes la contienen. Hay dos formatos abiertos: **CycloneDX**, de OWASP, cuya versión 1.7 salió en octubre de 2025 y es la norma ECMA-424, y **SPDX**, de la Linux Foundation. El SBOM del proyecto es CycloneDX en JSON. Como el servicio no tiene dependencias de npm, lista sus tres archivos con su SHA-256; en un proyecto real aparecerían las bibliotecas con su identificador de paquete.

La **firma digital** (*digital signature*) se hace con una clave privada y se comprueba con la pública: si el contenido cambió, o si lo firmó otra clave, la comprobación falla. Cómo funcionan por dentro las firmas y las curvas como Ed25519 está en [Criptografía](https://aaramirez.github.io/criptografia/temario.html). El problema práctico es la clave privada: hay que guardarla, rotarla y rezar para que no se filtre. **Sigstore**, un proyecto de la OpenSSF, lo resuelve con la **firma sin claves** (*keyless signing*):

1. **Cosign**, la herramienta de línea de comandos, crea un par de claves de un solo uso.
2. **Fulcio**, una autoridad de certificados, emite un certificado de corta vida que ata esa clave a una identidad verificada con OIDC: «el pipeline `entrega` del repositorio `pedidos`».
3. Cosign firma el digest y la clave privada se descarta.
4. **Rekor**, un **registro de transparencia** (*transparency log*) público y de solo agregar, anota la firma, el digest y el certificado.

Al verificar ya no se pregunta «¿coincide con esta clave?», sino «¿la firmó este pipeline de este repositorio, y está en Rekor?». El archivo `lectura/promover.yml` del proyecto muestra esos pasos en GitHub Actions, para leer.

Falta la **procedencia** (*provenance*): una declaración de cómo se construyó el artefacto, con qué constructor, desde qué commit y con qué parámetros. **SLSA** (*Supply-chain Levels for Software Artifacts*, niveles de la cadena de suministro de los artefactos, que se pronuncia «salsa») define qué tan confiable es esa procedencia. Su versión vigente es la 1.2, aprobada en noviembre de 2025, que suma una vía para el código fuente a la vía de construcción (*Build track*). Los niveles de construcción son cuatro:

| Nivel | Qué exige | Contra qué protege |
|---|---|---|
| Build L0 | Nada | Nada: compilaciones de prueba |
| Build L1 | Hay procedencia que dice quién construyó, cómo y con qué entradas | Errores; es fácil de falsificar |
| Build L2 | La construcción corre en una plataforma alojada que genera y firma la procedencia | Alteraciones después de construir |
| Build L3 | La plataforma está endurecida: una ejecución no influye en otra y los pasos del usuario no ven la clave que firma | Alteraciones durante la construcción |

Cada una de estas piezas viaja como una **atestación** (*attestation*): una declaración firmada sobre un artefacto, con su digest como sujeto. El formato común es una declaración in-toto dentro de un sobre firmado. Y la verificación ocurre dos veces: en el pipeline, antes de promover, y en el clúster, donde un controlador de admisión (Kyverno o el *policy-controller* de Sigstore, ejemplos del mercado) se niega a correr una imagen sin firma válida.

*Diagrama: **La cadena de confianza: construir, describir, firmar y verificar.** De izquierda a derecha: ① el pipeline construye la imagen y calcula el digest del manifiesto; ② genera el SBOM (CycloneDX) y la procedencia (SLSA); ③ firma el digest y las dos atestaciones; ④ todo sube al registro, al lado de la imagen; ⑤ antes de promover, la verificación recalcula cada capa, compara el manifiesto, comprueba las firmas y la política («la construyó el pipeline de `main`»); ⑥ si todo pasa, `produccion` apunta al digest. Abajo, en naranja, el camino de una imagen alterada: una capa cambia, su SHA-256 ya no coincide con el manifiesto y la promoción se detiene en el paso ⑤.* ([ver el diagrama](https://aaramirez.github.io/devops/06-entrega-continua.html#06-diagrama-3))

La carpeta `cap06_entrega_continua/firma/` hace toda la cadena con `node:crypto`, sin instalar cosign: la firma es Ed25519 con una clave guardada en `dist/claves/` y las atestaciones van en sobres DSSE con declaraciones in-toto, el mismo formato que produce `cosign attest`. La imagen tiene el diseño de la especificación OCI, simplificado: cada capa es un archivo del proyecto y no un `tar`.

### Práctica (en la terminal): Firmar, alterar y verificar

Vas a construir la imagen de la 1.5.0, firmarla con su SBOM y su procedencia, promoverla, alterarla y ver cómo la verificación la detiene. Necesitas Node 22.18 o más nuevo; si todavía no tienes el proyecto, las tres primeras líneas lo descargan.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
tar -xf pedidos-devops.zip
cd pedidos-devops
node cap06_entrega_continua/firma/firmar.mjs
node cap06_entrega_continua/firma/verificar.mjs --promover produccion
node cap06_entrega_continua/firma/alterar.mjs
node cap06_entrega_continua/firma/verificar.mjs --promover produccion

# macOS y Linux
curl -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
unzip pedidos-devops.zip
cd pedidos-devops
node cap06_entrega_continua/firma/firmar.mjs
node cap06_entrega_continua/firma/verificar.mjs --promover produccion
node cap06_entrega_continua/firma/alterar.mjs
node cap06_entrega_continua/firma/verificar.mjs --promover produccion
```

1. Abre `cap06_entrega_continua/dist/sbom.cdx.json` y busca `specVersion` y los tres `hashes`.
2. Corre otra vez `firmar.mjs` y después `alterar.mjs --manifiesto`, que también reescribe el manifiesto, y verifica de nuevo.

**Qué observar:** la primera verificación marca `[ok]` en sus 11 comprobaciones y termina en «produccion usa ahora …pedidos@sha256:df0053031c9b…». Si no cambiaste ningún archivo, tus digests son los mismos que los del texto. Después de alterar, la capa 3 dice `esperado sha256:ec1acd34aba7…, calculado sha256:b4021eb6c9c6…`, la salida termina en «Verificación fallida: no se promueve a produccion» y el código de salida es 1, lo que pondría roja la etapa de un pipeline. En el paso 2 las capas cuadran, pero la firma y las dos atestaciones siguen hablando del digest viejo: quien altera la imagen no puede rehacer la firma sin la clave privada.

> **Laboratorio interactivo: Un artefacto alterado: cambia una capa de la imagen firmada y mira cómo la verificación detiene la promoción**
>
> Elige qué capa altera el atacante (el código del servicio, los datos o el `package.json`) y si además reescribe el manifiesto. Mira cómo cambia el SHA-256 de la capa, qué comprobaciones de la verificación se ponen rojas y si la imagen llega a `produccion`. Los digests se calculan de verdad en tu navegador sobre capas de ejemplo cortas; la firma es simulada.
>
> Las capas son cortas, de ejemplo; su SHA-256 se calcula de verdad en tu navegador. La firma es simulada: guarda el digest del manifiesto que firmó el pipeline, y sin la clave privada nadie puede firmar otro. La práctica «Firmar, alterar y verificar» hace lo mismo con Ed25519 sobre las capas reales del proyecto.
>
> Se usa en la página: https://aaramirez.github.io/devops/06-entrega-continua.html#06-lab-3

## Despliegue gradual (*rolling*), azul y verde, y canario

Firmada y verificada, la 1.5.0 puede entrar. La pregunta es cómo reemplazar a la 1.4.0 mientras Renata está comprando.

> **Imagínalo así.** Un restaurante que cambia su menú tiene tres caminos. Puede cambiar los platos mesa por mesa, durante el servicio. Puede montar una segunda cocina idéntica con el menú nuevo y, a una hora, mandar todas las comandas allí. O puede servir el plato nuevo solo en dos mesas, mirar las caras y, si gusta, ofrecerlo en más.

El **despliegue gradual** (*rolling update*) es el primer camino y la estrategia por omisión del *Deployment* de Kubernetes. El clúster crea pods nuevos y apaga viejos de a poco; por omisión, puede tener hasta un 25 % de pods de más (`maxSurge`) y hasta un 25 % sin servir (`maxUnavailable`). Un pod nuevo recibe tráfico solo cuando su prueba de disponibilidad, `/salud/lista`, responde 200. Es barato y no necesita nada extra, pero durante minutos conviven las dos versiones y no hay forma de decir «solo el 5 % de los usuarios».

El **despliegue azul y verde** (*blue-green deployment*) es la segunda cocina. Martin Fowler lo describió en 2010: dos ambientes de producción lo más parecidos posible, uno con tráfico (azul, la 1.4.0) y otro libre (verde, la 1.5.0). Se prueba el verde con calma y se cambia el enrutador de una vez; si algo falla, se vuelve a cambiar. La reversión es instantánea, pero cuesta el doble de capacidad mientras dura, y el cambio es todo o nada: si la 1.5.0 tiene un error, lo ven todos hasta que alguien regresa el enrutador.

El **despliegue canario** (*canary release*) es el plato en dos mesas. El nombre viene de los mineros que bajaban un canario a la mina de carbón: si había gas, el pájaro caía antes que ellos. Danilo Sato lo describió en 2014 en el sitio de Fowler. La versión nueva recibe primero una porción pequeña del tráfico; se mide, y la porción crece solo si las métricas se ven bien. Lo que lo vuelve poderoso es el **análisis automático** (*automated analysis*): una regla escrita antes del despliegue que compara las métricas del canario con un umbral y revierte sin esperar a que alguien mire un panel. Argo Rollouts y Flagger lo hacen en Kubernetes con métricas de Prometheus, y las mallas de servicios o los balanceadores de la nube reparten el tráfico por pesos (ejemplos del mercado).

*Diagrama: **Tres maneras de reemplazar la 1.4.0 por la 1.5.0.** Tres columnas; en las tres, la 1.4.0 va en azul, la 1.5.0 en verde y el tiempo corre hacia abajo. Gradual: tres pods azules que se vuelven verdes de uno en uno; las dos versiones conviven unos minutos. Azul y verde: dos grupos completos de tres pods y un enrutador que apunta al azul y luego, de una vez, al verde. Canario: barras con el reparto del tráfico, 90/10, 75/25, 50/50 y 0/100, con la tasa de 5xx medida en cada escalón; si pasa de 1 %, el peso del canario vuelve a 0. Debajo, una fila por pregunta: quién ve un error (todos poco a poco, todos de golpe, solo una parte), cuánto cuesta y cómo se revierte.* ([ver el diagrama](https://aaramirez.github.io/devops/06-entrega-continua.html#06-diagrama-4))

El canario de Tienda Ejemplo tiene sus criterios por escrito, en `canario/analisis.mjs`: escalones de 10, 25, 50 y 100 %; en cada uno, 200 peticiones por el enrutador; si el canario recibió menos de 10, esperar, y si su tasa de respuestas 5xx pasa de 1 %, revertir. La tasa sale de `/metrics`, el contador `http_peticiones_total` del servicio, leído antes y después de cada escalón:

```
export function decidir({ total, errores }, { umbral = 0.01, minimo = 10 } = {}) {
  const tasa = total ? errores / total : 0;
  if (total < minimo) return { decision: "esperar", tasa };
  if (tasa > umbral) return { decision: "revertir", tasa };
  return { decision: "seguir", tasa };
}
```

El 1 % no es el SLO de 99,9 % del servicio: es un umbral de alarma para unos pocos cientos de peticiones, donde un solo error ya pesa. Cómo se elige un umbral a partir del presupuesto de error está en el [capítulo 10](https://aaramirez.github.io/devops/10-sre.html).

### Práctica (en la terminal): Un canario que se revierte solo

Vas a desplegar la 1.5.0 como canario de verdad: dos procesos del servicio, uno con `FALLAR=5` para simular un error que se coló, un enrutador por pesos y el análisis automático. Desde la carpeta `pedidos-devops`, con los puertos 8000, 8001 y 8002 libres:

```
node cap06_entrega_continua/canario/canario.mjs
node cap06_entrega_continua/canario/canario.mjs --version 1.5.1 --fallar 0
```

1. En la primera corrida, compara cuántas peticiones recibió el canario en el 10 % y cuántas en el 25 %.
2. En la segunda, mira la última línea: qué versión responde ahora en el puerto 8000.

**Qué observar:** en la primera, el 10 % manda 21 de 200 peticiones al canario y ninguna falla: con tan poco tráfico, el error del 5 % todavía no aparece. En el 25 %, 63 peticiones con una respuesta 503 dan 1,6 %, y el análisis dice `revertir`: el peso vuelve a 0 y `/version` responde 1.4.0. Solo 1 de las 400 peticiones de la prueba vio un error. La segunda corrida, con la corrección, pasa los cuatro escalones y termina con «Ahora http://127.0.0.1:8000/version responde 1.5.1.». Las cifras se repiten en cada corrida porque el enrutador y el canario usan azar con semilla; en producción, con tráfico real, varían.

> **Laboratorio interactivo: Un despliegue canario con reversión: sube el porcentaje de tráfico, mira los errores y revierte cuando se disparan**
>
> Elige la versión del canario (la 1.5.0 con fallas o la 1.5.1 corregida) y sube el tráfico escalón por escalón. Mira cuántas peticiones van a cada versión, cuántas fallan y la tasa contra el umbral de 1 %. Apaga el análisis automático y sigue subiendo para ver cuántos errores más llegan a los usuarios, o despliega a todos de una vez para comparar. El tráfico y las fallas son simulados con las mismas semillas de `canario.mjs`, así que dan las mismas cifras que la práctica.
>
> Simulado con las semillas de `canario/canario.mjs`: el enrutador manda cada petición al canario con probabilidad igual al peso, y la 1.5.0 falla el 5 % de las peticiones (`FALLAR=5`). 200 peticiones por escalón. Criterio: revertir si la tasa de 5xx del canario pasa de 1 % con 10 peticiones o más.
>
> Se usa en la página: https://aaramirez.github.io/devops/06-entrega-continua.html#06-lab-1

## *Feature flags*: separar desplegar de lanzar

El canario controla qué *versión* recibe cada petición. A veces se quiere algo más fino: que la versión nueva esté en todos los pods, pero que la función nueva la vea solo el equipo. Para eso está una **feature flag** (*feature flag* o *feature toggle*, bandera de función): un `if` en el código que pregunta, en cada petición, si esta función está encendida para esta persona. La 1.5.0 puede desplegarse con el filtro por canal apagado; el despliegue no cambia nada visible. El lanzamiento es encender la bandera.

La bandera `filtro-por-canal` del proyecto, en `flags/flags.json`, sigue el orden de evaluación de casi todas las herramientas:

1. **El interruptor general.** Apagada, no la ve nadie: es la reversión más rápida que existe.
2. **La lista de usuarios.** Diego, Gonzalo, Olga y Esteban la ven primero.
3. **Las reglas por atributo.** Quien compra desde Quito, como Renata, la ve.
4. **El porcentaje.** Del resto, el 10 %.

El porcentaje no se sortea en cada petición, porque entonces Martina García vería el filtro en una pantalla y no en la siguiente. Se calcula un hash del nombre de la bandera y del usuario y se toma el resto de dividir por 100: una **cubeta** (*bucket*) de 0 a 99 que nunca cambia. Si la cubeta es menor que el porcentaje, la persona está adentro. Martina cae en la 84: no lo ve con el 10 % ni con el 25 %, y subir el porcentaje solo suma gente, nunca quita.

```
const c = cubeta(nombre, usuario.id); // FNV-1a("filtro-por-canal:martina.garcia") % 100 = 84
return c < b.porcentaje ? { activa: true, motivo: `porcentaje (cubeta ${c} < ${b.porcentaje})` }
                        : { activa: false, motivo: `porcentaje (cubeta ${c} ≥ ${b.porcentaje})` };
```

Pete Hodgson, en su artículo de 2017 sobre el tema, separa cuatro tipos de banderas según cuánto viven: las de **lanzamiento** (*release toggles*), que esconden una función a medio lanzar y deben morir en semanas; las de **experimento** (*experiment toggles*), para pruebas A/B; las de **operación** (*ops toggles*), como `modo-degradado`, que apaga las recomendaciones cuando el servicio está saturado; y las de **permisos** (*permissioning toggles*), para funciones de pago o de prueba. Cada bandera es un `if` más que probar con las dos ramas, y Hodgson las llama inventario con costo. Por eso la de lanzamiento lleva fecha de vencimiento (`"vence": "2027-01-31"`) y la función `vencidas()` del proyecto la señala cuando se pasa.

Las banderas viven en un servicio aparte que el código consulta, para cambiarlas sin desplegar: LaunchDarkly, Unleash, Flagsmith o ConfigCat son ejemplos del mercado, y **OpenFeature**, un proyecto de la CNCF, define una API común para no atarse a ninguno.

> **Un caso real.** **Una bandera reutilizada y un servidor olvidado.** El 1 de agosto de 2012, Knight Capital, una firma de corretaje de Estados Unidos, acumuló en unos 45 minutos posiciones que terminaron costándole más de 460 millones de dólares. Según la orden de la SEC de 2013, el código nuevo reutilizaba una bandera que años antes activaba una función retirada, «Power Peg», cuyo código seguía en los servidores. El despliegue se hizo a mano en ocho servidores y un técnico no copió el código nuevo en uno; nadie revisó ese despliegue ni había un procedimiento escrito que lo pidiera. Al encender la bandera, siete servidores hicieron lo nuevo y el octavo despertó el código viejo, que mandó millones de órdenes. Tres lecciones del capítulo en un solo caso: borrar el código muerto, no reutilizar banderas y desplegar el mismo artefacto en todos lados de forma automática y verificada.

> **Laboratorio interactivo: Enciende una *feature flag* para un grupo de usuarios y mira quién ve qué**
>
> Una cuadrícula de 100 personas: el equipo interno, Renata, Martina y 94 clientes de ejemplo de cinco ciudades. Enciende o apaga `filtro-por-canal`, activa la lista del equipo y la regla de Quito, y sube el porcentaje. Cada cuadro muestra si esa persona ve el filtro y por qué. La cubeta de cada persona se calcula con el mismo hash FNV-1a de `flags.mjs`.
>
> La cubeta de cada persona es `FNV-1a("filtro-por-canal:usuario") % 100`, la misma de `flags/flags.mjs`. Las personas y sus ciudades son de ejemplo. Empieza como dice `flags.json`: la lista del equipo, la regla de Quito y el 10 % del resto. Toca un cuadro para ver por qué esa persona ve o no el filtro.
>
> Se usa en la página: https://aaramirez.github.io/devops/06-entrega-continua.html#06-lab-2

## GitOps con Argo CD y Flux

En el canario, Gonzalo movía el peso con un programa. ¿Y si alguien lo cambia a mano a medianoche, o un clúster se recrea desde cero? ¿Dónde está escrito cómo *debería* estar producción?

> **Imagínalo así.** Un edificio tiene planos aprobados en la municipalidad. Si alguien tira una pared sin permiso, el inspector compara con los planos y ordena reconstruirla. Para cambiar el edificio no se golpea una pared: se aprueba un plano nuevo.

**GitOps** es operar la infraestructura con Git como única fuente del estado deseado. El grupo de trabajo OpenGitOps lo resume en cuatro principios: el estado deseado es **declarativo**; está **versionado e inmutable**, con su historia completa; un agente lo **trae automáticamente** desde su fuente, y lo **reconcilia continuamente**, comparando lo deseado con lo real y corrigiendo la diferencia. Es el bucle de reconciliación del capítulo 5, con Git como entrada.

La diferencia con un pipeline clásico está en la dirección. En el modelo de empuje (*push*), el pipeline tiene credenciales del clúster y ejecuta `kubectl apply`; si el pipeline se compromete, también el clúster. En el modelo de tirón (*pull*) de GitOps, un agente dentro del clúster lee Git y aplica: el pipeline solo escribe en un repositorio. Tienda Ejemplo separa el código, en `git.tienda.ejemplo.com/plataforma/pedidos`, de los despliegues, en `git.tienda.ejemplo.com/plataforma/despliegues`. Promover la 1.5.0 a `produccion` es una pull request que cambia un digest en `pedidos/produccion`; revertir es `git revert` de ese commit.

Los dos agentes más usados son **Argo CD** y **Flux**, ambos graduados en la CNCF a fines de 2022. Argo CD trae una interfaz web que muestra cada recurso como sincronizado o fuera de sincronía; Flux es un conjunto de controladores sin interfaz propia. La aplicación de Argo CD para `pedidos`, en `lectura/argocd-application.yaml`:

```
spec:
  source:
    repoURL: https://git.tienda.ejemplo.com/plataforma/despliegues.git
    targetRevision: main
    path: pedidos/produccion
  destination:
    server: https://kubernetes.default.svc
    namespace: tienda
  syncPolicy:
    automated:
      prune: true      # borra lo que ya no está en Git
      selfHeal: true   # deshace los cambios hechos a mano en el clúster
```

Una **deriva** (*drift*) es la diferencia entre el clúster y Git que nadie pidió: un `kubectl scale` de emergencia, una variable cambiada a mano. Con `selfHeal`, el agente la deshace; sin él, la muestra y espera.

*Diagrama: **El bucle de GitOps.** A la izquierda, Diego y el pipeline escriben en el repositorio de despliegues: una pull request cambia el digest de `pedidos` en `produccion`. En el centro, el agente (Argo CD o Flux) dentro del clúster hace un círculo de cuatro flechas: ① trae el estado deseado de Git, ② observa el estado actual del espacio de nombres `tienda`, ③ compara, ④ aplica la diferencia. A la derecha, el clúster con el *Deployment* `pedidos` de 3 réplicas. Abajo, en naranja, una mano que cambia las réplicas a 1 con `kubectl`: la deriva; una flecha del agente la devuelve a 3. Arriba, tachada, la flecha del modelo de empuje: el pipeline con credenciales del clúster.* ([ver el diagrama](https://aaramirez.github.io/devops/06-entrega-continua.html#06-diagrama-5))

### Práctica (en la terminal): GitOps: Git manda, el clúster obedece

Vas a usar el reconciliador del proyecto: el estado deseado está en `gitops/deseado/produccion.json` (lo que estaría en Git) y el «clúster» es `dist/cluster/produccion.json`. Desde la carpeta `pedidos-devops`:

```
node cap06_entrega_continua/gitops/reconciliar.mjs
node cap06_entrega_continua/gitops/reconciliar.mjs --solo-mirar
node cap06_entrega_continua/gitops/reconciliar.mjs
```

1. Corre la primera línea. Después abre `cap06_entrega_continua/gitops/deseado/produccion.json`, cambia `pedidos:1.4.0` por `pedidos:1.5.0`, guarda y corre la segunda y la tercera.
2. Ahora abre `cap06_entrega_continua/dist/cluster/produccion.json`, cambia `"replicas": 3` por `1` (la deriva) y corre otra vez la tercera línea.
3. Vuelve a poner `1.4.0` en el archivo deseado y corre la tercera línea: es la reversión.

**Qué observar:** la primera pasada crea tres recursos (`Deployment`, `Service` y `HorizontalPodAutoscaler`). En el paso 1, `--solo-mirar` muestra «Diferencias (sin aplicar)» con `imagen …/pedidos:1.4.0 → …/pedidos:1.5.0`, y la pasada normal la aplica; una más diría «Sincronizado». En el paso 2 la salida es `replicas 1 → 3`: el cambio a mano no sobrevive. En el paso 3, revertir es editar el estado deseado, no tocar el clúster; con Git de verdad sería `git revert`.

## Revertir rápido

Ningún análisis atrapa todo. Lo que distingue a un equipo que despliega seguido no es que nunca falle, sino que se recupera en minutos: es el tiempo de recuperación de las métricas DORA. Gonzalo tiene, de la más rápida a la más lenta, estas palancas:

| Palanca | Cuánto tarda | Qué necesita |
|---|---|---|
| Apagar la feature flag | Segundos | Que la función esté detrás de una bandera |
| Devolver el peso del canario a 0 | Segundos | Que la versión anterior siga corriendo |
| Mover el enrutador de verde a azul | Segundos | El ambiente azul todavía encendido |
| `git revert` en el repositorio de despliegues | Lo que tarde el agente en reconciliar | GitOps |
| `kubectl rollout undo deployment/pedidos -n tienda` | Lo que tarde un despliegue gradual | El *ReplicaSet* anterior (Kubernetes guarda 10 por omisión) |
| Corregir y desplegar la 1.5.1 | Lo que tarde el pipeline completo | Un pipeline rápido |

La última se llama **avanzar con la corrección** (*roll forward*). A veces es la única salida, por ejemplo cuando la base ya cambió, pero bajo presión es la más riesgosa: es código nuevo escrito con prisa. Por eso la regla de Tienda Ejemplo es revertir primero y corregir con calma después. Y tres condiciones hacen que revertir funcione: la versión anterior sigue disponible por su digest; los criterios para revertir se escribieron antes del despliegue, no durante el incidente; y la base de datos sigue siendo compatible con el código viejo, que es el tema de la sección siguiente. Ensayar la reversión, como un simulacro de incendio, es parte del [capítulo 10](https://aaramirez.github.io/devops/10-sre.html), y el registro y la aprobación de cada cambio en producción, del [capítulo 11](https://aaramirez.github.io/devops/11-cambios-en-produccion.html).

## Migraciones de base de datos compatibles hacia atrás

Revertir el código es fácil porque el código no tiene memoria. La base sí: si la 1.5.0 borró una columna, volver a la 1.4.0 no la trae de vuelta. Y durante un despliegue gradual o un canario, las dos versiones leen y escriben **la misma base al mismo tiempo**. Cómo se escriben y aplican las migraciones versionadas, con sus archivos numerados y sus transacciones, está en [Backend y APIs, cap. 9](https://aaramirez.github.io/backend/09-persistencia.html). Aquí va la estrategia de despliegue.

Supón que el equipo quiere pasar la columna `total` de la tabla `pedidos`, un número con decimales, a `total_centavos`, un entero, para no arrastrar errores de coma flotante. Renombrarla de una vez rompe la versión que todavía corre. La técnica es **expandir y contraer** (*expand and contract*, también llamada *parallel change*), que Danilo Sato describió en 2014 con tres fases: expandir, migrar y contraer. En despliegues, cada fase se parte en pasos que se pueden revertir uno por uno:

1. **Expandir:** una migración agrega `total_centavos`, vacía. El código de hoy (A) la ignora.
2. Se despliega B, que **escribe en las dos** columnas y sigue leyendo `total`.
3. Se **rellenan** los pedidos viejos: el 59521 de Renata queda con 17370.
4. Se despliega C, que **lee** `total_centavos` y sigue escribiendo las dos.
5. Se despliega D, que **deja de escribir** `total`.
6. **Contraer:** días después, una migración borra `total`.

*Diagrama: **Expandir y contraer, paso a paso.** Siete columnas: hoy y los pasos 1 a 6. Arriba, las columnas de la tabla `pedidos` en cada momento; con borde punteado, una columna todavía incompleta (`total_centavos` vacía o solo en los pedidos nuevos, y `total` cuando ya nadie la escribe). Abajo, un carril por versión del código, A, B, C y D: verde donde funciona contra la base y gris donde fallaría, con un punto en la versión que corre. En cada columna funcionan la versión que corre y la anterior, a la que se puede volver. Abajo, en naranja, el atajo: renombrar de una vez deja a la versión A, que todavía atiende pedidos durante el despliegue, sin su columna.* ([ver el diagrama](https://aaramirez.github.io/devops/06-entrega-continua.html#06-diagrama-6))

El proyecto prueba cada paso con una base de juguete en memoria y las cuatro versiones:

```
node cap06_entrega_continua/migracion/expandir-contraer.mjs
node cap06_entrega_continua/migracion/expandir-contraer.mjs --atajo
```

La tabla que imprime muestra que, en cada paso del recorrido seguro, funcionan la versión que corre y la anterior; con `--atajo`, la versión A falla con `la columna total no existe` apenas corre la migración. Dos reglas salen de ahí: nunca se cambia el esquema de forma incompatible en el mismo despliegue que el código que lo necesita, y la contracción espera hasta que nadie vaya a volver atrás.

> **En la práctica.** **El jueves de la 1.5.0.** El miércoles, Gonzalo aprueba la promoción a `preproduccion`; la verificación de la firma pasa y las pruebas de humo también. El jueves 3 de diciembre a las 09:00, al abrir la ventana de cambios, arranca `produccion`: el Rollout empieza en el 10 % con la bandera `filtro-por-canal` apagada, así que nadie ve nada nuevo. A las 09:12, en el 25 %, el análisis encuentra respuestas 503 por encima del 1 % y revierte solo; Gonzalo se entera por el aviso del canal del equipo, no por un cliente. Diego encuentra el error, una consulta que fallaba cuando la lista venía vacía, y lo corrige con `fix(pedidos): lista vacía con el filtro por canal`. La 1.5.1 pasa los cuatro escalones esa tarde, con la misma solicitud de cambio ([capítulo 11](https://aaramirez.github.io/devops/11-cambios-en-produccion.html)). El viernes, Olga y Esteban prueban el filtro con la bandera encendida solo para el equipo; el lunes se enciende para Quito y el 10 % del resto. Nadie se quedó despierto.

## Lo que te llevas

**Despliegue azul y verde, canario y *feature flags*: cambios pequeños, graduales y reversibles.** La entrega continua deja cada cambio listo para producción y deja el último paso en un botón; el despliegue continuo quita el botón, y en los dos el control vive en el pipeline. Se construye una vez y se promueve el mismo artefacto por su digest, con la configuración de cada ambiente afuera. El SBOM dice qué trae la imagen, la procedencia dice cómo se construyó y la firma prueba que nadie la cambió; Sigstore firma sin claves guardadas con Fulcio y Rekor, y SLSA 1.2 mide qué tan confiable es la procedencia. El despliegue gradual es barato, el azul y verde revierte al instante y el canario expone solo a una parte, con un análisis que revierte solo, como el que detuvo la 1.5.0 en el 25 %. Las feature flags separan desplegar de lanzar, con cubetas estables y fecha de vencimiento. GitOps pone el estado deseado en Git y un agente lo reconcilia, deriva incluida. Revertir rápido exige la versión anterior a mano, criterios escritos de antemano y una base que el código viejo todavía entienda, y para eso las migraciones se expanden antes de contraer. En el capítulo siguiente, la infraestructura donde corre todo esto también se describe en archivos versionados.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre entrega continua y despliegue continuo?**
  Respuesta: En la entrega continua cada cambio queda listo para producción y una persona decide cuándo pasa; en el despliegue continuo, todo cambio que pasa las etapas automáticas llega a producción sin intervención.
- **¿Por qué se promueve por digest y no por la etiqueta `:1.5.0`?**
  Respuesta: Porque una etiqueta se puede volver a apuntar a otra imagen, y el digest es el SHA-256 del manifiesto: cambia si cambia un solo byte. Así lo que llega a producción es exactamente lo que se probó.
- **En la práctica de la firma, el atacante reescribió también el manifiesto. ¿Por qué igual falló la verificación?**
  Respuesta: Porque la firma y las atestaciones son del digest original. Con un manifiesto nuevo el digest cambia, y sin la clave privada no se puede firmar el nuevo.
- **¿Por qué el canario de la 1.5.0 pasó el 10 % si ya tenía el error?**
  Respuesta: Porque solo recibió 21 peticiones, y con un 5 % de fallas es probable que ninguna falle. En el 25 %, con 63 peticiones, apareció un 503 y la tasa de 1,6 % superó el umbral.
- **¿Por qué el porcentaje de una feature flag se calcula con un hash y no al azar en cada petición?**
  Respuesta: Para que cada persona caiga siempre en la misma cubeta y vea siempre lo mismo, y para que subir el porcentaje solo sume personas.
- **¿Qué le pasa a la versión que sigue corriendo si una migración renombra una columna de una vez?**
  Respuesta: Falla, porque busca una columna que ya no existe. Durante un despliegue conviven las dos versiones; por eso se expande, se migra y se contrae en pasos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo usa un registro de transparencia como Rekor un árbol de Merkle para probar que una entrada no se borró ni se cambió?
   Pista: busca «Merkle tree inclusion proof transparency log».
2. ¿Qué es OIDC y qué datos trae el token de identidad que GitHub Actions entrega a un trabajo?
   Pista: busca «GitHub Actions OIDC token claims».
3. ¿Qué es un purl (*package URL*) y por qué los SBOM lo usan para identificar una biblioteca?
   Pista: busca «package-url specification».
4. ¿Qué es un controlador de admisión de Kubernetes y en qué momento actúa?
   Pista: busca «Kubernetes admission controllers».
5. ¿Cómo reparte el tráfico por pesos una malla de servicios como Istio o Linkerd?
   Pista: busca «traffic splitting service mesh».
6. ¿Qué es una prueba A/B y cómo se decide cuándo tiene suficientes datos?
   Pista: busca «A/B test statistical significance sample size».

## Para saber más

### Para saber más

- [Continuous Delivery](https://continuousdelivery.com/) · el sitio de Jez Humble sobre la entrega continua, en inglés
- [Canary Release](https://martinfowler.com/bliki/CanaryRelease.html) · el artículo de Danilo Sato, en inglés
- [Feature Toggles (aka Feature Flags)](https://martinfowler.com/articles/feature-toggles.html) · Pete Hodgson y los cuatro tipos de banderas, en inglés
- [SLSA: Build track basics](https://slsa.dev/spec/v1.2/build-track-basics) · los niveles de construcción de SLSA 1.2, en inglés
- [Sigstore: overview](https://docs.sigstore.dev/about/overview/) · cosign, Fulcio, Rekor y la firma sin claves, en inglés
- [OpenGitOps](https://opengitops.dev/) · los cuatro principios de GitOps, en inglés
- [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html) · expandir, migrar y contraer, en inglés
