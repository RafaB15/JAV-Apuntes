Usuario: 
- Pudede ser otra app en vez de ser una persona
- EL usuario choca contra la capa de presentación

Presentación:
- COntroler: TIene lo de los gets, los post. SI es lo que espera lo apsa a la siguiente capa
- COn la UI le mostramos al usuario información de la aplicación. Puede incluso ser un json
- Define como muestro las cosas y qué hago ante las solicitudes de los usuarios

Business logic:
- COrazón de la aplicación
- Tenemos los services
	- Lógica de negocio
	- Cálculos de entradas de la última capa
	- Validaciones
- MOdelos
	- Clases que diseñamos y tienen un sentido en nuestro dominio

Data source:
- Se encarga de interactuar con la fuente de datos
- ES una capa que puede no existir
- No necesariamente accede a una bdd como tal. A veces se encarga de pegarle a otra aplicación que le devuelva datos. 
- Tenemos provider DAOs para que nos devuelvan información.
- DTO se acoplan a lo que les llega para transformarlo en mi modelo (?)

# Ventajas

- EStá bueno separar en capas porque es más fácil de mantener. Agrupamos las cosas con un criterio y funcionalidad en común.
- Cada capa sólo se puede comunicar con las adyacentes. 
- SI tengo que sustituir tecnologías, es más fácil, pues simplemente hay que cambiar la capa.

# Desventajas

- Tener más capas puede capaz hacer la app menos performante.
- Puede que se tengan que cambiar muchas cosas para las conexiones

![[3Capas.png]]

MVC-> VIsta y controller a presentación. Model a business logic y data source. 

![[3CapasMVC.png]]