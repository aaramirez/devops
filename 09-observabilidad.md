---
titulo: "Observabilidad: logs, métricas y trazas"
curso: "DevOps"
posicion: "Capítulo 09 de 12"
url: https://aaramirez.github.io/devops/09-observabilidad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Observabilidad: logs, métricas y trazas

*La versión 1.5.1 ya corre en producción y Renata Ortiz dice que su compra tardó una eternidad. ¿Fue pedidos, el inventario, el cobro o la pasarela? Sin mirar adentro, Gonzalo Zambrano solo puede adivinar. Este capítulo recorre las tres señales con que un servicio cuenta lo que le pasa: logs estructurados en JSON, métricas que Prometheus raspa de /metrics con contadores, medidores e histogramas, y trazas que siguen una petición entre servicios gracias a la cabecera traceparent del W3C. Después junta las tres con OpenTelemetry, las pone en paneles de Grafana y termina con lo más difícil: alertas que despiertan a alguien solo cuando el cliente lo siente.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/09-observabilidad.html.

## Monitorear frente a observar

El canario del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html) revirtió la versión 1.5.0 de pedidos, la del filtro por canal, y dejó pasar su corrección, la 1.5.1, que quedó en todas las réplicas. Un día después, Renata Ortiz escribe a atención: su compra del pedido 60234 desde la app tardó «una eternidad», aunque al final se cobró bien. Esteban Arango, que hace la app, revisa su lado y no ve nada raro. Diego Paz jura que pedidos responde en milisegundos. Los dos pueden tener razón: la compra pasa por pedidos, por inventario, por pagos y por Pasarela Ejemplo, y cualquiera de esos tramos pudo ser el lento.

Durante años, operar un servicio fue **monitorear** (*monitoring*): elegir de antemano qué mirar (la CPU, la memoria, si el proceso responde) y poner una alarma cuando algo pasa de un umbral. Funciona para los problemas que ya conoces. La pregunta de Renata no está en esa lista: nadie preparó un gráfico de «compras lentas de clientes de Quito que pagan desde la app».

**Observabilidad** (*observability*) es la propiedad de un sistema de dejarse entender desde afuera, por lo que emite, sin tener que cambiarlo para cada pregunta nueva. El término viene de la teoría de control. En software significa que cada servicio deja suficiente rastro, bien etiquetado, para responder preguntas que nadie previó: no solo «¿está arriba?», sino «¿por qué *esta* compra tardó?».

> **Imagínalo así.** Monitorear es el tablero del auto: velocidad, combustible, temperatura y una luz que se enciende cuando el aceite baja. Observar es lo que hace el mecánico con el escáner conectado: lee los registros de cada sensor en el momento del problema y puede reconstruir qué pasó en la falla que el tablero no tenía prevista.

Los servicios cuentan lo que les pasa con tres **señales** (*signals*), que se complementan:

- Un **log** (*log*, registro) es un evento con detalle: «a las 17:12:25 llegó un POST a `/api/v1/pedidos`, respondió 201 en 10 ms». Dice qué pasó en una petición concreta.
- Una **métrica** (*metric*) es un número que se agrega en el tiempo: cuántas peticiones por segundo, qué fracción falla, cuánto tarda el 99 % de ellas. Es barata y sirve para alertar y ver tendencias, pero ya no recuerda cada caso.
- Una **traza** (*trace*) es el recorrido de una petición por todos los servicios que tocó, con cuánto tardó cada tramo. Dice dónde se fue el tiempo.

*Diagrama: **Monitorear frente a observar.** Dos columnas. A la izquierda, monitorear: un tablero con cuatro indicadores fijos (CPU, memoria, peticiones por segundo, servicio arriba) y una lista de preguntas preparadas de antemano, con una alarma por umbral. A la derecha, observar: las tres señales que emite cada servicio (logs, métricas y trazas), unidas por el mismo traceId, y una pregunta nueva que se responde cruzándolas: «¿por qué tardó la compra del pedido 60234?». Abajo, la frase que los separa: monitorear responde lo que ya sabías preguntar; observar deja preguntar lo que no sabías.* ([ver el diagrama](https://aaramirez.github.io/devops/09-observabilidad.html#09-diagrama-1))

Las tres señales no compiten: una métrica avisa que algo anda mal, una traza dice en qué servicio y un log de ese servicio dice qué pasó exactamente. El hilo que las une es un identificador, el **traceId**, que viaja con la petición y queda escrito en las tres. El servicio del curso ya emite las tres desde la 1.4.0: es el «instrumentar desde el principio» del patrón de este capítulo.

## Logs estructurados

El primer log de un programa suele ser un `console.log("pedido creado")`. Funciona mientras lo lee una persona en una terminal. En producción hay tres réplicas, cientos de líneas por segundo y nadie mirando: los logs van a un sistema que los guarda y los busca, y una frase libre no se puede filtrar bien.

Un **log estructurado** (*structured log*) escribe cada evento como un registro con campos que tienen nombre, casi siempre una línea de JSON. Es la línea que deja el servicio de pedidos por cada petición:

```
{"ts":"2026-12-05T17:12:00.318Z","nivel":"aviso","msg":"peticion","servicio":"pedidos","version":"1.4.0","metodo":"GET","ruta":"/api/v1/pedidos/{id}","estado":404,"duracionMs":8,"traceId":"4bf92f3577b34da6a3ce929d0e0e4736","spanId":"bb7391c97077c77f"}
```

Cada campo responde una pregunta que alguien hará durante un problema:

- **`ts`**: cuándo, en UTC y en ISO 8601, para ordenar líneas de varios servidores sin pelear con zonas horarias.
- **`nivel`**: la gravedad. El servicio usa `info` para lo normal, `aviso` para los 4xx (el cliente se equivocó) y `error` para los 5xx (falló el servicio). Los niveles permiten guardar menos de lo rutinario y buscar rápido lo grave.
- **`servicio`** y **`version`**: quién lo escribió. Con un canario corriendo, saber si el error es de la 1.4.0 o de la 1.5.0 es la mitad del diagnóstico.
- **`ruta`**: la plantilla de la ruta, `/api/v1/pedidos/{id}`, no `/api/v1/pedidos/59521`, para poder agrupar.
- **`traceId`** y **`spanId`**: el hilo que une esta línea con la traza y con lo que pasó en los otros servicios.

Que el `traceId` aparezca en cada línea no es un adorno. Es el mismo que viaja en la cabecera `X-Trace-Id` de la respuesta y en el cuerpo de los errores, como piden los lineamientos de [Backend y APIs, cap. 14](https://aaramirez.github.io/backend/14-lineamientos.html). Allá tenía 16 caracteres; aquí tiene 32, porque es el **trace-id** de la norma W3C que se verá en la sección de trazas. Cuando Renata dicta el código que le mostró la app, Gonzalo pega ese valor en el buscador de logs y aparecen todas las líneas de esa compra, de todos los servicios.

**A dónde van los logs.** El servicio no abre archivos: escribe en la salida estándar, como recomienda «The Twelve-Factor App». En Kubernetes, un **recolector** (*log collector*) en cada nodo, como Fluent Bit, Vector o el colector de OpenTelemetry, lee la salida de cada contenedor, le agrega el pod y el espacio de nombres `tienda` y la manda a un almacén que la indexa: Grafana Loki, Elasticsearch u OpenSearch, o el de un proveedor de nube (ejemplos del mercado).

Tres reglas que se aprenden después de algún susto:

1. **Nunca datos sensibles.** Ni contraseñas, ni tokens, ni números de tarjeta, ni el cuerpo completo de la petición. El log del servicio guarda la ruta y el estado, no lo que compró Renata. Un log se copia a muchos lugares y vive mucho tiempo.
2. **El volumen cuesta.** Guardar cada línea de cada petición durante un año es caro. Lo común es guardar todo unos días, y por más tiempo solo lo que vale (los errores, las auditorías).
3. **Un evento, una línea.** Una traza de pila de 40 líneas partida en 40 eventos no se puede buscar. Va dentro de un campo del mismo JSON.

## Métricas: contadores, medidores e histogramas; Prometheus

Un log por petición sirve para investigar un caso. Para saber cómo va el servicio ahora mismo, contar líneas de log es lento y caro. Una **métrica** guarda solo números que se van actualizando en memoria y que alguien lee cada tanto. Cuesta lo mismo atender diez peticiones que diez millones: el número solo crece.

**Prometheus** es el sistema de métricas abierto más usado en el mundo de los contenedores. Su desarrollo empezó en SoundCloud en 2012 y en 2016 se unió a la Cloud Native Computing Foundation (CNCF) como su segundo proyecto, después de Kubernetes. Su modelo tiene tres ideas:

- **Series de tiempo con etiquetas.** Cada métrica tiene un nombre y **etiquetas** (*labels*), pares clave-valor que la parten en series: `http_peticiones_total{estado="404"}` es una serie distinta de `http_peticiones_total{estado="200"}`.
- **Raspado** (*scraping*, modelo *pull*). El servicio no manda sus números a ningún lado: los expone en una ruta HTTP, `/metrics`, y Prometheus pasa a buscarlos cada tantos segundos. Si un servicio no responde, Prometheus lo nota: la serie `up` de ese objetivo vale 0.
- **PromQL**, el lenguaje para preguntar: tasas, sumas por etiqueta, cuantiles.

El formato de `/metrics` es texto plano. Esta es la respuesta real del servicio después de una sola petición, la del pedido 99999 que no existe (recortada):

```
# HELP http_peticiones_total Peticiones HTTP atendidas, por método, ruta y estado.
# TYPE http_peticiones_total counter
http_peticiones_total{metodo="GET",ruta="/api/v1/pedidos/{id}",estado="404"} 1
# TYPE http_peticion_duracion_segundos histogram
http_peticion_duracion_segundos_bucket{metodo="GET",ruta="/api/v1/pedidos/{id}",le="0.005"} 0
http_peticion_duracion_segundos_bucket{metodo="GET",ruta="/api/v1/pedidos/{id}",le="0.01"} 1
http_peticion_duracion_segundos_bucket{metodo="GET",ruta="/api/v1/pedidos/{id}",le="+Inf"} 1
http_peticion_duracion_segundos_sum{metodo="GET",ruta="/api/v1/pedidos/{id}"} 0.007916
http_peticion_duracion_segundos_count{metodo="GET",ruta="/api/v1/pedidos/{id}"} 1
# TYPE http_peticiones_en_curso gauge
http_peticiones_en_curso 1
```

Ahí aparecen los tipos de métrica que importan:

- Un **contador** (*counter*) solo sube (o vuelve a cero si el proceso reinicia). `http_peticiones_total` y `pedidos_creados_total` son contadores. Su valor absoluto dice poco; lo útil es cuánto sube por segundo, que en PromQL es `rate(http_peticiones_total[5m])`.
- Un **medidor** (*gauge*) sube y baja: la memoria en uso, las réplicas listas, las peticiones que se atienden ahora. `http_peticiones_en_curso` vale 1 en la salida de arriba porque la única petición en curso era la misma que pedía `/metrics`.
- Un **histograma** (*histogram*) reparte las observaciones en **cubos** (*buckets*) con un límite superior, `le` (*less or equal*, menor o igual): cuántas peticiones tardaron 5 ms o menos, cuántas 10 ms o menos, y así. Los cubos son acumulados, por eso el último, `+Inf`, es el total. Con `_sum` y `_count` se saca el promedio.
- Un cuarto tipo, el **resumen** (*summary*), calcula los cuantiles dentro del servicio, pero los cuantiles de tres réplicas no se pueden promediar; los cubos de un histograma sí se suman. Para la latencia de un servicio con réplicas se usa histograma.

*Diagrama: **Contador, medidor e histograma.** Tres paneles. A la izquierda, un contador: una escalera que solo sube (`http_peticiones_total`), con la pendiente marcada como la tasa por segundo que calcula `rate()`, y una caída a cero cuando el proceso reinicia. En el centro, un medidor que sube y baja (`http_peticiones_en_curso`). A la derecha, un histograma: los cubos de 5 ms a 5 s como columnas acumuladas, con los límites 0,25 s y 0,5 s resaltados y una línea punteada en 300 ms, el objetivo del servicio, que cae entre los dos: el histograma no sabe cuántas peticiones quedaron por debajo de 300 ms exactos.* ([ver el diagrama](https://aaramirez.github.io/devops/09-observabilidad.html#09-diagrama-2))

**El cuantil que se adivina.** De un histograma no sale el tiempo exacto de cada petición, solo en qué cubo cayó. Para estimar el **percentil 99** (*p99*, el tiempo por debajo del cual queda el 99 % de las peticiones), `histogram_quantile()` busca el cubo donde cae el 99 % y supone que dentro del cubo las peticiones se reparten parejas. Esa suposición puede engañar. En la máquina donde se escribió el curso, con `RETRASO_MS=280` todas las peticiones tardaron entre 288 y 292 ms según el log. Prometheus, con los cubos del servicio, estimó un p99 de 497,5 ms: todas caen en el cubo de 0,25 a 0,5 s y la interpolación las imagina repartidas hasta medio segundo. La lección práctica: los cubos se eligen pensando en los objetivos. Si el objetivo es 300 ms, conviene un cubo con `le="0.3"`; el capítulo 10 mide ese objetivo desde los logs, donde la duración es exacta.

**La cardinalidad.** Cada combinación de etiquetas es una serie que Prometheus guarda aparte. Si la ruta llevara el número de pedido, habría una serie por pedido, millones con el tiempo, y Prometheus se ahogaría. Por eso el servicio reemplaza los números por `{id}` antes de medir. La regla: nunca uses como etiqueta algo que no tiene un conjunto pequeño de valores (identificadores de pedido o de cliente, correos, el traceId). Eso va en los logs y en las trazas.

### Práctica (en la terminal): Los logs y las métricas del servicio de pedidos

Vas a seguir una petición por su `traceId`, generar tráfico y leer las métricas. Necesitas `pedidos-devops` y Node 22.18 o más nuevo. Desde `pedidos-devops`, en una terminal:

```
npm start
```

En otra terminal, desde la misma carpeta:

```
# Windows (PowerShell)
curl.exe -i -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01" http://127.0.0.1:8000/api/v1/pedidos/99999
node cap09_observabilidad/carga.mjs 600
node cap09_observabilidad/metricas.mjs

# macOS y Linux
curl -i -H "traceparent: 00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01" http://127.0.0.1:8000/api/v1/pedidos/99999
node cap09_observabilidad/carga.mjs 600
node cap09_observabilidad/metricas.mjs
```

1. Compara las cabeceras `X-Trace-Id` y `traceparent` de la respuesta con la línea de log que apareció en la primera terminal.
2. Detén el servicio con Ctrl+C y arráncalo lento y con fallas:

```
# Windows (PowerShell)
$env:RETRASO_MS="280"; $env:FALLAR="10"; npm start

# macOS y Linux
RETRASO_MS=280 FALLAR=10 npm start
```

3. Repite las dos últimas líneas (la carga tarda unos segundos más).

**Qué observar:** la respuesta es un 404 con `X-Trace-Id: 4bf92f3577b34da6a3ce929d0e0e4736`, el mismo trace-id que mandaste, y un `traceparent` nuevo con otro tramo en el tercer campo; la línea de log tiene `"nivel":"aviso"`, ese `traceId` y ese `spanId`. La carga imprime `200=400 201=100 404=100`, siempre igual porque la mezcla es fija, y el resumen, 0 errores 5xx y un p99 de pocos milisegundos. Con el servicio lento aparecen unos 60 errores 503 (cambia en cada corrida) y el p99 estimado sube a unos 498 ms, aunque en el log ninguna petición pasa de 300 ms: el cuantil adivinado. Al terminar, cierra esa terminal o corre `Remove-Item Env:RETRASO_MS, Env:FALLAR` en PowerShell.

Prometheus guarda las series en disco 15 días por omisión; para años de historia se le agrega Thanos o Grafana Mimir, o se usa un servicio administrado (ejemplos del mercado). La carpeta del capítulo trae `prometheus/prometheus.yml`, que raspa el servicio cada 5 segundos, y `prometheus/alertas.yml`, con las reglas de la última sección.

### Práctica (en la terminal): Prometheus de verdad, raspando tu servicio (opcional)

Prometheus es un solo programa, sin cuenta ni instalación (unos 117 MB comprimido en Windows). Con el servicio corriendo (`npm start`) en otra terminal, desde la carpeta que contiene `pedidos-devops`:

```
# Windows (PowerShell)
curl.exe -L -o prometheus.zip https://github.com/prometheus/prometheus/releases/download/v3.16.0/prometheus-3.16.0.windows-amd64.zip
tar -xf prometheus.zip
.\prometheus-3.16.0.windows-amd64\prometheus.exe --config.file=pedidos-devops\cap09_observabilidad\prometheus\prometheus.yml --web.listen-address=127.0.0.1:9090

# macOS (Apple Silicon)
curl -L -o prometheus.tar.gz https://github.com/prometheus/prometheus/releases/download/v3.16.0/prometheus-3.16.0.darwin-arm64.tar.gz
tar -xzf prometheus.tar.gz
./prometheus-3.16.0.darwin-arm64/prometheus --config.file=pedidos-devops/cap09_observabilidad/prometheus/prometheus.yml --web.listen-address=127.0.0.1:9090

# Linux
curl -L -o prometheus.tar.gz https://github.com/prometheus/prometheus/releases/download/v3.16.0/prometheus-3.16.0.linux-amd64.tar.gz
tar -xzf prometheus.tar.gz
./prometheus-3.16.0.linux-amd64/prometheus --config.file=pedidos-devops/cap09_observabilidad/prometheus/prometheus.yml --web.listen-address=127.0.0.1:9090
```

1. Abre `http://127.0.0.1:9090`, ve a «Status» y luego «Target health»: el objetivo `pedidos` debe estar en «UP».
2. Genera tráfico con `node cap09_observabilidad/carga.mjs 600` desde `pedidos-devops` y, en la pestaña «Query», escribe `sum by (estado) (rate(http_peticiones_total{ruta=~"/api/v1/.*"}[1m]))` y luego `histogram_quantile(0.99, sum by (le) (rate(http_peticion_duracion_segundos_bucket[1m])))`.
3. Mira la página «Alerts»: las tres reglas de `alertas.yml` en verde.

**Qué observar:** la primera consulta da una tasa por cada estado (200, 201 y 404), en peticiones por segundo promediadas en el último minuto; la segunda, el p99 en segundos. Con el servicio arrancado con `FALLAR=10`, aparece la serie del estado 503 y la alerta `PedidosConErrores` pasa a «Pending» (pendiente): esperará 5 minutos seguidos por encima del 5 % antes de dispararse. Se probó con la 3.16.0. `--web.listen-address` hace que solo tu máquina abra la interfaz. Ctrl+C lo detiene; luego borra la carpeta `data` que creó.

## Trazas distribuidas: tramos (*spans*) y contexto propagado

Volvamos a la compra de Renata. Pedidos respondió en 10 ms, según su log. Pagos dice que respondió en menos de un segundo. ¿Dónde se fue el tiempo? Mirar los logs de cada servicio por separado y alinearlos por la hora es posible, pero lento. Una **traza distribuida** (*distributed trace*) los alinea sola.

Una traza se arma con **tramos** (*spans*). Un tramo es una operación con nombre, inicio y duración: «pedidos atendió `POST /api/v1/pedidos` y tardó 10 ms». Cada tramo tiene su identificador, el **span-id**, y sabe quién es su **padre**, el tramo que lo provocó. Todos los tramos de una misma petición comparten el **trace-id**. Con eso se arma un árbol: la compra en la raíz, y debajo, lo que pidió a cada servicio.

> **Imagínalo así.** Una traza es como la guía de una encomienda con varias escalas. Lleva un número de guía que no cambia en todo el viaje (el trace-id) y, en cada oficina por donde pasa, se le pega una etiqueta con la hora de llegada, la de salida y la oficina anterior (el tramo con su padre). Al final, con las etiquetas en orden, se ve en qué oficina se quedó tres días.

Para que el trace-id llegue a todos lados, cada servicio lo pasa al siguiente en cada llamada: es el **contexto propagado** (*context propagation*). Durante años cada herramienta usó sus propias cabeceras, y dos herramientas distintas no se entendían. Desde el 23 de noviembre de 2021 hay una Recomendación del W3C, **Trace Context**, que fija la cabecera HTTP `traceparent`:

```
00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01
│  │                                │                └ banderas: 01 = muestreado
│  │                                └ parent-id: el tramo que llama (16 hex)
│  └ trace-id: el de toda la traza (32 hex)
└ versión: 00
```

Son cuatro campos en hexadecimal y en minúsculas. La versión es `00` (la `ff` está prohibida). El trace-id tiene 16 bytes y el **parent-id**, 8; ninguno puede ser todo ceros, y si la cabecera no cumple el formato, quien la recibe la ignora y empieza una traza nueva. La bandera **muestreado** (*sampled*), el último bit, dice que quien llamó está registrando la traza. Una segunda cabecera, `tracestate`, lleva datos propios de cada herramienta de trazas, en pares clave-valor.

Lo que hace cada servicio al recibir una petición es siempre lo mismo: lee `traceparent`, conserva el trace-id, crea un span-id nuevo para su tramo, anota como padre el parent-id que llegó y, si llama a otro servicio, le manda un `traceparent` con su propio span-id como parent-id. El servicio de pedidos lo hace así (en `servicio/servidor.mjs`):

```
const m = /^00-([0-9a-f]{32})-([0-9a-f]{16})-([0-9a-f]{2})$/.exec(req.headers.traceparent ?? "");
const traceId = m && !/^0+$/.test(m[1]) ? m[1] : randomBytes(16).toString("hex");
const spanId = randomBytes(8).toString("hex");
```

*Diagrama: **El traceparent viaja con la compra.** Cinco participantes con sus líneas de vida: la app, pedidos (8000), inventario (8202), pagos (8201) y Pasarela Ejemplo. ① La app crea el tramo raíz «comprar» y manda `POST /api/v1/pedidos` con `traceparent: 00-cd6f…-<raíz>-01`. ② Pedidos responde 201 en 10 ms con su propio tramo. ③ La app manda `POST /reservas` a inventario con el mismo traceparent: 42 ms. ④ La app manda `POST /cobros` a pagos. ⑤ Pagos llama a la pasarela con `traceparent: 00-cd6f…-<tramo de pagos>-01`. ⑥ La pasarela tarda 851 ms, en naranja. ⑦ Pagos responde 201. Abajo, la regla: el trace-id es siempre el mismo y el parent-id cambia en cada salto.* ([ver el diagrama](https://aaramirez.github.io/devops/09-observabilidad.html#09-diagrama-3))

`compra.mjs` arma esta compra de verdad: levanta pedidos en el 8000 y dos vecinos simulados, inventario (8202) y pagos (8201), que llama a una Pasarela Ejemplo simulada. Como el servicio del curso no llama a nadie, el guion hace de orquestador, y el tramo de pedidos sale de su línea de log, con el mismo traceId. `visor.html` dibuja los tramos.

El dibujo clásico de una traza es la **cascada** (*waterfall*): un renglón por tramo, en orden de árbol, con una barra que empieza cuando empezó el tramo y mide lo que duró. Para encontrar al culpable no basta con la barra más larga: la raíz siempre es la más larga, porque espera a todos. Lo que cuenta es el **tiempo propio** (*self time*): lo que duró un tramo menos lo que duraron sus hijos. Pagos duró 890 ms, pero 851 fueron de su hijo, la pasarela.

*Diagrama: **La cascada de la compra del pedido 60234.** Un eje de tiempo de 0 a 1.023 ms y cinco renglones con sangría según la profundidad: app-tienda comprar (1.023 ms, de punta a punta), pedidos `POST /api/v1/pedidos` (10 ms, al principio), inventario `POST /reservas` (42 ms), pagos `POST /cobros` (890 ms) y, debajo de pagos, `POST pasarela.ejemplo.com/v1/cobros` (851 ms), en naranja: el tramo con más tiempo propio. A la derecha de cada barra, su tiempo propio: la raíz 81 ms, pagos 39 ms, la pasarela 851 ms. Una nota: la barra más larga es la raíz, pero el tiempo se fue en la pasarela.* ([ver el diagrama](https://aaramirez.github.io/devops/09-observabilidad.html#09-diagrama-4))

### Práctica (en la terminal): Una compra con traza y su cascada

Vas a correr la compra del pedido 60234 con los tres servicios y a abrir la cascada en el navegador. Si dejaste `npm start` corriendo, detenlo antes: el guion usa el puerto 8000. Desde la carpeta `pedidos-devops`:

```
# Windows (PowerShell)
node cap09_observabilidad/compra.mjs
start cap09_observabilidad\visor.html
node cap09_observabilidad/compra.mjs 40

# macOS
node cap09_observabilidad/compra.mjs
open cap09_observabilidad/visor.html
node cap09_observabilidad/compra.mjs 40

# Linux
node cap09_observabilidad/compra.mjs
xdg-open cap09_observabilidad/visor.html
node cap09_observabilidad/compra.mjs 40
```

1. En la terminal, compara el `traceId` de la compra con el de la línea de log de pedidos.
2. En el visor, toca cada renglón y mira su padre, su duración y su tiempo propio.
3. Después de la tercera línea (la pasarela en 40 ms), recarga el visor.

**Qué observar:** la terminal muestra la traza en texto, 5 tramos con el mismo traceId, y marca como el más lento a `pagos POST pasarela.ejemplo.com/v1/cobros`: unos 850 ms de casi un segundo. Con la pasarela en 40 ms la compra baja a unos 230 ms y el mayor tiempo propio pasa a la raíz, unos 80 ms: el tiempo entre llamadas, que no es de ningún servicio. Los milisegundos cambian en cada corrida.

> **Laboratorio interactivo: Sigue una petición entre servicios: abre la traza y encuentra el tramo lento**
>
> Elige un caso (la compra normal, la pasarela lenta, el inventario lento o pedidos con `RETRASO_MS=300`) y mira cómo cambia la cascada. Toca cada tramo para ver su padre, su duración y su tiempo propio, y marca el que tú crees que es el culpable antes de mostrar la respuesta. Las duraciones del caso de la pasarela lenta son las de una corrida real de `compra.mjs`; las de los otros casos están simuladas con las mismas reglas.
>
> Se usa en la página: https://aaramirez.github.io/devops/09-observabilidad.html#09-lab-1

**Muestrear.** Guardar cada traza completa es caro. Por eso se **muestrea** (*sampling*): en el **muestreo en la cabeza** (*head sampling*), el primer servicio decide al azar si la traza se guarda (digamos, una de cada cien) y lo avisa con la bandera de `traceparent`, para que todos los demás hagan lo mismo. En el **muestreo en la cola** (*tail sampling*), se guardan todos los tramos un rato y se decide al final, cuando ya se sabe si la traza tuvo un error o fue lenta. El segundo guarda justo las que interesan, a cambio de más infraestructura.

Las trazas se guardan y se consultan en sistemas como Jaeger, Grafana Tempo o Zipkin, o en servicios de observabilidad del mercado (Datadog, Honeycomb, New Relic, Dynatrace y los de cada nube, como ejemplos). Las trazas que cruzan colas de mensajes funcionan igual: el `traceparent` va en las cabeceras del mensaje, como cuenta [Backend y APIs, cap. 20](https://aaramirez.github.io/backend/20-mensajeria.html). Qué hace difícil medir el tiempo entre máquinas distintas (los relojes no coinciden) es tema de [Sistemas distribuidos](https://aaramirez.github.io/sistemas-distribuidos/temario.html).

## OpenTelemetry: un estándar para las tres señales

El servicio del curso escribe sus logs, sus métricas y su `traceparent` a mano, en unas 60 líneas, para que se vea qué hay adentro. En un servicio real nadie hace eso: se usa una biblioteca que instrumenta el servidor HTTP, el cliente HTTP, la base de datos y la cola de mensajes. Hasta 2019 había dos proyectos abiertos que competían para hacerlo, OpenTracing y OpenCensus. Ese año se fusionaron en **OpenTelemetry** (a menudo, OTel), bajo la CNCF, que anunció su graduación el 21 de mayo de 2026.

OpenTelemetry no guarda ni muestra nada: no es una base de datos ni un panel. Define cómo se generan, se describen y se transportan los datos, para que el código se instrumente una vez y los datos puedan ir a cualquier herramienta. Sus piezas:

- **La API y los SDK**, una por lenguaje (JavaScript, Java, Python, Go, .NET y más). La API es lo que llama el código; el SDK decide qué se muestrea y a dónde se manda. Muchos lenguajes tienen **instrumentación automática** (*auto-instrumentation*): para Node, se carga el paquete de instrumentación al arrancar y los tramos HTTP aparecen solos.
- **Las convenciones semánticas** (*semantic conventions*): los nombres de los atributos, iguales en todos los lenguajes. El método HTTP es `http.request.method`, el código de estado `http.response.status_code`, la plantilla de la ruta `http.route` y el nombre del servicio `service.name`. Un tramo de servidor se llama con el método y la ruta, `POST /api/v1/pedidos`, nunca con la URL con identificadores, por la misma razón de cardinalidad de las métricas. Un 5xx marca el tramo de servidor como error; un 4xx no, porque fue el cliente quien se equivocó. Los tramos que escriben `vecino.mjs` y `compra.mjs` usan esos nombres.
- **OTLP** (*OpenTelemetry Protocol*), el protocolo para mandar las señales, por gRPC o por HTTP.
- **El colector** (*Collector*), un programa aparte que recibe señales, las procesa (agrega etiquetas, muestrea, quita datos sensibles) y las exporta a uno o varios destinos. Se arma como una tubería: receptores (*receivers*), procesadores (*processors*) y exportadores (*exporters*).

*Diagrama: **Las tres señales, de los servicios a los paneles.** A la izquierda, tres servicios (pedidos, inventario y pagos), cada uno con el SDK de OpenTelemetry. Al centro, el colector de OpenTelemetry con su tubería: receptores (OTLP), procesadores (muestreo, etiquetas, quitar datos sensibles) y exportadores. A la derecha, tres almacenes, uno por señal: Prometheus para las métricas, Loki para los logs y Tempo o Jaeger para las trazas. Más a la derecha, Grafana consulta los tres. Abajo, una flecha aparte: Prometheus también puede raspar `/metrics` directo, como hace el capítulo. Una nota: cambiar de herramienta de destino es cambiar el exportador, no el código del servicio.* ([ver el diagrama](https://aaramirez.github.io/devops/09-observabilidad.html#09-diagrama-5))

La ventaja de fondo es no quedar atado a un proveedor: si Tienda Ejemplo pasa de Prometheus, Loki y Tempo a un servicio administrado, cambia la configuración del colector, no el código de pedidos. OpenTelemetry soporta hoy trazas, métricas, logs y *baggage* (datos de contexto que viajan con la petición); los perfiles de rendimiento están en desarrollo.

## Paneles con Grafana

Las métricas en una consulta de PromQL sirven para investigar. Para ver de un vistazo cómo está el servicio hace falta un **panel** (*dashboard*): una página con gráficos que se actualizan solos. **Grafana** es la herramienta abierta más usada para eso. No guarda datos: se conecta a **fuentes de datos** (*data sources*) como Prometheus, Loki, Tempo, Elasticsearch o una base SQL, y dibuja lo que consulta.

Un buen panel de servicio responde primero lo que siente el cliente y después las causas posibles. El de pedidos que arma Gonzalo tiene cuatro filas:

1. **Tráfico:** peticiones por segundo por ruta (`sum by (ruta) (rate(http_peticiones_total[5m]))`).
2. **Errores:** la fracción de 5xx, con una línea en el 0,1 % del objetivo del capítulo 10.
3. **Latencia:** el p50, el p90 y el p99 desde el histograma, con una línea en 300 ms.
4. **Saturación:** CPU, memoria y réplicas contra el máximo del escalado (10), y las conexiones a la base de datos.

Son las **cuatro señales doradas** (*four golden signals*) del capítulo 6 del libro «Site Reliability Engineering» de Google: latencia, tráfico, errores y saturación. Hay otras dos recetas conocidas: **RED** (*rate, errors, duration*: tasa, errores y duración) para servicios que atienden peticiones, y **USE** (*utilization, saturation, errors*: uso, saturación y errores) para recursos como un disco o una CPU.

*Diagrama: **El panel de pedidos.** Una pantalla de Grafana con cuatro filas de gráficos sobre las mismas tres horas. Tráfico: una curva por ruta, con la de la lista de pedidos arriba. Errores: la fracción de 5xx, casi en cero, con la línea del 0,1 % y un pico a las 19:40. Latencia: p50, p90 y p99, con la línea de 300 ms. Saturación: las réplicas listas contra el máximo de 10, que se toca justo antes del pico. Arriba, los selectores de variables (ambiente `produccion`, versión 1.4.0 o 1.5.0). Una nota: del pico se puede saltar a las trazas de ese minuto (exemplars) y de una traza a sus logs.* ([ver el diagrama](https://aaramirez.github.io/devops/09-observabilidad.html#09-diagrama-6))

Grafana permite saltar de una señal a otra: de un pico en la latencia a las trazas de ese minuto (Prometheus puede guardar, junto a un cubo del histograma, el trace-id de una petición de ejemplo, lo que se llama un *exemplar*), y de una traza a los logs con su mismo traceId. Es la promesa de la observabilidad hecha clic.

Los paneles también se tratan como código: un panel de Grafana es un documento JSON que se versiona junto al servicio y se carga con el aprovisionamiento de Grafana o con las herramientas del [capítulo 7](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html). Un panel borrado por error se recupera con `git`.

## Alertas que valen la pena: sobre síntomas, no sobre causas

Los paneles los mira alguien cuando quiere. Las **alertas** (*alerts*) buscan a alguien cuando hace falta, a cualquier hora. Y ahí está el riesgo: una alerta que suena sin motivo despierta a Gonzalo a las tres de la mañana para nada. Si eso pasa seguido, aprende a ignorarlas, y un día ignora la buena. Es la **fatiga de alertas** (*alert fatigue*).

El capítulo 6 del libro de SRE de Google propone separar dos preguntas: **qué está roto** (el síntoma) y **por qué** (la causa). Un **síntoma** es lo que siente el cliente: errores, lentitud, el servicio que no responde. Una **causa** es lo que puede estar detrás: la CPU al 95 %, un disco lleno. El libro recomienda alertar sobre todo por síntomas y usar las causas para depurar. Una CPU al 95 % que no afecta a nadie no merece despertar a nadie; un 8 % de errores, sí, tenga la causa que tenga.

> **Imagínalo así.** Una alarma de humo suena por el humo, no por cada cosa que podría causar un incendio. Si sonara cada vez que alguien enciende la estufa, la desconectarías en una semana.

Las reglas de `cap09_observabilidad/prometheus/alertas.yml` siguen esa idea. Esta es la de errores:

```
- alert: PedidosConErrores
  expr: pedidos:errores_5xx:fraccion5m > 0.05
  for: 5m
  labels:
    severidad: aviso
  annotations:
    resumen: "Más del 5 % de las peticiones a pedidos fallan con 5xx"
    manual: "https://git.tienda.ejemplo.com/plataforma/pedidos/-/blob/main/docs/manual-pedidos.md#errores-5xx"
```

Cada parte es una decisión:

- **El umbral** (`> 0.05`): qué tan mal tiene que estar. Muy bajo, suena con el ruido de siempre; muy alto, se pierde fallas reales.
- **La duración** (`for: 5m`): cuánto tiempo seguido tiene que cumplirse. Filtra los picos de un minuto, a cambio de avisar más tarde.
- **La severidad**: si busca a alguien ya (por teléfono o con una notificación) o si abre un ticket para el día siguiente.
- **El manual**: cada alerta enlaza la sección del **manual de respuesta** (*runbook*) que dice qué mirar primero. Una alerta sin una acción clara es solo ruido.

Prometheus evalúa las reglas y manda las alertas activas a **Alertmanager**, un componente aparte que las agrupa (veinte alertas de la misma caída llegan como un solo aviso), las silencia durante un mantenimiento programado y las envía al canal que corresponde: correo, chat o un servicio de guardias como PagerDuty u Opsgenie (ejemplos del mercado).

> **Laboratorio interactivo: Ajusta el umbral de una alerta y mira cuántas falsas alarmas y cuántas fallas reales detecta**
>
> Un día simulado del servicio de pedidos, minuto a minuto, con su ruido de siempre, tres picos que se arreglan solos y dos fallas reales. Mueve el umbral de la fracción de errores y la duración que exige la regla (`for`), y mira en la gráfica cuándo suena la alerta, cuántas veces suena por nada, qué fallas detecta y cuántos minutos tarda en avisar. La serie es simulada con semilla fija: siempre es el mismo día.
>
> Simulado con semilla fija: 1.440 minutos de un día de pedidos con errores de fondo cerca del 0,2 %, tres picos que se arreglan solos (01:15, 09:30 y 18:45) y dos fallas reales (03:10 a 03:40 al 3 %, y 14:00 a 14:20 al 9 %). La regla mira la fracción de errores de los últimos 5 minutos, como `pedidos:errores_5xx:fraccion5m`.
>
> Se usa en la página: https://aaramirez.github.io/devops/09-observabilidad.html#09-lab-2

La alerta de umbral fijo tiene un problema que el laboratorio deja ver: no hay un umbral que sea bueno para todo. Un 6 % de errores durante 10 minutos y un 0,5 % durante seis horas pueden dañar lo mismo a los clientes, y ninguna regla de umbral fijo atrapa bien las dos. El capítulo 10 resuelve eso con otra pregunta: no «¿cuántos errores hay?», sino «¿a qué velocidad estamos gastando lo que el objetivo de servicio nos permite fallar?».

> **En la práctica.** **Lo que encontró Gonzalo en la compra de Renata.** Con el traceId que le pasó atención, abrió la traza de la compra del pedido 60234: pedidos, 10 ms; inventario, 42 ms; y la llamada de pagos a Pasarela Ejemplo, casi 6 segundos. No era la 1.5.0 ni nada de Tienda Ejemplo: la pasarela tuvo una hora mala. El panel de latencia de pedidos no lo mostraba, porque pedidos respondía rápido; el de pagos sí, en el p99. Gonzalo agregó al panel de la tienda una fila por cada dependencia externa, una alerta por síntoma sobre el p99 de las compras completas y, con el equipo de pagos, un tiempo de espera máximo para la pasarela con un mensaje claro para el cliente. Ninguna de esas preguntas estaba en el tablero original.

## Lo que te llevas

**Instrumentar desde el principio y alertar por lo que siente el usuario.** Monitorear responde preguntas preparadas; observar deja responder las nuevas, como por qué tardó una compra. Para eso cada servicio emite tres señales unidas por el traceId: logs estructurados en JSON, una línea por evento con su nivel, su versión y su traceId, que van a la salida estándar y de ahí a un almacén; métricas que Prometheus raspa de `/metrics`, con contadores que se leen como tasas, medidores que suben y bajan e histogramas cuyos cubos se suman entre réplicas pero solo estiman los cuantiles, sin etiquetas de muchos valores; y trazas hechas de tramos con padre, que se arman porque cada servicio propaga la cabecera `traceparent` del W3C y que se leen en cascada buscando el mayor tiempo propio. OpenTelemetry estandariza cómo se generan y se transportan las tres, con convenciones de nombres comunes y un colector que las manda a donde se quiera; Grafana las junta en paneles con las cuatro señales doradas. Y las alertas que buscan a alguien se basan en síntomas, con umbral, duración, severidad y un manual. El capítulo siguiente convierte esos síntomas en un objetivo de servicio y en un presupuesto de error que decide cuándo alertar y cuándo dejar de desplegar.

## Pruébate

### Pruébate

- **¿Qué gana un log en JSON frente a una frase libre?**
  Respuesta: Que cada dato es un campo con nombre: se puede filtrar y agrupar por nivel, versión, ruta, estado o duración sin expresiones regulares frágiles, y buscar por traceId todas las líneas de una petición.
- **¿Por qué el servicio mide la ruta como `/api/v1/pedidos/{id}` y no con el número de pedido?**
  Respuesta: Porque cada valor de una etiqueta crea una serie aparte en Prometheus; con el número habría una serie por pedido, millones con el tiempo. Los identificadores van en logs y trazas.
- **¿Por qué con `RETRASO_MS=280` el p99 estimado sale cerca de 500 ms si ninguna petición pasó de 300 ms?**
  Respuesta: Porque el histograma solo sabe que todas cayeron en el cubo de 0,25 a 0,5 s, y `histogram_quantile()` supone que se reparten parejas dentro del cubo. Hace falta un cubo en 0,3 s, o medir desde los logs.
- **En `00-4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7-01`, ¿qué cambia y qué se conserva cuando pedidos llama a otro servicio?**
  Respuesta: Se conserva el trace-id (el segundo campo); cambia el parent-id (el tercero), que pasa a ser el span-id del tramo de pedidos. La versión y las banderas se mantienen.
- **En una cascada, ¿por qué no basta con buscar la barra más larga?**
  Respuesta: Porque la raíz siempre es la más larga: espera a todos sus hijos. El culpable es el tramo con más tiempo propio, su duración menos la de sus hijos.
- **¿Por qué no conviene que una CPU al 95 % despierte a alguien de madrugada?**
  Respuesta: Porque es una causa posible, no un síntoma: si los clientes no sienten nada, no hay nada urgente que hacer. Las alertas que buscan a alguien se basan en síntomas como errores o lentitud.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es gRPC y por qué OTLP lo ofrece junto a HTTP?
   Pista: busca «gRPC HTTP/2 Protocol Buffers».
2. ¿Qué son los histogramas nativos de Prometheus y en qué se diferencian de los cubos fijos?
   Pista: busca «Prometheus native histograms».
3. ¿Qué es eBPF y cómo permite instrumentar un servicio sin cambiar su código?
   Pista: busca «eBPF observability» y «OpenTelemetry eBPF».
4. ¿Qué es la observabilidad en teoría de control y qué dijo Rudolf Kálmán sobre ella?
   Pista: busca «Kalman observability controllability».
5. ¿Qué es el muestreo en la cola y por qué necesita guardar los tramos en memoria por un rato?
   Pista: busca «OpenTelemetry tail sampling processor».

## Para saber más

### Para saber más

- [Trace Context (W3C Recommendation)](https://www.w3.org/TR/trace-context/) · la norma de traceparent y tracestate, en inglés
- [What is OpenTelemetry?](https://opentelemetry.io/docs/what-is-opentelemetry/) · qué es y qué no es OpenTelemetry, en inglés
- [Semantic conventions for HTTP spans](https://opentelemetry.io/docs/specs/semconv/http/http-spans/) · los nombres de los atributos de un tramo HTTP, en inglés
- [Prometheus: metric types](https://prometheus.io/docs/concepts/metric_types/) · contadores, medidores, histogramas y resúmenes, en inglés
- [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) · las cuatro señales doradas y los síntomas frente a las causas, del libro de SRE, en inglés
- [The Twelve-Factor App: Logs](https://12factor.net/logs) · los logs como un flujo de eventos en la salida estándar, en inglés
