# ¿Qué es?

- Framework
- Open Source
- Modular

# ¿Qué nos ofrece?

- Inyección de Dependencias
- MVC, Seguridad, Acceso a Datos

**Módulo:** SpringBoot

Yo te doy la tubería para que solo te dediques a tu código de negocio

![[Spring.png]]

- Spring tiene un contenedor de inversión de control Application Context
	- En ese contenedor tendrá todas las dependencias.
	- Sabrá como crear instancias de objetos que nosotros le pidamos, inyectándoles las dependencias que los vuelvan tal, que obtiene a partir de un archivo de configuración.
	- Le podemos definir lo que haga post construcción o pre destroyed.
- Un **Bean** será el objeto que Spring va a mantener en memoria en el application context. Le podemos decir a Spring que lo inyecte donde lo necesite.
	- Le podemos decir cuantas instancias necesitamos o si sólo queremos una.
	- Lo usa Spring para crear una instancia y dejarla disponible a otros objetos.


![[SpringPom.png]]

# Configurar

- Qué debemos configurar
	- **Cantidad de instancias** de una clase
		- Identificar las instancias con un nombre específico.
	- **Dependencias** que queremos que resuelva.
- Cómo configuramos
	- XML -> misma que el pom
	- Annotations
	- Simplicidad
	- Mantenibilidad
	- Flexibilidad
-En despe se usan más annotations a menos que sean casos muy complejos y usan xml.


## Annotations

-  Arroba arriba de las funciones
- Meta información. Más datos que le damos al código. Spring los lee y los toma
- Los encontramos
	- Ventajas de las Anotacione previos a una firma de un método
	- Arriba de la declaración de una clase
	- Previo a un parámetro en una función
	- Previo a un atributo.

- @Component
	- Le informa a Spring que debe instaciar la clase.
	- Por default, solo se creará una única instancias (Singleton)
	- Se agrega previo a la declaraci´on de una clase.
- @Autowired
	- Le informa a Spring que debe encargarse de resolver dependencias.
	- Se puede usar antes del constructor (Recomendado): Resuelve todos los parámetros que recibe desde su instanciación.
	- Previo al setter: Usará el setter para inyectar la dependencia y sólo usará los que tengan la anotación.
	- Previo al atributo (No recomendado): Solo resuelve la inyección de dicho atributo.
- @Qualifier("string")
	- Identifica diversas implementaciones
	- Acompaña al @Component para identificar la clase con el nombre que definimos.
	- Acompaña al @Autowired para insertar la implementación que queremos.
	- El autowired puede resolver solo cual instancia se quiere si el nombre de la misma coincide con el nombre que le dimos en el QUalifier de la declaración.
	- Nos permite identificar unívocamente a distintas implementaciones de un objeto en caso de que queramos que se instancie un objeto con otro en específico.
- @Bean
	- Permite generar la **contrucción manual** de ciertas instancias complejas.
	- Spring denomina Bean a todos los objetos que resuelve por su IoC. Esto quiere decir, que los COmponent que vimos antes, son Beans para Spring.
	- Bean es cada instanciación que hace Spring y que va a mantener en su contenedor para poder inyectarlo donde sea.
- @Configuration
	- Identificas la clase donde podremos agregar los Bean.
	- SI anotamos una clase con config, entonces Spring la busca primero para generar el ApplicationContext. Es la configuración de Spring para cuando queremos hacer algo más complicado algo más complejo que con el component.
- @ComponentScan("path")
	- Sirve para identificar el paquete donde queremos que Spring haga su escaneo.
	- EL path es opcional, en caso de no incluirlo, escanea el path de la clase.
	- Busca todas las annotations y los identifica
- @EnableAutoCOnfiguration

# Spring Rest

- Anotaciones para Rest
- @RestController
	- COntrolador donde Se controlan los puertos expuestos
- @GetMapping(path="/", produces)

# Patrón MVC

- Desacopla responsabilidades
- **Model (lógica + datos)**
- **View (representación del model)**
- **Controller (interacción del usuario)**
- Java tiene variaas formas de implementarlo, el más utilizado actualmente es Spring MVC
	- Struts, Guava, etc
- Actualmente es una arquitectura muy difundida.

![[MVC.png]]

# Spring MVC

- Componente de Spring
- Implementa MVC
	- Con vistas HTML
	- Devolviendo JSONs
- Está basado en la API de Servlets
- Permite utilizar el IoC de Spring Core.
- Permite definir rápidamente la API.




Spring busca main
Usamos spring para delegar la instanciación
A repro ponerle @Service
Constructor autowired
@Service te inyecta una instancia del mismo tipo que (clase). Su fuera un component, espera que ddentro de nuestra clase tengamos un arroba bean con métodos que devuelvan tipos que son Beans.

Primero va por @configuration, luego @component.


Qualifier lo usamos cuando tenemos más de uno y hay que diferenciar.
![[Pasted image 20240826143653.png]]

![[Pasted image 20240826143833.png]]

![[Pasted image 20240826143918.png]]

Por qué configuración? Porque acá podemos generar instancias que no sea a través del arroba component. El nombre del bean será el nombre del método. 
![[Pasted image 20240826144117.png]]
![[Pasted image 20240826144430.png]]

@Bean se usa en arroba configuration o en los tests. Solo ahí parece.

![[Pasted image 20240826144756.png]]

![[Pasted image 20240826144914.png]]

SpringBoot application es @SpringBootApplication: @ComponentScan + @EnableAutoConfiguration + @Configuration
![[Pasted image 20240826145051.png]]


Cada anotación identifica a la clase con su responsabilidad. COntroller es REst, service es una funcionalidad o servicio que necesita el controlador para hacer su función. COnfiguration se instancia primero, component, repositrory por acceso a datos.

Component scan te escanea para abajo. COmponent scan está includio en SpringBootAPplication.

CUando usamos abstracciones y cualificadores, nuestro bean es abstracto y luego 

LA ventaja es que si respetamos el qualifier, entonces si tenemos que cambiar la instanciación de un objeto, tanto los parámetros que recibe como los nombres de las subclases

No todas las instancias tienen que usar inyección de dependencias. 