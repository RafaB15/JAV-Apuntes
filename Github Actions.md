# Release

- Última etapa del proceso d desarrollo, su resultado es una aplicación lista para ser deployada o distribuida.
- Cada release debe tener un número de versión único que lo identifique.
# Versionado semántico

![[Pasted image 20240927110818.png]]

- **Mayor**: cambios incompatibles con la API
- **Minor** Funcionalidad añadida con retrocompatibilidad
- **Patch** Fix de errores con retrocompatibilidad
- **Pre release** Indica que es una versión de pruebas, podríamos usar el id del JIRA


## Proceso de release

- Al terminar de codear y testear hay que hacer una release
	- Asegurarse que el número que esté generadno sea único



- Para hacer todos esto sin olvidarnos, hay que hacerlo de manera **automática**.
	- Esto estandariza el rpoceso, lo que nos deja controlarlo, medirlo y optimizarlo
	- Tenemos que saber cómo interactuamos nosotros con nuestros compañeros y cómo entregamos nuestro desarrollo.

## Integración continua vs Delivery Continuo

![[Pasted image 20240927111551.png]]

- INtegración te dice que estás siempre con lo úiltimo.
- Delivery te dice que cualquier día estoy listo para salir a producción.

## Integración continua

- Conlleva un componente de automatización y cultural.
- LOs desarrolladores combinan los cambios en el código en un repo central de forma periódica, tras lo cual se ejcutan versiones y pruebas automáticas.

- Objetivos
	- ENcaontrar y arreglar errores con mayor rapidez
	- MEjorar la calidad del software
	- REducir el tiempo que se tarda en validar y publicar nuevas actualizaciones de software.

## DElivery COntinuo - DEploy COntinuo

- EStamos siempre preparados para subir todos los cambios a producción
- La entrega continua es una práctica mediante la cual se preparan automáticamente los cambios en el código y se entregan a la fase de producción.
- Gitflow -> Master, generás branch, hacés la feature, hacés pr, te piden cambios, los hacés, mergeas lo que hay en main a tu rama, arreglás cosas, mergeas a main.

# Github Actions

- Nos permite automatizar, personalizar y ejecutar flujos de trabajo de desarrollo de software directamente en el repositorio de GIthub.

## Componentes

- **Workflow** Procedimiento que queremos automatizar
	- Correr test
	- Chequear formato
	- Deployar
- **Event** Actividad que triggerea el workflow.
	- Crear un PR
	- Hacer un tag
	- Hacer un commit
	- En un horario
- **Job**: Uno o varios jobs conforman un workflow.
- **Step** Una tarea individual, puede ser un action o un comando de shell.
	- Action es una tarea individual pero es una especie de librería . Antes de correr los tests por ejemplo tiene que hacer un checkout del código, EL checkout es una action.(creo que entendí eso)
- **Runner** Server con un runner de GIthub instalado.

![[Pasted image 20240927114950.png]]


## Archivos del Workflow

- SE aloja en el directorio .gituhb/workflows dentro del repositorio
- Usan formato yamls.
- Cada uno lo detecta como distinto workflow,

![[Pasted image 20240927115730.png]]

![[Pasted image 20240927115924.png]]

![[Pasted image 20240927121022.png]]

![[Pasted image 20240927121141.png]]

Hay que intentar no separar tanto enjobs, porque en cada uno hay que hacer un checkout de nuevo y tarda, porque están en runners aparte.

EN runs-on ponemos un tag de lo que hostea github

![[Pasted image 20240927121742.png]]

SI ponemos self hosted, no ejecuta dentro de sus runners que corren en la nube, sino en los que están hosteados en la organización. GIthub entonces le manda la información a alguno de nuestros runners.

Nebula usa procesadores con arqu ARM.

![[Pasted image 20240927122450.png]]


- Es más costoso usar los de github, entonces hosteamos nosotros los nuestros
- EN los nuestros tenemos acceso a la VPN.
	- En github se puede pero hay un tema de seguridad
- LOs runners son como una aplicación aparte que está comunicada con github.
	- Un servidor que ejecuta el código de los workflows
	- AL ahcer el build o va a empacar porque es de CLoudia o hace el build d eNEBula, pero llama a otras apps.
	- EN el runner en sí no se buildea. A veces tendrá que mandarlo a la otra,
- HAy un action nuestro que se encarga de la interacción con NEbula.
	- EL runner terminará siendo como un cliente de NEbula.

![[Pasted image 20240927123845.png]]


# Marketplace
![[Pasted image 20240927124133.png]]

- En cada carpeta hay actions definidas que podemos usar.


![[Pasted image 20240927124410.png]]

- Antes de github actions era común usar jenkins.
- Algunos equipos s einstalaban su propio jenkins para hacer estos chequeos por si les servía.

![[Pasted image 20240927125126.png]]

Jenkins tiene mucha configuración manual, entonces era más difícil de mantener. SI se va de la empresa el que configura y se pudre todo.

En despe hay como solo 5 Jenkins




- Tener versión como parámetro. Si no existe lo
- Agregar step para instalar java
- Action llamado set up java
- En el readme dice como hacerlo
- Hay que definir en master algo o no sé.


jobs.<job_id>.steps\[\*].continue-on-error