# Bibliotecas

## Motivación

- Poder terminar nuestra aplicación en un tiempo razonable
- Programar una aplicación que funcione correctamente
	- Muchos la usan, por lo que muchos la testean
- Programar de manera colaborativa con mayor facilidad
	- Caso de uso más común, entrar a maven y buscar una dependencia que me sirve.
	- Sin embargo, dentro de las empresas, hay problemas que son comunes por trabajar dentro del mismo dominio. Entonces pueden tener un biblioteca interna para manejar esos problemas.

## Definición

- Una biblioteca de programación es un conjunto de **implementaciones codificadas** en algún lenguaje de programación, que ofrece una **interfaz bien definida** según la **funcionalidad** para la que fue hecha.

![[Llamada biblioteca.png]]

## Preguntas a hacerme

- ¿Tiene soporte?
	- Podemos levantar issues en github
- ¿Tiene updates?
	- Hay que ver si le actualizan patches de seguridad.
- ¿Tiene documentación?
- ¿Nos sirve/nos gusta la API?
	- Tiene que tener una API bien definida, porque nos acoplamos a un componente externo y no nos lo pueden estar cambiando a cada rato.
- ¿Alta cohesión?
	- Resuelve un problema corto y acoplado, o es una bolsa de gatos ahí acoplados.
	- ¿Qué problemas nos compramos?

# Frameworks

- Son **abstracciones** que proveen funcionalidades **genéricas**, las cuales pueden ser modificadas selectivamente agregando nuestro propio código.
- Si tenemos una máquina de tortas, nos importa como hacer la torta, pero la máquina nos da muchas facilidades para no hacer tantas cosas manuales.

![[Torta Framework.png]]

## Ventajas

- Nos brinda **funcionalidades** ya integradas, **estructura** y una forma **uniforme** de trabajar
- **Evitamos errores**

## Desventajas

- La **curva de aprendizaje** puede ser un poco pesada al principio.
- **Puede** aumentar el tamaño del proyecto.
- **Impone una forma de trabajar**, si bien se puede ver como una ventaja.
- SI nos piden tortas cuadradas, por ahí no las podemos hacer.

# Inversion of COntrol

![[Pasted image 20240826102513.png]]

- Usando bibliotecas, en nuestro código llamamos a sus funcionalidades para ayudarnos. Decidimos cuando llamar esas funciones.
- Usando un framework, **se invierte el control**, dejamos de tener el control del flujo del código y se lo transferimos al **framework**.

## Ventajas

- Alta **cohesión** -> Nos enfocamos en cosas específicas o muy similares.
- Bajo **acoplamiento** -> No dependemos tanto de otro código, otras caracterísiticas o bibliotecas. Nuestro código se desacopla de eso.
- Facilita la **reutilización** de componentes. -> Transfiriendo el control, como parte de tu código es lo que se llama, sabés que te van a llamar y te olvidás de cuando te van a llamar.
- Principio de Hollywood. Don't call, we'll call you.

## Preguntas a responder

- ¿Es popular?
- ¿Tiene soporte?
- ¿Tiene updates?
- ¿Sirve la documentación?
- Es importante que un framework se adapte a un estándar para que sea más fácil trabajar con este.

## Ejemplos Frameworks

- JUnit -> Testing
- Log4j -> Logging
	- Es un framework porque además de darte la funcionalidad de loggear, maneja otras cosas como los diferentes patrones o protocolos de loggeo. DIferente conexión. DIferentes servicios de logging. No solamente se encarga de tirar logs en un archivo. Loggear por http a un servidor. Ya no pensás cuando vas a leer lo que hay en archivos de config de logback.

# Bibliotecas vs Frameworks

## Diferencias

- ¿Cual de las dos usa a la otra?
	- Frameworks usan bibliotecas
- ¿Cual debe **elegirse** en el comienzo del desarrollo de una aplicación?
	- El framework
	- Es importante porque el framework te coordina el flujo del programa.
- ¿Cual se reemplaza más fácil?
	- Biblioteca
	- Cambiar el framework muchas veces es equivalente a reconstruir el código entero.
- ¿Cual debería tener una **curva de aprendizaje más elevada**?
	- Framework.