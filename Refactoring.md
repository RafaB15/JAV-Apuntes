# Clean Code

- Elegante y eficiente
- Lógica clara y evidente
- Hace 1 cosa bien
- Pruebas unitarias y de aceptación
- Nuestro código debería invitar a los demás a agregar funcionalidades que mantengan un orden. Suele ser más difícil agregar funcionalidad a un código que no está limpio.
- El código limpio es obvio para otros programadores
	- Mala elección de nombres, clases y métodos sobredimensionados (hacen más de lo que deberían) genera un código descuidado y difícil de entender.
- El código limpio no contiene duplicación
	- Cada vez que hay que hacer un cambio en código duplicado, hay que recordar hacerlo en todas las instancias
- El código limpio pasa todos los tests
	- Si no pasa el 100% de los tests, el código no está correcto.
	- Si la cobertura es del 0%, están en problemas.
- El código limpio es más sencillo de mantener.

# Programación Orientada a objetos

Una aplicación en el apradigma de Orientación a Objetos debería estar constituida por objetos que colaboran entre sí para lograr un resultado.
Hay que diferenciar programación orientada a objetos con programación procedural adentro de un objeto. 
En POO, las funciones que modifican los datos están en el mismo lugar que los datos.

# Buenas prácticas

- Comportamiento
	- Si no hace nada ¿Debería ser una clase?
	- Si un objeto no hace nada es un repositorio de datos.
	- Si tengo una clase con datos pero no comportamiento, seguramente los necesite en algún lugar de la aplicación.
		- Esto puede indicar que tengo el comportamiento sobre estas datos en el lugar equivocado.
		- Puedo terminar teniendo el código en dos lados.
- Encapsulamiento
	- Un objeto es responsable de sus atributos
	- Si dejamos que otros cambien cosas, entonces nos va a ser difícil encontrar bugs relacionados a eso.
	- También se crean dependencias entre los tipos de datos de un objeto con los de otro, lo cual hace que si cambia uno internamente cambia el otro.
- Delegación
	- ¿No puede hacerlo otro?
	- Los objetos son vagos. Si hay otro que pueda hacerlo, es preferible que lo haga otro.
	- Queremos que el que tiene los datos, haga los cálculos sobre esos datos y me de la respuesta.
- Do one thing
	- And do it well
	- Es mucho mejor tener muchos objetos que hacen una sola cosa y la hacen bien que uno que haga muchas cosas.
	- Un que hace muchas cosas cambia por muchas razones distintas.
	- Single Responsibility Principle -> Un objeto sólo debería cambiar por una razón.
	- Es un deseable.

# Code Smells

- Son cosas que no necesariamente son errores, pero nos indican que nuestro código puede tener problemas a veces estructurales.

## Single Responsibility

- God Object
	- Clases con múltiples responsabilidades
	- Es menos reutilizable
	- Difícil de debuggear
- Métodos largos que resuelven múltiples acciones.
	- Menos reutilizables
	- Más difíciles de entender
	- Difíciles de depurar de bugs
	- Más difícil hacer pruebas unitarias.

## Encapsulamiento

- Preguntar por la Clase de un Objeto
	- Instance Of
	- Otras formas indirectas
	- Si dependiendo de la clase del objeto tengo diferente comportamiento y uso esto de instance of en un if es un re code smell.
	- Ahí me comí un polimorfismo. Seguramente la responsabilidad de hacer esto no sea mía.
	- A veces lo que se hace es preguntar por una variable tipo. Eso es hasta peor que preguntar por instance of. Un string no es chequeable en tiempo de compilación. Entonces no hay manera de que me lo valide el compilador.
- Exponer el estado interno
	- getters y setters (accesors y mutators)
	- Si una variable privare tiene getter y setter ¿hay encapsulamiento?
		- Es como tener las varialbes públicas, aunque quede más lindo.
		- Getters y setters autogenerados no tienen ninguna validación.
	- No confundir setters con mensajes que hacen algo e impactan en una variable. Un seter es un método que cambia directamente la variable.
		- En el strategy le podés mandar un mensaje diciendo cambiá tu estrategia, pero no le pasás vos la estrategia (depende del caso).
	- Los objetos se tienen que instanciar en un estado consistente. Hay que pasarle todos los datos que necesitan.
	- Objetos de dominio no está bueno exponer su estado interno, si tengo un dto seguramente lo necesito.

## Diseño

- Código duplicado
	- Si tiene que cambiar ese comportamiento, lo tenemos que cambiar en todos.
- If encadenados
- Nombres poco descriptivos
	- Clases
	- Métodos
	- Atributos
- Magic numbers
- Cadena de caracteres

## Delegación - Acoplamiento

- Train Wreck
	- Múltiples llamados encadenados
	- Esto genera una dependencia, acoplamiento, si alguien cambia la función se rompe la cadena de llamados.
	- Más complejo identificar donde puede haber un error.
	- Es mejor que en vez de devolvernos algo para que le hagamos llamadas, a veces es mejor que directamente nos devuelvna el resultado final.
- my.very.long.chain.of.member.accesses.for.a.result


# Ejercicio de code smells


## Banco

- Get type está mal.
- NOmbre c de variable
- EL set está medio mal
- Hay magic numbers
- Muchos comentarios al dope.
- Es un god object.
- Devuelve mucho true pero nunca false (depositar). Sería mejor usar exceptions.
- No valida nada nen los setters
- No cumple single responsibility.

## Cuenta

- Un string con el tipo de cuenta que genera mchos ifs a través del código.
- Cuenta no tiene comportamiento
- Getter setters
- Se podrían tener subclases
- Número de cuenta tipo a chequear.
- No tener set saldo, sino agregar o sacar.

## Cliente
- Nombres de atributos no descriptivos
- String tipo, podríamos tener 
- El cliente podría cambiar el tipo de cliente.
- Patrón strategy.

# Refactoring

- Reestructurar o reescribir código existente sin cambiar su comportamiento externo.

## Objetivo

- Mejorar el diseño, la estructura y/o la implementación del software, realizando una serie de pequeños cambios, preservando al mismo tiempo su funcionalidad.
- Comprensibilidad: Un código más sencillo y bien organizado (factorizado) es más fácil de entender.
- Corrección
	- Es más sencillo identificar defectos mediante inspección en un código que es más fácil de entender.
	- El código excesivamente complejo es mucho más difícil de inspeccionar en busca de defectos.
	- Un código más sencillo tiende a ser más predecible y fiable.
- Facilidad de mantenimiento y evolución
	- Los componentes comunes bien definidos y fáciles de entender son más fáciles de usar, ampliar y mantener.
	- Muchos cambios en el sistema son más fáciles de hacer porque tienen un impacto menos y es más obvio cómo hacer los cambios apropiados.
	- Un diseño sólido minimiza el impacto de los cambios.
- Punto central de los objetivos
	- Hacer el código más entendible para los otros desarrolladores (y yo mismo).

# Consideraciones

- Ir por partes
	- No romper todo sin saber que luego vamos a poder volver a compilar
- Realizar pequeños cambios
- No modificar el comportamiento
- Correr los tests con cada cambio
- Un refactor tiene que ser chiquito de pasitos.

# Técnicas

- Extract method lo hago dentro del mismo objeto.
- EL move es cuando me llevo código a otro objeto
	- Pull up a la superclase
	- Pull down a la subclase
- Intercambiar condicionales con polimorfismo.
- NO guardar datos que podemos calcular. 
	- Cada variable que guardamos en un objeto nos compramos un problema, porque la tenemos que mantener.
	- Si tenemos edad y fecha de nacimiento, tendremos que actualizar la variable edad constantemente.
- NO tener múltiples condiciones en un if.
	- ES mejor agarrar y meterlo en una función en vez de tener un montón de &&.
- Utilizar la mayor abstracción posible que nos brinde el lenguaje.
	- Stremas para coleccionrs en JAVA.
	- Hay que ver el tema performace, pero sólo si tenemos un problema de performance. Si no lo tenemos, no hagamos optimización temprana.

# Herramientas
- IntelliJ Idea.
- SonarQube -> SUena


> Always code as if the gut who ends up maintaining your code will be a violent psycopath who knows where you live. 
> John F. Woods

> The Boy Scout Rule: Check the code in cleaner than you checked it out - every single time
> Robert Martin (Uncle Bob)
