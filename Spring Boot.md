![[SpringEvolution.png]]

- Nace con la finalidad de hacer que empezar un proyecto sea más fácil para los desarrolladores
- Se basa en 3 conceptos
	- Convención sobre configuraciones
		- Por defecto todo esto está pre configurado
		- Lo que uqieras sobreescribir lo podés sobreescribir
	- Opinionated defaults
		- SpringBoot nos proporciona opciones que podemos usar o no
		- Nos proporciona embedido un TomCat y al hacer SPringBoot run lo usa}
		- Lo podemos cambiar
		- Configuraciones de SPrin Security
	- Starter Projects
		- SpringBoot nos empaqueta grupos de librerías
		- Si harás app web, lo más común es usar esta esta y esta
		- LO pone en el POM
		- Facilita buscar librerías
- Además
	- Spring boot initializr
		- Le decimos que hacemos app web, le agregamos las cosas que quiero hacer y nos da un proyecto inicial andando.
	- Configrucación
		- Podemos escribir y reconfigurar todo lo que necesitemos
		- Desde el puerto expuesto hasta intercambiar librerías
	- Despliegue
		- SpringBoot se combina fácil con Docker.
	- Buenas prácticas
		- Sólo si las utilizamos, pero el marco te guía a utilizar buenas prácticas.


- Diferencias con Spring
	- Spring es el framework de desarrollo
	- SpringBoot es un facilitador de ese framework de desarrollo
	- Es como hacer café a mano y café en una máquina.

![[SpringvsBoot.png]]

- Spring se organiza en módulos y spring boot nos permite utilizar los mismos con sus pre configuraciones

![[SpringFramework.png]]

- Proceso
	- Seleccionar dependencias, configurar ambiente
	- Desarrollar -> Nos centramos en esto
	- Desplegar


Por default te pone puerto 8080 -> Convención sobre sonfiguración