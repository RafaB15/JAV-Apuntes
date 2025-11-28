# Concurrencia y Paralelismo

## Concurrencia

- Capacidad de realizar progreso en más de una tarea o programa "al mismo tiempo".
- También puede existir la concurrencia en compus de un solo núcleo.

## Paralelismo

- Caso particular de la concurrencia. Realmente hacemos dos cosas al mismo tiempo, en diferentes núcleos
- Un núcleo se puede encargar de algo mientras otro de otro.



- La concurrencia es un hecho habitual cuando hacemos una aplicación que requiere servir a muchas personas. Es una concurrencia que no podemos ni queremos evitar.

# Procesos e Hilos

# Proceso

- Programa en ejecución

![[proceso.png]]


# Hilos

- Unidad básica de utilización de CPU

![[hilos.png]]

# Interleaving

Es la técnica mediante la cual el sistema operativo ejecuta varios procesos o hilos de forma concurrente sobre el mismo núcleo de un procesador

![[interleaving.png]]

![[Pasted image 20240830102940.png]]

- Gracias a los registros más el stack sabemos donde continuar después de hacer un context switch.
- Program counter -> Cosa que hay que ejecutar. Stack para vovler al contexto


- Interleaving a veces no nos da el resultado que esperamos

![[interleavingFalla.png]]

- No todo se puede paralelizar. Las tereas cpu intensive dependen mucho del procesador. Saltar demasiado entre procesadores suele ser problemático para estas tareas. 4 hilos es eficiente.
- Si tenemos que atender personas, es mejor tener muchos puntos que los reciban.
- Los hilos comparten todos los recursos (igual tienen stack propio). Recursos serían los registros, sockets, memoria, archivos (file descriptors).
- Un solo core y más de 100 hilos, empezás a tener problemas.


# Recurso compartido

- Elemento al que necesitan acceder 2 procesos sea en la misma porción de código o en diferentes partes del código.
# Race Condition

- El resultado de un algoritmo depende de la secuencia o timing de eventos no controlados, volviéndolo no determinístico.
- Se da, por ejemplo, cuando 2 o más hilos comparten algún recurso y el orden de ejecución no está sincronizado
	- Interleaving
	- Cual va primero
	- Etc

# Critical section

- Bloque o porcíon de código que solo debe ser accedida por un thread de forma concurrente.
- En la sección crítica, tenemos que definir bien cual va a ser nuestra parte crítica. En un contador es leer y escribir. No incluye al contador.
- Cuando veamos funciones que devuelvan void, entonces hay un efecto del lado, lo que implica que hay consecuencias que no son fáciles de ver desde afuera.

## Operaciones atómicas

- Llamamos operaciones atómicas a aquellas que ejecutan una operación única e indivisible, es decir que no vamos a tener context switch/ interleaving en medio de esta operación.
- contador++ no es atómico, por atrás lee la variable, la suma y la asigna. Puede suceder un context switch en el medio y eso nos perjudica.
- Lo hacemos atómico con un objeto especial.
- Esto por abajo conlleva operaciones extra. No usa locks, usa compare and swap que es un truquito con assembler que hacer que la operación sea atómica, ocupa más memoria y tiene que llamar al sistema operativo. Usarlo sólo cuando necesito que precisión.

![[atomicInteger.png]]

# Exclusión Mutua

- Implica diferentes técnicas o herramientas que permiten garantizar que dos o más hilos no accedan de forma concurrente a una sección crítica.
- Otra forma de hacer una clase...


# Mecanismos en Java

- Java provee diferentes mecanismos de exclusión mutua:
	- Explícitos (diferentes tipos de **locks**)
	- Mediante bloques o modificadores **synchronized**.

##  Formas de usar Synchronized

- Como modificador en un método
	- Hace que el método entero sea sección crítica

![[Pasted image 20240830114349.png]]

- Como bloque
	- Se hace que una parte en donde trabajamos con recursos compartidos sea sincronizada.
	- Todas las instrucciones del bloque se ejecutarán secuencialmente.

![[Pasted image 20240830114553.png]]

- Por debajo, mientras el program counter avanza, si llega a un bloque synchronized, entonces se pone una cola para que la gente que está intentando acceder espere.

# Lock

- Lockear una parte crítica del código.
- Declaro un lock que dice, a partir de acá esta parte del código se ejecuta de forma secuencial.
- ReentrantLock -> Quiere decir que cuando un thread adquiere un lock, entonces solo el mismo thread lo puede volver a lockear mientras está lockeado por este mismo. No son muy comunes. Se usa cuando es algo complicado en donde no sabés si lo temrinarás bloqueando a vos mismo -> Problema de diseño. Tratémoslo como un lock simple.
- En despe se usan mucho lo que son snapshots. Catálogos vivos en memoria que se actualizan cada cierto tiempo (monedas por ejemplo). Si todos lo queremos leer nos deja leerlo tranca, pero si uno quiere escribir, entonces  tenemos que esperar.
- En despe, la base de datos nos puede dar ciertas garantías de concurrencia.

![[Pasted image 20240830115138.png]]


Interleaving arreglado:

![[interleavingArreglado.png]]


# Problemas comunes de concurrencia

- Escribir un archivo en un repositorio compartido
- Lectura de datos y escritura en bases no sean consistentes (hay bases que no garantizan la consistencia de los datos y puede haber condición de carrera)
- Mala utilización de synchronized que provocan problemas de performance.
	- Si lo usás todo el tiempo, entonces la concurrencia se pierde.
- Deadlock.
	- Se da cuando tenemos varios hilos esperando por recursos que están cruzados.
	
![[deadlock.png]]

# Livelock

- Dos recursos, coca y vaso. Dos vasos una coca. Un livelock sería que ambas personas digan constantemente "PAse usted".
- Sucede cuando se chequea que nadie quiera el recurso antes de tomarlo.
- Es un caso de exceso de cooperatividad.
- Si tenemos problemas muy raros en los locks




En linux, todos los hilos y procesos son tratados como lo mismo, tienen una sola interfaz. Lo único es que si se muere el proceso padre se muere el hijo. Si el padre no reconoce que salió el hijo el padre queda zombie. NIngún hilo que no tenga el mismo padre (kernel space memoria) no pueden acceder al heap.


# Hilos Java

- Hacemos un objeto de Java que extiene **Thread**. Tenemos que hacer override de run.
- Luego instanciamos el Thread y le hacemos run. SI hacemos start en vez de run solo se afecta a sí mismo el synchronized, entonces no le imposta si otro fue lanzado primero.
- En start, si se intenta hacer start de un thread que ya le habíamos hecho start, entonces explota.
- Problema: Sólo se puede heredar de una calse.
- EN el mundo real usamos Runnable. Le pasamos a un thread algo que implementa runnable.

![[Pasted image 20240830140141.png]]
- Usamos un ThreadFactory para crear los threands. Usamos executors.
- SI le decimos que es un DAemon entonces sobrevive al padre.

![[Pasted image 20240830140509.png]]

- No solemos crear thread directamente. Usamos una threadpool.


# Estructuras concurrentes en Java

- Estrctura de datos -> Colección de elementos. Nos permite hacer operaciones sobre esos tipos de datos. Cada estructura tiene su propia forma de guardar información en memoria. Array Linked list hashmap.

## Thread Safety

- Cuando un objeto o método permite que varios hilos puedan ejecutarse de forma concurrente se lo conoce como thread safe
- De forma análoga, si esto puede ocasionar algún comportamiento no deseado se conoce esa clase como not thread safe.
- Listas ¿Thread SAfe?
	- No. Si se agregan elementos de distintos threads, pero se agarran del mismo nodo, entonces la lista bifurca.
	- TEnemos una estructura concurrente CopyWriteArrayList.
		- ESta copia la lista mientras la escribe y luego hace que la copia sea la original cuando alguien deja de leer la lista.
- HAShmap
	- Compute if absent. SI está lo devuelvo, si no está lo obtengo
	- COncurrentHashMap
	- Segundo hilo espera la ejecución del primero.



- Qué pasa si a threads virtuales le ponemos tareas CPU bound?
	- NO se va a caer, pero son inútiles para eso.
	- SOn muy buenos para hacer I/O bound operations
	- ES un threadpool por varios virtual threads, pero si lo mandás a una operación CPU bound entonces solo corren pocos.
	- LAnzás virtual thread esperando a que un servidor te devuelva algo.



Visual VM nos muestra los threads activos vs inactivos.

Buddy -> SUeldo --> SEba Franco y Lucio clase de consultas de sueldo.