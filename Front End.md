- HTML
	- Lenguaje de markup para la elaboración de páginas web, interpretado por el browser. Compuesto por tags.
	- Estructura de la página
- CSS
	- Lenguaje de diseño gráfico para definir y crear la presentación de un documento creado con HTML.
	- Diseño y estilo de la página
- Javascript
	- Más programación. 
	- INteracción de la página.

# HTML
- HyperText Markup Languaje
- Utiliza marcas para etiquetar tecto, imágenes y otro contenido.


![[Pasted image 20240930095627.png]]

- Importante tener en cuenta el lugar en donde ponemos la carga de los archivos. EL browser lo lee de arriba a abajo, si querés que tus estilos estén disponibles tan rápido como sea posible, tenés que poner los estilos arriba.

![[Pasted image 20240930095856.png]]


# CSS

- Cascading Slide Sheets.

## Modelos de caja

- Define cómo se diseñan y colocan los elementos en el navegador
	- **Content**: Es el área donde se muestra el tecto y las imágenes.

![[Pasted image 20240930100125.png]]

- La sintaxis se basa en dos lementos, selector y declaración
	- Selector, patrón que determina qué elementos del documento JTML serán seleccionados.
		- Universal: \*
		- Clase: .clase
		- Por id: \#id
		- PSeudo clases y pseudo elementos. a:hove, p::first-line
![[Pasted image 20240930100209.png]]

![[Pasted image 20240930102331.png]]![[Pasted image 20240930102822.png]]

- Web view es como un chrome headless (no entendí anda).Si te falla, por un segundo no se ve nada, así sabés que es una webview.
	- APlicación nativa que levanta una aplicación web.


# EVA

- Antes el diseño de la aplicación no era consistente.

![[Pasted image 20240930112827.png]]

- 4 herramientas principales.



- HTML da soporte para validaciones
- Interacturar con la caja que tenemos hoy en día en despegar
- No es necesario tener un autocomplete

# Javascript

- Antes las páginas eran todas estáticas de html.
- Provee una solución a la necesidad de tener lógica programática en el lado del cliente.
	- Java no tiene nada que ver. Ponerlo en el nombre fue solo por marketing.
- Orientado a objetos, tipado débil. 
	- A diferencia de java que es orientado a clases y tipado fuerte.
- Javascript es interpretado.
- Más tarde javascript implementa clases.
- ECMAScript es la definición del lenguaje, JS es una de sus implementaciones.
	- Su propósito es el de estadarizar qué funcionalidades están definidas en el lenguaje, para que luego los clientes los implementen.
![[Pasted image 20241001134320.png]]

![[Pasted image 20241001134331.png]]

- Lo más usado es const.

![[Pasted image 20241001134539.png]]

![[Pasted image 20241001134648.png]]

![[Pasted image 20241001134801.png]]

![[Pasted image 20241001134837.png]]


![[Pasted image 20241001134914.png]]

- Null es ausencia de valor
- Undefined es la ausencia de atributo

![[Pasted image 20241001135040.png]]


![[Pasted image 20241001135117.png]]

![[Pasted image 20241001135137.png]]

![[Pasted image 20241001135259.png]]

![[Pasted image 20241001135359.png]]

![[Pasted image 20241001135614.png]]
![[Pasted image 20241001140055.png]]

- PErmite definir funciones para que no tengan que repetirla todo el tiempo.
# Typescritp

- COnstruido sobre javascript
- A veces implementa antes cosas que javasript
- Implementa tipado fuerte
- NO te deja acceder a atributos que no existen.
- Javascript la compilación sucede en tiempo de ejecución.
- POst buildear el proyecto, al browser se la pasa javascript a pesar de estar escrito en typescript.
	- Browser solo implemento javascriot.


## Asincronismo

## Promise

![[Pasted image 20241001140933.png]]

- Promise vs Future 
	- Promesa es un valor que vas a tener en una fuuto.
	- Future estás seguro que vas a recibir un valor
	- Los then reciben callbacks.

![[Pasted image 20241001141347.png]]


- Se parece más a lo que es java.
- COmpletamente prohibido los async await porque si rompe no te da el error parece
- MOnti es team promesa.

![[Pasted image 20241001142050.png]]

- Se disparan por interactual con el dom/la pǵina.
- Callback function
- **Burbujeo de eventos** Cuando lanzás un evento con un botón, a menos que lo frenes,le llega a todas alas superclases.
	- EN los lugares puntuales en donde tenés un handler puntual, tenés que decirle che cortá tu ejecución acá.


![[Pasted image 20241001142802.png]]



# Event Loop

![[Pasted image 20241001143006.png]]

![[Pasted image 20241001143048.png]]

![[Pasted image 20241001143814.png]]
# DOM

![[Pasted image 20241001144705.png]]

- Ve la página como un árbol.

![[Pasted image 20241001144727.png]]

- NOs permite seleccionar objetos en el dom a través de distintos atrbutos.
- No es recomendable acceder a cosas por ID.


- Await siempre con catch 

![[Pasted image 20241001145159.png]]


# React

- React es una biblioteca de JavaScript para construir interfaces de usuarios (a veces se confunde con un framework react).

## Virtual DOM

- Es una copia del DOM interna. Los cambios primero los hace en este para luego hacer solo los necesarios en el real.
- EN el then de la promesa de paquetes podemos poner un use state para que actualice el estado del alguna lista de cosos.

![[Pasted image 20241002120213.png]]

# EVA react components

- Son componentes pre armados por el equipo de despe.

![[Pasted image 20241002123135.png]]

![[Pasted image 20241002123255.png]]

