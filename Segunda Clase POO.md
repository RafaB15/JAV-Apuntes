Declarar constante en java: `final`.
SI declaramos una variable con static, se comparte entre las clases pero sí puede ser modificado -> Se les dice variables de clase. Pertenecen a la clase y no a la instancia.
# Variables y métodos de Clase

Se declaran con `static`. 

En los métodos static no podemos usar la palabra `this`, porque no hay una instancia.
## Variables de clase
Todas las instancias (objetos) de esa clase tienen referencia al mismo objeto.
## Métodos de Clase
Comportamiento que no se corresponde con las instancias, pero sí corresponde con la abstracción definida.

![[Pasted image 20240814101006.png]]

UML a la izquierda.

# Constructores

## Default

```java
class Vuelo {
	public Vuelo() {
		// Hagamos algo...
	}
}
```

## Con parámetros
SI declaramos esto, ya no tenemos el constructor por defecto y lo tendríamos que agregar de forma explícita si lo queremos también.

```java
class Vuelo {
	public Vuelo(double precioBase) {
		// Hagamos algo...
		this.precioBAse = precioBase;
	}
}
```

SI la construcción de un objeto se vuelve muy engorrosa, con múltiples constructores distintos, entonces eso nos indica que probablemente nos conviene una clase `Builder` 
# Herencia

Se usa la palabra clase `extends`, de la misma forma en la que con interfaces se usa `implements`.

```java
class CLase extends OtraClase { ... }
```

Si hacemos una subclase, es mejor llamar al constructor del padre cuando se le llame el constructor al hijo. Se usa la palabra clave `super`, pasándole los parámetros del constructor que necesitemos.

Al sobrescribir métodos es buena práctica poner la etiqueta `@Override` antes de la declaración.

Si tenemos variables internas privadas, en vez de ponerlas como protected, las podemos dejar como privadas y hacerles getters o setters para que usen las subclases.

Nuestro default es tener las variables private y hacer uso de setters y setters. 

- Define una relación de tipo "es un"
- Es una de las puertas al polimorfismo.
- Permite compartir comportamiento entre clases (= comportamiento != clases)

**Java no tiene herencia múltiple. Solo se puede heredar de una clase. Podemos implementar cuantas interfaces queramos.**

La herencia tiene sentido cuando:
- Tenemos dos clases directamente relacionadas que estás basadas una en la otra y pertenecen al mismo dominio lógico, y estás seguro de que no van a cruzar
# Clase abstracta

- Una clase que no se puede instanciar, pero de la que otras clases heredan.
- Tienen métodos declarados como abstractos que no estás implementados.
- Es una relación de "es un", a pesar de que no se instancia.
- Solo se puede heredar de uno a la vez.
- Puede no tener métodos abstractos, pero todas las clases que hereden de una clase abstracta tendrán que implementar todos sus métodos abstractos.
- Si una clase abstracta hereda de otra clase abstracta, entonces no es necesario que implemente el método abstracto, sino que puede hacerlo la clase que herede de este. Esta clase abstracta igualmente puede implementar los métodos abstractos de la superclase.

# Method Lookup

**this / super**

- Nos permiten tener control sobre el método lookup.
- Keywords reservadas.
- Son de sólo lectura
- Representan un valor que depende del contexto.
- Podemos usarlas sin restricción
- No las podemos usar en métodos static.

## this
- Referencia a la instancia que lo invoca.
- Permite invocar constructores de la misma clase.
- Puede ser usada como argumento en una llamada.
- Puede ser usada como valor de retorno.

## super
- Comienza a busca la definición del método en la superclase **inmediata** al objeto que lo está invocando.
- Permite invocar constructores de la superclase.
- Utilizar super únicamente cuando el método fue sobreescrito en esa clase.
- También usamos super cuando usar this nos dejaría en un bucle infinito.
# Composición

- Es un principio para construir objetos complejos a partir de objetos más simples.
- Delegar en otro objeto parte de la responsabilidad.
- Permite tener un comportamiento dinámico.
- La relación es de tipo "usa a ".

![[Pasted image 20240814120651.png]]

![[Pasted image 20240814122212.png]]

# Principios
- Abstracción
- Herencia
- Encapsulamiento
- Polimorfismo
La composición es un principio básico de la programación.
La composición en OOP es omnipresente: siempre que una variable de instancia de un objeto sea otro objeto se está usando composición (luego podemos distinguir entre agregación, asociación y composición).
El rol de la herencia es más específico y acotado.

![[Pasted image 20240814122542.png]]

# Colecciones

- Es un conjunto de elementos.
- Nos permiten realizar las siguientes operaciones:
	- Guardarlos
	- Recuperarlos
	- Modigicarlos
	- Eliminarlos
- En java en el paquete **java.util** encontraremos las diversas colecciones.
- Ejemplos de tipos de colecciones son:
	- List
		- Lista básica de elementos que mantiene el orden de ingreso.
	- Set
		- Listado que no permite elementos repetidos
		- No mantiene el orden de ingreso
	- Map (Diccionario)
		- Relaciona claves con valores
		- No permite claves repetidas
		- No mantiene el orden

![[Pasted image 20240814132233.png]]

Es conveniente usar el tipo más general de interfaz que podamos.
En despegar usan mucho un tipo SNapShot. Hay un equipo geo, a ese le pegan una vez con todos los listados y entonces usan snapshot y lo guardan en memoria.

Set es la interface, HashSet es una implementación que usa hash. El set normal usa Equals creo.
# Generics

Es una herramienta que nos permite abstraer lógica mediante la parametrización de tipos.
Si ponemos un tipo *T*, entonces eso puede ser de Object para abajo.
El problema de poner Object es que siempre tenías que luego castearlo.

![[Pasted image 20240814133403.png]]
Les podemos decir a los generics que implementen interfaces para que tengan cierto comportamiento.
# Equals + Hash

Todos los objetos en Java tienen un método llamado *equals(Object obj)* que compara el objeto pasado como parámetro consigo mismo. Este método puede ser sobre escrito cuando sea necesario.

== (Operador de igualdad) ->Se utiliza para comparar referencia de objetos. En otras palabras, verifica si dos referencias apuntan al mismo objeto (instancia) en memoria. SI se usa con tipos primitivos, compara sus valores.

equals() (Método de comparación)

EL método equals se utiliza para comparar el contenido (el valor) de dos objetos en lugar de sus referencias en memoria. El método debe ser implementado por la clase para definir cómo se considera que dos objetos son iguales.

En la clase Object, la implementación predeterminada de equals() es equivalente a usar `==`, lo que compara las referencias de objetos. SIn embargo, muchas clases en Java (String, Integer, ArrayList, etc) han sobrescrito el método equals para comparar sus resultados-

Con strings == da igual aunque sean objetos distintos porque el string se guarda en el mismo lugar de memoria.

Hay un método de clase de Objects que te deja pasarle dos objetos y llama equals. `Objects.equals(obj1, obj2)`. 

![[Pasted image 20240814140519.png]]


Propiedades del equals
- Reflexibidad -> Un objeto es equals consigo mismo.
- Transitividad -> SI A euqal B y B c, A C.
- SImetría -> A equals B y viceversa.
- Persistencia -> VAlor de equals no varía si no varía el estado interno de los objetos en la operación.
- Desigualdad con null -> Cualquier cosa equals NULL es false.


int es un tipo nativo, Integer es un tipo que wrapea a un int y lo podemos empezar a manejar como un objeto. Al comparar a veces se hacen casteos implícitos. 

## HashCode

- Todos los objetos tienen un método hashCode() el cual devuelve un número que lo identifica, este método se utiliza para una comparación rápida entre objetos por ejemplo en las estructuras de Hash, y se usa en forma combinada con el método equals, si tiene el mismo HAsh invoca al equals para verificar en detalle si es el mismo objeto.
- Generalmente se hacen automáticamente, en caso de hacerlo manuelamente se debe tener cuidado con las colisiones.

HashMap
![[Pasted image 20240814142857.png]]

Si `a.equals(b)` -> `a.hashCode() == b.hashCode()`

# Buenas prácticas

Variables de clase:

- Usar **get** y **set** -> Encapsulamiento
- Evitá el abuso 
- Usar **final** para constantes

Herencia:

- Usar @Override al sobreescribir
- Usar **super** únicamente cuando el método fue sobreescrito.
- **Composición** > herencia profunda

Colecciones y generics

- Usar **interfaces** lo más generales posibles al declarar.
- Utilizar la **implementación óptima** según requerimiento.
- **Generics** > casteo

Equals and hash

- equals()
	- consultar null y clase
	- literales en la parte **izquierda**
	- SI tenemos certeza de que algo no es null, usarlo a la izquierda.
	- incluir **todos los campos del HashCode**
- Si implemento equals(), también hashCode().
- Utilizades: IDE, Objects.equals y Objects.hash