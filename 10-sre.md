---
titulo: "SRE: objetivos de servicio e incidentes"
curso: "DevOps"
posicion: "Capítulo 10 de 12"
url: https://aaramirez.github.io/devops/10-sre.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# SRE: objetivos de servicio e incidentes

*Con logs, métricas y trazas, Gonzalo Zambrano ve todo lo que le pasa al servicio de pedidos. Falta decidir qué es «estar bien»: ¿cuánta falla es aceptable, cuándo se despierta a alguien y cuándo se deja de desplegar? Este capítulo cuenta cómo Google empezó en 2003 a operar con ingeniería de software y recorre lo que salió de ahí: indicadores, objetivos y acuerdos de servicio (SLI, SLO y SLA), el presupuesto de error de 43 minutos al mes y las alertas por tasa de consumo de varias ventanas, el trabajo repetitivo que se automatiza, las guardias con sus manuales, la gestión de un incidente real de Tienda Ejemplo en pleno Black Friday, el postmortem sin culpables que lo siguió y los experimentos de caos que buscan la próxima falla antes que los clientes.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/10-sre.html.

## SRE: operar con ingeniería de software (Google, 2003)

El [capítulo 9](https://aaramirez.github.io/devops/09-observabilidad.html) dejó a Gonzalo Zambrano con un panel lleno de curvas y unas alertas por síntomas. Pero una pregunta quedó abierta: ¿cuántos errores son demasiados? Diego Paz quiere desplegar la 1.6.0 esta semana; Gonzalo recuerda el último fin de semana con errores. Si cada discusión se resuelve por quién grita más fuerte, vuelve el muro entre desarrollo y operación del [capítulo 1](https://aaramirez.github.io/devops/01-que-es-devops.html).

Google se encontró con esa misma pelea a principios de los años 2000. En 2003, Benjamin Treynor Sloss entró a Google y le encargaron un «equipo de producción» de siete ingenieros. En lugar de llenarlo de administradores de sistemas, lo armó con ingenieros de software y les pidió que resolvieran la operación como un problema de software. Ese equipo es el origen de la **ingeniería de confiabilidad de sitios** (*Site Reliability Engineering*, SRE). En el libro «Site Reliability Engineering» (O'Reilly, 2016), Treynor lo resume en una frase: SRE es lo que pasa cuando le pides a un ingeniero de software que diseñe un equipo de operaciones. En 2018 salió un segundo libro, «The Site Reliability Workbook», con la práctica paso a paso; los dos se leen gratis en sre.google.

> **Imagínalo así.** Un equipo de SRE se parece al mantenimiento de una aerolínea. No se trata de que los aviones nunca fallen, sino de decidir cuánta falla se tolera, medirla con instrumentos, tener una lista de verificación para cada emergencia y, después de cada incidente, investigar qué permitió el error sin buscar a quién castigar.

Tres ideas de SRE recorren este capítulo:

- **La confiabilidad se mide y se negocia** con un número: el objetivo de servicio. Del número sale un margen para fallar, el presupuesto de error, que reemplaza la pelea entre «cambiar» y «no tocar».
- **El trabajo manual tiene tope.** Google pone un límite del 50 % al trabajo de operación de sus SRE; el resto del tiempo va a proyectos de ingeniería que reducen ese trabajo.
- **Los incidentes se gestionan con método** y se aprende de ellos sin culpar a nadie.

¿Y la relación con DevOps? Se suele decir que SRE es una forma concreta de hacer DevOps: DevOps dice qué cultura se busca (flujo, retroalimentación, aprendizaje) y SRE trae prácticas con números para llegar ahí. En Tienda Ejemplo no hay un equipo de SRE separado: Gonzalo, como ingeniero de plataforma, aplica las prácticas junto con Diego, que es dueño del servicio y también entra en las guardias.

## SLI, SLO y SLA

Las tres siglas se parecen y se confunden. Conviene aprenderlas en orden, de la medida a la promesa.

Un **indicador de nivel de servicio** (*service level indicator*, SLI) es una medida de lo bien que funciona el servicio desde el punto de vista de quien lo usa, casi siempre como una proporción de eventos buenos sobre eventos válidos. Para pedidos, Gonzalo eligió dos:

- **Disponibilidad:** de las peticiones a `/api/v1/…`, qué fracción no terminó en un error 5xx. Un 404 cuenta como buena: el servicio respondió bien a una pregunta por un pedido que no existe.
- **Latencia:** de esas mismas peticiones, qué fracción respondió por debajo de 300 ms.

Un **objetivo de nivel de servicio** (*service level objective*, SLO) es el valor que debe alcanzar un SLI en una ventana de tiempo. Los SLO de pedidos, que el curso usa desde el capítulo 1:

| SLI | SLO | Ventana |
|---|---|---|
| Peticiones a `/api/v1/…` sin 5xx | 99,9 % | 30 días móviles |
| Peticiones a `/api/v1/…` por debajo de 300 ms | 99 % | 30 días móviles |

Un **acuerdo de nivel de servicio** (*service level agreement*, SLA) es una promesa a un cliente con consecuencias si no se cumple, casi siempre dinero: créditos o descuentos. Tienda Ejemplo no le firma un SLA a Renata Ortiz, pero sí recibe uno: Pasarela Ejemplo le promete en su contrato una disponibilidad mensual y le devuelve una parte de la comisión si no la cumple. La regla práctica es que el SLO interno sea más exigente que cualquier SLA que dependa de él, para enterarse con tiempo antes de tener que pagar.

*Diagrama: **SLI, SLO y SLA, de la medida a la promesa.** Tres capas, de abajo arriba. Abajo, el SLI: una proporción medida, «peticiones buenas / peticiones válidas», con el cálculo de pedidos sacado de los logs (un 503 es malo; un 404 es bueno). En el medio, el SLO: la línea que el SLI no debe cruzar, 99,9 % en 30 días, que fija el equipo. Arriba, el SLA: un contrato con consecuencias, como el de Pasarela Ejemplo con Tienda Ejemplo, con créditos si no se cumple. A la derecha, una regla: SLA más laxo que SLO, y SLO más laxo que lo que hoy se logra, para tener margen.* ([ver el diagrama](https://aaramirez.github.io/devops/10-sre.html#10-diagrama-1))

**Por qué no el 100 %.** El libro de SRE lo dice sin rodeos: el 100 % es el objetivo equivocado para casi todo. Primero, porque es imposible: el teléfono de Renata, su red móvil y su proveedor de internet fallan más que pedidos, y ella no distingue un 99,99 % de un 100 %. Segundo, porque cada nueve extra cuesta mucho más que el anterior: más réplicas, más zonas, más pruebas, despliegues más lentos. Y tercero, porque un servicio que nunca puede fallar es un servicio que nunca puede cambiar.

**Medir donde se siente.** Un SLI se puede medir en el servidor (los logs de pedidos), en el balanceador de carga o en el cliente (la app de Esteban). Cuanto más cerca del usuario, más fiel y más difícil de medir. Gonzalo empieza por los logs del servicio porque ya los tiene y porque traen la duración exacta de cada petición, sin la estimación del histograma que se vio en el capítulo 9. `cap10_sre/slo.mjs` hace la cuenta:

```
export function medirSli(lineas, slo = SLO) {
  const validas = lineas.filter((l) => l.ruta?.startsWith(slo.prefijo));
  const errores = validas.filter((l) => l.estado >= 500).length;
  const lentas = validas.filter((l) => l.duracionMs >= slo.latencia.umbralMs).length;
  const total = validas.length;
  return { total, errores, lentas, disponibilidad: total ? (total - errores) / total : 1, latencia: total ? (total - lentas) / total : 1 };
}
```

## El presupuesto de error: cuánta falla se permite

Si el objetivo es 99,9 %, el 0,1 % restante no es un fracaso: es un margen que el equipo puede gastar. Ese margen es el **presupuesto de error** (*error budget*). En tiempo, el 0,1 % de 30 días son 43,2 minutos de caída total. En peticiones, si pedidos atiende unas 1.500 por minuto (una cifra simulada para el ejemplo), son 64,8 millones al mes y se pueden permitir 64.800 malas.

> **Imagínalo así.** El presupuesto de error funciona como el saldo de datos del celular. Mientras queda saldo, se usa sin culpa: para ver videos o, aquí, para desplegar seguido y probar cosas nuevas. Si se acaba antes de fin de mes, toca bajar el ritmo hasta que se renueve.

El presupuesto cambia la conversación entre Diego y Gonzalo. Ya no discuten si la 1.6.0 «es riesgosa»: miran cuánto presupuesto queda. Si sobra, se despliega al ritmo de siempre, incluso con algún riesgo. Si se acabó, se frena. Lo que decide es una **política de presupuesto de error** (*error budget policy*), escrita y aceptada antes de que haga falta. La de pedidos sigue la política de ejemplo de «The Site Reliability Workbook» en dos reglas y agrega un escalón propio:

1. **Presupuesto agotado** en los últimos 30 días: se congelan los cambios, salvo las correcciones de fiabilidad y de seguridad, hasta volver dentro del SLO.
2. **Un solo incidente que gaste más del 20 %** del presupuesto: postmortem obligatorio, con al menos una acción de prioridad máxima (P0).
3. **Menos de una cuarta parte del presupuesto** (decisión de Tienda Ejemplo): despliegues solo con canario, en horario laboral y con alguien mirando.

*Diagrama: **El presupuesto de error de pedidos en noviembre.** Una barra horizontal que representa los 30 días: 99,9 % en verde (lo que debe salir bien) y una franja de 0,1 % ampliada debajo, el presupuesto, de 64.800 peticiones malas o 43,2 minutos de caída total. La franja se llena de izquierda a derecha: 20 % de errores de fondo del mes (12.960), 21,8 % del incidente INC-118 (14.100, en naranja) y 58,2 % libre. Encima de la franja, las marcas de la política: 75 % gastado, «precaución»; 100 %, «congelado». Al costado, una nota: el incidente gastó más del 20 % y obliga a escribir el postmortem.* ([ver el diagrama](https://aaramirez.github.io/devops/10-sre.html#10-diagrama-2))

**La tasa de consumo.** Saber cuánto se gastó sirve para decidir despliegues. Para alertar hace falta saber a qué **velocidad** se gasta. La **tasa de consumo** (*burn rate*) compara la fracción de errores actual con la que el SLO permite: con 99,9 %, una tasa de 1 es un 0,1 % de errores, que gasta el presupuesto justo en 30 días. Una tasa de 14,4 lo gasta en 50 horas; una de 1.000 (todas las peticiones fallan), en 43 minutos.

```
export const tasaDeConsumo = (fraccionMala, objetivo = SLO.disponibilidad) => fraccionMala / (1 - objetivo);
```

El capítulo 5 de «The Site Reliability Workbook», «Alerting on SLOs», compara seis formas de alertar sobre un SLO y recomienda la última: **alertas de varias ventanas y varias tasas** (*multiwindow, multi-burn-rate alerts*). Su tabla 5-6 propone, para un SLO de 99,9 %:

| Gasto del presupuesto | Ventana larga | Ventana corta | Tasa | Aviso |
|---|---|---|---|---|
| 2 % | 1 hora | 5 minutos | 14,4 | llamar a la guardia |
| 5 % | 6 horas | 30 minutos | 6 | llamar a la guardia |
| 10 % | 3 días | 6 horas | 1 | ticket |

Las cifras salen de una cuenta: gasto = tasa × ventana / periodo. Gastar el 2 % del presupuesto de 30 días en 1 hora es una tasa de 0,02 × 720 horas = 14,4. La **ventana larga** evita alertar por un pico de un minuto. La **ventana corta**, de 1/12 de la larga, hace que la alerta se apague pronto cuando el problema termina. Las dos tienen que pasar la tasa a la vez. La carpeta trae las reglas de Prometheus en `cap10_sre/prometheus/slo-pedidos.yml`:

```
- alert: PedidosPresupuestoConsumoRapido
  expr: |
    (pedidos:errores_slo:fraccion1h > (14.4 * 0.001) and pedidos:errores_slo:fraccion5m > (14.4 * 0.001))
    or
    (pedidos:errores_slo:fraccion6h > (6 * 0.001) and pedidos:errores_slo:fraccion30m > (6 * 0.001))
  labels:
    severidad: urgente
```

Esto resuelve el problema del final del capítulo 9: la falla del 3 % durante media hora y la del 9 % durante 20 minutos se miden con la misma vara, lo que le hacen al presupuesto, y cada una salta en la ventana que le corresponde.

*Diagrama: **Las alertas por tasa de consumo durante el INC-118.** Una gráfica de 19:30 a 21:00 con la tasa de consumo en escala logarítmica. La curva de la ventana de 5 minutos salta desde las 19:40, llega a 200× y cae a las 20:31. La de 1 hora sube despacio, cruza la línea de 14,4× a las 19:44 (la primera alerta: llama a la guardia) y llega a 157×. La de 6 horas cruza 6× a las 19:50 (la segunda). Debajo, tres franjas que muestran cuándo suena cada alerta: consumo rápido de 19:44 a 20:31, consumo medio de 19:50 a 20:56 y el ticket de consumo lento desde las 19:57. Una nota: la ventana corta apaga la alerta pocos minutos después de que el problema termina.* ([ver el diagrama](https://aaramirez.github.io/devops/10-sre.html#10-diagrama-3))

> **Laboratorio interactivo: Un presupuesto de error que se consume: provoca fallas, mira cuánto queda y decide si se congela el despliegue**
>
> Agrega fallas al mes de pedidos (el fondo de errores, el INC-118, un despliegue malo, una caída total, una pasarela lenta) y mira cómo se llena la barra del presupuesto, cuántos minutos de caída equivalen, qué dice la política y si Diego puede desplegar la 1.6.0. Con el deslizador, elige una tasa de consumo y mira en cuánto tiempo se acabaría lo que queda. El tráfico es simulado (1.500 peticiones por minuto), con las mismas cifras de `cap10_sre/incidente.mjs`.
>
> Se usa en la página: https://aaramirez.github.io/devops/10-sre.html#10-lab-1

### Práctica (en la terminal): El presupuesto y las alertas del INC-118

Vas a correr la simulación minuto a minuto del incidente del Black Friday y las pruebas que comprueban las cifras del libro. Desde la carpeta `pedidos-devops`:

```
node cap10_sre/incidente.mjs
node --test "cap10_sre/*.test.mjs"
```

1. En la tabla de la primera línea, sigue la columna «1 h» desde las 19:40 y fíjate en qué fila pasa de 14,4×.
2. Compara la columna «5 min» de las 20:27 y de las 20:35.

**Qué observar:** el incidente tiene una tasa de consumo de 200× (20 % de errores contra el 0,1 % permitido). La alerta de consumo rápido suena de 19:44 a 20:31, la de consumo medio de 19:50 a 20:56 y el ticket desde las 19:57. Después de las 20:27 la ventana de 1 hora sigue alta (157×) pero la de 5 minutos cae a 0,3× a las 20:35: por eso la alerta se apaga. Las peticiones malas son 14.100 de 70.500, el 21,8 % del presupuesto de 64.800 (9,4 minutos equivalentes de caída total). La política dice «normal», porque queda el 58,2 %, pero exige postmortem. Las pruebas terminan con `tests 9`, `pass 9`: una de ellas comprueba que 14,4 × 1 hora / 30 días es el 2 % y que la ventana corta es 1/12 de la larga, en las tres reglas.

## Trabajo repetitivo (*toil*) y automatización

El libro de SRE llama **trabajo repetitivo** (*toil*) a una clase precisa de trabajo de operación, y la define por seis rasgos: es manual, repetitivo, automatizable, táctico (responde a una interrupción en lugar de seguir un plan), no deja valor duradero (el servicio queda igual que antes) y crece en proporción al servicio: el doble de tráfico o de réplicas, el doble de trabajo.

No todo trabajo de operación es *toil*. Atender un incidente nuevo, diseñar las alertas o escribir un postmortem no son repetitivos ni automatizables del todo. Reiniciar a mano la réplica que se cuelga cada martes, sí. El problema del *toil* no es que sea aburrido: es que crece con el servicio y no deja tiempo para lo que lo reduciría. Por eso Google se pone una meta: que el trabajo de operación, *toil* incluido, no pase del 50 % del tiempo de cada SRE, y que el resto vaya a proyectos de ingeniería.

> **Imagínalo así.** El *toil* es como achicar agua de un bote con una lata. Es urgente y hay que hacerlo, pero si todo el día se va en eso, nadie tapa el agujero. La regla del 50 % garantiza que alguien tenga tiempo para tapar el agujero.

Gonzalo hizo una lista de lo que le comía la semana antes del curso, y lo que hizo con cada cosa:

| Tarea | ¿Toil? | Qué se hizo | Capítulo |
|---|---|---|---|
| Responder «¿qué versión está en producción?» | sí | la ruta `/version` y la métrica `pedidos_info` | 1 y 9 |
| Desplegar los sábados con una lista de pasos | sí | el pipeline y la promoción de la misma imagen | 3 y 6 |
| Reiniciar la réplica que dejaba de responder | sí | la prueba de vida de Kubernetes la reinicia sola | 5 |
| Crear a mano los recursos de cada ambiente | sí | infraestructura como código | 7 |
| Revisar cada mañana si hubo errores | sí | alertas por presupuesto de error | este |
| Atender un incidente nuevo | no | gestión de incidentes y postmortem | este |

Automatizar también tiene costo: el guion que nadie mantiene se vuelve deuda, y una automatización que falla en silencio es peor que el trabajo manual. La regla de Gonzalo: se automatiza lo que se repite seguido, con pruebas, y la automatización se observa como cualquier otro servicio.

## Guardias y manuales de respuesta (*runbooks*)

Alguien tiene que contestar cuando la alerta llama a las tres de la mañana. Esa persona está **de guardia** (*on-call*): durante su turno lleva el teléfono, reconoce las alertas en pocos minutos y actúa o escala. La guardia es una **rotación** (*rotation*): se turna entre varias personas, con una guardia **primaria** que recibe la alerta y una **secundaria** que la toma si la primera no responde. En Tienda Ejemplo rotan Gonzalo, Diego y otros dos desarrolladores, una semana cada uno: quien escribe el código también lo cuida de noche, que es la idea de DevOps de «lo construyes, lo operas».

El libro de SRE da algunos números para que una guardia sea sostenible. Del tiempo de cada SRE que no va a ingeniería, no más del 25 % puede ser de guardia. Y como atender un incidente, con su análisis y su seguimiento, toma en promedio unas 6 horas, el máximo razonable es de 2 incidentes por turno de 12 horas. Para servicios que atienden a usuarios, el libro menciona 5 minutos como tiempo típico de respuesta. Si una guardia recibe más alertas que eso, el problema no es la persona: son las alertas o el servicio.

*Diagrama: **Del síntoma al manual, en una guardia.** Cinco participantes con sus líneas de vida: el servicio de pedidos, Prometheus, Alertmanager, el servicio de guardias y la persona de guardia. ① Prometheus raspa `/metrics` cada pocos segundos. ② La regla de consumo rápido se cumple en las dos ventanas. ③ Prometheus manda la alerta a Alertmanager. ④ Alertmanager agrupa las alertas del mismo problema y las pasa al servicio de guardias. ⑤ El servicio de guardias llama a la primaria y, si nadie reconoce en 5 minutos, a la secundaria. ⑥ La guardia reconoce y abre el enlace del manual que trae la alerta: `manual-pedidos.md#presupuesto`. A la derecha, el manual con sus primeros pasos: preguntar qué cambió, mitigar antes de investigar, escalar si no baja en 15 minutos.* ([ver el diagrama](https://aaramirez.github.io/devops/10-sre.html#10-diagrama-4))

Cada alerta que busca a alguien enlaza un **manual de respuesta** (*runbook*, también *playbook*): un documento corto que dice qué mirar primero y qué hacer, para que la persona de guardia no tenga que inventarlo medio dormida. La carpeta del capítulo trae `manual-pedidos.md`, con una sección por alerta de los capítulos 9 y 10. Empieza con tres reglas que valen para cualquier alerta:

1. Reconocer la alerta, para que nadie más la persiga.
2. Preguntar primero **qué cambió**: el último despliegue, la configuración, el escalado.
3. **Mitigar antes de investigar.** Revertir, quitar réplicas malas o apagar una *feature flag* vale más que entender todo mientras los clientes fallan. La causa se busca después, con calma.

Un buen manual se prueba: alguien que no lo escribió lo sigue en un simulacro. Y se corrige después de cada incidente en que no alcanzó. Los pasos que se repiten idénticos en cada uso son candidatos a automatizarse: el manual de hoy es la automatización de mañana.

## Gestión de incidentes: roles, comunicación y severidad

Un **incidente** (*incident*) es un evento que afecta o puede afectar a los usuarios y que necesita una respuesta coordinada. El libro de SRE propone declararlo si se cumple cualquiera de estas tres condiciones: hace falta un segundo equipo, el problema se nota desde afuera o sigue sin resolverse después de una hora de análisis concentrado. Y recomienda declararlo temprano: es mejor cerrar rápido un incidente que resultó simple que montar la respuesta horas tarde.

La **severidad** (*severity*) dice cuánto importa y cuánta gente hay que llamar. No hay una escala universal; la de Tienda Ejemplo tiene tres niveles:

| Severidad | Qué pasa | Ejemplo |
|---|---|---|
| SEV-1 | Nadie puede comprar, o hay datos expuestos | pedidos caído por completo |
| SEV-2 | Una parte de los clientes no puede comprar, con alternativa | 1 de cada 5 pedidos falla; reintentar funciona |
| SEV-3 | Algo se degrada sin impedir comprar | el panel de atención carga lento |

El capítulo 14 del libro de SRE, «Managing Incidents», basa su método en el **sistema de comando de incidentes** (*Incident Command System*), el que usan los bomberos para coordinar una emergencia grande. Separa cuatro roles, para que nadie haga todo:

- **Coordinación del incidente** (*incident command*): lleva el estado general, asigna los roles y quita obstáculos. No toca el sistema.
- **Operaciones** (*operational work*): los únicos que cambian el sistema durante el incidente.
- **Comunicación**: la cara visible del incidente. Actualiza cada cierto tiempo a los equipos afectados y mantiene el documento del incidente.
- **Planificación**: lo de más largo plazo: tickets, relevos de turno y el registro de los cambios hechos, para poder revertirlos.

*Diagrama: **Los roles de un incidente y el ciclo completo.** Arriba, una línea con las etapas del INC-118: detectar (19:40, la falla empieza; 19:44, la alerta), reconocer y declarar (19:47, SEV-2), comunicar (19:52, primera actualización), diagnosticar (20:03, dos pods sin conexiones), mitigar (20:22, escalado limitado a 7), resolver (20:27, vuelve la normalidad), cerrar (20:57) y aprender (postmortem y acciones). Abajo, los cuatro roles alrededor del documento del incidente: coordinación (Gonzalo, que no toca el sistema), operaciones (Diego, el único que cambia algo), comunicación (actualizaciones cada 15 minutos a atención y a los equipos del panel y de la app) y planificación (tickets y relevos). Una nota: en un equipo chico, una persona puede llevar dos roles, pero nunca coordinación y operaciones a la vez.* ([ver el diagrama](https://aaramirez.github.io/devops/10-sre.html#10-diagrama-5))

En un equipo chico, una persona puede llevar dos roles. Lo que no conviene es que quien coordina también opere: con las manos en el teclado, nadie mira el cuadro completo ni avisa a los demás.

**La comunicación** es la parte que más se descuida. Mientras Diego busca la causa, atención recibe llamadas de clientes y Olga Montoya ve errores en el panel. Una actualización corta, cada 15 o 30 minutos aunque no haya novedades, responde cuatro preguntas: qué está pasando, a quién afecta, qué se está haciendo y cuándo llega la próxima actualización. «Uno de cada cinco pedidos falla desde las 19:40; reintentar funciona; estamos limitando las réplicas; próxima actualización a las 20:10.»

**El incidente INC-118.** El viernes 27 de noviembre de 2026, noche de Black Friday, el escalado automático subió pedidos de 7 a 10 réplicas a las 19:38. Cada réplica abre 20 conexiones a la base de datos, que acepta 150: las réplicas 9 y 10 se quedaron sin conexiones. Su prueba de disponibilidad, `/salud/lista`, no revisaba la base, así que siguieron recibiendo tráfico y respondiendo `503` a todo. Desde las 19:40, el 20 % de las peticiones falló. La alerta de consumo rápido llamó a Gonzalo a las 19:44. A las 19:47 declaró un SEV-2 y tomó la coordinación; Diego quedó en operaciones. A las 20:03, los logs agrupados por pod mostraron que todos los errores venían de dos réplicas. A las 20:22, Diego bajó el máximo del escalado a 7 y eliminó las réplicas 9 y 10. A las 20:27 los errores volvieron al nivel de siempre: 47 minutos de incidente.

> **Laboratorio interactivo: Simulacro de incidente: toma el rol de coordinador y decide los pasos mientras sube el impacto**
>
> Son las 19:44 del Black Friday y la alerta de consumo rápido te llama: el 20 % de los pedidos falla. En cada paso elige qué hacer (reconocer, declarar, comunicar, buscar la causa, mitigar y cerrar). Cada decisión cuesta minutos, y cada minuto suma peticiones malas al contador y gasta presupuesto. Al final, compara tu incidente con el INC-118 real. Las opciones y sus tiempos están simulados con las cifras de `cap10_sre/incidente.mjs`.
>
> Se usa en la página: https://aaramirez.github.io/devops/10-sre.html#10-lab-2

## Postmortems sin culpables

Cuando el incidente termina empieza la parte que más vale: entender qué pasó para que no se repita. El documento se llama **postmortem** (en algunos equipos, *retrospectiva de incidente*), y el capítulo 15 del libro de SRE lo pide **sin culpables** (*blameless*): busca qué en el sistema y en el proceso permitió el error, no quién lo cometió.

La razón es práctica. Si cada incidente termina con alguien castigado, la gente aprende a esconder errores, a no contar lo que vio y a no tocar nada. Si se escribe que «Diego no recalculó las conexiones», la acción es «que Diego tenga más cuidado», y el mismo error lo comete otra persona el año que viene. Si se escribe que «nada obligaba a recalcular las conexiones al cambiar el máximo del escalado», la acción es una prueba automática que lo exige.

> **Imagínalo así.** En aviación, las investigaciones de accidentes buscan la cadena de causas (el diseño de un tablero, un procedimiento confuso, el cansancio) y no un piloto a quien culpar. Por eso los pilotos reportan sus propios errores: saben que el reporte sirve para cambiar el sistema, no para castigarlos.

La carpeta trae la plantilla, `plantilla-postmortem.md`, y el postmortem del INC-118 ya escrito, `postmortem-INC-118.md`. Sus partes:

1. **Resumen** de tres líneas, para quien no lee más.
2. **Impacto**, con las cifras del SLO: 14.100 peticiones malas, 9,4 minutos equivalentes de caída, 21,8 % del presupuesto.
3. **Línea de tiempo**, minuto a minuto, desde el primer síntoma hasta el cierre.
4. **Causas y factores que contribuyeron.** Casi nunca hay una sola: el tamaño del grupo de conexiones fijado para 3 réplicas, una prueba de disponibilidad que no revisaba la base y unas pruebas de carga que nunca llegaron a 10 réplicas. Quitar cualquiera de las tres habría evitado el incidente.
5. **Detección, respuesta y recuperación**: cuánto se tardó en cada etapa y por qué.
6. **Lo que salió bien, lo que salió mal y dónde hubo suerte.** «Dónde tuvimos suerte» es la sección más honesta: el máximo del escalado era 10 y no 20.
7. **Acciones**, cada una con tipo (prevenir, detectar, mitigar), prioridad, un responsable por rol y un ticket. Como el incidente gastó más del 20 % del presupuesto, la política exige al menos una P0: «`/salud/lista` revisa que haya una conexión libre a la base».

Un postmortem que nadie lee no sirve. Se revisa en grupo, se publica para toda la ingeniería y sus acciones se siguen hasta cerrarlas. Muchos equipos los guardan en un repositorio y los releen antes de temporadas como el Black Friday.

## Ingeniería del caos

Los postmortems aprenden de fallas que ya ocurrieron. La **ingeniería del caos** (*chaos engineering*) busca las próximas antes de que lleguen: provoca fallas a propósito, de forma controlada, para ver si el sistema aguanta como se cree. La definición de «Principles of Chaos Engineering» es «la disciplina de experimentar sobre un sistema para ganar confianza en su capacidad de soportar condiciones turbulentas en producción». La popularizó Netflix con Chaos Monkey, un programa que apaga servidores al azar en horario laboral para obligar a que todo resista la pérdida de uno.

Un experimento de caos no es romper cosas por diversión. Tiene cuatro pasos, según esos principios:

1. **Definir el estado estable** con una medida que se vea desde afuera: el rendimiento, la tasa de errores, la latencia. Para pedidos, el SLO.
2. **Formular la hipótesis** de que ese estado se mantendrá en un grupo de control y en un grupo experimental.
3. **Introducir fallas** que imitan las reales: un proceso que muere, una conexión cortada, una dependencia lenta, un pico de tráfico.
4. **Intentar refutar la hipótesis** buscando diferencias entre los dos grupos.

Y una regla que se cumple siempre: **acotar el radio de explosión** (*blast radius*). Se empieza en un ambiente de pruebas o con una parte mínima del tráfico, con una condición de aborto automática y con la guardia avisada. Los principios piden llegar a producción con el tiempo, porque solo el tráfico real dice cómo se comporta el sistema, pero nadie empieza ahí. Muchos equipos organizan **días de juego** (*game days*): una mañana agendada para inyectar fallas y practicar la respuesta, incluidos los manuales. El INC-118, por ejemplo, se habría encontrado con un experimento simple: forzar el escalado a 10 réplicas en preproducción.

`cap10_sre/caos.mjs` corre un experimento pequeño contra el servicio de pedidos. Levanta un servicio aparte en un puerto libre (así no toca el que tengas corriendo), le manda 600 peticiones sin fallas (el control) y otras 600 con `FALLAR` (el experimento), mide el SLO desde los logs de cada corrida y se aborta solo si una tanda de 100 pasa del 10 % de errores.

*Diagrama: **Un experimento de caos, paso a paso.** Cinco pasos de izquierda a derecha, con las cifras de `caos.mjs`. ① Definir el estado estable: disponibilidad de 99,9 % o más. ② Hipótesis: con fallas inyectadas, el servicio se degrada y la alerta de consumo rápido lo ve. ③ Grupo de control (FALLAR=0, 600 peticiones, 0 errores) y grupo experimental (FALLAR=2), lado a lado. ④ Inyectar la falla con un radio de explosión acotado: un servicio aparte, 600 peticiones, aborto automático si los errores pasan del 10 % en una tanda de 100. ⑤ Comparar e intentar refutar la hipótesis: 10 errores, 98,33 %, tasa de 16,7× por encima de 14,4×: la alerta lo vería. Abajo, el ciclo que vuelve al principio: cada experimento que encuentra algo termina en una acción, como un postmortem sin incidente.* ([ver el diagrama](https://aaramirez.github.io/devops/10-sre.html#10-diagrama-6))

### Práctica (en la terminal): Un experimento de caos con FALLAR

Vas a correr el control y el experimento, a medir los logs del experimento con el calculador del SLO y a ver cómo se aborta un experimento que se sale de su radio de explosión. Desde la carpeta `pedidos-devops`:

```
node cap10_sre/caos.mjs
node cap10_sre/slo-desde-logs.mjs cap10_sre/dist/logs-caos.jsonl
node cap10_sre/caos.mjs 15
```

1. En la primera línea, compara la disponibilidad del control con la del experimento.
2. En la segunda, mira cuánto del presupuesto de esas 600 peticiones se gastó.
3. Corre la primera línea dos o tres veces más y anota cuántos errores salen cada vez.

**Qué observar:** el control termina con 600 peticiones, 0 errores, disponibilidad de 100,00 % y «hipótesis de estado estable: se cumple». El experimento con `FALLAR=2` dio, en la máquina donde se escribió el curso, 10 errores, 98,33 % y una tasa de consumo de 16,7×, por encima de 14,4×: la alerta de consumo rápido lo vería. El calculador lee el mismo archivo y dice «NO cumple», con 0,6 peticiones malas permitidas y 10 gastadas. Con `FALLAR=15`, el experimento se aborta en la primera tanda de 100 («ABORTADO: pasó del 10 % de errores»). Al repetir con `FALLAR=2` los errores cambian (entre 5 y 20 es normal con 600 peticiones), y alguna vez la tasa puede quedar por debajo de 14,4×: con pocas peticiones, el azar pesa, y por eso las alertas reales miran ventanas de una hora o más.

Las herramientas de caos del mercado (Chaos Mesh y LitmusChaos para Kubernetes, AWS Fault Injection Service, Gremlin, como ejemplos) hacen lo mismo a escala: matan pods, agregan latencia a la red, llenan discos, cortan una zona entera. Lo que no cambia es el método: hipótesis, radio acotado, medida contra el SLO y una acción al final.

> **En la práctica.** **La reunión del lunes en Tienda Ejemplo.** Cada lunes, Gonzalo y Diego miran tres cosas durante quince minutos: el presupuesto de error de pedidos en los últimos 30 días, las alertas que llamaron a la guardia la semana anterior (y si cada una merecía hacerlo) y las acciones abiertas de los postmortems. Después del INC-118, el presupuesto quedó en 58,2 % y la política dijo «normal»: la 1.5 salió el jueves 3 de diciembre, al terminar el congelamiento de Black Friday, con su canario. Las dos acciones P0 se cerraron esa semana. En enero, un día de juego en preproducción forzó el escalado a 10 réplicas: la prueba de disponibilidad nueva sacó del Service a las réplicas sin conexiones, como se esperaba, y el manual de respuesta ganó un paso que nadie había escrito.

## Lo que te llevas

**Un presupuesto de error que equilibra la velocidad de cambio con la estabilidad.** SRE nació en Google en 2003 cuando le pidieron a ingenieros de software que diseñaran la operación, y propone medir la confiabilidad con números: un SLI es una proporción de eventos buenos, un SLO es el objetivo que ese SLI debe cumplir en una ventana (99,9 % de peticiones sin 5xx y 99 % bajo 300 ms en 30 días para pedidos) y un SLA es una promesa con consecuencias, más laxa que el SLO. El 100 % es el objetivo equivocado: el 0,1 % que sobra es el presupuesto de error, 43,2 minutos o 64.800 peticiones malas al mes, y una política escrita dice cuándo se despliega normal, con precaución o nada. La tasa de consumo dice qué tan rápido se gasta, y las alertas de varias ventanas del Workbook (14,4× en 1 hora y 5 minutos, 6× en 6 horas y 30 minutos, 1× en 3 días y 6 horas) llaman a la guardia solo cuando el presupuesto está en peligro. El trabajo repetitivo se mide y se automatiza, con un tope del 50 %; las guardias son sostenibles y cada alerta trae su manual; los incidentes se declaran temprano, con severidad y roles separados, y se comunican seguido; el postmortem sin culpables busca qué permitió el error, como en el INC-118, y la ingeniería del caos busca la próxima falla con hipótesis y un radio de explosión acotado. El capítulo siguiente pone todo esto en el camino de cada cambio: cómo se pide, se aprueba, se registra y se revierte un cambio en producción.

## Pruébate

### Pruébate

- **¿Por qué un 404 cuenta como una petición buena en el SLI de disponibilidad de pedidos?**
  Respuesta: Porque el servicio funcionó bien: respondió correctamente que el pedido no existe. El SLI mide fallas del servicio (5xx), no errores del cliente.
- **¿De dónde salen los 43,2 minutos del presupuesto de pedidos?**
  Respuesta: Del 0,1 % que deja el SLO de 99,9 %, aplicado a 30 días: 0,001 × 30 × 24 × 60 = 43,2 minutos de caída total.
- **¿Qué significa una tasa de consumo de 14,4 y de dónde sale ese número?**
  Respuesta: Que el presupuesto se gasta 14,4 veces más rápido que lo que permite el SLO: a ese ritmo se acaba en 50 horas. Sale de pedir una alerta cuando se gasta el 2 % del presupuesto de 30 días en 1 hora: 0,02 × 720 = 14,4.
- **¿Para qué sirve la ventana corta en una alerta de varias ventanas?**
  Respuesta: Para que la alerta se apague pronto cuando el problema termina; sin ella, la ventana larga seguiría alta durante casi una hora después de arreglarlo, como pasa a las 20:35 del INC-118.
- **En el INC-118, ¿por qué el postmortem era obligatorio aunque la política dijera «normal»?**
  Respuesta: Porque la regla del postmortem mira cada incidente: gastó el 21,8 % del presupuesto, más del 20 %. La política de despliegues mira lo que queda (58,2 %).
- **¿Por qué no conviene que quien coordina un incidente también opere el sistema?**
  Respuesta: Porque con las manos en el teclado nadie mira el cuadro completo, asigna tareas ni comunica; el método separa los roles para que cada cosa tenga dueño.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el sistema de comando de incidentes (ICS) y por qué lo crearon los bomberos de California?
   Pista: busca «Incident Command System history FIRESCOPE».
2. ¿Cómo se mide un SLO de latencia con histogramas en Prometheus y qué cambia si el umbral no es borde de cubo?
   Pista: busca «Prometheus apdex histogram_quantile SLO latency buckets».
3. ¿Qué son las herramientas como Sloth o Pyrra, que generan reglas de SLO para Prometheus?
   Pista: busca «Sloth SLO generator Prometheus».
4. ¿Qué es el «tiempo medio de recuperación» (MTTR) y por qué el informe DORA lo cambió por otra medida?
   Pista: busca «DORA failed deployment recovery time MTTR».
5. ¿Qué son los créditos de servicio de un SLA de nube y cómo se calculan?
   Pista: busca el SLA público de un servicio de cómputo de AWS, Google Cloud o Azure.

## Para saber más

### Para saber más

- [Site Reliability Engineering: Introduction](https://sre.google/sre-book/introduction/) · el origen de SRE en Google y sus principios, en inglés
- [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) · las seis formas de alertar sobre un SLO y la tabla de tasas de consumo, del Workbook, en inglés
- [Example Error Budget Policy](https://sre.google/workbook/error-budget-policy/) · la política de ejemplo con el congelamiento y el postmortem obligatorio, en inglés
- [Managing Incidents](https://sre.google/sre-book/managing-incidents/) · los roles y cuándo declarar un incidente, en inglés
- [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/) · el postmortem sin culpables, en inglés
- [Principles of Chaos Engineering](https://principlesofchaos.org/) · la definición y los principios de la ingeniería del caos, en inglés
