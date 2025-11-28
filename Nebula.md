![[Pasted image 20240925095357.png]]

![[Pasted image 20240925100051.png]]

- Claudia tenía como premisas trabajar sobre máquinas virtuales.
	- Adentro por ahí se podían correr containers, pero el punto de entrada era siempre una máquinas virtuales.
	- Load balancers centrales
		- Uno desarrollado interno llamado Conductor 
		- UNo de otra empresa llamado F5
- Había datacenter en Argentina pero muy pequeño.
- Era en Miami porque estaba alquilando un datacenter que ya existía? No sé, era más fácil comprar. No es que lo creó de cero.
	- También en Argentina había muchas reestricciones.
- Era más fácil comprar servidores.
- Estaba cerca del lugar del que salían más redes a internet de donde iba para todos los países.

- Se usaron más tecnologías adaptadas a la nube

![[Pasted image 20240925103732.png]]

# Nebula

- Soporta containers nativos.
- Uso de recursos eficiente para minimizar costo.
- Herramientas open source
- CouldIA monolítico. Nuevas features costoso.
- Nube pública en AWS
- Brinda:
	- Ambientes y regiones
	- Gestión de tráfico
	- Delivery (BLue Green deployment)
	- Secretos
	- Observability & troubleshooting
	- Orquestración de containers
	- NUevas abstraccioines
- Apps de Nebula hecho en Gocito.

![[Pasted image 20240925105407.png]]


![[Pasted image 20240925105922.png]]

![[Pasted image 20240925110137.png]]

![[Pasted image 20240925110317.png]]

# Interacción con Nebula

- App de línea de comandos EBULACTL
- API-Gateway
- En vías de tener una UI.

![[Pasted image 20240925110433.png]]
## Inmutabilidad

- La infraestructura ya no es mutable como una máquina virtual.
- Ayuda a escalar horizontalmente.
- ES mejor que todo esté definido en el paquetito. SI vamos actualizando y nos faltó una máquina entonces se pueden dar problemas raros.

![[Pasted image 20240925110607.png]]

- Si nos podemos desacoplar del ambiente en el que nos ejecutamos, entonces no tenemos que hacer el mantenimiento.


![[Pasted image 20240925111151.png]]


## Kubernetes

- Tenés diferentes aplicaciones ejecutándose que tienen diferentes requerimientos de infraestructura.

![[Pasted image 20240925111444.png]]

- La cerca es como una máquina virtual. Dentro hay aplicaciones que comparten recursos.

![[Pasted image 20240925111611.png]]
## Donde corre todo

![[Pasted image 20240925111705.png]]

- Pod unidad mínima de Kubernetes
	- Podemos poner containers en pods
	- Es buena práctica un nodo por pod.
- Node sería como una máqunia virtual.
- Estas son abstracciones para orquestrar. 

# Abstracciones

![[Pasted image 20240925114452.png]]

- Grupo
	- Grupo de servicios
- Aplicación
	- Un producto o sistema que ofrece un grupo
- Servicio
	- Aplicación que desarrollamos.

## Entornos

![[Pasted image 20240925114614.png]]

- En la pag está prod
- Test es cuando queremos probar algo. 
	- Puede consumir cosas que también estén en test. 
	- No le podemos pegar a prod desde aquí
	- No es tan estable porque otras apps pueden estar testeando cosas
- Sandbox es una copia fiel de lo que existe actualmente en producción
	- Es más estable, porque puede pegarle a tu app en test pero el resto es como está en prod.
	- Como sandbox es la copia de prod, entonces solo le pedís que le peguen a tu api en vez de a la réplica de prod. 
	- Si pasás a sandbox desde test directamente, te tenés que comprometer a que eso representa lo de prod. ES responsabilidad nuestra cumplir el contrato.

- Los que prueban las nuevas features somos nosotros y los servicios que consumen nuestra aplicación.
# Service Mesh

![[Pasted image 20240925120041.png]]

- Queremos que los servicios que necesitan consultar mis servicios lo conozcan.
	- Antes cada servicio en despe tenía la potestad de mandar mensajes a todos los servicios., lo cual no tiene mucho sentido.
	- Con el service mesh puedo delimitar el conocimiento o pasaje de datos entre servicios.
	- Tenemos una app llamada APT y en esta nos tenemos que registrar para que nos den permiso para conocer un servicio.
- Flecha verde ambos nos conectamos en APT y se dieron permiso para interactuar.
	- Vos das permiso a otro para que te pegue
- La flecah roja muestra que ppod service B nunca dio permiso para que lo conozcan.
- Sirve este esquema de permisos granulares para que no nos peguen sin avisarnos y nos puedan hacer DDoS.
- Cuantas menos cosas tienen acceso a mi, más seguro soy.
	- Principio del mínimo privilegio


## Control de Accesos

![[Pasted image 20240925121404.png]]

- Si queremos salir a gogle también está controlado por ejemplo.
- Si su app lo necesita, se crea un access control group. Son como salidas del servicio hacia internet.
- Si le pegamos a apps internas seguimos en nebula. Si necesitamos salir a una api externa entonces también la ponemos aquí.


## Deployment Template

![[Pasted image 20240925122048.png]]

- Hacemos un deployment template que va a declarar lo que necesitan y la plataforma lo intentará crear.

![[Pasted image 20240925122408.png]]

- Luego tenemos un deployment group. 
	- Si necesitamos deployar dos versiones del servicio al mismo tiempo tenemos una abstracción de deployment group.
	- En uno tenemos un deployment template que define un grupo. Dentro podemos tener réplicas de nuestra aplicación para alta disponibilidad.
	- Podés hasta tener diferentes versiones de tu app en test.



## Config y secretos

- (En la imagen creo que secretos no debía estar).
- Por si el ciclo de vida de nuestra aplicación no es el mismo que el de nuestra configuración, entonces podemos tenerlo en otro lugar.

![[Pasted image 20240925142806.png]]

## Storage

 - Ephemeral Storage
 - Amazon S3.
 - Bases de datos se encarga cloudia todavía.
	 - Bases de datos en máquinas virtuales no es lo mismo que bases de datos en containers
	 - También aplicaciones que tienen estado es complicado.
 ![[Pasted image 20240925143554.png]]


- Abstracciones:
	- COntactos:
		- Alguien tiene que ser owner de todo. Es la primera persona a la que vamos a buscar si es que algo está mal.

![[Pasted image 20240925144510.png]]

- En nébula escalamos horizontalmente.


## Horizontal Autoscaling

![[Pasted image 20240925145924.png]]

- Hay un threashhold para saber desde cuando replicamos las instancias.
- Keda automatiza el autoescalado mediante eventos.
	- Se fija en las métricas y se encarga de escalar y desescalar dependiendo de esto.
	- Si no estuviera Keda, el autoescalado no estaría automatizado
	- Keda habla con Kubernetes.

![[Pasted image 20240925150228.png]]

- Cada año salen cosas nuevas. Por ahí algo que Kubernetes no ofrece nativamente es resuelto por otras aplicaciones. Keda resuelve parte del autoescaling que por ahí no es tan rico en funcionalidades en Kubernete. Te permite incrementar la canitdad de estímulos para disparar el autoescaling.

# Práctica

## Gestionar el servicio

- `nebulactl`
- Requiere autenticación con el usuario de **red**. rafael.berenguel@ar.infra.d

![[Pasted image 20240926093737.png]]

- Kubernetes maneja el espacio de clusters en donde corren vm en donde corren containers.

![[Pasted image 20240926094015.png]]

- Te da la ayuda dependiendo del contexto.

- Creación de contacto de tu aplicación
	- Define quién es el dueño de la aplicación

![[Pasted image 20240926094230.png]]
. Createa application
- Grupo al que pertenece (entidad más arriba)
- NOmbre
- it-owner
	- Tema costo. QUien es responsable
- email
- descripción
- contactos

![[Pasted image 20240926094410.png]]

- Servicio
	- Aplicación es agrupación de servicios
	- Nombre del servicio
	- NOmbre de la aplicación
	- REpo de github
	- Criticidad
	- Descripción
	- Procedimiento de alerta

![[Pasted image 20240926094434.png]]

- Configurar las métricas
- Documento en el que decimos lo que queremos del servicio
	- Réplicas
	- Cuantos recursos queremos
	- Triggers para escalar
	- 

![[Pasted image 20240926094739.png]]



- Kubernets usa conceptos de milicores.
	- 1k millicores es 1 core
	- Unidad de tiempo que le asigna la cpu a nuestro servicio
	- SI asignamos 1 core va a vivir tanto para que tenga eso
	- Cloudia solo te dejaba poner mínimo un core, Nebula te deja poner menos para no desperdiciar recursos.
		- Cloudia manejaba el concepto de flavours, que tenía adentro ram y core, los empaquetaba, entonces tenías distintas combinaciones.
		- EN Nebula ram y core son independientes
- Se pone cantidad de réplicas
- El healthcheck lo ponemos para definir que automáticamente se le pague al healthcheck cada cierto tiempo.
- Nebula ofrece blue green. Quiere ofrecer canary en el futuro.
	- Vos seteás cuanto tiempo en el blue green hasta que se borra el blue.
- Desired size = réplicas
- Prometheus nos da un lenguaje para hacer queries. Con eso podemos generar métricas en nuestro servicio, de manera de hacer custom triggers. PROMQL.

![[Pasted image 20240926100911.png]]

- Buildear un servicio
	- Valida cosas de SOX.
		- Se chequea el proceso de aprobaciones
	- POdemos poner le flag --follow.
	- Si generamos un tag y lo buildeamos no lo podemos volver a rebuildear ese tag
		- SI queremos cambiar algo la plataforma no lo toma. Hay que cambiar el tag
	- Pipeline id es el proceso de ejecución y con eso trackeamos todo.
- A veces nos auditan empresan del exterior. 
	- Borrar el tag es malo para esto. NO te deja verificar.
	- Tenés que garantizar que lo deployado coincide con el docker.
	- La versión que está deployada debe tener un tag en github.


![[Pasted image 20240926101920.png]]
- SI nos olivdamos del follow podemos hace get pipeline-logs
- Al builder, se convierte en una imagen. Esa imagen luego se escanea. Si se encuentra alguna vulnerabilidad y se concluye que es más riesgoso que los beneficios que nos podría dar, entonces no te permite deployar.
- La imagen pasa por un proceos de scoring por le equipo de seguridad de despegar. SI hay alguna vulnerabilidad que se nos indique como muy alta, pero para despe no lo sería tanto según ellos, te lo pueden bajar.
- Nebula usa un servicio de scanneo de AWS que se conecta a algo open source, y luego pasa por el proceso de scoring que es automático.


![[Pasted image 20240926102746.png]]

- Deploy
	- JUpiter parece ser el único cluster actualmente.

![[Pasted image 20240926103301.png]]

## Acceder a nuestro servicio

- us east 1 es por aws. Es la versión linda de acceder.
- DEreacha es a través de un load balancer de entrada a la plataforma.
- A la izquierda ponemos el nombre del dominio en la url, a la derecha le ponemos eso en el header.
- También seteamos en headers el ambiente por ejemplo de sandbox.
- EL override es si tenemos dos y queremos ir a uno específico.

![[Pasted image 20240926103445.png]]

### Nombre corto

- Dentro de nebula podemos llamar a nuestros servicios por su nombre

### Contrato obligatorio

- Se tiene que cumplir para usar nebula.

![[Pasted image 20240926104051.png]]

- Usamos grafana para observability

![[Pasted image 20240926104427.png]]

- Normalmente estaremos en home dashbords y otra jeje.

## Troubleshootin

- NEbula nos deja hacer operaciones contra el container

![[Pasted image 20240926110307.png]]

![[Pasted image 20240926110324.png]]

![[Pasted image 20240926110531.png]]