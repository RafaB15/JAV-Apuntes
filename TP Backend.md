- packages
	- Le pegamos a reglas paquetes BI que nos dice las condiciones para los distintos paquetes que nos solicitan
	- Luego filtramos y devolvemos.
- pay
	- EL package ID lo generamos nosotros
	- obtenemos los datos y le pegamos al servicio de cobrador.

- Servicios a consumir
- BI
	- REcibe 3 parámetros
	- Paquete basic advance premium
	- defaultREsponse XDESP-DEFAULT son flags para testear.
- Servicio de checkout es a quien le pegamos para validar el pago. 
	- A veces simula un error 500. Hay que manejarlo.
		- Hay que simular 3 reintentos contra el servicio. Si no responde, devovlemos el error al cliente.
	- HAyq ue chequear los datos de entrada.
	- XDESP.FORCE-STATE simula los errores.
- Primer entregable hay que tener una arquitectura. El cascaron. 
	- HAy que hacer los conectores a los servicios que vamos a consumir. 
	- Test que validen esos servicios externos.
	- Implementar el servicio de healthcheck, este valida que la aplicación esté viva. Tendremos que implementar una pequeña apí de healthcheck.
- ENtregable 2, armado de paquetes
- Entregable 3, simular la compra.
- CUando ordenamos hay que primero ordenar por el 1er criterio, luego el 2do y así.
- Documentar código
- Warning cuando es warning. Info cuando es info.
- Source y pom en la raiz del repo. Como configurar el logback.
- Agarrá de info para abajo dice el xml.
- REspetar formato de los nombre al usar spring boot.
- A BI le tiramos el tipo de paquete que nos especificó el cliente y nos devuelve qué hace a un paquete de esa categoría.
- En /packages nos piden que generemos un paquete y damos como respuesta los paquetes con su id. Luego el usuario va al servicio pay y compra un paquete.

# Preguntas

- No me queda muy claro lo de reglas paquetes BI
- Cuando se compra un paquete lo descartamos? EL código tendríamos que ver que no se repita?
- Generación de paquetes. Identificadores. REcomendación hablar con el tutor por el tema guardado de ids.
- Entidad encargada de validar cosas guardamos ahí las tarjetas tal vez.
- El healthcheck es de nuestra app para saber que nuestra aplicación está levantada ejecutándose. Después cada aplicación de las que seamos clientes tienen su propio healthcheck. Muchas veces se chequean cosas dentro del healthcheck que hacen que mi app esté íntegra para funcionar bien.
- La idea de generar un id de paquetes validemos que sea un paquete existente. Hay que validar que previamente ese paquete existe.
- Respuesta de packages:
	- Offers to show, discarted y eso
	- Nosotros vamos a generar paquetes, pero me piden mostrar una cantidad. Entonces de los que generemos no vamos a mostrar todos.
	- Tengo duda de si habría que crear los ids -> Para mi va para leo esta.
- Request debería ser secuencial? TIpo primero preguntar por aviones para que los servicios bla bla -> Charlar con tutor.
- En la response tenemos que poner el vuelo de ida y el vuelo de vuelta.
- Duda test conectors
	- Mockearlos xd
- Cuando usar mocks y cuando usar endpoints con headers para forzar. 
	- Usando el del servicio nos garantizamos que del otro lado no me cambiaron ninguna cosa.
	- Son todas válidas las soluciones. o hacemos un mock o forzamos error.
	- Ir con el tutor obvio.
- Loggueamos por consola o en un archivo? 
	- Inicialmente loggear por consola y lo del archivo consultalo con tu tutor.
- Cuando queremos acceder a los servicios de business, vuelos etc. En swagger tenemos las url a la que le podemos pegar para obtener los datos.


# Lo que aprendo

- El conector tiene al rest client. El conector se encarga de hacer los llamados a la API y de obtener las respuestas en formato de DTO. Las devuelve en ese mismo formato.
- El servicio tiene al conector y un mapper, para decirle al conector que 

# Recomendación

- Podemos capturar todos los errrores con controller advice para que devuelvan el mismo mensaje para ciertos casos.

# Dudas 9 septiembre

Los ids no tienen que sobrevivir después de que muerre la aplicación.
APi pedimos cosas, a veces no se encargan de darte los hoteles que tienen la capacidad para los guests que especificamos.
Precio final del vuelo sería el adult total?
Precio de rental card cantidad por día.
Podemos devolver muchas habitaciones, pero tienen que ser todas del mismo hotel y de la misma clase. Adentro de rooms hay available rooms. Entonces te dice cuantas rooms de tal categoría y disponibilidad hay.
Flights route choices siempre trae dos, ida y vuelta, pero dentro del route choice tiene una lista que solo tiene un elemento. Por ahora sólo hay un elemento. Si vinieran más podríamos interpretarlo como una escala. Pero en la API por ahora sólo hay uno. Para esta api no está mal asumir cantidades en esos casos. 
Precio por noche por habitación o por persona? Este es por noche, por habitación.
Moneda siempre en Ars yea boi. Podés validarlo si así lo querés. 

En la ruta hay que devolver el flight id.
El precio por noche que ponemos en la respuesta tiene que ser precio por noche por el total. Entonces si tenemos 5 habitaciones habrá que poner cuanto sale 5 \* precio por noche.

Duda checkout BElu:
- SI manda la info mal envía el mismo error que cuando manda bien la información. 
- Si me piden determinado paquete para tal tipo, tienen que tener hoteles y vuelos y no hay ningún vuelo no puedo armar el paquete. Está bien devolver paquetes vacíos? SII
- SI no hay vuelos y sí hotel cuando me piden vuelos + hotel entonces no puedo armar paquetes respondo todo vacío.
- Si la api nos da un 500 nosotros devolvemos un 500.



- En lugar del switch en vez del for, podés tener un hashmap en donde tengo el tipo de producto y asociado a eso un chabon que sabe construir ese producto.
- Service orquestra todo. Va delegando en distintos lugares. COntroler habla con service. Service habla con cliente y otras cosas. Otras controllers y otros services podemos tener. A veces tiene sentido que los services empiecen a hablar entre sí. Es importante comunicarnos de forma horizontal o vertical,


- DEjarle a la cache adentro el local now
- Hago la Belu