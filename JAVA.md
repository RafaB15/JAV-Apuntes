# Herramientas estándares del lenguaje Java

## Higher order functions

- Funciones que tienen como parámetro otra función
- Introduce el concepto de funciones como **first-class citizens**
- Es decir, permite su uso en tiempo de ejecución como **valores (de variables, de retorno o parámetros)**

![[HigherOrderFunction.png]]

3 formas de definir lo mismo.
La primera es como un wrapper.
La anteúltima es lambda function
La útltima es referencia a métodos

## Lambda Functions

- Tenemos dos formas de escribirlas

### Lambda expressions

```java
(param1, ..., paramN) -> expresion
(param1, ..., paramN) -> {bloque de código}
```

Ejemplos:

```java
(int a, int b) -> a + b
(int a, int b) -> { System.out.println(a + b); return a + b}
() -> new ArrayList();
```
### Method Reference
```java
clase::método
```

Ejemplos:
```java
Integer::sum;
System.out::println;
String::compareToIgnoreCase;
ArrayList::new;
```

## Interfaces funcionales

- Paquete java.util.function
- El compilador agarra la lambda y se fija si cumple con alguna interfaz funcional.
```java
Function<T,R> // Recibe T y devuelve R
Consumer<T> // No devuelve nada, usa T
Supplier<R> // Devuelve R pero no recibe nada
Predicate<T> // Recibe un tipo y devuelve un Boolean (No ponemos generic porque SIEMPRE devuelve boolean)
```

## Streams API 

- Un stream se define como una secuencia de elementos que provienen de una fuente que soporta operaciones para el procesamiento de sus datos.
- Es la forma que tiene Java de soportar funciones de alto órden sin romper todo lo anterior.

- Pasos para uar:
1. Pasar a Stream (Stream)
2. Aplicar funciones (Functions)
3. Obtener valor final (Collect)

```java
myCollection
	.stream()
	.map(String::length)
	.collect(Collectors.toList());
```

Podemos hacer `.map().sorted()` para ordenar. Si el tipo implementa la interfaz comparator entonces lo podemos dejar así. Sino le pasamos como parámetros un Comparator.comparing("lo que vas a comparar" Ej Product::getPrice). Sino directamente podemos implementar la interfaz.

Comparator es una interfaz funcional.

Podemos hacer map reduce.

```java
String productNamesStr = products.stream()
							.map(Product::getNAme)
							.reduce("", (result, name) -> result + name);
```

### Map

```java
+map(Function<T,R>): Stream<R>
```
- Sirve para transformar cada elemento del stream a uno nuevo
- Puede o no ser del mismo tipo
- Recibe de parámetro una función que va de un tipo T a un tipo R.
- MapToInt o MapToDoube te dan otro tipo de Stream, DoubleStream. Estos streams sirven para que ya se sepa el tipo del stream de antemano, entonces podés hacer más breves las funciones, sin tener que pasarles comparators o esas cosas.

### Filter

```java
+filter(Predicate<T>) : Stream<T>
```

## Optional

- Null:
	- Representa la ausencia de un objeto
	- Todos los objetos aceptan null como valor posible
	- Los tipos primitivos son los únicos que no pueden ser null.
- Optional
	- Clase contenedora
	- Puede contener un valor o no
- Se puede crear con un valor directamente
	- Optional.of(value)
		- Optional.of(null)
		- Optional.of(person.getName()) 
		- Explotarían los dos de arriba. La precondición es que no sea null
	- Optional.ofNullable(value)
		- Optional.ofNullable(null)
	- Optional.empty()
- **Es buena práctica solo usarlo como valor de retorno**.

```java
isPresent()
isEmpty()
orElse(T)
get()
map(f)
```

SI hacemos Optional.ofNUllable(null) y luego hacemos Optional.ifPresent(function) entonces no se ejecutará, se considerará vacío.

Es raro usar un Optional.ofNullable para nombres si es que todos tienen que tener nombre. Hay algo raro en el diseño de la clase.

![[Pasted image 20240819112709.png]]

### Buenas prácticas
}
- Método que podría devolver null devolver un Optional
- Legibilidad del código
- Métodos de streams
- Streams
	- Tener en cuenta el orden de operaciones
	- Evitar anidación
	- Reconocer cuándo no usarlos
- Optional
	- Usar los métodos funcionales
	- Tener cuidado con Optional.of(valorNulo)
- Record
	- Usarlos para evitar boilerplate
#### No recomendado
- Ponerlos en atributos de clase. Hace que quede un poco más engorrosa la clase.
- No ponerlo en parámetros de clase.

# Records

- Tenemos un objeto con un comportamiento muy básico y lo que hace principalmente es guardar datos.
- Queremos que nos lo imprima con más información acerca de los valores. Para eso le ponemos el nuevo método toString.
- Si queremos comparar personas, el == comparará que son la misma instancia. Sobreescribimos el equals para que compare solo los valores.
- También podemos sobreescribir el hashcode para que se hashee con los atributos.
- En vez de tener que sobreescribir todo esto, simplemente ponemos la palabra reservada Record

```java
public record Persona(String nombre, String apellido);
```

Igualmente podemos sobrecribir todas las funciones que necesitemos si lo vemos necesario.

![[Records.png]]

- Kotlin data clases. Scala también tiene una.
# JVM

- Como conductor de auto, hay que conocer el auto.
- Somos profesionales, hay que entender donde corre nuestro programa.
- Me pidieron hacer un programa para que corra en:
	- PowerPC
	- Intel
	- Arm
- En vez de codear para cada arquitectura, write once run everywhere
- Necesitamos una abstracción, un puente.
- ¿Cómo compilo para distintas aquitecturas?
	- Usamos diferentes compiladores -> Es costoso tener uno solo para que corra en un lugar por cada lugar.
- Máquina virtual
	- Es un programa que entiende mi código, independientemente de donde está corriendo mi máquina
	- JVM, LLVM
	- Alguien escribe código, lo pasa a un nivel intermedio y lo compila para diferentes arquitecturas.
- Algunos lenguajes compilan a LLVM.

![[LLVM.png]]

- Java Virtual Machine -> Entorno virtualizado de ejecución de código fuente compilado:
	- ES compilado o interpretado.

## Arquitectura de la JVM

![[Pasted image 20240819140225.png]]

- Hay parte de ejecución en el medio. LOader carga las clases que fuimos creando, garbage colector libera memoria pero tiene que ver con instrucciones,
- Abajo hay una capa que depende del sistema operativo. TIenen una conexión con el hardware.

## Runtime

![[Pasted image 20240819140659.png]]

- La JVM entiende el código de más abajo.
- Otros lenguajes se pueden compilar a java byte code para ser ejecutados por la JVM. (archivo .class).
- Cuando escribimos java y el nombre de la clase que quiero ejecutar, la JVM utiliza el class loader
	1. Load: Encuentra y carga los datos binarios de una clase
	2. **Linking:**
		a. Valida que los datos sean corrector
		b. Aloca memoria e inicializa variables de clase.
		c. Transforma símbolos a referencia en memoria
	3. Initialization:

- Hoy la JVM se llama hotspot, porque optimiza el código que más se usa en el programa convirtiéndolo en código máquina.

![[Pasted image 20240819141050.png]]

- TIpos de datos que soporta la JVM:
	- **Primitivos**: Integers, long, floating points
	- Reference Types: Objects everywhere
		- Un tipo especial: String (inmutable, no se cambia)
		- Array\[\]: reference container

## La JVM gestiona la memoria por nosotros

- Manejar memoria es difícil y los errores son costosos.
- Tiene el costo del tiempo de ejecución.
- Alocación
- Liberación
- NO puede evitar
	- Los famosos LEAKS (Crear threads y no cerrarlos)
	- Quedarse sin memoria (OOM)

- La memoria:
![[Pasted image 20240819141606.png]]

- Algoritmos Generacionales de GC
	- Los objetos que viven durante más tiempo en mi sistema no se guardan en el mismo lugar que los archivos que se borran rápido.
	- Los espacios survivor son como la etapa intermedia para ver si dura o no dura. Luego se pasa a la old.
![[Pasted image 20240819141721.png]]

- Hoy se usa G1GC, que parece paginación

![[Pasted image 20240819141853.png]]


### Herramientos para developers

- JRE -> Java runtime environment. Los servidores en donde corre el código lo tienen

![[Pasted image 20240819142110.png]]

- JDK -> Incluye herramientas para desarrollar.

- Comandos:
	- java -> Ejecuta el código
	- javac-> COmpila
	- jar -> NO queremos enumerar todas las clases que queremos compilar o relacionar con librerías, armamos un archivo jar en donde metemos todas estas cosas. java -jar
	- jmap -> ENtender como está la memoria
	- jstack -> Te da el stack de los threads
	- jconsole -> Nos deja conectarnos y ver el estado de los programas que estamos ejecutando
	- jps -> EStado actual de la aplicación. TE muestra los pids de todo lo que está en la jvm.


## Beneficios

- Performance casi nativo
- Gestión de memoria
- Biblioteca estándar Completa
- Herramientas propias
- Evolución retrocompatible
- Gran comunidad


- Por qué Java y la JVM en Despegar?
	- Antes usaban .NET
	- El cto venía de Meli y sabía las ventajas de java.
	- 95% de proyectos corren en la JVM.



- Tenemos un programa .java
- Lo compilamos con javac
- Cambiamos version con sdk change version
- javac JavaOneMain.jsva
- Nos da un archivo .class
- Muchas partes en binario. Es el bytecode.
- javap -v el_punto_class para que explique
- java archivo_punto_class (sin poner .class)
- Puedo achicar la memoria que le doy a un programa
	- java -Xms6m -Xmx12m -> Le doy 6 megas mínimo y 12 máximo


- Aplicaciones con uso de memoria intensivo JVM. Una librería ide la jvm ncorpora N librerías y se trae todo eso aunque no se use. 
- Para las cosas con LLVM 
- Tenemos el problema de la arquitectura y luego del sistema operativo.