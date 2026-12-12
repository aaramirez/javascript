---
titulo: "Módulos: `import`, `export` y los dos sistemas de Node"
curso: "JavaScript"
posicion: "Capítulo 08 de 10"
url: https://aaramirez.github.io/javascript/08-modulos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Módulos: `import`, `export` y los dos sistemas de Node

*El programa de Tienda Amparo ya no cabe en un solo archivo: la caja, el dinero y el resumen del día piden cada uno el suyo. Este capítulo muestra cómo funciona hoy un módulo de JavaScript: qué esconde y qué muestra, cómo se escribe con `import` y `export` (ES Modules) y con `require` (CommonJS), por qué un valor exportado puede verse «vivo» o copiado según el sistema, y cómo conviven los dos dentro de Node.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/08-modulos.html.

Hasta aquí, los programas del curso traían los datos de la tienda con una línea que no explicamos: `import { PEDIDOS, totalPedido } from "../tienda.mjs"`. Esa línea es el tema de este capítulo. Cuando Tienda Amparo empezó con las cuentas, un archivo bastaba; con los pedidos a domicilio hay un archivo de datos, otro con las reglas de la caja, uno para el dinero en centavos, otro para el resumen del día. Partir el código en archivos es fácil. Lo difícil es decidir qué ve cada archivo de los demás, y eso es lo que resuelve un **módulo**.

## Qué es un módulo

> **Imagínalo así.** Piensa en la cocina de un restaurante con su ventanilla de pase. Dentro hay cuchillos, ollas, recetas y un desorden que solo entienden los cocineros. Afuera, los meseros no ven nada de eso: ven la ventanilla, donde salen los platos que están en la carta. La cocina puede cambiar de proveedor, de receta o de sartén sin que los meseros se enteren, mientras la ventanilla siga entregando lo mismo. Un módulo es esa cocina: tiene su **espacio propio** adentro y una **ventanilla** (su interfaz pública) hacia los demás.

Un **módulo** (*module*) es un archivo de código con dos propiedades. La primera es el **alcance propio** (*module scope*): lo que declaras en él (variables, funciones, constantes) no se mezcla con lo de los demás archivos. Es el alcance de módulo del capítulo 3, un nivel más arriba que el de función. La segunda es la **interfaz pública**: el módulo decide qué nombres ofrece a los demás (*exporta*) y los demás deciden qué nombres traen (*importan*). Todo lo que no exporta queda escondido.

Es lo contrario de cómo empezó la web. En un `<script>` clásico, las funciones y las variables `var` que se declaran a nivel superior se pegan al objeto global (`let` y `const` no, pero comparten el mismo alcance y repetir su nombre es un error), así que dos archivos que definen una función `total` se pisan sin avisar, y para que un archivo use algo de otro hay que confiar en el orden de las etiquetas. Cómo se salió de ese problema (etiquetas ordenadas, funciones que se ejecutan al instante, AMD, un formato de módulos pensado para el navegador) es la historia que cuenta [Aplicaciones web, capítulo 9](https://aaramirez.github.io/aplicaciones-web/09-modulos-y-carga-diferida.html). Este capítulo parte de la respuesta que quedó: los módulos del estándar y los de Node.

Si vienes de Python, la idea es la misma: cada archivo `.py` es un módulo y `import` trae nombres de otro. La diferencia importante es que en Python cualquier nombre de un módulo se puede importar; en JavaScript solo se puede importar lo que el módulo **exportó** a propósito. El guion bajo (`_privado`) sigue siendo solo una convención entre personas; lo que impone el lenguaje es que lo que un módulo no exporta no se puede importar.

*Diagrama: **Un módulo: alcance propio y una ventanilla.** A la izquierda, los scripts clásicos: tres archivos que comparten el mismo alcance global, donde `total` de uno pisa a `total` del otro (las funciones y las `var` se pegan al objeto global; `let` y `const` no, pero chocan igual). A la derecha, tres módulos: cada uno tiene su recuadro con lo que declara (`FACTOR`, `aCentavos`, `sumar`), y una ventanilla con solo lo que exporta (`aCentavos`, `sumar`). `FACTOR` se queda adentro y quien intente importarlo recibe un error. Las flechas de `import` van de un módulo a la ventanilla de otro, nunca a su interior.* ([ver el diagrama](https://aaramirez.github.io/javascript/08-modulos.html#08-diagrama-1))

## ES Modules: `import` y `export`, con nombre y por defecto

Los **módulos de ECMAScript** (*ES Modules*, ESM) son el sistema que entró al estándar en ES2015 (capítulo 1). Se escriben con dos palabras. `export` pone un nombre en la ventanilla; `import` trae nombres de la ventanilla de otro módulo. Así se escribe la pequeña biblioteca de dinero de Tienda Amparo, `dinero.mjs`: trabaja en centavos enteros para no arrastrar errores de coma flotante (capítulo 2).

```
// dinero.mjs
const FACTOR = 100; // privado: no se exporta

export const aCentavos = (usd) => Math.round(usd * FACTOR);
export const deCentavos = (centavos) => centavos / FACTOR;
export const formatear = (usd) => `${usd.toFixed(2)} USD`;
export default function sumar(...montos) {
  return deCentavos(montos.reduce((total, m) => total + aCentavos(m), 0));
}
```

Hay dos clases de exportación. La **exportación con nombre** (*named export*), `export const aCentavos`, puede haber varias por módulo, y quien importa elige cuáles trae con llaves. La **exportación por defecto** (*default export*), `export default`, es una sola por módulo, la «pieza principal», y quien importa la recibe sin llaves y con el nombre que quiera. El archivo que la usa se escribe así:

```
// resumen.mjs
import sumar, { formatear } from "./dinero.mjs";  // por defecto, y una con nombre

export function resumirVentas(totales) {
  const ventas = sumar(...totales);
  return { pedidos: totales.length, ventas, texto: `${totales.length} pedidos entregados, ${formatear(ventas)}` };
}
```

Cinco variantes que se ven todos los días:

- **Cambiar el nombre:** `import { formatear as darFormato } from "./dinero.mjs"`, para evitar un choque de nombres.
- **Traer todo en un objeto:** `import * as dinero from "./dinero.mjs"` y después `dinero.aCentavos(1.1)`. Ese objeto, el **espacio de nombres del módulo** (*module namespace object*), tiene un nombre por cada exportación (y `default` para la de por defecto).
- **Solo ejecutar:** `import "./orden-c.mjs"` no trae nada; sirve para que el archivo corra por su efecto.
- **Re-exportar:** `export { aCentavos, formatear } from "./dinero.mjs"` pone en tu ventanilla nombres de otro módulo, y se usa para armar un archivo de entrada (un `index.mjs`) que reúne varios.
- **Exportar al final:** `export { a, b }` al final del archivo es equivalente a escribir `export` delante de cada declaración, y deja a la vista, en un solo lugar, la ventanilla completa.

¿Con nombre o por defecto? Las de nombre son más seguras: el editor las completa, no se pueden importar con un nombre distinto por accidente, y los empaquetadores (*bundlers*, programas que juntan módulos en un solo archivo para la web) pueden descartar las que nadie usa. La de por defecto es cómoda cuando el módulo es una sola cosa (una clase, una función), pero cada importador la bautiza como quiere, y el mismo módulo puede llamarse de tres maneras en tres archivos. Muchas guías de estilo prefieren solo las de nombre.

Hay tres reglas que distinguen a un ES Module de un script:

1. **Las importaciones son estáticas.** `import` va siempre en el nivel superior del archivo, con un texto literal y no una variable (`import x from "./" + nombre` es un error de sintaxis). Por eso, antes de correr una sola línea, el motor lee todos los `import` y arma el mapa completo de quién depende de quién. El `import()` dinámico (su sección más abajo) cubre el caso en que el nombre se decide mientras corre el programa.
2. **Siempre en modo estricto** (*strict mode*): `this` en el nivel superior vale `undefined`, y asignar a una variable sin declarar es un error.
3. **Quien importa solo lee.** Una importación no es una copia ni una variable propia: es una vista de solo lectura de lo que el módulo exportó (la sección siguiente lo muestra).

¿Cómo sabe el motor que un archivo es un módulo? En el navegador, con `<script type="module" src="principal.js">`. En Node, por la extensión `.mjs`, o por `"type": "module"` en el `package.json` (el archivo de configuración del proyecto, que ve el [capítulo 9](https://aaramirez.github.io/javascript/09-npm.html)); la sección «CommonJS y ES Modules juntos en Node» da todos los casos. Node los carga sin banderas desde las versiones 12.17 y 13.2; hoy es la forma normal de escribir.

## Enlaces vivos, carga en orden y `await` en el nivel superior

Cuando importas `atendidos` de otro módulo, no recibes una copia del número que había en ese momento: recibes un **enlace vivo** (*live binding*) a la variable del módulo que la exportó. Si ese módulo la cambia después, tú ves el valor nuevo. En el proyecto, `contador.mjs` exporta una variable y una función que la sube:

```
// contador.mjs
export let atendidos = 0;
export function atender() {
  atendidos++;
}
```

```
// vivo.mjs (extracto: el archivo del proyecto envuelve la última asignación en un try/catch para imprimir el error)
import { atendidos, atender } from "./contador.mjs";

console.log("al empezar:", atendidos);                       // 0
atender();
atender();
console.log("después de atender 2 pedidos:", atendidos);     // 2: el enlace es vivo
atendidos = 10;                                              // TypeError: solo el módulo dueño puede cambiarla
```

La pizarra de la oficina sirve de imagen: el módulo dueño escribe en la pizarra y todos los que importaron la miran, siempre actualizada; pero ninguno puede borrar y escribir encima, solo leer.

*Diagrama: **Enlace vivo y copia.** A la izquierda, ES Modules: la variable `atendidos` vive en `contador.mjs`; el módulo que importa tiene una flecha que apunta a esa misma casilla. Después de `atender()` dos veces, la casilla vale 2 y quien importa lee 2. A la derecha, CommonJS: `module.exports` se armó con una copia del valor de ese momento (`atendidos: 0`); la variable interna del módulo sube a 2, pero la copia sigue en 0. Para ver el valor de hoy hay que pedirlo con una función (`leer()`), que sí mira la variable interna.* ([ver el diagrama](https://aaramirez.github.io/javascript/08-modulos.html#08-diagrama-4))

**El orden.** ¿Qué pasa cuando varios módulos dependen unos de otros? El motor trabaja en tres fases. Primero **construye el grafo**: busca cada archivo, lo descarga o lo lee y lo analiza, siguiendo los `import` hasta la hoja. Después **enlaza**: reserva las casillas de las variables exportadas y conecta cada `import` con su casilla, sin ejecutar nada. Por último **evalúa**: ejecuta el código de cada módulo, empezando por las hojas, de modo que cada módulo corre después de todos aquellos de los que depende. Cada módulo se evalúa **una sola vez**, aunque lo importen varios. Eso explica el resultado de `orden.mjs`, aunque su `console.log` esté escrito antes que los `import`:

```
// orden.mjs
console.log("orden.mjs: mi primera línea de código");
import "./orden-a.mjs"; // los import se evalúan primero, aunque estén escritos después
import "./orden-b.mjs";
```

El resultado, con `orden-a` y `orden-b` importando ambos a `orden-c`, es `orden-c`, `orden-a`, `orden-b` y, por último, la primera línea de `orden.mjs`.

*Diagrama: **Las tres fases de un grafo de módulos.** Arriba, el grafo de `orden.mjs`: depende de `orden-a` y de `orden-b`, y los dos dependen de `orden-c`. Abajo, las fases: **construir** (se buscan y se analizan los archivos, siguiendo los `import`), **enlazar** (se conectan los nombres importados con las casillas exportadas, sin correr nada) y **evaluar** (se ejecuta cada módulo, de la hoja hacia arriba). Los números ①②③④ marcan el orden de evaluación: `orden-c`, `orden-a`, `orden-b` y `orden.mjs`. `orden-c` corre una sola vez, aunque lo importen dos módulos.* ([ver el diagrama](https://aaramirez.github.io/javascript/08-modulos.html#08-diagrama-3))

**`await` en el nivel superior.** Como un ES Module ya se carga de forma asíncrona, puede usar `await` fuera de una función, algo que ES2022 (la edición de 2022 del estándar del lenguaje) permite (en inglés, *top-level await*). Sirve para esperar algo antes de que el módulo termine de cargar, por ejemplo la lectura de un archivo o una promesa del capítulo 7:

```
// dinamico.mjs (extracto)
const modulo = await import("./resumen.mjs"); // el módulo no termina de cargar hasta que esto se cumple
```

El costo es que los módulos que **dependen** de uno con `await` esperan a que termine, y por eso hay que usarlo con cuidado en los módulos que muchos importan. CommonJS no lo permite: es solo de ES Modules.

### Práctica (en el navegador): Mira un enlace vivo en la consola del navegador

Vas a crear un módulo en el momento, dentro de la consola, y ver que lo que importas no es una copia. Abre la consola de las herramientas de desarrollo (F12 o Ctrl+Mayús+J en Chrome y Edge, Cmd+Opción+J en macOS, Ctrl+Mayús+K en Firefox) en una pestaña cualquiera o en `about:blank`. La consola acepta `await` directamente. Pega, una por una:

```
const m = await import("data:text/javascript,export let atendidos = 0; export function atender() { atendidos++; }");
```

```
m.atendidos
```

```
m.atender(); m.atender(); m.atendidos
```

```
m.atendidos = 10; m.atendidos
```

```
(() => { "use strict"; m.atendidos = 10; })()
```

1. Después de la primera línea, escribe `m` y míralo: es el espacio de nombres del módulo, con `atendidos` y `atender`.
2. Lee el valor de `m.atendidos` antes y después de llamar a `atender()` dos veces.
3. Intenta asignar a `m.atendidos` desde afuera, primero tal cual y después dentro de una función en modo estricto (las dos últimas líneas).
4. Copia el valor en una variable normal: `let copia = m.atendidos; m.atender(); [copia, m.atendidos]`.

**Qué observar:** `m.atendidos` vale 0 y después de dos llamadas vale 2: el espacio de nombres refleja la variable viva del módulo. La asignación `m.atendidos = 10` no hace nada y no avisa (la consola no está en modo estricto): `m.atendidos` sigue valiendo 2. La versión estricta, que es como se comporta siempre el código de un módulo, falla con un `TypeError` (el texto exacto cambia entre navegadores): desde afuera, solo se lee. En el paso 4, `copia` se queda con el valor de ese instante y `m.atendidos` sigue avanzando (`[2, 3]`): lo único «vivo» es la importación, no el número que guardaste en otra variable.

### Práctica (en la terminal): Enlaces vivos y orden de evaluación con Node

Vas a correr los mismos experimentos con ES Modules y con CommonJS y comparar. Necesitas Node 22 o más nuevo y el proyecto `tienda-js` (se descarga de [tienda-js.zip](https://aaramirez.github.io/javascript/tienda-js.zip); no hace falta `npm install`). Desde la carpeta `tienda-js`:

```
node cap08-modulos/vivo.mjs
node cap08-modulos/vivo.cjs
node cap08-modulos/orden.mjs
node cap08-modulos/orden.cjs
```

1. Compara `vivo.mjs` con `vivo.cjs`: lee las líneas «después de atender 2 pedidos».
2. Abre `cap08-modulos/contador.cjs` y mira por qué `module.exports = { atendidos, atender, leer }` no ve los cambios.
3. Compara `orden.mjs` con `orden.cjs`: ¿en qué lugar sale la primera línea del archivo principal?
4. En `orden-b.mjs` agrega, antes del `console.log`, la línea `console.log(" orden-b mira")` y vuelve a correr `orden.mjs`. Al terminar, deshaz el cambio.

**Qué observar:** `vivo.mjs` imprime 0 y 2 (el enlace es vivo) y `asignar desde afuera: TypeError`; `vivo.cjs` imprime 0, 0, 0 y 2: ni la desestructuración ni `contador.atendidos` se enteran, y solo `leer()`, que mira la variable interna, da 2. En `orden.mjs` salen primero `orden-c`, `orden-a` y `orden-b`, y al final la primera línea del archivo principal, aunque esté escrita arriba. En `orden.cjs` sale primero la línea del principal, y después `orden-c`, `orden-a` y `orden-b`: cada `require` corre en el momento en que el programa llega a su línea. En el paso 4, `orden-b mira` sale entre `evalúa orden-a.mjs` y `evalúa orden-b.mjs`, es decir, justo antes de la línea que sigue en el propio `orden-b`.

## CommonJS: `require` y `module.exports`

Antes de que el estándar tuviera módulos, el JavaScript de los servidores necesitaba uno ya. En enero de 2009, Kevin Dangoor, ingeniero de Mozilla, propuso en un artículo que la comunidad escribiera las interfaces comunes que le faltaban al JavaScript fuera del navegador, y creó el grupo que primero se llamó ServerJS y después **CommonJS**. Node.js, que nació ese mismo año, adoptó su sistema de módulos, y por eso los programas de Node (y casi todo el ecosistema de npm del capítulo 9) se escribieron durante más de una década así.

En **CommonJS** (CJS), un archivo pide a otro con la función `require` y publica lo suyo asignando a `module.exports`. La misma biblioteca de dinero, `dinero.cjs`:

```
// dinero.cjs
const FACTOR = 100;
const aCentavos = (usd) => Math.round(usd * FACTOR);
const deCentavos = (centavos) => centavos / FACTOR;
const formatear = (usd) => `${usd.toFixed(2)} USD`;
function sumar(...montos) {
  return deCentavos(montos.reduce((total, m) => total + aCentavos(m), 0));
}

module.exports = { aCentavos, deCentavos, formatear, sumar };
```

```
// resumen.cjs
const { sumar, formatear } = require("./dinero.cjs");

function resumirVentas(totales) {
  const ventas = sumar(...totales);
  return { pedidos: totales.length, ventas, texto: `${totales.length} pedidos entregados, ${formatear(ventas)}` };
}

module.exports = { resumirVentas };
```

Detrás de `require` no hay sintaxis nueva: es una función. Node envuelve cada archivo CommonJS en una función que recibe `exports`, `require`, `module`, `__filename` y `__dirname`; por eso esos nombres existen en el archivo sin que los declares, y por eso lo que declaras no se escapa al global. De esa manera, y con las reglas de alcance del capítulo 3, el módulo tiene su espacio propio. Lo que cambia respecto a ES Modules es **cuándo y cómo** funciona:

- **`require` corre cuando el programa llega a esa línea.** Puede estar dentro de un `if`, de una función, o armarse con una variable. No hay un mapa previo del grafo: se descubre mientras corre el programa. Es más flexible y menos analizable (un empaquetador no siempre puede saber qué se usa).
- **Es síncrono.** `require` espera a que el archivo se lea, se ejecute y devuelva. Por eso no hay `await` de nivel superior en CommonJS, y por eso no sirve para la web, donde un módulo hay que descargarlo.
- **Se evalúa una sola vez y se guarda en caché** (una memoria donde queda lo ya cargado, para no repetir el trabajo). El segundo `require` del mismo archivo devuelve el mismo `module.exports` sin ejecutarlo otra vez (el `orden-b.cjs` lo muestra).
- **Lo que se exporta es el objeto `module.exports`, y el importador recibe ese objeto**, con los valores que tenía cuando el módulo terminó de cargar. Si exportas un número (`{ atendidos }`), exportas una copia del número en ese momento: es lo que mostró el `contador.cjs`.
- **`exports` y `module.exports`** empiezan siendo el mismo objeto, y por eso `exports.sumar = sumar` también sirve. Pero `exports = { … }` no funciona, porque solo cambia la variable local, y lo que se entrega es siempre `module.exports`.

*Diagrama: **Los dos sistemas, lado a lado.** Una tabla con las diferencias que importan. **Sintaxis:** `import` y `export` frente a `require` y `module.exports`. **Cuándo se resuelve:** ESM, antes de ejecutar, con el grafo completo; CJS, mientras corre cada `require`. **Qué se importa:** ESM, un enlace vivo de solo lectura; CJS, el objeto de `module.exports`, con valores copiados. **Carga:** ESM, asíncrona y válida en la web; CJS, síncrona, pensada para Node. **`await` de nivel superior:** solo ESM. **Extensión en Node:** `.mjs` frente a `.cjs`. **Modo estricto:** siempre en ESM; opcional en CJS.* ([ver el diagrama](https://aaramirez.github.io/javascript/08-modulos.html#08-diagrama-2))

> **Laboratorio interactivo: La misma biblioteca en cada formato, con su grafo**
>
> Elige el formato (ES Modules con nombre, ES Modules con valor por defecto o CommonJS) y pulsa «Ejecutar». El laboratorio carga de verdad cuatro módulos (la tienda, el dinero, el resumen y el programa principal) con el formato que elegiste, dibuja el grafo de quién depende de quién y, con los botones Paso e Iniciar, enciende cada módulo en el orden en que realmente se evaluó. Mira el orden y el resultado: cambia el formato, no el trabajo.
>
> Los cuatro módulos se cargan de verdad en tu navegador: los de ES Modules como módulos reales (con direcciones `blob:`) y los de CommonJS con un `require` mínimo que ejecuta el mismo texto. Cada módulo lleva, antes de su primera línea, una línea invisible que anota cuándo empieza a evaluarse y, en la tienda, trae los datos de `tienda.mjs`.
>
> Se usa en la página: https://aaramirez.github.io/javascript/08-modulos.html#08-lab-1

> **Laboratorio interactivo: Enlaces vivos: quién ve el cambio**
>
> Elige cómo se exporta un contador (ES Modules o CommonJS) y cómo lo lee quien importa (por su nombre, por una propiedad o con una función), y pulsa «Atender un pedido» varias veces. El laboratorio ejecuta de verdad un módulo real en cada formato: mira qué valor ve el importador y qué valor tiene la variable dentro del módulo.
>
> El módulo del contador se carga de verdad: el de ES Modules como un módulo real (dirección `blob:`) y el de CommonJS con un `require` mínimo que ejecuta el mismo texto. El importador es un segundo módulo que lee el contador de la manera que elijas.
>
> Se usa en la página: https://aaramirez.github.io/javascript/08-modulos.html#08-lab-2

## `import()` dinámico

Las importaciones estáticas tienen un límite: el nombre del archivo no puede decidirse mientras corre el programa, y siempre se cargan todas al principio. Para los casos en que eso estorba (cargar solo lo que se necesita, o elegir el módulo según una opción) existe **`import()`**, una expresión que se parece a una función y funciona en cualquier parte del programa. Recibe el nombre del módulo como un texto, que puede armarse con variables, y **devuelve una promesa** (capítulo 7) que se cumple con el espacio de nombres del módulo. Llegó en ES2020 (la edición de 2020 del estándar).

```
// dinamico.mjs (extracto: en el archivo del proyecto, `totales` se calcula antes con los pedidos entregados)
const formato = process.argv[2] ?? "mjs";                 // "mjs" o "cjs"
const modulo = await import(`./resumen.${formato}`);       // el nombre se arma al correr
console.log(modulo.resumirVentas(totales).texto);
```

Dos usos son los más frecuentes. El primero es la **carga diferida** (*lazy loading*): una aplicación web no descarga el código del tablero de reparto hasta que alguien abre esa pantalla, y así la primera carga es más corta (cómo se divide una aplicación en trozos está en [Aplicaciones web, capítulo 9](https://aaramirez.github.io/aplicaciones-web/09-modulos-y-carga-diferida.html)). El segundo es **elegir según el entorno**: cargar una implementación u otra según el sistema, o una biblioteca opcional que solo se necesita si el usuario pide cierta función.

`import()` tiene otra virtud: funciona igual en ES Modules **y en CommonJS**, y es la forma de cargar un ES Module desde un archivo CommonJS en cualquier versión de Node. Como devuelve una promesa, en CommonJS (sin `await` de nivel superior) se usa con `.then()` o dentro de una función `async`, como hace `principal.cjs`.

## CommonJS y ES Modules juntos en Node

Hoy conviven los dos sistemas en el mismo proyecto de Node, y la pregunta es qué hace Node con cada archivo y cómo se llaman entre sí. Primero, **cómo decide cuál es cuál**. Node tiene reglas, en este orden:

1. La extensión **`.mjs`** es siempre ES Module y **`.cjs`**, siempre CommonJS.
2. Para un archivo **`.js`**, mira el `package.json` más cercano: `"type": "module"` lo vuelve ES Module y `"type": "commonjs"`, CommonJS. Si no hay campo `type`, no hay marca explícita y se pasa a la regla 3. El proyecto `tienda-js` tiene `"type": "module"`, y por eso sus `.mjs` podrían llamarse también `.js`.
3. Sin `type`, Node mira la sintaxis: si el código usa algo que solo existe en ES Modules (`import`, `export`, `import.meta` o `await` de nivel superior), las versiones recientes de Node (a partir de la 22.7) lo tratan como ES Module; si no, como CommonJS. A esto se le llama **detección de sintaxis** (*syntax detection*).

*Diagrama: **¿ES Module o CommonJS? Cómo decide Node y quién puede cargar a quién.** Arriba, el árbol de decisión: `.mjs` es ESM; `.cjs` es CJS; para `.js` se mira `"type"` en el `package.json` más cercano (`"module"` es ESM; `"commonjs"` es CJS) y, si no hay `type`, la detección de sintaxis. Abajo, la tabla de quién carga a quién: ESM a ESM con `import`; ESM a CJS con `import` (el valor por defecto es `module.exports`); CJS a CJS con `require`; CJS a ESM con `import()` (siempre) o con `require()` desde Node 22.12 si el módulo no usa `await` de nivel superior.* ([ver el diagrama](https://aaramirez.github.io/javascript/08-modulos.html#08-diagrama-5))

Ahora, **cómo se llaman**. Las dos direcciones no son simétricas:

- **ES Module que importa CommonJS: funciona siempre.** El valor por defecto es todo `module.exports`: `import resumen from "./resumen.cjs"`. Node además intenta detectar los nombres que asigna `module.exports` y los deja importar con llaves (`import { resumirVentas } from "./resumen.cjs"`), pero esa detección es un análisis del texto y no siempre acierta; el valor por defecto es el camino seguro. `interop.mjs` prueba los tres.
- **CommonJS que carga un ES Module: es lo difícil.** Un `require` es síncrono y un ES Module puede tener `await` de nivel superior, así que durante años `require("./tienda.mjs")` terminó con el error `ERR_REQUIRE_ESM`, y lo único posible era `import()`, que es asíncrono. Desde **Node 22.12 y 20.19**, `require()` ya puede cargar un ES Module, siempre que no use `await` de nivel superior (ni él ni los módulos que importa); si lo usa, falla con `ERR_REQUIRE_ASYNC_MODULE` y queda `import()`. Lo que devuelve `require()` es el espacio de nombres del módulo, con `default` si lo exportó. `interop.cjs` lo muestra.
- **Lo que un ES Module no tiene:** `require`, `module`, `exports`, `__filename` ni `__dirname` (son parte del envoltorio de CommonJS). Para la ruta del archivo hay `import.meta.filename` y `import.meta.dirname` (Node 20.11 en adelante) o `import.meta.url`, y para usar `require` desde un ES Module existe `createRequire` en `node:module`.

Esto tiene consecuencias para quien publica una biblioteca: si la escribe en ES Modules, los proyectos CommonJS no podían cargarla con `require` hasta hace poco; si la escribe en CommonJS, los ES Modules la importan sin problema. De ahí que muchos paquetes se publiquen en los dos formatos (*dual packages*) con el campo `exports` del `package.json`, que el [capítulo 9](https://aaramirez.github.io/javascript/09-npm.html) explica.

### Práctica (en la terminal): Un sistema cargando al otro

Vas a hacer que cada sistema cargue al otro y a elegir un módulo con `import()`. Desde la carpeta `tienda-js`:

```
node cap08-modulos/principal.mjs
node cap08-modulos/principal.cjs
node cap08-modulos/dinamico.mjs
node cap08-modulos/dinamico.mjs cjs
node cap08-modulos/interop.mjs
node cap08-modulos/interop.cjs
```

1. Corre los dos `principal`: deben imprimir lo mismo. Abre `principal.cjs` y busca por qué trae la tienda con `import()` y no con `require`.
2. Corre `dinamico.mjs` con `mjs` y con `cjs`: el programa carga un módulo distinto, y la salida es la misma.
3. Corre `interop.mjs` y mira las tres formas de importar el mismo CommonJS.
4. Corre `interop.cjs`, que carga la tienda (un ES Module) con `require` y con `import()`. Averigua tu versión de Node con `node --version`. En la 22.12 puede salir antes un aviso `ExperimentalWarning` sobre `require(esm)`; desde la 22.13 ya no.
5. Prueba en una carpeta aparte: crea `a.mjs` con `console.log(typeof require)` y `b.cjs` con lo mismo, y corre los dos.

**Qué observar:** los dos `principal` imprimen `4 pedidos entregados, 60.89 USD`: el resultado es el mismo con cualquier sistema. `dinamico.mjs` imprime primero `cargando resumen.mjs con import()...` (o `.cjs`) y después la misma línea de resumen. En `interop.mjs`, `default es module.exports: [ 'resumirVentas' ]` muestra que lo importado por defecto es el objeto entero; `el nombre importado es la misma función: true` confirma que el nombre con llaves y la propiedad son lo mismo, y `3.3 3.3` muestra que `sumar(1.1, 2.2)` da 3,3 limpio gracias a los centavos. En `interop.cjs`, con Node 22.12 o más nuevo, `require(esm)` funciona (`function 6 pedidos`) y `import()` entrega el mismo módulo, no otra copia (`true`); con una versión más vieja, el `require` falla con `ERR_REQUIRE_ESM`. En el paso 5, `a.mjs` imprime `undefined` y `b.cjs`, `function`: un ES Module no trae `require`.

> **Un caso real.** Una de las bibliotecas de Node más conocidas para poner colores en la terminal, `chalk`, publicó en noviembre de 2021 su versión 5, que pasó a ser solo ES Modules (`"type": "module"` en su `package.json`). Hasta la versión 4, un programa en CommonJS la traía con `require("chalk")`; con la 5, ese `require` empezó a fallar con `ERR_REQUIRE_ESM`, y quien no quería cambiar a ES Modules ni pasar a `import()` tuvo que quedarse en la versión 4. Fue una de las muestras más visibles de la mudanza lenta de CommonJS a ES Modules en el ecosistema, y una razón por la que Node terminó dejando que `require()` cargue ES Modules sin `await` de nivel superior. La lección para quien escribe una biblioteca es la de este capítulo: elegir el formato es parte de la interfaz pública, porque decide quién puede usarla sin cambiar su código.

## Lo que te llevas

**Cada módulo exporta poco y esconde el resto.** El problema era partir el programa de Tienda Amparo en archivos sin que los nombres se pisaran ni todo dependiera de todo. Un módulo lo resuelve con un alcance propio y una ventanilla: lo que no se exporta no existe para los demás, y por eso se puede cambiar por dentro sin romper a nadie. ES Modules, el sistema del estándar, resuelve el grafo antes de correr (por eso `import` es estático), da enlaces vivos de solo lectura y permite `await` de nivel superior. CommonJS, el de Node desde 2009, resuelve cada `require` al llegar a su línea, es síncrono y entrega una copia de los valores de `module.exports`. `import()` carga un módulo cuando haga falta, devuelve una promesa y sirve en los dos. Node decide el sistema por la extensión, el `package.json` o la sintaxis; ES Modules importan CommonJS sin problema, y CommonJS carga ES Modules con `import()` (o con `require()` desde Node 22.12, si no hay `await` de nivel superior). En el [capítulo 9](https://aaramirez.github.io/javascript/09-npm.html), esos módulos se empaquetan, se publican y se instalan con npm.

## Pruébate

### Pruébate

- **¿Qué dos cosas tiene un módulo que no tiene un `<script>` clásico?**
  Respuesta: Un alcance propio (lo que declara no se pega al global ni se mezcla con otros archivos) y una interfaz pública: solo se puede importar lo que el módulo exportó.
- **¿Por qué `import x from "./" + nombre` es un error de sintaxis en ES Modules y qué se usa en su lugar?**
  Respuesta: Porque las importaciones son estáticas: el motor lee todos los `import` antes de ejecutar para armar el grafo, y eso exige un texto literal. Para decidir el nombre mientras corre el programa se usa `import()`, que devuelve una promesa.
- **En `orden.mjs`, el `console.log` está escrito antes que los `import`. ¿Por qué sale al final?**
  Respuesta: Porque el motor primero construye el grafo, luego enlaza y después evalúa cada módulo de la hoja hacia arriba: `orden-c`, `orden-a`, `orden-b` y, al final, el código del archivo principal.
- **¿Qué valor ve el importador de `atendidos` después de llamar dos veces a `atender()`, en ES Modules y en CommonJS con `module.exports = { atendidos, atender }`?**
  Respuesta: En ES Modules ve 2, porque el enlace es vivo. En CommonJS ve 0, porque `module.exports` guardó una copia del valor cuando se armó; para ver el valor de hoy hay que pedirlo con una función.
- **¿Por qué CommonJS no puede tener `await` de nivel superior?**
  Respuesta: Porque `require` es síncrono: espera a que el módulo termine de ejecutarse y devuelve su resultado en el momento. Un `await` obligaría a esperar una promesa, y un módulo CommonJS no tiene un modo de entregar su resultado más tarde.
- **¿Cómo carga un archivo CommonJS un ES Module en una versión de Node anterior a la 22.12?**
  Respuesta: Con `import()`, que devuelve una promesa que se cumple con el espacio de nombres del módulo. El `require()` de un ES Module fallaba con `ERR_REQUIRE_ESM`.
- **¿Cómo decide Node si un archivo `.js` es ES Module o CommonJS?**
  Respuesta: Mira el campo `"type"` del `package.json` más cercano: `"module"` es ES Module y `"commonjs"` es CommonJS. Si no hay campo y el código usa sintaxis solo de ES Modules (`import`, `export`), las versiones recientes lo tratan como ES Module.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo marcan los empaquetadores el código sin efectos secundarios para poder descartarlo, y qué hace el campo `sideEffects` del `package.json`?
   Pista: busca «sideEffects package.json webpack».
2. ¿Qué es un *import map* y qué problema resuelve en el navegador?
   Pista: busca «import maps MDN».
3. ¿Qué pasa cuando dos módulos se importan entre sí (una dependencia circular) y por qué puede dar `undefined` o un error de zona muerta?
   Pista: busca «ES modules circular dependency temporal dead zone».
4. ¿Qué hace la sintaxis `import datos from "./pedidos.json" with { type: "json" }` y para qué sirven los atributos de importación?
   Pista: busca «import attributes JSON modules».
5. ¿Qué es el riesgo de los paquetes duales (*dual package hazard*) y cómo lo evitan los autores de bibliotecas?
   Pista: busca «dual package hazard Node.js».

## Para saber más

### Para saber más

- [Módulos de JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Modules) · la guía de MDN con import, export, valores por defecto y módulos en el navegador, en español
- [import](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/import) · la referencia de MDN de la sentencia import, en español
- [export](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/export) · la referencia de MDN de la sentencia export, en español
- [import()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/import) · la referencia de MDN de import() dinámico, en inglés
- [Modules: ECMAScript modules](https://nodejs.org/api/esm.html) · la documentación de Node sobre ES Modules, la interoperabilidad y los enlaces, en inglés
- [Modules: CommonJS modules](https://nodejs.org/api/modules.html) · la documentación de Node sobre require, module.exports, la caché y require() de ES Modules, en inglés
- [Modules: packages](https://nodejs.org/api/packages.html) · cómo decide Node qué sistema usa cada archivo: type, exports y la detección de sintaxis, en inglés
- [What Server Side JavaScript needs](https://www.blueskyonmars.com/2009/01/29/what-server-side-javascript-needs/) · el artículo de Kevin Dangoor de enero de 2009 que dio origen a ServerJS y CommonJS, en inglés
- [Pure ESM package](https://gist.github.com/sindresorhus/a39789f98801d908bbc7ff3ecc99d99c) · la guía del autor de chalk sobre pasar un paquete solo a ES Modules, con lo que implica para quienes usan require, en inglés
- [La historia de los módulos en Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/09-modulos-y-carga-diferida.html) · de las etiquetas <script> a AMD y la carga diferida
