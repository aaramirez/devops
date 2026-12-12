---
titulo: "La nube: cómputo, almacenamiento, redes y costos"
curso: "DevOps"
posicion: "Capítulo 08 de 12"
url: https://aaramirez.github.io/devops/08-la-nube.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
