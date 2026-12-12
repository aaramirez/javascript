---
titulo: "Objetos y prototipos"
curso: "JavaScript"
posicion: "Capítulo 04 de 10"
url: https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Objetos y prototipos

*En JavaScript casi todo es un objeto, y los objetos no heredan de clases sino de otros objetos. Este capítulo parte del objeto literal que describe un producto o un pedido de Tienda Amparo, muestra cómo se copia, se desarma y se recorre, y explica el mecanismo que lo sostiene todo: la cadena de prototipos, donde una propiedad que falta se busca en el objeto de arriba. Con eso, `class` deja de ser magia: es la misma cadena con una sintaxis más cómoda. Al final llegan `Map`, `Set` y JSON, el formato de texto que nació de los objetos del lenguaje.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html.

Cada producto de Tienda Amparo es un objeto (un código, un nombre, un precio, unas existencias), y cada pedido a domicilio es otro, con una lista de líneas adentro. Hasta ahora los usamos como datos. En este capítulo se ve cómo se construyen, se copian y se desarman, y sobre todo qué pasa cuando le pides a un objeto algo que no tiene, como `leche.vender(4)`: de dónde sale ese método si la leche es solo un puñado de campos. La respuesta es la cadena de prototipos, la pieza que más distingue a JavaScript de Python y de Java.

## Objetos literales, propiedades y métodos

> **Imagínalo así.** Un objeto es una ficha de un archivador. La ficha de la leche tiene casillas con nombre (`codigo`, `nombre`, `precio`, `existencias`), y en cada casilla hay un valor. Para saber el precio, no preguntas «¿cuál es la tercera casilla?» sino «¿qué dice la casilla `precio`?». Lo que distingue a una ficha de JavaScript de una ficha de papel es que también puede llevar casillas con **instrucciones**: acciones que la ficha sabe hacer con sus propios datos.

Un **objeto** (*object*) es una colección de **propiedades** (*properties*): pares de un nombre y un valor. El **objeto literal** (*object literal*) es la forma de crearlo escribiendo sus propiedades entre llaves:

```
const te = {
  codigo: "P09",
  nombre: "Té",
  precio: 2.1,
  existencias: 8,
  etiqueta() {
    return `${this.nombre}: ${this.precio.toFixed(2)} USD`;
  },
};

te.precio;            // 2.1: con punto, cuando el nombre se conoce al escribir
te["precio"];         // 2.1: con corchetes, cuando el nombre está en una variable
te.etiqueta();        // "Té: 2.10 USD"
```

Una propiedad cuyo valor es una función se llama **método** (*method*), y dentro de él `this` es el objeto sobre el que se llamó (regla del punto del [capítulo 3](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html)). Cuando el nombre de la propiedad y el de una variable coinciden, se puede abreviar: `{ nombre, precio }` es lo mismo que `{ nombre: nombre, precio: precio }`. Y los nombres pueden calcularse con corchetes dentro del literal (`{ ["existencias-minimas"]: 5 }`), útil cuando el nombre no es un identificador válido.

Para recorrer un objeto hay tres ayudas: `Object.keys(obj)` da los nombres, `Object.values(obj)` los valores y `Object.entries(obj)` los pares `[nombre, valor]`. Su inversa es `Object.fromEntries`, que arma un objeto desde pares (`Object.fromEntries([["P01", 120], ["P02", 30]])` da `{ P01: 120, P02: 30 }`). Para preguntar si existe una propiedad hay dos maneras con una diferencia que se aclarará en la sección de la cadena: `"precio" in te` (la propiedad existe, propia o heredada) y `Object.hasOwn(te, "precio")` (es **propia** del objeto).

Dos detalles que sorprenden a quien llega de Python. El primero: las claves de un objeto son siempre texto (o `symbol`, que se mencionó en el [capítulo 2](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html)); si escribes `obj[1]`, la clave es `"1"`. El segundo: el orden de las claves no es del todo el de inserción, porque las claves que parecen números enteros van primero y en orden ascendente: `{ b: 1, 2: 1, a: 1, 1: 1 }` se recorre como `1`, `2`, `b`, `a`. Un objeto se parece a un `dict` de Python, pero con punto, con métodos y sin que `obj["precio"]` y `obj.precio` sean cosas distintas. Y como todo objeto, se guarda por referencia: dos variables pueden apuntar al mismo, como se vio en el [capítulo 2](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html).

## Desestructuración y el operador de propagación (`...`)

Sacar propiedades de un objeto en variables con nombre tiene su propia sintaxis, la **desestructuración** (*destructuring*), ya vista en la lista de parámetros del capítulo anterior. Funciona igual fuera de ella:

```
const cafe = { codigo: "P05", nombre: "Café (250 g)", precio: 3.8, existencias: 12 };

const { nombre, precio } = cafe;                       // nombre y precio, como variables
const { nombre: titulo, ...otros } = cafe;             // renombrar, y juntar el resto
// titulo = "Café (250 g)", otros = { codigo: "P05", precio: 3.8, existencias: 12 }
```

El **operador de propagación** (*spread operator*, tres puntos) hace lo inverso: esparce las propiedades de un objeto dentro de otro. Su uso más frecuente es copiar un objeto cambiando algo, sin tocar el original:

```
const cafeEnOferta = { ...cafe, precio: 3.5 };
cafe.precio;           // 3.8: el original no cambió
cafeEnOferta.precio;   // 3.5
```

Si dos propiedades tienen el mismo nombre, gana la última, por eso `precio: 3.5` va **después** de la propagación. En Python se escribe `{**cafe, "precio": 3.5}`; la idea es la misma. Con arreglos funciona igual: `[...lineas, nuevaLinea]` es un arreglo nuevo con una línea más.

La copia tiene una trampa que se explica con la diferencia entre valor y referencia: la propagación copia solo el **primer nivel**. Las propiedades que son números o textos quedan independientes, pero si una propiedad es un objeto o un arreglo, la copia apunta al **mismo** objeto que el original.

```
const pedido = PEDIDOS[0];
const copia = { ...pedido, estado: "cancelado" };
pedido.estado;                       // "entregado"
copia.lineas === pedido.lineas;      // true: el mismo arreglo de líneas
```

*Diagrama: **Dos copias con propagación.** Arriba, el café y su copia en oferta: como todos los campos son valores simples, cambiar el precio de la copia no toca el original. Abajo, el pedido 101 y su copia cancelada: los estados son independientes, pero la propiedad `lineas` de los dos apunta al mismo arreglo, así que agregar una línea a uno la agrega al otro.* ([ver el diagrama](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html#04-diagrama-1))

Para copiar también lo de adentro hay dos caminos: copiar cada nivel a mano (`{ ...pedido, lineas: [...pedido.lineas] }`) o usar `structuredClone(pedido)`, una función que el navegador y Node ofrecen desde hace pocos años y que copia en profundidad (no sabe copiar funciones: lanza un error). El estilo funcional del [capítulo 5](https://aaramirez.github.io/javascript/05-javascript-funcional.html) se apoya en este hábito de copiar en lugar de modificar.

## La cadena de prototipos: buscar una propiedad hacia arriba

Mira esta línea: `leche.vender(4)`. Si `leche` fuera solo una ficha con cuatro casillas, no tendría el método `vender`. Y sin embargo funciona. La razón es que cada objeto de JavaScript tiene un enlace secreto a otro objeto, su **prototipo** (*prototype*), y cuando le piden una propiedad que no tiene, **la busca en su prototipo**; si ahí tampoco está, en el prototipo de este, y así hasta que la encuentra o llega al final.

> **Imagínalo así.** Imagina el manual de procedimientos de la tienda. Cuando la persona de la caja no encuentra qué hacer con una devolución en su hoja, la hoja dice «ver el manual de la tienda»; si ahí no está, dice «ver el manual de la cadena», y de ahí «ver el manual general». Quien busca no copia el manual de arriba: sigue las remisiones. Si dos manuales dicen algo distinto sobre lo mismo, vale el más cercano.

Ese enlace se llama formalmente `[[Prototype]]`, y se lee con `Object.getPrototypeOf(objeto)`. La secuencia de objetos que se recorre es la **cadena de prototipos** (*prototype chain*). Termina en `Object.prototype`, que es el prototipo de casi todo, y cuyo propio prototipo es `null`: ahí se acaba la búsqueda.

*Diagrama: **La cadena de prototipos de `leche`.** Cuatro cajas encadenadas por el enlace `[[Prototype]]`: la instancia (*instance*, el objeto concreto que se crea a partir de una clase) con sus datos, el prototipo de `Perecedero`, el de `Producto` y `Object.prototype`, que apunta a `null`. Debajo, cuatro búsquedas: `leche.nombre` se encuentra en la primera caja; `leche.vender` salta dos cajas; `leche.describir` existe en dos cajas y gana la más cercana; `leche.volar` recorre todo y da `undefined`. Los cuadros verdes marcan dónde se encontró cada propiedad.* ([ver el diagrama](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html#04-diagrama-2))

Hay tres reglas de la búsqueda que explican casi todo el comportamiento:

1. **Leer sube.** Pedir una propiedad la busca en el objeto, luego en su prototipo, y así hacia arriba. Si no está en ninguno, el resultado es `undefined` (sin error).
2. **Gana la más cercana.** Si una propiedad existe en dos eslabones, se usa la del más cercano al objeto: la tapa a las demás. A eso se le llama sombrear, como con las variables.
3. **Escribir no sube.** Asignar `leche.nombre = "Leche entera"` siempre crea o cambia la propiedad **propia** del objeto, nunca la del prototipo. La excepción son los *setters* (métodos que se ejecutan al asignar una propiedad; se verán con las clases).

Por eso `Object.hasOwn(leche, "describir")` da `false` aunque `leche.describir()` funcione: el método está en la cadena, no en el objeto. Y por eso `"toString" in leche` da `true` y `Object.hasOwn(leche, "toString")` da `false`: el `toString` de todos los objetos vive en `Object.prototype`.

> **Laboratorio interactivo: La cadena de prototipos dibujada: pide una propiedad y mira por qué eslabones pasa la búsqueda**
>
> Elige una propiedad (por ejemplo `describir`, `vender`, `toString` o `volar`) y una operación, leer o escribir. Con «Paso» o «Iniciar» la búsqueda sale de `leche` y sube eslabón por eslabón, marcando en cada uno si la tiene. Prueba leer `describir` (¿en qué eslabón para?), escribir `describir` (¿en qué eslabón aparece ahora?) y escribir `existencias`, que es un *getter* sin *setter*. «Reiniciar leche» la crea de nuevo, sin propiedades extra.
>
> Los objetos de este laboratorio son reales: `leche` es una instancia de `Perecedero`, que extiende a `Producto`. La búsqueda recorre la cadena con `Object.getPrototypeOf` y pregunta `Object.hasOwn` en cada eslabón, igual que el motor.
>
> Se usa en la página: https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html#04-lab-1

Tres nombres parecidos confunden a casi todos al principio, y conviene separarlos:

| Nombre | Qué es | Dónde se usa |
|---|---|---|
| `[[Prototype]]` | El enlace interno de **cada objeto** a su prototipo | No se escribe: se lee con `Object.getPrototypeOf(obj)` |
| `obj.__proto__` | Una forma heredada de leer ese mismo enlace; se estandarizó en **ES2015** (*ECMAScript 2015*, la gran actualización de 2015) solo por compatibilidad con código viejo | Evítala en código nuevo |
| `Funcion.prototype` | Una propiedad de las **funciones**: el objeto que usará `new Funcion()` como prototipo de lo que crea | Con funciones constructoras y clases |

La idea de que los objetos hereden directamente de otros objetos, sin clases de por medio, viene de **Self**, un lenguaje de investigación de finales de los años 80 (lo diseñaron David Ungar y Randall Smith, y su primer compilador funcionó en 1987), y es una de las ideas que JavaScript tomó de él. En Python, la herencia es de **clases**: el objeto consulta a su clase y esta a sus superclases. En JavaScript la relación es de objeto a objeto, y `class` (como se verá) es una forma cómoda de armar esos enlaces. Tu propio código puede crear un objeto sin prototipo con `Object.create(null)`, útil como diccionario puro, pero casi nunca hace falta.

### Práctica (en el navegador): Recorre la cadena de prototipos de un botón, un arreglo y una función

Vas a usar la consola de las herramientas de desarrollo (F12 o Ctrl+Mayús+J en Chrome y Edge; Cmd+Opción+J en macOS; Ctrl+Mayús+K en Firefox) sobre una pestaña cualquiera o `about:blank`. Pega primero la función que recorre la cadena y luego cada llamada, una por una:

```
function cadena(o) { const r = []; for (let p = Object.getPrototypeOf(o); p; p = Object.getPrototypeOf(p)) r.push(p.constructor.name); return r; }
```

```
cadena(document.body)
cadena(document.createElement("button"))
cadena([])
cadena(function () {})
cadena(new Map())
cadena(Object.create(null))
```

1. Lee la lista que devuelve cada llamada.
2. Prueba `Object.getPrototypeOf([]) === Array.prototype` y `[].hasOwnProperty("map")`.
3. Escribe `[].__proto__ === Array.prototype` para ver el enlace heredado.
4. Escribe `[].map` y despliega el resultado en la consola.

**Qué observar:** para `document.body` la cadena es `HTMLBodyElement`, `HTMLElement`, `Element`, `Node`, `EventTarget` y `Object`: el propio documento de la página es una cadena de prototipos, igual que `leche`. Un arreglo da `Array`, `Object`; una función, `Function`, `Object`; un `Map`, `Map`, `Object`; y `Object.create(null)` da una lista vacía, porque no tiene prototipo. `Object.getPrototypeOf([]) === Array.prototype` es `true` y `[].hasOwnProperty("map")` es `false`: `map` no es del arreglo, vive en `Array.prototype` y todos los arreglos lo comparten. En el paso 4 la consola muestra la función `map`, la misma que usan todos los arreglos. La manipulación del **DOM** (*Document Object Model*, modelo de objetos del documento) en sí está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/05-manipular-el-dom.html).

## `Object.create` y las funciones constructoras

La forma más directa de armar una cadena es `Object.create(proto)`, que crea un objeto nuevo cuyo prototipo es `proto`:

```
const productoBase = {
  describir() { return `${this.nombre} (${this.codigo}) a ${this.precio.toFixed(2)} USD`; },
};
const pan = Object.assign(Object.create(productoBase), buscarProducto("P01"));

pan.describir();                      // "Pan (P01) a 0.25 USD"
Object.hasOwn(pan, "describir");      // false: la hereda de productoBase
```

El producto se llama `pan` para no confundirlo con la `leche` de la sección anterior, que es una instancia de `Perecedero`. `Object.assign` copia las propiedades de `buscarProducto("P01")` al objeto nuevo. `describir` no se copia: está una vez en `productoBase`, y todos los productos creados con él la comparten. Eso es lo que significa «delegar en un prototipo en lugar de copiar»: un solo método en memoria, y cambiarlo cambia el comportamiento de todos.

Antes de `class`, lo común era hacerlo con **funciones constructoras** (*constructor functions*): funciones normales que se escriben con mayúscula inicial y se llaman con `new`.

```
function Producto(codigo, nombre, precio) {
  this.codigo = codigo;
  this.nombre = nombre;
  this.precio = precio;
}
Producto.prototype.describir = function () {
  return `${this.nombre} (${this.codigo}) a ${this.precio.toFixed(2)} USD`;
};

function Perecedero(codigo, nombre, precio, dias) {
  Producto.call(this, codigo, nombre, precio);   // reutiliza el constructor de arriba
  this.dias = dias;
}
Perecedero.prototype = Object.create(Producto.prototype);   // engancha las cadenas
Perecedero.prototype.constructor = Perecedero;
Perecedero.prototype.etiqueta = function () {
  return `${this.describir()}, dura ${this.dias} días`;
};

const huevos = new Perecedero("P03", "Huevos (docena)", 2.4, 21);
huevos.etiqueta();   // "Huevos (docena) (P03) a 2.40 USD, dura 21 días"
```

Lo que hace `new` está en la figura: crea un objeto vacío, lo enlaza con `Perecedero.prototype`, ejecuta la función con `this` apuntando a ese objeto (la regla 1 del capítulo 3) y devuelve el objeto. Por eso `huevos` tiene `dias`, que puso la función, y `describir`, que está dos eslabones más arriba. El operador `instanceof` pregunta si el prototipo de una función aparece en la cadena de un objeto: `huevos instanceof Perecedero` y `huevos instanceof Producto` son los dos `true`.

*Diagrama: **Los cuatro pasos de `new Perecedero(...)`.** Uno: se crea un objeto vacío. Dos: se enlaza con `Perecedero.prototype`. Tres: se ejecuta la función con `this` apuntando a ese objeto, que rellena sus campos. Cuatro: se devuelve el objeto (si la función devolviera otro objeto, ganaría ese). Debajo de cada paso, el estado del objeto.* ([ver el diagrama](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html#04-diagrama-3))

Escribir esto a mano exige cuidar dos detalles que se olvidan (el `Object.create` que engancha las cadenas y el `constructor` que hay que restaurar), y de ahí nació la sintaxis de la sección siguiente. Existe también `Object.setPrototypeOf(obj, proto)` para cambiar el prototipo de un objeto ya creado, pero se evita: los motores optimizan suponiendo que la cadena no cambia, y cambiarla vuelve más lento el código.

## `class`: la misma cadena con otra sintaxis

La palabra `class` llegó con ES2015, como se dijo, y escribe lo mismo de forma más corta y con menos trampas:

```
class Producto {
  constructor(codigo, nombre, precio) {
    this.codigo = codigo;
    this.nombre = nombre;
    this.precio = precio;
  }
  describir() {
    return `${this.nombre} (${this.codigo}) a ${this.precio.toFixed(2)} USD`;
  }
}

class Perecedero extends Producto {
  constructor(codigo, nombre, precio, dias) {
    super(codigo, nombre, precio);
    this.dias = dias;
  }
  describir() {
    return `${super.describir()}, dura ${this.dias} días`;
  }
}
```

Cada pieza tiene su equivalente en lo anterior: el `constructor` es la función constructora; los métodos que se escriben en el cuerpo van a `Perecedero.prototype`; `extends` enlaza las cadenas con el `Object.create` que acabamos de escribir a mano; `super(...)` llama al constructor de arriba (el `Producto.call(this, …)`), y `super.describir()` llama al método de la clase base. Una clase **no** es un molde que copia sus métodos a cada instancia: es una función con su `prototype`, y la cadena de las instancias es exactamente la de la figura.

*Diagrama: **Una clase y su equivalente con prototipos.** A la izquierda, la clase `Perecedero` que extiende a `Producto`; a la derecha, la función y el prototipo que hay debajo. Los números unen las piezas equivalentes: ① `extends` con `Object.create`, ② `super` con `Producto.call`, ③ el método con su asignación en el prototipo, ④ el constructor con la función. Abajo, lo que `class` agrega: los métodos no son enumerables (no aparecen al recorrer las propiedades con `for…in` ni con `Object.keys`), la clase exige `new`, el cuerpo es estricto y la clase está en zona muerta hasta su declaración.* ([ver el diagrama](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html#04-diagrama-4))

`class` es **azúcar sintáctico** (*syntactic sugar*): una forma más cómoda de escribir algo que ya existía. Pero no es solo estética, porque tiene diferencias que el laboratorio hace visibles: los métodos de una clase **no son enumerables**, la clase se niega a ejecutarse sin `new` (lanza `TypeError`), el cuerpo corre en modo estricto, y la declaración de una clase está en zona muerta temporal, como un `let`. Una clase también puede declarar **getters** y **setters**: métodos que se leen y se escriben como si fueran propiedades (`get existencias() { … }`). Un *getter* sin *setter* es de solo lectura: asignarle algo, en modo estricto, lanza un error.

> **Laboratorio interactivo: Una clase y su equivalente con prototipos, lado a lado**
>
> Dos bloques de código: la clase y lo que hay debajo. Cada botón corre la misma comprobación en las dos versiones y compara los resultados: la descripción y la cadena de prototipos dan igual, y los botones de `Object.keys`, `for…in` y llamar sin `new` muestran las pequeñas diferencias. El dibujo de abajo es la cadena de `huevos` en cada versión.
>
> El mismo programa de dos maneras. Los dos bloques de código son el texto real de las funciones que el laboratorio ejecuta, y cada botón corre la misma comprobación en las dos versiones.
>
> Se usa en la página: https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html#04-lab-2

Si vienes de Python, esto se parece más de lo que parece: `class Perecedero(Producto)` y `super().__init__(…)` hacen el mismo trabajo. La diferencia es que en Python el método se busca en la clase del objeto, y en JavaScript en el objeto prototipo: la cadena es explícita y se puede inspeccionar y modificar mientras corre. Los *frameworks* de interfaz (marcos de trabajo: bibliotecas grandes que dan la estructura de una aplicación, como React, Angular y Vue) usan estas piezas de maneras distintas y están en [Frontend](https://aaramirez.github.io/frontend/temario.html).

## Campos privados (`#`), `static` y `extends`

Las clases traen tres herramientas más. La primera son los **campos privados** (*private fields*), que se escriben con `#` y llegaron en **ES2022** (*ECMAScript 2022*, la edición de 2022): solo se pueden leer y escribir desde dentro del cuerpo de la clase. Cualquier intento desde afuera es un error de sintaxis, no un `undefined`. (La palabra `export` del fragmento se explica en el [capítulo 8](https://aaramirez.github.io/javascript/08-modulos.html); aquí solo hace visible la clase para otros archivos.)

```
export class Producto {
  #existencias;                        // privado: solo visible dentro de la clase

  constructor(codigo, nombre, precio, existencias) {
    this.codigo = codigo;
    this.nombre = nombre;
    this.precio = precio;
    this.#existencias = existencias;
  }

  get existencias() { return this.#existencias; }       // solo lectura desde afuera

  vender(cantidad) {
    if (cantidad > this.#existencias) {
      throw new RangeError(`solo quedan ${this.#existencias} de ${this.nombre}`);
    }
    this.#existencias -= cantidad;
    return this.#existencias;
  }
  // …
}
```

Es la misma idea de privacidad del capítulo 3 (datos que solo ven las funciones de adentro), pero con soporte del lenguaje: `Object.keys(leche)` no muestra `#existencias`, `JSON.stringify(leche)` tampoco (**JSON**, *JavaScript Object Notation*, es el formato de texto de la última sección), y `leche.#existencias` fuera de la clase ni siquiera compila. En Python, lo privado es una convención (`_existencias`) o un renombrado interno (`__existencias`), pero no una barrera del lenguaje.

La segunda herramienta es **`static`**: un método o un campo que cuelga de la clase y no de las instancias. Sirve para funciones relacionadas con la clase que no necesitan una instancia, como una fábrica:

```
static desdeJSON(texto) {
  const { codigo, nombre, precio, existencias } = JSON.parse(texto);
  return new this(codigo, nombre, precio, existencias);
}
// Producto.desdeJSON('{"codigo":"P05", …}')   → un Producto
// leche.desdeJSON                              → undefined: no cuelga de las instancias
```

La tercera es **`extends`**, que ya se vio: la clase hija hereda los métodos de la base (y los `static`), puede reemplazarlos y llama a los de la base con `super`. Dos reglas: en un constructor de una clase hija hay que llamar a `super(…)` antes de tocar `this`, y no conviene encadenar herencias profundas; el consejo extendido es preferir objetos que **se componen** (uno tiene dentro a otro) antes que jerarquías de cinco niveles.

Un último detalle de `this` que surge con las clases: un método suelto pierde su `this` igual que cualquier función (capítulo 3), y por eso los frameworks de interfaz a veces definen los manejadores como campos con flecha (`manejar = () => { … }`), que guardan el `this` de la instancia.

### Práctica (en la terminal): Corre los programas del capítulo 4 y rompe la privacidad a propósito

Vas a usar el proyecto `tienda-js` (si no lo tienes, descárgalo de [tienda-js.zip](https://aaramirez.github.io/javascript/tienda-js.zip) y descomprímelo en tu carpeta personal). Necesitas Node.js 22 o más nuevo. Cada programa imprime lo que hace de verdad.

```
# Windows (PowerShell)
cd $HOME\tienda-js
node cap04-objetos-y-prototipos/literales.mjs
node cap04-objetos-y-prototipos/prototipos.mjs
node cap04-objetos-y-prototipos/clases.mjs
node cap04-objetos-y-prototipos/colecciones.mjs

# macOS y Linux
cd ~/tienda-js
node cap04-objetos-y-prototipos/literales.mjs
node cap04-objetos-y-prototipos/prototipos.mjs
node cap04-objetos-y-prototipos/clases.mjs
node cap04-objetos-y-prototipos/colecciones.mjs
```

1. En la salida de `literales.mjs`, busca la línea `¿comparten las líneas? true`.
2. En la de `prototipos.mjs`, compara las dos cadenas que imprime (la de `pan`, hecha con `Object.create`, y la de `huevos`, hecha con funciones constructoras) y mira cuántos eslabones tiene cada una.
3. En la de `clases.mjs`, mira qué imprime `JSON.stringify(leche)` y la línea de «claves enumerables de Producto.prototype».
4. Abre `clases.mjs` (está en la carpeta del capítulo), agrega la línea `console.log(leche.#existencias);` justo antes de la que empieza con `console.log("leche.existencias:"` y vuelve a correr el tercer comando. Es tu propia copia del proyecto, así que no hay riesgo, pero deshaz el cambio al terminar (o haz antes una copia del archivo).

**Qué observar:** `literales.mjs` confirma que la propagación copia solo el primer nivel. `prototipos.mjs` imprime que `describir` no es propia de `leche` pero sí está en el prototipo, y que la cadena de `huevos` tiene un eslabón más que la de `pan` (`Perecedero.prototype`). `clases.mjs` imprime `JSON.stringify(leche)` sin `existencias` (el campo privado no se serializa) y `claves enumerables de Producto.prototype: []`, y termina con `TypeError: Class constructor Producto cannot be invoked without 'new'`. Con la línea del paso 4, Node ni siquiera arranca el programa: avisa `SyntaxError: Private field '#existencias' must be declared in an enclosing class`, antes de ejecutar nada, porque `#existencias` fuera de la clase es un error de sintaxis, no un `undefined`.

## `Map`, `Set` y cuándo usarlos en lugar de un objeto

Un objeto sirve de diccionario, pero con tres incomodidades: sus claves solo pueden ser texto, hereda propiedades que uno no puso (`"toString" in {}` es `true`) y no tiene una manera directa de saber cuántas entradas tiene. **`Map`** (*Map*, mapa), de ES2015, es el diccionario hecho para eso, y **`Set`** (*Set*, conjunto) es una colección de valores sin repetir.

|  | Objeto común | `Map` |
|---|---|---|
| Claves | Texto o `symbol` | Cualquier valor, incluso objetos |
| Propiedades heredadas | Sí (`toString`, …) | No: solo lo que se guardó |
| Orden | Enteros primero, luego inserción | Siempre el de inserción |
| Cantidad de entradas | `Object.keys(obj).length` | `mapa.size` |
| Recorrerlo | `Object.entries`, `for…in` | `for…of` directo, `.forEach` |
| Pasarlo a JSON | Directo | No se convierte solo (queda `{}`) |

La regla práctica: un **objeto** cuando representa una cosa con campos conocidos (un producto, un pedido), y un **`Map`** cuando representa un diccionario que crece y se consulta por clave (las existencias por código). El inventario de la tienda lo muestra:

```
const inventario = new Map(PRODUCTOS.map((p) => [p.codigo, p.existencias]));
inventario.get("P05");                    // 12
inventario.set("P05", inventario.get("P05") - 5);
inventario.size;                          // 8

const vendidos = new Set(entregados.flatMap((p) => p.lineas.map((l) => l.codigo)));
const todos = new Set(PRODUCTOS.map((p) => p.codigo));
[...todos.difference(vendidos)];          // ["P07"]: el jabón no salió de la tienda
```

Después de restar lo de los pedidos entregados, `colecciones.mjs` deja el café en 7 existencias y el pan en 90. Y el `Set` de los códigos entregados tiene siete elementos, no ocho: el jabón (P07) solo estaba en el pedido 104, que se canceló. Los métodos de conjuntos como `difference`, `union` e `intersection` están disponibles en Node 22 o más nuevo y en los navegadores actuales; antes se escribía con `filter` y `has`.

## JSON: el formato que nació de los objetos de JavaScript

> **Imagínalo así.** Un objeto vive en la memoria del programa, como una ficha sobre tu escritorio. Para mandar esa ficha a otra oficina no puedes enviar la ficha misma: la fotocopias, en papel, con un formato que la otra oficina sepa leer. **JSON** (*JavaScript Object Notation*, notación de objetos de JavaScript) es esa fotocopia en texto: lo que viaja por la red y se guarda en archivos; al llegar, se vuelve a armar una ficha nueva.

Douglas Crockford lo especificó y popularizó a principios de los años 2000 (el primer mensaje JSON se envió en abril de 2001, y json.org salió ese año), tomando la sintaxis de los objetos literales de JavaScript porque los navegadores ya la entendían. Hoy no depende del lenguaje: lo leen y lo escriben todos, y tiene su propio estándar, ECMA-404 (primera edición en octubre de 2013), y el **RFC** 8259 (*Request for Comments*, los documentos que definen los estándares de Internet; diciembre de 2017). En JavaScript, `JSON.stringify` convierte un valor en texto y `JSON.parse` lo devuelve a valor; ambos entraron al lenguaje con ES5 (2009).

```
const texto = JSON.stringify(PEDIDOS[0]);
// '{"id":101,"hora":"08:15","lineas":[{"codigo":"P01","cantidad":10},{"codigo":"P02","cantidad":2}],"pago":"efectivo","estado":"entregado"}'

const vuelta = JSON.parse(texto);
JSON.stringify(vuelta) === texto;   // true: igual en contenido
vuelta === PEDIDOS[0];              // false: un objeto nuevo, no el mismo
```

JSON es **más estricto** que un objeto literal: las claves van entre comillas dobles, los textos también, no admite comas al final ni comentarios, y no tiene `undefined`, ni funciones, ni fechas. Por eso `JSON.stringify` descarta lo que no sabe escribir (`undefined` y funciones, que desaparecen del objeto), cambia otras cosas (`NaN` e `Infinity` pasan a `null`, y una `Date` se escribe como texto con la norma internacional de fechas y horas **ISO 8601**, por ejemplo `2026-06-05T10:30:00.000Z`) y deja un `Map` o un `Set` como `{}`. Al volver con `JSON.parse`, la fecha es un texto, no una `Date`. Para controlar la conversión, un objeto puede tener un método `toJSON`, y `JSON.parse` acepta un segundo argumento (un *reviver*, una función que recibe cada valor leído y devuelve el que se quiere conservar) que transforma cada valor al leer. `JSON.stringify(valor, null, 2)` escribe el resultado con sangría, útil para leerlo. Si el texto está mal formado, `JSON.parse` lanza un `SyntaxError`.

*Diagrama: **Qué sobrevive al pasar un objeto por JSON.** A la izquierda, un objeto con valores de varios tipos; en el centro, el texto que produce `JSON.stringify`; a la derecha, el objeto nuevo que devuelve `JSON.parse`. Se pierden `undefined` y las funciones; `NaN` queda `null`; la fecha y el `Map` cambian de forma. Sobreviven bien textos, números, booleanos, `null`, arreglos y objetos de esos valores.* ([ver el diagrama](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html#04-diagrama-5))

Los datos de la tienda viven en `datos/pedidos.json` en este mismo formato, y los programas de los capítulos 7 y 10 los leerán de ahí. Cuando un servidor responde con una lista, algunos lineamientos de referencia piden envolverla en un objeto con una clave `data` (`{ "data": [ … ] }`) y los errores en otro con `error` y `traceId`; el [capítulo 7](https://aaramirez.github.io/javascript/07-asincronia.html) usa ese formato. La construcción de **API** (*Application Programming Interface*, interfaz de programación) completas está en [Backend y APIs](https://aaramirez.github.io/backend/08-frameworks.html).

> **En la práctica.** **Dónde viven los prototipos hoy.** Cada vez que usas un arreglo, `Array.prototype` te da `map`, `filter` y `push`; cada vez que usas una cadena de texto, `String.prototype` te da `toUpperCase`; y el propio DOM del navegador es una cadena de prototipos (`HTMLButtonElement`, `HTMLElement`, `Element`, `Node`, `EventTarget`). Esa misma capacidad de modificar un prototipo compartido fue lo que permitió los **polyfills** (del inglés *polyfill*, «relleno»): código que agrega a `Array.prototype` un método nuevo en los navegadores viejos que aún no lo tienen. Y es también un riesgo: la **contaminación de prototipos** (*prototype pollution*) es una familia de vulnerabilidades en la que una entrada maliciosa logra escribir en `Object.prototype` y cambia el comportamiento de todos los objetos del programa; ha afectado a varias bibliotecas muy usadas. Por eso hoy se evita modificar los prototipos de los tipos nativos y se desconfía de `__proto__` en datos que llegan de afuera.

## Lo que te llevas

**Delegar en un prototipo en lugar de copiar.** El problema era que un producto de Tienda Amparo es solo un puñado de campos, y sin embargo sabe `describir` y `vender`. La respuesta es la cadena de prototipos: cada objeto tiene un enlace a otro, pedir una propiedad la busca hacia arriba, y escribirla crea una propia, así que los métodos viven una sola vez, en el prototipo, y los comparten todos los objetos que cuelgan de él. `class` es la misma cadena con una sintaxis más corta, más la privacidad real de `#` y los métodos `static`. Alrededor quedan las herramientas del día a día: copiar y desarmar objetos con `...`, guardar diccionarios en un `Map` y conjuntos en un `Set`, y pasar todo por JSON cuando hay que enviarlo o guardarlo, sabiendo lo que JSON pierde. Con los objetos claros, el [capítulo 5](https://aaramirez.github.io/javascript/05-javascript-funcional.html) pasa a lo que se hace con ellos: transformarlos con funciones.

## Pruébate

### Pruébate

- **¿Por qué `Object.hasOwn(leche, "describir")` da `false` si `leche.describir()` funciona?**
  Respuesta: Porque `describir` no es una propiedad propia de `leche`: está en un prototipo de su cadena (`Perecedero.prototype`). Pedir una propiedad la busca hacia arriba, pero `Object.hasOwn` solo mira el objeto mismo.
- **Si `leche` hereda `describir` de su prototipo y escribes `leche.describir = () => "otro"`, ¿qué cambia?**
  Respuesta: Solo `leche`: la escritura crea una propiedad propia que tapa a la heredada. El prototipo y los demás objetos que cuelgan de él no cambian.
- **¿Qué diferencia hay entre `[[Prototype]]`, `__proto__` y `Funcion.prototype`?**
  Respuesta: `[[Prototype]]` es el enlace interno de cada objeto a su prototipo (se lee con `Object.getPrototypeOf`); `__proto__` es una forma heredada de leerlo; `Funcion.prototype` es una propiedad de las funciones: el objeto que `new Funcion()` usará como prototipo de lo que crea.
- **¿Qué cuatro cosas hace `new Perecedero(...)`?**
  Respuesta: Crea un objeto vacío, lo enlaza con `Perecedero.prototype`, ejecuta la función con `this` apuntando a ese objeto y devuelve el objeto (salvo que la función devuelva otro objeto).
- **¿En qué se diferencia una clase de la función constructora equivalente?**
  Respuesta: En la cadena, en nada: es la misma. Pero los métodos de una clase no son enumerables, la clase lanza `TypeError` si se llama sin `new`, su cuerpo corre en modo estricto, está en zona muerta hasta su declaración y puede tener campos privados con `#`.
- **¿Por qué `{ ...pedido, estado: "cancelado" }` no basta para tener un pedido totalmente independiente del original?**
  Respuesta: Porque la propagación copia solo el primer nivel: `lineas` es un arreglo, y la copia apunta al mismo. Hay que copiar también `lineas` (por ejemplo con `structuredClone`) para que sean independientes.
- **¿Cuándo conviene un `Map` en lugar de un objeto, y qué pasa si pasas un `Map` a `JSON.stringify`?**
  Respuesta: Cuando es un diccionario que crece, con claves de cualquier tipo o sin querer heredar propiedades como `toString`. Un `Map` pasa a JSON como `{}`: hay que convertirlo antes, por ejemplo con `Object.fromEntries(mapa)`.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué son los *getters* y *setters* de un objeto literal (`get precio() { … }`), y en qué casos conviene usarlos?
   Pista: busca «JavaScript getters and setters».
2. ¿Qué es un `Symbol` y por qué se usa como clave de propiedad en protocolos como la iteración (`Symbol.iterator`)?
   Pista: busca «Symbol.iterator».
3. ¿Qué es un `WeakMap` y en qué se diferencia de un `Map`?
   Pista: busca «WeakMap vs Map garbage collection».
4. ¿Qué son los descriptores de propiedad (`Object.defineProperty`, `enumerable`, `writable`)?
   Pista: busca «property descriptors JavaScript».
5. ¿Qué es la «herencia múltiple» y cómo se imita en JavaScript con *mixins*?
   Pista: busca «JavaScript mixins class».

## Para saber más

### Para saber más

- [Herencia y la cadena de prototipos](https://developer.mozilla.org/es/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) · la guía de MDN (MDN Web Docs, la documentación web de Mozilla), con la búsqueda de propiedades y el sombreado, en español
- [Clases](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Classes) · la referencia de MDN con extends, static, getters y campos, en español
- [Elementos privados](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Classes/Private_elements) · la referencia de MDN sobre #, en español
- [Herencia de prototipos](https://es.javascript.info/prototype-inheritance) · el capítulo de javascript.info con ejemplos de [[Prototype]], en español
- [Introducing JSON](https://www.json.org/json-es.html) · la página de JSON, con la gramática completa, en español
