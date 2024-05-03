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

OOP (Programación orientada a objetos) es un paradigma de programación en el que los datos son encapsulados en objetos, es decir que los programas se pueden organizar como una colección de objetos conectados entre si, cada uno con su propio conjunto de datos y funcionalidades.

La OOP ha ganada gran popularidad en el mundo de la programación ya que aporta grandes ventajas para construir aplicaciones sólidas y flexibles, dado que permite estructurar un programa de software en piezas simples y reutilizables de planos de código (clases) para crear instancias individuales de objetos,
esto nos ayuda muchísimo en sistemas grandes, ya que en vez de pensar en funciones, pensamos en las relaciones o interacciones de los diferentes componentes del sistema. Un software se realiza organizando piezas de información y comportamientos relacionados en una plantilla llamada clase. Luego, se crean objetos individuales a partir de la clase y todo el software se ejecuta haciendo que varios objetos interactúen entre sí para crear un programa más grande.

La Programación Orientada a objetos permite que el código sea reutilizable, organizado y fácil de mantener. Sigue el principio de desarrollo de software utilizado por muchos programadores DRY (Don’t Repeat Yourself), para evitar duplicar el código y crear de esta manera programas mucho mas eficientes.
La clave de la POO radica en la interacción entre estos objetos, los cuales pueden comunicarse entre sí enviándose mensajes y colaborando para lograr un objetivo común.

### Clases, objetos e instancias

Resumiendo los programas orientados a objetos, consistiría en hacer clases y crear objetos a partir de estas clases. Las clases forman el modelo a partir del que se estructuran los datos y los comportamientos.

Una clase es una plantilla. Define de manera genérica cómo van a ser los objetos de un determinado tipo. Por ejemplo, una clase para representar a animales puede llamarse ‘animal’ y tener una serie de atributos, como ‘nombre’ o ‘edad’ (que normalmente son propiedades), y una serie con los comportamientos que estos pueden tener, como saltar o correr, y que a su vez se implementan como métodos de la clase (funciones).

Un ejemplo sencillo de un objeto, podría ser un animal. Un animal tiene una edad, por lo que creamos un nuevo atributo de ‘edad’ y, además, puede envejecer, por lo que definimos un nuevo método. Datos y lógica. Esto es lo que se define en muchos programas como la definición de una clase, que es la definición global y genérica de muchos objetos.

Con la clase se pueden crear instancias de un objeto, cada uno de ellos con sus atributos definidos de forma independiente, como en la siguiente imagen donde perro y gato son instancias u objetos de la clase animal y cada uno de ellos tiene atributos, los dos comparten la lógica de la clase animal, pero cada uno tiene su estado de forma independiente.

![image](https://github.com/blanichet01/Checkpoint-8/assets/151158422/4d0ec1bd-d02a-4657-aa4c-ecbe14b0b690)

Implementar la Programación Orientada a Objetos (POO) en diferentes lenguajes de programación implica utilizar las características y sintaxis específicas de cada uno.

Ejemplo de tecnicas de programacion orientada a objetos en JavaScript:

`class Instructor { ` **// clase**

  `constructor({ name, role = 'assistant' }) {`

    `this.name = name; `

    `this.role = role; }`**//funcion constructor**
  
  `renderDetails(){   `**//metodo dentro de la clase instructor**

    `console.log(`${this.name}: ${this.role}`)}}`

`const jon = new Instructor({ name: 'Jon Snow'}); `**//instancia de la clase instructor**

`const aroa = new Instructor({ name: 'Aroa Caicedo Parra', role: 'teacher'}); `**//instancia de la clase instructor**

`jon.renderDetails();`

`aroa.renderDetails();`

### Principios de la Programación Orientada a Objetos 

|Principio|Definición|
|---------|----------|
|Encapsulamiento|Contiene toda la información importante de un objeto dentro del mismo y solo expone la información seleccionada al mundo exterior. Por lo tanto, los atributos internos de un objeto deberían ser inaccesibles desde fuera, pudiéndose modificar sólo llamando a las funciones correspondientes. Con esto conseguimos mantener el estado a salvo de usos indebidos o que puedan resultar inesperados.| 
|Abstracción|Es cuando el usuario interactúa solo con los atributos y métodos seleccionados de un objeto, utilizando herramientas simplificadas de alto nivel para acceder a un objeto complejo.El concepto de abstracción facilita el mantenimiento de un código de gran tamaño, donde a lo largo del tiempo pueden surgir diferentes cambios. Así, la abstracción se basa en usar cosas simples para representar la complejidad. Los objetos y las clases representan código subyacente, ocultando los detalles complejos al usuario.|
|Herencia|Define relaciones jerárquicas entre clases, de forma que atributos y métodos comunes puedan ser reutilizados. Las clases principales extienden atributos y comportamientos a las clases secundarias. A través de la definición en una clase de los atributos y comportamientos básicos, se pueden crear clases secundarias, ampliando así la funcionalidad de la clase principal y agregando atributos y comportamientos adicionales.|
|Polimorfismo|Consiste en diseñar objetos para compartir comportamientos, lo que nos permite procesar objetos de diferentes maneras. Es la capacidad de presentar la misma interfaz para diferentes formas subyacentes o tipos de datos. Al utilizar la herencia, los objetos pueden anular los comportamientos principales compartidos, con comportamientos secundarios específicos. El polimorfismo permite que el mismo método ejecute diferentes comportamientos de dos formas: anulación de método y sobrecarga de método.|

### Beneficios de Programación Orientada a Objetos

* Reutilización del código.
* Convierte cosas complejas en estructuras simples reproducibles.
* Evita la duplicación de código.
* Permite trabajar en equipo gracias al encapsulamiento ya que minimiza la posibilidad de duplicar funciones cuando varias personas trabajan sobre un mismo objeto al mismo tiempo.
* Al estar la clase bien estructurada permite la corrección de errores en varios lugares del código.
* Protege la información a través de la encapsulación, ya que solo se puede acceder a los datos del objeto a través de propiedades y métodos privados.
* La abstracción nos permite construir sistemas más complejos y de una forma más sencilla y organizada.

## Qué es una promesa en JS

Una promesa es un objeto que representa un valor que puede estar disponible ahora, en el futuro o nunca. Esta representación encapsula el resultado (éxito o error) de una operación asíncrona. Las promesas en JavaScript son una característica de manejo asíncrono que se introdujo para facilitar la gestión de operaciones asíncronas en el lenguaje.

Las promesas en JavaScript sirven para manejar operaciones asíncronas de manera más estructurada y legible. Cuando realizas tareas que no se completan de inmediato, como llamadas a API, lecturas de archivos o consultas a bases de datos, JavaScript necesita una forma de gestionar estas operaciones sin bloquear la ejecución del código.

![image](https://github.com/blanichet01/Checkpoint-8/assets/151158422/850fe975-773b-45d6-aad2-b6ebec893020)


Las promesas nos ayudan a cumplir varias funciones:

**1. Manejo del flujo asíncrono óptimo**

Te permiten escribir un código más limpio y comprensible al evitar el anidamiento excesivo de callbacks. En lugar de anidar múltiples callbacks, puedes encadenar métodos .then() de manera más legible.

**2. Gestión de errores**

Brindan un mecanismo más efectivo para manejar errores en operaciones asíncronas. Puedes usar el método .catch() para capturar errores que ocurren en cualquier parte de la cadena de promesas.

**3. Encadenamiento de operaciones**

Permiten encadenar múltiples operaciones asíncronas de una manera más intuitiva. El resultado de una promesa puede ser pasado como entrada a la siguiente promesa en la cadena utilizando el método .then().

**4. Manejo de varias promesas**

Puedes utilizar constructores como Promise.all() y Promise.race() para manejar múltiples promesas al mismo tiempo. El primero espera a que todas las promesas se cumplan antes de continuar, mientras que el segundo se resuelve tan pronto como una de las promesas se cumple.

**5. Legible y mantenible**

Las promesas hacen que el código asíncrono sea más fácil de leer y mantener, ya que proporcionan una estructura clara para manejar resultados exitosos y errores.

**6. Compatibilidad con async/await**

Asimismo, forman la base de las funciones async y await, una característica introducida en versiones más recientes de JavaScript. async/await simplifica aún más el manejo de código asíncrono al hacer que parezca código síncrono, mejorando la legibilidad.

Ejemplo de promesa:

`let sleepyGreeting = new Promise((resolve, reject) => {`**//Aquí se realiza la operación asíncrona, si la operación es exitosa, se llama a resolve(valor), si ocurre un error, se llama a reject(error)**

  `setTimeout(() => {`

   ` resolve('Hello....')`   **//Manejar el resultado si la promesa se cumple**

  `}, 2000);` 

 ` setTimeout(() => {`

    `reject(Error('Too sleepy...'))`  **//Manejar el error si la promesa no se cumple**

 ` }, 2000);});`

`sleepyGreeting`

  `.then(data => {`

    `console.log(data);`})`

  `.catch(err => {`

    `console.error(err);});`

## Qué hacen async y await por nosotros

Async y await en JavaScript son dos palabras clave que nos permiten transformar un código asíncrono para que parezca ser síncrono. Estas palabras clave son muy utilizadas en el contexto de código realizado con promesas(vistas anteriormente).

La declaración de función async define una función asíncrona, la cual devuelve un objeto, Cuando se llama a una función async, esta devuelve un elemento Promise. Cuando la función async devuelve un valor, Promise se resolverá con el valor devuelto. Si la función async genera una excepción o algún valor, Promise se rechazará con el valor generado.

Una función async puede contener una expresión await, la cual pausa la ejecución de la función asíncrona y espera la resolución de la Promise pasada y, a continuación, reanuda la ejecución de la función async y devuelve el valor resuelto.

Su sintaxis es la siguiente:

_async function name([param[, param[, ... param]]]) {_
   _statements_
_}_

Donde name es el nombre de la función, param el nombre de un argumento que se debe pasar a la función y statements las declaraciones que conforman el cuerpo de la función.

Ejemplo:

`const login = () => {`

  `return new Promise((resolve, reject) => {` **//Promesa**

    `setTimeout(() => {`

      `resolve('User logged in...');`

    `}, 2000);  });}`

`const updateAccount = () => {`

  `return new Promise((resolve, reject) => {`

    `setTimeout(() => {`

      `resolve('Updating last login...');`

    `}, 2000);  });}`

`async function loginActivities() {` **//funcion async**

  `const returnedLogin = await login();`

  `console.log(returnedLogin);`

  `const returnedUpdateAccount = await updateAccount();`  **//instruccion await**

  `console.log(returnedUpdateAccount);}`

`loginActivities();`










