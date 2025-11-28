# Business Intelligence

- USo de estrategias y herramientas que sirven para transformar datos e información en conocimiento, con el objetivo de mejorar el proceso de toma de decisiones en una organización


# Data Platform

## Batch

- Construcción de herramientas para la generación de pipelines de datos

## Streaming

- Ingesta y comunicación de eventos que ocurren en toda la platafora.

## Tracking

Trackeo de los eventos producidos por acción directa del usuario final.

## Analytics

- Provee las herramientas de explotación de la información que se encuentra en el Lake.

## Observability

- Desarrollo de herramientas de acceso y auditoria sobre los Data Product generados.
- Con New RElix el foco es la aplicación, acá el foco es el negocio, para qué vas a usar los datos
	- Acá no mandan todo a new relic porque es muy caro.
	- NO lo podrían cruzar con todas las otras cosas que están en el data lake,
	- Gente purista de las métricas te dice que new relic es malo, porque perdés algunos paquetes y new relic te muestra un promedio dibujando bien las métricas
		- Grafana te puede dejra ver las mátrica en HD, new relic no.

# AI

- Implementación de DAI Data Companion con el objetivo de potenciar todo el resto de las herramientas.


![[Pasted image 20241009101907.png]]

- Hive es como una bdd llena de punteros de donde está la información del datalake, no la info en sí.


## My data

- Plataforma donde ingresan los usuarios para usar la plataforma.

## Problema de la ingesta

- Como llega la información al datalake
- Múltiples  equipos produciendo datos
- 250 + tópicos
- 750k eventos por minuto
- Picos de 1.2M por minuto
- 2K + tablas importadas por día
- Storage: 550T (S3) +


- Cada app puede tener bdd, pero igual se manda una parte de esta al lake para hacerlo disponible para todos

- LO de batch re interesante

![[Pasted image 20241009114554.png]]


- Apache Kafka gestiona un sistema de colas, que particiona las colas en diferentes computadoras
	- Cada broker es una instancia de Kafka
	- DIvide el problema de la cola de mensajes en problemas más pequeños.
	- Permite tener un backup de cada uno de los datos
	- Si un mensaje va a un broker, se puede duplicar en otro broker más.

![[Pasted image 20241009121720.png]]