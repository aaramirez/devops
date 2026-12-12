---
titulo: "Tabla de contenido"
curso: "DevOps"
url: https://aaramirez.github.io/devops/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
