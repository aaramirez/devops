---
titulo: "Infraestructura como código"
curso: "DevOps"
posicion: "Capítulo 07 de 12"
url: https://aaramirez.github.io/devops/07-infraestructura-como-codigo.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
