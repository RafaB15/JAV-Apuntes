# Recursos

- CPU
- RAM
- Disk
- Network

# Aprovisionamiento

- Bare Metal
	- La compu a secas. 
	- Directamente correr en tu hardware
	- Por ahí te interesa si es que tenés un servicio dedicado, solo una app.
	- Por razones de seguridad.
	- Algo más cerca del hardware.
- Virtual Machines
- Containers
- No tods las apps están adaptadas a la tecnología de containers. 
	- Uuna app escrita en c++ hace 15 años con problemas de dependencia y cosas de estado es más difícil pasar a un container que a una máquina virtual.
	- Depende mucho del contexto y si queremos pagar el costo de adaptarnos para usar la nueva tecnología
	- En despe hasta hace 2 3 años corría todo en máquinas virtuales, y después empezó a adoptar la tecnología de containers y adaptar las apps para que puedan correr en containers
		- A veces es simple, dockerfile
		- A veces hay que reescribir la mitad de la aplicación y es muy costoso.
		- Hoy la mayoría corre en containers
	- Cada tecnología tiene un nivel diferente de administración y gestión que tienen distinto costo.
		- Quien lo gestiona.
	- También hay que pensar en los recursos. La forma en la que una VM y un container usa recursos es distinta. 
		- VM los tiene asegurados
		- Container no tanto. A veces no tenés todos los cores asegurados. Hay que configrar
	- Mientras más capas tenés se pueden abrir más huecos. Hay que tener en cuenta.

![[Pasted image 20240924101609.png]]

## On-premise vs Cloud

![[Pasted image 20240924102805.png]]

![[Pasted image 20240924103401.png]]


- Zona de disponibilidad
	- Datacenters que están en una parte geográfica pequeña.
	- La idea es que los datacenters estén conectados entre sí para enfrentar problemas.
	- En una región hay muchas zonas de disponibilidad

![[Pasted image 20240924103721.png]]

![[Pasted image 20240924103850.png]]


# Plataforma

- Lugar donde esté corriendo el programa.
## Tráfico

![[Pasted image 20240924104048.png]]

- BGP se puede usar para redireccionar en caso de que se te caiga un load balancer y quieras redirifir a otro load balancer.

## Load Balancing
- Podríamos tener balancers diferentes por responsabilidad o incluso por aplicación.
- Centralizado no significa una sola réplica, pero sí que todo el ecosistema de aplicaciones pasa por un punto.
- Centralizado es más fácil de mantener.
- Despegar pasó de load balancing centralizado a distribuido.

![[Pasted image 20240924111117.png]]


# Service Mesh

- ES una capa de infraestructura que se agrega a un stack de aplicaciones y se encarga de abstraer cierta lógica que capaz tenían las aplicaciones y las resuelve esta capa.

![[Pasted image 20240924113250.png]]
- Middleware en esteroides
- Service discovery:
	- Si se levanta una nueva instancia de un servicio tiene que ser conocido por los otros para mandarles cosas
	- Cuando en un docker compose podemos referirnos a un container por su nombre en vez de ip es gracias al service discovery. Es medio mágico.
- Service Mesh routing
	- Hacer que llegue mejor el tráfico.


![[Pasted image 20240924114405.png]]

# Delivery

- Se puede analizar cada layer de DOcker para fijarnos en qué vulnerabilidades puede tener cada capa de Docker image.
- ES un escaneo de seguridad.
- Test
- Build
- Security Scan
- Deplyment & Configuration
- Traffic ROllout
![[Pasted image 20240924115608.png]]

Build (imagen jeje)

![[Pasted image 20240924120011.png]]

- Tenemos que ver si algo es fácil de explotar.

## Deployment: Rolling Update

![[Pasted image 20240924120814.png]]

- De las instancias que tenemos, bajamos de a uno y las vamos actualizando de a poco para que vayan teniendo las nuevas versiones.
- Si encontramos un error muy tarde tendremos que hacer un rollback de muchas instancias, lo cual no es muy sencillo.
- Si encontramos el error temprano vamos a hacer el rollback rápido.

## Deployment: BLue/Green

![[Pasted image 20240924121501.png]]

- Busca modificar la dirección a la que manda información al load balancer.
- La ventaja es que el rollback es muy simple
- La desventaja es que tenés el doble de servicios deployados. También hay dificultades relacionadas a la disponibilidad cuando tenemos que deployar estas cosas.
- Más fácil rollback que rolling update pero más costosa por tener más cosas levantadas.

## Deployment: Canary

- Se manda a solo algunos usuarios a que usen las nuevas versiones para testear.
- Definimos el porcentaje del tráfico que queremos mandar a la nueva versión.
- Rollback rápido.
- No es como el rolling update porque al load balancer podemos decirle cmom dsitribuir. Y podemos poner nuevo hardware para la nueva versión.
- Es menos disruptivo que blue green, pues no pasás todo el tráfico a lo nuevo. Solo un porcentaje hasta saber que está todo bien. 
- Te da más poder de monitoreo.

![[Pasted image 20240924122109.png]]



![[Pasted image 20240924122736.png]]

## Observability

![[Pasted image 20240924123422.png]]

- Net data es para el estado de los recursos.

### Logs

![[Pasted image 20240924123626.png]]

- En despe tenemos apps que loguean 300Gi por día de logs

# Continuous Profiling

- Uso de CPU
- Alocación de memoria
- Sincronización de hilos y bloqueos
- Te permite ver en qué llamada estás demorando más de lo que esperas.
	- En la imagen tardaron 25 minutos un conductor.
		- Mínimo poner un timeout.
- 

![[Pasted image 20240924124736.png]]

# Traza

![[Pasted image 20240924125255.png]]

- El interés no está puesto en un servicio, sino en la traza de la request
- Intenta resolver en qué servicio consumió la mayor parte del tiempo el camino de la request.
- Si falló un request, quién fue el responsable.
- Nosotros le decimos X-UOW, pero otros dicen TRACE-ID.
![[Pasted image 20240924125607.png]]

![[Pasted image 20240924125832.png]]

## Alertas

![[Pasted image 20240924125858.png]]

## Recursos y su contexto

![[Pasted image 20240924130111.png]]

## Troubleshooting: Ejecución de comandos remotos

![[Pasted image 20240924130634.png]]

# Escalado

- No es igual el marketing cuando programás un periodo de ofertas que cuando te cae de la nada mucha demanda.
- El escalado se refiere a como 

![[Pasted image 20240924140722.png]]
![[Pasted image 20240924140854.png]]

- Si tuviéramos muchos recursos, pero no tengo tanto tráfico, estoy pagando igual por ellos mientras están ociosos. 

- Ventajas del escalado
	- Capacidad elástica
	- ES automatizado -> reduce la intervención manual
	- Uso variable de recursos -> ahorro de costos.

![[Pasted image 20240924141725.png]]

- Vertical menos costoso, pero más limitado.
- Horizontal requiere coordinación.
- Preferimos escalado horizontal para cosas que no tienen estado, pero igual se puede usar.

## Autoscaling

- Definición de la métrica a evaluar
	- A qué queremos atar el escalado?
		- Recursos usados actualmente
		- Cantidad de requests
		- Cantidad de ventas puede ser
- Threshold
	- Cuando llega a un porcentaje levanto otras instancias para bajarlo.
- HA (Horizontal Autoscaling):
	- Politicas de EScalado / Desescalado
	- Cnatidad mínima y máxima de réplicas
- VA (Vertical Autoscaling): Cantidad mínima y máxima de recursos.
- Podemos hacer autoescaling para que nos den nuevas instancias, pero los que definen la manera en la que se distribuye el trabajo luego somos nosotros.
- DEsventajas
	- A veces tenemos que hacer que nuestro código soporte el autoscaling.
	- Tiene conocimiento profundo de como utilizar los recusos de la aplicación.
	- ES algo iterativo.
# Object Storage

![[Pasted image 20240924145242.png]]

- Lugar donde guardo archivos binarios
	- Música videos archivos etc.
- Me da un servicio de metadata.
- Los indexa de la forma que yo quiera.
- Hecho sobre un storage distribuido y no tengo límite.
- Se me garantiza que puedo acceder a estos datos todo el tiempo.
	- La garantía de disponibilidad es un montón
- AMAZON S3
- MINIO

- Si tenemos nuestro código corriendo en amazon de estados unidos, entonces si nuestros clientes están muy lejos entonces tendrán que ir hasta ahí para obtenerlo.
	- Usamos una CDN (content delivery networl). Ponemos otros servidores de los que no soy dueño sino que hay otra empresa que se dedica a esto, que pone servidores cerca de los usuarios.

![[Pasted image 20240924151122.png]]
![[Pasted image 20240924151231.png]]