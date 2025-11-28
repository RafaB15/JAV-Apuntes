# RestClient

- La clase rest client tiene un método builder. Le podemos ir seteando los parámetros de configuración para después contruirlo y dejarlo construido.
- Se recomienda crear 1 restClient por cada servicio a consumir.
- Le damos la base url -> primera parte del url al que le estamos pegando. Tiene que ser la parte que nuclea a todas las apis que vamos a estar consumiendo.

![[SpringRestClient.png]]

- Luego el conector usa el cliente rest. verbo http + uri + retrieve + body.
	- Retrieve es ya te di todo ahora andá y pegale a la api. 
	- Body lee a un string todo lo que nos responden. También lo podríamos llevar a un objeto.

![[apiConnector.png]]

- El .body(Class) nos devuelve un objeto en el formato que le definimos.
- Si en su lugar hacemos un .toEntity(Class) devuelve un wrapper con los metadatos del HttpResponse
	- Status code
	- HEaders
	- Body (del tipo class)

## Configurar mapping del objeto

- Por defecto, Spring hace el trabajo de mapear por el nombre de la propiedad del DTP
- Puedo usar la anotación @JsonProperty("nombre")
- DTO -> TIpo de dato que solo usamos para representar los bodies de las requests. Luego apsamos esto a los tipos de dato que nos importan.

# Error Handling

![[ErrorHandling.png]]

- Extracción de una cuenta de banco con saldo negativo. ¿Quién tira el error?
	- Service tiene la lógica de negocio. Podría ser controller.
- No se pudo realizar un INSERT de mi entidad con un ID ya existente en la BBDD
	- Database
- Se produce un timeout contra otro servidor por un fallo de red
	- Deberíamos usar el REst client en el service, no en la base de datos. El conector hace la comunicación con el servidor, se va a enterar el conector.
- Recibimos un atributo que no posee nuestra entidad
	- Controller porque se el primero que le da cara a una request.
- División por cero, objeto nulo, intentar hacer comparaciones de valores entre 2 objetos donde uno es nulo.

![[Pasted image 20240828113315.png]]

![[Pasted image 20240828113400.png]]

![[Pasted image 20240828113500.png]]

El servicio arroja el error con response status.

También podemos usar response status exception

![[Pasted image 20240828113927.png]]

![[Pasted image 20240828114306.png]]

Error message es una clase nuestra. Le podemos poner lo que necesitemos. Se envía en la response.


![[Pasted image 20240828114649.png]]
Centralizamos los diferentes tipos de exceptions. Si tenemos un error en común, entonces 

![[Pasted image 20240828114826.png]]

Esto hace que cualquier excepción que se mande se traduzca al error, independientemente de en qué controller suceda. Sino pondŕiamos el exception handler en el mismo controller. Esto sirve para cuando diferentes controllers tiran el mismo error.


![[Pasted image 20240828115243.png]]

