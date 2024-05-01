# Documentación

## Qué tipo de bucles hay en JS

Los bucles ofrecen una forma rápida y sencilla de realizar repeticiones.Existen diferentes declaraciones de iteración disponibles para JavaScript, todos los diferentes tipos de bucles hacen lo mismo que es repetir algo determinado numero de veces, la diferencia esta en como son declarados y el tipo de blucle que cumpla mejor la iteracion que necesitas según el mecanismo que este emplee. 

![image](https://github.com/blanichet01/Checkpoint-8/assets/151158422/21e19707-0c15-48d8-86f9-010772a0b9a0)

los diferentes tipos de bucles en JS son:
### Declaración for

Una declaracion for(para) se repite hasta que la condicion dada se evalúe como false. El bucle for de JavaScript es similar al bucle for de Java y C.

Una declaración for tiene la siguiente sintaxis:

_for ([expresiónInicial]; [expresiónCondicional]; [expresiónDeActualización])_ { 

  _instrucción_  
}

Cuando se ejecuta un bucle for, ocurre lo siguiente:

1. Se ejecuta la expresión de iniciación, que normalmente inicia con uno o más contadores,aqui también puede declarar variables.
2. Se evalúa la expresión expresiónCondicional. Si el valor de expresiónCondicional es verdadero, se ejecutan las instrucciones del bucle. Si el valor de condición es falso, el bucle for termina. (Si la expresión condición se omite por completo, se supone que la condición es verdadera).
3. Se ejecuta la instrucción. Para ejecutar varias instrucciones, usa una declaración de bloque ({ ... }) para agrupar esas declaraciones.
4. Si está presente, se ejecuta la expresión de actualización expresiónDeActualización, regresa al paso 2 y se repite el proceso hasta que la condicion sea falsa.

Ejemplo declaración for, imprimir los numeros del 1 al 5:

`for (i=1; i < 6; i++){`

  `console.log(i);`

`}` **//Resultado: 1 2 3 4 5**

### Declaracion do...while

La instrucción se repite hasta que la condición dada se evalúe como falsa. El bucle do...while de JavaScript es similar al bucle for de Java y C.

Una declaración do(hacer)...while(mientras) tiene la siguiente sintaxis:

_do{_

  _expresión_

_}while (condición);_

La expresion se ejecuta una vez antes de que se verifique la condición. Para ejecutar varias instrucciones, usa una declaración de bloque ({ ... }) para agrupar esas declaraciones. Si la condición es verdadera, se ejecuta de nuevo el bucle. se comprueba la condicion al final de cada ejecucion y cuando la condición es falso se detiene.

Ejemplo, imprimir los numeros del 1 al 5:

`let i = 0; `

`do{  `

   `i++;   `

  `console.log(i);   `

`}`
`while(i < 5);` **//Resultado: 1 2 3 4 5**

### Declaración while

Una declaración while(mientras) ejecuta sus instrucciones siempre que una condición dada se evalúe como verdadera. El bucle while de JavaScript es similar al bucle for de Java y C.

Una declaración while tiene la siguiente sintaxis:

_while (condición){_

  _expresión}_

Si la condición es falso, la expresion dentro del bucle se deja de ejecutar. En el bucle while primero se prueba la condicion y despues se ejecuta la expresion, este proceso se repite hasta que la condicion sea falsa.

Ejemplo, imprimir los numeros del 1 al 5:

`let i = 1; `

`while(i < 6){`

  `console.log(i);`

  `i++;`

`}` **//Resultado: 1 2 3 4 5**

### Declaración for...in

La declaración for...in te permite recorrer todas las propiedades de un objeto, por ejemplo una lista. Es parecido a lo que en otros lenguajes tenemos en el bucle foreach (Javascript también tiene el forEach pero es solo para arrays y no es un bucle sino un método de arrays, que sirve para iterar, pero no es una estructura de control como tal). 

Una declaración for...in tiene la siguiente sintaxis:

_for (variable in objeto){_

  _instrucción}_

El código que se incluye dentro del for se ejecutará una vez por cada una de las propiedades del objeto, de esta manera puedes acceder a los nombres de las propiedades del objeto.

Ejemplo,tendremos un objeto de nombres de personas como propiedad y su edad como el valor, para acceder a cada una de sus propiedades lo podemos hacer con for...in y si necesitamos el valor lo podemos hacer tratandolo como un arreglo, cuyo indice será la propiedad ya que el lenguaje JavaScript lo permite, de la siguiente forma:

`var person = {Saioa: 7, Aroa: 1, Cindy: 35};`

`for (var edad in person) {`

  `console.log(edad);` **//Resultado "Saioa" "Aroa" "Cindy"**

   `console.log(person[edad]);  ` **//Resultado: 7 1 35**

`}`

 `console.log(person["Saioa"]); ` **//Resultado 7**

En el ejemplo la tercera impresión la puse por fuera del for, ya que si la pongo dentro imprimiria 3 veces el mismo resultado ya que itera 3 veces, que es el numero de propiedades que tiene el objeto, y solo queria mostrar la forma de acceder al valor de la propiedad Saioa del objeto.

### Declaración for... of

La declaración for...of crea un bucle que se repite sobre objetos iterables incluidos Array, Maps, Set, y otros mas, invocando un bucle de iteración personalizado con declaraciones que se ejecutarán para el valor de cada distinta propiedad.

Una declaración for...of tiene la siguiente sintaxis:

_for (variable of objeto){_

  _expresión}_

Mientras que for...in itera sobre los nombres de propiedad, for...of itera sobre los valores de propiedad, la iteracion se realiza hasta que recorre todos los valores del objeto.
Ejemplo, tendremos un array de nombres de personas, para acceder a cada uno de sus valores lo podemos hacer con for...of, de la siguiente forma:

`var person = ["Saioa", "Aroa", "Cindy"];`

`for (var nombre of person) {`

  `console.log(nombre); ` **//Resultado "Saioa" "Aroa" "Cindy"**

`}`

Si para este ejemplo usaramos for...in en lugar de for...of el resultado que tendriamos sería el siguiente:

`var person = ["Saioa", "Aroa", "Cindy"];`

`for (var nombre in person) {`

  `console.log(nombre);` **//Resultado "0" "1" "2" imprime los indice del array**

`}`

## Cuáles son las diferencias entre const, let y var

En la siguiente imagen se muestra el ciclo de vida de una variable, independientemente del leguaje de programación que se este utilizando.

![image](https://github.com/blanichet01/Checkpoint-8/assets/151158422/1ab951c6-f4cd-4849-ae1d-bd1fff8733dd)

Las variables son espacios en memoria en los que podemos almacenar uno o varios valores durante el ciclo de vida de nuestro código, para declarar una variable en Javascript simplemente tendremos que poner su nombre, precedido del operador de declaración de variables var, let o const. Hay que tener en cuenta que JavaScript es sensible a mayúsculas por lo que serán diferentes variables mivariable, MiVariable o miVariable.

En el caso de que no asignemos un valor a la variable, esta contendrá el valor undefined(indefinido), un comportamiento de las variables en Javascript  es que puedes utilizarlas en el código aunque no las hayamos declarado todavía.

Es decir, el siguiente código funcionaría:

`console.log(variable);` **// Resultado: undefined**

`var variable = 'Hola Mundo';`

Esto es debido a que Javascript funciona con un modelo de “Hoisting de Variables”, las variables, independientemente de dónde estén definidas son llevadas a la cabecera del bloque que las contiene, esto solo es aplicable para variables definidas mediante var y que no aplica a las variables definidas con let.

En JavaScript existen tres tipos de varibles let, var y const,.

### let

Variable local, que pertenece solo a una funcion o clase y se puede redefinir
Ejemplo:  

|Declaración|Redefinir|
|-----------|---------|
|let city = 'Cali';|city = 'Otra ciudad';|
|console.log(city);|console.log(city);|
|_**Resultado: "Cali"**_|_**Resultado: "Otra ciudad"**_|

### var

Variable global se puede usar en cualquier parte del codigo y se puede redefinir
Ejemplo:

|Declaración|Redefinir|
|-----------|---------|
|var city = 'Scottsdale';| city = 'Buga';|
|console.log(city);|console.log(city);|
|_**Resultado: "Scottsdale"**_|_**Resultado: "Buga"**_|

### const

Variable que mas se usa, porque no permite que se redefina la variable, y da un mensaje de error de que ya se encuentra asignada
Ejemplo:
|Declaración|Redefinir|
|-----------|---------|
|const city = 'Vitoria'|city = 'Vitoria 2'|
|console.log(city);|console.log(city);|
|_**Resultado: "Scottsdale"**_|_**Resultado:Uncaught TypeError: Assignment to constant variable.**_ |

## Qué es una función de flecha






