- Cuando programamos hacemos
	- Análisis y diseño de solución
	- Desarrollo
	- Compilación
	- Pruebas -> Unitarias
	- Empaquetado
	- Más pruebas -> Aceptación
	- Distribución -> Poner nuestro código en un lugar en el que otros las puedan tomar (cuando hacemos librerías).
	- Puesta en producción -> Deploy

# Artefacto

- Conjunto de recursos por dentro del proyecto
- Se manipulan en conjunto (Entregable) para:
	- Probar
	- Distribuir
	- Desplegar

## Jar (Java ARchive)
- Artefacto de Java
- Agrupamiento de recursos (.class, properties, imágenes, etc)
- Archivo ejecutable
- Manifest -> Donde está el main que empieza todo, el classpath que es de donde java puede sacar el código que necesita
- Véase también War, Tar.


# Versionado

- Los artefactos van evolucionando en el tiempo
- Esta evolución viene dada en el versionado
- Cada versión de un artefacto es un entregable y suma funcionalidades, o modifica existentes.
- Como entregable, debe ser estable.
- El versionado nos sirve para **poder identificar la versión y saber qué es lo que tiene y si funciona con tu código**.
- Las versiones se identifican por su numeración, siendo las más nuevas aquellas de mayor numeración, de izquierda a derecha.
	- 1.4.13
		- Versionado semántico
		- Mayor, minor
		- Mayor es algo que no es retrocompatible
	- 2.0.0
	- 1.3149123
	- 2.3.2-prerelease -> Describe qué hay en la versión
	- 0.1.0-SNAPSHOT -> Snapshot es no lo uses jeje
	- 20.04 -> Fecha como versionado
	- 1.1.3v20042020 -> Mezcla de ambas

![[Pasted image 20240820102853.png]]

# Dependencias

- Son artefactos externos al proyecto, los cuales necesitamos dentro del mismo.
- Librerías, módulos, etc
- Estas dependencias a su vez tienen las propias, formando el **árbol de dependencias**.
- Preguntas que hacernos
	- ¿Cuales? -> Nos fijamos si alguien ya hizo lo que necesitamos y podemos usar lo que hizo como dependencia.
	- ¿Qué versión? -> Versión de las dependencias que usaremos.
	- ¿Dónde? -> En qué parte las uso.
	- ¿Cómo agrego/quito/modifico una? -> Elegir un dependency manager

# Maven

- Heramienta para la creación y administración de proyectos.
- Administra
	- Artefactos de un proyecto
	- Versionado
		- Nos ayuda a ponerle nombre a nuestro artefacto y a usar los de otros.
	- Dependencias
- Build automation tool
- Creado en 2003.

## Repositorios con Maven

- Repositorio local: CArpeta .m2
- Repositorio interno: nexus -> Caso de Despegar
	- Es de donde sacamos dependencias desarrolladas por nosotros que no dejamos pública para todos.
	- Librerías que usamos internamente.
	- Un lugar centralizado en donde unificamos todos nuestros desplegables.
	- Vos tenés el repositorio de dependencias, estos pueden ser públicos (maven central) fuera de tu organizació. SIno son privados, como el repo de nexus en donde se suben librerías como pueden ser conectores http donde codeamos particularidades que tenemos en despegar. NO tiene sentido usar uno de afuera. 
	- TEnemos entonces difenretes niveles de repositorios que dependen de donde sacaremos las dependencias.
	- En realidad hay dos nexus. Hay uno más exclusivo en donde se suben cosas a producción.
- Repositorio global: "link a maven xd"

- En el archivo `settings.xml` definimos muchas dependencias importantes. Ahí podemos definir de donde se van a buscar las dependencias.

# POM

- Archivo pom.xml
- Archivo de configuración utilizado por maven para efectuar las diferentes operaciones
- Contiene (entre otras cosas)
	- Grupo y artefacto
	- Número de versión
	- Dependencias
	- Repositorios
	- Plugins
	- Scm

![[Pasted image 20240820105341.png]]

- Model version -> Versión de POM
- Hay una sección de dependencias
- Podemos diferencias las dependencias que usamos en desarrollo.

# CIclo de vida

![[Pasted image 20240820105934.png]]

- mvn compile
	- Compilación de directorios /src/main/java
	- Directorio /target con archivos compilados
- mvn test
	- Directorio /src/test/java
	- Al ejecutar esta fase, se ejecuta la fase de compilación, y luego se corren todos los test
- mvn install
	- Guarda el artefacto creado en el repositorio local
	- Directorio ~/.m2
- mvn release
	- Prepara, etiqueta y publica una nueva versión del proyecto.

# Maven cheatsheet

- Settings en  ~/.m2 -> repos, mirrors (carpeta oculta)
- POM -> IDs, multi-module, dependencies
- mvn test
- mvn clean install
- mvn release prepare/perform

![[Pasted image 20240820110354.png]]