---
titulo: "Historia: de Netscape a las versiones anuales"
curso: "JavaScript"
posicion: "Capítulo 01 de 10"
url: https://aaramirez.github.io/javascript/01-historia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Historia: de Netscape a las versiones anuales

*JavaScript se escribió en pocas semanas, en 1995, para animar páginas en un navegador, y treinta años después sigue siendo el mismo lenguaje con capas nuevas encima. Este capítulo cuenta de dónde salió, por qué se llama así sin ser Java, quién decide qué se le agrega y por qué un programa de 1999 todavía corre en un motor de 2026. Lo vas a comprobar con las ventas del día de Tienda Amparo, escritas de las dos maneras.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/01-historia.html.

Tienda Amparo ya recibe pedidos a domicilio y los vas a procesar en JavaScript a lo largo de este curso. Antes de tocar un solo pedido conviene saber qué lenguaje es este, porque el código que vas a encontrar en el mundo real mezcla treinta años de maneras de escribirlo: un archivo de 2012 con `var` y `function` junto a otro de 2026 con flechas y `?.`. Para cerrar el capítulo escribirás las ventas del día de los pedidos del sábado (60,89 USD) de las dos maneras, y las dos darán lo mismo.

## Netscape, Brendan Eich y un lenguaje hecho en diez días (1995)

En 1995 la web eran páginas estáticas: un texto, una imagen, un enlace. Quien quería que algo reaccionara (validar un formulario antes de enviarlo, cambiar una imagen al pasar el ratón) no tenía cómo hacerlo en el navegador. **Netscape** (la empresa de Netscape Navigator, el navegador más usado de la época) decidió agregarle un lenguaje de programación a Navigator, y siguió dos caminos a la vez: asociarse con Sun Microsystems para incluir Java, y contratar a **Brendan Eich** para llevar un lenguaje más pequeño al navegador. Eich cuenta en su propio blog que lo reclutaron con la promesa de «hacer Scheme en el navegador», un lenguaje elegante de la familia de Lisp. La dirección de ingeniería decidió otra cosa: el lenguaje nuevo tenía que parecerse a Java, lo que descartó a Scheme, Perl, Python y Tcl.

> **Imagínalo así.** Piensa en una tienda de barrio que ya tiene un camión grande para las entregas (Java: potente, pesado, para quienes arman componentes) y necesita además una bicicleta para los mandados chicos de todos los días (un lenguaje liviano que cualquiera pueda usar, escrito directamente dentro de la página). Netscape quiso las dos cosas. JavaScript fue la bicicleta: no estaba hecha para competir con el camión, sino para que hasta quien no es programador de oficio pudiera mover algo en una página.

Eich armó un prototipo llamado **Mocha** entre principios y mediados de mayo de 1995, con Navigator 2.0 todavía en desarrollo. La frase «en diez días» es la que se repite en la historia del lenguaje; lo que consta por escrito en su relato es un prototipo hecho entre principios y mediados de mayo de 1995, a toda prisa; los «diez días» son el relato popular. De esa prisa quedaron rarezas que este curso va a explicar en lugar de esconder. También quedó una mezcla de ingredientes bastante distinta de la de otros lenguajes: sintaxis de aspecto Java (llaves, `if`, `for`), funciones como valores, que son lo mejor de Scheme, y objetos basados en prototipos, que vienen de otro lenguaje llamado Self. Eich cuenta que eligió como ingredientes principales «funciones de primera clase al estilo Scheme y prototipos al estilo Self» (traducción libre). Los capítulos [3](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html) y [4](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html) de este curso son exactamente sobre esas dos ideas.

*Diagrama: **Treinta años de JavaScript en una línea.** Cada punto es un hito: 1995 el lenguaje con tres nombres, 1996 la versión de Microsoft, 1997 la primera edición del estándar, 1999 ES3, 2008 el abandono de ES4, 2009 ES5, 2015 ES2015 y desde 2016 una edición por año hasta ES2026. Las etiquetas «ES» abrevian ECMAScript, el estándar que la sección 3 presenta: ES3 es su tercera edición. Los puntos no están a escala (el laboratorio 1 de este capítulo sí lo está): de 1999 a 2009 pasaron diez años sin una edición nueva, y de 2015 en adelante hay una cada año.* ([ver el diagrama](https://aaramirez.github.io/javascript/01-historia.html#01-diagrama-1))

## Por qué se llama JavaScript sin tener que ver con Java

El lenguaje nació con otro nombre. Primero fue Mocha, después **LiveScript** (así se llamó cuando salió en septiembre de 1995, en una versión beta de Navigator 2.0) y en diciembre de 1995 Netscape y Sun anunciaron que pasaba a llamarse **JavaScript**. El cambio fue una decisión de mercadotecnia: Java era la novedad de moda y poner «Java» en el nombre ayudaba a vender el lenguaje nuevo. En su relato, Eich presenta el lenguaje como el «compañero» (*companion*) de Java en la estrategia de Netscape y Sun: el nombre servía para vender esa pareja.

Por eso el nombre confunde tanto. JavaScript y Java son lenguajes distintos, con otro diseño, otro modelo de objetos y otros usos; comparten la mitad de un nombre y algo de la apariencia de las llaves. La relación es la de «pan» y «panadería»: se parecen en la palabra, no en lo que son. Hoy «JavaScript» es además una marca registrada (la heredó Oracle cuando compró Sun), y por eso el documento oficial no lo usa: se llama ECMAScript, como verás en la sección siguiente.

*Diagrama: **Los nombres del lenguaje.** Arriba a la izquierda, la cadena de nombres en Netscape (Mocha, LiveScript, JavaScript) con el mes de cada uno. A su derecha, JScript, la versión de Microsoft para Internet Explorer 3 (1996). Abajo, ECMAScript, la especificación que las dos implementan. A la derecha, Java (Sun), otro lenguaje que solo comparte el nombre: la línea punteada dice «no hay relación técnica».* ([ver el diagrama](https://aaramirez.github.io/javascript/01-historia.html#01-diagrama-2))

## ECMAScript: el estándar y el comité TC39

Un lenguaje que tiene dos dueños con dos versiones distintas (la de Netscape y la de Microsoft, que ya verás) es un problema para quien escribe páginas. En noviembre de 1996 Netscape entregó el lenguaje a **Ecma International** (una organización internacional de estándares con sede en Ginebra) para que saliera una especificación común. El resultado fue un documento llamado **ECMA-262**, cuya primera edición se publicó en junio de 1997.

Ese documento es el **estándar** (*standard*) del lenguaje, y se llama **ECMAScript**. Una **especificación** (*specification*) dice con precisión cómo se comporta cada operador y cada función, pero no trae programas: quien quiere que su navegador ejecute JavaScript escribe un **motor** (*engine*) que cumple la especificación. Cualquier motor que la cumpla ejecuta cualquier programa conforme.

> **Imagínalo así.** Una receta de cocina escrita con precisión (cantidades, tiempos, orden) se puede preparar en cualquier cocina. ECMAScript es la receta; V8, SpiderMonkey y JavaScriptCore son tres cocinas distintas que la preparan. Si la receta dice «hierve diez minutos» y una cocina hierve ocho, ese plato sale distinto y alguien tiene que arreglar la cocina o la receta.

El grupo que mantiene la receta es el **comité técnico 39** de Ecma, **TC39** (*Technical Committee 39*). Lo forman personas de empresas que hacen navegadores y motores (Google, Mozilla, Apple, Microsoft y otras) y de otras empresas que usan el lenguaje, y decide por consenso. En la sección 7 verás cómo trabaja. La edición vigente al escribir este curso (diciembre de 2026) es **ECMAScript 2026**, la edición número 17, publicada en junio de 2026 por Ecma.

Una nota sobre los nombres de las ediciones, porque confunden. Hasta la quinta se llamaron por número: la primera (junio de 1997), la segunda (agosto de 1998, un ajuste editorial), la tercera (diciembre de 1999) y la quinta (diciembre de 2009). **No existe una cuarta edición**: Ecma reservó el número y nunca publicó nada con él, y en la sección 5 verás por qué. Desde la sexta, publicada en 2015, el nombre es el año: **ES2015**, **ES2016**, y así hasta ES2026. Por eso «ES6» y «ES2015» son lo mismo, y verás los dos nombres en la red.

## La guerra de navegadores y JScript (el DOM de esa época está en Aplicaciones web)

Microsoft sacó Internet Explorer en 1995, y en 1996, con Internet Explorer 3, incluyó su propia implementación del lenguaje, llamada **JScript**. Era parecida a la de Netscape, pero no igual: cada navegador tenía rarezas, funciones propias y errores distintos. Esos años se conocen como la **guerra de navegadores** (*browser wars*). Para un desarrollador significó escribir cada cosa dos veces, y las páginas de la época solían decir «optimizado para Netscape» u «optimizado para Internet Explorer». La historia de qué hacía cada navegador con el árbol de la página (el **DOM**, *Document Object Model*) está en el curso de [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/04-llega-javascript.html), y aquí solo importa lo que enseñó: **un lenguaje con varias implementaciones necesita un estándar que todas respeten**.

ECMAScript existe por esa razón. El nombre mismo fue un compromiso: no era «JavaScript», que era de Netscape, ni «JScript», que era de Microsoft. El estándar resolvió el problema del lenguaje, pero no el de las **API** (*Application Programming Interface*, interfaz de programación) de cada navegador, como el DOM, que no es parte de ECMAScript, que tardó muchos años más en ordenarse. Esa diferencia, el lenguaje por un lado y lo que lo rodea por otro, es la que verás otra vez en el [capítulo 10](https://aaramirez.github.io/javascript/10-node.html) con Node.

## ES4, el estándar que nunca salió, y ES5 (2009)

Después de la tercera edición (1999) el lenguaje estuvo quieto diez años. Durante ese tiempo el comité trabajó en una cuarta edición, **ES4**, muy ambiciosa: clases, módulos, tipos opcionales y mucho más, casi un lenguaje nuevo. Se abandonó en 2008, por desacuerdos sobre la complejidad que traía. Un grupo prefería una actualización modesta de ES3 y el otro un salto grande; ganó la prudencia. Lo modesto se publicó como **ES5** en diciembre de 2009, y las ideas de ES4 que valían la pena se retomaron en un proyecto con el nombre de **Harmony** («armonía», por la reconciliación), que terminó en ES2015.

*Diagrama: **El camino de ES3 a ES2015.** De ES3 (diciembre de 1999) salen dos ramas. Arriba, ES4, el camino ambicioso: abandonado en 2008, marcado con una cruz. Abajo, una actualización modesta que se publicó como ES5 en diciembre de 2009. Una línea punteada lleva lo que sobrevivió de ES4 a Harmony, el proyecto que reúne las dos ramas y desemboca en ES2015, publicada en junio de 2015.* ([ver el diagrama](https://aaramirez.github.io/javascript/01-historia.html#01-diagrama-3))

ES5 no trajo sintaxis nueva espectacular: trajo arreglos útiles. El más importante es el **modo estricto** (*strict mode*), que se activa con la línea `"use strict"` y convierte varios errores silenciosos (asignar a una variable que nunca declaraste, por ejemplo) en errores que sí se ven. También agregó `JSON.parse` y `JSON.stringify` (**JSON**, *JavaScript Object Notation*, es un formato de texto para intercambiar datos), y los métodos de arreglos que usarás todo el curso: `forEach`, `map`, `filter` y `reduce`. Con ES5 escrito así, la lista de nombres baratos de la tienda se ve como esta, y es la forma en que se escribía JavaScript de 2009 a 2015:

```
"use strict";
var baratos = PRODUCTOS.filter(function (p) {
  return p.precio < 1;
}).map(function (p) {
  return p.nombre;
});
// ["Pan", "Jabón"]
```

## ES2015: la gran actualización (`let`, `const`, clases, flechas, módulos, promesas)

ES2015 (publicada en junio de 2015, muchas veces llamada ES6) es el cambio más grande de la historia del lenguaje. Agregó **`let`** y **`const`** para declarar variables (el [capítulo 2](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html) explica por qué reemplazan a `var`), las **funciones flecha** (*arrow functions*, `=>`), las **clases** (*classes*), las plantillas de texto con comillas invertidas, la **desestructuración** (*destructuring*), los parámetros por defecto, los **módulos** (*modules*) con `import` y `export`, las **promesas** (*promises*), `Map` y `Set`, y los símbolos. Casi todo lo que hoy se considera «JavaScript moderno» empezó aquí. La misma lista de nombres baratos, en ES2015:

```
const baratos = PRODUCTOS.filter(({ precio }) => precio < 1)
                         .map(({ nombre }) => nombre);
// ["Pan", "Jabón"]
```

Mucho menos ruido, y el mismo resultado. Fíjate en lo que **no** pasó: el código de ES5 de arriba siguió funcionando exactamente igual. ES2015 sumó formas nuevas sin quitar ninguna vieja, y esa decisión es el patrón del capítulo: la web tiene millones de páginas escritas hace años que nadie va a reescribir, y un motor nuevo que las rompiera sería un motor que nadie usa.

> **Laboratorio interactivo: El mismo fragmento en ES5 y en JavaScript actual, lado a lado**
>
> Elige una tarea de la tienda (las ventas del día, los pedidos por estado o la búsqueda de un pedido que no existe) y mira las dos versiones. Con los botones de motor, elige en qué edición correría: la tabla dice qué rasgo bloquea cada versión y si falla con un error de sintaxis (el programa ni arranca) o de método (falla al llegar a esa línea). Con «Ejecutar» corres las dos de verdad en tu navegador y compruebas que dan lo mismo.
>
> Se usa en la página: https://aaramirez.github.io/javascript/01-historia.html#01-lab-2

### Práctica (en la terminal): Escribe las ventas del día como en 2009 y como hoy, y mira qué trae tu Node

Vas a bajar el proyecto `tienda-js` (el de todo el curso, sin dependencias: no hace falta `npm install`) y correr dos programas del capítulo 1. Necesitas Node 22 o más nuevo: si `node --version` no se reconoce, instálalo desde [nodejs.org](https://nodejs.org) (el [capítulo 10](https://aaramirez.github.io/javascript/10-node.html) explica más opciones) y abre una terminal nueva.

```
# Windows (PowerShell)
cd $HOME
curl.exe -L -o tienda-js.zip https://aaramirez.github.io/javascript/tienda-js.zip
Expand-Archive tienda-js.zip -DestinationPath .
cd tienda-js
node --version
node cap01-historia/comparar.mjs
node cap01-historia/versiones.mjs
npm test

# macOS y Linux
cd ~
curl -L -o tienda-js.zip https://aaramirez.github.io/javascript/tienda-js.zip
unzip tienda-js.zip
cd tienda-js
node --version
node cap01-historia/comparar.mjs
node cap01-historia/versiones.mjs
npm test
```

1. Lee la salida de `comparar.mjs`: las tres líneas de ventas del día y las dos de pedidos por estado.
2. Abre `cap01-historia/es5.mjs` y `cap01-historia/actual.mjs` en tu editor y compáralos. Busca dónde está cada `var`, cada `for` y cada `function` de uno, y qué los reemplaza en el otro.
3. Lee la salida de `versiones.mjs`: una línea por cada edición, con «sí» o «no» según lo que trae tu motor.
4. Mira el resumen de `npm test`: la línea `ℹ pass N` dice cuántas pruebas pasaron y la línea `ℹ fail 0` confirma que ninguna falló.

**Qué observar:** las tres líneas de ventas del día imprimen `60.89` (la versión de 2009, la actual y la de `tienda.mjs`) y las dos de pedidos por estado imprimen `{ entregado: 4, cancelado: 1, pendiente: 1 }`: dos formas de decir lo mismo, con resultados idénticos. En `versiones.mjs`, con un Node actual, todas las líneas dicen «sí» salvo la última, `Temporal` (terminada, con edición esperada en ES2027). Esa última línea depende de tu versión: en Node 24 sale «no» y en Node 26 o posterior sale «sí», porque Node 26 activa `Temporal` por defecto aunque aún no esté en una edición publicada. Si tu Node es más viejo y alguna línea de 2024 o 2025 dice «no», es porque ese rasgo llegó a tu motor en una versión posterior: el número de versión de Node y de V8 de la primera línea te dice a cuál corresponde tu motor.

## Una versión por año y las etapas de una propuesta

Después de ES2015, el comité cambió de método: en lugar de una edición enorme cada varios años, una edición pequeña **cada año**, publicada en junio, con lo que esté listo. Es como pasar de una mudanza cada década a una cosa nueva en casa cada año. Cada edición trae poco (ES2016 solo agregó el operador `**` y `includes` en arreglos), pero juntas suman mucho: `async` y `await` (ES2017), `?.` y `??` (ES2020), los campos privados con `#` (ES2022), `Object.groupBy` (ES2024) o los métodos de `Set` (ES2025).

> **Laboratorio interactivo: Línea de tiempo interactiva: elige una versión y mira lo que trajo, con un ejemplo que corre**
>
> Elige una edición de ECMAScript, de ES1 (1997) a ES2026. El laboratorio muestra su fecha, lo que agregó y un ejemplo con los pedidos de Tienda Amparo, que es una función real y se ejecuta de verdad en tu navegador (el código no se edita). Si tu navegador es más viejo que la edición, la ejecución lo dirá. La línea de arriba está a escala: mira los diez años de silencio entre ES3 y ES5, y la regularidad desde 2015.
>
> Se usa en la página: https://aaramirez.github.io/javascript/01-historia.html#01-lab-1

¿Cómo decide el comité qué entra? Con un proceso de **etapas** (*stages*). Una idea de cambio es una **propuesta** (*proposal*) y avanza por etapas, con la aprobación por consenso del comité en cada paso:

- **Etapa 0**: una idea o borrador que el comité aún no estudia.
- **Etapa 1**: el comité la estudia. Alguien se hace cargo de ella (el **campeón** o *champion*) y hay un problema bien descrito.
- **Etapa 2**: hay una solución preferida y un primer texto con la forma en que cambiaría el estándar.
- **Etapa 2.7**: aprobada en principio; falta validarla con pruebas.
- **Etapa 3**: recomendada para implementar. Los motores empiezan a programarla y los desarrolladores ya pueden darle opinión. Cambia poco, salvo si aparecen problemas.
- **Etapa 4**: terminada. Exige dos implementaciones compatibles que pasen las pruebas oficiales del lenguaje (**Test262**, una colección pública de pruebas del estándar) y entra en la edición del siguiente junio.

*Diagrama: **Las etapas de una propuesta en TC39.** Seis cajas de izquierda a derecha, de la etapa 0 (idea) a la 4 (terminada), con una línea de lo que se logra en cada una. Bajo ellas, el calendario: la edición de cada año sale en junio con las propuestas que llegaron a la etapa 4 antes del corte de marzo. Una propuesta puede quedarse años en una etapa, volver atrás o retirarse.* ([ver el diagrama](https://aaramirez.github.io/javascript/01-historia.html#01-diagrama-4))

Todo el proceso está a la vista. La lista de propuestas en curso y la de las terminadas, con el año en que se espera cada una, está en el [repositorio de propuestas de TC39](https://github.com/tc39/proposals). Mientras escribo esto, la página de propuestas terminadas dice que `Error.isError` y `Array.fromAsync` se esperan en ES2026 y que `Temporal` (el reemplazo de `Date`) se espera en ES2027.

Hay una regla no escrita que gobierna todo el proceso: **no romper la web** (*don't break the web*). Si una propuesta hace que una página existente deje de funcionar, no entra, aunque sea mejor. El ejemplo más conocido ocurrió en 2018. La propuesta de agregar un método a los arreglos que los aplanara se llamaba `flatten`; al activarla en una versión de prueba de Firefox, una página popular dejó de funcionar, porque la vieja biblioteca MooTools ya había definido su propio `flatten`, distinto. Muchas más páginas podían estar afectadas. El comité renombró el método a `flat`. El episodio terminó conociéndose como **SmooshGate**, por el chiste de renombrarlo `smoosh` que algunos tomaron en serio. Lo que cambió fue el estándar, no las páginas.

*Diagrama: **Lo viejo se queda y lo nuevo se suma.** Cuatro rectángulos anidados: el núcleo de 1997 y 1999, dentro de ES5, dentro de ES2015, dentro de las sumas anuales hasta ES2026. Todo lo que cabe en un rectángulo de adentro sigue funcionando en el de afuera. A la derecha, el caso de SmooshGate: `flatten` pasó a llamarse `flat` para no romper las páginas que usaban MooTools.* ([ver el diagrama](https://aaramirez.github.io/javascript/01-historia.html#01-diagrama-6))

### Práctica (en el navegador): Consulta el estado de tu navegador frente al estándar

Vas a mirar las tres fuentes públicas del estándar y preguntarle a tu propio navegador qué trae. Es de solo lectura, sin cuentas.

1. Abre [https://ecma-international.org/publications-and-standards/standards/ecma-262/](https://ecma-international.org/publications-and-standards/standards/ecma-262/) y mira el título de la edición vigente y la lista de ediciones anteriores del final de la página (busca la «4th edition»).
2. Abre [https://tc39.es/ecma262/](https://tc39.es/ecma262/) y mira el año del título de la pestaña del navegador.
3. Abre [https://github.com/tc39/proposals/blob/main/finished-proposals.md](https://github.com/tc39/proposals/blob/main/finished-proposals.md) y busca la columna «Expected Publication Year».
4. En una pestaña cualquiera, abre la consola de las herramientas de desarrollo (F12 o Ctrl+Mayús+J en Chrome y Edge, Cmd+Opción+J en macOS, Ctrl+Mayús+K en Firefox) y pega esta línea:

```
[typeof Object.groupBy, typeof Set.prototype.union, typeof Error.isError, typeof Math.sumPrecise, typeof globalThis.Temporal]
```

**Qué observar:** el estándar publicado (ECMA-262) y el borrador vivo (`tc39.es/ecma262/`) no tienen el mismo año: el primero dice 2026 (17.ª edición, junio de 2026) y el borrador ya dice 2027, porque es el trabajo del año que viene. En la lista de ediciones antiguas, la cuarta aparece como «not existing». En la lista de propuestas terminadas, cada una tiene su año esperado. La consola devuelve un arreglo de cinco textos, `"function"` o `"undefined"`: cada `"undefined"` es un rasgo ya estandarizado (o a punto de serlo) que tu navegador todavía no trae. Qué da exactamente depende de tu navegador y de su versión: repite la prueba dentro de seis meses y compara.

## Los motores: V8, SpiderMonkey y JavaScriptCore

El estándar es una receta y alguien tiene que cocinarla: eso es un **motor de JavaScript** (*JavaScript engine*). Hay tres que importan hoy:

- **V8**, de Google, publicado con Chrome en 2008. Corre en Chrome, en Edge (desde que Microsoft lo basó en **Chromium**, el proyecto de código abierto sobre el que se construye Chrome, en 2020), en **Node.js** y en **Deno** (programas que ejecutan JavaScript fuera del navegador; el [capítulo 10](https://aaramirez.github.io/javascript/10-node.html) presenta Node).
- **SpiderMonkey**, de Mozilla, es el más antiguo: viene del motor que Eich escribió en Netscape. Corre en Firefox.
- **JavaScriptCore**, de Apple, parte de WebKit. Corre en Safari y en **Bun** (otro programa para ejecutar JavaScript fuera del navegador).

Los tres leen texto JavaScript y lo ejecutan; para ir rápido, los motores modernos traducen a código de máquina justo cuando hace falta, no antes. Compiten entre sí, pero el estándar los obliga a comportarse igual: lo que cambia entre ellos es la velocidad, la memoria y qué rasgos nuevos traen primero, no lo que significa un programa. Cuando una propuesta llega a la etapa 4, dos motores distintos ya la tienen que haber implementado.

*Diagrama: **Tres motores para un estándar.** Arriba, ECMAScript, el estándar que los tres implementan. Debajo, los tres motores con su origen: V8 (Google), SpiderMonkey (Mozilla) y JavaScriptCore (Apple). Debajo de cada uno, los entornos donde corre: Chrome, Edge, Node.js y Deno; Firefox; Safari y Bun. En la franja de abajo: las API (el DOM, el sistema de archivos, la red) no vienen del motor, las pone cada entorno.* ([ver el diagrama](https://aaramirez.github.io/javascript/01-historia.html#01-diagrama-5))

Lo último es lo más importante para lo que viene. El lenguaje y el motor son una cosa; el **entorno** que lo rodea es otra. En el navegador, JavaScript tiene `document` y `window`; en Node, tiene `fs` y `process`; los dos entornos comparten el mismo lenguaje, y el [capítulo 10](https://aaramirez.github.io/javascript/10-node.html) vuelve a esto. TypeScript, que agrega tipos al lenguaje, nació justo por lo que viste en esta historia: un lenguaje hecho deprisa que creció sin que nadie pudiera quitarle nada (el curso de [TypeScript](https://aaramirez.github.io/typescript/01-el-problema.html) cuenta ese problema).

> **En la práctica.** **Cómo se maneja esto en un proyecto real.** Un equipo no escribe siempre para el motor más nuevo. Tiene que saber cuáles usan sus clientes. Para eso existen las tablas de compatibilidad de **MDN** (*MDN Web Docs*, la documentación web de Mozilla y otros), que dicen en qué versión de cada navegador llegó cada función, y herramientas como Babel, que convierte sintaxis nueva en sintaxis vieja, y core-js, que agrega funciones que faltan en motores antiguos (esos parches se llaman *polyfills*: rellenan lo que el motor no trae). Una lista de navegadores objetivo (la herramienta `browserslist`) decide cuánto se traduce. Del lado de Node, la versión que se usa se fija en el proyecto, por ejemplo con el campo `engines` de `package.json`, como hace el proyecto `tienda-js` (Node 22 o más nuevo).

## Lo que te llevas

**No romper la web: lo viejo se queda y lo nuevo se suma.** JavaScript nació deprisa en Netscape en 1995, se llamó JavaScript por marketing y se volvió un estándar (ECMAScript) porque dos navegadores lo implementaban distinto. El comité TC39 lo mejora cada año con un proceso de etapas, y nunca quita nada que rompa páginas existentes: un programa de 1999 corre en un motor de 2026. Por eso, al leer código ajeno, encontrarás formas viejas y nuevas lado a lado, y las dos son JavaScript válido. Lo que cambia entre los motores (V8, SpiderMonkey, JavaScriptCore) y entre los entornos es la velocidad y las API alrededor, no el lenguaje. Y el [próximo capítulo](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html) muestra la consecuencia más visible de esta herencia: valores y conversiones que parecen raros hasta que sabes de dónde vienen.

## Pruébate

### Pruébate

- **¿Por qué JavaScript se llama así si no tiene que ver con Java?**
  Respuesta: Fue una decisión de mercadotecnia de Netscape y Sun en diciembre de 1995: Java era la novedad de moda. Antes se llamó Mocha y LiveScript. Son lenguajes distintos.
- **¿Qué es ECMAScript y en qué se diferencia de JavaScript?**
  Respuesta: ECMAScript es la especificación (ECMA-262) que mantiene el comité TC39 de Ecma International; JavaScript es el lenguaje que implementan los motores, que cumple esa especificación y le agrega las API del entorno.
- **¿Por qué no existe una cuarta edición del estándar?**
  Respuesta: ES4 era una actualización muy ambiciosa que se abandonó en 2008 por desacuerdos sobre su complejidad. Se publicó en su lugar una actualización modesta, ES5 (2009), y las ideas rescatables terminaron en ES2015.
- **¿Qué tiene que pasar para que una propuesta llegue a la etapa 4?**
  Respuesta: Que el comité la haya aprobado por consenso en cada etapa, que esté completa, que dos implementaciones compatibles pasen las pruebas Test262 y que tenga su texto integrado en el estándar. Entra en la edición del siguiente junio.
- **¿Por qué se renombró `flatten` a `flat`?**
  Respuesta: Porque la propuesta original rompía páginas existentes que usaban la biblioteca MooTools, que ya definía su propio `flatten`. El comité cambió el nombre para no romper la web.
- **¿Qué tienen en común V8, SpiderMonkey y JavaScriptCore, y en qué se diferencian?**
  Respuesta: Los tres implementan ECMAScript, así que el lenguaje es el mismo. Se diferencian en quién los hace (Google, Mozilla, Apple), en la velocidad y en qué rasgos nuevos traen primero.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es Test262 y cómo es una de sus pruebas? ¿Qué pasa cuando un motor falla una?
   Pista: busca «test262 tc39 repository».
2. ¿Qué fue la reunión de Oslo de 2008, y quién propuso el nombre Harmony?
   Pista: busca «ES3.1 Harmony Oslo 2008 TC39».
3. ¿De qué proyecto nació WebKit y quién lo mantiene hoy?
   Pista: busca «WebKit KHTML history».
4. ¿Qué es ECMA-402 y en qué se diferencia de ECMA-262?
   Pista: busca «ECMA-402 Intl internationalization API».

## Para saber más

### Para saber más

- [Popularity, de Brendan Eich](https://brendaneich.com/2008/04/popularity/) · el relato de cómo nació el lenguaje, escrito por su autor, en inglés
- [El proceso de TC39](https://tc39.es/process-document/) · las etapas de una propuesta y el calendario anual de ediciones, en inglés
- [Propuestas de TC39](https://github.com/tc39/proposals) · las propuestas en curso y las terminadas, en inglés
- [ECMA-262](https://ecma-international.org/publications-and-standards/standards/ecma-262/) · el estándar publicado, con todas sus ediciones, en inglés
- [SmooshGate FAQ](https://developer.chrome.com/blog/smooshgate) · qué pasó con flatten, escrito por un miembro del comité, en inglés
- [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript) · la referencia de MDN, con tablas de compatibilidad de cada rasgo, en español
- [V8](https://v8.dev/) · el sitio del motor de Chrome y Node, con su blog técnico, en inglés
