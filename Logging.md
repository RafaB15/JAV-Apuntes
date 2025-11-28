- Registro secuencial en un archivo de los acontecimientos relevantes que afectan nuestra app.
- **Por qué**
	- Para ver en tiempo real cómo se comporta nuestra aplicación
	- Para registrar qué flujo siguió un caso específico.
- **Qué información nos interesa loggear**
	- Decisiones que tomamos en algún punto de la aplicación
	- Excepciones y errores inesperados
	- Información útil para desarrollar
	- Configuración de la aplicación
	- Interacción con otras aplicaciones.
- **Qué no loggear**
	- Passwords
	- Credenciales
	- Datos personales
	- Tarjetas de crédito
	- Datos sensibles en general
	- Información poco o nada útil
- **UOW** -> Unit Of Work. Identificador para hacer trazabilidad de un caso cross aplicaciones. Es un identificador que te llega de las requests y se muestra en los logs para que podamos trazar una línea entre diferentes logs.
- Queremos evitar que los logs sean difíciles de leer.
- Formato:
	- Timestamp + Contexto + Información
	- Timestamp -> EN qué momento ocurrió
	- Contexto -> Dónde pasó. Qué parte del código. Nombre de la clase con algún evento. El UOW. El request ID. x client
	- Información -> La información neta de lo que queremos loggear
	- Es autocontenida, no referencia a otra línea de log.
	- En una sola línea.
	- Incluimos stacktrace si encontramos una excepción.
- ¿Hay logs más importantes que otros?
	- Los errores son muy importante. Siempre hay que loggearlos.
	- La información útil para desarrollar nos sirve solo en ese momento.
	- La configuración inicial de la aplicación
	- Las decisiones que tomamos en la aplicación. (chequear diapo)
- Donde loggeamos.
	- En consola
	- En un archivo
	- En otra máquina -> Mando los logs a un lugar donde se estén centralizando.
	- En un mail
	- En una base de datos
- Hoy en despe los mandan a nebula y de este a grafana. En grafana queda por una semana máx. Para cosas más permanentes usan otra cosa.
- **Loggear demasiada información, problemas**
	- Lleva mucho tiempo buscar algo específico
	- Ocupan mucho espacio en el disco. EL espacio cuesta y es limitado.
	- SI lo guardamos en otra máquina, generamos mucho tráfico de red
	- Consume tiempo de la aplicación

# Niveles de logging
- De menor a mayor
	- Debug -> Información útil al momento de desarrollar
	- Info  -> Información útil de la app (Como el caso de convertidor de moneda de despe)
	- Warn -> Warnings sobre potenciales problemas. No son errores, pero pueden llegar a fallar (Tenés una biblio deprecada por ejemplo)
	- Error -> Errores que permiten que la app siga corriendo
	- Fatal -> Errores que hacen explotar todo por los aires
- SI queremos ver debug, entonces vemos todo. Si queremos ver warn, vemos warn error y fatal.


![[Pasted image 20240821142920.png]]

# Logs en Despegar

- **Grafana** -> Es donde vemos los logs de los que estuvimos hablando. Nebula agarra los logs en consola para mandarlos a grafana, desde donde los podemos ver.
- **Newrelic** -> No lo usamos puntualmente para logs. Muestra info de la app, recursos, request por minuto,porcentaje de error que tenemos. Podemos configurar un appender, le definimos al logger donde va a mandar los errores.
- Otras herramientas: Lookout, Sherlock -> Lookout ve interacciones entre aplicaciones de despe. Sherlock registra interacciones entre apps de despe y proveedores externos. Estás persisten mucho más en el tiempo.


# Dependencias

- logback-core-1.2.3
- slf4j-api-1.7.29 -> Estandar de java
- logback-classic-1.2.3

- Configuramos con un archivo logback.xml