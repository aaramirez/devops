---
titulo: "Qué es DevOps y por qué"
curso: "DevOps"
posicion: "Capítulo 01 de 12"
url: https://aaramirez.github.io/devops/01-que-es-devops.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Qué es DevOps y por qué

*Diego Paz termina en una tarde el filtro por canal que le pidió Olga Montoya, y el cambio tarda once días y medio en llegar a producción. Casi todo ese tiempo nadie trabaja en él: espera en colas, entre un equipo y otro. Este capítulo cuenta por qué desarrollo y operación terminaron de lados opuestos de un muro, de dónde salió el movimiento DevOps en 2009, las tres vías que lo ordenan, cómo se dibuja el flujo de valor de un cambio, las métricas de DORA que separan a los equipos que entregan bien y el servicio de pedidos que Gonzalo Zambrano va a llevar del commit a producción durante todo el curso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/01-que-es-devops.html.

## El muro: desarrollo quiere cambiar, operación quiere estabilidad

Tienda Ejemplo vende por su web y su app en diez ciudades de Latinoamérica. Detrás de las dos está la API de pedidos que Diego Paz construyó en [«Backend y APIs»](https://aaramirez.github.io/backend/temario.html): la usan el panel de atención de Olga Montoya y la app de Esteban Arango. Hoy corre la versión 1.4.0. Olga le pidió a Diego algo pequeño: que la lista de pedidos se pueda filtrar por canal, `?canal=web` o `?canal=app`, para que el equipo de atención vea por separado los pedidos de la app nueva. Diego lo programa y lo prueba en una tarde. Ese cambio será la versión 1.5.0, y el curso entero la sigue.

La pregunta de este capítulo es por qué algo que se escribe en una tarde tarda once días y medio en llegar a los clientes.

> **Imagínalo así.** Piensa en un restaurante donde la cocina y el salón no se hablan. La cocina inventa un plato nuevo cada semana, porque para eso le pagan. Los meseros lo sirven, y cuando el cliente se queja de que llegó frío o de que no era lo que decía la carta, la queja llega al salón, no a la cocina. Al poco tiempo el salón pide que no cambien la carta nunca, y la cocina se queja de que el salón frena todo. Los dos tienen razón desde su lado, y el cliente come peor.

Durante décadas, el software se hizo así. Un equipo de **desarrollo** (*development*, «dev») escribía el código; otro, el de **operación** (*operations*, «ops»), lo instalaba en los servidores, lo mantenía encendido y atendía las caídas de madrugada. Cada uno con su jefe y sus metas, y las metas chocaban:

- A desarrollo se le mide por **cambiar**: funciones nuevas, cuanto antes.
- A operación se le mide por la **estabilidad**: que nada se caiga. Y cada cambio es la causa más probable de una caída.

El resultado tiene nombre en inglés: *throw it over the wall*, «tirarlo por encima del muro». Desarrollo entrega un paquete con instrucciones y se olvida. Operación recibe algo que no conoce, en una fecha que no eligió, y se defiende como puede: menos cambios, más grandes y espaciados, con ventanas el sábado por la noche y un comité que aprueba cada uno. Cuando algo falla, empieza la búsqueda del culpable.

*Diagrama: **El muro entre desarrollo y operación.** A la izquierda, desarrollo: Diego con su lista de cambios, medido por la velocidad («funciones nuevas, cuanto antes»). A la derecha, operación: los servidores de producción, medidos por la estabilidad («que nada se caiga»). En el medio, un muro gris. Una flecha lleva el paquete de la 1.5.0 por encima del muro, con sus instrucciones; otra vuelve por debajo con las quejas («en producción falla»), que llegan tarde y sin contexto. Abajo, en naranja, lo que produce el muro: lotes grandes, ventanas de cambio el sábado, aprobaciones lentas y la búsqueda de culpables. Abajo a la derecha, en verde, lo que propone DevOps: una sola meta compartida, que el cambio llegue al cliente y funcione.* ([ver el diagrama](https://aaramirez.github.io/devops/01-que-es-devops.html#01-diagrama-1))

Lo paradójico es que el muro causa lo que teme. Un cambio grande y raro tiene muchas piezas que pueden fallar y es difícil de deshacer; uno pequeño y frecuente se entiende, se prueba y se revierte en minutos.

**DevOps** es el nombre de la respuesta. No es un cargo, ni una herramienta, ni un equipo nuevo que se pone entre los otros dos (aunque muchas empresas lo usen así). Es una forma de trabajar en la que quienes construyen el software y quienes lo operan comparten la meta, la responsabilidad y las herramientas, y en la que el camino del cambio hasta producción se automatiza hasta que entregar deja de dar miedo. En Tienda Ejemplo, esa forma de trabajar la empuja **Gonzalo Zambrano**, el ingeniero de plataforma: lleva el servicio de Diego del commit a producción y lo opera con él.

## De dónde viene: Agile, Lean y el movimiento DevOps (2009)

DevOps junta dos ideas más viejas, una del software y otra de las fábricas.

La del software es el **Manifiesto Ágil** (*Agile Manifesto*). En febrero de 2001, diecisiete desarrolladores reunidos en Snowbird, Utah, firmaron cuatro valores y doce principios contra los proyectos largos que entregaban todo al final. El primero de esos principios habla de entregar software valioso «temprano y continuamente». Scrum, Kanban y las métricas de flujo de un equipo están en [«Ingeniería de software», cap. 3 «Metodologías»](https://aaramirez.github.io/desarrollo-de-aplicaciones/03-metodologias.html). Lo que importa aquí es una grieta que dejó: los equipos ágiles terminaban software funcionando cada dos semanas, y ese software se quedaba esperando el siguiente pase a producción, que seguía siendo trimestral. Agile acercó a desarrollo con el cliente; el muro con operación seguía ahí.

La de las fábricas es **Lean** (manufactura esbelta). Viene del **Sistema de Producción Toyota** (*Toyota Production System*), que Taiichi Ohno y otros desarrollaron en Japón después de la Segunda Guerra Mundial. Su obsesión es el **desperdicio** (*waste*): todo lo que consume tiempo y no agrega valor para el cliente. Las piezas apiladas esperando la siguiente máquina, los traslados, los defectos que se descubren tarde. Dos herramientas de Lean reaparecen en este capítulo: el **mapa del flujo de valor** (*value stream map*), que dibuja cada paso desde el pedido hasta la entrega con su tiempo de trabajo y su tiempo de espera, y la idea de que conviene producir en **lotes pequeños** (*small batches*), porque un lote grande esconde los problemas hasta el final.

*Diagrama: **De Lean y Agile a DevOps: una línea de tiempo.** Una línea horizontal con hitos. A la izquierda, en gris, la posguerra: el Sistema de Producción Toyota (Lean). 2001: el Manifiesto Ágil en Snowbird. 2008: la charla sobre «infraestructura ágil» en la conferencia Agile de Toronto. Junio de 2009: «10+ Deploys per Day» de Flickr en la conferencia Velocity. Octubre de 2009: los primeros DevOpsDays en Gante, Bélgica, que le dan el nombre. 2010: el libro «Continuous Delivery». 2013: la novela «The Phoenix Project», con las tres vías. 2014: el primer estudio de DORA. 2018: el libro «Accelerate» y DORA pasa a Google Cloud. 2024: cinco métricas de entrega. Arriba de la línea, en azul, las ideas del software; abajo, en verde, las de la operación.* ([ver el diagrama](https://aaramirez.github.io/devops/01-que-es-devops.html#01-diagrama-2))

El movimiento DevOps empezó en conferencias, entre gente de operación que estaba harta del muro. En 2008, en la conferencia Agile de Toronto, Andrew Shafer y Patrick Debois, un consultor belga, conversaron sobre **infraestructura ágil** (*agile infrastructure*): aplicar las ideas ágiles a los servidores. En junio de 2009, en la conferencia Velocity de San José (California), John Allspaw y Paul Hammond, de operación y de desarrollo de Flickr, dieron la charla «10+ Deploys per Day: Dev and Ops Cooperation at Flickr». Contaban que desplegaban más de diez veces por día porque desarrollo y operación trabajaban juntos: infraestructura automatizada, control de versiones compartido, despliegues de un solo paso, métricas a la vista de todos y confianza en lugar de culpas.

Debois vio la charla por internet y, en octubre de 2009, organizó en Gante (Bélgica) una conferencia para desarrolladores y gente de operación. La llamó **DevOpsDays**. El nombre corto, *devops*, se quedó como etiqueta en Twitter y después como nombre del movimiento. En 2010 Jez Humble y David Farley publicaron «Continuous Delivery», el libro que describió el pipeline de despliegue que este curso construye. En 2013, Gene Kim, Kevin Behr y George Spafford publicaron «The Phoenix Project», una novela que aplica las ideas de Lean a la informática. Y desde 2014, el grupo que después se llamaría **DORA** mide con encuestas qué hacen distinto los equipos que entregan bien.

## Las tres vías: flujo, retroalimentación y aprendizaje continuo

«The Phoenix Project» y, después, «The DevOps Handbook» (2016, de Gene Kim, Jez Humble, Patrick Debois y John Willis) ordenan DevOps en **tres vías** (*The Three Ways*). Son tres principios, y casi todo lo que hace el curso se cuelga de alguno.

> **Imagínalo así.** Piensa en una carrera de relevos. La primera vía es que el testigo pase rápido y sin caerse de un corredor al siguiente, hasta la meta. La segunda es que, si el testigo se cae, el que viene detrás lo grite al instante y no al final de la carrera. La tercera es que, después de cada carrera, el equipo mire el video y practique las entregas que fallaron, en lugar de buscar a quién echarle la culpa.

**La primera vía: el flujo** (*flow*). El trabajo tiene que moverse de izquierda a derecha, de desarrollo a operación y al cliente, lo más rápido y parejo posible. Para eso se mira el **sistema completo**, no cada etapa por separado; se hacen visibles las colas; se trabaja en lotes pequeños; se limita el **trabajo en curso** (*work in progress*, WIP), lo empezado y sin terminar; se reducen los traspasos entre equipos y se automatiza lo repetible. Nunca se pasa un defecto conocido a la etapa siguiente. En el curso, es la vía de Git con ramas cortas (capítulo 2), la integración continua (capítulo 3), las imágenes que se construyen una vez (capítulo 4) y los despliegues automáticos (capítulo 6).

**La segunda vía: la retroalimentación** (*feedback*). La información tiene que volver de derecha a izquierda, rápido. Si un cambio rompe algo, quien lo hizo tiene que saberlo en minutos, mientras todavía recuerda qué tocó, y no tres semanas después en un correo de operación. Por eso las pruebas corren en cada cambio, el servicio expone sus métricas, los problemas se ven en un panel y quien escribe el código también recibe las alertas. En el curso, es la vía de la observabilidad (capítulo 9) y de los objetivos de servicio (capítulo 10). En Toyota se llamaba la cuerda **andon**: cualquier operario podía tirar de ella y detener la línea si veía un defecto.

**La tercera vía: el aprendizaje continuo y la experimentación** (*continual learning and experimentation*). Un equipo que tiene miedo de equivocarse esconde los errores, y así los repite. La tercera vía pide poder experimentar, estudiar los fallos sin buscar culpables (los **postmortems sin culpables** del capítulo 10), reservar tiempo para mejorar el trabajo diario y practicar fallar a propósito, como en la ingeniería del caos.

*Diagrama: **Las tres vías.** Tres franjas, de arriba abajo, con la misma fila de etapas: desarrollo, pipeline, producción y cliente. Primera vía, el flujo: una flecha azul gruesa de izquierda a derecha, con la nota «lotes pequeños, sin traspasos, sin defectos que pasen». Segunda vía, la retroalimentación: la flecha azul y, debajo, flechas verdes que vuelven de derecha a izquierda desde producción y desde el pipeline («una prueba roja en minutos», «una alerta a quien hizo el cambio»). Tercera vía, el aprendizaje: las mismas flechas cerradas en un bucle naranja con un ciclo «experimentar, fallar en pequeño, estudiar sin culpas, mejorar». A la derecha de cada franja, los capítulos del curso que la trabajan.* ([ver el diagrama](https://aaramirez.github.io/devops/01-que-es-devops.html#01-diagrama-3))

Las tres vías no son una lista de herramientas: un equipo puede tener el mejor servidor de integración continua y seguir esperando cuatro días a un comité. Lo que decide es dónde se pierde el tiempo, y eso se ve en el flujo de valor.

## El flujo de valor de un cambio, de la idea a producción

El **flujo de valor** (*value stream*) de un cambio son todos los pasos por los que pasa, desde que alguien lo pide hasta que funciona en manos del cliente. Dibujarlo es el ejercicio más útil para empezar con DevOps, porque casi siempre muestra lo mismo: el trabajo de verdad es una fracción pequeña del tiempo, y el resto es espera.

Gonzalo lo dibujó con Diego para la 1.5.0, tal como se hacían los cambios hasta hace unos meses. Las horas son de reloj, no de trabajo: cuentan las noches y los fines de semana, porque el cliente también los cuenta. Las cifras son de ejemplo, inventadas para el curso, pero el patrón es el que aparece al dibujar el flujo de casi cualquier equipo.

| Etapa | Quién | Espera antes | Trabajo |
|---|---|---|---|
| Priorizar el pedido de Olga | Diego | 40 h | 1 h |
| Programar y probar en su máquina | Diego | 0 | 6 h |
| Revisión del pull request | otro desarrollador (traspaso) | 16 h | 1 h |
| Pruebas manuales de calidad | calidad (traspaso) | 2 días | 4 h |
| Comité de cambios semanal | comité (traspaso) | 4 días | 1 h |
| Despliegue manual el sábado | operación (traspaso) | 2,5 días | 3 h |

La suma da 276 horas, once días y medio, de las que solo 16 son trabajo. La **eficiencia del flujo** (*flow efficiency*), el trabajo dividido por el tiempo total, es de 5,8 %: durante el 94 % del tiempo, nadie está haciendo nada con el cambio. Y cuatro de las seis etapas son **traspasos** (*handoffs*): el trabajo cambia de manos, entra en la cola de otro equipo y espera su turno.

*Diagrama: **El flujo de valor de la 1.5.0, como era.** Seis cajas en fila, de izquierda a derecha, una por etapa, con quién la hace. Debajo de la fila, una línea de tiempo en escalera: los escalones altos, en gris, son esperas (40 h, 16 h, 2 días, 4 días y 2,5 días); los bajos, en azul, son trabajo (1 h, 6 h, 1 h, 4 h, 1 h y 3 h). Las flechas entre cajas que cruzan de un equipo a otro llevan una marca naranja de traspaso. Una llave abajo marca dónde empieza el tiempo que mide DORA: el commit, al terminar de programar. A la derecha, el resumen: 276 h de entrega, 16 h de trabajo, eficiencia del 5,8 % y 4 traspasos.* ([ver el diagrama](https://aaramirez.github.io/devops/01-que-es-devops.html#01-diagrama-4))

El mapa cambia la pregunta. Aunque Diego programara el doble de rápido, ganaría tres horas sobre 276: las horas están en las colas. Ahí está el patrón de este capítulo: **optimizar el flujo completo del cambio, no cada etapa por separado**.

Cada espera tiene su remedio en el curso. Los cambios pequeños se revisan el mismo día (capítulo 2). Las pruebas manuales de dos días se vuelven un pipeline que corre en minutos en cada commit (capítulo 3). El comité semanal se reemplaza, para los cambios de bajo riesgo, por un **cambio estándar** con aprobación automática cuando el pipeline pasa (capítulo 11). El despliegue manual del sábado se vuelve un despliegue automático, gradual y reversible (capítulo 6). El laboratorio te deja aplicarlas una por una.

> **Laboratorio interactivo: El flujo de valor de un cambio: quita esperas y traspasos y mira cómo baja el tiempo de entrega**
>
> Activa las mejoras una por una (el tablero con límite de trabajo en curso, la revisión el mismo día, el pipeline de integración continua, la aprobación automática y el despliegue automático) y mira cómo cambia la línea de tiempo de la 1.5.0, el tiempo de entrega, el tiempo desde el commit, la eficiencia del flujo y los traspasos. Las horas son de ejemplo, las mismas de `cap01_que_es_devops/flujo-de-valor.mjs`.
>
> Cada barra gris es una espera; cada barra azul, trabajo; en verde, el trabajo de una etapa mejorada. La escala es fija: el flujo original ocupa todo el ancho.
>
> Se usa en la página: https://aaramirez.github.io/devops/01-que-es-devops.html#01-lab-1

Prueba a activar solo el pipeline. El tiempo de entrega baja de 11,5 a 9,3 días, pero la eficiencia **baja** de 5,8 % a 5,5 %: las pruebas pasan de cuatro horas a quince minutos, se ahorra trabajo, y las esperas del comité y del sábado siguen ahí. Automatizar una etapa sin tocar las colas acelera poco. Con las cinco mejoras, el cambio llega en 20 horas, la eficiencia sube al 42,5 % y no queda ningún traspaso. Desde el commit hasta producción, 5 horas. Y fíjate en una etapa que no tiene mejora: programar. Las 6 horas de Diego son el valor; lo que se quita es lo que hay alrededor.

### Práctica (en la terminal): El flujo de valor de la 1.5.0 en la terminal

Vas a descargar el proyecto del curso y a correr el mismo cálculo del laboratorio. Necesitas Node 22.18 o más nuevo (`node --version` te lo dice); el proyecto no tiene dependencias, así que no hace falta `npm install`.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
tar -xf pedidos-devops.zip
cd pedidos-devops
node cap01_que_es_devops/flujo-de-valor.mjs
node cap01_que_es_devops/flujo-de-valor.mjs --mejorar pruebas
node cap01_que_es_devops/flujo-de-valor.mjs --todo

# macOS y Linux
curl -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
unzip pedidos-devops.zip
cd pedidos-devops
node cap01_que_es_devops/flujo-de-valor.mjs
node cap01_que_es_devops/flujo-de-valor.mjs --mejorar pruebas
node cap01_que_es_devops/flujo-de-valor.mjs --todo
```

1. En la primera salida, suma a ojo las esperas y compáralas con el trabajo.
2. Prueba otras combinaciones con `--mejorar`, separadas por comas, por ejemplo `--mejorar revision,aprobacion`. Los nombres son `priorizar`, `revision`, `pruebas`, `aprobacion` y `despliegue`.
3. Abre `cap01_que_es_devops/flujo-de-valor.mjs` y cambia la espera del comité de 96 a 24 horas. Vuelve a correrlo.

**Qué observar:** la primera salida termina en `Tiempo de entrega: 11,5 días (276 h), de las que 16 h son trabajo.` y `Eficiencia del flujo: 5,8 %. Traspasos: 4.` Con `--mejorar pruebas`, la entrega baja a 9,3 días, pero la eficiencia baja a 5,5 %. Con `--todo`, la entrega queda en 20 h, la eficiencia en 42,5 %, sin traspasos, y `Desde el commit hasta producción: 5 h.` Con el comité en 24 horas, la entrega baja a 8,5 días (204 h) sin cambiar una línea del servicio. Ninguna combinación toca las 6 horas de programar: lo que se gana sale de las colas.

## Las métricas DORA: frecuencia de despliegue, tiempo de entrega, tasa de fallos y tiempo de recuperación

El mapa es la foto de un cambio. Para saber si un equipo mejora hace falta medir todos los cambios, igual en todas partes. Eso hace **DORA** (*DevOps Research and Assessment*, investigación y evaluación de DevOps), un programa que desde 2014 encuesta cada año a profesionales de la tecnología de todo el mundo. Lo fundaron Nicole Forsgren, Jez Humble y Gene Kim; en 2018 publicaron el libro «Accelerate» con sus resultados, y ese mismo año DORA pasó a ser parte de Google Cloud, que sigue publicando el informe **«Accelerate State of DevOps»**. El de 2024, el décimo, reunió las respuestas de más de 39.000 profesionales a lo largo de su historia.

Las métricas se conocen como **las cuatro claves** (*the four keys*). Dos miden la **velocidad** (*throughput*) con que salen los cambios y dos, su **estabilidad** (*stability*):

- **Frecuencia de despliegue** (*deployment frequency*): cuántas veces se despliega a producción en un periodo.
- **Tiempo de entrega de los cambios** (*change lead time*): cuánto pasa desde que un cambio entra al control de versiones (el commit) hasta que está desplegado en producción. Empieza en el commit, no en la idea.
- **Tasa de fallos de los cambios** (*change fail rate*): qué parte de los despliegues causa un problema en producción que pide intervención inmediata, por lo general una reversión o una corrección urgente.
- **Tiempo de recuperación de un despliegue fallido** (*failed deployment recovery time*): cuánto se tarda en volver a la normalidad después de un despliegue que falló. Hasta 2023 se llamaba tiempo de restauración del servicio (y antes, MTTR); ese año DORA la redefinió para medir solo las fallas que causan los despliegues.

En 2024 DORA agregó una quinta, la **tasa de retrabajo** (*rework rate*): qué parte de los despliegues no estaba planeada y se hizo para corregir un error que vieron los usuarios.

*Diagrama: **Dónde se mide cada métrica DORA.** Una línea con el camino de un cambio: commit, pipeline, despliegue en producción y, a veces, una falla y su recuperación. Sobre la línea, en azul, las métricas de velocidad: el tiempo de entrega abarca del commit al despliegue; la frecuencia cuenta las marcas de despliegue en un mes; la recuperación va de la falla a la vuelta a la normalidad. Debajo, en naranja, las de estabilidad: la tasa de fallos cuenta los despliegues con una cruz entre todos los despliegues, y la tasa de retrabajo, los despliegues no planeados para corregir un error. A la derecha, la idea que DORA repite: los mejores equipos son buenos en las cinco a la vez; velocidad y estabilidad no se cambian una por otra.* ([ver el diagrama](https://aaramirez.github.io/devops/01-que-es-devops.html#01-diagrama-5))

El hallazgo más citado de DORA va contra la intuición del muro: **la velocidad y la estabilidad no se cambian una por otra**. En general, a los mejores equipos les va bien en las cuatro métricas a la vez, y a los peores, mal en todas.

Cada año, DORA agrupa las respuestas con un análisis estadístico y obtiene **niveles de desempeño** (*performance levels*). No los fija de antemano: salen de los datos de ese año, así que cambian de un informe a otro. Los de 2024 fueron estos:

| Nivel | Tiempo de entrega | Frecuencia de despliegue | Tasa de fallos | Recuperación | Equipos |
|---|---|---|---|---|---|
| Élite | menos de un día | a pedido (varias veces por día) | 5 % | menos de una hora | 19 % |
| Alto | entre un día y una semana | entre una vez por día y una por semana | 20 % | menos de un día | 22 % |
| Medio | entre una semana y un mes | entre una vez por semana y una por mes | 10 % | menos de un día | 35 % |
| Bajo | entre uno y seis meses | entre una vez por mes y una cada seis meses | 40 % | entre una semana y un mes | 25 % |

Mira la columna de la tasa de fallos: el nivel medio tiene 10 % y el alto, 20 %. Ese año, los equipos de nivel alto desplegaban más rápido que los del medio, pero con más fallos. Es una de las razones por las que DORA separó la velocidad y la estabilidad en dos factores, y un recordatorio de que estos números describen grupos de equipos, no una escalera. En 2025, el informe cambió de enfoque: se centró en el desarrollo asistido por IA y describió siete perfiles de equipo que combinan el desempeño con el bienestar de las personas.

Gonzalo midió el servicio de pedidos con el registro de despliegues. De junio a agosto, con el proceso manual del mapa, hubo dos despliegues en 90 días, los dos un sábado a las 22:00, y uno falló. En noviembre, con un primer pipeline, hubo diez:

| Periodo | Frecuencia | Tiempo de entrega (mediana) | Tasa de fallos | Recuperación (mediana) |
|---|---|---|---|---|
| Junio a agosto, a mano | 0,7 por mes: bajo | 26,5 días: medio | 50 %: bajo | 2,5 días: bajo |
| Noviembre, con pipeline | 2,3 por semana: alto | 29,5 h: alto | 20 %: alto | 1,9 h: alto o medio |

Las cifras son de ejemplo, como el mapa. La meta del curso: que la 1.5.0 llegue en menos de un día desde el commit, con un despliegue que se revierta solo si falla.

> **Laboratorio interactivo: Calculadora DORA: ingresa los datos de un equipo y mira en qué nivel está**
>
> Mueve los cuatro deslizadores (despliegues en 30 días, tiempo de entrega, tasa de fallos y tiempo de recuperación) o carga uno de los dos registros del servicio de pedidos, y mira en qué nivel de la tabla de 2024 cae cada métrica. La calculadora usa los niveles del informe como umbrales y clasifica la tasa de fallos por el valor más cercano (en un empate, el peor), igual que `cap01_que_es_devops/dora.mjs`; es una simplificación, porque DORA no clasifica así a un equipo.
>
> Las celdas resaltadas son el nivel en que cae cada métrica. La recuperación de menos de un día era igual en el alto y en el medio: se resaltan los dos.
>
> Se usa en la página: https://aaramirez.github.io/devops/01-que-es-devops.html#01-lab-2

Dos advertencias que el propio DORA repite. Las métricas sirven para que un equipo vea su progreso, no para comparar equipos ni premiar o castigar personas: a quien se le exige subir la frecuencia puede partir un cambio en diez despliegues inútiles. Y miden la entrega, no si lo entregado vale la pena.

### Práctica (en la terminal): Las cuatro claves del servicio de pedidos, desde su registro

Vas a calcular las métricas de los dos periodos y a mover un despliegue para ver cómo cambian. Desde la carpeta `pedidos-devops`:

```
node cap01_que_es_devops/dora.mjs
node cap01_que_es_devops/dora.mjs cap01_que_es_devops/despliegues-antes.json
```

1. Compara las dos salidas línea por línea.
2. Abre `cap01_que_es_devops/despliegues-ahora.json` y cambia el `"fallo"` de la versión 1.3.6 a `true`, con un `"recuperado"` media hora después de su `"desplegado"` (`"2026-11-16T12:30:00-05:00"`). Vuelve a correr la primera línea.
3. Deshaz el cambio y corre las pruebas del capítulo: `node --test "cap01_que_es_devops/*.test.mjs"`.

**Qué observar:** la primera línea dice `10 despliegues en 30 días.` y da alto en frecuencia (`2,3 por semana`), entrega (`29,5 h`) y tasa (`20 %`), y `alto o medio` en recuperación (`1,9 h`). La segunda, `2 despliegues en 90 días.`, con `0,7 por mes`, `26,5 días`, `50 %` y `2,5 días`. Con el fallo nuevo, la tasa sube a 30 %, a igual distancia del 20 % del nivel alto y del 40 % del bajo; la calculadora elige el peor y dice `nivel bajo`. La recuperación baja a `1,5 h`: un solo despliegue mueve mucho una tasa cuando los despliegues son pocos. Las pruebas terminan con `pass 7`.

## Ingeniería de plataforma y DevSecOps

Si quien escribe el código también lo lleva a producción, cada desarrollador tendría que saber de pipelines, contenedores, Kubernetes, la nube, métricas y seguridad. Diego es muy bueno con la API de pedidos; no tiene por qué ser experto en todo lo demás. Y si cada equipo arma su propio camino, la empresa termina con veinte formas de hacer lo mismo.

> **Imagínalo así.** Piensa en una ciudad. Cada familia podría cavar su pozo, generar su electricidad y abrir su camino hasta la carretera, pero vive mejor si alguien construye la red de agua, la de luz y las calles, y cada casa solo se conecta. Las familias no pierden libertad: pueden hacer lo que quieran dentro de su casa. Lo que no hacen es reinventar la tubería.

La **ingeniería de plataforma** (*platform engineering*) es esa red. Un **equipo de plataforma** (*platform team*) construye y mantiene una **plataforma interna para desarrolladores** (*internal developer platform*, IDP): el conjunto de herramientas, plantillas y servicios que los equipos usan por su cuenta, sin abrir un pedido a otro equipo y esperar. El libro «Team Topologies» (2019, de Matthew Skelton y Manuel Pais) le dio nombre a este tipo de equipo y a su meta: reducir la **carga cognitiva** de los equipos que construyen el producto.

La idea clave es el **camino dorado** (*golden path*), un término que popularizó Spotify: la forma recomendada, ya armada, de hacer algo común. Un servicio nuevo nace de una plantilla que trae su pipeline, su `Dockerfile`, sus manifiestos, sus métricas y sus alertas. No es obligatorio, pero es tan cómodo que casi todos lo siguen. Backstage, el portal para desarrolladores que Spotify publicó como código abierto y que hoy es un proyecto de la CNCF (*Cloud Native Computing Foundation*, la fundación que también aloja a Kubernetes y Prometheus), es un ejemplo del mercado de la puerta de entrada a esa plataforma.

Gonzalo es ese equipo de plataforma en Tienda Ejemplo, todavía de una sola persona. Su trabajo no es desplegar los cambios de Diego, que sería poner otro muro con otro nombre, sino darle a Diego un camino por el que él mismo despliega con seguridad, y operar junto con él lo que corre en producción.

**DevSecOps** agrega la seguridad a la misma idea. En el muro clásico, la seguridad revisaba el sistema al final, cuando corregir costaba mucho. DevSecOps la **mueve a la izquierda** (*shift left*): los controles de seguridad entran al flujo desde el principio y corren solos en cada cambio. En el pipeline del capítulo 3, la detección de secretos y la revisión de dependencias vulnerables; en el del capítulo 6, la firma del artefacto, su lista de componentes y la verificación antes de promover. El **NIST SSDF** (*Secure Software Development Framework*, la publicación SP 800-218 del instituto de normas de Estados Unidos) es un ejemplo público de marco que ordena estas prácticas. Los ataques que frenan están en [«Seguridad informática»](https://aaramirez.github.io/seguridad-informatica/temario.html).

*Diagrama: **La plataforma interna y la seguridad en el camino.** Arriba, tres equipos de producto (la API de pedidos de Diego, el panel de Olga y la app de Esteban), cada uno con su código. En el medio, una franja ancha: la plataforma interna que mantiene Gonzalo, con el camino dorado como una ruta marcada que todos usan: plantilla del servicio, pipeline, imagen, despliegue, métricas y alertas. Sobre la ruta, en naranja, los controles de seguridad que corren solos en cada cambio: secretos, dependencias vulnerables, firma, lista de componentes y verificación. Abajo, la infraestructura: el clúster y la nube. A la izquierda, una flecha de «movido a la izquierda» que lleva la seguridad del final al principio. A la derecha, la nota: los equipos se sirven solos; nadie abre un pedido y espera.* ([ver el diagrama](https://aaramirez.github.io/devops/01-que-es-devops.html#01-diagrama-6))

## La API de pedidos: el servicio que recorre todo el curso

El curso sigue un solo servicio de punta a punta: la API de pedidos de Tienda Ejemplo. Es la misma que construyó Diego en «Backend y APIs», que consume el panel de Olga en [«Frontend»](https://aaramirez.github.io/frontend/temario.html) y la app de Esteban en [«Aplicaciones móviles»](https://aaramirez.github.io/aplicaciones-moviles/temario.html). Allí se estudió por dentro: rutas, lineamientos, errores, idempotencia. Aquí importa todo lo que pasa después del commit.

El proyecto del curso, `pedidos-devops`, trae el servicio 1.4.0 con lo que necesita para operarlo y una carpeta por capítulo:

- **La API**: la lista de pedidos con sus filtros, un pedido, la creación (el primero nuevo es el 60234) y la cancelación. El pedido 59521 de Renata Ortiz está siempre ahí.
- **Las rutas de operación**: `/version`; `/salud/vida` y `/salud/lista`, si está vivo y si puede atender (capítulo 5); `/metrics`, sus métricas en el formato de Prometheus (capítulo 9).
- **Logs estructurados**: una línea JSON por petición, con el **trace-id** de la cabecera `traceparent` (W3C Trace Context).
- **Apagado ordenado**: con SIGTERM (lo que manda Kubernetes) o Ctrl+C, deja de estar listo, termina lo que atiende y sale.
- **Perillas para provocar problemas**: `VERSION` (así se simula la 1.5.0), `RETRASO_MS` (lento), `FALLAR` (un porcentaje de respuestas 503) y `ARRANQUE_MS` (tarda en estar listo).

*Diagrama: **El camino de la 1.5.0 por el curso.** De izquierda a derecha, en dos filas. Arriba: Diego hace el commit `feat(pedidos): filtrar la lista por canal` en una rama corta de `git.tienda.ejemplo.com/plataforma/pedidos` (capítulo 2); el pipeline lo prueba y analiza (3); se empaqueta en la imagen `pedidos:1.5.0` del registro de la tienda, firmada (4 y 6); corre en el clúster, en el espacio de nombres `tienda`, con 3 réplicas (5). Abajo, de derecha a izquierda: se despliega como canario junto a la 1.4.0 (6) sobre infraestructura descrita como código en la nube (7 y 8); se observa con logs, métricas y trazas (9); se opera contra su objetivo de 99,9 % (10), con un cambio registrado y reversible (11). En el centro, Gonzalo Zambrano y Diego Paz, que lo llevan juntos. Debajo, los cuatro ambientes: desarrollo, pruebas, preproducción y producción.* ([ver el diagrama](https://aaramirez.github.io/devops/01-que-es-devops.html#01-diagrama-7))

Los datos de operación se repiten en todo el curso. El repositorio es `git.tienda.ejemplo.com/plataforma/pedidos`, con la rama principal `main`. Los ambientes son `desarrollo`, `pruebas`, `preproduccion` y `produccion`. En producción, el servicio corre en Kubernetes con 3 réplicas que pueden crecer hasta 10. Y tiene un **objetivo de servicio** (*service level objective*, SLO): el 99,9 % de las peticiones a la API sin errores del servidor en 30 días, que deja un margen de unos 43 minutos de caída total al mes. El capítulo 10 explica de dónde salen esos 43 minutos y qué se hace cuando se gastan.

Nada de esto pide servidores ni cuentas: se corre con Node, Git y el navegador. Docker, Kubernetes, Terraform y la nube se explican con sus archivos reales y con simuladores; ninguna práctica depende de tenerlos.

### Práctica (en la terminal): Arranca el servicio de pedidos y pregúntale cómo está

Vas a encender la versión 1.4.0, a consultar sus rutas de operación y a simular la 1.5.0. Desde la carpeta `pedidos-devops`, en una terminal:

```
npm start
```

En otra terminal:

```
# Windows (PowerShell)
curl.exe -s http://127.0.0.1:8000/version
curl.exe -s http://127.0.0.1:8000/salud/lista
curl.exe -s http://127.0.0.1:8000/api/v1/pedidos/59521
curl.exe -s http://127.0.0.1:8000/metrics

# macOS y Linux
curl -s http://127.0.0.1:8000/version
curl -s http://127.0.0.1:8000/salud/lista
curl -s http://127.0.0.1:8000/api/v1/pedidos/59521
curl -s http://127.0.0.1:8000/metrics
```

1. Mira en la primera terminal la línea JSON que deja cada petición.
2. Detén el servicio con Ctrl+C y arráncalo como si fuera la 1.5.0:

```
# Windows (PowerShell)
$env:VERSION="1.5.0"; npm start

# macOS y Linux
VERSION=1.5.0 npm start
```

3. Repite la primera consulta, la de `/version`.

**Qué observar:** `/version` responde `{"data":{"servicio":"pedidos","version":"1.4.0"}}` y `/salud/lista`, `{"data":{"estado":"listo"}}`. El pedido 59521 trae sus dos líneas y el total `"173.70"`. En `/metrics` aparecen `pedidos_info{version="1.4.0"} 1` y un contador `http_peticiones_total` por ruta y estado, que sube con cada consulta. Cada línea de log tiene `"traceId"` con 32 caracteres hexadecimales. Al pulsar Ctrl+C, el servicio escribe una línea con `"msg":"apagando"` antes de salir. Con la variable, `/version` dice `"1.5.0"`: el mismo código informa otra versión, y así lo usarán los capítulos del canario. En PowerShell, la variable queda puesta en esa terminal: ciérrala o corre `Remove-Item Env:VERSION` al terminar.

> **En la práctica.** **El primer mes de Gonzalo en Tienda Ejemplo.** No compró herramientas. Dibujó en una pizarra, con Diego, la persona de calidad y quien desplegaba los sábados, el flujo de valor del último cambio, y sacó del registro las cuatro métricas de los tres meses anteriores. Con esas dos fotos empezó por la espera más larga, no por la etapa más lenta: el comité y las pruebas manuales que lo alimentaban. Un pipeline y un acuerdo para que los cambios pequeños en verde fueran estándar bastaron para llegar, en noviembre, a diez despliegues al mes. Las métricas se miran cada mes en equipo, nunca para comparar personas.

## Lo que te llevas

**Optimizar el flujo completo del cambio, no cada etapa por separado.** El muro entre desarrollo y operación nace de metas que chocan, cambiar contra no romper, y produce justo lo que teme: lotes grandes, raros y difíciles de revertir. DevOps junta las ideas de Agile y de Lean, tomó nombre en los DevOpsDays de Gante en 2009 y se ordena en tres vías: que el trabajo fluya, que la información vuelva rápido y que se aprenda de cada falla sin culpables. El mapa del flujo de valor de la 1.5.0 muestra dónde se va el tiempo: 16 horas de trabajo en 276 de espera, con cuatro traspasos; las mejoras del curso lo bajan a 20 horas, y ninguna toca el trabajo de programar. Las métricas de DORA, la frecuencia, el tiempo de entrega, la tasa de fallos y la recuperación, más el retrabajo desde 2024, dicen si un equipo mejora con el tiempo, y sus informes muestran que velocidad y estabilidad van juntas. La ingeniería de plataforma da a los equipos un camino dorado para servirse solos, y DevSecOps pone la seguridad dentro de ese camino desde el principio. En el capítulo siguiente, la 1.5.0 empieza su recorrido donde empieza todo cambio: en Git.

## Pruébate

### Pruébate

- **¿Por qué el muro entre desarrollo y operación termina causando más caídas, no menos?**
  Respuesta: Porque para defenderse, operación agrupa los cambios en lotes grandes y raros, con más piezas que pueden fallar y más difíciles de revertir.
- **¿Qué es la eficiencia del flujo y cuánto da en el flujo original de la 1.5.0?**
  Respuesta: El tiempo de trabajo dividido por el tiempo total de entrega. En el flujo original, 16 horas de trabajo sobre 276: 5,8 %.
- **Si automatizas solo las pruebas manuales, ¿por qué la eficiencia del flujo baja en lugar de subir?**
  Respuesta: Porque el trabajo baja de cuatro horas a quince minutos y las esperas del comité y del despliegue del sábado siguen igual: queda menos trabajo dentro de un tiempo total dominado por las colas.
- **¿Dónde empieza el tiempo de entrega que mide DORA, y por qué no en la idea?**
  Respuesta: En el commit, cuando el cambio entra al control de versiones. Mide la parte del camino que depende de la entrega del software: integrar, probar, aprobar y desplegar.
- **¿Qué dice la tabla de 2024 de DORA sobre la tasa de fallos de los niveles alto y medio?**
  Respuesta: Que el nivel alto tuvo 20 % y el medio 10 %: el alto desplegaba más rápido, pero con más fallos. Los niveles salen de los datos de cada año y no forman una escalera perfecta.
- **¿Qué diferencia hay entre un equipo de plataforma y el de operación del muro clásico?**
  Respuesta: El de operación despliega los cambios de otros. El de plataforma construye un camino que los equipos usan solos, sin traspaso ni espera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el *jidoka* del Sistema de Producción Toyota y qué relación tiene con la cuerda andon?
   Pista: busca «jidoka andon Toyota Production System».
2. ¿Qué dice la ley de Little sobre el trabajo en curso, el rendimiento y el tiempo de entrega?
   Pista: busca «Little's law lead time work in progress».
3. ¿Qué es un análisis de conglomerados (*cluster analysis*) y por qué sus grupos cambian de un año a otro?
4. ¿Qué dice la ley de Conway sobre la estructura de una organización y la del software que construye?
   Pista: busca «Conway's law» y la «maniobra inversa de Conway».
5. ¿Qué es la carga cognitiva y por qué «Team Topologies» la usa para decidir el tamaño de lo que un equipo puede llevar?
   Pista: busca «cognitive load Team Topologies».

## Para saber más

### Para saber más

- [DORA's software delivery performance metrics](https://dora.dev/guides/dora-metrics/) · las cinco métricas de entrega, cómo se definen y cómo se miden, en inglés
- [Accelerate State of DevOps Report 2024](https://dora.dev/research/2024/dora-report/) · el informe con la tabla de niveles de 2024, en inglés
- [A history of DORA's software delivery metrics](https://dora.dev/insights/dora-metrics-history/) · cómo cambiaron las métricas de 2014 a 2024, en inglés
- [Manifiesto por el Desarrollo Ágil de Software](https://agilemanifesto.org/iso/es/manifesto.html) · los cuatro valores, en español
- [The Three Ways: The Principles Underpinning DevOps](https://itrevolution.com/articles/the-three-ways-principles-underpinning-devops/) · las tres vías contadas por Gene Kim, en inglés
- [CNCF Platforms White Paper](https://tag-app-delivery.cncf.io/whitepapers/platforms/) · qué es una plataforma interna y qué ofrece, en inglés
