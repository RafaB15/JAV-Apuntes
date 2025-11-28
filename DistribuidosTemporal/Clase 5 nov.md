- Nodos únicos tienen estado.
- Usar algún elemento de comparación (?). 
- Eventualmente vuelve el nodo, con lo de docker no sé cuanto.
- Si se cae el cliente, hay que mandar los end of files. O end of files especiales. Hay que limpiar todo.

# Intro a Sistemas de Tiempo Real

# Sistema de Tiempo Real (RT)

- Sistemas cuya evolución se especifica en términos de requerimientos temporales requeridos por el entorno
	- Me indica a nivel temporalidad cómo se va a comportar
	- El sistema podrá responder algo en cierto lapso de tiempo
- La correctitud del sistema depende de que entregue respuestas correctas en tiempo correcto.
	- Hasta una calculadora cumple. Si te garantiza que retorna a + b en menos de x ms
- Un sistema RT tiene al menos un servicio RT.
	- Si alguno en la cadena lo es, todos lo son,
- Sistemas RT:
	- Electrodomesticos digitales, medidores de señales, mediiciones por sensores, control de automoviles.

## Tipos

### Hard RT:

- Se debe evitar todo fallo relacionado con el tiempo de delivery.
- Perder un deadline o plazo de respuesta es un fallo total.
	- Sistema tolerante a fallos tiene que documentar qué pasa cuando sí falla.

### Soft RT

- Fallos  relacionados con el tiempo de delivery pueden ser admitidos ocasionalemnte
- La utilidad de un resultado disminuye tras el deadline.

Raspberry -> Compu en pequeño
Arduino -> Tiene un microcontrolador adentro. Mucho más simple. Sirve para cosas real time porque tenés control total al ser tan simple.

# Previsibilidad

- RT implica previsibilidad, no performance
	- Sistemas veloces pero sin previsibilidad
		- No son RT
	- Sistemas previsibles con tiempos característicos lentos
		- Son RT
- Se trata de hacer un correcto scheduling para que se cumplan los deadlines previstos por diseño.

# Comunicación

- RT requiere comunicación fiable y sincrónica (con deadlines bien definidos)
- TCP/IP: no permite asegurar estos atributos. Es best effort. No te garantiza el tiempo.
- Comunicación Serial: permite control sobre estos aspectos
	- COmo Profibus
- Ethernet: pued ser utilizado en capa física
	- Evitar no deterministicos en protocolo de capas superiores
	- Switching determinístico: necesario en colisiones en transmisión
		- Como Profinet

# Fault tolerant real time

- Fallos del tiempo
- Soft RT:
	- Sisteams web de gran escala por ejemplo
	- Ponele, 99% de requests se responder en 2 segundos. El 1% restante se responde en 10 seg. Se admite un outlier cada 1M reqs.
- Hard RT:
	- Misión crítica
	- 100% de los requests debe resolverse en 1 seg. Frente a errores se asume un fallo catastrófico y se recomienda hard reset
	- Muy importante revisar falctor Maintainability
		- **Tiempo para reponerse ante un error**


# Sistemas de COntrol

- NO ENTRA EN EL FINAL


# Programaci+on y tiempo real

- Scheduling es imporante
	- Apropiado (non preemtive)
	- Esquema de prioridades para poder cumplir deadlines