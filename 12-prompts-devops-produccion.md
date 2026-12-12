---
titulo: "Prompts para generar infraestructura y entrega de producción"
curso: "DevOps"
posicion: "Capítulo 12 de 12"
url: https://aaramirez.github.io/devops/12-prompts-devops-produccion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
