- Como se organizan a nivel equipo
- En shopping tenemos la responsabilidad de acompañar y llevar al usuario al último paso previo a la compra.
- Tienen la home de despegar. Resultados, detalles, página intermedia, distintos productos con y sin fecha.
# Productos

- Estos productos se pueden vender por sí mismo. Los usuarios los pueden adquirir solos.
	- Vuelos
	- Alojamientos (Hoteles y alquileres temporales)
	- ONA (Others non air)
		- Destination Services (DS)
			- Transfers
			- Actividades (TOurs y Tickes)
			- Asistencias
		- Autos
- Paquetes
	- Es el foco de la empresa.
	- Invitamos al usuario a paquetizar.
	- Cuando se hace un flujo stand alone se les suele sugerir a los usuarios que agreguen cosas a su compra.
	- Vuelo + Hotel es lo que más vende. Por debajo reutiliza lo de Vuelo + Alojamiento
- Nosotros no es que vendemos el producto, sino que conectamos a la gente con los proveedores que tengan cosas para vender.
- Hay una tensión con la necesidad de sostener el precio de algo y vender lo que tenemos. Si un hotel tiene una habitación que no se vende hay que hacer algo.
	- Se suele traducir en tarifas opacas. Son tarifas preferenciales pero no quieren que se vendan muy bajo. La necesidad de cubrir inventario que se les queda nos da una base de la cual partir para construir estas ofertas en forma paquetizada. NO las mostramos solas con un precio más bajo para que la gente no se haga ideas, pero si la vendemos junto a un vuelo la gente no sabe qué vale qué.
- Ya la tecnología no es lo que nos diferencia en el negocio, pues las aerolíneas y hoteles también tienen. NOs diferencia poder dar precios diferenciales a través de paquetes. 

- Queremos que la experiencia en la página sea unificada, pero al mismo tiempo diferenciarnos de nuestra competencia en el sitio.
- EL usuario pone fechas para el flujo de alojamiento con fechas.
	- Checkout ya no forma parte de shopping. Es checkout. A veces hay una página intermedia para ofrecer algo extra al usuario y es parte del flujo de shopping.
	- Luego al comprar pasás a la pag de gracias y se da el flujo de posventa.

![[FlujoShopping.png]]

- Todos tienen por detrás una arquitectura de microservicios.
- UI
	- Aplicaciones más front end.
	- Tecnologías más de front, Angular para el framework de front en la mayoría. Node. Scala y Java en la API.
- Services
	- Tiene dos objetivos
	- Uno son los SM (search managers) 
		- Capacidades en lo que es gestión de búsquedas
		- Gestión de la cache (Nos permite reutilizar procesamientos que ya hicimos y usarlo en el mismo contexto)
		- Ordenamiento, paginado y filtrado de las búsquedas.
	- Aplicación de políticas comerciales
		- Pricing -> Definir el margen arriba que le vamos a poner a un producto dado su precio.
		- Taxes -> Vendemos en diferentes países a diferentes países. Hay toda un área de taxes para resolver estos problemas.
		- Selección de tarifas.
- Connectors
	- Es como un adapter
	- Integra todos los proveedores concretos que brindan el servicio (o llegamos a estos) y los adapta del mundo externo al mundo despegar.
	- Dada una búsqueda, conectores sabe a quién preguntarle y trae la información. Se lo unifica y llega una respuesta.
	- A services se le entrega algo desde lo cual partir que esté normalizado.
	- Suppliers 
		- Son los contratos que gestionamos de forma directa.
		- Nos proporcionan un inventario directamente.
		- Quitamos intermediarios, pues estos tienen su parte dentro de la cadena.
		- Área de sourcing busca contratos directos, los cuales cargamos en la capa de suppliers. Los propios proveedores pueden ir y cambiar su disponibilidad.
		- Es un ecosistema con un backoffice con logging de los proveedores. Tiene la parte de persistir eso en una base y disponibilizarlo.
	- Proveedores externos
		- Son API externas a las que nos conectamos por fuera de Despegar.
		- Para cada uno de los conectores, hay un módulo que sabe hablar con ellos.
- Stay -> Empresa en brazil, channel manager. Sincronizar disponibilidad en distintos lugares en donde es consumido
	- Solución pull channel manager -> Le pedimos nosotros el inventario
	- Solución push channel manager -> Nos envía cuando sucede algo.
- Otra forma más riesgosa es comprar cupos. En ese caso tenemos inventario. Para el hotel eso ya se vendió.

## Paquetes

**Composición**: Cpacidad de reutilizar aplicaciones frontend / backend para construir flujos complejos (v + h => paquetes)

![[FLujoPaquetes.png]]

- Reducimos mantenimiento de la plataforma
- Unificamos la experiencia de usuario
- Facilidad para modificar el orden del flujo
- Oportunidades de cross - selling + activacipon de tarifas de negociadas

# Organización IT

## Desarrollo
- Flights / Analytics
	- Da soporte a la venta de vuelos, ya sea en el flujo o paquetes propios
	- Analytics es el equipo con todas las aplicaciones que se encargan de registrar la información mientras se hacen bśquedas. 
	- A partir de registrar esta info se aplican varias lógicas arriba y se usa para dar distintos valores al cliente final
	- Por ejemplo, si se usa una búsqueda sin fechas, se fija en lo que la gente estuvo viendo.
- Accomodations / Reviews
	- Accomodations da soporte al flujo para hoteles y vacation rentals. 
	- Reviews es el sistema a través del cual podemos obtener información del cliente en base a los productos que vendimos.
	- Dado ciertos eventos, se muestran encuestas.
- ONA / PKG
- Home / Landings (Nymeria) / Comms / Loyalty / Apps / Frontend components
	- Nymeria -> Capacidad de un equipo de construir  las landing de forma más declarativa. Plataforma.
	- Apps android y IOS persiguen el mismo objetivo. La relación con la marca es más cercana al tener la app instalada.
- GAIA / Sofia
	- Equipos más nuevos.
	- Gaia está compuesto por matemáticos. Hacen modelos de machine learning para las cosas de despegar. La estrategia de ordenamiento. Poner arriba lo que mayor probabilidad de venta tenga.
	- Sofia es un equipo que se encargó de llevar adelante el uso de IA generativa dentro de despe.
## UX
- Diseño
- Contenido
- Research
- EVA
	- Equipo que nos provee el framework de estilos que usamos en Despe.

# Cómo llegan los clientes a shopping

- Metabuscadores (google, trivago, turismo city, kayak)
- SEO 
	- Búsquedas orgánicas
	- Google
- SEM
	- Motores de búsqueda pero pagás por tráfico
	- Publicidad me imagino
	- Aparecés en búsquedas que tal vez no aparecerías organicamente.
- Comunicaciones: mails, push notifications
- MKT OFF
	- Marqueting off
	- POsicionamiento de marca
	- Deriva en alguno de los otros canales.

# Cómo logramos venderles

- Usabilidad de flujo
- Inventario
- Precio
- Financiación

# Canales de venta

- SItio público, marcas alternativas del grupo despegar (VF!, BestDay, Viajanet, Passagens Aereas)
- Canales assitidos (call center, islas, ..)
- Dejamos de tener la parte de adquisición de clientes
	- Whitelabels (Santander, BBVA, Palladium, ...)
		- Deja a una empresa vender turismo bajo su marca pero con nuestro soporte
		- Nos quedamos con una comisión
		- Estos clientes le sacan provecho a un público cuasi cautivo por alguna condición
		- En santander tienen un modelo de puntos, entonces es un sitio en el que pueden consumir sus puntos.
	- Agencias de viajes
	- Integración vía API (b2b)


# Sponsors habituales
- Cada uno, con foco en su expertise entienda cuales son sus objetivos, su norte, y proponga necesidades a ser implementadas en el sitio, pasa por un proceso para pasar a ser algo implemntable, se define, se estima, se prioriza y se arma un plan que hace que todo el tiempo que va pasando, vayamos tomando estas mejoras y las implementemos dentro del sitio.

- **Producto comercial**
	- Es el sponsor dentro de la empresa que representa a los equipos comerciales detrás de cada uno de los productos. 
	- Seguimiento de estos
	- Oportunidades para que crezca el negocio.
- **Marketing**
- Revenue
	- Define la estrategia de pricing
	- Monitorea la parte que tiene que ver con los costos
	- Determina y baja las herramientas que estaremos desarrollando para definir los precios.
- Merge & Acquisition
	- Buscan oportunidades para comprar empresas
	- Crecimiento inorgánico -> Te trajiste el negocio entero
- B2B
- Loyalty
- IT
	- Mantenimiento y desarrollo de las aplicaciones a veces necesita cuestiones técnicas
	- Se define un backlog con cosas de la infraestructura para que esté a la altura de las necesidades.


- A veces hacen A B testing, mostrando a algunos usuario un modelo y a otros otro. Luego se compara a cual le fue mejor y ese se queda. La estrategia para medir se define de antemano.