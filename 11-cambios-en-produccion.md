---
titulo: "Cambios en producción"
curso: "DevOps"
posicion: "Capítulo 11 de 12"
url: https://aaramirez.github.io/devops/11-cambios-en-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cambios en producción

*La versión 1.5.0 del servicio de pedidos pasó el pipeline, tiene su imagen firmada y espera en preproducción. Falta la última puerta: cambiar producción, donde Renata Ortiz hace sus pedidos. Gonzalo Zambrano no la cruza solo: escribe una solicitud de cambio que dice qué cambia, por qué, cuánto riesgo tiene y cómo se vuelve atrás, la hace aprobar, elige una ventana fuera de los congelamientos y deja todo registrado. Este capítulo recorre los ambientes, la solicitud de cambio (RFC), los cambios estándar, normales y de emergencia, el comité de cambios frente a las aprobaciones automáticas, las ventanas y los congelamientos, la ética de los datos y del acceso a producción, y cómo todo esto convive con el despliegue continuo sin volverse un trámite.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/11-cambios-en-produccion.html.

## Los ambientes: desarrollo, pruebas, preproducción y producción

Es miércoles 2 de diciembre de 2026, a las 16:30. La versión 1.5.0 del servicio de pedidos, la del filtro `?canal=web|app` que Diego Paz escribió en el [capítulo 2](https://aaramirez.github.io/devops/02-git.html), ya pasó el pipeline del [capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html), salió como la imagen firmada `registro.tienda.ejemplo.com/plataforma/pedidos:1.5.0` y lleva un día en preproducción sin un error. Gonzalo Zambrano, el ingeniero de plataforma que opera el servicio, podría promoverla ahora mismo: el despliegue canario del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html) está listo. No lo hace todavía. Antes de tocar producción, el cambio necesita una solicitud, una aprobación y una ventana. Este capítulo trata de esa última puerta.

> **Imagínalo así.** Los ambientes funcionan como los ensayos de una obra de teatro. Los actores ensayan sus escenas por separado en una sala cualquiera; después, todos juntos en el escenario con ropa de calle; luego viene el ensayo general, con vestuario, luces y la escenografía de verdad, como si hubiera público. Y la función es la única vez que hay público. Nadie estrena una escena nueva directamente en la función.

Un **ambiente** (*environment*) es una copia completa del sistema donde corre el servicio con un propósito: su propia configuración, sus propios datos y su propia gente con acceso. Tienda Ejemplo usa cuatro, con los nombres que aparecen en los archivos del curso:

- **`desarrollo`** (*development*): donde Diego prueba mientras escribe. Cambia muchas veces al día, se rompe sin consecuencias y tiene datos inventados.
- **`pruebas`** (*testing*, a veces QA): donde el servicio se encuentra con los demás (el panel de Olga Montoya, la app de Esteban Arango, los pagos) y corren las pruebas de integración. Datos de prueba, nunca de clientes.
- **`preproduccion`** (*staging*): el ensayo general. La misma imagen que irá a producción, la misma configuración salvo los secretos, el mismo tipo de infraestructura en menor tamaño. Aquí se ensaya también la reversión.
- **`produccion`** (*production*): donde están Renata y los demás clientes. En Kubernetes, el *Deployment* `pedidos` del espacio de nombres `tienda`, con 3 réplicas y escalado automático de 3 a 10.

La regla que sostiene a los cuatro la vio el [capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html): la imagen se construye una vez y se **promueve** sin cambios de un ambiente al siguiente. Lo que cambia entre ambientes es lo que está afuera de la imagen: la configuración, los secretos, los datos y el tamaño. Si en preproducción corriera otra imagen o con otra configuración, el ensayo general no ensayaría nada. La metodología *The Twelve-Factor App* llama a esto **paridad entre desarrollo y producción** (*dev/prod parity*) y distingue tres brechas que hay que achicar: de tiempo (el código tarda semanas en llegar), de personal (quien escribe no es quien despliega) y de herramientas (una base de datos en la computadora y otra en producción).

Los ambientes también separan a la gente: Diego tiene acceso total a `desarrollo` y casi ninguno a `produccion`, y solo el pipeline despliega en los cuatro.

*Diagrama: **El camino de la 1.5.0 por los ambientes.** Cuatro franjas de izquierda a derecha: desarrollo, pruebas, preproducción y producción. Una sola caja con la imagen `pedidos:1.5.0`, firmada, viaja por las cuatro con flechas de «promover»; la imagen no cambia. Debajo de cada franja, lo que sí cambia: los datos (inventados, de prueba, enmascarados o sintéticos, reales), la configuración y quién tiene acceso (Diego todo; el equipo; plataforma; nadie a mano, solo el pipeline). Entre preproducción y producción, una puerta con tres cerraduras: solicitud de cambio (RFC), aprobación (OK) y la hora de la ventana. Al pie: la misma imagen se promueve sin cambios; lo que cambia está afuera. A la derecha, en producción, el *Deployment* `pedidos` en el espacio de nombres `tienda` con sus réplicas y, al lado, Renata.* ([ver el diagrama](https://aaramirez.github.io/devops/11-cambios-en-produccion.html#11-diagrama-1))

## La solicitud de cambio (RFC): qué cambia, por qué, el riesgo y cómo se revierte

Una **solicitud de cambio** (*request for change*, RFC) es el documento que describe un cambio en producción antes de hacerlo. El nombre viene de ITIL, el marco de buenas prácticas de gestión de servicios de TI más difundido (no son los RFC de la IETF). Sirve para tres personas distintas: para quien aprueba, que necesita entender el cambio sin leer el código; para quien está de guardia esa noche, que necesita saber qué cambió si algo falla; y para quien audita dentro de un año, que necesita saber quién autorizó qué.

La plantilla de Tienda Ejemplo, `cap11_cambios_en_produccion/rfc-plantilla.md`, pide pocas cosas, y todas responden una pregunta:

- **qué cambia**, en una o dos frases para alguien que no leyó el código, con el enlace a la pull request;
- **por qué**, el problema que resuelve;
- **el riesgo y el impacto**: a cuántos usuarios toca, si el servicio deja de responder, si cambia el esquema de la base;
- **cómo se hace**: la estrategia de despliegue y si la ejecuta el pipeline o una persona;
- **cómo se revierte**: el plan, si se ensayó y cuántos minutos tarda;
- **las pruebas y la evidencia**: el pipeline, preproducción;
- **cuándo y a quién se avisa**: la ventana con su zona horaria y la lista de equipos que consumen el servicio.

El campo más importante es el de la reversión. Si no sabes cómo volver atrás, no estás listo para ir adelante. Un plan de reversión real dice qué se hace («volver a la imagen 1.4.0, que sigue corriendo durante el canario»), quién lo decide y con qué señal («si la 1.5.0 da más errores o más latencia que la 1.4.0»), y cuánto tarda. Y no todo se revierte igual: si el cambio modificó el esquema de la base de forma incompatible, volver a la imagen anterior no devuelve los datos a como estaban. Por eso el [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html) separa las migraciones en pasos compatibles, expandir y contraer, y por eso una migración incompatible pesa tanto en el riesgo.

La solicitud de la 1.5.0 es la **RFC-2026-0412**, en `rfc-2026-0412.json`:

```
{
  "id": "RFC-2026-0412",
  "titulo": "Desplegar pedidos 1.5.0 (filtro por canal) en producción",
  "solicitante": "Diego Paz",
  "responsable": "Gonzalo Zambrano",
  "tipo": "normal",
  "impacto": { "usuarios": "parcial", "caidaEsperada": false, "datos": "ninguno" },
  "despliegue": { "estrategia": "canario", "automatizado": true },
  "reversion": {
    "plan": "Volver a la imagen pedidos:1.4.0, que sigue corriendo...",
    "probada": true,
    "minutos": 5
  },
  "pruebas": { "pipeline": true, "preproduccion": true },
  "ventana": {
    "inicio": "2026-12-03T09:00:00-05:00",
    "fin": "2026-12-03T10:00:00-05:00"
  }
}
```

¿Cuánto riesgo tiene? La idea clásica es que el riesgo combina la **probabilidad** de que algo salga mal con el **impacto** si sale mal. Cada organización la aterriza en una **matriz de riesgo** (*risk matrix*) con sus propios criterios; la del curso, en `riesgo.mjs`, es un ejemplo y suma puntos por lo que vuelve peligroso un cambio: tocar a todos los usuarios a la vez (2), dejar el servicio sin responder (2), una migración incompatible (3), una reversión sin ensayar (2) o que tarde más de 30 minutos (1), un despliegue a mano (1) o a todos de una vez (1), saltarse el pipeline o preproducción (2 cada uno) y un fallo reciente del mismo servicio (1). Hasta 2 puntos el riesgo es bajo; de 3 a 5, medio; desde 6, alto. El riesgo baja con lo que ya se probó y con lo que hace fácil volver atrás. La 1.5.0 suma un solo punto: el canario la muestra a una parte de los usuarios.

*Diagrama: **Anatomía de la solicitud de cambio RFC-2026-0412.** Una ficha grande dividida en bloques de colores. Arriba, la identificación: número, título, solicitante (Diego Paz) y responsable (Gonzalo Zambrano). A la izquierda, «qué» y «por qué», con el enlace a la pull request #48. En el centro, el riesgo: tres perillas (usuarios: parcial; caída: no; datos: ninguno) y una barra de puntos con la aguja en 1, zona verde «bajo». A la derecha, en un recuadro destacado en naranja, «cómo se revierte»: volver a la 1.4.0, probado, 5 minutos. Abajo, la ventana (jueves 3 de diciembre, 09:00 a 10:00, hora de Quito), la evidencia (pipeline y preproducción) y a quién se avisa (Olga y Esteban). Al pie, la frase: si no sabes cómo volver atrás, no estás listo para ir adelante.* ([ver el diagrama](https://aaramirez.github.io/devops/11-cambios-en-produccion.html#11-diagrama-2))

### Práctica (en la terminal): El validador de la solicitud de cambio

Vas a revisar la RFC de la 1.5.0 y dos solicitudes de ejemplo de la carpeta: una de riesgo alto y una incompleta. Desde la carpeta `pedidos-devops` (si no la tienes, las tres primeras líneas de la primera práctica del [capítulo 2](https://aaramirez.github.io/devops/02-git.html) la descargan):

```
node cap11_cambios_en_produccion/riesgo.mjs
node cap11_cambios_en_produccion/riesgo.mjs cap11_cambios_en_produccion/rfc-ejemplo-alto-riesgo.json
node cap11_cambios_en_produccion/riesgo.mjs cap11_cambios_en_produccion/rfc-ejemplo-incompleta.json
```

1. En la primera salida, mira cuántos puntos suma la 1.5.0 y qué aprobaciones pide.
2. En la segunda, lee cada factor que sube el riesgo y qué aprobaciones se agregan.
3. En la tercera, busca qué campo falta y por qué la fecha no sirve.

**Qué observar:** la RFC-2026-0412 está completa, suma 1 punto (riesgo bajo) y pide la revisión de la pull request, el pipeline en verde y una aprobación automática por regla; la fecha, jueves 3 de diciembre a las 09:00, cae dentro de la ventana, y el programa termina con «Lista para aprobar.» y código 0. La de riesgo alto (renombrar un campo de la base y de la API en un solo paso, a mano, sin ensayar la reversión) suma 14 puntos y pide además al dueño del servicio, a plataforma y al comité de cambios. La incompleta no tiene plan de reversión y cae en el congelamiento de Black Friday: termina con «No está lista» y código 1, que es lo que un pipeline usaría para detenerse.

> **Laboratorio interactivo: Arma una solicitud de cambio: completa cada campo y mira el nivel de riesgo y las aprobaciones que pide**
>
> Empieza con la RFC-2026-0412 de la 1.5.0. Cambia el impacto, los datos, la estrategia y la reversión, borra un campo obligatorio o mueve la fecha a Black Friday o a la víspera de Navidad, y mira cómo cambian los puntos, el nivel de riesgo, las aprobaciones y el veredicto.
>
> Las reglas son las de `riesgo.mjs` y el calendario el de `calendario.json`: una matriz de riesgo de ejemplo, no la de una norma. La fecha se lee en hora de Quito (-05:00).
>
> Se usa en la página: https://aaramirez.github.io/devops/11-cambios-en-produccion.html#11-lab-1

## Cambios estándar, normales y de emergencia

No todos los cambios merecen la misma ceremonia. ITIL distingue tres tipos, y casi todas las herramientas de gestión de cambios del mercado los usan con esos nombres.

Un **cambio estándar** (*standard change*) es de bajo riesgo, se repite seguido y sigue un procedimiento documentado que se aprobó una vez, por adelantado. Cada vez que se hace, no se pide permiso: se registra. En el servicio de pedidos, por ejemplo, renovar el certificado TLS con el procedimiento automatizado, rotar una clave con el gestor de secretos del [capítulo 5](https://aaramirez.github.io/devops/05-kubernetes.html) o subir el máximo de réplicas dentro del rango que ya se aprobó. Lo que define a un cambio estándar es el catálogo: si no está en la lista de cambios preaprobados, no es estándar, aunque parezca chico. Y si un cambio que pide ser estándar resulta de riesgo medio, `riesgo.mjs` lo reclasifica como normal.

Un **cambio normal** (*normal change*) es todo lo demás que se planea: se evalúa, se aprueba según su riesgo y se programa en una ventana. La 1.5.0 es un cambio normal de riesgo bajo.

Un **cambio de emergencia** (*emergency change*) es el que no puede esperar: un incidente en curso, una vulnerabilidad que se está explotando. Imagina que la 1.5.0 hubiera roto la lista de pedidos de la app un viernes a las once de la noche. La corrección, la 1.5.1, no espera al comité del martes ni a la ventana del lunes: la aprueba en minutos una **autoridad de cambios de emergencia** (*emergency change advisory board*, ECAB), que en Tienda Ejemplo son el dueño del servicio y quien está de guardia. Pero emergencia no significa sin control: el cambio se registra igual, y después pasa por el comité y por un postmortem como los del [capítulo 10](https://aaramirez.github.io/devops/10-sre.html).

*Diagrama: **Tres tipos de cambio, tres caminos.** Un rombo de entrada: «¿está en el catálogo de cambios preaprobados y es de riesgo bajo?». Si sí, el camino del cambio estándar: se ejecuta con su procedimiento y se registra (ejemplo: renovar el certificado TLS). Si no, otro rombo: «¿hay un incidente en curso o una vulnerabilidad explotada?». Si sí, el camino de emergencia: aprobación de la ECAB en minutos, cambio inmediato, registro y revisión posterior con postmortem (ejemplo: la 1.5.1 un viernes por la noche). Si no, el camino normal: calcular el riesgo, conseguir las aprobaciones que pide y esperar la ventana (ejemplo: la 1.5.0). Al pie de los tres caminos, la misma caja: todo queda registrado.* ([ver el diagrama](https://aaramirez.github.io/devops/11-cambios-en-produccion.html#11-diagrama-3))

La investigación de DORA da un consejo sobre las emergencias que vale para todo el capítulo: hay que hacer el proceso normal tan rápido y confiable que sirva también para las emergencias. Si el proceso normal tarda una semana, la gente empieza a declarar emergencias para saltárselo, y el camino de emergencia, que tiene menos controles, se vuelve el habitual.

## El comité de cambios y las aprobaciones automáticas

La forma tradicional de aprobar un cambio normal es el **comité de cambios** (*change advisory board*, CAB): un grupo de personas de distintas áreas (operación, seguridad, el negocio, los equipos de los servicios vecinos) que se reúne cada semana, revisa las solicitudes y decide. Tiene una razón de ser: alguien que no escribió el cambio mira sus consecuencias, y los equipos se enteran de lo que van a cambiar los demás. Esa razón, la **separación de funciones** (*segregation of duties*), que nadie controle un proceso de punta a punta, es lo que piden muchas normas de cumplimiento.

El problema es el precio. La página de DORA sobre la aprobación de cambios resume lo que encontró el informe *State of DevOps* de 2019: la aprobación por personas externas al equipo, como un comité o un gerente, tiene un efecto negativo en el desempeño de entrega, y no se encontró evidencia de que un proceso de revisión externo más formal se asociara con una tasa de fallos menor. La explicación que propone es que un proceso pesado frena la entrega, el equipo junta más cambios en cada despliegue, y los despliegues grandes y poco frecuentes son más riesgosos. Lo que recomienda:

1. cumplir la separación de funciones con la **revisión entre pares** (*peer review*), con los comentarios y las aprobaciones registrados en la plataforma de desarrollo, como la pull request del [capítulo 2](https://aaramirez.github.io/devops/02-git.html);
2. detectar y corregir los cambios malos temprano con pruebas continuas, integración continua y buena observabilidad;
3. reservar al comité para lo que sí le toca: coordinar entre equipos, ayudar a mejorar el proceso y decidir lo que necesita una firma del negocio.

La **aprobación automática** (*automated approval*) es la consecuencia práctica. Para un cambio normal de riesgo bajo, la autoridad que aprueba es una regla, no una reunión: si la pull request tiene la aprobación de otra persona, el pipeline está en verde (pruebas, análisis, firma y SBOM del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html)) y la solicitud calcula riesgo bajo, el cambio queda aprobado y el registro guarda las tres evidencias. Las plataformas lo traen hecho: en GitHub Actions, un ambiente de despliegue puede exigir **revisores requeridos** (*required reviewers*), hasta seis personas o equipos de los que basta que uno apruebe, con la opción de impedir que apruebe quien disparó el despliegue y un **temporizador de espera** (*wait timer*) antes de seguir; GitLab tiene ambientes protegidos y aprobaciones de despliegue. En Tienda Ejemplo, el ambiente `produccion` pide la aprobación de alguien de plataforma solo cuando el riesgo es medio o alto, y el comité ve los de riesgo alto.

*Diagrama: **Quién aprueba según el riesgo.** De izquierda a derecha, la solicitud calculada por el pipeline entra a un repartidor con tres salidas. Riesgo bajo (como la 1.5.0, 1 punto): dos casillas marcadas (pull request aprobada por otra persona, pipeline en verde) y la aprobación automática por regla; tiempo de espera: minutos. Riesgo medio: además, el dueño del servicio y plataforma aprueban en el ambiente protegido; tiempo: horas. Riesgo alto (como el ejemplo de 14 puntos): además, el comité de cambios del martes; tiempo: días. Debajo, una franja gris común a los tres: evidencia registrada sola (quién escribió, quién aprobó, qué pruebas, qué imagen). Arriba, la cita resumida de DORA: la revisión entre pares y la automatización, no un comité externo para todo.* ([ver el diagrama](https://aaramirez.github.io/devops/11-cambios-en-produccion.html#11-diagrama-4))

## Ventanas de cambio y congelamientos

Aunque el cambio esté aprobado, no se hace a cualquier hora. Una **ventana de cambio** (*change window*) es el horario en que se permite cambiar producción. Un **congelamiento** (*change freeze*) es un período en que no se permite, salvo emergencias.

Las ventanas responden a una pregunta: ¿cuándo es más barato que algo salga mal? Durante años, la respuesta tradicional fue la madrugada, con pocos usuarios conectados. Para un servicio que se despliega con canario y se revierte en minutos, la respuesta suele ser la contraria: en horario laboral, cuando el equipo está despierto, los servicios vecinos tienen a su gente disponible y un problema se ve enseguida. Tienda Ejemplo eligió de lunes a jueves de 09:00 a 16:00 y los viernes de 09:00 a 12:00, hora de Quito. Nadie empieza un cambio un viernes por la tarde: si algo sale mal, tiene que haber quién lo atienda.

Los congelamientos responden a otra: ¿cuándo cuesta demasiado un error? Para una tienda en línea, en las semanas de más ventas. Black Friday fue el viernes 27 de noviembre de 2026 y Cyber Monday el lunes 30; el calendario de Tienda Ejemplo congela producción del lunes 23 de noviembre al martes 1 de diciembre, los dos días incluidos. El segundo congelamiento va del viernes 18 de diciembre de 2026 al domingo 3 de enero de 2027: Navidad, mucha venta y medio equipo de vacaciones. Lo que se congela es producción, no el código: Diego hizo su commit de la 1.5.0 el 1 de diciembre, en pleno congelamiento, y estuvo bien; lo que no podía era desplegarlo. La página de DORA sobre el desarrollo en el tronco desaconseja los congelamientos de código, en los que nadie puede integrar; un congelamiento de los despliegues en una semana crítica es otra cosa, y es una decisión del negocio.

*Diagrama: **El calendario de cambios de noviembre de 2026 a enero de 2027.** Una franja de semanas, de lunes a domingo. Las ventanas aparecen como bloques verdes de lunes a jueves (09:00 a 16:00) y un bloque más corto los viernes (09:00 a 12:00); sábados y domingos, vacíos. Dos zonas rayadas en naranja: «Black Friday y Cyber Monday», del 23 de noviembre al 1 de diciembre, y «Fin de año», del 18 de diciembre al 3 de enero. Sobre las fechas, marcas: el commit de Diego el martes 1 (dentro del congelamiento: el código no se congela), la RFC el miércoles 2 a las 16:30 y el despliegue de la 1.5.0 el jueves 3 a las 09:00. Al pie: las emergencias pasan siempre.* ([ver el diagrama](https://aaramirez.github.io/devops/11-cambios-en-produccion.html#11-diagrama-5))

El calendario de Tienda Ejemplo no vive en una planilla que alguien consulta: vive en `calendario.json`, versionado junto al servicio, y el pipeline lo lee antes de promover. `calendario.mjs` dice si una fecha sirve y, si no, cuándo es la siguiente ventana; `proceso.mjs` usa el mismo calendario para comparar cuándo llega a producción la 1.5.0 por dos caminos distintos, el del comité semanal y el de la aprobación automática.

### Práctica (en la terminal): El calendario de cambios y el mismo cambio por dos caminos

Vas a consultar el calendario con tres fechas y a comparar los dos caminos de la 1.5.0. Desde la carpeta `pedidos-devops`:

```
node cap11_cambios_en_produccion/calendario.mjs
node cap11_cambios_en_produccion/calendario.mjs 2026-11-27T10:00:00-05:00
node cap11_cambios_en_produccion/calendario.mjs 2026-12-17T16:30:00-05:00
node cap11_cambios_en_produccion/calendario.mjs 2026-12-24T03:00:00-05:00 emergencia
node cap11_cambios_en_produccion/proceso.mjs
```

1. La primera línea muestra las ventanas y los congelamientos.
2. En la segunda y la tercera, mira el motivo del rechazo y la siguiente ventana que propone.
3. En la última, compara dónde se va el tiempo en cada camino: trabajo o espera.

**Qué observar:** Black Friday cae en el congelamiento y la siguiente ventana es el miércoles 2 de diciembre a las 09:00. El jueves 17 a las 16:30 ya pasó la ventana del día, el viernes 18 empieza el congelamiento de fin de año y la siguiente es el lunes 4 de enero de 2027 a las 09:00. La emergencia del 24 de diciembre a las 03:00 se permite, con la aprobación de emergencia. Con la solicitud lista el miércoles 2 a las 16:30, el proceso manual con comité del martes llega a producción el miércoles 9 a las 10:30 (6 d 18 h, de las que solo 3 h 30 min son trabajo) y el pipeline con aprobación automática el jueves 3 a las 09:30 (17 h, casi todas esperando la ventana de la mañana). Las duraciones de cada paso son de ejemplo; las esperas salen del calendario.

## Ética de los entornos: datos de producción fuera de producción, acceso mínimo y acceso de emergencia

Los ambientes que no son producción tienen una tentación: usar los datos de producción. Para reproducir un error de Renata, nada parece más fácil que copiar la base entera a `pruebas`. Es una mala idea por tres razones.

La primera es la **privacidad**. Los datos de los clientes (nombres, correos, direcciones, lo que compraron) son datos personales, y las leyes de protección de datos de la región, como la Ley Orgánica de Protección de Datos Personales de Ecuador, de 2021, limitan para qué se usan. Los clientes de Tienda Ejemplo dieron sus datos para comprar, no para que un equipo pruebe un filtro. La segunda es la **seguridad**: un ambiente de pruebas tiene más gente con acceso, menos vigilancia y más herramientas sueltas, y por eso es por donde se escapan los datos. La tercera son los **efectos reales**: una copia de producción trae correos, teléfonos y direcciones de webhooks de verdad, y una prueba puede terminar mandándole un correo a Renata. GitLab lo documenta en el postmortem de su caída de 2017: al copiar su base de producción a su ambiente de *staging*, uno de los pasos era quitar todos los webhooks, para que no se dispararan por accidente.

> **Imagínalo así.** Probar con los datos de producción es como ensayar una obra leyendo en voz alta las cartas personales del público. Tal vez el ensayo sale más realista, pero esas cartas no eran tuyas.

La alternativa preferida son los **datos sintéticos** (*synthetic data*): inventados, con la forma de los reales, como los de `datos/tienda.json`, que son una muestra inventada de la base del curso. Cuando hace falta algo más parecido a producción, se usa una copia **enmascarada** (*data masking*): se reemplazan los datos personales antes de que salgan. Las técnicas más comunes son tres:

- **seudonimizar** (*pseudonymization*): cambiar cada valor por un seudónimo estable, calculado con una función con clave secreta como HMAC-SHA256. El mismo correo da siempre el mismo seudónimo, así que los cruces entre tablas siguen funcionando, y sin la clave no se puede volver al original probando nombres. El Reglamento General de Protección de Datos europeo la define en su artículo 4 y aclara que los datos seudonimizados siguen siendo datos personales: es una medida de protección, no una salida de la ley;
- **generalizar**: dejar solo lo necesario, como la red de una dirección IP (`203.0.113.0/24` en lugar de `203.0.113.45`);
- **redactar**: quitar el valor del todo, o dejar solo una parte, como los últimos cuatro dígitos de una tarjeta.

El enmascarador del curso, `enmascarar.mjs`, aplica esas técnicas a la muestra de la tienda y después busca en la copia cada valor original: si encuentra uno, la copia no sale. Los correos enmascarados terminan en `ejemplo.invalid`, un dominio reservado por el [RFC 2606](https://www.rfc-editor.org/rfc/rfc2606) de la IETF para que nunca exista: un correo de prueba no le llega a nadie.

### Práctica (en la terminal): Enmascara los datos antes de que salgan de producción

Vas a enmascarar la muestra de la tienda con la clave de ejemplo y después con otra clave. Desde la carpeta `pedidos-devops`:

```
# Windows (PowerShell)
node cap11_cambios_en_produccion/enmascarar.mjs
$env:CLAVE_ENMASCARADO = "otra-clave-de-practica"
node cap11_cambios_en_produccion/enmascarar.mjs
Remove-Item Env:CLAVE_ENMASCARADO

# macOS y Linux
node cap11_cambios_en_produccion/enmascarar.mjs
CLAVE_ENMASCARADO=otra-clave-de-practica node cap11_cambios_en_produccion/enmascarar.mjs
```

1. Compara los nombres y los correos de las dos corridas.
2. Abre `cap11_cambios_en_produccion/dist/tienda-enmascarada.json` y busca `Renata`.

**Qué observar:** con la clave de ejemplo, Renata Ortiz (1042) pasa a «Cliente 1422c8» con el correo `c-76c2b4cc@ejemplo.invalid`, y la otra clienta de la muestra (2318) a «Cliente 571299»; el programa avisa que usa la clave de ejemplo. Con la otra clave, los seudónimos cambian por completo, pero el `clienteId` y la ciudad se conservan, y el pedido 59521 sigue apuntando al cliente 1042. La copia no contiene «Renata» y el programa termina con «Sin fugas». En un equipo real, la clave vive en el gestor de secretos, no en una variable escrita a mano.

El segundo tema ético es quién puede tocar producción. El **principio de mínimo privilegio** (*principle of least privilege*) dice que cada persona y cada programa tiene solo el acceso que necesita para su trabajo, y nada más; el catálogo de controles de seguridad del NIST (SP 800-53) lo incluye como control AC-6. En Tienda Ejemplo eso significa que nadie tiene acceso permanente para cambiar producción a mano: el pipeline despliega, la gente mira los paneles y los logs con permisos de lectura, y quien necesita más lo pide por un tiempo limitado, con un motivo que queda registrado. Esa forma de pedir acceso solo cuando hace falta se llama **acceso justo a tiempo** (*just-in-time access*).

¿Y si el pipeline está caído justo cuando hay un incidente? Para eso existe el **acceso de emergencia** (*break-glass access*, «romper el vidrio»), por la caja de vidrio del extintor que solo se rompe en un incendio: una cuenta con privilegios altos que se usa solo cuando las vías normales no funcionan. La documentación de Microsoft Entra ID, por ejemplo, recomienda tener dos o más cuentas de acceso de emergencia, usarlas solo en esos casos y vigilar cada inicio de sesión. En Tienda Ejemplo, usar la cuenta de emergencia dispara una alerta al equipo, y después cada uso se revisa como un cambio de emergencia.

> **Un caso real.** **Un comando en el servidor equivocado (GitLab, 2017).** El 31 de enero de 2017, GitLab.com estuvo caído muchas horas y perdió datos de producción. Según su postmortem público, un ingeniero que intentaba recuperar la réplica de su base de datos borró el directorio de datos creyendo que estaba en el servidor secundario, cuando estaba en el primario; detuvo el proceso un segundo o dos después de notarlo, pero ya se habían borrado unos 300 GB. Al buscar los respaldos, el proceso de encontrarlos y usarlos falló por completo, y la recuperación salió de una copia hecha a mano unas 6 horas antes. Se perdieron los cambios en la base de datos entre las 17:20 y las 00:00 UTC: según su mejor estimación, unos 5.000 proyectos, 5.000 comentarios y 700 cuentas nuevas. Los repositorios de código no se perdieron. El problema no fue una persona, sino un sistema que dejaba escribir comandos destructivos a mano en producción, con dos servidores difíciles de distinguir y respaldos que nadie había probado restaurar.

*Diagrama: **Datos y acceso: lo que sale de producción y lo que entra.** Dos mitades. Arriba, los datos: la base de producción con Renata Ortiz y su correo; una flecha pasa por el enmascarador (seudónimo con HMAC y clave secreta, generalización de la IP, redacción de la tarjeta) y llega a preproducción como «Cliente 1422c8» y `c-76c2b4cc@ejemplo.invalid`; una comprobación de fugas con una cruz roja sobre el camino directo «copiar la base tal cual». Abajo, el acceso: tres puertas a producción. La del pipeline, siempre abierta y la única que despliega; la del acceso justo a tiempo, con un reloj y un motivo registrado, para leer o diagnosticar; y la caja de vidrio del acceso de emergencia, con una alarma que avisa al equipo y una revisión posterior.* ([ver el diagrama](https://aaramirez.github.io/devops/11-cambios-en-produccion.html#11-diagrama-6))

## Cómo conviven el proceso de cambios y el despliegue continuo

A primera vista, todo este capítulo parece lo contrario de los anteriores: el curso empujó cambios pequeños y seguidos, y ahora aparecen solicitudes, comités y calendarios. Las dos cosas se reconcilian cuando se mira para qué sirve cada pieza del proceso de cambios y se pregunta si el pipeline ya la cumple.

El libro de SRE de Google lo dice en su introducción: según su experiencia, alrededor del 70 % de las caídas se deben a cambios en un sistema en vivo, y las buenas prácticas usan la automatización para tres cosas: desplegar de forma progresiva, detectar los problemas rápido y con precisión, y revertir con seguridad cuando aparecen. Son exactamente las tres preguntas que una RFC le hace a un cambio. La diferencia es quién las responde.

- **¿Qué cambia y por qué?** Lo dicen la pull request y los mensajes de Conventional Commits del [capítulo 2](https://aaramirez.github.io/devops/02-git.html). El pipeline arma la solicitud a partir de ellos.
- **¿Quién lo aprobó?** La revisión entre pares, registrada en la pull request, y la regla de aprobación automática según el riesgo.
- **¿Se probó?** El pipeline, con su evidencia: pruebas, análisis, firma y SBOM, y la misma imagen en preproducción.
- **¿Cuándo?** El calendario versionado, que el pipeline consulta antes de promover.
- **¿Cómo se revierte?** El canario con análisis automático del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html), que vuelve a la 1.4.0 solo si la 1.5.0 empeora las cosas: una reversión que se ensaya en cada despliegue.
- **¿Quedó registrado?** Cada paso deja su rastro, y el registro sirve igual al que está de guardia y a la auditoría.

Así, el proceso de cambios no desaparece: se vuelve código. Lo que el comité semanal hacía mirando documentos, el pipeline lo hace en cada cambio con datos, y el comité se queda con lo que no se puede automatizar, como el cambio de 14 puntos que renombra un campo de la API. Un último mecanismo une este capítulo con el [capítulo 10](https://aaramirez.github.io/devops/10-sre.html): cuando un servicio agota su presupuesto de error, la política de SRE congela los cambios que no sean de confiabilidad hasta recuperarlo. Es un congelamiento que no sale del calendario, sino de los datos.

> **Laboratorio interactivo: El mismo cambio por el proceso manual y por un pipeline con aprobación automática: tiempo y controles de cada uno**
>
> Elige cuándo está lista la solicitud, el nivel de riesgo y cada cuánto se reúne el comité, y mira las dos líneas de tiempo: cuándo llega la 1.5.0 a producción por cada camino, cuánto es trabajo y cuánto es espera. Debajo, la tabla de controles muestra qué cumple cada camino y cómo.
>
> Las duraciones de cada paso son de ejemplo, las mismas de `proceso.mjs`; las esperas salen del calendario de cambios (hora de Quito). La franja llena es trabajo; la rayada, espera.
>
> Se usa en la página: https://aaramirez.github.io/devops/11-cambios-en-produccion.html#11-lab-2

> **En la práctica.** **El jueves 3 de diciembre, el filtro por canal llega a producción.** El miércoles a las 16:30, el pipeline arma la RFC-2026-0412 desde la pull request #48, calcula un punto de riesgo y la aprueba por regla: la pull request ya tiene la aprobación de Gonzalo y todo está en verde. La ventana de ese día cerró a las 16:00, así que el despliegue queda programado para la mañana siguiente. Antes, el aviso automático llega al canal del equipo, con Olga Montoya y Esteban Arango, que usan la lista de pedidos en el panel y en la app. El jueves a las 09:00 empieza el canario: la 1.5.0 recibe una parte del tráfico y el análisis la compara con la 1.4.0. A las 09:12, en el 25 %, los errores pasan del umbral y el análisis la revierte solo, como cuenta el [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html). Nadie tuvo que pedir permiso para revertir: el plan de reversión estaba aprobado en la solicitud. Diego corrige el error, la 1.5.1 vuelve a pasar el pipeline y, dentro de la misma solicitud y de la ventana del día, llega al 100 % esa tarde. El pipeline cierra la solicitud con el resultado («exitoso, con una reversión»), la imagen exacta que quedó corriendo y los enlaces a la evidencia. Gonzalo no escribió un solo comando en producción. Su trabajo fue antes: decidir la matriz de riesgo, el calendario y las reglas, y revisar que la reversión de verdad funcione.

## Lo que te llevas

**Cada cambio en producción es pequeño, aprobado, registrado y reversible.** Los ambientes son ensayos cada vez más fieles: `desarrollo`, `pruebas` y `preproduccion` reciben la misma imagen que irá a `produccion`, y entre ellos solo cambian la configuración, los datos y quién tiene acceso. La solicitud de cambio responde qué cambia, por qué, cuánto riesgo tiene y, sobre todo, cómo se vuelve atrás; el riesgo sube con lo que toca a todos y con lo que impide revertir, y baja con lo que ya se probó. Los cambios estándar están preaprobados en un catálogo, los normales se aprueban según su riesgo y los de emergencia no esperan, pero se registran y se revisan. La investigación de DORA muestra que un comité externo para todo frena la entrega sin reducir los fallos, y que la revisión entre pares con aprobaciones automáticas cumple la separación de funciones. Las ventanas y los congelamientos protegen los momentos caros, como Black Friday y fin de año, sin congelar el código. Los datos de producción no salen sin enmascarar, nadie tiene acceso permanente para cambiar producción a mano y el acceso de emergencia avisa cuando se usa. Y cuando el pipeline responde las preguntas de la RFC con evidencia, el proceso de cambios y el despliegue continuo son la misma cosa. En el capítulo siguiente, todo lo aprendido en el curso se vuelve instrucciones para que un asistente de IA genere infraestructura y pipelines que pasen estas mismas puertas.

## Pruébate

### Pruébate

- **¿Por qué preproducción tiene que correr la misma imagen que producción, y qué puede cambiar entre los dos ambientes?**
  Respuesta: Porque si corre otra imagen, el ensayo no prueba lo que va a producción. Cambian la configuración, los secretos, los datos y el tamaño, que viven fuera de la imagen.
- **¿Qué campo de la RFC es el más importante y qué tiene que decir?**
  Respuesta: El plan de reversión: qué se hace, quién lo decide y con qué señal, si se ensayó y cuánto tarda. Si no sabes cómo volver atrás, no estás listo para ir adelante.
- **La 1.5.0 suma 1 punto y el ejemplo de renombrar `total` suma 14. ¿Qué factores hacen la diferencia?**
  Respuesta: El ejemplo toca a todos a la vez, deja el servicio sin responder, cambia el esquema de forma incompatible, no ensayó la reversión, tarda 90 minutos en revertir, se despliega a mano y de una vez, y no pasó por preproducción.
- **¿En qué se diferencia un cambio estándar de uno normal de riesgo bajo?**
  Respuesta: El estándar está en un catálogo de cambios preaprobados con un procedimiento documentado: se ejecuta y se registra. El normal se evalúa cada vez, aunque la aprobación sea automática por regla.
- **Según DORA, ¿qué reemplaza al comité de cambios para cumplir la separación de funciones?**
  Respuesta: La revisión entre pares registrada en la plataforma de desarrollo, más la automatización (pruebas continuas, integración continua, observabilidad) que detecta los cambios malos temprano.
- **Diego hizo un commit el 1 de diciembre, en pleno congelamiento de Black Friday. ¿Rompió alguna regla?**
  Respuesta: No. El congelamiento es de los cambios en producción, no del código: se puede seguir integrando en el tronco, pero no desplegar hasta que termine.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma ISO/IEC 20000 y cómo se relaciona con ITIL?
   Pista: busca «ISO/IEC 20000-1 gestión de servicios».
2. ¿Qué exige la ley Sarbanes-Oxley (SOX) a las empresas que cotizan en Estados Unidos sobre los cambios en sus sistemas financieros, y por qué aparece la separación de funciones?
   Pista: busca «SOX section 404 IT general controls change management».
3. ¿Qué es el k-anonimato y por qué quitar los nombres no siempre alcanza para que los datos sean anónimos?
   Pista: busca «k-anonymity Latanya Sweeney».
4. ¿Qué es una herramienta de gestión de accesos privilegiados (PAM) y cómo implementa el acceso justo a tiempo?
   Pista: busca «privileged access management just-in-time».
5. ¿Cómo se generan datos sintéticos que conserven las estadísticas de los reales sin copiar a ninguna persona?
   Pista: busca «synthetic data generation differential privacy».

## Para saber más

### Para saber más

- [Streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/) · la investigación de DORA sobre los comités y la revisión entre pares, en inglés
- [Release Engineering](https://sre.google/sre-book/release-engineering/) · el capítulo del libro de SRE de Google sobre cómo se publican los cambios, en inglés
- [Managing environments for deployment](https://docs.github.com/en/actions/managing-workflow-runs-and-deployments/managing-deployments/managing-environments-for-deployment) · revisores requeridos y temporizadores en los ambientes de GitHub Actions, en inglés
- [Paridad entre desarrollo y producción](https://12factor.net/es/dev-prod-parity) · el décimo factor de The Twelve-Factor App, en español
- [Postmortem of database outage of January 31](https://about.gitlab.com/blog/2017/02/10/postmortem-of-database-outage-of-january-31/) · el postmortem completo de GitLab, en inglés
- [Manage emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access) · las cuentas de acceso de emergencia en Microsoft Entra ID, en inglés
