# Logging

Para chequear logs in real time local
```bash
tail -f logs/appication.log | grep "lo que quieras" --color
```
- Herramientas
	- UOX (Unit of Work)
		- Unidad de trabajo que se mueve a través de diferentes aplicaciones
	- X-Client 
		- Header que identifica la aplicación
		- Podemos ver por ejemplo qué aplicación nos está aumentando mucho el tráfico.
	- Request Id
- Logs de Nebula
	- Podemos buscar en una interfaz más amigable

# Hardware

- Como desarrolladores somos responsables de entender y administrar los recursos de nuestras aplicaciones.
	- CPU
		- Cores y tipo de procesador
	- RAM
		- Máximo de tamaño dedicado a al app (manejo de heap JVM)
	- Disco
		- % de uso / IO


## Casos de uso

-  Eventos de industria  donde se necesita más capacidad (black friday)
	- Escalar verticalmente: Más recursos en una máquina con nuestra app
	- Escalar horizontalmente: Más máquinas con nuestra app.
	- Elegimos una u otra dependiendo de o el costo y el tipo de app
		- Si es un request super pesado, pero cada una hora, entonces es mejor escalar verticalmente.
- Comportamiento raro de la memoria y el procesador.
- TOP waste nos da recomendaciones de requerimientos

# New relic

- APM -> Application Performance Monitoring.
- Throughput requests por minuto
- Sabés qué controller es el que demandó más tiempo.


license key está configurada para pegarle a la cuenta de la escuelita.
Grafana atado a la máquina. New relic a tu aplicación.

SELECT count(\*) FROM Transaction  WHERE appName = 'TP-JAV-17-rafael-berenguel' AND destination = 'MIA'

