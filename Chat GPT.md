- DeepLearningAI -> Buen lugar para aprender de modelos.
- Prompt engineering for developers es curso que nos recomiendan.

- Estas inteligencias no piensan normalmente (solo la nueva o1), sólo escupen la información.
- Toma tu prompt y te escupe lo que piensa que viene después de eso.
- Jamás usar código directamente generado por LLM
- A veces hay cosas de nuestro prompt cosas que no tiene en cuenta para generar la respuesta.  Adherencia al prompt.
- Temperatura -> Mientras más alta, más variabilidad de las respuestas. Para el código nos conviene que sea baja.


# Casos de Uso

- Hay que intentar que las preguntas sean específicas
- Le podés pegar la documentación y decirle que haga algo con ese contexto.
	- Le podés pedir que te explique de una forma específica.
	- Le podés decir que base su respuesta en la docu y que no te conteste desde su conocimiento general. (Arquitectura RAG)

## Resumir

- De lo mejor que puede hacer. 
- Decir que te explique algo de manera sencilla.
- Si le seteamos el largo que queremos nos puede dar mejor respuesta.
- Hay que decirle en qué nos queremos enfocar con el resumen.
- Jamás enviar claves de seguridad por OpenAI.

## Inferir

- Le podés pedir el formato en el que querés que te convierta algo
	- formato esperado: ('CACHE o TX', "nombre del cluster')
- Podés decirle que extraiga un sentimiento de un texto.

## Expandir

- Le damos texto y luego le decimos que genere más texto alrededor
- Hay que setearle las expectativas de salida.

## Transformar

- Le pasamos algo y pedimos que nos lo transforme
- Le decimos el tipo actual y el del que queremos.
- Traducir de lenguajes.

# Prompting

- Debe ser claro y específico -> No confundir con texto corto
	- Usar delimitadores
		- Como los de markdown. Tres barritas de json a markdown. 
		- Traducime el siguiente texto:
		- Poner comillas
	- Pedir resultados estructurados.
		- La información mientras más estructurada está, mejor se transforma en datos.
	- Usar condiciones
		- Se puede usar el if, pero en lenguaje natural.
		- Podemos condicionar acciones por si algo ocurre o no.
		- Si .... hacé .....
	- "Few-Shot prompting"
		- Transformar el siguiente json en un insert de SQL.
		- Le escribís una línea de los datos de ejemplo
		- Hacés un insert
		- Dar ejemplos de lo que esperamos como respuesta.


- Le podés preguntar al chat qué opina de un prompt y pedirle que te mejore el prompt.

- Darle al modelo tiempo para pensar
	- Especificar los pasos para completar una tarea
	- Darle los pasos para corregir tareas.


# Copilot

- FOrma de pasar cosas al contexto.
	- Lo tenemos abierto
	- Usamos "reference file in chat" y se lo pasamos al contexto
- Si tenemos un proyecto nuevo y estamos aprendiendo
	- Primero queremos saber qué hace la app, luego qué hace cada package.
	- Con las herramientas que tenemos podemos hacer un proceso top down
	- Abrimos todas las carpetas, seleccionamos a la vez muchos archivos y ponemos referenciar en chat.
	- Le ponemos "EScribir un resumen de un párrafo donde se explique el objetivo principal del package cconnector.client cuyas clases están adjuntas a tu contexto"
	- Ahora hacer un resumen, orientado a una persona sin conocimientos informáticos y de largo máximo una línea de texto.
	- LOs archivos que están en tu context corresponed al package connetor, package que contiene al client que revisamos hace un rato. Te pido que hagas una tarea similar a lo hecho hace un rato.
	- SI le pedimos info de otro package entonces es mejor hacer un chat nuevo.
- Podemos crear chats nuevos y acceder a la historia de chat con copilot, para que nuestros chats sean específicos.
- Al hacer \/ podemos hacer prompts pre diseñados. 
	- Fix ve errores de compilación y los trata de arreglar
	- Explain te explica el código.