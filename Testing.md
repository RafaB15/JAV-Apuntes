# Medir la calidad del código

- Funcionalidad
	- Característica que describe si el código realiza la tarea para la que fue desarrollado.
- Confiabilidad
	- El código puede funcionar correctamente en distintos escenarios.
- Usabilidad
	- Te parás desde un punto de vista de usuario y medí qué tan fácil o difícil es usar el código.
	- También cubre el tema de documentación.
- Eficiencia
	- Usa los recursos de manera óptima
- Mantenibilidad
	- Qué tan fácil es agregar o actualizar cosas en el código.
- Trazabilidad

# Por qué testear

- Testear nos permite identificar errores de manera temprana y atraparlos antes de que lleguen a producción.

# Qué pasa si no testeamos

- Podríamos tener errores en producción debido a
	- Introducir un nuevo bug
	- Afectar código anterior sin saberlo.
- Generamos un daño a la marca
	- Malas experiencias por parte de los clientes

# Cómo puedo probar mi código

- Pruebas manuales
	- Dev Team / QA Team
		- Crea un documento con escenarios
		- Alguien los ejecuta a mano
		- Crea tareas de corrección si encuentra errores
	- Desventajas:
		- Tediosas de documentar
		- Ante cambios se deben repetir
		- Errores humanos
		- DIferencias de config en entornos manuales
		- Encontrar el origen del error suele ser menos directo
- Pruebas automáticas
	- Dev Team / QA Team
		- Escriben código de verificación
		- Se ejecuta de manera automática en alguna etapa del desarrollo.
	- Ventajas:
		- Repetibles sin costo añadido
		- Comportamiento completo de la aplicación
		- Feedback continuo
		- Tiene un principio y un fin
	- Desventajas
		- Implica escribir código
		- Como todo código
			- Hay que mantenerlo
			- Puede contener errores
- En despe no hay muchos equipos de QA. En nuestros equipos de desarrollo hacemos QA manual pero principalmente escribimos tests automáticos.

# Tipos de pruebas

- Test de caja negra.
	- Evaluamos la funcionalidad fijándonos en entrada y salida.
- Test de caja blanca
	- Me interesa cómo se realiza algo.
	- Estás codeando una calculadora y querés revisar la operación división. Te querés asegurar que hay una excepción si divide por cero.
- Test de aceptación
	- Revisa que la funcionalidad sirve con los criterios de aceptación que haya definido quien los solicitó.
	- Se parece a caja negra, pero quien hace la prueba es diferente.
- Test unitario
	- Se testea una unidad aislada.
	- 
- Test de integración
	- Se testean juntos los componentes que antes testeamos por separado.
- Test End-to-End (E2E)
	- Testeás un escenario completo
- Test de regresión
	- Validás que con el nuevo código no se rompió funcionalidad que ya existía
	- SI tenemos un log in y este depende de nuestro mecanismo de autenticación, si cambiamos la implementación de la autenticación, tenemos que validar que el log in sigue andando.
- Test de carga / estrés
	- Se evalúa la  flexibilidad que tiene tu aplicación frente a diferentes niveles de estrés

## Test unitarios

- Prueba una **unidad de código** de forma aislada dentro de un sistema más complejo.
	- Comportamiento de un objeto
	- Comportamiento de un método/función (en especial los públicos)
- ¿Cuando escribir un test unitario?
	- Siempre xd
- Por qué hacerlo
	- **Facilita**
		- Detectar un error anticipadamente en el ciclo de desarrollo
		- Detectar el origen de la falla
		- Cambios e integración
	- **Documenta** comportamiento
	- **Puede ayudar** con el diseño
- Qué y cómo probar en los test unitarios
	- Positivo - Negativo
		- Probar con datos válidos (+)
		- Probar con datos inválidos (-)
	- Test independientes del tiempo.
		- y de cualquier **entidad externa**.
	- Probamos
		- Distintos input de datos
		- Casos bordes
		- Flujo feliz y no feliz
- Si tenemos un objeto que interactúa conmuchos otros, entonces mockeamos esas operaciones para testear solo el componente.

![[Pasted image 20240820122926.png]]

- Casos bordes
	- Qué pasa con 0
	- Números negativos
	- Números muy grandes
	- Textos -> Símbolos extraños

### Principios FIRST de los test unitarios

- **F**ast -> rápidos
- **I**solated -> aislados / independientes
- **R**epeatable -> idempotentes -> Si no cambiamos nada y le damos el mismo input, da el mismo output
- **S**elf-verifiable -> auto-verigicables (pass/fail) -> tiene que ser muy claro cuando fallan o pasan
- **T**imely -> oportunos en el tiempo -> se desarrollan cuando se tienen que hacer, no todos al final después de mucho tiempo -> Bueno si las historias salen con tests.

# Buenas prácticas

- Automatizar los tests
- Agregar un test no tiene que implicar cambios en el código.
- Desarrollar tests legibles
- Probar el comportamiento y no la implementación.
- Arrange, Act, Assert
	- Arrange -> Set up del test, hay que generar mocks, datos que pasaremos por parámetro.


-Dversion podemos poner



mvn archetype:generate -DarchetypeGroupId=org.apache.maven.archetypes -DarchetypeArtifactId=maven-archetype-quickstart -DinteractiveMode=false -DarchetypeVersion=1.4 -DgroupId=com.despegar.jav.maven -DartifactId=distance-nombre-apellido


![[Pasted image 20240820144950.png]]


![[Pasted image 20240820145327.png]]

![[Pasted image 20240820145340.png]]

![[Pasted image 20240820152101.png]]

# Tests de componentes

- Testeamos los elemenots con todos los componenetes con los que interactúan.

# Tests de integración

- End to end de todo el sistema.


# Espiral de la muerte

![[Pasted image 20240821101213.png]]

- Romper la espiral
	- Testear disminuye la cantidad de errores
	- Disminuye la presión
	- Disminuye nuestro stress
	- Ganamos tiempo para agregar más test en vez de perder tiempo buscando un error (debug)

# Antipatrones

- Probar sólo el flujo feliz
- Tests demasiado complejos
	- Es difícil saber qué es lo que falla
	- Es súper difícil de mantener
	- SI el test es muy complejo, es un indicativo de que el componente es muy complejo y tal vez no está tan bien hecho.
	- Un test complejo -> Intervienen demasiado componentes, hay demasiadas aserciones. 
- Tests interdependientes
	- Los tests no tienen que depender de otro. No se debería generar un estado interno dentro de la ejecución de nuestro test
- Test demasiado lentos.
	- Si son lentos se vuelve un proceso tedioso que nos atrasa. Más para test unitarios, los de integración pueden ser un poco más lentos.
- No realizar mantenimiento
	- Hay que darles el mismo amor que nuestro código a los tests.
- Diferente estándar de calidad
- Testear al final de la historia.
	- Siempre va a haber cosas para desarrollar, y la deuda técnica se agranda. Terminás testeando a mano.

# Interacciones

- ¿Qué pasa cuando queremos testear algo pero dependemos de la respuesta de algún otro componente?

![[Pasted image 20240821103328.png]]

- Si estamos con tests de integración, quiero que exista esa dependencia. Pero si estoy con un test unitario, lo queme devuelve AlternativaService no me importa tanto.
- El que define la unidad de código a testear somos nosotros. Por ahí hay una clase que no tiene sentido fuera de otra clase.

# Mocks

- Podemos simular las interacciones con Mocks.

![[Pasted image 20240821103937.png]]

- ¿Qué podemos mockear?
	- Respuestas de componentes propios
	- Interacciones con APIs externas
	- Escenarios de error
	- Etc

![[Pasted image 20240821104141.png]]


- mockito -> Nos deja hacer mocks
- JUnit -> Franework de tests


# JUnit

- A los tests les ponemos el tag @Test
- Podemos también poner el tag @DisplayName para pasarle algo más bonito para mostrar.
- Data classes por ahí no tiene sentido mockearla.
- En mockito 
	- when(mockedClass.method(exact parameters)).thenReturns(return value)
- Podemos también setear que se llame al método real
	- doCallRealMethod().when(mock).method(any(Alternativa.class));
	- any() también se puede usar en when. Es un argument matcher.
	- No abusar del any porque no estaríamos testeando muy bien.
- Qué pasa si el método no devuelve nada?
	- Podemos usar `verify` para saber que un método fue llamado con un parámetro en específico.
- Si tengo una cuenta en el código y luego en los tests tengo que ver que la cuenta me da bien, entonces es preferible hacerla  a mano en los tests y comparar con el valor directo, porque si copio el código de la clase entonces siempre me dará bien.


# Cobertura de tests

- Métrica que nos sirve para ver
	- cuánto de nuestro código está **comprobado**



EJ

No mockear providerCLient


Pricing Service:
- Fijarse que con paises válidos funca
- FIjarse que con país inválido da error
- Pasarle null en uno o dos parámetro
SearchService:
- Fijarse en el monto máximo que se filtre bien
- FIjarse que los que no tengan price fallen