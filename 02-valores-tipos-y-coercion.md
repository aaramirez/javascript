---
titulo: "Valores, tipos y coerción"
curso: "JavaScript"
posicion: "Capítulo 02 de 10"
url: https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Valores, tipos y coerción

*Un pedido de Tienda Amparo llega con números, textos y objetos, y JavaScript los mezcla sin quejarse: suma un texto con un número, dice que dos cosas distintas son iguales y suma mal 0.1 más 0.2. Este capítulo explica los tipos del lenguaje, la diferencia entre copiar un valor y copiar una referencia, las conversiones que hace por su cuenta y por qué casi todas esas rarezas tienen una razón.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html.

Los pedidos a domicilio de Tienda Amparo llegan como datos: un `id` que es un número, una `hora` que es un texto, unas `lineas` que son una lista de objetos. Antes de sumarlos hay que saber qué es cada cosa y qué hace JavaScript cuando le pides algo que no tiene sentido, como sumar `"2"` con `1.75`. En este capítulo aprendes las piezas con las que se construye todo lo demás, y por qué las «rarezas» famosas del lenguaje no son azar: tienen explicación. Si vienes de Python, notarás que muchas cosas que allí dan un error aquí siguen adelante con un resultado.

## Los tipos primitivos: `number`, `string`, `boolean`, `null`, `undefined`, `bigint` y `symbol`

Todo valor de JavaScript es de uno de dos grupos: un **primitivo** (*primitive*) o un **objeto** (*object*). Los primitivos son siete, y de ellos usarás cinco casi todo el tiempo:

- **`number`**, para todos los números, enteros o con decimales. A diferencia de Python, que tiene `int` y `float`, JavaScript tiene un solo tipo de número: el café de la tienda cuesta `3.8` y el pedido tiene `id` `103`, y los dos son `number`.
- **`string`**, un texto entre comillas simples, dobles o invertidas: `"Pan"`, `'Leche'`, `` `Pedido ${103}` ``.
- **`boolean`**, `true` o `false`.
- **`undefined`**, «todavía no hay valor».
- **`null`**, «no hay nada, a propósito». La sección 5 los separa.
- **`bigint`**, enteros tan grandes como se quiera, que se escriben con una `n` al final: `10n`. Llegó en ES2020 (la edición de 2020 del estándar).
- **`symbol`**, un valor único e irrepetible, que se usa como identificador. Llegó en ES2015 (la edición de 2015 del estándar, que el [capítulo 1](https://aaramirez.github.io/javascript/01-historia.html) cuenta) y no lo necesitarás en este curso.

> **Imagínalo así.** Los primitivos son como monedas y billetes sueltos: valen lo que dicen, no tienen partes internas y, si le das uno a alguien, ya no es «el mismo» que tienes tú: es uno igual. Un billete de 5 no se puede «modificar»; si quieres cambiarlo, lo reemplazas por otro. Los objetos, en cambio, son como un cuaderno: tienen páginas, se les puede escribir encima y, si se lo prestas a alguien, escribe en el mismo cuaderno que tienes tú.

Los primitivos son **inmutables** (*immutable*): no se pueden cambiar por dentro. Las operaciones sobre ellos devuelven un valor nuevo: `"Pan".toUpperCase()` da `"PAN"` y deja `"Pan"` como estaba; un intento de cambiar una letra (`s[0] = "X"`) falla, con un error en modo estricto y sin avisar fuera de él. Esto parece un detalle, pero es la mitad de la diferencia que verás en la sección siguiente.

*Diagrama: **Los valores de JavaScript en dos grupos.** A la izquierda, los siete primitivos con un ejemplo de cada uno: `number` (`12.54`), `string` (`"Pan"`), `boolean` (`true`), `bigint` (`10n`), `symbol`, `undefined` y `null`. A la derecha, los objetos: un pedido, un arreglo, una función, un `Map`, un `Set` o un `Date`, y un `Error`. Los primitivos se copian por valor y no se cambian; los objetos se manejan por referencia y se pueden cambiar por dentro.* ([ver el diagrama](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html#02-diagrama-1))

## Objetos y la diferencia entre valor y referencia

Todo lo que no es primitivo es un objeto: un pedido como `{ id: 101, estado: "entregado" }`, un arreglo de productos, una función (en JavaScript las funciones son objetos y por eso se pueden guardar en variables), una fecha. Un objeto es una colección de propiedades que se puede cambiar.

La diferencia práctica entre los dos grupos está en lo que pasa al copiar. Una variable que guarda un primitivo guarda el valor mismo. Una variable que guarda un objeto guarda una **referencia** (*reference*), algo así como la dirección de la casa donde está el objeto, no la casa. Copiar la variable copia la dirección, y las dos variables apuntan a la misma casa.

> **Imagínalo así.** Si le das a un vecino la dirección de tu casa, y él pinta la fachada de azul, tu casa está azul. Nadie hizo una copia de la casa: copiaron la dirección. Para tener dos casas hay que construir una segunda (una copia de verdad), y entonces pintar una no pinta la otra.

En la tienda, existencias y pedidos muestran las dos conductas. El número se copia por valor:

```
let existencias = 30;      // la leche
let copia = existencias;
copia = copia - 1;
console.log(existencias, copia); // 30 29
```

El objeto no:

```
const a = { id: 104, estado: "cancelado" };
const b = a;               // no copia nada: un segundo nombre para el mismo pedido
b.estado = "pendiente";
console.log(a.estado);     // "pendiente"
console.log(a === b);      // true
```

Las comparaciones siguen la misma regla. Dos números iguales son iguales; dos objetos son iguales **solo si son el mismo objeto**, aunque tengan el mismo contenido: `{} === {}` es `false` porque son dos casas distintas con la misma pinta. Si necesitas una copia de verdad hay dos niveles. La **copia superficial** (*shallow copy*) copia las propiedades del primer nivel, y se escribe con la propagación (*spread*) `{ ...a }` (la ves otra vez en el [capítulo 4](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html)). Si una de esas propiedades es otro objeto, como las `lineas` del pedido, la copia superficial copia solo su dirección: el pedido nuevo y el original **comparten las líneas**. La **copia profunda** (*deep copy*) copia todos los niveles y se hace con `structuredClone(a)`.

*Diagrama: **Valor frente a referencia en memoria.** Arriba, dos números: `existencias` y `copia` guardan cada uno su 30. Abajo a la izquierda, `b = a`: las variables `a` y `b` apuntan a un solo pedido 104 con sus líneas; cambiar `b.estado` cambia lo que ve `a`. Abajo a la derecha, `b = structuredClone(a)`: dos pedidos, cada uno con sus líneas; cambiar la copia no toca el original.* ([ver el diagrama](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html#02-diagrama-2))

> **Laboratorio interactivo: Valor frente a referencia: copia un número y un objeto y cambia la copia**
>
> Elige qué copias (el número de existencias de la leche o el pedido 104), cómo lo copias (`b = a`, `b = { ...a }` o `b = structuredClone(a)`) y qué cambias en la copia (un campo del primer nivel o la cantidad de la primera línea). El código se ejecuta de verdad y el dibujo se arma mirando los objetos reales: dos nombres para un mismo objeto se dibujan con una sola caja. Prueba `b = { ...a }` cambiando `b.estado` y después `b.lineas[0].cantidad`: la primera no llega al original; la segunda sí.
>
> Se usa en la página: https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html#02-lab-2

### Práctica (en el navegador): Copia un pedido de tres maneras y mira quién cambia

Vas a repetir en la consola del navegador la diferencia entre alias, copia superficial y copia profunda. Abre una pestaña cualquiera, abre la consola de las herramientas de desarrollo (F12 o Ctrl+Mayús+J en Chrome y Edge; Cmd+Opción+J en macOS; Ctrl+Mayús+K en Firefox) y pega:

```
const pedido = { id: 104, estado: "cancelado", lineas: [{ codigo: "P02", cantidad: 3 }] };
const alias = pedido;
const superficial = { ...pedido };
const profunda = structuredClone(pedido);
alias.estado = "pendiente";
superficial.lineas[0].cantidad = 99;
console.log(pedido.estado, pedido.lineas[0].cantidad);
console.log(profunda.estado, profunda.lineas[0].cantidad);
console.log(pedido === alias, pedido === superficial, pedido.lineas === superficial.lineas, pedido.lineas === profunda.lineas);
```

1. Mira la primera línea impresa: el estado y la cantidad del pedido **original**.
2. Mira la segunda: los de la copia profunda.
3. Mira la tercera: cuatro comparaciones. Cada una es verdadera o falsa por una razón de esta sección.
4. Si pegas el código dos veces en la misma pestaña, la consola protesta porque `pedido` ya existe (`const` no se declara dos veces); recarga la pestaña antes de repetir.

**Qué observar:** la primera línea dice `pendiente 99`: el original cambió dos veces, una por el alias (`alias.estado`) y otra por la copia superficial (`superficial.lineas[0]` es la misma línea que `pedido.lineas[0]`). La segunda dice `cancelado 3`: la copia profunda, hecha antes de los cambios, no se enteró de nada. La tercera dice `true false true false`: `pedido` y `alias` son el mismo objeto, `pedido` y `superficial` no (se copiaron las propiedades a un objeto nuevo), pero comparten las `lineas`, y `profunda` no comparte nada.

## `let`, `const` y el viejo `var`

Una **variable** es un nombre que guarda un valor. JavaScript tiene tres maneras de declararla, y las tres están en el código que encontrarás por ahí:

- **`const`** (por defecto): el nombre no se puede volver a asignar. Intentarlo da `TypeError: Assignment to constant variable`.
- **`let`**: se puede volver a asignar. Se usa cuando el valor realmente va a cambiar (un contador, un acumulador).
- **`var`**: la forma de antes de 2015. Hoy no se usa en código nuevo, pero está en millones de archivos viejos.

Una trampa frecuente: **`const` protege el nombre, no el contenido**. `const pedido = { estado: "pendiente" }` impide `pedido = otroPedido`, pero no impide `pedido.estado = "entregado"`, porque eso no reasigna la variable, cambia el objeto por dentro. Por eso el [capítulo 5](https://aaramirez.github.io/javascript/05-javascript-funcional.html) explica cómo hacer inmutable un objeto de verdad.

Las diferencias más importantes entre `var` y `let`/`const` son el **alcance** (*scope*, la región del programa donde un nombre existe) y qué pasa si usas el nombre antes de declararlo. `var` vive en toda la función que lo contiene, ignorando las llaves de los bloques; `let` y `const` viven solo dentro del bloque `{ ... }` en el que se declaran:

```
for (var i = 0; i < 3; i++) {}
console.log(i);         // 3: la i sigue viva después del for

for (let j = 0; j < 3; j++) {}
console.log(typeof j);  // "undefined": la j murió con el for
```

Usar un nombre antes de su línea de declaración también se comporta distinto: con `var` el nombre ya existe y vale `undefined`; con `let` y `const` da un `ReferenceError`, porque el nombre está en una **zona muerta temporal** (*temporal dead zone*) hasta que el programa llega a su declaración. Este fenómeno se llama **elevación** (*hoisting*) y lo explica el [capítulo 3](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html), junto con los alcances de las funciones. La [teoría general de ligaduras y alcance](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html) está en Lenguajes de programación.

*Diagrama: **`var`, `let` y `const` lado a lado.** Una tabla con cinco filas: el alcance (la función o el bloque), si se puede reasignar, qué pasa al declarar el mismo nombre de nuevo (`SyntaxError` para `let` y `const`), qué pasa al usarlo antes de declararlo (`undefined` con `var`, `ReferenceError` con las otras) y cuándo usar cada una. La regla práctica: `const` por defecto, `let` si el valor cambia, `var` casi nunca.* ([ver el diagrama](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html#02-diagrama-3))

## `typeof` y sus sorpresas (`typeof null`)

El operador **`typeof`** devuelve un texto con el tipo de un valor. Para casi todo hace lo que esperas:

```
typeof 12.54       // "number"
typeof "Pan"       // "string"
typeof true        // "boolean"
typeof undefined   // "undefined"
typeof 10n         // "bigint"
typeof (() => 1)   // "function"
```

Tiene tres sorpresas. La primera, la más famosa: **`typeof null` da `"object"`**. Es un error de la primera implementación del lenguaje, en 1995: los valores se guardaban con una etiqueta de tipo y `null`, representado como un puntero nulo (una dirección vacía, que significa «no apunta a nada»), quedó con la misma etiqueta que los objetos. Se propuso corregirlo, pero se rechazó, porque habría roto código que ya dependía de ello. Nadie lo va a arreglar: hay que conocerlo. La segunda, `typeof [1, 2]` da `"object"` porque un arreglo es un objeto: para distinguirlos se usa `Array.isArray(valor)`. La tercera, `typeof NaN` da `"number"`: «no es un número» es, curiosamente, un valor de tipo número (la sección 8 lo retoma).

Para esas dos preguntas hay respuestas precisas. ¿Es nulo? `valor === null`. ¿Es un arreglo? `Array.isArray(valor)`. Una virtud de `typeof` es que no falla con un nombre que no existe: `typeof algoQueNoExiste` da `"undefined"` sin lanzar error, mientras que leer `algoQueNoExiste` da `ReferenceError`.

*Diagrama: **Lo que devuelve `typeof` para cada valor.** Once valores con el texto que da `typeof`. Los tres casos que sorprenden van marcados: `NaN` da `number`, un arreglo da `object` y `null` da `object`. A la derecha, el recuadro de «Sorpresas» explica cada uno. Abajo, las pruebas que sí distinguen: `valor === null`, `Array.isArray(valor)` y `Number.isNaN(valor)`.* ([ver el diagrama](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html#02-diagrama-4))

## `null` frente a `undefined`

JavaScript tiene dos valores para «nada», y es una rareza propia: Python tiene solo `None`. La distinción es esta:

- **`undefined`** es lo que JavaScript pone cuando no hay valor: una variable declarada sin asignar, una propiedad que no existe, un argumento que no se pasó, una función sin `return`, el resultado de `find` cuando no encuentra nada.
- **`null`** es lo que **tú** pones para decir «aquí no hay nada, y es a propósito».

En la tienda: `PRODUCTOS.find((p) => p.codigo === "P99")` da `undefined`, porque el producto no existe y el lenguaje no sabe qué más decir. En cambio, si un pedido cancelado tiene un campo `motivo` que todavía nadie llenó, ponerlo en `null` es una decisión del programa: «el campo existe y está vacío».

> **Imagínalo así.** Una casilla del formulario de pedidos puede estar vacía de dos maneras. En una, el papel no tiene la casilla (nadie la imprimió): eso es `undefined`. En la otra, la casilla existe y alguien escribió «ninguno» con su letra: eso es `null`. Para quien lee el papel, las dos dicen «no hay dato», pero no es lo mismo.

Se comportan casi igual en la práctica, y por eso se confunden: los dos son falsos en una condición, los dos dan error si les pides una propiedad (`null.estado` y `undefined.estado` lanzan `TypeError`), y `null == undefined` es `true`. Pero `null === undefined` es `false`, y hay dos diferencias que importan. En **JSON** (*JavaScript Object Notation*, un formato de texto para intercambiar datos), `undefined` no existe: `JSON.stringify({ a: undefined, b: null })` da `{"b":null}`, y la propiedad con `undefined` desaparece. Y al convertir a número, `Number(null)` da `0` y `Number(undefined)` da `NaN`. La regla que usan los equipos para no pensarlo: `undefined` es lo que el lenguaje te da; `null` es lo que tú das.

Para tratar los dos «sin dato» de una vez, JavaScript tiene el operador de fusión de nulos (*nullish coalescing*) `??`, que devuelve el lado derecho solo si el izquierdo es `null` o `undefined`: `pedido.motivo ?? "sin motivo"`. Lo usarás más adelante; aquí basta saber que existe y que trata igual a los dos.

## Coerción: cuando JavaScript convierte sin avisar

La **coerción** (*coercion*) es una conversión de tipo que el lenguaje hace por su cuenta cuando un operador recibe algo que no esperaba. Python, ante `"5" + 2`, lanza un `TypeError`; JavaScript sigue adelante:

```
"5" + 2    // "52"  el + con un texto concatena
"5" - 2    // 3     el - solo sabe restar números: convierte el texto
"5" * "4"  // 20
true + true // 2
1 + null   // 1
1 + undefined // NaN
```

La regla del `+` es la fuente de casi todos los sustos: **si alguno de los dos lados es un texto, concatena; si no, suma**. Los demás operadores aritméticos (`-`, `*`, `/`) no tienen versión de texto, así que convierten todo a número. En la tienda esto se ve cuando los datos vienen de afuera: todo lo que llega de un formulario, de un archivo o de la línea de comandos llega como **texto**.

```
const cantidad = "2";      // la cantidad escrita en un formulario
cantidad * 1.75            // 3.5     (convierte a número)
cantidad + 1.75            // "21.75" (concatena)
```

Por eso conviene convertir a propósito, con funciones que dicen lo que hacen. `Number("12.54")` da `12.54`; `Number("")` da `0` (sorpresa) y `Number("doce")` da `NaN`. `String(12.54)` da `"12.54"` y `Boolean(valor)` da si es verdadero o falso. Ojo con `parseFloat`: `parseFloat("12.54 USD")` da `12.54` porque lee mientras puede, pero `parseFloat("12,54")` da `12`, porque no reconoce la coma decimal. Un total escrito con coma en un formulario necesita un tratamiento propio antes de ser un número.

Los objetos también se convierten, y ahí están los resultados que se usan para burlarse del lenguaje: `[] + []` da `""`, `[] + {}` da `"[object Object]"` y `[10, 9, 1].sort()` da `[1, 10, 9]`, porque `sort` sin argumentos compara los elementos como texto. Ninguno es un error del lenguaje: cada uno sigue una regla fija. Pero tampoco es código que quieras escribir. La conversión que importa: un **objeto** que se usa donde se espera un primitivo se convierte primero a un primitivo (llamando a `valueOf` o a `toString`), y de ahí se sigue.

## `==` frente a `===`, y valores verdaderos y falsos

JavaScript tiene dos operadores de igualdad. **`===`** (igualdad estricta) compara sin convertir: si los tipos son distintos, da `false`. **`==`** (igualdad flexible) convierte los tipos antes de comparar, según un algoritmo fijo que resume la figura: mismo tipo, se compara como `===`; `null` y `undefined` solo son iguales entre sí; un número contra un texto convierte el texto a número; un booleano pasa a número (`true` a 1, `false` a 0) y se vuelve a empezar; un objeto contra un primitivo pasa a primitivo; cualquier otro caso es `false`.

*Diagrama: **El algoritmo de `==` resumido.** Seis pasos de arriba abajo; el primero que se aplica decide. A la derecha, cinco ejemplos con su recorrido: `1 == "1"` es `true` por el paso 3; `false == "0"` pasa por el paso 4 y luego el 3 y es `true`; `[] == false` pasa por los pasos 4, 5 y 3 y es `true`; `null == 0` es `false` por el paso 2; `"" == "0"` es `false` porque los dos son texto (paso 1).* ([ver el diagrama](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html#02-diagrama-5))

Con ese algoritmo los resultados «locos» dejan de serlo, aunque siguen siendo incómodos: `"" == "0"` es `false` (los dos son texto: se comparan como son), pero `0 == ""` y `0 == "0"` son `true` (el texto pasa a número), y las igualdades no son transitivas (que `a == b` y `b == c` no garantiza `a == c`). Por eso la regla práctica es una sola: **usa `===` y `!==`**, y conviértelos a propósito cuando haga falta. Hay una excepción que muchos equipos aceptan: `valor == null` es una forma corta de preguntar «¿es `null` o `undefined`?».

> **Laboratorio interactivo: La tabla de coerciones sorprendentes: elige dos valores y mira qué da `==`, `===` y `+`**
>
> Elige dos valores de las listas (o con un clic en la tabla de abajo, donde la fila es el primero y la columna es el segundo) y mira qué dan `==`, `===`, `Object.is` y `+`, con el recorrido paso a paso de `==` según el algoritmo de la figura. En la tabla puedes cambiar lo que se resalta: las coincidencias de `==`, las de `===`, o solo las sorpresas, donde `==` dice «igual» y `===` dice «distinto». Prueba `[]` con `false`, `null` con `undefined` y `"0"` con `""`.
>
> Se usa en la página: https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html#02-lab-1

Una condición `if` también convierte: espera un booleano y le da el que corresponda a lo que reciba. Los valores que se convierten en `false` son pocos y están todos en la lista: **`false`, `0`, `-0`, `0n`, `""` (el texto vacío), `null`, `undefined` y `NaN`**. A esos se les llama valores **falsos** (*falsy*). Todos los demás son **verdaderos** (*truthy*), incluidos los que parecen vacíos o falsos: `"0"`, `"false"`, `[]` y `{}` son verdaderos. En Python un arreglo vacío es falso; en JavaScript no, y `if ([])` entra. Para saber si una lista está vacía se mira su longitud: `if (pedido.lineas.length === 0)`.

El mismo mecanismo está detrás del operador `||`, que devuelve el primer valor verdadero. Es una fuente de errores sutiles con el 0: `cantidad || 1` pone 1 aunque la cantidad sea 0, porque 0 es falso. `cantidad ?? 1` solo sustituye cuando falta (`null` o `undefined`) y respeta el 0.

### Práctica (en el navegador): Mira una tabla de coerciones en la consola

Vas a calcular en la consola de tu navegador (la misma de la práctica anterior) una tabla con nueve pares de valores y los resultados de `==` y de `===`.

```
const et = (v) => typeof v === "string" ? '"' + v + '"' : Array.isArray(v) ? "[]" : String(v);
const pares = [[1, "1"], [0, ""], [0, "0"], ["", "0"], [false, "0"], [null, undefined], [null, 0], [NaN, NaN], [[], false]];
console.table(pares.map(([a, b]) => ({ a: et(a), b: et(b), "==": a == b, "===": a === b })));
```

1. Mira la columna `===`: ¿alguna fila da `true`?
2. Mira la columna `==` y busca los pares donde da `true` aunque los valores sean de tipos distintos.
3. Compara `0 == ""` y `0 == "0"` con `"" == "0"`: ¿por qué las dos primeras son `true` y la tercera `false`?
4. Prueba con tus propios pares agregándolos a la lista, por ejemplo `[false, ""]` o `[[0], false]`.

**Qué observar:** la columna `===` es `false` en las nueve filas: ningún par de la lista tiene el mismo tipo y el mismo valor (`NaN === NaN` es `false` incluso así). La columna `==` da `true` en `1 == "1"`, `0 == ""`, `0 == "0"`, `false == "0"`, `null == undefined` y `[] == false`, y `false` en `"" == "0"`, `null == 0` y `NaN == NaN`. La tercera pregunta se explica con la figura: `0 == ""` pasa el texto a número (`0 == 0`), pero `"" == "0"` son dos textos del mismo tipo y se comparan como son, y son distintos. Lo que parecía una lista de azares es un algoritmo, y el laboratorio te muestra el paso a paso de cada par.

## `NaN`, los decimales y `Number.EPSILON`

**`NaN`** (*Not a Number*, «no es un número») es el resultado de una operación numérica sin sentido: `Number("doce")`, `0 / 0`, `Math.sqrt(-1)`. Tiene dos rarezas. La primera, ya la viste, es que su tipo es `number`: la norma de la coma flotante, que explicamos enseguida, define `NaN` como un valor numérico especial. La segunda, que **no es igual a nada, ni a sí mismo**: `NaN === NaN` es `false`, y `NaN == NaN` también. Para preguntar si algo es `NaN` se usa **`Number.isNaN(valor)`**. Existe también `isNaN(valor)`, que primero convierte el valor a número y por eso da `true` con `"hola"`; casi nunca es lo que quieres. `NaN` contagia: cualquier cuenta que lo toque da `NaN`, y por eso el síntoma de un error de conversión aparece lejos de la causa, en el total del pedido.

Los decimales tienen una rareza más profunda, y no es de JavaScript. Los números del lenguaje son de **coma flotante** (*floating point*) de 64 bits, según la norma **IEEE 754**, la misma que usan Python, Java y casi todos los lenguajes. Un número de ese tipo guarda una fracción binaria, y la mayoría de los decimales que escribimos (`0.1`, `0.2`, `1.10`) no se pueden escribir exactos en binario, igual que 1/3 no se puede escribir exacto en decimal. El ordenador guarda el más cercano:

```
0.1 + 0.2        // 0.30000000000000004
0.1 + 0.2 === 0.3 // false
1.10 * 3         // 3.3000000000000003
2.40 + 1.10      // 3.5 (no todas fallan)
```

*Diagrama: **Por qué `0.1 + 0.2` no da `0.3`.** Tres columnas. Primera: lo que escribes (`0.1 + 0.2 === 0.3`, que da `false`). Segunda: lo que JavaScript guarda, números binarios de 64 bits en los que `0.1` es en realidad `0.10000000000000000555` y `0.2` es `0.20000000000000001110`; su suma, `0.30000000000000004441`, no es el `0.3` más cercano. Tercera: la caja de la tienda, en centavos enteros (`10 + 20 = 30`, que se divide entre 100 al final), donde no hay error. Abajo, los mismos errores en los precios de la tienda.* ([ver el diagrama](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html#02-diagrama-6))

En una tienda esto importa porque el dinero se suma. La suma ingenua de los ocho precios de Tienda Amparo da `12.749999999999998`, no `12.75`. La solución de la caja es la que usan los sistemas serios: **no sumar decimales, sumar centavos enteros**. La función `aCentavos(usd)` del proyecto convierte `1.10` en `110` (redondeando, para quitar el error), todas las cuentas se hacen con enteros (que sí son exactos hasta 9.007.199.254.740.991, el valor de `Number.MAX_SAFE_INTEGER`) y solo al final se divide entre 100 para mostrar: la suma de los ocho precios en centavos es 1275, y `1275 / 100` da `12.75`.

Cuando de verdad hay que comparar dos decimales calculados, se compara con una tolerancia. **`Number.EPSILON`** (la «épsilon de la máquina», `2.220446049250313e-16`) es la diferencia entre `1` y el número más pequeño mayor que 1 que se puede representar. `Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON` da `true`. Sirve para números cercanos a 1; para el resto de los casos el tamaño de la tolerancia depende de las magnitudes, y por eso en dinero no se usa: se usan enteros. Otro cuidado, `toFixed(2)` redondea con el mismo error: `(1.005).toFixed(2)` da `"1.00"` y no `"1.01"`, porque `1.005` es en realidad un poco menos de 1,005, y además devuelve un texto, no un número. Los enteros que superan `Number.MAX_SAFE_INTEGER` también pierden precisión (`9007199254740993` se imprime como `9007199254740992`), y para eso existe `bigint`: `9007199254740993n` es exacto.

> **En la práctica.** **Cómo manejan el dinero los sistemas reales.** Muchas **API** (*Application Programming Interface*, interfaz de programación) de pagos piden los montos como **enteros en la unidad más pequeña** de la moneda (centavos para el dólar), por la misma razón de esta sección: el entero se suma, se resta y se guarda en una base de datos sin error. La conversión a «12,54 USD» solo ocurre al mostrar el monto. Cuando un programa necesita decimales exactos (un valor con muchos decimales, una tasa de interés), se usan bibliotecas de decimales o `bigint` con una escala fija. Lo que no se hace es sumar `number` con decimales y confiar en el resultado.

### Práctica (en la terminal): Corre los programas del capítulo y mira cada rareza con los datos de la tienda

Vas a ejecutar los cuatro programas de `cap02-valores-tipos-y-coercion/`. Necesitas el proyecto `tienda-js` y Node 22 o más nuevo; si no los tienes, el paso a paso está en la [práctica del capítulo 1](https://aaramirez.github.io/javascript/01-historia.html). Desde la carpeta `tienda-js`:

```
node cap02-valores-tipos-y-coercion/primitivos.mjs
node cap02-valores-tipos-y-coercion/coercion.mjs
node cap02-valores-tipos-y-coercion/valor-referencia.mjs
node cap02-valores-tipos-y-coercion/decimales.mjs
node --test tests/cap02.test.mjs
```

1. En `primitivos.mjs`, mira las diez líneas de `typeof` y las líneas finales sobre `const`.
2. En `coercion.mjs`, mira la tabla de pares y las conversiones hechas a propósito de la parte de abajo. Abre el archivo y agrega un par tuyo a la lista de pares.
3. En `valor-referencia.mjs`, mira cuándo cambia el original y cuándo no.
4. En `decimales.mjs`, mira la suma ingenua de los ocho precios y la suma en centavos.
5. Cuando termines, deshaz el par que agregaste en el paso 2 (o haz el cambio sobre una copia del archivo) para que `npm test` siga pasando.

**Qué observar:** `typeof null` imprime `object` y `typeof` de una función imprime `function`. En la tabla de coerciones, la columna `a === b` es `false` en las doce filas, y `a == b` es `true` en nueve y `false` en tres (`"" == "0"`, `null == 0` y `NaN == NaN`). En `valor-referencia.mjs`, el número copia por valor (`30` y `29`), el alias y la copia superficial cambian el original, y la copia profunda no. En `decimales.mjs`, la suma de los ocho precios imprime `12.749999999999998` y, en centavos, `1275 -> 12.75`; `Number.isNaN('hola')` da `false` e `isNaN('hola')` da `true`. Las pruebas de `tests/cap02.test.mjs` pasan: son las mismas afirmaciones, ahora comprobadas por el programa.

## Lo que te llevas

**Usar `===` y convertir los tipos a propósito, nunca por accidente.** Los valores de JavaScript son primitivos (se copian por valor y no cambian) u objetos (se manejan por referencia y sí cambian); `typeof null` da `"object"` y `NaN` es un número que no es igual a nada, pero cada rareza tiene una regla. `==` convierte los tipos y por eso sorprende; `===` no. Las conversiones que sí quieres se escriben a mano (`Number(texto)`, `String(valor)`). Y el dinero no se suma con decimales: se cuenta en centavos enteros. El [siguiente capítulo](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html) toma estos valores y los mueve por el programa con funciones, alcances y closures.

## Pruébate

### Pruébate

- **¿Qué da `typeof null` y por qué?**
  Respuesta: Da `"object"`. Es un error de la primera implementación de 1995, en la que `null` quedó con la misma etiqueta interna que los objetos. Se propuso corregirlo, pero habría roto código existente.
- **Si `const a = { x: 1 }` y haces `const b = a; b.x = 2`, ¿cuánto vale `a.x` y por qué?**
  Respuesta: Vale 2. `b = a` copia la referencia, no el objeto: los dos nombres apuntan al mismo objeto. Para tener una copia independiente se usa `structuredClone(a)`.
- **¿Por qué `"5" + 2` da `"52"` y `"5" - 2` da `3`?**
  Respuesta: El `+` concatena cuando alguno de sus lados es un texto; el `-` no tiene versión de texto y convierte los dos lados a número.
- **¿Qué valores son falsos en una condición?**
  Respuesta: `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined` y `NaN`. Todo lo demás es verdadero, incluidos `"0"`, `"false"`, `[]` y `{}`.
- **¿Por qué `0.1 + 0.2` no da `0.3` y cómo lo evita la caja de la tienda?**
  Respuesta: Los números son de coma flotante binaria y `0.1` y `0.2` no se pueden guardar exactos, así que la suma da `0.30000000000000004`. La caja cuenta en centavos enteros (`aCentavos`) y divide entre 100 solo al mostrar.
- **¿Cómo se pregunta si un valor es `NaN`?**
  Respuesta: Con `Number.isNaN(valor)`, porque `NaN === NaN` es `false`. `isNaN(valor)` convierte antes a número y da `true` con cualquier texto no numérico.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la norma IEEE 754 y cómo se guarda un número `double` en 64 bits (signo, exponente y mantisa)?
   Pista: busca «IEEE 754 double precision sign exponent mantissa».
2. ¿Qué son los números `-0` y `+0`, por qué existen los dos en IEEE 754 y en qué cuenta se nota la diferencia (por ejemplo `1 / -0`)?
   Pista: busca «negative zero floating point».
3. ¿Qué más define IEEE 754 además de `NaN` y cómo aparece en JavaScript (`Infinity`, `-Infinity`, `Number.MAX_VALUE`)?
   Pista: busca «IEEE 754 infinity special values JavaScript».
4. ¿Qué hace `Symbol.toPrimitive` y en qué orden se prueban `valueOf` y `toString` según la «pista» (*hint*) `number` o `string`?
   Pista: busca «JavaScript Symbol.toPrimitive hint».
5. ¿Qué es `Number.MAX_VALUE` y por qué es tan distinto de `Number.MAX_SAFE_INTEGER`?
   Pista: busca «MAX_VALUE MAX_SAFE_INTEGER diferencia».
6. ¿Cómo se escribe JSON con números y por qué no admite `undefined` ni `NaN`?
   Pista: busca «JSON numbers grammar json.org».

## Para saber más

### Para saber más

- [Estructuras de datos de JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Data_structures) · los tipos y las conversiones, explicados por MDN (MDN Web Docs, la documentación web de Mozilla), en español
- [Comparaciones de igualdad e igualdad entre valores](https://developer.mozilla.org/es/docs/Web/JavaScript/Equality_comparisons_and_sameness) · ==, === y Object.is en una tabla, en español
- [typeof](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/typeof) · el operador y la historia de typeof null, en español
- [IsLooselyEqual en el estándar](https://tc39.es/ecma262/#sec-islooselyequal) · el algoritmo de == tal como lo escribe ECMAScript, en inglés
- [Number.EPSILON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/EPSILON) · la tolerancia entre números, en inglés
- [structuredClone](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone) · la copia profunda, con lo que puede y no puede copiar, en inglés
- [0.30000000000000004.com](https://0.30000000000000004.com/) · el mismo resultado en decenas de lenguajes y por qué, en inglés
