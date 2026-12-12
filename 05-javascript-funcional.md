---
titulo: "JavaScript funcional"
curso: "JavaScript"
posicion: "Capítulo 05 de 10"
url: https://aaramirez.github.io/javascript/05-javascript-funcional.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# JavaScript funcional

*Tienda Amparo tiene seis pedidos a domicilio del sábado y una pregunta de caja: ¿cuánto se vendió de verdad? Hay que quedarse con los entregados, calcular el total de cada uno y sumarlos. Este capítulo muestra cómo JavaScript resuelve eso sin un solo bucle ni una variable que cambie: pasando funciones como si fueran datos, encadenando filter, map y reduce, y tratando cada paso como una caja que recibe algo y entrega otra cosa, sin tocar lo que recibió.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/05-javascript-funcional.html.

## Funciones como valores: pasarlas, devolverlas y guardarlas

Tienda Amparo cerró el sábado 5 de diciembre con seis pedidos a domicilio: cuatro entregados, uno cancelado y uno que sale a las 16:30. La caja necesita el total vendido, y solo cuentan los entregados. En Python, después del curso de Fundamentos, la respuesta natural es un bucle con una variable que va sumando. En JavaScript también se puede, pero el lenguaje ofrece otra forma de escribirlo, y entenderla cambia cómo lees casi todo el código moderno.

> **Imagínalo así.** Piensa en la ficha de «cómo cobrar con descuento» que Amparo tiene en el cuaderno. Es una receta escrita: puede guardarla en un cajón, entregársela al ayudante para que la aplique a cada pedido, o pedirle a un contador que le escriba una ficha nueva «para los pedidos de transferencia». La ficha es un objeto más de la tienda: se guarda, se presta y se produce. En JavaScript una función es esa ficha: un valor como cualquier otro.

En JavaScript, una función es un valor igual que un número o un texto. Se puede guardar en una variable, pasar como argumento y devolver desde otra función. Eso se llama tener **funciones de primera clase** (*first-class functions*). Una función que recibe otras funciones, o las devuelve, es una **función de orden superior** (*higher-order function*). La idea viene del cálculo lambda de los años treinta y llegó a JavaScript porque su creador quería en el lenguaje las funciones de Scheme, un lenguaje de la familia Lisp de los años setenta hecho para programar con funciones (esa historia la cuenta [Aplicaciones web, capítulo 8](https://aaramirez.github.io/aplicaciones-web/08-estilo-funcional.html)).

```
const esEntregado = (pedido) => pedido.estado === "entregado";   // guardada en una variable

console.log(esEntregado(PEDIDOS[0]));      // true: se llama como cualquier función
PEDIDOS.filter(esEntregado);               // pasada como argumento: ahora filter la llama por ti
```

Fíjate en que `esEntregado` va sin paréntesis dentro de `filter`. Con paréntesis, `esEntregado()` *llamaría* a la función y pasaría su resultado. Sin ellos, pasas la función misma. La función que se entrega a otra para que la llame después se llama **callback** (*callback*, función de retorno): el nombre dice «llámame cuando llegue tu momento». Los temporizadores, los eventos y las peticiones de red del [capítulo 6](https://aaramirez.github.io/javascript/06-event-loop.html) funcionan así. Si vienes de Python, es lo mismo que pasar `str.upper` a `map`, y la flecha `(pedido) => …` hace el papel de `lambda pedido: …`, con la diferencia de que el cuerpo de una flecha puede tener varias líneas entre llaves.

Una función puede además *devolver* otra. La de abajo recibe un estado y entrega una función ya armada para preguntar por ese estado:

```
const porEstado = (estado) => (pedido) => pedido.estado === estado;

PEDIDOS.filter(porEstado("pendiente"));    // [ el pedido 106 ]
```

La función interna recuerda el valor de `estado` aunque `porEstado` ya terminó. Esa memoria es una **closure** (*closure*, clausura): una función que conserva las variables del lugar donde nació, como se vio en [el capítulo 3](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html). Aquí no hace falta más que reconocerla: es lo que hace posible devolver funciones «con un dato ya puesto».

*Diagrama: **Una función es un valor más, de tres maneras.** A la izquierda, se guarda en una variable: `esEntregado` apunta a la función que dice si un pedido está entregado, y se llama como cualquier función. En el centro, se pasa como argumento: `filter` recibe `esEntregado` y la llama con cada pedido; con el 101 da `true` (se queda) y con el 104 da `false` (se descarta). A la derecha, se devuelve: `porEstado("pendiente")` entrega una función nueva que recuerda el estado que recibió.* ([ver el diagrama](https://aaramirez.github.io/javascript/05-javascript-funcional.html#05-diagrama-1))

## Funciones de orden superior

Las funciones de orden superior son la herramienta con la que se evita escribir el mismo bucle una y otra vez. Un bucle `for` mezcla tres cosas: recorrer los elementos, decidir qué hacer con cada uno y juntar el resultado. Una función de orden superior se queda con el recorrido y te deja solo la decisión.

Compara dos formas de obtener los números de los pedidos entregados:

```
// Con bucle: tú escribes el recorrido, la variable auxiliar y el push.
const ids = [];
for (const pedido of PEDIDOS) {
  if (pedido.estado === "entregado") ids.push(pedido.id);
}

// Con funciones de orden superior: escribes solo las dos decisiones.
const ids2 = PEDIDOS.filter(esEntregado).map((pedido) => pedido.id);
```

La segunda versión se lee de izquierda a derecha como una frase («de los pedidos, los entregados, y de cada uno su número») y no tiene variables que cambien de valor mientras el código corre. Eso último es lo importante: cada paso entrega un valor nuevo y el siguiente lo recibe, así que no hay que seguir mentalmente qué contiene `ids` en cada vuelta.

Pasar funciones también sirve para elegir comportamiento en el momento de llamar. El ordenamiento de un arreglo recibe la regla de comparación como función, y cambiar la regla cambia el orden sin tocar el algoritmo:

```
const porTotalDescendente = (a, b) => totalPedido(b) - totalPedido(a);
PEDIDOS.toSorted(porTotalDescendente).map((p) => p.id);
// [ 103, 105, 102, 106, 104, 101 ]
```

`toSorted` es una de las versiones que copian, y se verá en la sección de inmutabilidad. La comparación devuelve un número negativo, cero o positivo, y `toSorted` hace lo demás. Otro ejemplo viejo y conocido es `addEventListener("click", función)`: el navegador sabe cómo escuchar clics, y tú le dices qué hacer cuando ocurra.

## `map`, `filter`, `reduce` y sus parientes (`find`, `some`, `every`, `flatMap`)

Los tres métodos centrales llegaron a los arreglos (*arrays*, listas ordenadas de valores) con ES5 (la quinta edición del estándar de JavaScript), en diciembre de 2009, junto con `forEach`, `some` y `every`. Sirven para tres preguntas distintas:

| Método | Pregunta | Qué devuelve | Largo del resultado |
|---|---|---|---|
| `filter(predicado)` | ¿cuáles cumplen una condición? | un arreglo con los elementos que dan `true` | menor o igual |
| `map(transformación)` | ¿qué sale de cada uno? | un arreglo con el resultado de cada llamada | igual |
| `reduce(combinación, inicial)` | ¿cómo los junto en un solo valor? | un valor: número, texto, objeto, lo que quieras | no es un arreglo |

Un **predicado** (*predicate*) es una función que contesta sí o no, es decir, devuelve `true` o `false`; `esEntregado` es uno. Con los tres, la pregunta de la caja queda así, una **tubería** (*pipeline*: datos que pasan por pasos encadenados), y es lo que corre `cap05-javascript-funcional/tuberia.mjs` en el proyecto:

```
const entregados = PEDIDOS.filter(esEntregado);   // los pedidos 101, 102, 103 y 105
const totales = entregados.map(totalDe);          // [ 5.26, 12.54, 23.04, 20.05 ]
const ventas = totales.reduce(sumar, 0);          // 60.89
```

Dos piezas vienen de `funciones.mjs`: `totalDe` es `totalPedido` de la tienda con nombre de pieza, y `sumar` suma dos números y redondea al centavo (`Math.round((a + b) * 100) / 100`).

`reduce` es el que más cuesta. Recibe una función de dos argumentos: el **acumulador** (*accumulator*), lo que va llevando hasta ahora, y el elemento actual. En cada vuelta devuelve el acumulador nuevo, y el último es el resultado. El segundo argumento de `reduce`, `0`, es el acumulador de la primera vuelta.

*Diagrama: **La tubería sobre los seis pedidos del sábado.** Arriba, `PEDIDOS` con los pedidos 101 a 106. `filter` deja los cuatro entregados (101, 102, 103 y 105) y descarta el cancelado y el pendiente. `map` convierte cada uno en su total: 5,26; 12,54; 23,04 y 20,05 USD. `reduce` los combina en un solo número, 60,89 USD. Cada paso entrega una lista o un valor nuevo; la lista original no cambia.* ([ver el diagrama](https://aaramirez.github.io/javascript/05-javascript-funcional.html#05-diagrama-2))

*Diagrama: **`reduce` vuelta por vuelta.** Cuatro vueltas de `totales.reduce(sumar, 0)`. En cada una, el acumulador y el elemento entran a `sumar` y sale el resultado. La primera empieza en 0 y da 5,26; la segunda da 17,80; la tercera, 40,84; la cuarta, 60,89. El resultado de cada vuelta es el acumulador de la siguiente.* ([ver el diagrama](https://aaramirez.github.io/javascript/05-javascript-funcional.html#05-diagrama-3))

Dos detalles de estos métodos sorprenden a casi todo el mundo. El primero: `map` le pasa **tres** argumentos a su función (el elemento, su posición y el arreglo completo), no uno. Si la función que le das mira el segundo argumento, el resultado cambia:

```
["1", "2", "3"].map(parseInt)            // [ 1, NaN, NaN ]
["1", "2", "3"].map((x) => parseInt(x))  // [ 1, 2, 3 ]
```

Con la primera forma, `map` llama a `parseInt("2", 1)`, y `parseInt` usa su segundo argumento como la base numérica: la base 1 no existe y da `NaN`. El segundo detalle: `reduce` sin valor inicial usa el primer elemento como acumulador, y con una lista vacía lanza `TypeError: Reduce of empty array with no initial value`. Escribir siempre el valor inicial evita las dos sorpresas.

Los parientes responden preguntas más específicas y casi siempre se escriben mejor que un `filter` seguido de otra cosa:

```
PEDIDOS.find((p) => p.estado === "pendiente");   // el primero que cumple (o undefined)
PEDIDOS.some((p) => p.estado === "cancelado");   // true: ¿hay alguno?
PEDIDOS.every((p) => p.pago === "efectivo");     // false: ¿todos?
```

`flatMap` hace un `map` y luego aplana un nivel. Cada pedido tiene su lista de líneas; para tener todas las líneas en una sola lista:

```
const lineas = PEDIDOS.filter(esEntregado).flatMap((p) => p.lineas);   // 11 líneas

const unidades = lineas.reduce((acumulado, linea) => ({
  ...acumulado,
  [linea.codigo]: (acumulado[linea.codigo] ?? 0) + linea.cantidad,
}), {});
// { P01: 30, P02: 2, P03: 1, P05: 5, P06: 3, P04: 5, P08: 8 }
```

Aquí el acumulador de `reduce` es un objeto y cada vuelta devuelve uno nuevo, armado con el **operador de propagación** `...` (*spread*), que se explica más abajo. Salen las unidades entregadas por producto: 30 de pan, 2 de leche, 1 de huevos, 5 de arroz, 5 de café, 3 de azúcar y 8 de gaseosa. Las ediciones recientes del lenguaje agregaron más herramientas del mismo estilo. `Object.groupBy(PEDIDOS, (p) => p.estado)` agrupa los pedidos por estado, función que llegó con ES2024 (la edición de 2024 del estándar), y devuelve un objeto con tres claves: `entregado` (4 pedidos), `cancelado` (1) y `pendiente` (1). Y los **iteradores** (*iterator helpers*, ES2025, la edición de 2025) permiten escribir `PEDIDOS.values().filter(…).map(…).toArray()`, la misma cadena, pero evaluada de forma perezosa: cada elemento recorre todos los pasos antes de pasar al siguiente, sin armar una lista entera entre un paso y otro.

### Práctica (en la terminal): Corre la tubería de la tienda y cámbiale una pieza

Vas a ejecutar la tubería de la caja con Node y a ver cómo cada paso entrega su resultado. Necesitas Node 22 o más nuevo (el instalador está en [nodejs.org](https://nodejs.org)) y el proyecto `tienda-js`, que descargas de [tienda-js.zip](https://aaramirez.github.io/javascript/tienda-js.zip) y descomprimes. Desde la carpeta `tienda-js`:

```
node --version
node cap05-javascript-funcional/tuberia.mjs
```

1. Lee las tres primeras líneas de la salida: las que empiezan con `filter`, `map` y `reduce` muestran lo que entrega cada paso.
2. Abre `cap05-javascript-funcional/tuberia.mjs` y cambia `esEntregado` por `(p) => p.pago === "efectivo"` en la línea del `filter`. Vuelve a correr el comando.
3. Cambia la función de `map` de `totalDe` a `(p) => p.lineas.length` y corre otra vez. Deshaz los cambios al terminar.

**Qué observar:** con los entregados, `filter` deja 4 de 6 pedidos y la línea de `reduce` muestra 60,89 USD. Con los pagados en efectivo quedan 3 pedidos (101, 104 y 105) y el total cambia, porque ahora cuenta también el cancelado; con `lineas.length` ya no es dinero, sino un conteo de líneas: la tubería no sabe qué significan los números. En ningún caso cambió `PEDIDOS`: cada paso entrega un valor nuevo. Es lo mismo que muestra el laboratorio de abajo.

> **Laboratorio interactivo: Tubería de transformaciones: conecta `filter`, `map` y `reduce` sobre los pedidos de la tienda**
>
> Elige qué pedidos pasan el filtro, qué valor sale de cada uno y cómo se combinan. El laboratorio ejecuta de verdad las tres funciones sobre los seis pedidos del sábado y muestra el resultado de cada paso: la lista que deja `filter`, los valores que saca `map` y el número que entrega `reduce`. Prueba «solo entregados», «su total» y «sumar» para llegar a los 60,89 USD de la caja, y luego «su número» con «sumar» para ver que la tubería calcula aunque el resultado no signifique nada.
>
> Se usa en la página: https://aaramirez.github.io/javascript/05-javascript-funcional.html#05-lab-1

## Funciones puras y efectos secundarios

Hasta aquí, todas las funciones se parecen en algo: reciben valores y entregan otro valor. Una **función pura** (*pure function*) cumple dos condiciones: con los mismos argumentos devuelve siempre el mismo resultado, y no cambia nada fuera de sí misma. `totalPedido(pedido)` es pura: depende solo del pedido que recibe y de las reglas de la caja, y lo único que produce es un número.

Todo lo que una función hace además de devolver un valor es un **efecto secundario** (*side effect*): escribir en la consola, cambiar una variable de afuera, modificar el objeto que recibió, leer la hora, pedir algo a la red o escribir un archivo. Una función que lee `Date.now()` o `Math.random()` tampoco es pura, porque dos llamadas iguales pueden dar resultados distintos.

```
// Pura: solo calcula.
const conDescuento = (subtotal) => (subtotal >= 20 ? subtotal * 0.95 : subtotal);

// Con efectos: devuelve algo, pero además cambia el pedido y escribe en la consola.
function marcarYAvisar(pedido) {
  pedido.estado = "entregado";                 // modifica lo que recibió
  console.log(`Pedido ${pedido.id} entregado`); // escribe afuera
  return true;
}
```

*Diagrama: **Pura frente a con efectos.** A la izquierda, `totalPedido` recibe un pedido y devuelve un número: no toca nada de afuera, así que el mismo pedido da siempre el mismo total y se prueba con una sola llamada. A la derecha, `marcarYAvisar` devuelve `true`, pero además cambia `pedido.estado`, escribe en la consola, y deja huellas fuera de la función. Abajo, los efectos más comunes: `Math.random()`, `Date.now()`, `console.log`, `push`, `fetch` y escribir un archivo.* ([ver el diagrama](https://aaramirez.github.io/javascript/05-javascript-funcional.html#05-diagrama-4))

No se trata de que los efectos sean malos. Un programa que no imprime, no guarda y no pide nada no sirve para nada. Se trata de **dónde** viven. Las funciones puras son fáciles de probar (se llama con un pedido y se compara el número), de reutilizar y de leer, porque su significado está completo en su cuerpo. El estilo funcional las junta en el centro del programa y empuja los efectos a los bordes: arriba se leen los datos, en el medio se transforman con funciones puras y abajo se guarda o se muestra el resultado.

Este criterio tiene una consecuencia práctica con los métodos del arreglo. `forEach` existe para hacer algo con cada elemento (un efecto) y no devuelve nada. `map`, `filter` y `reduce` existen para producir valores. Usar `map` solo para imprimir, o `forEach` para armar una lista, funciona, pero confunde a quien lee: por el método, uno espera ver si el paso produce algo o hace algo.

## Inmutabilidad: copiar en lugar de modificar, y `Object.freeze`

Una función pura no puede modificar lo que recibe. Lo mismo vale para todo el programa en el estilo funcional: en lugar de cambiar un valor, se produce uno nuevo con el cambio. A eso se le llama **inmutabilidad** (*immutability*), y se ve claro con el problema de qué pantalla ve qué.

> **Imagínalo así.** Imagina que Amparo y el repartidor tienen la misma hoja de pedidos pegada con un clip: una sola hoja, dos personas mirándola. Si Amparo tacha «pendiente» y escribe «entregado» sobre esa hoja, el repartidor lo ve cambiar sin que nadie se lo diga, tal vez en medio de una entrega. Si en cambio Amparo hace una fotocopia, corrige la copia y se la pasa al repartidor cuando sea oportuno, cada uno trabaja con lo suyo y nadie se sorprende. Mutar es corregir la hoja compartida; copiar es corregir la fotocopia.

En [el capítulo 2](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html) se vio la diferencia entre valor y referencia: los objetos y los arreglos se pasan por referencia, así que dos variables pueden apuntar al mismo objeto. El programa `cap05-javascript-funcional/inmutabilidad.mjs` lo hace con el pedido 106. Primero, mutando:

```
const caja = pedidos[5];       // el pedido 106, como lo ve la caja
const reparto = pedidos[5];    // el mismo pedido, como lo ve el repartidor
caja.estado = "entregado";
console.log("mutar: la caja dice", caja.estado, "| el repartidor ve", reparto.estado);
// mutar: la caja dice entregado | el repartidor ve entregado
```

No hay dos pedidos: hay uno solo con dos nombres. Para copiar se usa el operador de propagación `...`, que reparte las propiedades de un objeto (o los elementos de un arreglo) dentro de otro nuevo:

```
const entregado = { ...original, estado: "entregado" };
console.log("copiar: el nuevo dice", entregado.estado, "| el original sigue en", original.estado);
// copiar: el nuevo dice entregado | el original sigue en pendiente
```

La **copia superficial** (*shallow copy*) tiene una trampa que conviene conocer: `...` copia el primer nivel, pero los valores que son objetos o arreglos se copian como referencias. El pedido nuevo tiene su propio `estado`, pero su lista de `lineas` es la misma que la del original:

```
entregado.lineas.push({ codigo: "P01", cantidad: 1 });
console.log("copia superficial: el original ahora tiene", original.lineas.length, "lineas (eran 2)");
// copia superficial: el original ahora tiene 3 lineas (eran 2)
```

Para que el cambio no se filtre hay que copiar también la parte que cambia: `{ ...pedido, lineas: [...pedido.lineas, nueva] }`. Cuando hay muchos niveles, la función `structuredClone(objeto)` hace una **copia profunda** (*deep copy*: copia también los niveles de adentro; está en los navegadores y en Node 17 o más nuevo). Y los arreglos tienen, desde ES2023 (la edición de 2023 del estándar), versiones que copian de los métodos que mutan:

| Muta el arreglo | Devuelve una copia (ES2023) |
|---|---|
| `lista.sort()` | `lista.toSorted()` |
| `lista.reverse()` | `lista.toReversed()` |
| `lista.splice(1, 2)` | `lista.toSpliced(1, 2)` |
| `lista[1] = 9` | `lista.with(1, 9)` |
| `lista.push(x)` | `[...lista, x]` |

Si vienes de Python, es la diferencia entre `lista.sort()`, que ordena la lista en sitio, y `sorted(lista)`, que devuelve una nueva. En JavaScript el nombre largo, `toSorted`, es el que no toca el original.

*Diagrama: **Mutar frente a copiar, en la memoria.** Tres paneles con las variables `caja` y `reparto`. En «Mutar», las dos apuntan al mismo objeto y `caja.estado = "entregado"` cambia lo que ven las dos. En «Copiar con `...`», `caja` apunta a un objeto nuevo y `reparto` conserva el original, pero los dos objetos comparten la misma lista de líneas. En «Copiar también la lista», cada objeto tiene su propia lista y el original queda intacto.* ([ver el diagrama](https://aaramirez.github.io/javascript/05-javascript-funcional.html#05-diagrama-5))

`Object.freeze` es la herramienta del lenguaje para impedir la mutación. Congela un objeto: no se pueden cambiar sus propiedades, agregar otras ni quitarlas. Pero tiene dos límites. El primero: solo funciona en el primer nivel, igual que `...`. El segundo: en código normal falla *en silencio*, y solo lanza un error si el código está en **modo estricto** (*strict mode*, una variante del lenguaje con reglas más severas; los módulos `.mjs` siempre lo están):

```
const congelado = Object.freeze(structuredClone(PEDIDOS[0]));
congelado.estado = "cancelado";
// TypeError: Cannot assign to read only property 'estado' of object '#<Object>'
congelado.lineas.push({ codigo: "P03", cantidad: 1 });   // pasa: lista sin congelar
```

> **Laboratorio interactivo: Mutar frente a copiar: la misma operación con `push` y con propagación, y quién más ve el cambio**
>
> Elige qué se quiere hacer con el pedido 106 (cambiar su estado o agregarle una línea) y cómo hacerlo: mutando el original, copiando con `...` o construyendo un valor nuevo. El laboratorio ejecuta la operación de verdad y dibuja a qué objeto apunta cada variable, para que veas si el repartidor se entera. Prueba «agregar una línea» con la copia superficial para ver la trampa, y activa `Object.freeze` para ver qué frena y qué no.
>
> Se usa en la página: https://aaramirez.github.io/javascript/05-javascript-funcional.html#05-lab-2

### Práctica (en el navegador): Mutar, copiar y congelar en la consola del navegador

Vas a ver en la consola de las herramientas de desarrollo la diferencia entre los métodos que mutan y los que copian, y los límites de `Object.freeze`. Abre una pestaña cualquiera (o `about:blank`) y la consola con F12 o Ctrl+Mayús+J (Chrome y Edge), Cmd+Opción+J en macOS, o Ctrl+Mayús+K en Firefox. Pega este código:

```
const precios = [1.75, 0.25, 3.80, 1.10];
const ordenados = precios.toSorted();
console.log(ordenados, precios);
precios.sort();
console.log(precios);

const pedido = Object.freeze({ id: 106, estado: "pendiente", lineas: [{ codigo: "P03", cantidad: 2 }] });
pedido.estado = "entregado";
console.log(pedido.estado);
pedido.lineas.push({ codigo: "P01", cantidad: 1 });
console.log(pedido.lineas.length);
```

1. Lee la primera línea impresa: la lista ordenada y, a su lado, la lista original.
2. Lee la segunda línea, la de después de `precios.sort()`.
3. Mira lo que imprimen las dos últimas líneas.
4. Vuelve a pegar el código con `"use strict";` como primera línea (si la consola protesta porque `precios` ya existe, recarga la pestaña antes).

**Qué observar:** `toSorted` entrega la lista ordenada y deja `precios` como estaba; `sort` la ordena *en sitio*, y desde ese momento el orden original se perdió. `Object.freeze` no avisa: `pedido.estado` sigue valiendo `"pendiente"` y la asignación no hizo nada. La lista de líneas, en cambio, sí aceptó el `push` (ahora tiene 2): el congelado es superficial. Con `"use strict";` la asignación a `pedido.estado` deja de ser silenciosa: lanza `TypeError` y el código se detiene ahí. El texto del mensaje depende del navegador: `Cannot assign to read only property 'estado' of object '#<Object>'` es el de Chrome y Edge; Firefox y Safari lo redactan distinto.

## Composición y aplicación parcial

Si cada paso es una función pura que recibe un valor y entrega otro, los pasos se pueden pegar. La **composición** (*composition*) es armar una función nueva a partir de otras, de modo que la salida de una sea la entrada de la siguiente. JavaScript no trae una función para eso, pero se escribe en una línea, con `reduce`:

```
const pipe = (...funciones) => (valor) => funciones.reduce((acumulado, f) => f(acumulado), valor);

const ventasDelDia = pipe(
  (pedidos) => pedidos.filter(esEntregado),
  (pedidos) => pedidos.map(totalDe),
  (totales) => totales.reduce(sumar, 0),
);

console.log(ventasDelDia(PEDIDOS));    // 60.89
```

`pipe` recibe las funciones y devuelve una función nueva que, al llamarla con un valor, lo pasa por cada una de izquierda a derecha. Fíjate en que es `reduce` otra vez, pero ahora el «valor» que se va acumulando es lo que sale de cada paso, y los elementos son las funciones. El resultado, `ventasDelDia`, es una función que se puede guardar, probar y reutilizar con cualquier lista de pedidos.

La **aplicación parcial** (*partial application*) es la otra mitad: fijar algunos argumentos de una función ahora y entregar los demás después. Ya la usaste sin nombrarla con `porEstado`. Se puede hacer con una función auxiliar o con el método `bind` que vio el capítulo 3 (su primer argumento es el `this`, que aquí no importa y se deja en `null`):

```
const parcial = (f, ...fijos) => (...resto) => f(...fijos, ...resto);

const sumarDiez = parcial(sumar, 10);
console.log(sumarDiez(5.26));              // 15.26
console.log(sumar.bind(null, 10)(5.26));   // 15.26, con bind
```

Hay una técnica emparentada, la **currificación** (*currying*), que convierte `f(a, b, c)` en `f(a)(b)(c)`. Aparece en bibliotecas como Ramda y en el JavaScript de otros lenguajes funcionales; para lo que sigue basta la aplicación parcial.

*Diagrama: **Composición y aplicación parcial.** Arriba, `pipe` encadena tres funciones: de la lista de pedidos a los entregados, de estos a sus cuatro totales, y de los totales a un número, 60,89 USD. `pipe` devuelve una función nueva que hace todo el camino. Abajo, `sumar` espera dos números; `parcial(sumar, 10)` fija el primero y devuelve una función que espera solo el segundo, y con 5,26 da 15,26.* ([ver el diagrama](https://aaramirez.github.io/javascript/05-javascript-funcional.html#05-diagrama-6))

La composición de funciones tiene una pregunta que ya está en el calendario del lenguaje: ¿no sería más cómodo escribir `pedidos |> filtrar |> sumar`? Existe una propuesta de TC39 (el comité técnico de Ecma que mantiene el estándar del lenguaje) para un **operador de tubería** (`|>`). A diciembre de 2026 sigue en la etapa 2 (un borrador: el comité quiere incluirla, pero el diseño todavía se discute y puede cambiar), así que no se puede usar en ningún motor sin herramientas de traducción. Mientras tanto, el encadenamiento de métodos y `pipe` cubren el caso.

### Práctica (en la terminal): Compón funciones y mira la trampa de `parseInt`

Vas a correr el programa de composición del proyecto y a cambiar una pieza de la tubería. Desde la carpeta `tienda-js`:

```
node cap05-javascript-funcional/composicion.mjs
node cap05-javascript-funcional/inmutabilidad.mjs
```

1. En la salida de `composicion.mjs`, lee las tres sumas por estado y las dos líneas de `parseInt`.
2. Abre `cap05-javascript-funcional/composicion.mjs` y cambia `sumaDeEstado("entregado")` por `sumaDeEstado("pendiente")` en la línea que imprime las ventas. Corre otra vez.
3. En `inmutabilidad.mjs`, lee las líneas que empiezan con `mutar`, `copiar`, `copia superficial` y `freeze`.

**Qué observar:** `pipe` y `porEstado` arman funciones nuevas sin repetir el código: la misma tubería da 60,89 USD para los entregados, 5,71 USD para el cancelado y 10,30 USD para el pendiente. En `parseInt` verás `[ 1, NaN, NaN ]` frente a `[ 1, 2, 3 ]`, el efecto de los tres argumentos de `map`. Y en `inmutabilidad.mjs`, el pedido original solo cambia donde el programa lo muta; lo demás son copias.

## El estilo funcional en los frameworks

Este estilo no se quedó en los tutoriales. Los **frameworks** (*framework*, marco de trabajo: una biblioteca grande que fija la estructura de la aplicación) de interfaces (React, Vue, Angular) asumen que el estado se reemplaza en lugar de modificarse, y de ahí el cuidado con `...` y con `toSorted` que acabas de ver; Redux y bibliotecas como Immer existen para que actualizar un estado anidado sin mutarlo sea cómodo. RxJS, la biblioteca de flujos de eventos que usa Angular, tiene su propio `pipe`, con la misma idea: una serie de pasos puros que se encadenan. La historia de cómo esas ideas llegaron a los frameworks, desde Underscore y Lodash hasta las promesas y los observables, está en [Aplicaciones web, capítulo 8](https://aaramirez.github.io/aplicaciones-web/08-estilo-funcional.html). Los frameworks mismos se estudian en [Frontend](https://aaramirez.github.io/frontend/temario.html).

> **En la práctica.** En un equipo de desarrollo, la regla suele escribirse en la guía de estilo: «no se modifican los argumentos de una función». Quien revisa el código busca `push`, `sort` y `splice` sobre datos que llegaron de afuera, y asignaciones del tipo `pedido.estado = …` dentro de funciones que se llaman desde varios sitios. Muchos linters (los verificadores automáticos de estilo, como ESLint) tienen reglas para marcarlas, y desde ES2023 la corrección casi siempre es cambiar el método por su versión que copia. La documentación de React lo pide con todas las letras para el estado de un componente: tratarlo como de solo lectura y reemplazarlo por una copia con el cambio.

## Lo que te llevas

**Transformar datos con una tubería de funciones puras.** El problema de la caja de Tienda Amparo, saber cuánto se vendió, se resolvió sin un solo bucle ni una variable que cambiara: `filter` deja los pedidos entregados, `map` saca el total de cada uno y `reduce` los junta en 60,89 USD. Funciona porque una función es un valor, y se puede pasar, devolver y guardar, y porque cada paso es puro: recibe un dato, entrega otro y no toca lo que recibió. Las funciones puras se prueban con una llamada y se componen con `pipe`; los efectos (imprimir, guardar, pedir) se dejan en los bordes. Y cuando un dato tiene que cambiar, se copia con `...`, `toSorted` o `structuredClone`, recordando que la copia superficial comparte lo que está adentro. En el capítulo siguiente, el event loop explica qué pasa cuando una de esas funciones, un callback, no se llama ahora sino más tarde.

## Pruébate

### Pruébate

- **¿Qué diferencia hay entre `PEDIDOS.filter(esEntregado)` y `PEDIDOS.filter(esEntregado())`?**
  Respuesta: En la primera se pasa la función misma, y `filter` la llama con cada pedido. En la segunda se llama a `esEntregado` sin pedido y falla ahí mismo con `TypeError` (lee `estado` de `undefined`), antes de que `filter` se ejecute; y aunque no fallara, se pasaría un booleano en lugar de una función.
- **¿Qué devuelve cada uno de los tres métodos `filter`, `map` y `reduce`, y cuántos elementos tiene el resultado de cada uno?**
  Respuesta: `filter` devuelve un arreglo con igual o menos elementos; `map`, un arreglo con exactamente tantos elementos como el original; `reduce`, un solo valor, que no tiene por qué ser un arreglo.
- **¿Por qué `["1", "2", "3"].map(parseInt)` da `[1, NaN, NaN]`?**
  Respuesta: Porque `map` llama a la función con tres argumentos (elemento, posición y arreglo) y `parseInt` usa el segundo como base numérica: `parseInt("2", 1)` y `parseInt("3", 2)` dan `NaN`. Se arregla con `(x) => parseInt(x)`.
- **¿Qué pasa con `[].reduce(sumar)` y por qué conviene escribir siempre el valor inicial?**
  Respuesta: Lanza `TypeError: Reduce of empty array with no initial value`, porque sin valor inicial `reduce` usa el primer elemento como acumulador y no hay ninguno. Con un valor inicial, una lista vacía devuelve ese valor.
- **¿Por qué `totalPedido` es una función pura y `marcarYAvisar` no?**
  Respuesta: `totalPedido` devuelve siempre el mismo número para el mismo pedido y no cambia nada fuera de ella. `marcarYAvisar` modifica el pedido que recibe y escribe en la consola, dos efectos secundarios que se ven desde afuera.
- **¿Por qué `{ ...pedido, estado: "entregado" }` no basta para que un `push` sobre `lineas` no afecte al original?**
  Respuesta: Porque `...` hace una copia superficial: el objeto nuevo tiene su propio `estado`, pero su propiedad `lineas` apunta a la misma lista que la del original. Hay que copiar también la lista (`lineas: [...pedido.lineas, nueva]`) o usar `structuredClone`.
- **¿Qué límites tiene `Object.freeze`?**
  Respuesta: Solo congela el primer nivel (las listas y objetos de adentro siguen mutables) y, fuera del modo estricto, una asignación a una propiedad congelada falla sin avisar.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué `[10, 9, 1].sort()` da `[1, 10, 9]` y qué hay que escribir para ordenar números de verdad?
   Pista: busca «Array.prototype.sort comparefn» y «sort default string order».
2. ¿Qué es la evaluación perezosa (*lazy evaluation*) y cuándo conviene más que un arreglo: con una secuencia enorme o infinita, o cuando solo hace falta el primer resultado?
   Pista: busca «JavaScript iterator helpers lazy».
3. ¿Qué es un functor y por qué se dice que `map` de un arreglo y `then` de una promesa se parecen?
   Pista: busca «functor programación funcional map».
4. ¿Por qué 0 es un buen valor inicial para sumar y 1 para multiplicar? ¿Qué es un elemento neutro y qué es un monoide?
   Pista: busca «monoid identity element reduce».
5. ¿En qué se diferencian las propuestas «hack pipes» y «F# pipes» del operador `|>`, y por qué el comité no ha elegido una?
   Pista: busca «TC39 pipeline operator hack pipes F# pipes».

## Para saber más

### Para saber más

- [Array](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Array) · la referencia de MDN (Mozilla Developer Network, la documentación abierta de Mozilla) con todos los métodos de los arreglos, los que mutan y los que copian
- [Object.freeze()](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze) · MDN: qué congela, qué no y cuándo lanza un error
- [Eloquent JavaScript, capítulo 5: Higher-order functions](https://eloquentjavascript.net/05_higher_order.html) · el capítulo del libro de Marijn Haverbeke sobre funciones de orden superior, en inglés y gratis en línea
- [Updating Objects in State](https://react.dev/learn/updating-objects-in-state) · la guía de React sobre tratar el estado como de solo lectura, en inglés
- [Pipeline Operator](https://github.com/tc39/proposal-pipeline-operator) · la propuesta de TC39 para |>, con el estado y las discusiones, en inglés
