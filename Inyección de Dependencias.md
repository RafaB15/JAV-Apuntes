# Dependencia

- Un objeto necesita de otro para funcionar.
- ¿Qué implica crear un objeto auto?
	- Instanciar todas las partes del auto y ponerlas juntas
	- Esto nos quita flexibilidad, pues si instanciamos la clase adentro del objeto, no podemos usar otra con polimorfismo.
- Uno de los mayores beneficios en inyección de dependencias es que se separan las lógicas de negocio entre sí solo compartiendo el tipo.
- Esto brinda un gran abanico de posibilidades, teniendo entre ellas la capacidad de testear las cosas de forma unitaria sin afectar al resto.
- Esto también nos permite mockear dependencias.
- Podemos tener las dependencias en forma de interfaces para poder mandar un mock.
- En despegar podés alquilar autos god.


- Un inyección permite que una clase de **independice** de la creación de sus dependencias.

![[DependencyINyection.png]]

# Construir vs Utilizar

- Implementar vs Abstraer
- Cuando **construyo** necesito conocer mucho detalle
- Cuando **uso** solo conozco una interfaz.

# Ventajas

- Baja el acoplamiento
	- **Desacopla** la construcción de mi **objeto** de la construcción de sus **dependencias**.
- Cliente
	- No conoce el detalle de la implementación de sus dependencias.
	- No necesitamos cambiar cuando lo hacen sus dependencias
- Código más **limpio** y **legible**.
- Facilita el **mantenimiento del código**
	- Permite ampliar la funcionalidad de nuestras aplicaciones sin modificar las clases
- Facilita testeo - Permite **mocks**.


# Formas

- CONSTRUCTOR
	- Se lo pasamos en el new.
	- Para el código empresarial es preferible usar estos para inyectar.
- SETTERS
	- Funciones setter.
- Una que no se usa en Java -> Por interfaz.
- Uso de un agente externo: framework (Spring, Guice, ... ).

![[InyecciónSpring.png]]