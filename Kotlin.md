- Lenguaje de programación estáticamente tipado. TIpado eteado en compilación no puede cambiar en runtime
- Tiene inferencia de tipos
- Corre en la JV,
- ES orientado a objetos con alguuunas cositas de funcional.
- Se popularizó con Androird, pero no es exclusivo.
- Código conciso y expresivo, compatible con Java
- Sintaxis más concisa que Java
- Muy simple de aprender
- Muy fácil agregar a proyecto existente


```Kotlin
package com.despegar.jav

fun main(args: Array<String>){
	println("Hello, World")
}
```

# Puntos a favor

## Modelado Java vs Kotlin

![[Pasted image 20241014093401.png]]


![[Pasted image 20241014093438.png]]

VAl es constante
![[Pasted image 20241014093946.png]]

Podés tener varias clases en un mismo archivo

- LAs data clases no son extensibles (no se puede heredar data class con data class)


- En kotlin **var** es algo mutable, **val** es algo inmutable.

![[Pasted image 20241014100109.png]]
- La diferencia entre var y val es que si ponés val, entonces decís que la referencia que ponés en el val no puede ser reasignada. Cambiarla no es modificar el contenido (cada objeto define como se cambia internamente), se refiere más a reasignación.


- Copy en dataclass 

![[Pasted image 20241014100904.png]]
- Copy no copia todos los objetos referenciados por lo que copias. Solo copia el objeto que copiás
- Hay que tener cuidado de que si copiamos algo que referencia un objeto mutable, y en la copia mutamos eso, va a impactar en la primera.

- Igualdad en dataclass

![[Pasted image 20241014101114.png]]

- 2 igual, igualmdad a nivel valor
- 3 igual, igualdad a nivel referencia.


# Null Safety

- EL signo de preguntas nos indica que podríamos llegar a recibir un null
- SI no declaramos el valor como nuleable entonces no lo podemos poner nul.

![[Pasted image 20241014102209.png]]

## Elvis Operator

![[Pasted image 20241014103136.png]]

# Objects

- SIngleton independiente

![[Pasted image 20241014105525.png]]

## Companion object

- SOn parecidos a los statis de java.

![[Pasted image 20241014105623.png]]


# Collections

![[Pasted image 20241014110301.png]]

![[Pasted image 20241014112126.png]]

Creamos una nueva lista si es que esta es inmutable
Podemos preferir una lista inmutable a una mutable porque así la podemos pasar a funciones y sabemos que n nos la van a modificar.
Dos cosas distintas la inmutabilidad de la lista con la inmutabilidad de la referencai de la lista.


# Mapas

![[Pasted image 20241014112221.png]]

Groupby te devuelve un map.

![[Pasted image 20241014112311.png]]

# Manejar errores

- Casi igual que Java, lanzo y manejo excepciones
- Diferencia: Solo tengo RuntimeException
- try y throw son expresiones
- DIferencia entre excepciones chequeadas vs no chequeadas:
	- Las chequeadas requieren que tu código diga que esa exception puede salir de tu función. TEnés que manejarlas o avisar que las propagas
	- LAs runtime tirás una excepción y si la agarran bien sino no.

![[Pasted image 20241014120324.png]]

- If es una expresión, por lo que no tenemos operador ternario

![[Pasted image 20241015091302.png]]


![[Pasted image 20241015091334.png]]

![[Pasted image 20241015091652.png]]

# Extension functions

- Es muy fácil agregar métodos a cualquier clase. incluso a aquellas que no son nuestras
- Las extensiones se pueden importar en todos los archivos
- Nos permiten acceder al objeto extendido como "this"

![[Pasted image 20241015091945.png]]

# Tipo función

![[Pasted image 20241015092845.png]]

- No existe el void porque tenemos unit. Si algo devuelve unit se supone que hubo un efecto secundario

- Declarar tipos de funciones
![[Pasted image 20241015094004.png]]

- Declarar tipo de extension function (Nos sirve para métodos también)

![[Pasted image 20241015094533.png]]

# Higher Order Functions

- Se dice que son de orden superior porque trabajan con funciones.
- Son funciones que toman otras funciones por parámetro

![[Pasted image 20241015095011.png]]

- Son funciones que pueden retornar otras funciones

![[Pasted image 20241015095114.png]]

- También podemos pasar extension functions

![[Pasted image 20241015095801.png]]


# Scope Functions

## Let

![[Pasted image 20241015102433.png]]

- Let it be

![[Pasted image 20241015102517.png]]

![[Pasted image 20241015102638.png]]

![[Pasted image 20241015102711.png]]

![[Pasted image 20241015102837.png]]

![[Pasted image 20241015102821.png]]

# Also

- PErmite ejecitar bloques de código

![[Pasted image 20241015103246.png]]

![[Pasted image 20241015103310.png]]
![[Pasted image 20241015103440.png]]

![[Pasted image 20241015103449.png]]

- Encadenar
![[Pasted image 20241015103548.png]]

## Apply

- Es como simplificar el patrón builder.

![[Pasted image 20241015103625.png]]

![[Pasted image 20241015103710.png]]

![[Pasted image 20241015103804.png]]

![[Pasted image 20241015103834.png]]

![[Pasted image 20241015104703.png]]

## Run

![[Pasted image 20241015105106.png]]

## With
- COn with tenemos un contexto temporal

![[Pasted image 20241015105721.png]]

- ? + Scope functions + Elvis = Menos código

![[Pasted image 20241015105925.png]]

# Parametros default

![[Pasted image 20241015110338.png]]


# When

- Super switch
- Es una expresión, podemos asignarlo.
- Puede tener o no parámetros.
![[Pasted image 20241015110958.png]]

![[Pasted image 20241015111437.png]]

- ANY EN KOTLIN ES COMO EL OBJECT EN JAVA

# Interoperabilidad con Java

![[Pasted image 20241015113206.png]]

- Declaramos data class y en java se le ponen automáticamente getters y setters.

![[Pasted image 20241015113412.png]]

![[Pasted image 20241015144152.png]]