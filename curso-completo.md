# DevOps

> El camino de un cambio desde el commit hasta producción: Git, integración continua, contenedores, Kubernetes, despliegue continuo, infraestructura como código, nube, observabilidad y SRE, con artefactos firmados y verificados en el pipeline.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/devops/

---

# Tabla de contenido

*Los 12 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/temario.html.

## Parte 1 · Cultura y código

Qué problema resuelve DevOps y la herramienta donde empieza todo cambio: Git.

### 01. Qué es DevOps y por qué

El muro entre desarrollo y operación, el flujo de valor de un cambio y las métricas que distinguen a los equipos que entregan bien.

- El muro: desarrollo quiere cambiar, operación quiere estabilidad
- De dónde viene: Agile, Lean y el movimiento DevOps (2009)
- Las tres vías: flujo, retroalimentación y aprendizaje continuo
- El flujo de valor de un cambio, de la idea a producción
- Las métricas DORA: frecuencia de despliegue, tiempo de entrega, tasa de fallos y tiempo de recuperación
- Ingeniería de plataforma y DevSecOps
- La API de pedidos: el servicio que recorre todo el curso

**Laboratorios**

- El flujo de valor de un cambio: quita esperas y traspasos y mira cómo baja el tiempo de entrega
- Calculadora DORA: ingresa los datos de un equipo y mira en qué nivel está

**Lo que te llevas:** Optimizar el flujo completo del cambio, no cada etapa por separado.

### 02. Git a fondo

Commits, ramas, fusiones y rebase, modelos de ramas, Conventional Commits, SemVer y pull requests.

- Cómo guarda Git: objetos, árboles, commits y referencias
- Ramas: punteros baratos
- Fusionar y hacer rebase, y cuándo usar cada uno
- Conflictos y cómo resolverlos
- Modelos de ramas: GitFlow, GitHub Flow y desarrollo en el tronco (*trunk-based*)
- Conventional Commits y SemVer: versiones que se calculan solas
- Pull requests y revisión. La revisión de código como práctica está en Ingeniería de software
- Deshacer: `revert`, `reset` y `reflog`

**Laboratorios**

- Visualizador de ramas: crea ramas, fusiona y haz rebase, y mira el grafo de commits cambiar
- Del mensaje de commit a la versión: escribe commits convencionales y mira qué versión SemVer resulta

**Lo que te llevas:** Ramas cortas que se integran seguido al tronco.

## Parte 2 · Integrar y empaquetar

Cada cambio se verifica solo y se empaqueta en una imagen.

### 03. Integración continua

Pipelines que compilan, prueban y analizan cada cambio, con *quality gates* que no dejan pasar lo que falla.

- Integrar seguido para fallar pequeño
- Anatomía de un pipeline: disparadores, etapas, trabajos y artefactos
- GitHub Actions y GitLab CI
- *Quality gates*: pruebas, cobertura, análisis estático, dependencias vulnerables y detección de secretos
- Pipelines rápidos: caché, paralelismo y matrices
- El pipeline como código, versionado junto al servicio

**Laboratorios**

- Un pipeline que falla y se arregla: mira cada etapa, lee el registro y corrige el cambio hasta que quede verde
- Ajusta el umbral de cobertura y las reglas del *quality gate*, y mira qué cambios pasan

**Lo que te llevas:** Ningún cambio llega a la rama principal sin pasar el pipeline.

### 04. Contenedores: imágenes, capas y Docker Compose

Empaquetar el servicio con todo lo que necesita, para que corra igual en cualquier lugar.

- «En mi máquina funciona»: el problema
- Contenedores frente a máquinas virtuales
- Por dentro: espacios de nombres y cgroups del kernel
- Imágenes y capas: el `Dockerfile`
- Construcción en varias etapas e imágenes mínimas
- Registros de imágenes y etiquetas
- Docker Compose: el servicio con su base de datos en una línea

**Laboratorios**

- Construye una imagen capa por capa: cambia una línea del `Dockerfile` y mira qué capas se reconstruyen
- Imagen completa frente a imagen mínima: tamaño, tiempo de descarga y vulnerabilidades

**Lo que te llevas:** Imágenes inmutables: se construyen una vez y se promueven sin cambios entre ambientes.

## Parte 3 · Desplegar

Correr el servicio en un clúster, entregarlo por etapas y describir la infraestructura como código en la nube.

### 05. Orquestación con Kubernetes

Pods, despliegues, servicios y escalado: un clúster que mantiene el estado que le pides.

- Por qué orquestar: muchos contenedores en muchas máquinas
- El modelo declarativo: estado deseado y bucles de control
- Pods, *Deployments* y *ReplicaSets*
- Servicios, *Ingress* y el descubrimiento de servicios
- Configuración y secretos: *ConfigMaps*, *Secrets* y un gestor de secretos con rotación
- Pruebas de vida y de disponibilidad (*probes*)
- Escalado horizontal automático
- Helm y Kustomize

**Laboratorios**

- Un clúster simulado que se autorrepara: apaga nodos y pods y mira cómo vuelve al estado deseado
- Escalado automático: sube la carga y mira aparecer réplicas

**Lo que te llevas:** Declarar el estado deseado y dejar que un bucle de control lo mantenga.

### 06. Entrega y despliegue continuo

Azul y verde, canario, *feature flags* y GitOps: desplegar seguido sin arriesgar a todos los usuarios.

- Entrega continua frente a despliegue continuo
- Promover el mismo artefacto entre ambientes
- Firmar y verificar en el pipeline: el SBOM, las firmas con Sigstore y los niveles SLSA (los ataques que esto frena están en Seguridad informática, cap. 11 «Ataques a la cadena de suministro»)
- Despliegue gradual (*rolling*), azul y verde, y canario
- *Feature flags*: separar desplegar de lanzar
- GitOps con Argo CD y Flux
- Revertir rápido
- Migraciones de base de datos compatibles hacia atrás

**Laboratorios**

- Un despliegue canario con reversión: sube el porcentaje de tráfico, mira los errores y revierte cuando se disparan
- Enciende una *feature flag* para un grupo de usuarios y mira quién ve qué
- Un artefacto alterado: cambia una capa de la imagen firmada y mira cómo la verificación detiene la promoción

**Lo que te llevas:** Despliegue azul y verde, canario y *feature flags*: cambios pequeños, graduales y reversibles.

### 07. Infraestructura como código

Describir servidores, redes y bases de datos en archivos versionados, con Terraform y OpenTofu.

- Servidores mascota y servidores ganado
- Declarativo frente a imperativo
- Terraform y OpenTofu: proveedores, recursos y estado
- `plan` y `apply`: ver el cambio antes de hacerlo
- Módulos reutilizables
- El estado remoto y los bloqueos
- Deriva (*drift*): cuando alguien cambió algo a mano
- Otras herramientas: Pulumi, Ansible y CloudFormation

**Laboratorios**

- El plan y la aplicación de un cambio: edita la configuración y mira qué recursos se crean, cambian o destruyen
- Detecta la deriva: alguien cambió un recurso a mano y el plan lo descubre

**Lo que te llevas:** Infraestructura inmutable, versionada y revisada como el código.

### 08. La nube: cómputo, almacenamiento, redes y costos

IaaS, PaaS, serverless y lo que cuesta cada decisión, con los tres grandes proveedores como ejemplo.

- Qué es la nube: el modelo de responsabilidad compartida
- IaaS, PaaS, contenedores administrados y serverless
- Cómputo: máquinas virtuales, contenedores y funciones
- Almacenamiento: de bloques, de archivos y de objetos
- Redes: redes virtuales, subredes, balanceadores y DNS. Las redes por debajo están en «Cómo funciona un telco»
- Identidad y permisos (IAM) con el mínimo privilegio
- Regiones, zonas y alta disponibilidad
- Costos y FinOps

**Laboratorios**

- Calculadora de costos: arma la arquitectura de la API de pedidos con distintas opciones y mira la factura mensual
- Apaga una zona de disponibilidad y mira qué sigue funcionando

**Lo que te llevas:** Diseñar para que falle una pieza y pagar solo por lo que se usa.

## Parte 4 · Operar

Ver lo que pasa en producción, fijar cuánta falla es aceptable y cambiar producción con método.

### 09. Observabilidad: logs, métricas y trazas

Las tres señales, OpenTelemetry y cómo seguir una petición entre servicios.

- Monitorear frente a observar
- Logs estructurados
- Métricas: contadores, medidores e histogramas; Prometheus
- Trazas distribuidas: tramos (*spans*) y contexto propagado
- OpenTelemetry: un estándar para las tres señales
- Paneles con Grafana
- Alertas que valen la pena: sobre síntomas, no sobre causas

**Laboratorios**

- Sigue una petición entre servicios: abre la traza y encuentra el tramo lento
- Ajusta el umbral de una alerta y mira cuántas falsas alarmas y cuántas fallas reales detecta

**Lo que te llevas:** Instrumentar desde el principio y alertar por lo que siente el usuario.

### 10. SRE: objetivos de servicio e incidentes

SLI, SLO y presupuestos de error, guardias, incidentes y postmortems sin culpables.

- SRE: operar con ingeniería de software (Google, 2003)
- SLI, SLO y SLA
- El presupuesto de error: cuánta falla se permite
- Trabajo repetitivo (*toil*) y automatización
- Guardias y manuales de respuesta (*runbooks*)
- Gestión de incidentes: roles, comunicación y severidad
- Postmortems sin culpables
- Ingeniería del caos

**Laboratorios**

- Un presupuesto de error que se consume: provoca fallas, mira cuánto queda y decide si se congela el despliegue
- Simulacro de incidente: toma el rol de coordinador y decide los pasos mientras sube el impacto

**Lo que te llevas:** Un presupuesto de error que equilibra la velocidad de cambio con la estabilidad.

### 11. Cambios en producción

Ambientes, solicitudes de cambio (RFC), aprobaciones, ventanas, reversión y la ética de los entornos.

- Los ambientes: desarrollo, pruebas, preproducción y producción
- La solicitud de cambio (RFC): qué cambia, por qué, el riesgo y cómo se revierte
- Cambios estándar, normales y de emergencia
- El comité de cambios y las aprobaciones automáticas
- Ventanas de cambio y congelamientos
- Ética de los entornos: datos de producción fuera de producción, acceso mínimo y acceso de emergencia
- Cómo conviven el proceso de cambios y el despliegue continuo

**Laboratorios**

- Arma una solicitud de cambio: completa cada campo y mira el nivel de riesgo y las aprobaciones que pide
- El mismo cambio por el proceso manual y por un pipeline con aprobación automática: tiempo y controles de cada uno

**Lo que te llevas:** Cada cambio en producción es pequeño, aprobado, registrado y reversible.

### 12. Prompts para generar infraestructura y entrega de producción

Qué pedirle a un asistente para que el Dockerfile, el pipeline, la infraestructura y las alertas que genera sirvan en producción.

- Lo que el asistente genera por defecto y por qué no sirve en producción: imágenes enormes, root, secretos en el código y sin reversión
- El archivo de instrucciones del repositorio: ambientes, comandos, convenciones y lo que no se toca (el método general está en Ingeniería de software)
- Prompt para un Dockerfile: varias etapas, usuario sin privilegios, versión fija de la imagen base y chequeo de salud
- Prompt para el pipeline: pruebas, análisis de seguridad, firma del artefacto y despliegue con aprobación
- Prompt para la infraestructura como código: estado remoto, módulos, etiquetas de costo y plan revisado antes de aplicar
- Prompt para la observabilidad: métricas, alertas por objetivos de servicio y su manual de respuesta
- Prompt para el despliegue: estrategia progresiva y reversión automática
- Revisar lo generado: el escaneo, el plan y la lista de criterios antes de aplicar

**Laboratorios**

- El mismo Dockerfile con un prompt corto y con uno completo: mira el tamaño, las vulnerabilidades y el usuario de cada imagen
- Arma el pipeline por piezas: activa cada criterio y mira qué cambio malo detiene cada etapa

**Prácticas**

- Pide a un asistente el Dockerfile del servicio de pedidos con el prompt del capítulo, construye la imagen y escanéala. Qué observar: el tamaño, el usuario y las vulnerabilidades que quedan

**Lo que te llevas:** La infraestructura generada se revisa como código: plan, escaneo y reversión antes de aplicar.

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

---

# Orquestación con Kubernetes

*La imagen de la versión 1.5.0 ya existe. Ahora Gonzalo Zambrano tiene que correrla en varias máquinas, con tres copias siempre vivas, sin que nadie se levante a las tres de la mañana cuando una se cae, y con más copias el día de las ofertas. Este capítulo explica cómo lo hace Kubernetes: el plano de control y los nodos, el estado deseado y los bucles que lo mantienen, los pods, Deployments y ReplicaSets, los Services y el Ingress, la configuración y los secretos, las pruebas de vida y de disponibilidad, el escalado automático y las herramientas que empaquetan todo, Helm y Kustomize. Lo vas a ver funcionar con un orquestador pequeño, hecho en Node, que mantiene vivas réplicas reales del servicio de pedidos en tu computadora.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/05-kubernetes.html.

## Por qué orquestar: muchos contenedores en muchas máquinas

El [capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html) dejó lista la imagen `registro.tienda.ejemplo.com/plataforma/pedidos:1.5.0`. Correrla una vez es fácil. El problema empieza con las preguntas de Gonzalo Zambrano, el ingeniero de plataforma de Tienda Ejemplo. El servicio de pedidos necesita tres copias, para que la caída de una no deje sin tienda a Renata Ortiz. ¿En qué máquinas van? ¿Quién nota que una se cayó y arranca otra? ¿Cómo cambia de la 1.4.0 a la 1.5.0 sin apagar todo? ¿Y quién agrega copias el viernes de ofertas y las quita el lunes?

Con tres servidores, todo eso lo hace una persona con una lista. Con cincuenta servicios en treinta máquinas, ya no.

> **Imagínalo así.** Piensa en un puerto de contenedores. Los barcos traen cajas de todos los tamaños y alguien tiene que decidir en qué muelle va cada una, mover las que estorban y reponer la grúa que se dañó. El jefe de patio tiene un plan y un equipo que corrige, todo el día, lo que se aparta de él. Un orquestador es ese jefe de patio para los contenedores de software.

Un **orquestador de contenedores** (*container orchestrator*) es el sistema que decide dónde corre cada contenedor dentro de un grupo de máquinas, los vigila, los reemplaza cuando fallan, les da una dirección estable en la red y cambia su cantidad y su versión cuando se le pide. A ese grupo de máquinas se le llama **clúster** (*cluster*), y a cada máquina, **nodo** (*node*).

El orquestador que se volvió estándar es **Kubernetes** (del griego «timonel», abreviado **K8s**: la K, ocho letras y la s). Google lo anunció en junio de 2014, a partir de **Borg**, el gestor de clústeres que usaba por dentro y que describió en un artículo de 2015. La versión 1.0 salió en julio de 2015, como primer proyecto de la Cloud Native Computing Foundation (CNCF). En diciembre de 2026 tienen soporte la 1.35, la 1.36 y la 1.37.

Hay alternativas, como Nomad, Docker Swarm o Amazon ECS. Kubernetes se usa casi siempre como servicio administrado de una nube (Amazon EKS, Google Kubernetes Engine o Azure Kubernetes Service), tema del [capítulo 8](https://aaramirez.github.io/devops/08-la-nube.html).

Un clúster de Kubernetes tiene dos partes. El **plano de control** (*control plane*) decide; los **nodos de trabajo** (*worker nodes*) ejecutan.

- **kube-apiserver**: la única puerta. Todo, desde `kubectl` (la línea de comandos) hasta los demás componentes, habla por su API HTTP.
- **etcd**: la base de datos de clave y valor, consistente y replicada, donde queda guardado todo el estado del clúster. Cómo se ponen de acuerdo sus copias es tema de [«Sistemas distribuidos»](https://aaramirez.github.io/sistemas-distribuidos/temario.html).
- **kube-scheduler**: el **planificador** (*scheduler*). Busca los pods que todavía no tienen nodo y elige uno para cada uno.
- **kube-controller-manager**: corre los **controladores** (*controllers*), los bucles que mantienen cada tipo de objeto en su estado deseado. Si el clúster está en una nube, el **cloud-controller-manager** habla con ella para crear balanceadores y discos.
- En cada nodo, el **kubelet** se asegura de que los contenedores que le tocan estén corriendo, con un **entorno de ejecución de contenedores** (*container runtime*) como containerd o CRI-O. **kube-proxy**, opcional, mantiene las reglas de red que hacen funcionar los Services.

*Diagrama: **El plano de control y los nodos.** Arriba, la franja del plano de control con cuatro cajas: kube-apiserver en el centro, unido a etcd («todo el estado»), al planificador («¿en qué nodo?») y al gestor de controladores («¿se cumple lo deseado?»). A la izquierda, Gonzalo con `kubectl apply`, cuya flecha entra solo al apiserver. Abajo, tres nodos iguales, cada uno con su kubelet, kube-proxy, el entorno de ejecución (containerd) y dos o tres pods de `pedidos` dentro. Las flechas de los kubelets suben al apiserver: los nodos nunca hablan con etcd. Una nota al pie: todo pasa por la API.* ([ver el diagrama](https://aaramirez.github.io/devops/05-kubernetes.html#05-diagrama-1))

## El modelo declarativo: estado deseado y bucles de control

Hay dos formas de pedirle algo a un sistema. La **imperativa** (*imperative*) dice los pasos: «arranca un contenedor en el servidor 2; si se cae, arráncalo otra vez». La **declarativa** (*declarative*) dice el resultado: «quiero tres réplicas de la 1.4.0», y deja los pasos al sistema. Kubernetes es declarativo. Le entregas un **manifiesto** (*manifest*), un archivo YAML que describe el **estado deseado** (*desired state*), y el clúster se encarga de que el **estado actual** (*current state*) se le parezca.

> **Imagínalo así.** Un termostato no sabe de calderas ni de ventanas abiertas. Sabe dos números: la temperatura que pediste y la que hay. Si hay menos, prende la calefacción; si hay más, la apaga. Y lo vuelve a mirar cada pocos segundos, para siempre. No le importa por qué bajó la temperatura: solo compara y corrige.

Cada controlador de Kubernetes es un termostato. Corre un **bucle de control** (*control loop*), también llamado **bucle de reconciliación** (*reconciliation loop*), con tres pasos que no terminan nunca: **observar** el estado actual (pregunta a la API), **comparar** con el deseado y **actuar** para acercarlos (crear o borrar algo, también a través de la API). Si se cae un nodo, si alguien borra un pod a mano o si cambias el manifiesto, el bucle no necesita saber qué pasó: en la vuelta siguiente ve la diferencia y la corrige.

*Diagrama: **El bucle de reconciliación.** Un círculo con tres flechas: «observar» (¿cuántas réplicas hay y cuáles están listas?), «comparar» (deseadas 3, listas 2: falta 1) y «actuar» (crear una réplica). En el centro, dos tarjetas: el estado deseado («replicas: 3, version: 1.4.0», escrito por Gonzalo con `kubectl apply`) y el estado actual (tres cajitas, una tachada en naranja). Afuera del círculo, tres rayos que entran: «un nodo se apagó», «alguien borró un pod», «cambió el manifiesto». Todos llegan al mismo lugar: la próxima vuelta del bucle.* ([ver el diagrama](https://aaramirez.github.io/devops/05-kubernetes.html#05-diagrama-2))

El proyecto del curso trae un orquestador pequeño que funciona así, con procesos reales en lugar de contenedores. Lee el archivo `cap05_kubernetes/deseado.json` y mantiene ese número de réplicas del servicio de pedidos como procesos de Node en los puertos 8101, 8102 y siguientes. Su «Service», en el puerto 8100, reparte las peticiones entre las réplicas listas. Las decisiones están en `reconciliar.mjs`, una función pura que recibe los dos estados y devuelve qué hacer:

```
export function reconciliar(deseado, actual) {
  const acciones = [];
  // 1. Las muertas se retiran; su reemplazo sale del conteo.
  for (const r of actual.filter((r) => r.estado === "muerta"))
    acciones.push({ tipo: "retirar", id: r.id });
  // 2. Misma versión: crear las que faltan o terminar las
  //    que sobran (primero las que no están listas).
  // 3. Otra versión: actualización gradual, con maxSurge
  //    y maxUnavailable.
  return { acciones, resumen };
}
```

| En Kubernetes | En el orquestador del capítulo |
|---|---|
| El manifiesto del Deployment | `deseado.json` |
| `kubectl apply -f deployment.yaml` | Guardar el archivo: el orquestador lo vigila |
| `kubectl get pods` | `node cap05_kubernetes/ver.mjs` |
| Pod en un nodo | Proceso hijo de Node en un puerto 81xx |
| El Service y sus endpoints | El puerto 8100, que reparte por turnos entre las réplicas listas |
| Controlador de ReplicaSet y kubelet | `reconciliar.mjs`, cada segundo |

### Práctica (en la terminal): Mata una réplica y escala desde el archivo

Vas a arrancar el orquestador, a matar una réplica por su PID y a pedir cinco réplicas cambiando el estado deseado. Necesitas Node 22.18 o más nuevo y el proyecto del curso (si no lo tienes, descárgalo como en la primera práctica del [capítulo 1](https://aaramirez.github.io/devops/01-que-es-devops.html)). Desde la carpeta `pedidos-devops`, en una terminal:

```
node cap05_kubernetes/orquestador.mjs
```

En otra terminal, desde la misma carpeta (cambia `18328` por el PID de la primera fila que te muestre `ver.mjs`):

```
# Windows (PowerShell)
node cap05_kubernetes/ver.mjs
curl.exe -i http://127.0.0.1:8100/version
Stop-Process -Id 18328
node cap05_kubernetes/ver.mjs

# macOS y Linux
node cap05_kubernetes/ver.mjs
curl -i http://127.0.0.1:8100/version
kill 18328
node cap05_kubernetes/ver.mjs
```

1. Mira cómo nacen las tres réplicas.
2. Repite el `curl` dos o tres veces y fíjate en la cabecera `x-replica`.
3. Mata la réplica y mira la primera terminal.
4. Abre `cap05_kubernetes/deseado.json` en tu editor, cambia `"replicas": 3` por `5` y guarda. Después vuelve a poner 3.
5. Deja el orquestador corriendo para la práctica siguiente, o detenlo con Ctrl+C.

**Qué observar:** las tres réplicas aparecen en los puertos 8101, 8102 y 8103 con `deseadas 3 · vivas 3 · listas 0` y, unos dos segundos después (es el `ARRANQUE_MS` de `deseado.json`), cada una anota `está lista: entra al Service`. `x-replica` cambia en cada petición: el Service reparte por turnos. Al matar la réplica, el orquestador anota `murió sin que nadie lo pidiera` y en la vuelta siguiente `crear pedidos-… en el puerto 8101`: vio 2 donde debía haber 3. En Windows el código de salida es `4294967295`, porque `Stop-Process` corta el proceso de golpe; en macOS y Linux, `kill` manda SIGTERM y la réplica anota `recibió SIGTERM`. Con 5, aparecen dos réplicas nuevas en 8104 y 8105; al volver a 3, el orquestador termina las dos más nuevas.

## Pods, *Deployments* y *ReplicaSets*

Kubernetes no maneja contenedores sueltos. Su unidad más pequeña es el **pod** (en inglés, una vaina de arvejas o un grupo de ballenas): uno o más contenedores que siempre van juntos en el mismo nodo, comparten una dirección IP y pueden compartir volúmenes. Casi siempre un pod tiene un solo contenedor, el del servicio. A veces lleva al lado uno auxiliar (un *sidecar*) que, por ejemplo, envía los logs.

Un pod es **efímero** (*ephemeral*). Si su nodo se apaga, el pod no se muda: se pierde, y otro pod igual, con otro nombre y otra IP, nace en otro nodo. Por eso nadie crea pods a mano. Se crean a través de dos objetos que se apilan:

- Un **ReplicaSet** mantiene un número fijo de pods iguales. Los reconoce por sus **etiquetas** (*labels*), pares de clave y valor como `app.kubernetes.io/name: pedidos`, con un **selector** (*selector*) que dice qué etiquetas busca. Si cuenta 2 y deben ser 3, crea uno a partir de su plantilla; si cuenta 4, borra uno.
- Un **Deployment** maneja los ReplicaSets. Cada vez que cambias la plantilla de los pods (otra imagen, otra variable), crea un ReplicaSet nuevo y pasa los pods del viejo al nuevo de a poco. El viejo queda guardado con cero pods (10 por omisión, `revisionHistoryLimit`), y por eso `kubectl rollout undo` puede volver atrás en segundos.

Este es el corazón del Deployment del servicio, en `cap05_kubernetes/manifiestos/base/deployment.yaml`:

```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pedidos
  namespace: tienda
spec:
  replicas: 3
  selector:
    matchLabels:
      app.kubernetes.io/name: pedidos
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1          # a lo sumo 1 pod de más durante una actualización
      maxUnavailable: 0    # nunca menos de 3 pods disponibles
  template:
    metadata:
      labels:
        app.kubernetes.io/name: pedidos
    spec:
      containers:
        - name: pedidos
          image: registro.tienda.ejemplo.com/plataforma/pedidos:1.4.0
          ports:
            - name: http
              containerPort: 8000
```

El objeto vive en el **espacio de nombres** (*namespace*) `tienda`, una carpeta lógica del clúster que agrupa los objetos de Tienda Ejemplo y permite darle permisos y cuotas propias. El selector y las etiquetas de la plantilla tienen que coincidir: así sabe el ReplicaSet cuáles pods son suyos.

`maxSurge` y `maxUnavailable` gobiernan la **actualización gradual** (*rolling update*). Por omisión, los dos valen 25 %. Gonzalo prefiere 1 y 0: durante el cambio a la 1.5.0 puede haber cuatro pods, pero nunca menos de tres listos. Cuándo conviene esta estrategia y cuándo un despliegue canario o azul y verde es tema del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html).

*Diagrama: **Deployment, ReplicaSets y pods durante el cambio a la 1.5.0.** Arriba, el Deployment `pedidos` («replicas: 3, maxSurge 1, maxUnavailable 0»). Debajo, dos ReplicaSets: el de la plantilla 1.4.0 (revisión 1) y el de la 1.5.0 (revisión 2). Cuatro columnas de izquierda a derecha muestran los pasos: 3 pods viejos y 0 nuevos; 3 viejos y 1 nuevo arrancando (4 en total, el tope); 2 viejos y 1 nuevo listo; y al final 0 viejos y 3 nuevos. Debajo de cada columna, «listos: 3». El ReplicaSet viejo queda gris con 0 pods y la nota «se guarda para `kubectl rollout undo`».* ([ver el diagrama](https://aaramirez.github.io/devops/05-kubernetes.html#05-diagrama-3))

Hay otros controladores para otras formas de trabajo. Un **StatefulSet** da a cada pod un nombre y un disco que no cambian, para bases de datos. Un **DaemonSet** pone un pod en cada nodo, para agentes de logs o de monitoreo. Un **Job** corre algo hasta que termina, y un **CronJob** lo repite con horario. El servicio de pedidos no guarda estado en memoria, como pedía el [capítulo 22 de Backend y APIs](https://aaramirez.github.io/backend/22-resiliencia.html), y por eso le basta un Deployment.

¿Qué pasa cuando se apaga un nodo entero? El kubelet de ese nodo deja de reportarse y el plano de control marca el nodo como no listo. Pero no mueve sus pods enseguida: por omisión, los pods siguen asignados a ese nodo 5 minutos, por si el problema era una falla corta de red. Después se desalojan, el ReplicaSet ve que le faltan pods y el planificador los pone en los nodos que quedan, si hay espacio. Si no hay espacio, los pods nuevos quedan **pendientes** (*Pending*) hasta que alguien agregue capacidad.

> **Laboratorio interactivo: Un clúster simulado que se autorrepara: apaga nodos y pods y mira cómo vuelve al estado deseado**
>
> Tres nodos con espacio para cuatro pods cada uno. Elige cuántas réplicas de `pedidos` quieres, toca un pod para borrarlo o apaga un nodo, y avanza el bucle paso a paso o en automático. Mira el registro de cada vuelta (observar, comparar, actuar) y lo que pasa si apagas el bucle de control o te quedas sin espacio.
>
> Simulación con reglas fijas: cada nodo tiene espacio para 4 pods, una réplica tarda una vuelta en estar lista y un nodo apagado conserva sus pods 2 vueltas antes de que se desalojen (en un clúster real, 5 minutos por omisión). Los nombres salen de una semilla fija.
>
> Toca un pod para borrarlo (como `kubectl delete pod`).
>
> Se usa en la página: https://aaramirez.github.io/devops/05-kubernetes.html#05-lab-1

## Servicios, *Ingress* y el descubrimiento de servicios

Los pods van y vienen, y con ellos sus direcciones IP. El panel de Olga Montoya no puede llamar a la 10.244.1.7, que mañana será de otro pod. Necesita un nombre que no cambie.

> **Imagínalo así.** Un restaurante grande tiene un solo número de teléfono. No importa qué mesero esté de turno ni cuántos haya: llamas al mismo número y alguien atiende. El conmutador sabe quién está disponible y te pasa con él. Si un mesero se va a casa, el número sigue siendo el mismo.

Un **Service** es ese número fijo. Tiene un nombre, una IP virtual estable y un selector de etiquetas. El plano de control busca sin parar los pods que cumplen el selector **y están listos**, y anota sus direcciones en las **EndpointSlices** del Service. kube-proxy, en cada nodo, convierte eso en reglas de red que reparten las conexiones entre esos pods. El Service de pedidos, en `manifiestos/base/service.yaml`:

```
apiVersion: v1
kind: Service
metadata:
  name: pedidos
  namespace: tienda
spec:
  type: ClusterIP
  selector:
    app.kubernetes.io/name: pedidos
  ports:
    - name: http
      port: 80
      targetPort: http   # el puerto que el contenedor llamó «http», el 8000
```

El **descubrimiento de servicios** (*service discovery*), cómo encuentra un programa a otro, se resuelve con DNS: el clúster tiene su propio servidor DNS, y el Service queda en `pedidos.tienda.svc.cluster.local`. Desde otro pod del mismo espacio de nombres basta con `http://pedidos`. Cómo funciona el DNS por debajo está en [«Cómo funciona un telco»](https://aaramirez.github.io/telco/) y en [«Redes de computadoras»](https://aaramirez.github.io/redes-de-computadoras/temario.html), y los algoritmos de un balanceador de carga, en el [capítulo 22 de Backend y APIs](https://aaramirez.github.io/backend/22-resiliencia.html).

Un Service tiene cuatro tipos:

- **ClusterIP**, el de omisión: solo se alcanza desde dentro del clúster.
- **NodePort**: abre el mismo puerto en todos los nodos.
- **LoadBalancer**: pide a la nube un balanceador externo con su IP pública.
- **ExternalName**: es solo un alias de DNS hacia un nombre de afuera.

Para el tráfico HTTP que llega de Internet se usa algo más fino: un **Ingress**, una regla que dice «lo que llegue a `www.tienda.ejemplo.com` con una ruta que empiece en `/api` va al Service `pedidos`», con su certificado TLS. El Ingress es solo la regla. Quien la cumple es un **controlador de Ingress** (*ingress controller*) instalado en el clúster, uno de varios del mercado.

*Diagrama: **De Internet al pod: Ingress, Service y EndpointSlices.** A la izquierda, en la franja de Internet, Renata con la app y Olga con el panel piden `/api/v1/pedidos` a `www.tienda.ejemplo.com`. En la franja del clúster, el controlador de Ingress aplica la regla «host www.tienda.ejemplo.com, prefijo /api → pedidos:80». La flecha llega al Service `pedidos` (ClusterIP, con el nombre `pedidos.tienda.svc.cluster.local`), que tiene al lado su EndpointSlice con tres direcciones. Tres pods a la derecha: dos listos, unidos al Service, y uno «arrancando», gris y sin flecha, con la nota «no está en los endpoints hasta pasar /salud/lista». Abajo, en gris, la alternativa: Gateway y HTTPRoute.* ([ver el diagrama](https://aaramirez.github.io/devops/05-kubernetes.html#05-diagrama-4))

Un dato de vigencia: el proyecto Kubernetes congeló la API de Ingress. Sigue siendo estable y no se va a retirar, pero ya no recibe cambios, y la documentación recomienda su sucesora, la **Gateway API**, que separa la puerta (el *Gateway*, a cargo del equipo de plataforma) de las reglas (las *HTTPRoute*, a cargo de cada equipo de servicio). Además, en marzo de 2026 se retiró Ingress NGINX, uno de los controladores más usados. La carpeta `manifiestos/extra/httproute.yaml` trae la misma regla escrita para la Gateway API.

El orquestador del capítulo hace un Service en pequeño: el puerto 8100 reparte las peticiones por turnos solo entre las réplicas que respondieron 200 en `/salud/lista`, y agrega la cabecera `x-replica` para que veas quién atendió.

## Configuración y secretos: *ConfigMaps*, *Secrets* y un gestor de secretos con rotación

La misma imagen corre en `desarrollo`, `pruebas`, `preproduccion` y `produccion`. Lo que cambia entre ambientes no va dentro de la imagen: va en la configuración que se le entrega al arrancar. Es el factor III, «Configuración», de *The Twelve-Factor App*: guardar la configuración en el entorno.

Un **ConfigMap** guarda configuración que no es secreta, en pares de clave y valor, hasta 1 MiB. El Deployment la entrega al contenedor como variables de entorno (`envFrom`) o como archivos montados. Cuidado con un detalle: las variables de entorno se leen al arrancar. Si cambias el ConfigMap, los pods que ya corren no se enteran hasta que se reinician, por ejemplo con `kubectl rollout restart deployment/pedidos -n tienda`. Los archivos montados, en cambio, se actualizan solos al rato.

Un **Secret** tiene la misma forma y está pensado para contraseñas, tokens y certificados. Pero hay que saber lo que no hace. Sus valores van en **base64**, que es una codificación, no un cifrado: cualquiera la deshace. La documentación de Kubernetes lo dice sin rodeos: por omisión, los Secrets quedan sin cifrar en etcd, y quien puede crear un pod en un espacio de nombres puede leer todos los Secrets de ese espacio. Para usarlos bien recomienda, como mínimo:

1. activar el **cifrado en reposo** (*encryption at rest*) de los Secrets;
2. dar permisos de mínimo privilegio con **RBAC** (*Role-Based Access Control*, control de acceso basado en roles);
3. entregar cada secreto solo a los contenedores que lo usan;
4. considerar un almacén de secretos externo.

El Secret de ejemplo del proyecto (`manifiestos/extra/secret-ejemplo.yaml`) lleva un valor obviamente falso, `secreto-de-ejemplo-no-usar-en-produccion`. Un Secret de verdad nunca se guarda en el repositorio.

En producción, el secreto vive en un **gestor de secretos** (*secrets manager*): HashiCorp Vault, AWS Secrets Manager, Google Secret Manager o Azure Key Vault, por ejemplo. El gestor guarda las versiones, registra quién leyó qué y puede **rotar** (*rotate*) la clave: crear una nueva cada cierto tiempo y retirar la anterior. Para que el clúster se entere, un operador como **External Secrets Operator** lee el gestor y escribe el Secret de Kubernetes, y lo vuelve a leer cada cierto tiempo (`refreshInterval`). El **Secrets Store CSI Driver** hace algo parecido, montando el secreto como archivo.

```
apiVersion: external-secrets.io/v1
kind: ExternalSecret
metadata:
  name: pedidos-secretos
  namespace: tienda
spec:
  refreshInterval: 1h            # vuelve a leer el gestor cada hora
  secretStoreRef:
    kind: SecretStore
    name: gestor-de-secretos
  target:
    name: pedidos-secretos       # el Secret de Kubernetes que crea y mantiene
  data:
    - secretKey: BASE_DATOS_URL
      remoteRef:
        key: tienda/pedidos/base-de-datos
        property: url
```

*Diagrama: **Una rotación de la clave de la base de datos, sin cortar el servicio.** Cinco participantes: el gestor de secretos, la base de datos, External Secrets Operator, el Secret `pedidos-secretos` y los pods de `pedidos`. ① El gestor crea la clave nueva y la da de alta en la base; la vieja sigue valiendo. ② En su próxima lectura (cada hora), el operador trae la versión nueva. ③ El operador actualiza el Secret. ④ Un reinicio gradual (`kubectl rollout restart`) crea pods que leen la clave nueva al arrancar; los viejos siguen con la anterior hasta que terminan. ⑤ Cuando no queda ningún pod con la vieja, el gestor la revoca en la base. A la derecha, una barra: «las dos claves valen a la vez» entre ① y ⑤.* ([ver el diagrama](https://aaramirez.github.io/devops/05-kubernetes.html#05-diagrama-5))

La clave de una rotación sin cortes está en el diagrama: durante un rato valen las dos claves. Si el gestor revocara la vieja antes de que todos los pods tengan la nueva, los pods viejos fallarían. Cómo funcionan el cifrado y las claves por dentro es tema de [«Criptografía»](https://aaramirez.github.io/criptografia/temario.html).

## Pruebas de vida y de disponibilidad (*probes*)

Que el proceso exista no quiere decir que funcione: puede estar arrancando o trabado, vivo pero sin responder. Kubernetes lo averigua con **sondas** (*probes*): el kubelet le hace una pregunta al contenedor cada cierto tiempo, por ejemplo un `GET` HTTP, y cuenta como éxito cualquier respuesta entre 200 y 399.

> **Imagínalo así.** En un restaurante, el jefe de sala hace dos preguntas distintas. A un mesero que no se mueve le pregunta «¿estás bien?»: si no contesta, hay que reemplazarlo. A uno que está ocupado le pregunta «¿puedes tomar una mesa más?»: si dice que no, no se le asignan mesas nuevas, pero nadie lo manda a casa.

Hay tres sondas, y cada una tiene su consecuencia:

- **De inicio** (*startupProbe*): mientras no tiene éxito, no corren las otras dos. Sirve para servicios que tardan en arrancar. Si se agota, el kubelet mata el contenedor.
- **De vida** (*livenessProbe*): «¿estás bien?». Si falla más veces seguidas que su `failureThreshold` (3 por omisión), el kubelet **reinicia el contenedor**.
- **De disponibilidad** (*readinessProbe*): «¿puedes atender?». Corre durante toda la vida del pod. Si falla, el pod **sale de las EndpointSlices** de sus Services y deja de recibir tráfico, pero no se reinicia.

El servicio de pedidos se escribió para esto. `/salud/vida` responde 200 si el proceso responde. `/salud/lista` responde 200 solo si puede atender, y 503 mientras arranca (la variable `ARRANQUE_MS` simula un arranque lento) o mientras se apaga.

```
startupProbe:                # hasta 60 s para arrancar
  httpGet: { path: /salud/vida, port: http }
  periodSeconds: 2
  failureThreshold: 30
livenessProbe:               # 3 fallos seguidos: reiniciar
  httpGet: { path: /salud/vida, port: http }
  periodSeconds: 10
readinessProbe:              # si falla, sale del Service
  httpGet: { path: /salud/lista, port: http }
  periodSeconds: 5
```

El error más común es poner en la prueba de vida algo ajeno al contenedor, como «¿responde la base de datos?». Si la base se pone lenta, el kubelet reinicia todas las réplicas a la vez, y reiniciar no arregla nada. La prueba de vida pregunta solo por el propio proceso.

Las sondas también hacen posible un **apagado ordenado** (*graceful shutdown*). Cuando Kubernetes termina un pod (porque sobra, por una actualización o porque se vacía el nodo), lo saca de los endpoints y manda la señal **SIGTERM** al proceso principal de cada contenedor. El proceso tiene un plazo de gracia, 30 segundos por omisión (`terminationGracePeriodSeconds`), para terminar lo que atiende y salir. Si no sale, recibe **SIGKILL**, que no se puede atrapar. El servicio de pedidos, al recibir SIGTERM, deja de estar listo, termina lo que atiende y sale con código 0.

*Diagrama: **La vida de un pod de `pedidos`, de punta a punta.** Participantes arriba: el kubelet, el contenedor, el Service (sus EndpointSlices) y un cliente. Fase de arranque: ① el kubelet arranca el contenedor; ② sondas de inicio a `/salud/vida` cada 2 s hasta el primer 200; ③ `/salud/lista` responde 503 mientras arranca; ④ cuando responde 200, el pod entra a los endpoints y ⑤ el cliente recibe respuestas. Fase de vida: ⑥ `/salud/vida` cada 10 s (tres fallos seguidos: reinicio). Fase de apagado: ⑦ el pod sale de los endpoints y el kubelet manda SIGTERM; ⑧ `/salud/lista` pasa a 503, el servicio termina lo que atiende y ⑨ sale con código 0; si pasan 30 s, SIGKILL. A la derecha, las tres fases con sus sondas.* ([ver el diagrama](https://aaramirez.github.io/devops/05-kubernetes.html#05-diagrama-6))

Un detalle si usas Windows: allí no existen las señales de POSIX, y `kill()` de Node termina el proceso «de forma forzada y abrupta», según su documentación. Por eso el orquestador del capítulo, en Windows, saca la réplica del Service, espera a que no le queden peticiones en curso y solo entonces la corta. En macOS y Linux le manda SIGTERM y, si no sale en 5 segundos, SIGKILL, como un clúster.

Si un contenedor se cae una y otra vez, el kubelet lo reinicia con esperas que se duplican: 10 s, 20 s, 40 s, hasta un tope de 5 minutos, y la cuenta vuelve a cero después de 10 minutos sin fallas. Ese estado se ve en `kubectl get pods` como `CrashLoopBackOff`.

### Práctica (en la terminal): Una actualización gradual con tráfico pasando

Vas a cambiar la versión de las tres réplicas de 1.4.0 a 1.5.0 mientras llegan 20 peticiones por segundo, y a contar cuántas fallan. Con el orquestador de la práctica anterior corriendo (si lo detuviste, arráncalo otra vez con `node cap05_kubernetes/orquestador.mjs`), en otra terminal, desde `pedidos-devops`:

```
node cap05_kubernetes/carga.mjs 20 30
```

1. Mientras corre la carga, abre `cap05_kubernetes/deseado.json`, cambia `"version": "1.4.0"` por `"1.5.0"` y guarda.
2. Mira en la terminal del orquestador el orden: qué se crea, cuándo entra al Service y cuándo sale una réplica vieja.
3. Mira en la terminal de la carga las columnas «con error» y «sin respuesta».
4. Al final, `node cap05_kubernetes/ver.mjs`. Deja otra vez `"version": "1.4.0"` en el archivo y detén el orquestador con Ctrl+C.

**Qué observar:** el orquestador crea una réplica de la 1.5.0 (`deseadas 3 · vivas 4 · listas 3 · con la versión vieja 3`) y solo cuando pasa `/salud/lista` termina una vieja: `terminar pedidos-… (versión vieja): sale del Service`. Repite tres veces sin bajar de 3 listas: es `maxSurge: 1` con `maxUnavailable: 0`. En Windows anota `en Windows no hay SIGTERM, se corta el proceso`; en macOS y Linux, `recibió SIGTERM`. La carga imprime `con error 0 sin respuesta 0` en cada segundo (en la máquina donde se probó, 600 peticiones sin una falla). Si cambias `"maxUnavailable": 0` por `1` y `"maxSurge": 1` por `0` y repites, nunca hay más de 3 réplicas, pero durante el cambio solo 2 atienden.

## Escalado horizontal automático

Tres réplicas alcanzan un martes. El viernes de ofertas, no. Agregar réplicas iguales es **escalar horizontalmente** (*horizontal scaling*); darle más CPU o memoria a cada una es escalar verticalmente. Kubernetes hace lo primero de forma automática con el **HorizontalPodAutoscaler** (HPA).

> **Imagínalo así.** En el supermercado, cuando la fila de cada caja pasa de cierto largo, el encargado abre otra caja; cuando las cajas quedan vacías un buen rato, las va cerrando. No cierra una caja apenas se vacía, porque en cinco minutos puede llegar otra ola de clientes y tendría que volver a abrirla.

El HPA es otro bucle de control. Cada 15 segundos (por omisión) mide una **métrica** de los pods, la compara con un objetivo y calcula cuántas réplicas hacen falta con una fórmula sencilla:

```
réplicas deseadas = techo( réplicas actuales × métrica actual ÷ métrica objetivo )
```

El HPA de pedidos (`manifiestos/base/hpa.yaml`, con `apiVersion: autoscaling/v2`) mantiene entre 3 y 10 réplicas y apunta a que el uso de CPU promedio quede en el 70 % de lo que cada pod **pidió** (`requests.cpu: 100m`, una décima de núcleo, en el Deployment). Sin ese pedido, el porcentaje no se puede calcular y el HPA no hace nada. Si las 3 réplicas están al 140 %, la cuenta da techo(3 × 140 ÷ 70) = 6. Tres detalles evitan que el HPA se vuelva loco:

- **Tolerancia**: si el cociente está a menos del 10 % de 1, no cambia nada. Con 4 réplicas al 75 % (75 ÷ 70 = 1,07), se queda en 4.
- **Ventana de estabilización** (*stabilization window*): para bajar, usa la recomendación más alta de los últimos 300 segundos. Para subir no espera.
- **Mínimo y máximo**: nunca menos de 3 ni más de 10, pase lo que pase.

*Diagrama: **El HPA como bucle de control.** A la izquierda, metrics-server recoge el uso de CPU de cada pod desde los kubelets. En el centro, el HPA de `pedidos` hace la cuenta cada 15 s: «3 pods a 140 % de un objetivo de 70 % → techo(3 × 140 / 70) = 6», con dos filtros debajo: «dentro del 10 %: no cambiar» y «para bajar: lo más alto de los últimos 300 s». A la derecha, la flecha «replicas: 6» entra al Deployment, que crea tres pods nuevos. Abajo, una gráfica pequeña de una tarde: la carga sube a las 20:00, las réplicas suben en escalones de 3 a 6, la carga cae y las réplicas bajan solo cinco minutos después.* ([ver el diagrama](https://aaramirez.github.io/devops/05-kubernetes.html#05-diagrama-7))

La métrica puede ser otra: `autoscaling/v2` acepta la memoria, métricas por pod como las peticiones por segundo y métricas externas, como el largo de una cola. Y el HPA cambia la cantidad de pods, no la de nodos: si no caben, quedan pendientes, y para eso existe el **Cluster Autoscaler**, que agrega nodos a la nube y los quita cuando sobran.

> **Laboratorio interactivo: Escalado automático: sube la carga y mira aparecer réplicas**
>
> La carga del servicio de pedidos durante una tarde, en tiempo simulado. Mueve las peticiones por segundo, el objetivo de CPU y la ventana de estabilización, y mira cada decisión del HPA con su cuenta, la CPU promedio contra el objetivo y las réplicas que suben y bajan entre 3 y 10.
>
> Simulación: cada réplica atiende 100 peticiones por segundo con el 100 % de su CPU pedida (`requests.cpu: 100m`), una réplica nueva tarda 30 s en estar lista y cada paso son 15 s, el periodo del HPA. Los números no se midieron en un clúster; las reglas (fórmula, tolerancia del 10 %, ventana para bajar, mínimo 3 y máximo 10) son las de Kubernetes.
>
> Se usa en la página: https://aaramirez.github.io/devops/05-kubernetes.html#05-lab-2

El orquestador del capítulo también escala solo, con la misma fórmula, tolerancia y ventana (`replicasHPA` y `estabilizar` en `reconciliar.mjs`). Como medir la CPU de un proceso hijo cambia entre sistemas, usa una métrica por pod: peticiones por segundo por réplica lista, con objetivo 10. Decide cada 5 segundos y su ventana es de 30, para que se vea en un minuto.

### Práctica (en la terminal): Sube la carga y mira aparecer réplicas

Vas a arrancar el orquestador con escalado automático de 3 a 10 réplicas y a mandarle 60 peticiones por segundo durante 45 segundos. Desde `pedidos-devops`, en una terminal:

```
node cap05_kubernetes/orquestador.mjs cap05_kubernetes/deseado-hpa.json
```

En otra:

```
node cap05_kubernetes/carga.mjs 60 45
node cap05_kubernetes/ver.mjs
```

1. Mira las líneas `escalado automático` del orquestador y haz tú la cuenta con la fórmula.
2. Mira en la carga cómo se reparten las peticiones entre las réplicas.
3. Cuando la carga termine, espera unos 40 segundos mirando el orquestador y corre otra vez `ver.mjs`.
4. Detén el orquestador con Ctrl+C.

**Qué observar:** con 3 réplicas, cada una recibe unas 20 peticiones por segundo, el doble del objetivo. El orquestador sube en uno o dos escalones, porque el promedio de los últimos 10 segundos tarda en llenarse (en la máquina donde se probó, `3 → 4 réplicas (13,2 pet/s por réplica; objetivo 10)` y después `4 → 6`). Con 6, cada una queda en unas 10 (60 ÷ 6), dentro de la tolerancia, y no cambia más; ninguna petición falla. Al terminar la carga anota `pediría 3 …, pero espera la ventana de 30 s para bajar` y, medio minuto después, `6 → 3 réplicas`. Los números exactos cambian en cada corrida.

## Helm y Kustomize

El servicio de pedidos ya tiene seis manifiestos y cuatro ambientes. En preproducción corre la 1.5.0 con 2 réplicas y otro dominio; en producción, la 1.4.0 con 3. Hay dos respuestas, y muchos equipos usan las dos.

> **Imagínalo así.** Para hacer un vestido en varias tallas, una modista puede partir del vestido terminado y anotar los ajustes de cada talla («subir el ruedo 3 cm»), o puede tener un molde con medidas en blanco que llena para cada clienta. El primer camino es Kustomize; el segundo, Helm.

**Kustomize** parte de manifiestos que ya funcionan, la **base**, y les aplica **capas** (*overlays*) por ambiente: cambiar la etiqueta de la imagen, agregar etiquetas, parchar un campo. No hay plantillas ni variables: el resultado es YAML normal. Viene dentro de `kubectl` desde la versión 1.14 (`kubectl apply -k carpeta`). La capa de preproducción del proyecto:

```
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
images:
  - name: registro.tienda.ejemplo.com/plataforma/pedidos
    newTag: "1.5.0"
patches:
  - target: { kind: Deployment, name: pedidos }
    patch: |-
      - op: replace
        path: /spec/replicas
        value: 2
```

**Helm** es el gestor de paquetes de Kubernetes. Un **chart** es una carpeta con plantillas de manifiestos y un archivo `values.yaml` con los valores que cambian. Al instalarlo, Helm llena las plantillas y guarda la instalación como una **release** con número de revisión, a la que se puede volver con `helm rollback`. Muchos productos se publican como charts, que se buscan en Artifact Hub. Helm 4 salió en noviembre de 2025, la primera versión mayor en seis años.

```
# helm/pedidos/templates/deployment.yaml (un pedazo)
image: "{{ .Values.imagen.repositorio }}:{{ .Values.imagen.etiqueta | default .Chart.AppVersion }}"
```

*Diagrama: **Kustomize y Helm, lado a lado.** Dos columnas. Kustomize: una carpeta `base/` con YAML que funciona y dos carpetas `overlays/preproduccion` y `overlays/produccion` con sus cambios («imagen 1.5.0, 2 réplicas»); la flecha `kubectl apply -k` da YAML final. Helm: una carpeta `pedidos/` con `Chart.yaml`, `values.yaml` y `templates/` con huecos `{{ .Values… }}`; la flecha `helm upgrade --install` da una release con revisiones 1, 2 y 3. Debajo, una fila por criterio: «cómo varía» (parches frente a plantillas), «qué hay que aprender» (YAML frente a plantillas de Go), «compartir con otros» (poco frente a muchos charts públicos) y «volver atrás» (Git frente a `helm rollback`).* ([ver el diagrama](https://aaramirez.github.io/devops/05-kubernetes.html#05-diagrama-8))

La regla práctica: Kustomize para los manifiestos propios, que el equipo conoce y quiere leer tal cual; Helm para instalar software de otros, que ya viene empaquetado. Los dos encajan con **GitOps**, en el que un controlador dentro del clúster aplica lo que está en el repositorio, que es tema del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html).

> **En la práctica.** Casi nadie instala Kubernetes «a mano» para producción: se usa el servicio administrado de una nube, que opera el plano de control y lo actualiza. Para aprender en la propia computadora existen kind, minikube o k3s, aunque este curso no los pide. En el día a día, el equipo de plataforma trabaja como Gonzalo: manifiestos en el repositorio, revisados como código; `kubectl get`, `describe` y `logs` para mirar; y `kubectl rollout undo` para volver atrás. Los detalles que más incidentes evitan son los de este capítulo: pedir CPU y memoria en cada contenedor, separar bien las dos sondas y apagarse ordenadamente con SIGTERM.

## Lo que te llevas

**Declarar el estado deseado y dejar que un bucle de control lo mantenga.** Cada controlador observa, compara y actúa sin parar, como un termostato. Un Deployment maneja ReplicaSets, que mantienen pods efímeros identificados por etiquetas, y cambia de versión de a poco según `maxSurge` y `maxUnavailable`. Un Service da un nombre estable delante de los pods listos, y un Ingress (o la Gateway API) trae el tráfico de afuera. La configuración va en ConfigMaps; los secretos, en Secrets que no están cifrados por omisión y que en producción vienen de un gestor que los rota. La prueba de vida decide si se reinicia un contenedor y la de disponibilidad si recibe tráfico; SIGTERM y un plazo de gracia permiten apagarse sin cortar peticiones. El HPA calcula las réplicas con una fórmula, una tolerancia y una ventana para bajar, y Kustomize y Helm evitan copiar los manifiestos en cada ambiente. El capítulo siguiente lleva la 1.5.0 a producción por etapas.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre pedir «arranca un contenedor en el servidor 2» y entregar un manifiesto con `replicas: 3`?**
  Respuesta: La primera es imperativa: dice un paso y, si el contenedor se cae, nadie lo repone. La segunda es declarativa: un bucle de control compara el resultado pedido con lo que hay y corrige la diferencia.
- **Un pod de `pedidos` falla su prueba de disponibilidad. ¿Lo reinicia Kubernetes?**
  Respuesta: No. Lo saca de las EndpointSlices de sus Services y deja de mandarle tráfico. El reinicio lo provoca la prueba de vida.
- **Con `maxSurge: 1` y `maxUnavailable: 0` y 3 réplicas, ¿cuántos pods puede haber durante una actualización y cuántos listos como mínimo?**
  Respuesta: Hasta 4 pods y nunca menos de 3 listos: primero nace uno nuevo, y solo cuando está listo se termina uno viejo.
- **Un HPA con objetivo de 70 % de CPU ve 4 réplicas al 105 %. ¿Cuántas pide? ¿Y si estuvieran al 75 %?**
  Respuesta: Techo(4 × 105 ÷ 70) = 6. Al 75 %, el cociente es 1,07, dentro de la tolerancia del 10 %, y se queda en 4.
- **¿Un Secret de Kubernetes está cifrado?**
  Respuesta: Por omisión, no: sus valores van en base64, que es una codificación, y quedan sin cifrar en etcd. Hay que activar el cifrado en reposo, limitar el acceso con RBAC o traerlos de un gestor de secretos.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Raft y por qué se recomienda que etcd tenga un número impar de miembros?
   Pista: busca «etcd cluster size quorum».
2. ¿Qué es un PodDisruptionBudget y en qué se diferencia de `maxUnavailable` del Deployment?
   Pista: busca «Kubernetes voluntary and involuntary disruptions».
3. ¿Cómo recibe cada pod su propia dirección IP? ¿Qué es un complemento de red CNI?
   Pista: busca «Kubernetes network model CNI».
4. ¿Qué son los recursos personalizados (CRD) y los operadores, como el que crea el tipo `ExternalSecret`?
   Pista: busca «Kubernetes custom resources operator pattern».
5. ¿Qué son las clases de calidad de servicio de un pod (Guaranteed, Burstable y BestEffort) y cuál se desaloja primero cuando falta memoria?
   Pista: busca «Kubernetes pod quality of service classes».

## Para saber más

### Para saber más

- [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/) · el plano de control y los nodos en la documentación oficial, en inglés
- [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · ReplicaSets, actualizaciones graduales y reversión, en inglés
- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/) · las tres sondas con ejemplos, en inglés
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/) · la fórmula, la tolerancia y la ventana de estabilización, en inglés
- [Large-scale cluster management at Google with Borg](https://research.google/pubs/large-scale-cluster-management-at-google-with-borg/) · el artículo de 2015 sobre el antecesor de Kubernetes, en inglés
- [Helm Docs](https://helm.sh/docs/) · charts, valores y releases, en inglés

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

---

# Infraestructura como código

*El servidor de producción de la API de pedidos se armó a mano hace años y nadie se atreve a reiniciarlo. Gonzalo Zambrano quiere lo contrario: que cada máquina, cada archivo de configuración y cada base de datos estén escritos en archivos que se versionan con Git, se revisan en un pull request y se aplican con un comando que primero muestra qué va a cambiar. Este capítulo recorre la diferencia entre servidores mascota y servidores ganado, lo declarativo frente a lo imperativo, cómo trabajan Terraform y OpenTofu con sus proveedores, sus recursos y su estado, el plan y la aplicación de un cambio, los módulos, el estado remoto con sus bloqueos, la deriva que deja un cambio hecho a mano y las otras herramientas del mercado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html.

## Servidores mascota y servidores ganado

Cuando Gonzalo Zambrano llegó a Tienda Ejemplo como ingeniero de plataforma, la API de pedidos corría en un servidor que se llamaba `pedidos-prod-01`. Alguien lo había creado desde la consola web del proveedor, le había instalado Node con unos comandos que nadie anotó y le había ido cambiando cosas durante años: un parche de urgencia un viernes, una variable de entorno para una prueba, un límite de archivos abiertos que alguna vez hizo falta. Funcionaba. Pero nadie sabía rearmarlo, y la regla no escrita del equipo era «no lo reinicies».

En los capítulos anteriores, el servicio de Diego Paz ya pasa por un pipeline que lo prueba ([capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html)), se empaqueta en una imagen ([capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html)) y corre en un clúster que mantiene sus réplicas vivas ([capítulo 5](https://aaramirez.github.io/devops/05-kubernetes.html)). Falta lo que está debajo: el clúster, la red, la base de datos, el bucket donde se guardan los artefactos. Si eso sigue armándose a mano, todo lo demás descansa sobre un servidor que nadie entiende.

> **Imagínalo así.** A una mascota le pones nombre, la llevas al veterinario cuando se enferma y, si se muere, no hay otra igual. Una granja grande no trata así a su ganado: los animales llevan un número, se cuidan como grupo y, si uno enferma, el rebaño sigue. Un servidor mascota es único y se cura a mano; un servidor ganado es uno de muchos iguales, y si falla se reemplaza por otro sacado del mismo molde.

La comparación de **mascotas y ganado** (*pets vs. cattle*) viene de una charla de Bill Baker sobre cómo escalar SQL Server, y Randy Bias la llevó a la nube hacia 2011 o 2012, según él mismo cuenta. La idea de fondo tiene nombre propio: **infraestructura inmutable** (*immutable infrastructure*), la práctica de no modificar un servidor que ya corre. Para cambiar algo, se crea uno nuevo desde una receta, se le pasa el tráfico y se retira el viejo. Es lo que Kubernetes hace con los pods en cada despliegue, y lo que este capítulo hace con todo lo demás.

*Diagrama: **Mascotas y ganado.** A la izquierda, `pedidos-prod-01`: encendido desde 2021, configurado con comandos a mano y un parche de urgencia; si se enferma se le cura, y si se pierde nadie sabe rearmarlo. A la derecha, tres servidores con nombres generados, salidos del mismo `main.tf` y de la misma imagen: si uno falla, se destruye y se crea otro igual. Abajo, la regla de la infraestructura inmutable: un cambio crea un servidor nuevo desde el código y retira el viejo.* ([ver el diagrama](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html#07-diagrama-1))

La receta es la **infraestructura como código** (*infrastructure as code*, IaC): describir servidores, redes, bases de datos, permisos y archivos de configuración en archivos de texto que viven en un repositorio de Git. Con eso, la infraestructura gana lo que el código ya tenía: historia (quién cambió qué y cuándo), revisión en un pull request, pruebas en el pipeline y la posibilidad de rearmar un ambiente completo desde cero. El servidor que nadie se atrevía a reiniciar pasa a ser un archivo que cualquiera puede leer.

## Declarativo frente a imperativo

Hay dos maneras de escribir esa receta. La primera es un guion de pasos: crea la carpeta, escribe el archivo, arranca tres réplicas. Es la forma **imperativa** (*imperative*): dice cómo llegar. La segunda describe el resultado: quiero un archivo con este contenido y tres réplicas. Es la forma **declarativa** (*declarative*): dice a dónde llegar, y una herramienta averigua los pasos.

> **Imagínalo así.** Al subir a un taxi puedes dictar cada vuelta («dos cuadras, a la derecha, en el semáforo a la izquierda») o dar la dirección. Si dictas las vueltas y una calle está cerrada, el viaje se rompe. Si das la dirección, el conductor mira dónde está, compara con el destino y busca el camino. Y si ya estás en la puerta, no da ninguna vuelta.

La diferencia se nota la segunda vez. Un guion imperativo que crea una carpeta falla si la carpeta ya existe, y uno que «arranca tres réplicas» deja seis si se corre dos veces. Quien lo escribe tiene que prever cada caso. Una herramienta declarativa compara el estado deseado con el que hay y hace solo la diferencia: la primera vez crea, la segunda no hace nada. Esa propiedad se llama **idempotencia** (*idempotency*): aplicar dos veces lo mismo deja el mismo resultado que aplicarlo una vez. Es la misma idea que [Backend y APIs](https://aaramirez.github.io/backend/16-idempotencia.html) aplica a las peticiones que se reintentan, ahora con servidores.

```
# Imperativo: el autor prevé cada caso
mkdir -p dist/produccion
if ! grep -q "VERSION=1.5.0" dist/produccion/pedidos.env 2>/dev/null; then
  printf 'VERSION=1.5.0\nPUERTO=8000\nREPLICAS=3\n' > dist/produccion/pedidos.env
fi
```

```
# Declarativo: el estado deseado; la herramienta calcula los pasos
resource "local_file" "configuracion" {
  filename = "${path.module}/dist/produccion/pedidos.env"
  content  = "VERSION=1.5.0\nPUERTO=8000\nREPLICAS=3\n"
}
```

*Diagrama: **Imperativo frente a declarativo.** A la izquierda, tres pasos (`mkdir`, escribir el archivo, arrancar tres réplicas): la primera vez funcionan, la segunda fallan o dejan seis réplicas, y si alguien tocó algo el guion no se entera. A la derecha, un bloque `resource` con el contenido deseado y una caja «comparar deseado con real»: la primera vez crea, la segunda dice *No changes* y, si alguien tocó algo, lo vuelve al código. Al pie, quién trabaja de cada forma.* ([ver el diagrama](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html#07-diagrama-2))

Kubernetes, que el [capítulo 5](https://aaramirez.github.io/devops/05-kubernetes.html) mostró, es declarativo: un manifiesto dice «tres réplicas» y el bucle de reconciliación hace que haya tres. OpenTofu y Terraform hacen lo mismo con lo que está fuera del clúster, con una diferencia: no reconcilian solos y todo el tiempo, sino cuando alguien corre el comando. Muchas herramientas declarativas tienen un poco de imperativo adentro (un guion de arranque, un paso previo), y está bien, mientras el resultado se describa como estado.

## Terraform y OpenTofu: proveedores, recursos y estado

**Terraform** es la herramienta de infraestructura como código más usada. HashiCorp la publicó el 28 de julio de 2014 como código abierto, y su primera versión sabía hablar con AWS y con DigitalOcean. Se escribe en **HCL** (*HashiCorp Configuration Language*, lenguaje de configuración de HashiCorp), un formato de bloques y atributos pensado para que lo lea una persona. **OpenTofu** es una bifurcación (*fork*) de Terraform que mantiene la Linux Foundation: usa el mismo lenguaje, los mismos proveedores y el mismo formato de estado, y su comando es `tofu` en lugar de `terraform`. En este curso usamos OpenTofu, y lo que se dice vale para los dos salvo donde se aclara.

### La licencia: por qué hay dos

Hasta agosto de 2023, Terraform se publicaba con la **licencia pública de Mozilla 2.0** (*Mozilla Public License*, MPL 2.0), una licencia de código abierto. El 10 de agosto de 2023, HashiCorp anunció que sus productos pasaban, en las versiones siguientes, a la **licencia de fuente comercial** (*Business Source License*, BSL o BUSL 1.1), que deja leer y usar el código pero restringe ofrecerlo en productos que compitan con los de HashiCorp; las versiones ya publicadas siguieron bajo MPL. Un grupo de empresas y personas publicó un manifiesto y bifurcó la última versión con MPL bajo el nombre OpenTF. El 20 de septiembre de 2023 la Linux Foundation anunció el proyecto con su nombre definitivo, OpenTofu, y el 10 de enero de 2024 salió **OpenTofu 1.6.0**, su primera versión estable, con licencia MPL 2.0. Desde entonces los dos proyectos avanzan por separado: OpenTofu 1.7, en abril de 2024, agregó el cifrado del estado, que Terraform no trae. Para la mayoría de los equipos la diferencia práctica es la licencia y quién gobierna el proyecto; para quien construye un producto sobre la herramienta, la licencia decide.

### Las tres piezas

**Proveedores** (*providers*). OpenTofu no sabe crear nada por sí solo. Cada proveedor es un programa aparte que traduce los recursos a llamadas a una API: `hashicorp/aws` habla con AWS; `hashicorp/google`, con Google Cloud; `hashicorp/azurerm`, con Azure; `hashicorp/kubernetes`, con un clúster. Hay miles en los registros públicos (el de OpenTofu está en `registry.opentofu.org`). `tofu init` descarga los que pide la configuración y anota sus versiones exactas en `.terraform.lock.hcl`, que también se versiona.

**Recursos** (*resources*). Cada bloque `resource "tipo" "nombre"` describe un objeto: una máquina, un bucket, un registro de DNS. La pareja `tipo.nombre` es su **dirección** (*address*): `local_file.configuracion`. Un recurso puede usar atributos de otro (`random_pet.sufijo.id`), y con eso OpenTofu arma el orden: primero lo que otros necesitan.

**Estado** (*state*). Después de crear algo, OpenTofu anota en un archivo JSON, `terraform.tfstate`, qué creó y con qué identificador real: el id de la máquina, el nombre del bucket. El estado es el puente entre el código y el mundo. Sin él, OpenTofu no sabría que el bucket `pedidos-artefactos-proper-quokka` es suyo, ni si debe crearlo o ya existe.

*Diagrama: **El código, el estado y el mundo real.** A la izquierda, el código en Git (lo que se quiere). Al centro, OpenTofu con sus proveedores `local`, `random` y los de cada nube. Arriba a la derecha, el estado, con lo que OpenTofu cree que existe; abajo, el mundo real. Las flechas azules numeran el trabajo: ① leer el código, ② leer el estado, ③ refrescarlo contra el mundo real, ④ cambiar el mundo real y ⑤ guardar el estado nuevo. Una flecha naranja punteada entra directo al mundo real: un cambio a mano, la deriva.* ([ver el diagrama](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html#07-diagrama-3))

El proyecto del curso trae una configuración que funciona sin nube y sin cuenta, en `cap07_infraestructura_como_codigo/infra/`. Usa tres recursos que hacen de los reales: `random_pet` inventa un nombre único, como el de un bucket; `local_file` escribe el archivo de configuración que leería el servicio, con las mismas variables `VERSION` y `PUERTO` del [servidor del curso](https://aaramirez.github.io/devops/01-que-es-devops.html); y `terraform_data`, que viene incluido, guarda en el estado la versión y las réplicas del despliegue.

```
resource "random_pet" "sufijo" {
  length = 2
}

resource "local_file" "configuracion" {
  filename        = "${path.module}/dist/${var.ambiente}/pedidos.env"
  file_permission = "0644"
  content         = "VERSION=${var.version_servicio}\nPUERTO=8000\nREPLICAS=${var.replicas}\nARTEFACTOS=pedidos-artefactos-${random_pet.sufijo.id}\n"
}

resource "terraform_data" "despliegue" {
  input = {
    servicio = "pedidos"
    version  = var.version_servicio
    replicas = var.replicas
  }
  triggers_replace = [var.ambiente]
}
```

Las variables están en `variables.tf`, con sus valores por omisión (`produccion`, `1.4.0`, 3 réplicas) y una validación: las réplicas van de 3 a 10, el rango del escalado automático. La variable se llama `version_servicio` porque `version` a secas es un nombre reservado del lenguaje. Junto a `infra/` está un **simulador del plan** escrito en Node, `simulador.mjs`, para quien no tiene OpenTofu: lee esos mismos archivos `.tf` (un subconjunto de HCL), guarda un estado con la forma del de OpenTofu en `infra/dist/simulador.tfstate.json` y escribe los archivos de verdad. La salida imita la de `tofu plan`, simplificada.

## `plan` y `apply`: ver el cambio antes de hacerlo

El trabajo con OpenTofu tiene dos tiempos. `tofu plan` lee el código y el estado, pregunta a cada proveedor cómo están los recursos de verdad (eso es **refrescar**, *refresh*) y muestra la diferencia, sin cambiar nada. `tofu apply` calcula el mismo plan, lo muestra, pide que escribas `yes` y lo ejecuta. El plan se puede correr cuantas veces se quiera, y en un equipo se corre en el pipeline de cada pull request para que quien revisa vea qué va a pasar en la infraestructura, no solo qué líneas cambiaron.

*Diagrama: **El plan y la aplicación de la 1.5.0.** Cinco participantes: Gonzalo, OpenTofu, el estado, el proveedor y el mundo real. ① Gonzalo corre `tofu plan -var version_servicio=1.5.0`. ② OpenTofu lee los `.tf` y las variables. ③ Lee el estado (serial 1). ④ Refresca: el proveedor lee cada recurso. ⑤ Muestra el plan: el archivo se reemplaza y el despliegue cambia en el lugar. ⑥ Gonzalo revisa y escribe `yes`. ⑦ El proveedor borra y crea el archivo y actualiza el despliegue, en orden de dependencias. ⑧ OpenTofu guarda el estado con el serial 2. A la derecha, dos fases: el plan solo lee; el apply cambia.* ([ver el diagrama](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html#07-diagrama-4))

El plan marca cada recurso con un símbolo, y leerlos bien es la mitad del oficio:

- `+` **crear** (*create*): el recurso no está en el estado.
- `~` **cambiar en el lugar** (*update in-place*): el proveedor sabe modificarlo sin destruirlo, y su id se conserva.
- `-` **destruir** (*destroy*): está en el estado y ya no en el código.
- `-/+` **reemplazar** (*replace*): cambió un atributo que el proveedor no sabe modificar, marcado con `# forces replacement`. Se destruye y se crea de nuevo, con otro id.

Con la 1.5.0 aparecen dos de esos símbolos. El contenido del archivo cambia, y el proveedor `local` no edita archivos: los reemplaza. El `input` de `terraform_data` también cambia, pero ese recurso sí se actualiza en el lugar. Esta es la parte central de la salida real del simulador, con los id recortados:

```
  # local_file.configuracion must be replaced
-/+ resource "local_file" "configuracion" {
      ~ content              = <<-EOT
          - VERSION=1.4.0
          + VERSION=1.5.0
            PUERTO=8000
            REPLICAS=3
            ARTEFACTOS=pedidos-artefactos-proper-quokka
        EOT # forces replacement
        filename             = "./dist/produccion/pedidos.env"
      ~ id                   = "8f3b…" -> (known after apply)
        # (2 unchanged attributes hidden)
    }

  # terraform_data.despliegue will be updated in-place
  ~ resource "terraform_data" "despliegue" {
        id               = "a2c9…"
      ~ input            = { replicas = 3, servicio = "pedidos", version = "1.4.0" } -> { replicas = 3, servicio = "pedidos", version = "1.5.0" }
      ~ output           = { replicas = 3, servicio = "pedidos", version = "1.4.0" } -> (known after apply)
        # (1 unchanged attribute hidden)
    }

Plan: 1 to add, 1 to change, 1 to destroy.
```

`(known after apply)` quiere decir que el valor no se sabe hasta crear el recurso: el id nuevo del archivo, por ejemplo. Un reemplazo, además, arrastra a quien depende de él: si cambias `length` de `random_pet`, su nombre pasa a ser desconocido, y el archivo que lo usa en su contenido también debe reemplazarse. En un archivo de prueba no importa; en la nube, un `-/+` sobre una base de datos es perder sus datos, y por eso las líneas `-/+` y `-` se leen dos veces. OpenTofu ofrece un seguro para esos casos, `lifecycle { prevent_destroy = true }`, que hace fallar cualquier plan que destruya el recurso.

### Práctica (en la terminal): El primer plan y la versión 1.5.0, con el simulador

Vas a correr el simulador sobre `infra/`: el primer plan, la aplicación y el plan de la 1.5.0. Necesitas Node 22.18 o más nuevo; el proyecto no lleva `npm install` ni pide OpenTofu. Si ya tienes el proyecto descomprimido, empieza en el `cd`.

```
# Windows (PowerShell)
curl.exe -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
tar -xf pedidos-devops.zip
cd pedidos-devops
node cap07_infraestructura_como_codigo/simulador.mjs plan
node cap07_infraestructura_como_codigo/simulador.mjs apply -auto-approve
Get-Content cap07_infraestructura_como_codigo/infra/dist/produccion/pedidos.env
node cap07_infraestructura_como_codigo/simulador.mjs plan
node cap07_infraestructura_como_codigo/simulador.mjs plan -var version_servicio=1.5.0
node cap07_infraestructura_como_codigo/simulador.mjs plan -var replicas=12

# macOS y Linux
curl -L -o pedidos-devops.zip https://aaramirez.github.io/devops/pedidos-devops.zip
unzip pedidos-devops.zip
cd pedidos-devops
node cap07_infraestructura_como_codigo/simulador.mjs plan
node cap07_infraestructura_como_codigo/simulador.mjs apply -auto-approve
cat cap07_infraestructura_como_codigo/infra/dist/produccion/pedidos.env
node cap07_infraestructura_como_codigo/simulador.mjs plan
node cap07_infraestructura_como_codigo/simulador.mjs plan -var version_servicio=1.5.0
node cap07_infraestructura_como_codigo/simulador.mjs plan -var replicas=12
```

1. En el primer plan, cuenta los `+` y busca qué valores salen como `(known after apply)`.
2. Después del `apply`, mira el archivo y el nombre que eligió `random_pet`.
3. Compara el plan sin cambios con el de la 1.5.0: qué recurso se reemplaza, cuál cambia en el lugar y por qué.
4. Lee el error de `-var replicas=12`.

**Qué observar:** el primer plan termina en `Plan: 3 to add, 0 to change, 0 to destroy.`, con el contenido del archivo y el nombre del bucket en `(known after apply)`, porque dependen de un nombre que todavía no existe. El `apply` imprime `Apply complete! Resources: 3 added, 0 changed, 0 destroyed.` y el archivo tiene `VERSION=1.4.0`, `REPLICAS=3` y `ARTEFACTOS=pedidos-artefactos-` seguido de dos palabras (el nombre cambia en cada corrida). El segundo plan dice `No changes. Your infrastructure matches the configuration.`: eso es la idempotencia. El de la 1.5.0 muestra `-/+` en el archivo, con la línea de `VERSION` marcada, `~` en el despliegue y `Plan: 1 to add, 1 to change, 1 to destroy.`. El último termina con `Las réplicas van de 3 a 10.`: la validación detiene el plan antes de calcularlo. No apliques la 1.5.0 todavía: la práctica de la deriva parte de la 1.4.0.

> **Laboratorio interactivo: El plan y la aplicación de un cambio: edita la configuración y mira qué recursos se crean, cambian o destruyen**
>
> Parte de la 1.4.0 aplicada. Cambia la versión, las réplicas, el ambiente o las palabras del nombre de `random_pet`, o borra el bloque del despliegue, y mira el plan: qué lleva `+`, `~`, `-` o `-/+`, y el resumen. Toca «tofu apply» para aplicarlo y ver cómo cambia el estado, y vuelve a mirar el plan: sin cambios en el código, ya no hay nada que hacer.
>
> Simulado, con las reglas de `plan.mjs` y la configuración de `infra/`. El estado inicial es el de la práctica: la 1.4.0 aplicada, con el nombre `proper-quokka`.
>
> Se usa en la página: https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html#07-lab-1

## Módulos reutilizables

Tienda Ejemplo tiene cuatro ambientes: `desarrollo`, `pruebas`, `preproduccion` y `produccion`. Copiar `infra/` cuatro veces funcionaría una semana; a la segunda corrección, alguna copia quedaría atrás. La salida es un **módulo** (*module*): una carpeta con archivos `.tf` que recibe variables y devuelve salidas, como una función recibe parámetros y devuelve un valor. La configuración que corres, la carpeta donde ejecutas `tofu`, es el **módulo raíz** (*root module*); los que llama son módulos hijos.

El proyecto trae los dos lados. `modulos/ambiente/` tiene los mismos tres recursos de `infra/`, con el nombre del ambiente como prefijo de `random_pet`. `ambientes/main.tf` lo llama una vez por ambiente con `for_each` sobre un mapa:

```
locals {
  ambientes = {
    desarrollo    = { version = "1.5.0", replicas = 1 }
    pruebas       = { version = "1.5.0", replicas = 1 }
    preproduccion = { version = "1.5.0", replicas = 2 }
    produccion    = { version = "1.4.0", replicas = 3 }
  }
}

module "ambiente" {
  source   = "../modulos/ambiente"
  for_each = local.ambientes

  nombre           = each.key
  version_servicio = each.value.version
  replicas         = each.value.replicas
  carpeta          = "${path.module}/dist"
}
```

Cada copia tiene su dirección, `module.ambiente["produccion"].local_file.configuracion`, y su parte del estado. Arreglar el módulo arregla los cuatro ambientes en el próximo plan, y el plan dice exactamente en cuáles cambia algo. El simulador del capítulo no entiende módulos ni `for_each`: esta carpeta se corre con OpenTofu.

*Diagrama: **Un módulo para los cuatro ambientes.** Arriba, el bloque `module "ambiente"` del módulo raíz con `for_each = local.ambientes`. Abajo, cuatro copias del módulo: desarrollo y pruebas con la 1.5.0 y 1 réplica, preproduccion con la 1.5.0 y 2, produccion con la 1.4.0 y 3. Cada copia tiene sus tres recursos (`random_pet`, `local_file` y `terraform_data`) y sus salidas, `archivo` y `bucket`.* ([ver el diagrama](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html#07-diagrama-5))

Los módulos se comparten. Un `source` puede ser una carpeta local, un repositorio de Git con una etiqueta (`git::https://git.tienda.ejemplo.com/plataforma/modulos.git//ambiente?ref=v2.1.0`) o un registro público, donde hay módulos mantenidos para armar una red o un clúster en cada nube. La regla de siempre: un módulo compartido se fija a una versión, igual que una dependencia, y sube de versión con un pull request. Un buen módulo es pequeño y tiene opiniones: pide solo lo que cambia entre usos y decide lo demás, como el cifrado o las etiquetas obligatorias. Así, la ingeniería de plataforma del [capítulo 1](https://aaramirez.github.io/devops/01-que-es-devops.html) se vuelve concreta: el equipo de Gonzalo publica módulos, y quien necesita un ambiente nuevo escribe un bloque de diez líneas.

## El estado remoto y los bloqueos

Mientras Gonzalo trabaja solo, el estado puede vivir en su disco. El día que Diego también aplica cambios, aparecen tres problemas. El estado de Gonzalo no está en la máquina de Diego, así que el plan de Diego cree que no existe nada y propone crearlo todo otra vez. Si los dos aplican a la vez, uno escribe su estado encima del otro. Y el estado guarda en texto plano todo lo que los proveedores devuelven, a veces contraseñas de bases de datos: un archivo así no va en un portátil ni en Git.

La solución es el **estado remoto** (*remote state*): un **backend** guarda el estado en un lugar compartido. En AWS se usa un bucket de S3; en Google Cloud, uno de Cloud Storage (`gcs`); en Azure, un contenedor de Blob Storage (`azurerm`); y hay backends para Kubernetes, PostgreSQL o un servidor HTTP, además de los servicios administrados como HCP Terraform. El proyecto trae uno para leer, `remoto/backend.tf`, que pide una cuenta de AWS y no se corre:

```
terraform {
  backend "s3" {
    bucket       = "tienda-ejemplo-estado-opentofu"
    key          = "pedidos/produccion/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

El segundo problema lo resuelve el **bloqueo del estado** (*state locking*). Antes de una operación que escribe, OpenTofu toma un candado; si ya lo tiene otro, se detiene. Con `use_lockfile`, el backend de S3 crea un archivo `.tflock` junto al estado con una escritura condicional, que falla si el archivo ya existe; antes se usaba una tabla de DynamoDB (`dynamodb_table`), y la documentación de OpenTofu dice que no piensa retirar ninguna de las dos opciones. Los backends de Google Cloud y Azure bloquean con su propio almacenamiento. El tercer problema se ataca con cifrado en el bucket (`encrypt`), permisos estrictos sobre él y, en OpenTofu, el **cifrado del estado** (*state encryption*), que cifra el archivo antes de que salga de la máquina.

*Diagrama: **El estado remoto y su bloqueo.** Tres participantes: Gonzalo, el bucket de S3 con el estado y el `.tflock`, y Diego. ① Gonzalo corre `apply`: el `.tflock` no existía y lo crea; lee el serial 7. ② Diego corre `apply` un momento después: el `.tflock` ya existe y recibe *Error acquiring the state lock*, con el ID y el nombre de quien lo tiene. ③ Gonzalo escribe el serial 8 y borra el `.tflock`. ④ Diego vuelve a correr, toma el bloqueo y lee el serial 8: su plan parte de lo que dejó Gonzalo.* ([ver el diagrama](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html#07-diagrama-6))

El simulador imita el bloqueo del backend local de OpenTofu con un archivo `.lock.info` junto al estado. `node cap07_infraestructura_como_codigo/simulador.mjs bloquear 30` lo toma durante 30 segundos, como un `apply` largo; un `apply` en otra terminal termina así (con tu usuario y tu máquina en `Who`):

```
Error: Error acquiring the state lock

Lock Info:
  ID:        0d01e09e-fd8f-4287-9d13-178903bfb954
  Operation: OperationTypeApply
  Who:       gonzalo@portatil
  Version:   simulador-cap07
```

Si un proceso muere con el candado tomado, el bloqueo queda huérfano y se quita con `tofu force-unlock` y el ID. Ese comando existe para emergencias: quitar el candado de un `apply` que sí está corriendo es justamente el choque que el candado evita. En un equipo maduro casi nadie aplica desde su portátil: el pipeline corre el plan en cada pull request, alguien lo aprueba y el mismo pipeline aplica el plan guardado (`tofu plan -out=plan.bin` y luego `tofu apply plan.bin`), con permisos que las personas no tienen. Ese camino de un cambio por los ambientes es el tema del [capítulo 11](https://aaramirez.github.io/devops/11-cambios-en-produccion.html).

## Deriva (*drift*): cuando alguien cambió algo a mano

Un martes a las dos de la madrugada, la API responde lento y alguien del equipo de guardia entra al servidor y sube `REPLICAS` de 3 a 5 en el archivo de configuración. Resuelve el apuro y se va a dormir. Desde ese momento, el código dice 3, el estado dice 3 y el mundo real dice 5. Esa diferencia entre lo que describe el código y lo que de verdad existe es la **deriva** (*drift*).

> **Imagínalo así.** Es como el plano de una casa. Si alguien tira un muro sin avisar al arquitecto, la casa ya no coincide con el plano, y la próxima reforma hecha sobre el plano puede volver a levantar el muro, o tirar otro que ahora sostiene el techo. El plano solo sirve si toda reforma pasa por él.

La deriva aparece por cambios de urgencia, por clics en la consola «solo para probar», por otra herramienta que toca los mismos recursos o por el propio proveedor (una versión que se actualizó sola). OpenTofu la descubre al refrescar: cada proveedor lee el recurso real y lo compara con el estado. El plan la muestra en una sección aparte, *Objects have changed outside of OpenTofu*, antes de las acciones. Lo que propone depende del proveedor. Una máquina de la nube con otro tipo aparece como `has changed` y el plan la vuelve a su tipo en el lugar. El proveedor `local` es más drástico: compara el SHA-1 del contenido del archivo con el id del estado y, si no coinciden, da el recurso por borrado y lo crea de nuevo.

Frente a la deriva hay tres respuestas, y elegir es una decisión del equipo, no de la herramienta:

1. **Deshacer lo manual**: `tofu apply`. Correcto si el cambio fue un error; peligroso si era un arreglo de urgencia que todavía hace falta.
2. **Aceptarlo en el código**: cambiar el `.tf` para que diga 5, en un pull request que se revisa. Es la salida cuando el cambio manual estaba bien.
3. **Anotarlo en el estado**: `tofu apply -refresh-only` actualiza el estado con lo que hay afuera, sin tocar nada. No acepta el cambio: si el código sigue diciendo 3, el próximo plan vuelve a proponer deshacerlo.

Para no enterarse en el próximo despliegue, la deriva se busca sola. Con `-detailed-exitcode`, `tofu plan` sale con 0 si no hay cambios, 1 si hubo un error y 2 si hay diferencias; un trabajo programado del pipeline lo corre cada noche contra producción y abre un aviso cuando sale 2. Y la mejor prevención es quitar el permiso de cambiar a mano lo que administra el código.

### Práctica (en la terminal): Provoca la deriva y deja que el plan la descubra

Vas a editar a mano el archivo que creó el simulador en la práctica anterior (la 1.4.0 aplicada), como hizo la guardia de las dos de la madrugada, y a mirar el plan, su código de salida y las respuestas posibles. Desde la carpeta `pedidos-devops`:

```
# Windows (PowerShell)
(Get-Content cap07_infraestructura_como_codigo/infra/dist/produccion/pedidos.env) -replace 'REPLICAS=3','REPLICAS=5' | Set-Content cap07_infraestructura_como_codigo/infra/dist/produccion/pedidos.env
node cap07_infraestructura_como_codigo/simulador.mjs plan -detailed-exitcode
echo $LASTEXITCODE
node cap07_infraestructura_como_codigo/simulador.mjs plan -refresh-only
node cap07_infraestructura_como_codigo/simulador.mjs apply -auto-approve
node cap07_infraestructura_como_codigo/simulador.mjs plan -detailed-exitcode
echo $LASTEXITCODE

# macOS y Linux
sed -i.bak 's/REPLICAS=3/REPLICAS=5/' cap07_infraestructura_como_codigo/infra/dist/produccion/pedidos.env
node cap07_infraestructura_como_codigo/simulador.mjs plan -detailed-exitcode
echo $?
node cap07_infraestructura_como_codigo/simulador.mjs plan -refresh-only
node cap07_infraestructura_como_codigo/simulador.mjs apply -auto-approve
node cap07_infraestructura_como_codigo/simulador.mjs plan -detailed-exitcode
echo $?
```

1. En el primer plan, busca la sección de cambios hechos afuera y qué propone hacer con el archivo.
2. Anota los dos códigos de salida.
3. Lee qué dice el plan `-refresh-only` y por qué no propone ninguna acción.
4. Después del `apply`, abre el archivo otra vez.

**Qué observar:** el primer plan empieza con `Note: Objects have changed outside of OpenTofu` y `# local_file.configuracion has been deleted`, aunque el archivo sigue ahí: el proveedor `local` da por borrado un archivo cuyo contenido ya no coincide. Después propone `# local_file.configuracion will be created` con `REPLICAS=3` y `Plan: 1 to add, 0 to change, 0 to destroy.`, y el código de salida es 2. El plan `-refresh-only` muestra la misma nota y termina en `This is a refresh-only plan, so OpenTofu will not take any actions to undo these.`. El `apply` deshace el cambio manual (el archivo vuelve a `REPLICAS=3`) y el último plan sale con 0. Si la guardia tenía razón, la respuesta correcta habría sido aplicar con `-var replicas=5` y fijar ese valor en el código, en un pull request.

> **Laboratorio interactivo: Detecta la deriva: alguien cambió un recurso a mano y el plan lo descubre**
>
> Haz uno o varios cambios a mano: edita el `.env`, cambia el tipo de la máquina en la consola, agrega una etiqueta o borra el bucket. Compara las tres columnas (código, estado y mundo real) y lee el plan. Después elige una respuesta: deshacer con `apply`, anotarlo con `apply -refresh-only` o cambiar el código, y mira qué propone el plan siguiente.
>
> Simulado: el archivo sigue las reglas del proveedor `local` (como la práctica) y la máquina y el bucket las de un proveedor de nube, sin nube de verdad.
>
> Se usa en la página: https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html#07-lab-2

## Otras herramientas: Pulumi, Ansible y CloudFormation

OpenTofu y Terraform no son las únicas formas de escribir infraestructura. Las demás se distinguen por el lenguaje en que se escriben y por cuánto abarcan.

- **AWS CloudFormation** (2011) es el servicio de AWS para lo mismo: plantillas en YAML o JSON que crean **pilas** (*stacks*) de recursos. El estado lo guarda AWS, así que no hay archivo que cuidar, y la **detección de deriva** (*drift detection*) viene incluida; a cambio, solo sirve para AWS. El **AWS CDK** (*Cloud Development Kit*) genera esas plantillas desde TypeScript, Python u otros lenguajes. En Azure, el equivalente es **Bicep**, que compila a plantillas de Azure Resource Manager; en Google Cloud, **Infrastructure Manager** ejecuta configuraciones de Terraform.
- **Pulumi** (2018) es declarativo como OpenTofu, pero se escribe en un lenguaje de programación (TypeScript, Python, Go, C#, Java): un bucle de verdad, funciones y pruebas unitarias en lugar de HCL. También guarda estado y muestra una vista previa antes de aplicar (`pulumi preview` y `pulumi up`). Atrae a equipos de desarrollo; el riesgo es que la infraestructura se vuelva tan ingeniosa como el peor código de la casa.
- **Ansible** (2012) es otra familia: **gestión de la configuración** (*configuration management*). No crea la máquina, sino que entra a máquinas que ya existen (por SSH, sin agente instalado) y deja instalado y configurado lo que dice su receta, el *playbook*, escrito en YAML. Sus módulos son idempotentes. Chef, Puppet y Salt son de la misma familia. En un telco, Ansible configura routers y conmutadores, como cuenta [«Cómo funciona un telco»](https://aaramirez.github.io/telco/30-automatizacion-de-red.html). Con contenedores e infraestructura inmutable, se usa menos para los servidores de una aplicación y más para lo que no se puede reemplazar.
- **Crossplane** lleva la idea al clúster: los recursos de la nube se declaran como objetos de Kubernetes y su controlador los reconcilia todo el tiempo, como hace con los pods.

Una combinación frecuente es OpenTofu o Terraform para la red, el clúster y la base de datos; manifiestos de Kubernetes con GitOps para las aplicaciones ([capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html)); y Ansible para lo que queda fuera de los dos.

> **En la práctica.** Los equipos que adoptan infraestructura como código suelen descubrir que la parte difícil no es escribir el primer `main.tf`, sino lo que ya existía. Un servidor creado a mano se puede **importar** (`import`, un bloque del lenguaje desde Terraform 1.5 y en OpenTofu) para que el estado lo adopte sin recrearlo, y el plan muestra en qué difiere del código hasta que coinciden. El orden habitual es empezar por lo nuevo, importar lo crítico de a poco, quitar los permisos de la consola para lo que ya es código y poner el plan en cada pull request. Herramientas como Checkov, Trivy o tflint revisan los `.tf` en el pipeline (un bucket público, un puerto abierto a todo Internet) antes de que el plan llegue a producción, igual que el [capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html) revisa el código del servicio.

## Lo que te llevas

**Infraestructura inmutable, versionada y revisada como el código.** Un servidor mascota se cura a mano y nadie sabe rearmarlo; el ganado sale de una receta, y si falla se reemplaza. La receta es declarativa: describe el estado deseado y la herramienta calcula los pasos, de modo que aplicarla dos veces no cambia nada. OpenTofu y Terraform comparten lenguaje y formato: proveedores que hablan con cada API, recursos con su dirección y un estado que une el código con el mundo real; los separan la licencia (BSL para Terraform desde agosto de 2023, MPL para OpenTofu) y quién gobierna el proyecto. `plan` muestra la diferencia antes de hacerla, con `+`, `~`, `-` y `-/+`, y `apply` la ejecuta; las líneas de reemplazo y destrucción se leen dos veces. Los módulos repiten una receta en varios ambientes. El estado vive en un backend remoto, cifrado y bloqueado mientras alguien escribe. Y la deriva que deja un cambio a mano se descubre con un plan periódico y se resuelve deshaciendo, aceptando en el código o anotando en el estado, a conciencia. El capítulo siguiente pone esta receta a trabajar donde vive casi toda la infraestructura de hoy: la nube.

## Pruébate

### Pruébate

- **¿Qué hace idempotente a una herramienta declarativa?**
  Respuesta: Compara el estado deseado con el que hay y hace solo la diferencia. Si ya coinciden, no hace nada, así que aplicar dos veces da lo mismo que aplicar una.
- **¿Para qué sirve el estado de OpenTofu?**
  Respuesta: Para saber qué recursos reales son suyos y con qué id. Sin él no podría decidir si debe crear un recurso o si ya existe.
- **En el plan de la 1.5.0, ¿por qué el archivo se reemplaza y el despliegue cambia en el lugar?**
  Respuesta: Porque el proveedor `local` no sabe editar un archivo: un cambio de contenido fuerza el reemplazo (`-/+`). En `terraform_data`, un cambio de `input` se aplica en el lugar (`~`) y el id se conserva.
- **¿Por qué cambiar `length` de `random_pet` también reemplaza el archivo?**
  Respuesta: Porque el contenido del archivo usa el nombre que genera `random_pet`. Al reemplazarlo, el nombre nuevo no se sabe hasta aplicar, y el contenido del archivo cambia.
- **¿Qué problema resuelve el bloqueo del estado?**
  Respuesta: Que dos personas o procesos apliquen a la vez y uno escriba su estado encima del otro. El segundo recibe un error y espera a que el primero termine.
- **Alguien subió las réplicas a 5 a mano y el cambio era correcto. ¿Basta con `tofu apply -refresh-only`?**
  Respuesta: No. Eso solo anota el 5 en el estado; si el código sigue diciendo 3, el próximo plan vuelve a proponer bajarlo. Hay que cambiar el código, con un pull request.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el archivo `.terraform.lock.hcl` y por qué guarda varios hashes por proveedor?
   Pista: busca «dependency lock file h1 zh hashes».
2. ¿Cómo se mueve un recurso a otra dirección sin destruirlo, por ejemplo al pasarlo a un módulo?
   Pista: busca «moved block» en la documentación de OpenTofu.
3. ¿Qué son los *workspaces* de OpenTofu y por qué muchos equipos prefieren una carpeta por ambiente?
   Pista: busca «workspaces vs directories terraform».
4. ¿Cómo hace una escritura condicional de S3 para que solo un cliente cree el archivo de bloqueo?
   Pista: busca «S3 conditional writes If-None-Match».
5. ¿Qué es OpenBao y por qué apareció en 2023, igual que OpenTofu?
   Pista: busca «OpenBao Vault fork Linux Foundation».

## Para saber más

### Para saber más

- [Documentación de OpenTofu: tofu plan](https://opentofu.org/docs/cli/commands/plan/) · los modos de plan (normal, destroy y refresh-only) y sus opciones, en inglés
- [State locking](https://opentofu.org/docs/language/state/locking/) · cómo y cuándo OpenTofu bloquea el estado y qué hace force-unlock, en inglés
- [State and plan encryption](https://opentofu.org/docs/language/state/encryption/) · el cifrado del estado que agregó OpenTofu 1.7, en inglés
- [Manage resource drift](https://developer.hashicorp.com/terraform/tutorials/state/resource-drift) · el tutorial de HashiCorp para descubrir y corregir la deriva, en inglés
- [HashiCorp adopts the Business Source License](https://www.hashicorp.com/en/blog/hashicorp-adopts-business-source-license) · el anuncio del 10 de agosto de 2023, en inglés
- [The History of Pets vs Cattle](https://cloudscaling.com/blog/cloud-computing/the-history-of-pets-vs-cattle/) · Randy Bias cuenta de dónde salió la comparación, en inglés

---

# La nube: cómputo, almacenamiento, redes y costos

*Gonzalo Zambrano tiene la infraestructura de la API de pedidos escrita como código; falta decidir dónde corre y cuánto cuesta. Tres máquinas virtuales, un balanceador, una base PostgreSQL con réplica en otra zona y un bucket para los artefactos suman unos 125 dólares al mes con los precios públicos de AWS de diciembre de 2026, y cada decisión mueve esa cifra. Este capítulo recorre qué es la nube y qué le toca a cada parte, los modelos de servicio desde la máquina virtual hasta la función, el cómputo, el almacenamiento y la red virtual, los permisos con el mínimo privilegio, las regiones y zonas que permiten sobrevivir a la caída de un centro de datos, y los costos con la práctica que los vigila: FinOps.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/08-la-nube.html.

## Qué es la nube: el modelo de responsabilidad compartida

Al terminar el [capítulo 7](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html), Gonzalo Zambrano tiene una receta en archivos `.tf` que sabe crear la infraestructura de la API de pedidos. En la práctica la receta usó archivos locales; en producción, sus recursos serán máquinas, redes y bases de datos de un proveedor de nube. Antes de cambiar `local_file` por `aws_instance`, conviene entender qué se está alquilando y qué sigue siendo trabajo del equipo.

> **Imagínalo así.** Vivir en una casa propia es ocuparte de todo: el techo, las tuberías, la luz y la cerradura. En un departamento alquilado, el edificio y sus instalaciones son del dueño, pero la llave, los muebles y lo que guardas son tuyos. En un hotel, hasta la cama la hacen otros; tú solo traes la maleta, y si la dejas abierta en el lobby, el hotel no responde por ella. La nube ofrece las tres formas, y en ninguna el proveedor cuida tu maleta.

La definición que más se cita es la del **NIST** (*National Institute of Standards and Technology*, el instituto de normas de Estados Unidos), en su publicación SP 800-145 de 2011. Llama **computación en la nube** (*cloud computing*) a un modelo que da acceso por red, cuando se pide, a un conjunto compartido de recursos configurables (redes, servidores, almacenamiento, aplicaciones) que se entregan y se liberan rápido, con poco trabajo de gestión. Le pone cinco características: **autoservicio bajo demanda** (se pide sin hablar con nadie), **acceso amplio por la red**, **recursos compartidos** entre muchos clientes, **elasticidad rápida** (crece y se achica) y **servicio medido** (se paga por lo que se usa).

La pregunta práctica es quién se ocupa de qué. AWS la responde con su **modelo de responsabilidad compartida** (*shared responsibility model*): el proveedor responde por la seguridad **de** la nube (los edificios, el hardware, la red física, la virtualización) y el cliente por la seguridad **en** la nube (lo que instala, cómo configura sus reglas de red, quién tiene permisos y qué hace con sus datos). La frontera se mueve según el servicio: con una máquina virtual de EC2, el sistema operativo y sus parches son del cliente; con S3, el proveedor opera el sistema operativo y el cliente solo ve una API. Google Cloud y Azure publican modelos equivalentes.

*Diagrama: **Quién se ocupa de cada capa.** Ocho capas, del edificio y la energía abajo hasta los datos, las identidades y los permisos arriba, en cinco columnas: tu propio centro de datos, máquinas virtuales, contenedores administrados, PaaS y funciones. Cada celda dice «tú» o «el proveedor». A medida que se avanza a la derecha, el proveedor se queda con más capas (la virtualización, el sistema operativo, el entorno), pero la fila de arriba dice «tú» en todas: los datos, quién entra y con qué permisos son siempre del cliente. Al pie, ejemplos de cada columna en AWS, Google Cloud y Azure.* ([ver el diagrama](https://aaramirez.github.io/devops/08-la-nube.html#08-diagrama-1))

Los incidentes de seguridad en la nube suelen venir de la fila de arriba: un bucket público por error, una clave de acceso en un repositorio, un permiso `*` que nadie revisó.

## IaaS, PaaS, contenedores administrados y serverless

El NIST describe tres **modelos de servicio**. En la **infraestructura como servicio** (*Infrastructure as a Service*, IaaS), el proveedor entrega máquinas virtuales, discos y redes, y el cliente pone el resto. En la **plataforma como servicio** (*Platform as a Service*, PaaS), el cliente entrega su aplicación y la plataforma la corre, la escala y la parchea. En el **software como servicio** (*Software as a Service*, SaaS), el cliente usa una aplicación terminada, como el correo o un CRM. Después de esa definición se popularizaron dos formas intermedias que hoy son las más usadas para un servicio como el de Diego Paz:

- **Contenedores administrados** (*Containers as a Service*, CaaS): el cliente entrega la imagen del [capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html) y el proveedor la corre. Puede ser un Kubernetes administrado (Amazon EKS, Google Kubernetes Engine, Azure Kubernetes Service), donde el proveedor opera el plano de control del [capítulo 5](https://aaramirez.github.io/devops/05-kubernetes.html) y el cliente los nodos y los manifiestos, o contenedores **sin servidor** (*serverless*) como AWS Fargate, Google Cloud Run o Azure Container Apps, donde ni siquiera hay nodos que mirar.
- **Funciones como servicio** (*Functions as a Service*, FaaS), la forma más pura de *serverless*: el cliente sube una función, y el proveedor la ejecuta cuando llega una petición o un evento y cobra por cada ejecución. AWS Lambda abrió el camino en 2014; Google Cloud tiene Cloud Run functions y Azure, Azure Functions.

*Serverless* no quiere decir que no haya servidores, sino que el cliente no los ve, no los parchea y no paga por ellos mientras no hacen nada.

*Diagrama: **Cuatro formas de correr la API de pedidos.** Cuatro columnas: máquinas virtuales (EC2, Compute Engine), Kubernetes administrado (EKS, GKE, AKS), contenedores sin servidor (Fargate, Cloud Run) y funciones (Lambda, Azure Functions). En cada una, qué entrega y cuida el equipo (de «el sistema operativo, los parches y el escalado» a «solo el código») y cómo se cobra (por hora encendida, plano de control más nodos, vCPU y memoria por hora, por petición y por milisegundo). Abajo, una flecha de dos puntas: a la izquierda, más control y más trabajo; a la derecha, menos trabajo y más atado al proveedor.* ([ver el diagrama](https://aaramirez.github.io/devops/08-la-nube.html#08-diagrama-2))

No hay una forma correcta. Más control trae más trabajo de operación; menos trabajo trae más **dependencia del proveedor** (*vendor lock-in*): una función escrita para los eventos de Lambda no corre tal cual en Azure, mientras que la misma imagen de contenedor corre en EKS, en Cloud Run o en un servidor propio. La API de pedidos es un proceso HTTP con estado en una base de datos, que arranca rápido y atiende tráfico parejo durante el día: le sirven bien los contenedores, y el capítulo compara las cuatro formas con su factura.

## Cómputo: máquinas virtuales, contenedores y funciones

**Máquinas virtuales.** Una **instancia** (*instance*) de EC2 es una máquina virtual con un **tipo de instancia** (*instance type*) que fija sus recursos: un `t3.small` tiene 2 vCPU y 2 GiB de memoria; un `t3.medium`, 2 vCPU y 4 GiB. Los tipos `t` son **ampliables** (*burstable*): dan una fracción de la CPU de forma sostenida y acumulan créditos para picos cortos, lo que conviene a un servicio que pasa buena parte del día tranquilo. Los terminados en `g`, como `t4g.small`, usan procesadores Arm (Graviton, de AWS) y cuestan menos por hora: 0,0168 USD frente a 0,0208 del `t3.small` en us-east-1, según la lista pública de precios consultada el 5 de diciembre de 2026. Una máquina arranca desde una **imagen de máquina** (*machine image*; en AWS, AMI) y un **grupo de escalado automático** (*Auto Scaling group*) mantiene cuántas hay, igual que el *Deployment* mantiene réplicas: si una muere, crea otra.

**Contenedores.** En EKS, el plano de control cobra por hora (0,10 USD en us-east-1) y los nodos son instancias de EC2 normales. En Fargate no hay nodos: cada tarea pide vCPU y memoria, y se paga 0,04048 USD por vCPU-hora y 0,004445 USD por GB-hora. Una tarea de 0,5 vCPU y 1 GB cuesta así unos 2,5 centavos de dólar la hora.

**Funciones.** Lambda cobra 0,20 USD por millón de peticiones y 0,0000166667 USD por GB-segundo de ejecución (el primer tramo, en x86). Si no llegan peticiones, no cobra. A cambio, tiene un **arranque en frío** (*cold start*), los milisegundos o segundos que tarda en preparar un entorno nuevo cuando hace falta, y cada ejecución tiene un tiempo máximo.

Las cifras de este capítulo son precios **bajo demanda** (*on-demand*). Hay descuentos por comprometerse a uno o tres años (en AWS, los *Savings Plans*) y capacidad sobrante barata que el proveedor puede quitarte con poco aviso (las **instancias de spot**, *spot instances*), buena para trabajos que toleran interrupciones, como las pruebas del pipeline.

### Práctica (en la terminal): La factura de la API de pedidos con cuatro formas de cómputo

Vas a correr la calculadora del capítulo, que usa los precios públicos de AWS en us-east-1 consultados el 5 de diciembre de 2026 (están en `cap08_la_nube/precios-aws.json`, cada uno con su fuente). Necesitas Node 22.18 o más nuevo y el proyecto `pedidos-devops` (la descarga está en la primera práctica del [capítulo 7](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html)). Desde la carpeta `pedidos-devops`:

```
node cap08_la_nube/costos.mjs
node cap08_la_nube/costos.mjs --comparar
node cap08_la_nube/costos.mjs --comparar --peticiones-mes=60000000
node cap08_la_nube/costos.mjs --multi-az=no --instancia=t4g.small
node cap08_la_nube/costos.mjs --salida-gb=2000
node --test "cap08_la_nube/**/*.test.mjs"
```

1. En la primera factura, busca la línea más cara y cómo se calcula cada una.
2. En la comparación, mira cuánto suma el plano de control de Kubernetes y cuánto cuestan las funciones.
3. Multiplica por diez las peticiones y vuelve a comparar.
4. Quita Multi-AZ y cambia a Arm: ¿cuánto se ahorra y qué se pierde?

**Qué observar:** la arquitectura de referencia (3 `t3.small`, un balanceador, PostgreSQL `db.t4g.small` Multi-AZ, 50 GB en S3 y 200 GB de salida) suma `125,42 USD`; la línea más cara es la base de datos (`47,45`), por delante de las máquinas (`45,55`). En la comparación, Kubernetes da `198,42` (el plano de control suma 73 dólares aunque el clúster no haga nada), Fargate `133,93` y Lambda `87,07`, con apenas `7,20` de cómputo para 6 millones de peticiones. Con 60 millones, Lambda pasa a `151,87` y deja de ser la más barata: el pago por uso conviene cuando el uso es bajo o irregular. Sin Multi-AZ y con `t4g.small` la factura baja a `92,57`, y la próxima sección explica qué se pierde. Con 2.000 GB de salida, esa línea sola cuesta `171,00` y el total sube a `287,42`. Las pruebas terminan con `ℹ pass 13`.

## Almacenamiento: de bloques, de archivos y de objetos

La nube ofrece tres formas de guardar datos, y cada una responde a una pregunta distinta: ¿lo usa una máquina como disco, lo comparten varias como carpeta o lo lee cualquiera por la red?

> **Imagínalo así.** El almacenamiento de bloques es el disco duro de tu computadora: rápido y solo tuyo. El de archivos es la carpeta compartida de la oficina: varios abren los mismos documentos por su ruta. El de objetos es un guardamuebles enorme: cada caja lleva una etiqueta, se guarda y se saca entera, y nadie la abre adentro del depósito.

- **De bloques** (*block storage*): un disco virtual que se conecta a una máquina; el sistema operativo lo formatea y lo usa como propio. Es el más rápido y es el que usan las bases de datos. Ejemplos: Amazon EBS, Persistent Disk de Google Cloud y Azure Managed Disks. Un disco vive en una sola zona.
- **De archivos** (*file storage*): un sistema de archivos compartido por red (NFS o SMB) que montan varias máquinas a la vez, con carpetas, rutas y permisos. Ejemplos: Amazon EFS, Filestore y Azure Files.
- **De objetos** (*object storage*): un almacén de **objetos**, cada uno con su **clave** (*key*), su contenido y sus metadatos, guardados en un **bucket**. Se leen y escriben enteros por HTTP (`PUT`, `GET`), no se editan por partes, y escalan sin límite práctico. AWS dice que S3 está diseñado para once nueves de durabilidad (99,999999999 %). Ejemplos: Amazon S3, Google Cloud Storage y Azure Blob Storage. La API de S3 se volvió un estándar de hecho que imitan otros productos.

*Diagrama: **Tres formas de guardar.** Tres columnas. De bloques: un disco que una máquina monta y formatea, para la base de datos (EBS, Persistent Disk, Managed Disks). De archivos: una carpeta `/compartido` que varias máquinas montan, con rutas y permisos (EFS, Filestore, Azure Files). De objetos: tres objetos con su clave, como `pedidos-1.5.0.tgz`, que se leen enteros por HTTP, para artefactos, respaldos e imágenes (S3, Cloud Storage, Blob Storage). Al pie, qué usa la API de pedidos.* ([ver el diagrama](https://aaramirez.github.io/devops/08-la-nube.html#08-diagrama-3))

En la API de pedidos, la base de datos vive en bloques, pero Gonzalo no administra el disco: usa una **base de datos administrada** (*managed database*), Amazon RDS para PostgreSQL (en Google Cloud, Cloud SQL; en Azure, Azure Database for PostgreSQL), que se ocupa de las copias de respaldo, los parches y la réplica en otra zona. Los artefactos firmados del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html) y las copias de respaldo van a un bucket de S3, `pedidos-artefactos-proper-quokka`: el nombre que generó `random_pet` en el capítulo anterior, porque los nombres de bucket no se pueden repetir en todo S3. Cómo se diseña la persistencia del servicio por dentro está en [Backend y APIs](https://aaramirez.github.io/backend/09-persistencia.html).

## Redes: redes virtuales, subredes, balanceadores y DNS. Las redes por debajo están en «Cómo funciona un telco»

Las máquinas de Gonzalo no flotan en Internet: viven en una **red virtual** (*virtual private cloud*, VPC en AWS y Google Cloud; *virtual network*, VNet, en Azure), una red privada definida por software dentro del proveedor, con un rango de direcciones privadas. La de Tienda Ejemplo usa `10.0.0.0/16`. Cómo funcionan por debajo las direcciones IP, las máscaras, el enrutamiento y el DNS está en [«Cómo funciona un telco»](https://aaramirez.github.io/telco/05-ip.html), en sus capítulos de [enrutamiento](https://aaramirez.github.io/telco/06-routing.html) y de [los servicios invisibles](https://aaramirez.github.io/telco/08-los-servicios-invisibles.html) (el de [dónde viven las aplicaciones](https://aaramirez.github.io/telco/11-donde-viven-las-aplicaciones.html) cuenta los centros de datos desde el lado del operador), y en [Redes de computadoras](https://aaramirez.github.io/redes-de-computadoras/temario.html). Aquí importa cómo se arma.

- **Subredes** (*subnets*): tramos de la red virtual, cada uno en una zona. Una **subred pública** tiene una ruta hacia la **puerta de enlace a Internet** (*internet gateway*); ahí vive lo que debe recibir tráfico de afuera, como el balanceador. Una **subred privada** no tiene esa ruta: ahí van las réplicas y la base de datos, y nadie de afuera puede llegarles directo. Si las réplicas necesitan salir (para descargar algo o llamar a otra API), lo hacen por una **NAT** (*Network Address Translation*, traducción de direcciones), que deja salir pero no entrar.
- **Grupos de seguridad** (*security groups*): cortafuegos con estado alrededor de cada recurso. El de las réplicas deja entrar al puerto 8000 solo desde el balanceador; el de la base deja entrar al 5432 solo desde las réplicas.
- **Balanceador de carga** (*load balancer*): el **Application Load Balancer** (ALB) de AWS recibe el HTTP de los clientes, revisa la salud de cada réplica con `/salud/lista` y reparte el tráfico, como el *Service* y el *Ingress* del capítulo 5. Un ALB pide subredes en al menos dos zonas: la nube empuja a repartir.
- **DNS**: Route 53 (en Google Cloud, Cloud DNS; en Azure, Azure DNS) responde que `api.tienda.ejemplo.com` es el balanceador.

*Diagrama: **La red virtual de la API de pedidos.** Arriba, el cliente pregunta al DNS por `api.tienda.ejemplo.com` y entra por la puerta de enlace a Internet. Adentro, la red `10.0.0.0/16` cruza tres zonas de us-east-1. En cada zona, tres subredes: una pública con un nodo del ALB (y la NAT en la primera), una privada con una réplica `pedidos-N :8000` y una de datos; la base PostgreSQL primaria está en `us-east-1a` y su réplica de espera, síncrona, en `us-east-1b`. Al pie, las reglas de los grupos de seguridad y el enlace a las redes por debajo.* ([ver el diagrama](https://aaramirez.github.io/devops/08-la-nube.html#08-diagrama-4))

Todo esto se escribe en `.tf`, como en el capítulo anterior (`aws_vpc`, `aws_subnet`, `aws_security_group`, `aws_lb`), y la red es lo primero que conviene tener como código, porque todo lo demás se apoya en ella.

## Identidad y permisos (IAM) con el mínimo privilegio

Cada llamada a la API de la nube lleva una identidad, y cada identidad tiene permisos. El servicio que los administra se llama **IAM** (*Identity and Access Management*, gestión de identidades y accesos) en AWS y en Google Cloud; en Azure, los permisos se dan con **RBAC** (*role-based access control*, control de acceso basado en roles) sobre identidades de Microsoft Entra ID.

> **Imagínalo así.** En un hotel, cada tarjeta abre ciertas puertas a ciertas horas. La de un huésped abre su cuarto y el gimnasio; la de limpieza, los cuartos de un piso de día; la del gerente, casi todo. Nadie le da al huésped la tarjeta del gerente «para que no moleste». Y si una tarjeta se pierde, se anula esa tarjeta, no se cambian todas las cerraduras.

Las piezas, con los nombres de AWS:

- **Identidades**: los **usuarios** (personas), los **roles** (identidades que se asumen por un rato, con credenciales temporales) y los servicios. La API de pedidos no usa una clave guardada en un archivo: corre con un **rol** que la nube le entrega a la máquina o al contenedor, y sus credenciales vencen solas.
- **Políticas** (*policies*): documentos JSON con **declaraciones** (*statements*). Cada una dice un **efecto** (`Allow` o `Deny`), unas **acciones** (`s3:GetObject`) y unos **recursos** (el ARN de un bucket o de un objeto), y admite comodines.
- **La evaluación**: todo empieza denegado (**denegación implícita**); un `Allow` que coincide lo permite; un `Deny` que coincide gana siempre (**denegación explícita**), aunque otra política lo permita.

El **principio del mínimo privilegio** (*principle of least privilege*) pide dar a cada identidad lo que necesita para su trabajo y nada más. Es fácil de decir y tentador de saltar: `"Action": "s3:*"` sobre `"Resource": "*"` hace que todo funcione el primer día y que, el día que alguien robe esas credenciales, pueda borrar todos los buckets de la cuenta. La política mínima de la API de pedidos lee y escribe solo en su bucket, escribe solo en su grupo de registros, lee solo el secreto de su base de datos y, por si acaso, prohíbe borrar artefactos:

```
{
  "Version": "2012-10-17",
  "Statement": [
    { "Sid": "LeerArtefactosYGuardarRespaldos", "Effect": "Allow",
      "Action": ["s3:GetObject", "s3:PutObject"],
      "Resource": "arn:aws:s3:::pedidos-artefactos-proper-quokka/*" },
    { "Sid": "NuncaBorrarArtefactos", "Effect": "Deny",
      "Action": "s3:DeleteObject*",
      "Resource": "arn:aws:s3:::pedidos-artefactos-proper-quokka/*" }
  ]
}
```

*Diagrama: **Cómo se decide una petición.** Entra `s3:DeleteObject` sobre el artefacto `pedidos-1.5.0.tgz`. Primera pregunta: ¿coincide algún `Deny`? Si sí, denegado explícito y nada lo puede permitir. Si no, segunda: ¿coincide algún `Allow`? Si sí, permitido; si no, denegado implícito. A la izquierda, tres casos con la política mínima: `DeleteObject` cae en «NuncaBorrarArtefactos», `GetObject` del artefacto cae en el `Allow` y `GetObject` de otro bucket no coincide con nada. Al pie, lo que la figura simplifica: condiciones, políticas del recurso, límites de permisos y las de la organización.* ([ver el diagrama](https://aaramirez.github.io/devops/08-la-nube.html#08-diagrama-5))

¿Cómo se sabe qué necesita un servicio? Mirando qué usa de verdad. AWS anota cada llamada en **CloudTrail**, su registro de auditoría, y herramientas como IAM Access Analyzer pueden proponer una política a partir de esa actividad. El proyecto trae un evaluador didáctico que hace las dos cosas a escala chica: decide una petición con las reglas de arriba y revisa una política contra un registro de acciones usadas. Cómo se defiende una cuenta de un ataque es tema de [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/temario.html).

### Práctica (en la terminal): ¿Esta política da de más? El evaluador de IAM del capítulo

Vas a comparar dos políticas para la API de pedidos: una amplia, como las que se escriben «para que funcione», y la mínima. El registro de acciones usadas (`acciones-usadas.json`) son cinco llamadas de ejemplo, como las anotaría CloudTrail en un mes. Desde la carpeta `pedidos-devops`:

```
node cap08_la_nube/iam.mjs revisar cap08_la_nube/politicas/pedidos-amplia.json cap08_la_nube/politicas/acciones-usadas.json
node cap08_la_nube/iam.mjs revisar cap08_la_nube/politicas/pedidos-minima.json cap08_la_nube/politicas/acciones-usadas.json
node cap08_la_nube/iam.mjs evaluar cap08_la_nube/politicas/pedidos-amplia.json s3:DeleteObject arn:aws:s3:::pedidos-artefactos-proper-quokka/pedidos-1.5.0.tgz
node cap08_la_nube/iam.mjs evaluar cap08_la_nube/politicas/pedidos-minima.json s3:DeleteObject arn:aws:s3:::pedidos-artefactos-proper-quokka/pedidos-1.5.0.tgz
node cap08_la_nube/iam.mjs evaluar cap08_la_nube/politicas/pedidos-minima.json s3:GetObject arn:aws:s3:::otro-bucket/clientes.csv
```

1. Lee los hallazgos de la política amplia: cuáles son graves y cuál es solo un aviso.
2. Compara con la revisión de la mínima.
3. En las tres evaluaciones, anota la decisión y la declaración que la tomó.

**Qué observar:** la amplia termina en `8 hallazgo(s), 7 grave(s).`: `s3:*`, `logs:*` y `sqs:*` permiten todo en su servicio, cuatro declaraciones valen para `Resource "*"` y `ColasPorSiAcaso` lleva el aviso `nadie la usó en el período revisado: candidata a quitarse`. La mínima dice `Sin hallazgos: la política da lo que el servicio usa y nada más.`. Borrar el artefacto da `PERMITIDO por la declaración «TodoS3»` con la amplia y `DENEGADO (explícito) por la declaración «NuncaBorrarArtefactos»` con la mínima, y leer otro bucket da `DENEGADO (implícito: ninguna declaración lo permite)`. El evaluador no entiende condiciones ni políticas de recursos: para eso está el simulador de políticas de AWS, que pide cuenta.

## Regiones, zonas y alta disponibilidad

Un proveedor de nube no es un solo centro de datos. Se organiza en **regiones** (*regions*), áreas geográficas como `us-east-1` (Norte de Virginia) o `sa-east-1` (São Paulo), y cada región en **zonas de disponibilidad** (*availability zones*, AZ): uno o más centros de datos con energía, refrigeración y red propias, separados entre sí para que un incendio o un corte de luz no afecte a dos a la vez, y unidos por enlaces de baja latencia. La documentación de AWS dice que cada región tiene al menos tres zonas. Un detalle que confunde: en las regiones más viejas, `us-east-1a` de una cuenta puede no ser el mismo lugar que `us-east-1a` de otra; el identificador estable es el **AZ ID**, como `use1-az1`.

> **Imagínalo así.** Una cadena de farmacias no guarda todo su inventario en un solo local. Tiene varias sucursales en la misma ciudad, cerca unas de otras pero con su propia luz y su propia puerta: si una se inunda, los clientes caminan a la de al lado. Y guarda un depósito en otra ciudad, por si algo afecta a toda la ciudad, aunque traer mercancía de allá tarde días.

La **alta disponibilidad** (*high availability*) en la nube empieza por repartir en zonas. Las réplicas de la API se distribuyen por turnos entre `us-east-1a`, `us-east-1b` y `us-east-1c`, el balanceador vive en las tres y la base PostgreSQL es **Multi-AZ**: RDS mantiene una réplica de espera en otra zona con **replicación síncrona** (cada escritura se confirma en las dos) y la promueve si la primaria cae. Esa réplica no atiende lecturas; está para tomar el relevo. La regla del diseño es pensar qué pasa si falla cada pieza: una réplica, una zona, la base.

*Diagrama: **Regiones y zonas.** A la izquierda, la región `us-east-1` con tres zonas, cada una con dos centros de datos y energía y red propias; en cada zona, una réplica de la API, y en las dos primeras, la base primaria y la de espera. A la derecha, la región `sa-east-1`, a miles de kilómetros, más cerca de los clientes del sur y más cara (un `t3.small` a 0,0336 USD la hora frente a 0,0208), con una copia de respaldo asíncrona para un desastre regional. Abajo, tres niveles: varias réplicas protegen de una máquina, varias zonas de un centro de datos, varias regiones de una región entera.* ([ver el diagrama](https://aaramirez.github.io/devops/08-la-nube.html#08-diagrama-6))

El simulador de zonas del proyecto hace la cuenta con 150 peticiones por segundo por réplica y una demanda de 300 en la hora pico (datos de ejemplo). Con todo en dos zonas y la base sin réplica de espera, apagar la zona de la base tumba la API aunque queden réplicas vivas:

```
node cap08_la_nube/zonas.mjs --zonas=2 --multi-az=no --apagar=us-east-1a
...
Al instante: caído (1 réplica, 150 de 300 peticiones/s, 0 % atendido)
Después del escalado: caído (3 réplicas, 450 peticiones/s)
```

Con tres zonas y Multi-AZ, la misma caída deja la API degradada mientras la base conmuta, con 2 réplicas para 300 peticiones por segundo, y el escalado automático la devuelve a 3. Ir a **varias regiones** protege de la caída de una región entera, pero cuesta mucho más que el doble: datos replicados con retraso entre continentes, DNS que cambia de región y un equipo que lo ensaye. La mayoría de los servicios empieza con varias zonas en una región y una copia de respaldo en otra. Elegir región es también elegir latencia para los clientes y precio: `sa-east-1` está más cerca de Quito o de Lima que Virginia, y sus máquinas cuestan un 60 % más. Para Tienda Ejemplo, el curso usa `us-east-1`. Los objetivos de cuánta caída es aceptable se fijan con los SLO del [capítulo 10](https://aaramirez.github.io/devops/10-sre.html).

> **Laboratorio interactivo: Apaga una zona de disponibilidad y mira qué sigue funcionando**
>
> Reparte la API en una, dos o tres zonas de us-east-1, elige las réplicas mínimas, la demanda de la hora pico y si la base es Multi-AZ. Apaga una zona y mira qué réplicas mueren, qué pasa con la base y cuánto tráfico se atiende. Después deja que el escalado automático reaccione. Prueba con todo en una sola zona.
>
> Simulado, con la lógica de `zonas.mjs`: cada réplica atiende 150 peticiones por segundo y la demanda es un dato de ejemplo.
>
> Se usa en la página: https://aaramirez.github.io/devops/08-la-nube.html#08-lab-2

## Costos y FinOps

En un centro de datos propio, el costo se decide una vez, al comprar el hardware. En la nube se decide en cada `apply`: una variable `replicas = 10` olvidada en preproducción, un disco que nadie borró, un balanceador de una prueba de hace seis meses. La factura llega al mes siguiente, cuando el gasto ya ocurrió.

**FinOps** es la práctica de gestionar ese gasto entre ingeniería, finanzas y negocio. La FinOps Foundation la define como un marco operativo y una práctica cultural que maximiza el valor de negocio de la tecnología, y la ordena en tres fases que se repiten: **informar** (*inform*: ver cuánto cuesta cada cosa y de quién es), **optimizar** (*optimize*: encontrar dónde se gasta de más) y **operar** (*operate*: hacer los cambios y sostenerlos). Lo concreto, en un equipo como el de Gonzalo:

- **Etiquetas** (*tags*) en cada recurso, con el servicio, el ambiente y el equipo, para repartir la factura. Con infraestructura como código se ponen una vez en el módulo y no se olvidan.
- **Presupuestos y alertas**: un aviso cuando el mes va camino de pasar lo previsto, antes de que pase.
- **Ajustar el tamaño** (*rightsizing*): una máquina al 5 % de CPU todo el mes es dinero tirado. Las métricas del [capítulo 9](https://aaramirez.github.io/devops/09-observabilidad.html) dicen cuánto se usa de verdad.
- **Apagar lo que no se usa**: los ambientes de desarrollo y pruebas no necesitan correr de noche ni el fin de semana.
- **Mirar el tráfico**: la salida de datos a Internet se cobra por GB, y una NAT cobra por hora y por GB procesado (la página pública de precios de VPC pone de ejemplo 0,045 USD por hora y 0,045 USD por GB en Ohio, consultada el 5 de diciembre de 2026). Son las líneas que más sorprenden.
- **Ver el costo en el pull request**: herramientas como Infracost leen el plan de OpenTofu o Terraform y comentan cuánto sube o baja la factura con el cambio, junto al plan del capítulo 7.

> **Laboratorio interactivo: Calculadora de costos: arma la arquitectura de la API de pedidos con distintas opciones y mira la factura mensual**
>
> Elige la forma de cómputo (máquinas virtuales, Kubernetes, Fargate o Lambda), el tipo de máquina, las réplicas, la clase de la base y si es Multi-AZ, los GB guardados y los que salen a Internet. Mira cada línea de la factura con su cuenta, el total y la comparación de las cuatro formas de cómputo con el resto igual. Con Lambda, sube las peticiones del mes hasta que deje de convenir.
>
> Precios públicos de AWS en us-east-1 consultados el 2026-12-05 (los mismos de `costos.mjs`); sin discos, registros, NAT ni impuestos.
>
> Se usa en la página: https://aaramirez.github.io/devops/08-la-nube.html#08-lab-1

### Práctica (en el navegador): La misma arquitectura en la calculadora pública de AWS

Vas a armar una parte de la arquitectura de referencia en la calculadora oficial de AWS, que no pide cuenta, y a compararla con la del capítulo. Abre `https://calculator.aws/` en el navegador.

1. Toca «Create estimate» y elige la región «US East (N. Virginia)».
2. Agrega «Amazon EC2»: 3 instancias `t3.small` con Linux, uso constante, modelo de precio *On-Demand*. Deja el almacenamiento en 0 si te lo permite o anota cuánto suma.
3. Agrega «Amazon RDS for PostgreSQL»: 1 instancia `db.t4g.small`, *Multi-AZ*, *On-Demand*, y anota el costo de la instancia aparte del almacenamiento.
4. Compara cada línea con la de `node cap08_la_nube/costos.mjs` y busca qué agrega la calculadora pública que la del capítulo no cuenta.

**Qué observar:** las instancias deberían dar cerca de 45,55 USD al mes y la base cerca de 47,45 USD, si AWS no cambió sus precios desde el 5 de diciembre de 2026; si los cambió, la diferencia es la prueba de por qué un precio de la nube siempre se cita con su fecha. La calculadora pública suma cosas que la del capítulo deja fuera a propósito: el disco de cada máquina (EBS), el almacenamiento y las copias de la base, y a veces el monitoreo. Para comparar formas de cómputo no cambian la conclusión; para un presupuesto real, sí cuentan.

> **Un caso real.** Un caso que se repite: un equipo levanta una copia de producción para probar una migración, la prueba sale bien y nadie la borra. Tres meses después, alguien de finanzas pregunta por qué la factura de la nube subió un tercio. Faltaron las etiquetas que dijeran de quién era, la alerta de presupuesto que avisara al primer mes y la costumbre de crear los ambientes temporales con código, de modo que borrarlos sea un `tofu destroy` y no una búsqueda por la consola. Por eso FinOps se apoya tanto en la infraestructura como código: lo que se crea con una receta se puede contar, etiquetar y destruir con la misma receta.

## Lo que te llevas

**Diseñar para que falle una pieza y pagar solo por lo que se usa.** La nube es alquilar recursos por la red, bajo demanda y medidos, y la responsabilidad se reparte: el proveedor cuida el edificio, el hardware y la virtualización; el cliente, según el servicio, el sistema operativo, la aplicación y siempre los datos y los permisos. Entre la máquina virtual y la función, menos trabajo trae más dependencia del proveedor. Se guarda en bloques, archivos u objetos según quién lee. La red virtual pone el balanceador en subredes públicas, las réplicas y la base en privadas y los grupos de seguridad entre ellas. Cada identidad recibe lo mínimo que usa, con roles y credenciales temporales, y un `Deny` gana siempre. Repartir réplicas y base en varias zonas sobrevive a la caída de un centro de datos; varias regiones, a la de una región, a un costo mucho mayor. Y la factura (125,42 USD al mes para la arquitectura de referencia, con precios del 5 de diciembre de 2026) se vigila con etiquetas, presupuestos y el costo de cada cambio a la vista, como hace FinOps. El capítulo siguiente enseña a mirar el servicio mientras corre: logs, métricas y trazas.

## Pruébate

### Pruébate

- **Con una máquina virtual de EC2, ¿quién parchea el sistema operativo? ¿Y con S3?**
  Respuesta: Con EC2, el cliente: es IaaS y el sistema operativo es suyo. Con S3, el proveedor opera la infraestructura y el sistema operativo; el cliente solo administra sus datos y sus permisos.
- **¿Qué cobra el plano de control de EKS y por qué pesa tanto con un solo servicio?**
  Respuesta: 0,10 USD por hora, unos 73 dólares al mes, haga lo que haga el clúster. Con un servicio pequeño es más de la mitad del cómputo; con muchos servicios se reparte.
- **¿Cuándo deja Lambda de ser la opción más barata para la API de pedidos?**
  Respuesta: Cuando el tráfico es alto y parejo: con 6 millones de peticiones al mes el cómputo cuesta 7,20 USD, pero con 60 millones la factura total supera a la de tres máquinas encendidas.
- **¿Por qué las réplicas van en subredes privadas?**
  Respuesta: Porque no tienen ruta desde Internet: solo el balanceador, en la subred pública, recibe tráfico de afuera, y los grupos de seguridad dejan llegar al puerto 8000 solo desde él.
- **Una política permite `s3:*` y otra niega `s3:DeleteObject` sobre el mismo bucket. ¿Se puede borrar?**
  Respuesta: No. Un `Deny` que coincide gana siempre, aunque otra política lo permita.
- **¿Por qué perder la zona de la base tumba la API aunque queden réplicas en otra zona?**
  Respuesta: Porque sin réplica de espera en otra zona no hay base a la que conmutar, y la API no puede leer ni guardar pedidos. Con Multi-AZ, RDS promueve la réplica de espera.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un vCPU y por qué no siempre equivale a un núcleo físico?
   Pista: busca «vCPU hyperthreading EC2».
2. ¿Qué diferencia hay entre RTO y RPO, y cuál de los dos mejora una réplica síncrona?
   Pista: busca «RTO RPO disaster recovery AWS whitepaper».
3. ¿Qué son las zonas locales (*Local Zones*) y por qué una empresa de Latinoamérica querría usarlas?
   Pista: busca «AWS Local Zones latency».
4. ¿Cómo funcionan los créditos de CPU de las instancias ampliables y qué pasa cuando se acaban?
   Pista: busca «burstable performance instances CPU credits unlimited mode».
5. ¿Qué es la soberanía de datos y por qué algunos países exigen que ciertos datos no salgan de su territorio?
   Pista: busca «soberanía de datos nube regulación».

## Para saber más

### Para saber más

- [The NIST Definition of Cloud Computing (SP 800-145)](https://csrc.nist.gov/pubs/sp/800/145/final) · la definición de 2011, con sus cinco características y sus modelos, en inglés
- [Shared Responsibility Model](https://aws.amazon.com/compliance/shared-responsibility-model/) · la seguridad «de» la nube y «en» la nube, según AWS, en inglés
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html) · cómo AWS decide cada petición, con todos los tipos de política, en inglés
- [AWS Availability Zones](https://docs.aws.amazon.com/global-infrastructure/latest/regions/aws-availability-zones.html) · las zonas de cada región, los AZ ID y su ubicación, en inglés
- [FinOps Phases](https://www.finops.org/framework/phases/) · informar, optimizar y operar, según la FinOps Foundation, en inglés
- [AWS Pricing Calculator](https://calculator.aws/) · la calculadora pública de AWS, sin cuenta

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

---

# Prompts para generar infraestructura y entrega de producción

*Pídele a un asistente de IA «el Dockerfile y el pipeline de mi servicio» y en un minuto tendrás archivos que funcionan: la imagen se construye, el pipeline despliega. También tendrás una imagen de cientos de megas que corre como root con una clave dentro, un pipeline que ignora las pruebas rotas y un despliegue sin vuelta atrás. Este capítulo convierte lo que el curso enseñó en instrucciones por escrito: el archivo de instrucciones del repositorio, un prompt para cada pieza (el Dockerfile, el pipeline, la infraestructura, las alertas y el despliegue) y la revisión de lo generado antes de aplicarlo, porque el asistente no supone nada de eso.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/devops/12-prompts-devops-produccion.html.

## Lo que el asistente genera por defecto y por qué no sirve en producción: imágenes enormes, root, secretos en el código y sin reversión

Gonzalo Zambrano ya llevó la 1.5.0 de Diego del commit a producción por todo el camino del curso. Ahora quiere saber cuánto de ese trabajo puede pedirle a un asistente de código para el próximo servicio. Empieza por lo más natural:

```
Hazme el Dockerfile, el pipeline, la infraestructura en la nube, las alertas y el despliegue en Kubernetes para mi servicio de pedidos en Node.
```

Lo que devuelve un asistente con un pedido así suele parecerse a la carpeta `cap12_prompts_devops_produccion/ejemplos/demo/` del proyecto. Esos archivos son un **ejemplo ilustrativo escrito a mano para el curso**, imitando la forma típica de esas respuestas, y lo dicen en su encabezado: no son la salida de ningún asistente en particular, y la tuya será distinta. Todos funcionan. El Dockerfile, leído con lo que enseñó el [capítulo 4](https://aaramirez.github.io/devops/04-contenedores.html), falla en casi cada línea:

```
FROM node:latest                 # la imagen completa: cientos de megas y de paquetes; mañana, otra versión
WORKDIR /app
COPY . .                         # todo el proyecto, sin .dockerignore: .env, pruebas y capítulos incluidos
RUN npm install                  # nadie corre las pruebas antes de armar la imagen
ENV CLAVE_PASARELA=pe_live_ejemplo_no_usar_9f8e7d   # la clave queda en la imagen: docker inspect la muestra
EXPOSE 8000
CMD ["npm", "start"]             # corre como root, sin chequeo de salud
```

Las otras cuatro piezas tienen el mismo aire:

| Pieza | Lo que trae el ejemplo del prompt corto | Lo que pasa en producción |
|---|---|---|
| Pipeline | solo en `push` a `main`, acciones `@v4` y `@main`, pruebas que nunca detienen nada, la clave del registro en `-p`, imagen `:latest` | una prueba rota llega a producción; nadie revisa antes de fusionar |
| Infraestructura | `access_key` y `password` escritos en `main.tf`, estado local, sin módulos ni etiquetas | el estado vive en una laptop; nadie sabe quién paga cada recurso |
| Alertas | CPU, memoria y «hubo un 500», sin `for:` ni manual | despiertan a alguien por un pico de un minuto y no le dicen qué hacer |
| Despliegue | un `Deployment` con una réplica, `:latest`, sin probes | todo el tráfico va a la versión nueva de golpe, y si falla, no vuelve sola |

> **Imagínalo así.** Es como pedirle a un maestro de obra «una casa» y darle solo la dirección del terreno. Te entrega una casa con techo, puertas y luz, y se puede vivir en ella. Nadie le dijo que el barrio exige planos aprobados, que la instalación eléctrica la revisa un inspector, que la llave no se deja debajo de la alfombra ni que hace falta una salida de emergencia. Hizo exactamente lo que le pidieron.

El asistente no se equivocó: hizo lo más probable con lo que recibió, y lo más probable es lo que aparece en un tutorial, escrito para que funcione en una máquina, una vez. Producción es otra cosa: el servicio corre todo el día, lo cambian varias personas, lo atacan, cuesta dinero y alguien lo despierta a las tres de la mañana. El curso le dedicó un capítulo a cada una de esas cosas, y **ninguna aparece si no se pide**.

El método general para trabajar con asistentes y agentes de código está en [«Ingeniería de software», capítulo 11](https://aaramirez.github.io/desarrollo-de-aplicaciones/11-programar-con-ia.html), y este capítulo lo da por sabido. Lo que agrega son los prompts de la entrega a producción. Los del servidor están en [«Backend y APIs», capítulo 25](https://aaramirez.github.io/backend/25-prompts-backend-produccion.html), los de la web en [«Frontend», capítulo 13](https://aaramirez.github.io/frontend/13-prompts-frontend-produccion.html) y los de la app en [«Aplicaciones móviles», capítulo 11](https://aaramirez.github.io/aplicaciones-moviles/11-prompts-movil-produccion.html): este capítulo usa su misma forma.

*Diagrama: **Las cinco piezas con el prompt corto y con los del capítulo.** Dos filas de cinco tarjetas: Dockerfile, pipeline, infraestructura, alertas y despliegue. Arriba, la demo, cada tarjeta con su falla en naranja: imagen completa como root con la clave dentro; pipeline sin pruebas que detengan y acciones por etiqueta; claves y estado local en los `.tf`; alertas por CPU sin manual; todo el tráfico de golpe y sin probes. Abajo, la versión de producción, cada tarjeta en verde con su arreglo: dos etapas, distroless, usuario 65532, digest y salud; pruebas, secretos, dependencias, firma y aprobación; estado remoto, módulos, etiquetas y plan revisado; presupuesto de error con manual; canario con reversión automática. Debajo, la nota: «el revisor del capítulo: 0 de 29 arriba, 29 de 29 abajo».* ([ver el diagrama](https://aaramirez.github.io/devops/12-prompts-devops-produccion.html#12-diagrama-1))

## El archivo de instrucciones del repositorio: ambientes, comandos, convenciones y lo que no se toca (el método general está en Ingeniería de software)

Gonzalo no quiere repetir en cada prompt que el servicio escucha en el puerto 8000 o que producción pide aprobación. Lo que vale para todo el repositorio va una sola vez en el **archivo de instrucciones** (*instructions file*), que el agente lee al empezar cada sesión: `AGENTS.md`, `CLAUDE.md` o el que use tu herramienta. El proyecto trae uno de ejemplo, `cap12_prompts_devops_produccion/AGENTS.ejemplo.md`, con otro nombre para que ningún agente lo lea sin que lo copies. Estas son sus cuatro partes principales.

**Los ambientes.** Una tabla con `desarrollo`, `pruebas`, `preproduccion` y `produccion`: para qué sirve cada uno y quién despliega ahí. La línea que más cambia lo que genera el asistente es «producción: el pipeline, con aprobación en el ambiente `produccion`». Sin ella, lo más probable es un `kubectl apply` desde la máquina de quien pregunta.

**Los comandos.** Los que el agente usa para comprobarse a sí mismo: `npm test`, `npm run cobertura`, las etapas del pipeline del [capítulo 3](https://aaramirez.github.io/devops/03-integracion-continua.html), el revisor de este capítulo y `tofu plan`. Un comando que da verde o rojo vale más que diez líneas de consejos.

**Las convenciones.** Una línea por pieza, con números: «base mínima fijada por versión y digest», «acciones fijadas por SHA completo», «etiquetas `servicio`, `ambiente` y `centro_costo` en todo recurso», «canario 10, 25 y 50 % con umbral del 1 %». Y el **contrato del servicio**: el puerto, las rutas de salud, las métricas que usan las alertas y el formato de los logs. Si el asistente no sabe que la ruta es `/salud/lista`, inventará `/health`.

**Lo que no se toca.** Es la parte que en DevOps pesa más que en ninguna otra área, porque aquí un error no rompe una pantalla, rompe producción: ningún secreto en archivos del repositorio, nada de `tofu apply` ni `kubectl delete` contra producción desde el asistente, ningún cambio directo a `main`, ninguna dependencia, acción o imagen base que no esté en la lista. Y una regla con salida: «si crees que hace falta una, dilo y espera».

*Diagrama: **Tres capas de instrucciones y una de comprobación.** De arriba abajo, cuatro franjas. Arriba, el archivo de instrucciones (`AGENTS.md`), lo que vale siempre, con sus partes como etiquetas: qué es, comandos, ambientes, contrato del servicio, convenciones, lo que no se toca y cómo trabajar; «lo que no se toca» resaltada en naranja. En el medio, los cinco prompts por pieza, uno al lado del otro: Dockerfile, pipeline, infraestructura, alertas y despliegue. Debajo, el pedido del día: «el Dockerfile del servicio». Abajo, separada por una línea gruesa, la comprobación: el revisor, el escaneo, `tofu plan`, `promtool` y el pipeline, con la nota «el asistente lee las tres de arriba y casi siempre las sigue; la de abajo es la que no se salta».* ([ver el diagrama](https://aaramirez.github.io/devops/12-prompts-devops-produccion.html#12-diagrama-2))

El archivo es **contexto, no un candado**: el modelo lo lee y casi siempre lo sigue, y por eso lo que no puede fallar tiene además un control que no depende de él. Que el asistente no pueda correr `tofu apply` en producción no se logra con una frase: se logra con permisos. Las credenciales de producción las tiene el pipeline, no la máquina donde corre el asistente.

## Prompt para un Dockerfile: varias etapas, usuario sin privilegios, versión fija de la imagen base y chequeo de salud

Con el archivo en su lugar, cada pieza tiene su prompt. Todos están en `cap12_prompts_devops_produccion/prompts/`, cada uno en su archivo de texto, con la misma forma: contexto, objetivo con puntos numerados, restricciones, qué significa terminado y un plan antes del código.

### Prompt para la IA: Prompt para el Dockerfile de producción

```
Contexto: servicio de pedidos de Tienda Ejemplo. Lee AGENTS.md antes de empezar y síguelo; el contrato del servicio está en su sección «El contrato del servicio».

Objetivo: el Dockerfile de producción y su .dockerignore.
1. Dos etapas. La primera, de pruebas, sobre node:22-alpine: copia package.json, servicio/ y datos/, y corre npm test; si falla, la imagen no se construye.
2. La final sobre gcr.io/distroless/nodejs22-debian13:nonroot (sin shell ni npm). Copia solo servicio/, datos/ y package.json desde la primera etapa.
3. Cada FROM fijado por versión y por digest (imagen:versión@sha256:…). Dime de dónde sacaste cada digest; si no lo puedes comprobar, deja un marcador y avísame.
4. Usuario sin privilegios (USER 65532), puerto 8000, ENV NODE_ENV=production y PUERTO=8000.
5. HEALTHCHECK contra /salud/lista sin curl ni wget (la imagen final no los tiene): usa node -e con fetch.
6. Ningún secreto en la imagen: ni ENV ni ARG con claves, ni archivos .env copiados. La clave de la Pasarela Ejemplo llega en tiempo de ejecución.
7. .dockerignore que deje fuera .git, node_modules, cap*/, dist, *.env, coverage.

Restricciones: no cambies el código del servicio; no agregues paquetes del sistema.
Terminado: node cap12_prompts_devops_produccion/revisor.mjs dockerfile Dockerfile cumple 7 de 7; la imagen arranca, /salud/lista responde 200 y docker inspect muestra el usuario 65532 y el estado healthy.
Antes de escribir, dame un plan corto con las dos etapas y espera mi visto bueno.
```

Cada punto es una decisión del capítulo 4, dicha en una línea. Las **dos etapas** separan lo que hace falta para probar de lo que hace falta para correr. La **imagen final distroless** no trae shell ni gestor de paquetes: menos que descargar y menos que pueda tener una vulnerabilidad. El **digest** fija la imagen exacta, porque una etiqueta puede apuntar mañana a otra. El **usuario 65532** hace que una falla en el servicio no le dé a nadie permisos de root dentro del contenedor.

Dos puntos están ahí porque un asistente los resuelve mal casi siempre. El **chequeo de salud**: sin el punto 5, lo más probable es `curl -f http://localhost:8000/health`, que falla dos veces, porque distroless no tiene `curl` y la ruta del servicio es otra. Y el **digest**: un modelo no puede consultar un registro mientras escribe, así que un digest que «parece» correcto puede ser inventado. Por eso el prompt pide decir de dónde salió cada uno.

> **Laboratorio interactivo: El mismo Dockerfile con un prompt corto y con uno completo: mira el tamaño, las vulnerabilidades y el usuario de cada imagen**
>
> Activa o desactiva cada punto del prompt y mira el Dockerfile que resulta, la imagen base con su tamaño y su cantidad de paquetes, el usuario con el que corre, si tiene shell y chequeo de salud, si la clave queda adentro y cuántos criterios del revisor cumple. Los tamaños y los paquetes son los que midió el capítulo 4 el 5 de diciembre de 2026; la cantidad de paquetes es lo que un escáner revisa, y las vulnerabilidades que encuentra cambian cada día.
>
> Tamaños comprimidos para linux/amd64 y paquetes del sistema, medidos en el capítulo 4 el 5 de diciembre de 2026. La capa propia la midió el constructor del capítulo 4 el mismo día.
>
> Se usa en la página: https://aaramirez.github.io/devops/12-prompts-devops-produccion.html#12-lab-1

La lección del laboratorio está en la base: la imagen completa trae 413 paquetes y la distroless, 14. Un escáner como Trivy o Grype (ejemplos del mercado) compara cada paquete con las bases de vulnerabilidades, y cada paquete que no está es uno que no hay que revisar ni parchar. Pero fíjate en lo que pasa al quitar «usuario» con la base distroless: la etiqueta `:nonroot` ya corre como 65532, pero el Dockerfile no lo dice, el revisor no lo ve y basta con que alguien cambie la base para volver a root sin darse cuenta.

## Prompt para el pipeline: pruebas, análisis de seguridad, firma del artefacto y despliegue con aprobación

### Prompt para la IA: Prompt para el pipeline de integración y entrega

```
Contexto: sigue AGENTS.md. El repositorio ya tiene el Dockerfile del prompt 01. El pipeline corre en GitHub Actions.

Objetivo: .github/workflows/ci.yml, del pull request a producción.
1. Disparadores: pull_request a main y push a main. En el pull request solo las pruebas y la seguridad; publicar y desplegar, solo en main.
2. permissions: contents: read arriba; cada trabajo pide solo lo que usa (id-token: write y packages: write en el de publicar).
3. Cada acción fijada por su SHA completo de 40 caracteres, con la versión en un comentario (actions/checkout@<sha> # v7.0.1). Nada de @main ni @v4.
4. Etapas, cada una falla el pipeline si falla: npm test, npm run cobertura (80 % de líneas), búsqueda de secretos y revisión de dependencias con node cap03_integracion_continua/pipeline.mjs --solo secretos y --solo dependencias --osv.
5. Construir la imagen, etiquetarla con la versión de package.json (nunca latest), generar su SBOM con syft, firmarla con cosign sin claves (OIDC de GitHub) y adjuntar el SBOM como atestación.
6. Desplegar: un trabajo con environment: produccion (aprobación de una persona) que primero verifica la firma con cosign verify, por digest, y luego promueve esa misma imagen.
7. Ningún secreto escrito en el archivo: las credenciales del registro salen de secrets.* o de OIDC.

Restricciones: no agregues acciones que no estén en AGENTS.md; si hace falta una, dilo y espera. No uses || true ni continue-on-error para que algo pase.
Terminado: node cap12_prompts_devops_produccion/revisor.mjs pipeline .github/workflows/ci.yml cumple 8 de 8; un pull request con una prueba rota queda en rojo y no publica nada.
Antes de escribir, dame la lista de trabajos con sus dependencias (needs) y espera mi visto bueno.
```

Los puntos 4 a 6 son el pipeline de los capítulos [3](https://aaramirez.github.io/devops/03-integracion-continua.html) y [6](https://aaramirez.github.io/devops/06-entrega-continua.html): las compuertas que detienen el cambio en el pull request, y la firma y la aprobación que protegen la salida a producción. Los puntos 2, 3 y 7 son de otro tipo: protegen **al pipeline mismo**, que tiene las llaves del registro y de producción.

El punto 3 tiene historia. Entre el 12 y el 15 de marzo de 2025, alguien comprometió la acción `tj-actions/changed-files`, que según el aviso de GitHub usaban más de 23.000 repositorios. Según ese aviso (CVE-2025-30066), los atacantes «modificaron retroactivamente varias etiquetas de versión para apuntar a un commit malicioso», que imprimía los secretos del pipeline en sus logs. Quien usaba `@v35` o `@v44` corrió el código nuevo sin cambiar una línea; quien la tenía fijada por el SHA de un commit anterior, no. La guía de seguridad de GitHub Actions lo dice en una línea: fija las acciones al SHA de un commit. Un asistente escribe `@v4` porque así aparece en casi todos los ejemplos que leyó.

La última línea de las restricciones también tiene motivo. Cuando una etapa falla, el camino más corto para que el pipeline «pase» es `|| true` o `continue-on-error: true`, y un asistente que intenta cumplir el «terminado» puede tomarlo. Hay que prohibirlo por escrito.

*Diagrama: **El pipeline por piezas y el cambio malo que detiene cada una.** Una banda horizontal con dos tramos. En el tramo del pull request, cuatro etapas: pruebas, cobertura, secretos y dependencias. En el tramo de `main`, cuatro más: firma y verificación, plan revisado, aprobación y canario. Debajo de cada etapa, en una tarjeta, el cambio malo que la detiene: una prueba rota del filtro `?canal=`; código nuevo sin pruebas (cobertura bajo el 80 %); una clave `pe_live_` en el código; lodash 4.17.21 con un aviso alto; una imagen cambiada en el registro después de firmarla; un plan que borra la base de datos; un cambio que nadie revisó; la 1.5.0 con 5 % de 503. Una flecha naranja recorre la banda con la nota «cuanto más a la izquierda se detiene, más barato sale».* ([ver el diagrama](https://aaramirez.github.io/devops/12-prompts-devops-produccion.html#12-diagrama-3))

## Prompt para la infraestructura como código: estado remoto, módulos, etiquetas de costo y plan revisado antes de aplicar

### Prompt para la IA: Prompt para la infraestructura en OpenTofu

```
Contexto: sigue AGENTS.md. La infraestructura se escribe en OpenTofu, en infra/. Los módulos del equipo están en modulos/ (artefactos y base_de_datos); reúsalos, no los copies.

Objetivo: la raíz de infra/ para un ambiente (variable ambiente: desarrollo, pruebas, preproduccion o produccion, validada).
1. Estado remoto con bloqueo: backend "s3" con use_lockfile = true, bucket tienda-ejemplo-estado-opentofu, clave pedidos/<ambiente>/terraform.tfstate, cifrado.
2. required_version ">= 1.10" y el proveedor aws fijado con ~> 6.0.
3. default_tags en el proveedor: servicio = "pedidos", ambiente = var.ambiente, centro_costo = "plataforma".
4. La base de datos con el módulo base_de_datos; la clave sale del gestor de secretos (nombre pedidos/<ambiente>/db), nunca escrita en un .tf, un .tfvars ni una salida.
5. Ni access_key ni secret_key: las credenciales vienen del rol del pipeline.

Restricciones: no corras tofu apply. Nada de recursos que se borren y se vuelvan a crear sin decirlo.
Terminado: tofu fmt -check y tofu validate pasan; me muestras tofu plan con el resumen «to add, to change, to destroy» y, si hay algún destroy o replace, lo explicas recurso por recurso; node cap12_prompts_devops_produccion/revisor.mjs infra infra --plan plan.json cumple 6 de 6.
Antes de escribir, dame la lista de recursos que vas a crear y espera mi visto bueno.
```

El **estado remoto con bloqueo** es lo que el [capítulo 7](https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html) mostró con dos personas aplicando a la vez: sin él, el estado vive en una laptop y dos `apply` simultáneos lo corrompen. La documentación de OpenTofu llama al bloqueo nativo de S3 (`use_lockfile`) el mecanismo preferido. Las **etiquetas de costo** son las del [capítulo 8](https://aaramirez.github.io/devops/08-la-nube.html): sin `centro_costo`, la factura de la nube llega con una línea grande que nadie reconoce. Y los **módulos** evitan que el asistente copie la base de datos entera dentro de cada ambiente, con tres copias que después divergen.

El punto que más importa es el del **plan**. Un asistente que cambia un atributo que el proveedor no puede modificar en el lugar (el motor de la base, su nombre, la zona) produce, sin saberlo, un plan que **borra la base y crea una nueva**. El `plan.json` de la demo es justo eso: `aws_db_instance.pedidos` con las acciones `delete` y `create`. En la terminal se ve así, y es la línea que hay que leer antes que ninguna otra:

```
  # aws_db_instance.pedidos must be replaced
-/+ resource "aws_db_instance" "pedidos" {
Plan: 1 to add, 0 to change, 1 to destroy.
```

Por eso el prompt dice «no corras `tofu apply`» y pide que explique cada destroy, y por eso el revisor lee el plan en JSON (`tofu show -json plan.out`) y falla si encuentra un `delete` que nadie anotó.

*Diagrama: **Del código al apply, con el plan en el medio.** Cuatro cajas de izquierda a derecha: los `.tf` que generó el asistente; `tofu plan`, que compara el código con el estado remoto (un cilindro con un candado, el bloqueo); la revisión del plan, donde una persona lee el resumen; y `tofu apply` desde el pipeline. En la revisión, dos tarjetas: arriba, en verde, «Plan: 0 to add, 1 to change, 0 to destroy» (agregar una etiqueta); abajo, en naranja, «Plan: 1 to add, 0 to change, 1 to destroy» con `aws_db_instance.pedidos must be replaced`, y una flecha que vuelve al asistente: «explica este reemplazo o cámbialo». Debajo de todo: «el asistente propone; el plan muestra; una persona decide; el pipeline aplica».* ([ver el diagrama](https://aaramirez.github.io/devops/12-prompts-devops-produccion.html#12-diagrama-4))

## Prompt para la observabilidad: métricas, alertas por objetivos de servicio y su manual de respuesta

### Prompt para la IA: Prompt para las alertas

```
Contexto: sigue AGENTS.md. Prometheus lee /metrics del servicio con job="pedidos". El manual de respuesta es docs/manual-pedidos.md, con las secciones #presupuesto, #errores-5xx, #lentitud y #no-responde.

Objetivo: prometheus/alertas.yml con las alertas de pedidos a partir de sus SLO (no de la CPU ni de la memoria).
1. Reglas de registro con la fracción de 5xx en /api/v1/… a 5 minutos y a 1 hora (sum(rate(...)) or vector(0) en el numerador, para que no quede vacío sin errores).
2. Alerta de consumo rápido del presupuesto (SLO 99,9 %, presupuesto 0,001): las dos ventanas por encima de 14,4 veces el presupuesto, unidas con and, y for: 2m. Severidad urgente.
3. Alerta de lentitud: el percentil 99 de http_peticion_duracion_segundos por encima de 0,3 s durante 10 minutos. Severidad aviso.
4. Cada alerta con labels.severidad (urgente o aviso) y annotations con un resumen de una línea y manual: el enlace a su sección del manual.
5. Explica en un comentario de dónde sale el 14,4.

Restricciones: no inventes métricas: usa solo las de AGENTS.md. Nada de alertas por CPU, memoria o un solo 500.
Terminado: promtool check rules prometheus/alertas.yml pasa; node cap12_prompts_devops_produccion/revisor.mjs alertas prometheus/alertas.yml cumple 4 de 4; node cap10_sre/caos.mjs confirma que un 2 % de 503 pasa el umbral de 14,4 veces.
Antes de escribir, dame la lista de alertas con su umbral y su severidad y espera mi visto bueno.
```

Sin este prompt, un asistente escribe las alertas que se ven en los tutoriales: CPU por encima del 80 %, memoria por encima del 90 %, «hubo un 500». El [capítulo 9](https://aaramirez.github.io/devops/09-observabilidad.html) explicó por qué no sirven: la CPU alta no siempre le duele a un cliente, y un solo 500 entre miles es ruido. Lo que se alerta son los **síntomas**, y el [capítulo 10](https://aaramirez.github.io/devops/10-sre.html) les puso número con el **presupuesto de error**: con un SLO del 99,9 % en 30 días, consumir el presupuesto 14,4 veces más rápido de lo normal gasta el 2 % en una hora, la primera fila de la tabla de «The Site Reliability Workbook» de Google. Las dos ventanas (una hora y cinco minutos) hacen que la alerta llegue pronto y se apague pronto cuando el problema termina.

Dos líneas del prompt son contra la invención. «No inventes métricas»: si el asistente no conoce `http_peticiones_total`, escribirá `http_requests_total`, una regla válida que nunca se dispara porque esa métrica no existe en el servicio, y nadie se entera hasta el día que hacía falta. Y el **manual**: una alerta que despierta a alguien tiene que decirle qué hacer, con el enlace a la sección del `manual-pedidos.md` del capítulo 10.

*Diagrama: **De la métrica al manual.** Una fila de cinco pasos: el servicio expone `http_peticiones_total` en `/metrics`; Prometheus calcula la fracción de 5xx a 5 minutos y a 1 hora; la regla compara las dos con 14,4 × 0,001 y espera 2 minutos (`for:`); la alerta sale con `severidad: urgente`; Gonzalo abre el enlace `manual-pedidos.md#presupuesto` y sigue los pasos. Debajo, en naranja, la versión del prompt corto: «CPU > 80 %» que suena por un pico de un minuto y llega sin manual, con la nota «¿y ahora qué hago?».* ([ver el diagrama](https://aaramirez.github.io/devops/12-prompts-devops-produccion.html#12-diagrama-5))

## Prompt para el despliegue: estrategia progresiva y reversión automática

### Prompt para la IA: Prompt para el despliegue progresivo

```
Contexto: sigue AGENTS.md. El clúster tiene Argo Rollouts y Prometheus en http://prometheus.monitoreo:9090. Espacio de nombres tienda.

Objetivo: el despliegue progresivo de pedidos (despliegue.yaml).
1. Un Rollout llamado pedidos con 3 réplicas, en lugar del Deployment.
2. Imagen por digest (registro.tienda.ejemplo.com/plataforma/pedidos@sha256:…), la misma que el pipeline firmó y verificó. Deja el digest como marcador: lo escribe el pipeline.
3. readinessProbe en /salud/lista y livenessProbe en /salud/vida, puerto 8000; requests de CPU y memoria y límite de memoria; runAsNonRoot.
4. Estrategia canary: 10 %, pausa 5 min; 25 %, pausa 5 min; 50 %, pausa 10 min; luego el 100 %.
5. Un AnalysisTemplate que mide la tasa de 5xx solo de los pods del canario (rollouts_pod_template_hash) cada minuto: successCondition result[0] <= 0.01 y failureLimit 1, para que una medición mala aborte y vuelva a la versión estable sin que nadie intervenga.

Restricciones: no cambies el Service ni el HPA existentes. No uses latest ni etiquetas sin digest.
Terminado: kubectl argo rollouts lint (o kubectl apply --dry-run=server) no da errores; node cap12_prompts_devops_produccion/revisor.mjs despliegue despliegue.yaml cumple 4 de 4; explícame qué pasa, paso a paso, si la 1.5.0 devuelve 5 % de 503 al 25 %.
Antes de escribir, dame el plan de pasos del canario y espera mi visto bueno.
```

Es el canario del [capítulo 6](https://aaramirez.github.io/devops/06-entrega-continua.html), escrito como pedido. La palabra clave es **automática**: un despliegue progresivo en el que una persona tiene que mirar un tablero y decidir volver atrás a las tres de la mañana no es reversión, es una esperanza. El `AnalysisTemplate` mide solo los pods del canario, compara con el umbral del 1 % y, con `failureLimit: 1`, una medición mala basta para abortar.

El punto 2 cierra el círculo con el pipeline. La firma del capítulo 6 protege un digest, no una etiqueta: si el manifiesto dice `pedidos:1.5.0`, el clúster descarga lo que esa etiqueta señale en ese momento, que puede no ser lo que se firmó. Y el último pedido del «terminado», «explícame qué pasa si…», es una forma barata de comprobar que el asistente entendió lo que escribió: si su explicación no coincide con el YAML, algo está mal en uno de los dos.

## Revisar lo generado: el escaneo, el plan y la lista de criterios antes de aplicar

Con los prompts, el asistente devuelve algo parecido a `ejemplos/produccion/`: parecido, no igual, y alguna respuesta olvidará un punto aunque el prompt lo pida. El trabajo termina cuando cada criterio tiene una comprobación y esa comprobación pasa. La lista está en `cap12_prompts_devops_produccion/revisor.mjs`: veintinueve criterios, cada uno con qué se pide, cómo se comprueba y qué prompt lo pide.

| Pieza | Criterios | Además del revisor |
|---|---|---|
| Dockerfile (7) | `etapas`, `base-fija`, `base-minima`, `usuario`, `salud`, `sin-secretos`, `copia-justa` | un escáner de la imagen en el pipeline y cada noche |
| Pipeline (8) | `en-cada-cambio`, `permisos`, `acciones-fijas`, `pruebas`, `seguridad`, `firma`, `aprobacion`, `sin-secretos-pipeline` | un pull request con una prueba rota que debe quedar en rojo |
| Infraestructura (6) | `estado-remoto`, `modulos`, `etiquetas`, `versiones`, `sin-secretos-infra`, `plan-revisado` | `tofu validate` y leer el plan completo |
| Alertas (4) | `alerta-slo`, `sintomas`, `duracion`, `manual` | `promtool check rules` y un experimento de caos |
| Despliegue (4) | `progresivo`, `reversion`, `probes`, `por-digest` | un canario con una versión que falla a propósito |

El revisor busca en el texto de cada pieza una señal de cada criterio. Es una revisión gruesa, a propósito: sirve para que ningún criterio se olvide, no para aprobar un cambio. No comprueba que un digest exista, que el SHA de una acción sea el de la versión que dice el comentario ni que una métrica exista en el servicio. Para eso están las herramientas de la tercera columna y una persona que lee.

Corrido sobre los archivos de los capítulos anteriores (`revisor.mjs --curso`), da 24 de 28, y los cuatro que faltan enseñan algo: el `promover.yml` del capítulo 6 fija sus acciones por etiqueta (`@v4`), no por SHA; la infraestructura del capítulo 7 no lleva etiquetas de costo; y el `Rollout` del capítulo 6 es un ejemplo corto, sin probes y con la imagen por etiqueta. Fueron escritos para enseñar otra cosa, y así llegaría a producción un archivo correcto para su propósito y no para este.

> **Laboratorio interactivo: Arma el pipeline por piezas: activa cada criterio y mira qué cambio malo detiene cada etapa**
>
> Elige qué etapas tiene el pipeline (las del prompt corto, las del prompt del capítulo o las que quieras) y mira qué pasa con ocho cambios malos: una prueba rota, código sin pruebas, una clave en el código, una dependencia con un aviso alto, una imagen alterada, un plan que borra la base, un cambio que nadie revisó y una versión que devuelve 5 % de 503. Cada uno queda detenido en la primera etapa que lo ve o llega a producción, con lo que costaría ahí. Los cambios y las etapas son los de los capítulos 3, 6, 7 y 10; el pipeline es simulado.
>
> El prompt corto trae un pipeline con `npm test || true`: las pruebas corren, pero nunca detienen nada. Por eso no tiene ninguna etapa activa.
>
> Se usa en la página: https://aaramirez.github.io/devops/12-prompts-devops-produccion.html#12-lab-2

El laboratorio muestra que las etapas no se reemplazan entre sí: cada una ve un tipo de error que las demás no ven. Y muestra el orden: lo que se detiene en el pull request cuesta minutos; lo que se detiene en el canario cuesta unos minutos de errores para una parte de los clientes (en el capítulo 6, 1 de cada 400 peticiones); lo que no se detiene, cuesta un incidente.

*Diagrama: **El ciclo de pedir, generar y revisar.** Un círculo de cinco pasos en el sentido del reloj. ① Pedir: el prompt de la pieza, con `AGENTS.md` detrás. ② Generar: el asistente devuelve los archivos y dice «listo». ③ Revisar con la lista: `revisor.mjs` marca lo que falta. ④ Comprobar con las herramientas: el escaneo de la imagen, `tofu plan`, `promtool` y el pipeline en un pull request; en naranja, «el revisor ve el texto, no lo que pasa». ⑤ Volver a pedir lo que falta, citando el criterio y la salida que se vio. Del paso ④ sale una flecha verde hacia afuera: «todo pasa y una persona leyó el plan: se aplica por el pipeline». En el centro: «el asistente no supone los criterios: se piden por escrito y se comprueban».* ([ver el diagrama](https://aaramirez.github.io/devops/12-prompts-devops-produccion.html#12-diagrama-6))

El asistente mismo puede ayudar a revisar, con un prompt que le pida contrastar lo que escribió con la lista **sin cambiar nada** (`prompts/06-revisar.txt`) y buscar lo que el revisor no ve: digests que no puede comprobar, recursos que no existen en el repositorio, comandos que no corrió. La respuesta no se cree a ciegas, pero ordena la revisión. La regla de fondo es la de todo el curso: lo generado entra por el mismo pipeline, con la misma revisión, que lo escrito por una persona.

### Práctica (en la terminal): Pide el Dockerfile a un asistente y revísalo sin Docker

Vas a pedirle a un asistente de IA (el que uses; si no usas ninguno, escríbelo tú) el Dockerfile del servicio de pedidos, revisarlo con el revisor del capítulo y armar su imagen con el constructor del capítulo 4, que no necesita Docker. Desde la carpeta `pedidos-devops` (si no la tienes, las tres primeras líneas de la primera práctica del [capítulo 2](https://aaramirez.github.io/devops/02-git.html) la descargan), primero mira las dos versiones del capítulo:

```
node cap12_prompts_devops_produccion/revisor.mjs dockerfile cap12_prompts_devops_produccion/ejemplos/demo/Dockerfile
node cap12_prompts_devops_produccion/revisor.mjs dockerfile cap12_prompts_devops_produccion/ejemplos/produccion/Dockerfile
```

1. Copia en el asistente el contenido de `cap12_prompts_devops_produccion/prompts/07-practica-dockerfile.txt` (si es un chat que no ve tus archivos, pega antes `AGENTS.ejemplo.md` y `cap04_contenedores/Dockerfile`). Revisa su plan, dale el visto bueno y guarda lo que devuelva en `cap12_prompts_devops_produccion/practica/Dockerfile` y `practica/Dockerfile.dockerignore`.
2. Revisa tu Dockerfile:

```
node cap12_prompts_devops_produccion/revisor.mjs dockerfile cap12_prompts_devops_produccion/practica/Dockerfile
```

3. Arma su imagen con el constructor del capítulo 4 y compara con la del ejemplo de producción:

```
node cap04_contenedores/construir.mjs --dockerfile cap12_prompts_devops_produccion/practica/Dockerfile --contexto .
node cap04_contenedores/construir.mjs --dockerfile cap12_prompts_devops_produccion/ejemplos/produccion/Dockerfile --contexto .
node cap04_contenedores/construir.mjs --limpiar
```

4. Si un criterio sale en `NO`, vuelve a pedirlo citando el criterio y la línea que imprimió el revisor, y repite el paso 2.

**Qué observar:** la demo imprime `cumple 0 de 7` con los siete criterios en `NO`, y el ejemplo de producción, `cumple 7 de 7`. El constructor arma la del ejemplo con 3 capas propias de 30,7 kB (los datos, `package.json` y el servidor) sobre la base distroless, y avisa que no ejecuta el `RUN` de las pruebas. En tu Dockerfile, anota **qué criterios cumplió la primera respuesta y cuáles tuviste que volver a pedir**: los que más se escapan suelen ser el digest (o un digest que el asistente no puede respaldar), el chequeo de salud sin `curl` y el `.dockerignore`. Si el constructor dice que no conoce una instrucción (por ejemplo `ADD`), pregúntale al asistente por qué la usó: el Dockerfile del curso no la necesita. El tamaño completo y las vulnerabilidades de la imagen se ven con Docker y un escáner; aquí, el laboratorio 1 muestra lo que el capítulo 4 midió. El resultado depende del asistente y del día; lo que decide es lo que imprimen el revisor y el constructor.

> **En la práctica.** En un equipo que trabaja así, el archivo de instrucciones vive en la raíz del repositorio y se revisa como cualquier código, y los prompts por pieza se guardan juntos y se mejoran cada vez que un asistente olvida algo. El revisor, o uno parecido, es una etapa más del pipeline, y corre igual si el cambio lo escribió una persona o un asistente. El asistente trabaja con credenciales de desarrollo: puede correr `tofu plan` contra un ambiente de pruebas, pero el `apply` de producción solo lo hace el pipeline, después de que una persona lea el plan. Las alertas y el canario que generó se prueban con un experimento de caos antes de confiar en ellos, como en el capítulo 10.

## Lo que te llevas

**La infraestructura generada se revisa como código: plan, escaneo y reversión antes de aplicar.** Un prompt corto da archivos que funcionan una vez, en una máquina: una imagen enorme como root con la clave adentro, un pipeline que no detiene nada, el estado en una laptop, alertas que suenan sin decir qué hacer y un despliegue sin vuelta atrás. Cada pieza se pide por escrito. El archivo de instrucciones dice lo que vale siempre: ambientes, comandos, el contrato del servicio, las convenciones y, sobre todo, lo que no se toca. El prompt del Dockerfile pide dos etapas, base mínima con digest, usuario sin privilegios y salud sin `curl`. El del pipeline pide compuertas que fallen de verdad, permisos mínimos, acciones fijadas por SHA, firma y aprobación. El de la infraestructura pide estado remoto, módulos, etiquetas de costo y ningún `apply`. El de las alertas, el presupuesto de error con su manual. El del despliegue, un canario que vuelve solo. Al final, veintinueve criterios y la revisión que no se salta: el revisor ve el texto; el escaneo, el plan y el canario ven lo que pasa. Ese es el cierre del curso: el camino de la 1.5.0, del commit a producción, termina como algo que se puede describir, pedir, generar y comprobar por escrito.

## Pruébate

### Pruébate

- **¿Por qué `FROM node:latest` es un problema aunque la imagen funcione hoy?**
  Respuesta: Porque `latest` puede apuntar mañana a otra versión de Node, y la imagen completa trae cientos de paquetes que un escáner tiene que revisar. Se fija por versión y digest, sobre una base mínima.
- **¿Por qué una clave en `ENV` es peor que una en el código del servicio?**
  Respuesta: Las dos están mal, pero la de `ENV` queda en la configuración de la imagen: cualquiera que pueda descargarla la lee con `docker inspect`, sin abrir un archivo.
- **¿Qué enseñó el caso de `tj-actions/changed-files` en marzo de 2025?**
  Respuesta: Que una etiqueta como `@v35` puede cambiar de commit sin que el repositorio que la usa cambie una línea. Fijar las acciones por SHA hace que el pipeline corra siempre el código que se revisó.
- **¿Qué línea de `tofu plan` hay que leer antes que ninguna otra?**
  Respuesta: El resumen «to destroy» y cualquier recurso marcado «must be replaced»: un cambio pequeño en el código puede borrar la base de datos y crear otra vacía.
- **¿Por qué el prompt de las alertas dice «no inventes métricas»?**
  Respuesta: Porque una regla con una métrica que no existe es válida y nunca se dispara: nadie se entera hasta el día que hacía falta.
- **Si el revisor da 29 de 29, ¿ya se puede aplicar?**
  Respuesta: No necesariamente: el revisor busca señales en el texto. Falta comprobar que los digests existen, que el plan no destruye nada, que el escáner no encuentra vulnerabilidades graves y que el canario revierte de verdad.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es SLSA y qué niveles define para la procedencia de un artefacto? ¿En cuál quedaría el pipeline del prompt 02?
   Pista: busca «SLSA build levels provenance».
2. ¿Cómo mantienen equipos como el de Gonzalo los digests y los SHA al día sin hacerlo a mano?
   Pista: busca «Dependabot GitHub Actions SHA pinning» y «Renovate pinDigests».
3. ¿Qué es «policy as code» y cómo podría un pipeline rechazar un plan de OpenTofu que borra una base de datos sin que una persona lo lea?
   Pista: busca «Open Policy Agent Conftest terraform plan».
4. ¿Qué permisos debería tener un agente de código que trabaja sobre un repositorio de infraestructura, y cómo se los limita?
   Pista: busca «least privilege AI coding agent credentials sandbox».
5. ¿Qué es un *Model Context Protocol* y qué cuidados pide conectar un agente a un clúster de Kubernetes o a la consola de la nube?
   Pista: busca «Model Context Protocol Kubernetes read-only».

## Para saber más

### Para saber más

- [AGENTS.md](https://agents.md/) · el sitio del formato abierto de archivos de instrucciones para agentes de código, en inglés
- [Docker: Building best practices](https://docs.docker.com/build/building/best-practices/) · varias etapas, bases fijadas por digest y usuario sin privilegios, en la documentación de Docker, en inglés
- [Secure use reference de GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use) · fijar acciones por SHA y dar permisos mínimos al token, en inglés
- [Aviso de CISA sobre tj-actions/changed-files](https://www.cisa.gov/news-events/alerts/2025/03/18/supply-chain-compromise-third-party-tj-actionschanged-files-cve-2025-30066-and-reviewdogaction) · el compromiso de marzo de 2025 y lo que pidió hacer, en inglés
- [Alerting on SLOs](https://sre.google/workbook/alerting-on-slos/) · el capítulo de «The Site Reliability Workbook» con la tabla de 14,4, 6 y 1, en inglés
- [Argo Rollouts: Analysis](https://argo-rollouts.readthedocs.io/en/stable/features/analysis/) · cómo un análisis aborta un canario y vuelve a la versión estable, en inglés
