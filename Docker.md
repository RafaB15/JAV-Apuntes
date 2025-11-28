# Conceptos Fundamentales

## Kernel o Núcleo

- El núcleo o kernel es la parte central de un sistema operativo y es el que se encarga de realizar toda la comunicación segura entre el software y el hardware del ordenador.
## User Space

- Es todo el código de un sistema operativo que vive fuera del Kernel.

![[Pasted image 20240922224508.png]]
## Host Machine

- Una computadora donde un Hypervisor ejecuta una o más Virtual Machines

## Guest OS

- Es un sistema operativo instalado en una máquina virtual, diferente al del Host.
	- Como una Mac puede tener una virtual box con Windows
## Hypervisor Virtualization

- Un Hypervisor (Virtual Machine Monitor, VMM, Virtualizer) es un software, firmware o hardware que crea y ejecuta máquinas virtuales.
	- Permite que emulemos un hardware para una máquina virtual.
## Container Virtualization

- También conocida como operating system-level virtualization. Ejecuta en el user space sobre el kernel, permite la ejecución de múltiples user spaces aislados en un mismo host.
	- Tiene la capcidad de ejecutar múltiples user espaces para ejecutar nuestros procesos.

![[Pasted image 20240922214802.png]]
- Con HYpervisr tenemos mútiples sitemas operativos
- En los containers Tenemos múltiples user sapces.

# Pros y Contras

## Pros

- Alcanza buen aislamiento utilizando las features de los kernels modernos (control groups y namespaces), puede tener su propia network, storage stack y un buen manejo de recursos.
	- Usa operaciones que brinda el Kernel del SO.
- Tiene menos overhead ya que no requiere una capa de emulación ni de Hypervisor, solo usar las llamadas de la interfaz de sistema del sistema operativo.
- La mayor parte de los contenedores inician en menos de un segundo.
	- Por el menos overhead, y no tener todo el SO para setear.
- NO tener el overhead del Hypervisor nos permite tener más contenedores en un host y hacer el mejor uso de los recursos.
- Está diseñado para mejorar la consistencia, asegurando que el ambiente donde el desarrollador escribe su código es el ambiente donde es desplegado.
- Tiene por objetivo hacer que las aplicaciones sean portables, fáciles de construir y de colaborar. Reduce los tiempos desde que el código es escrito, testeado, desplegado y usado.
- Fomenta las arquitecturas multiservicios ya que se recomienda que cada contenedor ejecute una sola aplicación o proceso.
	- A pesar de esta recomendación igual se pueden hacer contenedores multi-procesos.
# Contras

- El guest OS generalmente tiene que ser el mismo o similar al Host OS (Red Hat sobre ubuntu, pero no windows sobre Ubuntu)
	- ESto es porque siguen siendo otro user space de cierta forma.
- A pesar de todo lo expuesto, los containers fueron poco adoptados ya que su setup managment y automatismo es complicado. Docker apunta a facilitar todo esto.

## Medio

- Menos seguro ya que un hypervisor está más aislado, pero es una afirmación discutida, ya que la superficie de ataque de un hypervisor es mayor
	- Se define si es bueno o malo dependiendo del problema

![[Pasted image 20240922215251.png]]

![[Pasted image 20240922215607.png]]

# Docker

- Docker es un proyecto de código abierto que automatiza el despliegue de aplicaciones dentro de contenedores de software, proporcionando una capa adicional de abstracción y automatización de virtualización de aplicaciones en múltiples sistemas operativos.

## Componentes

### Client y docker daemon

- Docker es una aplicación cliente-servidor. El servidor hace todo el trabajo. EL daemon (dockerd) puede ser accedido local o remotamente por modio de su cliente (docker) o su API REST.

### Docker Images

- Son los bloques constructivos de docker, los containers son creados a partir de imágenes, podemos decir que las imágenes son el código fuente de un container. Tienen un formato de capas, cada capa se crea a partir de una instrucción y el uso del Union File System. Son altamente portables, pueden se compartidas, guardadas y actualizadas.

### Containers

- Podemos pensar que la imagen son los "aspectos de empaquetado" mientras que el container son los "aspectos de ejecución".
- Implementa el concepto de un contenedor estándar de una empresa naviera, un contenedor tiene mercaderías, en este caso el contenedor tiene una imagen.
- Al igual que su contraparte física permite un conjunto de operaciones sin importar el contenido (created, started, stopped, restarted y destroyed).
- Al igual que un contenedor físico no depende del barco en que es transportado, así que puede ser estibado en una laptop, servidor virtual, Amazon EC2 hots, etc.

### Registry

- DOcker guarda las imágenes que construyes en registries.
- Hay dos tipos de registries: públicas y privadas. 
	- La registry pública se llama Docker Hub y todos podemos tener una cuenta gratuita o de pago, de acuerdo a las necesidades que tengamos.
	- Las registries privadas son aquellas que podemos instalar en nuestro datacenter si es que no queremos tener nuestras imagenes en una nube de terceros.

![[Pasted image 20240922220402.png]]


# Entonces

- Las imágenes viven dentro de repositorios
- Los repositorios viven dentro de registries
- La registry por defecto es la registry pública DOckerHUb la cual es administrada por Docker, Inc.

# Docker Images: copy-on-write

- ES un patrón, las imágenes son read-only. Cuando el container se inicia se crea la capa read-write.
- Cuando se necesita modificar un archivo de una capa read-only este se copia a la capa read-write y la original queda escondida tras esta.
- Todos los filesystem read-only se ven como uno solo gracias al union-mount que los va agregando al root filesystem.
	- Permiete agrega muchos filesystems como uno solo
- EL copy on wrtie es entonces que cuando queremos modificar algo, lo copiamos y modificamos la copia
- Cuando nos descargamos una imagen y creamos un contenedor en base a esa imagen, entonces agregamos esta capa de copy on write donde podremos ir agregando cosas al contenedor, y me esconde la última imágen.
	- Si elimino el contenedor, me deshago de la capa copy on write.

![[Pasted image 20240922221415.png]]

![[Pasted image 20240922221433.png]]


## Componentes técnicos

### libcontainer

- Formato de container nativo para linux

### Filesystem isolation

- Cada container tiene su root filesystem.
- COmpletamente aislado

### Process isolation

- Cada container se ejcuta en su propio process environment.
- TIene PID exclusivos

### Network isolation

- Cada container tiene su interfaz virtual de red y cuenta con direccionamiento IP entre containers.
- POdemos pegarle de un contendor a otro

### Resources isolation and grouping

- Recursos como CPU y memoria son asignados individualemnte a cada container usando cgroups del Kernel.

### Copy-On-Write

- Los filesystems son creados son copy-on-write, entonces son en capas, rápidos y requieren poco espacio en disco.

### Logging

- STDOUT, STDERR, STDIN son recogidos, logueados y disponibles para análisis

### Shell interactivas

- Se pueden crear un pseudo-tty y adjuntarlo al STDIN del container.

## Stack y Clusters

### Docker compose

- Docker Compose es una herramienta que permite simplificar el uso de Docker. 
- A partir de archivos YAML es más sencillo crear containers, conectarlos, habilitar puertos, volúmenes, etc.

### Docker swarm

- Docker Swarm es una herramienta integrada en el ecosistema de Docker que permite la gestión de un cluster de servidores. 
- Pone a nuestra disposición una API con la que podemos administrar las tareas y asignación de recursos de cada contenedor dentro de cada una de las máquinas.
- Dicha API nos permite gestionar el cluster como si se tratase de una sola máquina de Docker

![[Pasted image 20240922222820.png]]

### Kubernetes

- Kubernetes es un sistema de código libre para la automatización del despliegue, ajuste de escala y manejo de aplicaciones en contenedores que fue originalmente diseñado por Google y donado a la CLoud Native Computing Foundation.
- Soporta diferentes entornos para la ejecución de contenedores, incluido Docker.

![[Pasted image 20240922223017.png]]


## Casos de Uso

## Compartir

- LOs desarroladores pueden construir, ejecutar y compartir contenedores fácilmente, estos contenedores pueden ser promovidos a testing y producción

### Consistencia entre ambientes

- Ejecutar aplicaciones y servicios de manera consistente a través de diferentes ambientes.

### Integración continua

- Crear instancias aisladas con el propósito de hacer testing en procesos de integración contínua.

### Probar arquitecturas

- Hacer testing de aplicaciones y arquitecturas complejas antes de pasar a producción

### PaaS

- Crear infraestructura PaaS (Platform as a service) multi usuario

### Ambientes stand-alone

- Crear ambientes sandbox livianos y stand-alone para desarrollo, testing o aprender tecnologías.

### SaaS

- Aplicaciones del tipo Software as a service

### Despligue a Hiperscala

- Despliegue performante y en hiperescala de hosts
