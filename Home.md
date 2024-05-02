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

### Let

Variable local, que pertenece solo a una funcion o clase y se puede redefinir
Ejemplo:  

|Declaración|Redefinir|
|-----------|---------|
|let city = 'Cali';|city = 'Otra ciudad';|
|console.log(city);|console.log(city);|
|_**Resultado: "Cali"**_|_**Resultado: "Otra ciudad"**_|

### Var

Variable global se puede usar en cualquier parte del codigo y se puede redefinir
Ejemplo:

|Declaración|Redefinir|
|-----------|---------|
|var city = 'Scottsdale';| city = 'Buga';|
|console.log(city);|console.log(city);|
|_**Resultado: "Scottsdale"**_|_**Resultado: "Buga"**_|

### Const

Variable que mas se usa, porque no permite que se redefina la variable, y da un mensaje de error de que ya se encuentra asignada
Ejemplo:
|Declaración|Redefinir|
|-----------|---------|
|const city = 'Vitoria'|city = 'Vitoria 2'|
|console.log(city);|console.log(city);|
|_**Resultado: "Scottsdale"**_|_**Resultado:Uncaught TypeError: Assignment to constant variable.**_ |

## Qué es una función de flecha

Una función flecha tiene una sintaxis muy simple y concisa para crear funciones, y segun lo que se necesite puede ser mejor que las expresiones de funciones.
Son muy convenientes para acciones simples de una línea, aunque a veces necesitamos una función más compleja, con múltiples expresiones o sentencias. En ese caso debemos encerrarlos entre llaves. La diferencia principal es que las llaves necesitan usar un return para devolver un valor (tal como lo hacen las funciones comunes).
En las funciones flecha no se puede utilizar this lo cual es una limitación: las funciones flecha no pueden usarse como constructores y no se pueden llamar con new. Esto se debe a que están diseñadas para partes cortas de código que no tienen su propio “contexto”, sino que funcionan en el actual.

Se llama funciones flecha, porque su sintaxis y se ve así:

_nombreFuncion = () => {expresion} _

En lugar de usar la palabra funcion se usa =>, esto crea una función sin argumentos, luego evalúa la expresion del lado derecho y devuelve su resultado.

A continuacion se puede ver una imagen, donde se muestra la diferencia en la sintaxis de una funcion, expresion de funcion y funcion flecha las cuales son las tres formas de declarar funciones en JavaScript.

![image](https://github.com/blanichet01/Checkpoint-8/assets/151158422/6eaf204a-5b28-4888-9202-a580a1ba20ea)


* Ejemplo de función flecha sin argumento, donde helloWorld es el nombre de la función, cuando la función no tiene argumentos de pasa () vacio así:

`helloWorld = () => {console.log("Hi there");} `

`helloWorld();` **// Resultado "Hi there"**

* Ejemplo de función flecha con 1 argumento, donde firstName es el nombre de la función y fName es su unico argumento, cuando pasamos un solo argumento no es necesario poner parentesis() así:

`firstName = fName => { console.log(fName.toUpperCase());} `

`firstName('Aroa');`**// Resultado "AROA"**

* Ejemplo de función flecha con mas de 1 argumento, donde fullName es el nombre de la función y fName y lName los argumentos, cuando pasamos mas de un argumentos debe ir () y separados por como(,) así:

`fullName = (fName, lName) => { `

  `console.log(`${fName}  ${lName}`);`

`}`

`fullName('Saioa', 'Caicedo');` **// Resultado "Saioa Caicedo"**

## Qué es la deconstrucción de variables

![image](https://github.com/blanichet01/Checkpoint-8/assets/151158422/bb1eb5a8-7264-4722-8c70-44d340477fe1)

La desestructuración es una expresión de JavaScript que hace posible extraer valores de los arreglos, o propiedades de objetos, en otras variables. Es decir, podemos obtener datos de arreglos y objetos, y asignarlos a variables.

La asignación de desestructuración es una poderosa característica que vino con ES6 (ECMAScript6), antes de esto se debia hacer de la siguiente forma, como se puede ver se debia repetir el mismo proceso varias veces para lograr asignar cada valor del arreglo o objeto a una variable, y la asignación de desestructuración hace que esto sea más fácil.

### Desestructuración en arreglos

`const nombres = ['Aroa', 'Saioa', 'Cindy']`

`const nombre1 = nombres[0]; `

`const nombre2 = nombres[1]; `

`const nombre3 = nombres[3]; `

`console.log(nombre1);` **// Resultado "Aroa"**

`console.log(nombre2);` **// Resultado "Saioa"**

`console.log(nombre3);` **// Resultado "Cindy"**

Si queremos extraer datos de arreglos, es bastante simple usando la asignación de desestructuración, En el siguiente ejemplo se pone cada nombre de la lista en una variable respectivamente así:

`const nombres = ['Aroa', 'Saioa', 'Cindy']`

`const [nombre1, nombre2, nombre3] = nombres; `

`console.log(nombre1);` **// Resultado "Aroa"**

`console.log(nombre2);` **// Resultado "Saioa"**

`console.log(nombre3);` **// Resultado "Cindy"**

Si para el ejemplo anterior quisieramos omitir algun valor del arreglo que no necesitemos se podria hacer usando (,) de la siguiente forma:

`const nombres = ['Aroa', 'Saioa', 'Cindy']`

`const [nombre1, , nombre3] = nombres; `

`console.log(nombre1);` **// Resultado "Aroa"**

`console.log(nombre3);` **// Resultado "Cindy"**

Si queremos asignar algunos valores del arreglo a una variable y el resto a otra se puede hacer usando (...), de la siguiente forma:

`const nombres = ['Aroa', 'Saioa', 'Cindy']`

`const [nombre1, ...nombre2] = nombres; `

`console.log(nombre1);` **// Resultado "Aroa"**

`console.log(nombre2);` **// Resultado ["Saioa","Cindy"]**

Una cosa más que podemos hacer usando la asignación de desestructuración es intercambiar valores de las variables, de la siguiente forma:

`let aroa = 'Aroa'`

`let saioa = 'Saioa'`

`[aroa, saioa] = [saioa, aroa]; `

`console.log(aroa);` **// Resultado "Saioa"**

`console.log(saioa);` **// Resultado "Aroa"**

### Desestructuracion en objetos

Digamos que queremos extraer datos de un objeto, y asignarlos a nuevas variables. Antes de ES6, debia hacerse de la siguiente forma:

`let persona = {nombre: "Aroa", apellido: "Caicedo Parra", edad: 1};`

`let nombre = persona.nombre;`

`let apellido = persona.apellido;`

`let edad = persona.edad;`

`console.log(nombre);` **// Resultado "Aroa"**

`console.log(apellido);` **// Resultado "Caicedo Parra"**

`console.log(edad);`  **// Resultado 1**

Para el ejemplo anterior lo haremos con reestructuracion, en lugar de asignar los valores uno por uno podemos usar el objeto de la izquierda para extraer los datos, lo que en ejemplo anterior se hizo con tres lineas de codigo, en el siguiente se hará solo con una:

`let persona = {nombre: "Aroa", apellido: "Caicedo Parra", edad: 1};`

`let {nombre, apellido, edad} = persona;`

`console.log(nombre);` **// Resultado "Aroa"**

`console.log(apellido);` **// Resultado "Caicedo Parra"**

`console.log(edad);`  **// Resultado 1**

Si queremos asignar valores de un objeto a una nueva variable en lugar de usar el nombre de su propiedad, podemos hacer esto:

`let persona = {nombre: "Aroa", apellido: "Caicedo Parra", edad: 1};`

`let {nombre, apellido: apellidos, edad} = persona;`

`console.log(nombre);` **// Resultado "Aroa"**

`console.log(apellidos);` **// Resultado "Caicedo Parra"**

`console.log(edad);`  **// Resultado 1**

Entonces los valores extraídos son pasados a la nueva variable en este caso _apellidos_.

## Qué hace el operador de extensión en JS

![image](https://github.com/blanichet01/Checkpoint-8/assets/151158422/cdd08bc0-8ab1-4b81-828a-b4157744528b)


El operador de extensión (spread) en JavaScript es una poderosa caracteristica que se incorporo en ECMAScript 6 (ES6) y permite propagar los elementos iterables como arrays, cadenas u objetos, en otro elemento iterable o llamada a función.

Se expresa con tres puntos (...) seguidos  de una expresión. El operador de extensión es una potente herramienta que proporciona una forma concisa y flexible de trabajar con datos en JavaScript, simplifica las operaciones complejas y permite un código más expresivo y eficiente.

Puede ser usado para concatenar arrays, crear copias de arrays, convertir cadenas en arrays de caracteres, unir o clonar objetos y pasar dinámicamente valores a funciones o constructores, entre otros casos de uso.

Ejemplos:

* Para concatenar arrays: para distribuir los elementos de un array en otro array, es útil para concatenar arrays o crear una copia superficial de una array.

`const array1 = [1,2,3,4];`

`const array2 = [5,6,7,8];`

`const concatenaArr = [...array1, ...array2];`

`console.log(concatenaArr);` **// Resultado [1, 2, 3, 4, 5, 6]**

* Extender cadenas de texto: para desglosar los caracteres de una cadena en un array, es útil para convertir una cadena en un array de caracteres, que puede manipularse o combinarse con otros arrays utilizando métodos de array.

`const txt = "Hola";`

`const texto = [...txt];`

`console.log(texto); `**// Resultado ['H', 'o', 'l', 'a']**

* Fusionar y clonar objetos: para propagar las propiedades de un objeto en otro objeto. Esto es útil para fusionar o clonar objetos, crear un nuevo objeto con algunas propiedades anuladas o extraer propiedades específicas de un objeto.

`const obj1 = { a: 1, b: 2 };`

`const obj2 = { b: 3, c: 4 };`

`const fusionarObj = { ...obj1, ...obj2 };`

`console.log(fusionarObj);` **// Resultado: { a: 1, b: 3, c: 4 } Fusionar**

`const clonarObj = { ...obj1 };`

`console.log(clonarObj);` **// Resultado: { a: 1, b: 2 } clonar**

Al clonar o crear una copia con spread, los cambios que se efectuen en la copia afectaran al original, esto se debe a que el operador spread no crea copias completamente nuevas de los elementos o propiedades, sino que comparte referencias a los elementos o propiedades originales. Esto puede tener implicaciones de rendimiento cuando se trabaja con arrays u objetos grandes.

* Extender argumentos de una función: para pasar valores de manera dinámica a una función o constructor.

`const numeros = [2, 2, 4];`

`const suma = (x, y, z) => x + y + z;`

`console.log(suma(...numeros));` **// Resultado 8**

* Combinacion de spread con desestructuración: para habilitar potentes técnicas de programación funcional. Te permite extraer y manipular elementos de arrays o propiedades de objetos con una sintaxis concisa y expresiva.

`const numeros = [1, 2, 3, 4, 5];`

`const [numero1, numero2, ...restante] = numbers;`

`console.log(numero1);` **// Resultado 1**

`console.log(numero2);` **// Resultado 2**

`console.log(restante);` **// Resultado [3, 4, 5]**

## Qué es la programación orientada a objetos











