- No poner autoack. Después hacemos manejo de excepciones
- Cuando mandás una signal a rabbit, siempre sale con código 137.
	- Rabbit no lo van a tirar.
	- Si tirás un sigterm debería salir con código cero, el sistema debe estar preparado para cerrar sus cosas. NO es escribir exit cero, hay que ir y cerrar todo.
	- Con qué casso me puedo encontrar
		- Cerrar conexión con rabbit
		- EStar en el medio de procesar algo 
		- Si vos lanzaste hilos, entonces los procesos no son afectados por la señal.
		- EL proceso que seteó el sighandler tiene el modo interrupción activado.
		- ESto debería correr en el hilo principal, el calback también.
			- Sig TP colas persistentes
- Pasar una función por parámetro al middleware para que haga algo con lo que da la cola.
- Podemos fijarnos si las colas que consumen de mi nodos se consumieron cmopletamente cuando terminé el archivo.
- NO está tan bueno el polling de colas de alejo.
- Vale que conozcan la cantidad de otros paquetes 
- RESTART ON FAILURE
- Acordarse que lo bueno de un sistema escalable es que tarde lo mismo independientemente de la cantidad de nodos.


# Sincronismo

- Los términos sincrónico / asincrónico dependen del contexto:
- Ejecución de Eventos
	 - Sincrónico = bloqueante
	- Asincrónico = no bloqueante
- Comunicación entre grupos
	- Sincrónico = Entidades interactúan entre sí
	- Asincrónico = Entidades son independientes
- Sistemas Digitales
	- Sincrónico = Entidades coordinadas por el mismo reloj
	- Asincrónico = Entidades coordinadas por diferentes relojes
- Sistemas Distribuidos
	- ??

**En sistemas distribuidos**

- Un algoritmo / protocolo es sincrónico si sus acciones pueden ser delimitadas en el tiempo
	- **Sincrónico**: Entrega de un mensaje posee un timeout conocido
	- **Parcialmente sincronico**: Entrega de un mensaje no posee un timeout conocido o bien el mismo es variable
	- **Asincrónico**: Entrega de un mensaje no posee timeout asociado
- ¿Cómo se generaliza esto para un sistema?
	- Steadiness
	- Tightness


## Propiedades

- Timeout de Delivery ($T_{Dmax}$ ) 
	- Todo mensaje envíado va a ser recibido antes de un tiempo $T_{Dmax}$ conocido
- Tiempo de Delivery ($t^P_D (m)$) 
	- Es el tiempo que tarda un mensaje **m** en ser recibido luego de haber sido enviado por **p**
- Steadiness (σ) 
	- Máxima diferencia entre el mínimo y máximo tiempo de delivery de cualquier mensaje recibido por un proceso 
	σ = max($T_{Dmax}$  - $T_{Dmin}$  )
- Tightness ( 𝞽 )
	- Máxima diferencia entre los tiempos de delivery para cualquier mensaje 
	- m ∀ p,q: 𝞽 = maxm,p,q (tpD (m) - t q D (m))

## Clock Driven

- Se sincroniza con relojes.


## DElivery de mensajes HOld BAck Queue

- ENvío de mensajes no es lo mismo que delivery de los mismos
- EL delivery consiste en procesar el mensaje provocando exentualmente cambios en el estado del proceso.
- Los mensajes se mantienen en una cola que permite controlar el momneto en que se lo libera


## Orden sincrónico

- Todo mensaje posee el mismo timestamp tanto en el proceso emisor como en el receptor. ES decir, la transmisión de mensajes insume tiempo nulo.

## Orden FIFO

Todo par de mensjaes desde un mismo emisor a un mismo receptor se entrgan en el orden en que fueron enviados.

## Orden CAusal

- Todo mensaje que implique la generación de un nuevo mensaje, es entregado manteniendo esta secuencia de casualidad sin importar el receptor.

- POdemos llegar a un punto en que todos los nodos recibieron el mismo mensaje, lo que les dice que están sincronizados y pueden borrar el resto de mensajes.
## Orden Total

- Todo par de mensajes entregado a los mismo receptores es recibido en el mismo orden por esos receptores.

# Estado y Consistencia

## Estado

- EStado local
	- Instante T según la sumatoria de todas las variables i del proceso j en un momento de tiempo
- EStado global
	-  Estado de todo el sistema en el instante T de tiempo uniendo los estados locales.

### Sistema como máquina de estados

- Consiste en modelar el sistema como una serie de estados.
- Un estado evoluciona al siguiente estado por la ocurrencia de un evento
- Asumiendo instrucciones determinísticas
- Test unitarios con elementos random recordar que era por seed