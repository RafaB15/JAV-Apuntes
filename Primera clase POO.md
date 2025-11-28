Paradigma = Marco teórico en el que nos paramos para resolver problemas.

# Objeto

**Un ente que tiene y exhibe comportamiento**

Ejemplo:

Avión:
- despegar
- aterrizar
- cambiar altitud
- volarA

Itinerario:
- precio
- aeropuesto-salida
- aeropuerto-llegada
- modificar tramo
- cancelar
- reprogrmar salida
- hacerVIaje

Un objeto exhibe su comportamiento **permitiendo que le manden mensjaes**.

Este comportamiento se define con **métodos**.

No es lo mismo exhibir y definir. El mensaje es lo que un objeto manda. El nombre del mensaje tiene que matchear con el nombre del método que tenga adentro para que se ejecute. 

Una aplicación diseñada en OOP, consta de objetos que colaboran entre sí para cumplir un objetivo.

Los objetos además tienen
- Estado interno (opcional)
- Identidad: cada objeto se conoce.

EL método del itinerario hacerViaje sería: *avion1.volarA("Miami)*.

**¿Cómo definimos un objeto?**

```java
public class Avion {
	private Integer nivelDeCombustible;
	public void despegar() { ... }
	public void aterrizar() { ... }
	public void volarA(String destino) { ... }
	public Integer calcularPeso() { ... }
}
```

**Lenguaje y paradigma**:

- **Lenguaje:** Conjunto de reglas, sintaxis y semántica que se utilizan para escribir las instrucciones de computadora que se van a ejecutar.
- **Paradigma:** Enfoque, estilo para resolver determinados problemas. Abordamos la lógica. LA estructura en la que pienso la solución.

Los objetos en Java se definen a través de **CLASES**.

Las clases son meramente MOLDES para crear objetos en el ambiente.

```java
Avion tangoCeroUno = new Avion();
tangoCeroUno.setNivelDeCombustible(200);
tangoCeroUno.volarA("Miami");
```

Fuertemente tipado:  Las variables tienen tipos que no se pueden cambiar. EL valor puede cambiar.

Java es un lenguaje **TIPADO**. Esto significar que cada ente es descrito bajo un concepto. 

Cada ente tiene que tener definido explícitamente su tipo. También sus atributos, sus métodos y sus parámetros.

![[Pasted image 20240813100124.png]]

Lo que es static le pertenece a la clase, no a una instancia. 

**Modificadores de visibilidad:**

La visibilidad es a nivel clase, no objeto.

- **private**: Solo pueden ser vistas desde esa calse. ES una buena práctica poner este modificador para los atributos.
- **public**

![[Niveles de aceso.png]]

El default es package.


Encapsulamiento:

- Restringimos el acceso y los permisos de edición de partes del objeto para que tengamos más control sobre cómo el resto del sistema afecta al objeto.
- Podemos usar interfaces si queremos 


**Sobrecarga**: Mismo nombre de función pero con parámetros distintos puede tener una implementación diferente.

Podemos tener una interfaz de declare métodos a implementar.

```java
public interface AnimalCOrredor {
	public void correr(Integer kilometros);
}
```

SI ponemos una interfaz en la firma de una función, entonces podremos pasarle como parámetro cualquier clase que implemente la interfaz.

![[Diagrama interfaces.png]]

Un objeto puede implementar múltiples interfaces.

SI queremos pedirnos un atributo a nosotros mismos, usamos la palabra `this`.

# Buenas prácticas

- Los atributos no tienen que ser públicos. Tendremos que acceder a ellos a través de getters y setters.
- No hay que tener variables calculables. ES mejor tener una función que te las calcule, mejor que tener una variable cuyo valor cambia constantemente.
- Expresividad y Claridad - Intention Revealing
	- Los nombres de las funciones tiene que ser claros acerca de su intención.
- No repetir código - Once And Only Once
- Alta cohesión - Bajo acoplamiento
	- **Cohesión**: Responsabilidad de la clase, que haga lo que tiene que hacer. Principios SOLID. Es tener junto el código que cambiaría por la misma razón.
	- **Acoplamiento**: Es cuanto conoce un objeto a otro. Cambios en uno de los dos objetos tienen efecto en el otro.
- Convention over Configuration
	- Es mejor definir un default de la configuración de las biliotecas que creas, en vez de hacerlos tener que settear 500 parámetros.

# Code Smells

- Situaciones tan comunes que se las conoce en la comunidades. 
- Fáciles de detectar y corregir.
- Estas son:
	- Repetición de código
	- Romper encapsulamiento
	- Objetocs anémicos -> Objetos que no tienen comportamiento. Simplemente tiene atributos. EStá mal desde la teoría de objetos. 
	- God object-> Cuando hay un objeto con más responsabilidades de las que debería. No confundir con Orquestador.
- Java
	- CamelCase para los nombres
	- Clases empiezan por mayúscula.