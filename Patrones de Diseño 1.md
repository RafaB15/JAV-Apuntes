- Son
	- Soluciones a problemas de diseño
	- Efectivos resolviendo problemas similares
	- Reutilizables.
- Creacionales
	- Builder
	- Factory
	- Singleton
- Estructurales
	- Adapter
	- Decorador
	- Composite
- Comportamiento
	- State
	- Strategy
	- Template Method

# Adapter Pattern

- Sirve para unificar cosas que a primera vista no lo estarían.
- Implementamos un framework de diseño web que ofrece los elementos Etiqueta y Botón
- Todos los componentes responden al siguiente mensaje: `public String imprimir()`
- Se desea integrar `ListaNoOrdenada` que pertenece a una librería de terceros.

![[AdapterExample.png]]

- Vemos que `ListaNoOrdenada` solo tiene print.
- Una solución es convertir todo a print, pero eso es un cambio muy drástico que nos hará modificar mucho. Además si viene otra librería que no entiende print sino otro mensaje, cambia todo.
![[AdapterExample2.png]]
- Podemos usar una clase adapter que reciba el mensaje imprimir, y le manda a ListaNoOrdenada el mensaje print, de manera que no tenemos que cambiar nuestra implementación inicial y podemos seguir mandando el mismo mensaje a todos.
- Otra forma es subclasificar el elemento que quiero adaptar y agrego el mensaje que necesito. Como es subclase, puede ser tomado como una instancia de su clase padre.
- CUando se usa?
	- Convertir la interfaz de una clase a otra interfaz esperada por el cliente. EL Adapter permite que trabajen juntas clases que de otra manera no podría hacerlo debido a interfaces incompatibles.
	- Acomodar una clase existente a una nueva matriz.
- El patrón Adapter permite crear una capa intermedia que actúa como traductor entre el código propio y una clase "legacy", una clase deuna librería de terceros o cualquier clase con una interfaz incompatible.


# Strategy Pattern

- Muy común en la industria.
- EN google maps por ejemplo, la app cambia si decimos que vamos en auto o caminando o por transporte público.

![[StrategyPattern.png]]

- SI hacemos que el route selector haga un if del tipo de ruto y dependiendo del tipo la calcula de manera distinta, entonces va a crecer indefinidamente cuando agreguemos nuevas técnicas y será difícil de mantener.
- No es fácil mantener un método con muchos condicionales.

![[StrategyPattern2.png]]

- Podemos hacer que el RouteSelector sea una clase abstracta o una interfaz. 
- En este patrón la problemática es que tenemos un objeto que puede que representa una estrategia de cómo hacer algo, la cual puede variar dependiendo de la elección de quien la use. En este caso, podemos usar polimorfismo para no cambiar la implementación interna de la clase Navigator, pero pudiendo cambiar la instancia de RouteSelector.
- Este patrón **nos permite seleccionar una estrategia en tiempo de ejecución**.
- ¿Quién decide qué estrategia utiliza?
	- Lo decide el cliente
- ¿El contexto necesita conocer las diferentes estrategias?
	- No. El contexto conoce la interfaz, no a las estrategias concretas.

## Propósito

- Desacoplar un algoritmo del objeto que lo utiliza.
- Permitir cambiar el algoritmo que un objeto utiliza en forma dinámica.
- Brindar flexibilidad para agregar nuevos algoritmos que lleven a cabo una función determinada.

## Cuando

- Muchos algoritmos para realizar una tarea. No es deseable tenerlos todos en una clase. (Desacoplar).
- Cada estrategia tiene información propia (Desacoplar)
- El algoritmo debe cambiar dinámicamente (Composición y Flexibilidad).

# State Pattern

- TOmamos como ejemplo las tareas de Trello.

![[StatePattern.png]]

- Los diferentes estados solo pueden pasar a determinados estados. No se le puede hacer togglePause a algo que está Pending.
- Hacemos un primer intento:

![[StatePattern2.png]]

![[StatePattern3.png]]

![[StatePattern4.png]]

- Este código tiene demasiados ifs. No lo podremos mantener de una manera eficiente. Por ejemplo en Jira es muy complicado con todos sus estados.

![[FlujoEstadoJira.png]]

- Es muy problemático agregar cosas, o cambiar lógica del negocio.
- Una solución usando State Pattern sería
![[StatePattern5.png]]
![[StatePattern6.png]]
- En el new Pending() debería ir un this
- To do item tiene lógica que es independiente del estado, por lo que tiene ciertas funcionalidades que se queda.
- En el estrategy es importante que el cliente pueda cambiar. En el state ya no es el cliente el que te dice qué lógica usar. Ahora nos va a enviar mensajes y nosotros actuaremos en consecuencia, pero no nos dirá exactamente a qué cambiar, solo nos dirá "Cambiá".
- Usamos una clase abstracta porque estamos tratando con un problema en la que los diferentes estados comparten la lógica de que te dan IllegalStatementException si les pasan un mensaje inválido. ENtonces lo dejamos en la superclase para que solo se sobreescriba en los estados que lo necesiten.

![[StatePattern7.png]]

- El state tiene que conocer el contexto por obligación. Puede ser que lo conozca al contruirlo, o podría no tener el atributo y en cada llamada en el que el contexto llama al state, se pasa por parámetro.
- Los estados tienen que conocer al contexto porque le tienen que mandar mensajes para que cambien el contexto.
![[StatePattern8.png]]

- De cierta forma, el ToDoItem y el State son el mismo objeto, se permite que tengan acoplamiento.
- Se devuelve true o false si puedo agregar o no a una lista.
![[Pasted image 20240816151840.png]]

![[Pasted image 20240816151852.png]]


## Propósito

- Permitir alterar el comportamiento de un objeto cuando su estado interno cambia.
- Externamente parecería que al clase del objeto ha cambiado.

## Cuando

- El comportamiento de un objeto depende del estado y cambia en tiempo de ejecución (Flexibilidad y Composición)
- Las operaciones tienen múltiples condicionales que dependen del estado (Desacoplar)

## Strategy vs State

### Similitudes

- El UML es literalmente igual

![[Pasted image 20240816152218.png]]

- Lo único en lo que podríamos diferenciarlos es cuando el state guarda una referencia al contexto.

### Diferencias

En strategy hago lo mismo de distintas maneras. En el state hago distintas cosas dependiendo del estado.

#### Utilidad

Strategy -> ES útil para permitir que una clase delegue la ejecución de un algoritomo a una instancia de una familia de estrategias.

State -> Es útil para una clase que debe realizar transiciones entre estados fácilmente.

#### Comunicación

Strategy -> En un solo sentido. El contexto envía mensajes a la estrategia. 
State -> Bidireccional. El contexto envía mensajes al estado y el estado envía mensajes al contexto.

#### Conocimiento externo

Strategy -> Los clientes conocen las diferentes estrategias 

State -> Los clientes no tienen conocimiento de los diferentes estados.

#### Conocimiento interno

Strategy -> Las diferentes estrategias no se conocen entre sí

State -> Un estado es consciente de existen otros estado dado que debe informarle al contexto si debe cambiar a uno nuevo.