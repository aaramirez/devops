---
titulo: "Orquestación con Kubernetes"
curso: "DevOps"
posicion: "Capítulo 05 de 12"
url: https://aaramirez.github.io/devops/05-kubernetes.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
