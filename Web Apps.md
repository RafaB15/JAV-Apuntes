# Conceptos básicos

- Se puede acceder desde el navegador. Eso hace una abstracción que genera una accesibiliadd mucho mayor de la aplicación.
- No presenta problemas el SO.
- Kingbernes Lee vio un problema recurrente con le acceso a la información e ideó una solución
- Utilizó ideas preexistentes
	- HiperTexto
	- TCP
	- DNS

## HTTP

- Protocolo de transferencia de hipertexto.
- Cliente pide información al servidor.
- Se hace a través de un browser muchas veces.
- Protocolo de comunicaciones sin estado
- Transferencia de información
- Formato de hipertexto -> Permite al usuario navegar entre los recursos del servidor de manera amigable

### Anatomía

![[HTTP.png]]

- **Methods / verbs**
	- Get -> Solicitar información
	- Post -> POstear
	- Put -> Actualizar recurso entero
	- Delete -> BOrrar recurso
	- Patch -> Actualizarparte de recurso
	- Menos utilizados
		- Head -> Retorna código de estado, pero no el body de la respuesta. Get que no trae contenido. Podemos saber si info de la metadata fue cambiada sin traer el recurso entero.
		- Options -> Consulta qué servicios tiene disponibles el servidor
		- Trace -> Suma a la respuesta del servidor información de como fue el request que yo mandé.
	- GET, PUT y DELETE son idempotentes. Si lo hacemos muchas veces, el resultado es el mismo.
- **URI**
	- URI: Uniform resource identifier
	- URL: Uniform resource locator
	- URN: Uniform resource name

![[URI.png]]

- **Versión**
	- 1.1
		- Persistent connections
	- 2.0
		- Mejoras de performance
		- Request multiplexing
	- 3.0
		- EN estado de draft
		- QUIC: QuickUDP Internet COnnection
		- Usaría https
- **Headers**
	- Definen ciertos parámetros de la operación (metadatos), en formato key-values
	- User-Agent -> Identifica de donde sale la request -> Postman, Mozzila Firefox
	- Accept -> Formatos de respuesta que va a aceptar el cliente -> SOlía ser siempre Application/html, ahora sulee ser Application/json
	- Host -> Sitio web al que nos queremos conectar 
	- Connection -> Le dice al servidor si la conección seguirá siendo usada o puede ser descartada (para que no vuelvan a hacer el handshake)
	- En despe se utilizan distintos headers custom por convenciones internas, para ser más específico que le user agent. Otro que permita mockear una respuesta.
- Message / Body / PAyload
	- Representa al recurso en sí mismo

### Anatomía respuesta

![[Pasted image 20240823101950.png]]

- Headers
	- Content-Type 
	- Content-Lengnth
	- Expires -> Te dice hasta cuando la podés tener cacheada. Control F 5 hace que reload sin cache.
- Códigos de respuesta
	- 1xx
		- Informaicón general
	- 2xx
		- Success
	- 3xx
		- Redirect
	- 4xx
		- Client error -> Error mío, si no cambio nada sigue fallando.
	- 5xx
		- Server errors

# Herramientas del Dev

## Postman

## Curl

- Nos permite usar http, ftp (?) cualquier cantidad de protocolos
- - X es el método, la url va sin flag, -H ponemos uno por parámetro de header. -d es data
- SI ponemos -i nos da también los headers de la respuesta del server.
- -v Me trae más info de todo lo que hace en el proceso de la pegada.
- Se suele usar más para cuando quiero probar mi aplicación desde la misma máquina donde tenemos nuestra app si es que esta está fallando. Si está en la nube, puede pasar que no tengamos la opción de postman, entonces usamos CURL.
- Postman también te da el código CURL (símbolo de código a la derechita).

![[Pasted image 20240823103514.png]]

## Browser
- También te muestra la info

# WebApps

## Servlet

- API de Java para el manejo de WebApps
	- Clase java que extiende de javax.servlet (en algún punto)
- Exposición de un servicio
- Maneja request y responses
- Stateless / Stateful
- Hay differentes implementaciones de los servlets, como Apache Tomcat o Jetty.

![[JAVAserver.png]]
# APIs REST

## Estilo de arquitectura

- Arquitectura cliente - servidor
- Stateless
	- No guarda estado entre las requests
	- Como es stateless, entonces podés hacer que facilmente diferentes computadoras respondan a la misma request sin problema.

![[Pasted image 20240823113232.png]]


- Cache aware
	- Saber cuando una cache se vence
	- HTTP provee distintos mecanismos para cachear
		- Header Cache-Control
		- Uso de ETags
		- Expires y max-age
		- Vary
- Sistema de capas
	- De qué manera exponés una aplicación en http para que se acceda a ella.
	- Vos interactuás con una aplicación y querés tener encapsulamiento para mantener más fácil.
![[Pasted image 20240823113659.png]]

- Interfaz uniforme (madurez)
	- Niveles de madurez
		0. Swamp of POX (no RESTful)
		1. Orientada a recursos (representación, Id) -> Con la ruta, la url va a representar un recurso.
		2. Verbos HTTP y Status COdes
		3. HATEOAS


### NIvel 1 Orientado a recursos

- Los recursos se describen en la URI con sustantivos
- Podemos pensarlo como un sistema de archivos físicos.

![[Pasted image 20240823114224.png]]

## Nivel 2 Verbos HTTP y Status Codes

- GET para obtener recurso
- POST para crear recurso
- PUT para modificar totalmente recurso
- PATCH para  para modificar parcialmente recurso
- DELETE para para borrar recurso
- OPTIONS para ver las posibilidades de interactuar con un recurso.

# Nivel 3 hareoas

- La API es navegable
- Te dice las rutas a llamar para obtener más información
- Ejemplo: GET localhost:8080/directos/1 en nivel 3

![[Pasted image 20240823114841.png]]

# REST NO ES UNA BALA DE PLATA

- POST /processes/{id}/run -> Los recursos tienen que ser sustantivos, los verbos son los métodos. Entonces en una API rest, si querés exponer un servicio en el que al fin del día calcule cuanto quedó en la caja. Tenés que pensar cómo hacer para que todo cumpla las preceptos restful. POr ahí si pongo execution en vez de run pongo que quiero crear una ejecución.
	- Podemos hacer POST /processes/cierre/executions {"date": "20240823"}
	- Response status code 201 body {"id":11}
	- Luego con le id podemos hacer un get y que nos devuelva el status. Cosa que sería mejor no cachear por mucho tiempo.
- POST /orders/{id}/cancel -> El verbo está mal. Podríamos usar pathch y modificar el status de la orden.
- GET /users por fecha de nacimiento, país y antigüedad
	- Podemos pasar parámetros para filtros con GET /users?active=false
- Versionado
	- Podemos poner la versión en la ruta, pero eso no es un sustantivo ni recurso, entonces no cumple mucho pero zafa.
	- Podemos ponerlo como un parámetro en la llamada, en vez de como parte de la ruta.
	- También un subdominio se puede usar.
- Una API pública que usa cualquiera, no la podemos cambiar de un momento para otro sin avisarle a nadie.



- EL servlet es como se definió en java el punto de entrada de datos de una aplicación web. SE define cómo se reacciona a las conexiones.
- Para implementar el server este sale de JEtty. Es una implementación escrita en Java de un servidor web. Se pone como dependencia en el POM. EStas dependencias tienen las dependencias de Servelets de java como dependencias, entonces ya las tenemos.


- En el readme dice que podemos ejecutar hava -jar nombre_del_jar 
	- Para que esto funcione el jar tiene que estar construido de una manera que lo haga ejecutable.
	- También se necesitan las dependencias
	- Para tener esto, hay dos detalles en el POM. En el plugin que crea el jar (maven-jar-plugin), le ponemos \<mainClass\> y \<addClassPath\>true
	- Para que se copen el reso de jar hay que poner el java-maven-plugin
	- En el zip, en el manifiesto, van a estar las dependencias por haver declarado en el pom
- La implementación de doPut de servelet es poner 405 no method. LO tenemos que overridear o tira eso.