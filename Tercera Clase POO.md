# Excepciones

- Una exception es lo que pasa ante una situación anómala.
	- Cantidad de argumentos incorrecta
	- Lógica de negocio no se sigue
	- Parseo fallido

# Herramientas que nos da el lenguaje

## Errores
- Son condiciones irrecuperables
- Están asociados a cosas externas de nuestra aplicación
- java.lang.OutOfMemoryError
- java.lang.StackOverflowError
- java.io.IOError

## Excepciones
- Es un evento que ocurre durante la ejecución de un programa que **interrumple el flujo normal** de las instrucciones
- Son cosas que queremos manejar. 
- Si pasan queremos hacer algo al respecto.


Errores y excepciones son objetos en java. 

![[JerarquiaErroresExcepciones.png]]

El **stack trace** nos sirve para saber donde se origina un error.

![[StackTrace.png]]

- Las excepciones son condiciones excepcionales dentro del flujo de la aplicación que **deberían poder anticiparse y recuperarse**.
- A veces no nos alcanza con las estructuras condicionales.
- Java nos brinda los bloques `try catch finally`

```java
try {
	// Código propenso a generar excepciones
} catch(TipoDeExcepcion e) {
	// Manejo de la excepción
} finally {
	// Acciones que se ejecutan siempre
	// independientemente de si hay una excepción o no.
	// útil para realizar acciones de limpieza o liberar recursos.
	// Ejemplo: Cerrar archivos o conexiones
}
```

- El **finally** sirve porque la excepción corta la ejecución muchas veces, entonces de esa forma te asegurás que incluso si no estás catcheando un tipo de excepción. El finally nos da el extra de que si no pudimos anticiparnos a una situación, igual hicimos la liberación de recursos necesaria y la limpieza.
- Existe en Java un `try with resources`
	- Permite instanciar los recursos dentro del try, quitando al programador la responsabilidad de tener que liberar los recursos en un finally en caso de fallar. Estos deben implementar la interfaz *Closeable*.
	- Esto solo nos sirve para las clases que implementen esta interfaz.
	- SI el finally tendría lógica de negocio, entonces no se podría usar esto. Se complementan, una no reemplaza a la otra.
- Si no cerramos un archivo, ocasiona problemas. Por un lado, el recurso queda tomado en el sistema operativo y otro no lo puede usar. También podemos quedarnos sin memoria. Hay problemas incluso cuando no cerramos las conexiones a una base de datos.

![[TryWithResources.png]]

- Podemos hacer **multi catch**.
```java
try {
	// Código propenso a generar excepciones
} catch (Excp1 | Excp2 | ... | Excpn e) {}
```

- También las podemos poner en distintas
```java
try {
	// Código propenso a generar excepciones
} catch (Excp1 e) {
	
} catch (Excp2 e) {}
```

## Lanzar una exception

- Podemos usar una existente
- Podemos crear una propia con un nombre significativo al negocio.
- Podemos capturar, hacer algo, y volver a relanzar.
- Podemos capturar, y cambiarla por una nuestra, no olvidar de no perder la original. (Se refiere a que en esta nueva excepción, podemos tener como argumento la excepción original para no perderla).

- Para hacer una exception nuestra podemos extender de `IllegalArgumentException`. En nuestra excepción podemos agregar un atributo de cantidadDeArgumentosRequeridos.  

![[EjemploException.png]]

- Lo de abajo de throw no se ejecuta.
- ¿Por qué modelar las excepciones como clases? 
	- Les podemos dar tratamiento especial a cada uno
	- Podemos catchear una clase más general y agarrar todas.

# Buenas Prácticas

## No la atrapes sin lanzarla

- Salvo que puedas corregir el problema

![[No la atrapes sin lanzarla.png]]

- SI catcheamos para ignorar, entonces si el código no funciona, no te enterás. No te garantiza nada acerca del resultado de llamar a la función.
- Si no la podemos corregir aquí, entonces dejamos que cascadee, que otro la atrape arriba.

## Si la vas a atrapar y a lanzar otra, no te olvides de encapsularla

- Construirla en base a la original

![[EncapsularExcepciones.png]]

- Esto ayuda a que en el stack trace que nos corta acá, podemos ver más atrás para encontrar el origen del problema.
- SI le pasamos el error haciendo super(n. error) entonces internamente los tipos de excepciones saben cómo hacer que el stack trace no se corte, sino que llegue hasta más atrás.

## Para loguear y volverla a lanzar mejor deja que siga su camino sin detenerlo

- Salvo que afuera pierdas info de contexto

![[LoguearYVolverALanzar.png]]
- Esto no está bueno porque luego se nos imprime acá, pero puede que justo el error no se originara acá.
- Ya el stack trace me dará info de esto.

## Las excepciones genéricas atraparlas en la capa más externa

![[ExcepciónGenerica.png]]

- Tenemos que manejar todas las excepciones, pero no necesariamente en un mismo lugar.

- Usar mensajes de error valiosos y pensados para quien los va a leer.
- No catchear Throwable a menos que tengamos un buen motivo.
	- Throwable incluye error. No manejamos los errores. Te crea una falsa sensación de seguridad, pues lo que estamos catcheando no lo podremos solucionar.
- Aprovechar el finally y try-with resources.
# If vs Exception

- Elegir con **criterio** cuándo usar **if** o **exception**.
- If se usa cuando las diferentes opciones siguen siendo válidas y partes del dominio del problema. 
- Exception:
	- Programación más de objetos
	- Costo de creación
	- Casos excepcionales
	- Contexto acotado, delega el tratamiento
- If:
	- Programación más defensiva
	- Caminos alternativos
	- Casos inválidos
	- Información de contexto es suficiente. Suele ser un contexto acotado. Como por ejemplo, los argumentos.

- Muchos ides nos indican que no estamos manejando algunas excepciones. 
- Podemos avisar en la firma cuando no manejamos la excepción.

![[ExceptionFirma.png]]