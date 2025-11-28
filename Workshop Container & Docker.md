# Contenedores

- Virtualización a nivel de sistema operativo
	- El container se basa en las funciones nativas del Kernel para ejecutar lo que necesitan.
- Aislamiento de aplicaciones (Seguridad)
	- Cada contenedor ve sus recursos, sus procesos, y está aislado del host en sí 
- Empaquetamiento
	- Tenés una imagen base que es como un template
	- Es imagen tiene lo necesario que necesitás correr en el contenedor
- Portabilidad
	- Cuando tenés una imagen, que es el template.


![[Pasted image 20240923094859.png]]

- Con el hypervisor cada vertical tendría un sistema operativo entero
- Por el lado de los containers, comparten el sistema operativo donde empieza a correr el container engine (docker, containerd), y arriba están los containers que solo tienen lo que necesitan correr. Todo el resto, el grueso, es del sistema operativo normal.


## Receta para un Container

- Namespace -> Visibilidad
	- Tu container (grupo de procesos del container) sólo ve un espacion de procesos de ese mismo container.
	- Te limitás a tu namespace
	- Nmaespace de usuario, de red, de mount.
- ControlGroup (cgroup) -> Recursos
	- Cuanta CPU tiene disponible tal container
	- Cuanta RAM le puede asignar a un container
	- En un container podemos correr N procesos y van a compartir los recursos del control group
- chroot -> FileSystem
	- Cuando creamos un container le tenemos que decir que el root de su filesystem es un pedacito del host
	- chroot cambia el root del filesystem a este directorio.


# Docker

## Dockerfile

- Archivo para crear imágenes

## Nos permite

- Automatiza el empaquetado, entrega y despligue de aplicaciones de forma portable.
- Ejecutar aplicaciones de forma aislada.
- COntrolar el ciclo de vida de la aplicación
- Generar ambientes de tests locales de forma rápida

## Arquitectura

- Docker client
	- Le envía peticiones al daemon
	- Es una herramienta de línea de comando.
	- Le pedimos al daemon que ejecute un contenedor, cree una imagen.
- Docker daemon
	- Recibe peticiones del client
	- Cuando le pedimos que cree una imágen se encarga de crear las capas necesarias.
- Docker objects
	- Images
	- Containers
	- Networks
		- Si uno se para dentro de un contenedor, la red es lo que ve este contenedor.
		- Podemos setearla para que vea a otros containers.
	- Volumes
		- Nos deja montar carpetas como parte de su filesystem.
- Registry

![[Pasted image 20240923100315.png]]

## Como crear mi propia imagen

### Dockerfile

- Archivo para construir y configurar una nueva imagen
- Permite ser versionado y servir como documentación
- Algunas instrucciones

![[Pasted image 20240923101021.png]]


### Image Layers

- Cada paso en el dockerfile se corresponde con una layer
- En la imagen final vamos a tener la última layer.
- Al correr el contenedor tendremos un read-write layer, para modificar cosas. Pero al parar el container, sólo nos quedaremos con la layer 4 sin alterar.

![[Pasted image 20240923101249.png]]
![[Pasted image 20240923101138.png]]

### Layers cache
- El orden de los comandos importa, porque podremos re utilizar las caches de layers
- Si cambiamos algo, vamos a estar re buildeando nuestras dependencias.
- Si hacemos cambios en el código, no queremos que nos haga rebuildear todo.
- Si estructuramos bien nuestro dockerfile, podemos re utilizar esto

![[Pasted image 20240923101408.png]]

- Si agregamos algo en nuestro dockerfile, lo queremos poner en el lugar en donde nos genere modificar la menor cantidad de layers posibles.

![[Pasted image 20240923101138.png]]

- Acá por ejemplo, cachea el pom que estamos copiando, si cambiamos el pom entonces hay que copiarlo de nuevo y se vuelve a construir.
- **En el dockerfile ponemos lo que cambia con menos frecuencia arriba, y lo que cambia con más frecuencia abajo.** Todo depende de las dependencias de las diferentes instrucciones.
- Si buildear una imagen tarda 15 minutos, no querés que te lleve tanto tiempo cada vez.


### Dockerfile - Multistage

- Dockerfiles más legibles
- Imágenes finales más livianas
- Builds más rápidos

![[Pasted image 20240923102857.png]]

- Cada FROM es un **stage** y lo podemos renombrar con la instrucción de AS.
- En el eejmplo, el Stage de build te genera la imagen de java con maven
- Luego en final, se crea la imagen final que vamos a usar. Copiamos un archivo del build anterior, pero no nos quedamos con todo el ambiente de maven.
- Es más para que la imagen final sea mucho más liviana y tenga solamente lo necesario para correrse, pero los tiempos de buildeo me imagino que son los mismos.
- Tener menos cosas en el container ayuda en temas de seguridad, porque mientras más pequeño el container menos vulnerabilidades.
- Si queremos ejecutar el container con maven lo tendríamos que tener en el container. Por eso acá corremos con el jar.
- En nebula tenemos imágenes base jeje.

## Docker Hub

- REgistry publico con imágenes

## Amazon ECR Public

- REgistry publico de amazon
- Como tenemos convenio con ellos nos conviene usarlo
- Tiene todas las imágenes oficiales de docker que están en el registry.

# Comandos

- `docker pull <imagen>[:<tags>]`: Descarga una imagen (tag opcional)
- `docker images`: Muestra una lista de todas las imagenes
- `docker run <imagen>`: Inicia un nuevo contenedor desde una imagen
- `docker ps`: Muestra una lista de contenedores en ejecución
	- `docker ps -a`: Muestra una lista de todos los contenedores
- `docker stop <container>` Detiene un contenedor en ejecución
- `docker start <container>` Restart un container
- `docker rm container`
- `docker logs <container>`: Muestra logs de un contenedor
	- Loggueamos a stdout para que nebula lo agarre directamente
- `docker cp <file> >container>: /<path_container>/<file>`
- `docker exect -it <container> /bin/bash` Para usar bash dentro de un contenedor en ejecución.
- `docker build`
	- Si queremos que comparta la red de la computadora al build hacés `--netwrok host`