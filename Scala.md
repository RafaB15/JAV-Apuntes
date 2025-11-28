- Es un lenguaje de programación híbrido ergonómico
	- Orientado a Objetors + imperativo (a la java)
	- Funcional (a lo haskell)
	- Corre en la JVM
	- Interoperable con código java

# Tipado

- Tipado estático
- Código se vuelve más robusto


![[Pasted image 20241016092413.png]]

- SBT: Es coooomo el maven de scala. Es la build tool específica para escala, escrita en scala. ES lo que te permite generar los proyectos y descargar las librerías. única diferencia es que en vez de configurarse con un xml, es un archivo de texto más o menos.

![[Pasted image 20241016092807.png]]


- JVM: Para la jvm es indistinto java o scala, porque ambos compilan a bytecode.


# Expresiones

- La mayoría de lo que escribimos en scala son expresiones, que solo existen en tiempo de compilación, tienen un tipo y pueden ser evaluados para obtener un valor. El compilador chequea que los tipos sean usados consistentemente.
	- Una expresión es una idea que eventualmente se puede aplicar.
	- Un statement es algo que se va a ejecutar siempre.
- El if es una expresión en scala.

![[Pasted image 20241016093910.png]]

# Valores

- En scala cada valor es un objeto
- Dichos valores pueden ser manipualdos y utilizados a lo largo de nuestro código.
- Una de las cosas más importantes a destacar de los valores es que solo existen en run-time
![[Pasted image 20241016094131.png]]

# Literales

. Expresión que refleja un valor fijo, que es representado por sí mismo (String, Int, FLoat, Boolean, etc). El siguiente código muestra como el literal Hello Worl es evaluado al String HEllo world.

## Unit

- Toda expresión tiene que tener un tipo de retorno asociado, es evaluada en run-time para obtener un valor, por lo que no tiene sentido hablar de ausencia de valor.

![[Pasted image 20241016094410.png]]

- Unit es un tipo con una sola implementación, el objeto (), y vamos a utilizarlo para indicar que una función o método es invocado sólo por su efecto de lado.
- Unit es también un literal.

# Declaraciones

## Variables Inmutables

- En Scala lo maś común es el uso de valores inmutables, que se declaran usando *val*. Se comportan como constantes.
- AL igual que una varialbe final en Java, el val e suna variable que no puede ser modificada una vez creada (lo que no puede ser modificada es la referencia, no su contenido)

![[Pasted image 20241016094736.png]]

## Funciones

![[Pasted image 20241016095131.png]]

- En scala las funciones devuelven el valor de la última expresión en la función.
- Se pueden poner parámetros default a las funciones.

![[Pasted image 20241016100145.png]]
## Call by value

- EStrategia de evaluación estricta donde la expresión es evaluada y ligada al correspondiente parámetro antes de que el cuepo de la función sea evaluado.
- Es la estrategia utilizada por Java y es la default en Scala.
- Es tipo, no se evalúa la expresión dentro de la función sino que nates de llamarla, para evitar costos por si fallan.

![[Pasted image 20241016100436.png]]

## Call by name

- EStrategia de evaluación que pospondrá la evaluación de la expresión hasta que el programa la necesite (lo hará cada vez que se utilice)
- Para hacer un parámetro call by name solo hay que agregar => antes del tipo
- Sirve por ejemplo para los logs, porque le podés pasar una expresión muy larga y cuando entra a ala función pregunta el nivel del log y si no es el correcto igual evaluó la expresión. SI usamos call by name entonces ponemos que no se evalúe hasta que se sepa que lo vamos a usar.

![[Pasted image 20241016100618.png]]

# Imports

![[Pasted image 20241016101636.png]]

# Inferencia de tipos

![[Pasted image 20241016101844.png]]

# Objetos

- A diferencia de Java, todos los valores utilizados por nuestro programa son objetos, como ser el caso de los literales Int, DOuble, BOolean, etc.
- Definimos un objeto con la palabra Object

![[Pasted image 20241016104634.png]]

- SE conocen como Well Known Object (WKO), Scala nos permite crear objetos solo con declararlos. Lo que acabamos de escribir es lo mínimo y necesario para declarar un objeto, el cual en este caso va a extender de java.lang.Object. 
	- Es como una instancia única que existe apenas la declaramos y vive en nuestro código.
- PErson sería una instancia única de un objeto, NO una clase. NO hace falta instanciarlo, existe desde el inicio del programa.

- Definamos algo de comportamiento dentro de Person
![[Pasted image 20241016105031.png]]
- ES un objeto instanica de una clase.
![[Pasted image 20241016105141.png]]

![[Pasted image 20241016105149.png]]

# Clases

- Las clases son templates que nos van a permitir crear objetos que comparten comportamiento. En Scala una clase también define un tipo, y todas las instancias de la misma van a compartir dicho tipo.
- Clase person que permite tener más de una instancia.
- Si el valor es inmutable, no hay peligro de que los atributos sean visibles.

![[Pasted image 20241016105359.png]]

- Las clases y los objects no comparten el mismo espacio de nombres, pueden haber coincidencias. SOn entidades completamente diferentes que pueden convivir.
- El constructor de los class y objects está dado por el cuerpo de los mismos, todo lo que se encuentra entre las {}. EL object no es posible parametrizarlo.

![[Pasted image 20241016105806.png]]

- EL == es lo mismo que el equals. No compara identidad

![[Pasted image 20241016110529.png]]

# Companion object

- A veces necesitamos crear métodos que lógicamente pertenecen a una clase, pero son independientes de una instancia en particular. VImos que en scala la forma de hacer esto es agregando esos métodos a un singleton object.


![[Pasted image 20241016110700.png]]

# Case Classes

- Las case classes de Scala son lo que las Data Classes en Kotlin o los Records en Java.
- Objetivo: MOdelar DAtos Inmutables
- Capacidades mágicas o azucaradas chicos

![[Pasted image 20241016110832.png]]

# Apply Method

- Factory method que minimiza la forma de crear un objeto.

![[Pasted image 20241016111203.png]]

# Traits

- Extender el comportamiento de una clase.
- Son como interfaces con algunas diferencias
- No pueden recibir argumentos, pero vamos a ver más adelante que existen otras implicancias en su uso

![[Pasted image 20241016111615.png]]

- Extender de una clase
![[Pasted image 20241016111715.png]]

- Extender de uno o varios traits

![[Pasted image 20241016111751.png]]

- También lo podemos hacer inline con declaraciones

![[Pasted image 20241016111936.png]]

- El conecpto de trait es  "como le enchufo un comportamiento a mi clase sin tener que escribirlo yo". EN realidad es un mix in.

![[Pasted image 20241016112338.png]]

![[Pasted image 20241016112809.png]]

# Abstract Classes

- Es mucho más común usar traits
- Se creó más para compatibilidad con Java.

![[Pasted image 20241016112903.png]]

# Paradigma funcional

- Las funciones son valores (y por lo tanto)

![[Pasted image 20241016113706.png]]

![[Pasted image 20241016113725.png]]
## Funciones lambda

![[Pasted image 20241016113959.png]]

- HAyq ue tener criterio para usar las lambdas. A vece soncviene referenciar otra función.
![[Pasted image 20241016114138.png]]

## Aplicación parcial

- APlicar una función con menos argumentos de los que necesita.

![[Pasted image 20241016114300.png]]

# Orden superior

![[Pasted image 20241016114851.png]]

# Funciones por Partes (Partial Functions)

- Definidas solo para una parte de todo el dominiio
- Misma sintaxis que la sentencia match.

![[Pasted image 20241016115450.png]]

![[Pasted image 20241016120904.png]]

# Transparencia referencial

![[Pasted image 20241016122114.png]]

![[Pasted image 20241016122232.png]]

# Collections

![[Pasted image 20241016134217.png]]


![[Pasted image 20241016134536.png]]
- Seq normal es la versión inmutable. EL mutable le ponemos un alias.

![[Pasted image 20241016135112.png]]

## Lista

- La lsita es una Seq, extiende de esta.

![[Pasted image 20241016135227.png]]

- EStructura recursiva compuesta por la unión entre un elemento (head) y una lista (tail)
- Es una lista enlazada.

![[Pasted image 20241016135335.png]]
- NIl es una lista porque es un conjunto vacío.

## Stream

![[Pasted image 20241016135827.png]]

 - Se utiliza para optimizaciones y manejo de secuencias infinitas.

![[Pasted image 20241016135859.png]]

## Set

![[Pasted image 20241016140214.png]]

![[Pasted image 20241016140226.png]]

## Map

![[Pasted image 20241016140401.png]]

![[Pasted image 20241016140413.png]]

- ROjas con interfaces
![[Pasted image 20241016140603.png]]

# Collections API

### Filter

![[Pasted image 20241016141231.png]]

# Filter Not

![[Pasted image 20241016141451.png]]

## Map

## Collect

![[Pasted image 20241016141906.png]]

## Flatten

![[Pasted image 20241016142042.png]]

## Folda Left

- Operación de reducción
- Dado un valor inicial, se le aplica una función en conjunto con el primer elemento de la lista.
- ES te nuevo valor se convierte ne el valor inicial de la isguiente operación y finalmente en el resultado.

![[Pasted image 20241016142521.png]]

![[Pasted image 20241016143958.png]]
![[Pasted image 20241016144414.png]]

## Reduce

- Es como el fold, pero la semilla es del mismo tipo de lo que acumula
![[Pasted image 20241016144620.png]]

## Contains

## Exists

# Mutable vs Inmutable

- EN el mundo mutable transformamos valores
- EN el mundo inmutable generamos nuevos valores
- A un valor inmutable le aplicamos una función, se crea un nuevo valor y el viejo sigue siendo el mismo valor.

## Tema memoria

- Se supone que si dejo de referenciar algo el garbage collector se encarga de liberarlo. 
- SI pensamos en la mutación de un objeto es como que sacamos una foto de diferentes momentos en el tiempo. En el mundo inmutable siempre tenemos el antes y el después.
- En scala no necesitamos hacer un deep copy, porque al tener la referencia inmutable sabemos que no van a cambiar los objetos a los que estamos referenciando.
- Al tener una nueva lista, no nos crea de vuelta todos los objetos inmutables.
	- Se recomienda appendear al head, no al tail.

# Functor

- Patrón de diseño funcional.
- Contenedor de valores
- Define una operación llamada **map**
- **map** aplica una función al valor, sin cambiar su contexto (la cajita que lo contiene)
	- Una lista pasa a ser una lista con la misma cantidad de elementos.
- Cumple con ciertas reglas matermáticas (garantías)


## Nomenclatura F\[\_\]
- El F es el contenedor de un \[\Tipo]
- Guión bajo para decir que cualquiera.

![[Pasted image 20241017101341.png]]

![[Pasted image 20241017101422.png]]
- Modificamos el tipo de datos de los valores que están dentro de la lista, pero en ningún momento cambia la estructura de la lista. SI tenía 3 elementos, entonces sigue teniendo 3 elementos.
- La lista es entonces un Functor. Un set parece no serlo, pues rompe algunas de las reglas.

![[Pasted image 20241017102844.png]]

- Lista de alumnos, le hacés map y que te devuelva una lista de medallas.

# Mónada

- Son **Functores en esteroides**
- Definen un elemento neutro
- Además de map, definen una función **flatMap**.
- **flatMap** aplica una función que retorna un **nuevo contexto**
	- Su resultado depende del nuevo contexto y del actual.
- Puede cambiar el contexto.

![[Pasted image 20241017103937.png]]

## Cajitas conocidas

- Option -> Some y None
	- Lista que solo puede tener un elementos
- Lista que puede tener muchos elementos o ninguno
- Try puede ser success o failure
- Future, dispara función en paralelo

![[Pasted image 20241017104733.png]]

- Either: Encapsula un valor, u otro valor alternativo.

![[Pasted image 20241017112050.png]]

# Pattern Matching

- Es como una forma extendida de la expresión IF que nos va a permitir evaluar una expresión dependiendo de la forma que tenga
- La expresión match va a comparar el valor dado con cada patrón, buscando el primero que coincida, para luego ejecutar el bloque de código correspondiente.
![[Pasted image 20241017120326.png]]

## Literal Patterns

- Matchear valores específicos

![[Pasted image 20241017120440.png]]

## Constant Patterns

![[Pasted image 20241017120535.png]]

## Alternative patterns

![[Pasted image 20241017120644.png]]

## Wildcard Patterns

- Si no matchea ninguno tira un MatchError, así que podemos usar wildcards

![[Pasted image 20241017120843.png]]

![[Pasted image 20241017120938.png]]

## Variable Patterns

- No podemos obtener el valor del wildcards patter, pero sí de un variable pattern

![[Pasted image 20241017121132.png]]

![[Pasted image 20241017121221.png]]
- EL arroba nos permite tener un patrón qe represente la estrucutra del valor pero además tener una variable que nos permita usar el objeto que se está matcheando

![[Pasted image 20241017121431.png]]

## Case Classes Patterns

![[Pasted image 20241017121611.png]]

## Type Patterns

![[Pasted image 20241017122206.png]]

- Esto NOOO funciona. Porque en tiempo de compilación se borran los tipos y podemos tener errores. Type erassure. Encima se caga en todo lo de objetos.

## Guard Expressions

- EL agregamos un if al case

![[Pasted image 20241017122511.png]]

## Regular Expressions

![[Pasted image 20241017122639.png]]

## List Patterns

![[Pasted image 20241017122927.png]]

## Custom Patterns

![[Pasted image 20241017123341.png]]

![[Pasted image 20241017123544.png]]

![[Pasted image 20241017123826.png]]

## Fuera del match

![[Pasted image 20241017124007.png]]

![[Pasted image 20241017151253.png]]