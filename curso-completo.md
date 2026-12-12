# JavaScript

> El lenguaje JavaScript por dentro: su historia, tipos y coerción, closures y this, prototipos, el estilo funcional, el event loop, la asincronía, los módulos, npm y Node, con código que corre en la página.

Autor: Alexander A. Ramírez M.. Licencia: CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es). Sitio: https://aaramirez.github.io/javascript/

---

# Tabla de contenido

*Los 10 capítulos con sus secciones y sus laboratorios.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/temario.html.

## Parte 1 · El lenguaje

De dónde viene JavaScript y cómo funcionan sus piezas básicas: valores, funciones y objetos, con sus rarezas explicadas.

### 01. Historia: de Netscape a las versiones anuales

Netscape (1995), ECMAScript, la guerra de navegadores, ES5, ES2015 y una versión nueva cada año.

- Netscape, Brendan Eich y un lenguaje hecho en diez días (1995)
- Por qué se llama JavaScript sin tener que ver con Java
- ECMAScript: el estándar y el comité TC39
- La guerra de navegadores y JScript (el DOM de esa época está en Aplicaciones web)
- ES4, el estándar que nunca salió, y ES5 (2009)
- ES2015: la gran actualización (`let`, `const`, clases, flechas, módulos, promesas)
- Una versión por año y las etapas de una propuesta
- Los motores: V8, SpiderMonkey y JavaScriptCore

**Laboratorios**

- Línea de tiempo interactiva: elige una versión y mira lo que trajo, con un ejemplo de código que corre
- El mismo fragmento escrito en ES5 y en JavaScript actual, lado a lado

**Lo que te llevas:** No romper la web: lo viejo se queda y lo nuevo se suma.

### 02. Valores, tipos y coerción

Los tipos primitivos, `null` y `undefined`, `typeof`, y por qué `==` y `===` no son lo mismo.

- Los tipos primitivos: `number`, `string`, `boolean`, `null`, `undefined`, `bigint` y `symbol`
- Objetos y la diferencia entre valor y referencia
- `let`, `const` y el viejo `var`
- `typeof` y sus sorpresas (`typeof null`)
- `null` frente a `undefined`
- Coerción: cuando JavaScript convierte sin avisar
- `==` frente a `===`, y valores verdaderos y falsos
- `NaN`, los decimales y `Number.EPSILON`

**Laboratorios**

- La tabla de coerciones sorprendentes: elige dos valores y mira qué da `==`, `===` y `+` entre ellos
- Valor frente a referencia: copia un número y un objeto y cambia la copia

**Lo que te llevas:** Usar `===` y convertir los tipos a propósito, nunca por accidente.

### 03. Funciones, alcance, closures y `this`

Declaraciones y flechas, alcance léxico, el *hoisting*, las closures y quién es `this` en cada llamada.

- Declaraciones, expresiones y funciones flecha
- Parámetros por defecto, el resto (`...`) y la desestructuración
- Alcance global, de función y de bloque
- *Hoisting* y la zona muerta temporal
- Closures: una función que recuerda dónde nació
- `this`: las cuatro reglas y las flechas
- `call`, `apply` y `bind`

**Laboratorios**

- Visualizador de alcances: ejecuta paso a paso y mira las cajas de cada alcance y qué variables ve cada función
- ¿Quién es `this`? La misma función llamada de cinco maneras
- Un contador privado hecho con una closure

**Lo que te llevas:** La closure: datos privados que viven junto a la función que los usa.

### 04. Objetos y prototipos

Objetos literales, la cadena de prototipos y las clases como azúcar sintáctico.

- Objetos literales, propiedades y métodos
- Desestructuración y el operador de propagación (`...`)
- La cadena de prototipos: buscar una propiedad hacia arriba
- `Object.create` y las funciones constructoras
- `class`: la misma cadena con otra sintaxis
- Campos privados (`#`), `static` y `extends`
- `Map`, `Set` y cuándo usarlos en lugar de un objeto
- JSON: el formato que nació de los objetos de JavaScript

**Laboratorios**

- La cadena de prototipos dibujada: pide una propiedad y mira por qué eslabones pasa la búsqueda
- Una clase y su equivalente con prototipos, lado a lado, con la misma cadena resultante

**Lo que te llevas:** Delegar en un prototipo en lugar de copiar.

## Parte 2 · Funciones y tiempo

Las funciones como valores que se encadenan, y cómo un lenguaje de un solo hilo hace muchas cosas a la vez.

### 05. JavaScript funcional

Funciones de orden superior, `map`, `filter` y `reduce`, inmutabilidad y composición.

- Funciones como valores: pasarlas, devolverlas y guardarlas
- Funciones de orden superior
- `map`, `filter`, `reduce` y sus parientes (`find`, `some`, `every`, `flatMap`)
- Funciones puras y efectos secundarios
- Inmutabilidad: copiar en lugar de modificar, y `Object.freeze`
- Composición y aplicación parcial
- Cómo este estilo llegó a los frameworks se cuenta en Aplicaciones web

**Laboratorios**

- Tubería de transformaciones: conecta `filter`, `map` y `reduce` sobre los pedidos de la tienda y mira cada resultado intermedio
- Mutar frente a copiar: la misma operación con `push` y con propagación, y quién más ve el cambio

**Lo que te llevas:** Transformar datos con una tubería de funciones puras.

### 06. El event loop

La pila de llamadas, la cola de tareas y las microtareas: por qué el código no se ejecuta en el orden en que se lee.

- Un solo hilo: una cosa a la vez
- La pila de llamadas
- Las API del entorno: temporizadores, red y eventos
- La cola de tareas y la de microtareas
- El orden: código síncrono, microtareas y luego la siguiente tarea
- Bloquear el hilo: lo que pasa con un bucle largo
- Web Workers en una línea (los modelos de concurrencia comparados están en Backend y APIs)

**Laboratorios**

- Animación del event loop: escribe código con `setTimeout` y promesas y mira cómo se mueve cada llamada entre la pila y las colas
- ¿En qué orden se imprime? Predice y luego ejecuta

**Lo que te llevas:** No bloquear el hilo: el trabajo largo se divide o se va a otro lado.

### 07. Asincronía: callbacks, promesas y async/await

Tres formas de esperar un resultado, el infierno de callbacks y cómo manejar errores y tareas en paralelo.

- Callbacks y el «infierno de callbacks»
- Promesas: pendiente, cumplida y rechazada
- Encadenar con `then` y atrapar con `catch`
- `async` y `await`
- En paralelo: `Promise.all`, `allSettled`, `race` y `any`
- Errores asíncronos que nadie atrapa
- `fetch` y cancelar con `AbortController`

**Laboratorios**

- El mismo pedido de datos en los tres estilos, con un servidor simulado que tarda y a veces falla
- Secuencial frente a paralelo: tres pedidos uno tras otro y los tres juntos, en una línea de tiempo

**Lo que te llevas:** Escribir código asíncrono que se lee como síncrono, sin olvidar el error.

## Parte 3 · El ecosistema

Cómo se organiza el código en archivos, cómo se comparte con el mundo y cómo JavaScript salió del navegador.

### 08. Módulos: `import`, `export` y los dos sistemas de Node

Cómo funciona hoy un módulo: ES Modules, CommonJS e `import()` dinámico. La historia de los módulos está en Aplicaciones web.

- Qué es un módulo: alcance propio y una interfaz pública (la historia, de las etiquetas `<script>` a AMD, está en Aplicaciones web)
- ES Modules: `import` y `export`, con nombre y por defecto
- Enlaces vivos, carga en orden y `await` en el nivel superior
- CommonJS: `require` y `module.exports`
- `import()` dinámico (la carga diferida en las aplicaciones está en Aplicaciones web)
- CommonJS y ES Modules juntos en Node

**Laboratorios**

- La misma pequeña biblioteca escrita en cada formato, con el grafo de quién depende de quién
- Enlaces vivos: cambia un valor exportado y mira quién ve el cambio en CommonJS y en ES Modules

**Lo que te llevas:** Cada módulo exporta poco y esconde el resto.

### 09. npm y el ecosistema de paquetes

`package.json`, versiones semánticas, el archivo de bloqueo, el árbol de dependencias y los riesgos de la cadena de suministro.

- npm, el registro de paquetes más grande del mundo
- `package.json`: dependencias, scripts y campos importantes
- Versiones: `^`, `~` y el archivo de bloqueo (SemVer a fondo está en DevOps)
- El árbol de dependencias y `node_modules`
- pnpm, Yarn y otros gestores
- La cadena de suministro: `left-pad`, paquetes maliciosos y `npm audit`
- Elegir una dependencia: mantenimiento, tamaño y licencia

**Laboratorios**

- Explora el árbol de dependencias de un proyecto: instala un paquete y mira cuántos llegan con él
- Rango de versiones: escribe un rango y mira qué versiones publicadas acepta

**Lo que te llevas:** Cada dependencia es código ajeno que corre con tus permisos: elige pocas y fija sus versiones.

### 10. Node.js como entorno, Deno y Bun

JavaScript fuera del navegador: el mismo lenguaje con otras API, y los entornos que vinieron después.

- Node.js (2009): V8 más un event loop fuera del navegador
- Lo que cambia: sin DOM, con archivos, procesos y red
- Instalar Node y ejecutar un script, con los comandos de cada sistema operativo
- Módulos propios de Node: `fs`, `path`, `process`
- Deno: seguro por defecto y con TypeScript
- Bun: rápido y con todo incluido
- Los servidores con Node están en Backend y APIs

**Laboratorios**

- El mismo script en Node, Deno y Bun: mira qué pide cada uno, cuánto tarda y qué permisos exige
- Un pequeño programa de línea de comandos que lee los pedidos de la tienda de un archivo y saca el total

**Lo que te llevas:** Un lenguaje, varios entornos: lo que cambia son las API que rodean al lenguaje.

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

---

# Funciones, alcance, closures y `this`

*Una función de JavaScript es un valor que se puede guardar, pasar y devolver, y por eso lleva consigo más de lo que parece: el lugar donde nació, que decide qué variables ve, y una palabra, `this`, que cambia de dueño según cómo se la llame. Este capítulo recorre las tres formas de escribir una función, las cajas de alcance anidadas, el *hoisting* y la zona muerta temporal, las closures que permiten tener datos privados y las cuatro reglas que dicen quién es `this`. Los laboratorios ejecutan fragmentos de verdad y dibujan lo invisible: las cajas de cada alcance, la caja que una closure recuerda y la regla que decide `this`.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html.

Los pedidos a domicilio de Tienda Amparo llegan como objetos, y todo lo que la tienda hace con ellos es una función: calcular una línea, anunciar una entrega, sumar el total de la caja. Este capítulo trata de cómo funcionan por dentro esas funciones, y de dos preguntas que sorprenden a casi todos: qué variables puede ver una función, y quién es `this` cuando la llaman. Al final, la caja del día de Amparo será una función que se acuerda de sus ventas sin que nadie más pueda tocarlas. Si vienes de Python, varias cosas te resultarán conocidas (las funciones son valores, también hay alcance), y otras no: aquí se anotan las diferencias donde importan.

## Declaraciones, expresiones y funciones flecha

JavaScript tiene tres formas de escribir una función, y las tres crean el mismo tipo de cosa: un valor que se puede guardar en una variable, pasar a otra función o devolver. Esas tres formas sirven para calcular cuánto cuesta una línea de un pedido (por ejemplo, 10 panes a 0.25):

```
// Declaración de función (function declaration)
function subtotalLinea(linea) {
  return (aCentavos(buscarProducto(linea.codigo).precio) * linea.cantidad) / 100;
}

// Expresión de función (function expression): la función es un valor que se guarda
const subtotalLinea2 = function (linea) {
  return (aCentavos(buscarProducto(linea.codigo).precio) * linea.cantidad) / 100;
};

// Función flecha (arrow function): la sintaxis corta de 2015
const subtotalLinea3 = (linea) =>
  (aCentavos(buscarProducto(linea.codigo).precio) * linea.cantidad) / 100;
```

Las tres dan `2.5` con la primera línea del pedido 101. Las diferencias no están en lo que calculan, sino en lo que traen alrededor, y la figura las resume. La **declaración** (*function declaration*) empieza con la palabra `function` y un nombre, y tiene una propiedad especial que se verá en la sección del *hoisting*: se puede llamar desde antes de la línea donde se escribe. La **expresión de función** (*function expression*) es una función escrita donde se espera un valor, normalmente a la derecha de un `=`. La **función flecha** (*arrow function*, llegó con ES2015) usa `=>`, no tiene `this` propio ni `arguments` propio, y no se puede usar con `new`.

*Diagrama: **Las tres formas de escribir una función y lo que cambia.** Las columnas son la declaración, la expresión y la flecha; las filas, cuatro preguntas. En verde, lo que la forma tiene o permite; en ámbar, lo que no. La flecha es la única que no tiene `this` ni `arguments` propios: usa los del código que la rodea. Por eso sirve para pasarla como *callback* (una función que se le entrega a otra para que la llame después, «función de retorno»), y por eso no sirve como método ni como constructor.* ([ver el diagrama](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html#03-diagrama-5))

Una función flecha no es lo mismo que una `lambda` de Python: la `lambda` solo admite una expresión, mientras que el cuerpo de una flecha puede ser un bloque entero entre llaves, con varias instrucciones y su `return`. Cuando el cuerpo es una sola expresión se pueden omitir las llaves y el `return`, como en `subtotalLinea3`.

Como toda función es un valor, tiene propiedades como cualquier objeto. Dos útiles: `name`, que guarda su nombre (`subtotalLinea3.name` da `"subtotalLinea3"`, porque JavaScript lo toma de la variable donde se guardó), y `length`, que cuenta cuántos parámetros declara. Guardar funciones en variables y pasarlas como argumentos es la base del estilo funcional del [capítulo 5](https://aaramirez.github.io/javascript/05-javascript-funcional.html); de dónde viene la idea de función en general está en [Fundamentos de programación](https://aaramirez.github.io/fundamentos-programacion/07-funciones.html).

## Parámetros por defecto, el resto (`...`) y la desestructuración

Los **parámetros por defecto** (*default parameters*) dan un valor cuando el argumento no llega o llega como `undefined`. El **parámetro resto** (*rest parameter*, `...nombre`) junta en un arreglo todos los argumentos que sobran. Y la **desestructuración** (*destructuring*) saca piezas de un objeto o de un arreglo directamente en la lista de parámetros. Las tres se combinan en una función que resume un pedido:

```
function resumen(
  { id, hora, lineas: [primera, ...otras], estado = "pendiente" },
  { moneda = "USD" } = {},
) {
  return `Pedido ${id} (${hora}): ${primera.cantidad} de ${primera.codigo} y ${otras.length} línea(s) más, ${estado}, en ${moneda}`;
}

resumen(PEDIDOS[0]);
// "Pedido 101 (08:15): 10 de P01 y 1 línea(s) más, entregado, en USD"
```

La función recibe un solo objeto y toma de él lo que necesita: `id` y `hora` directamente, la primera línea del arreglo `lineas` en `primera` y las demás en `otras` (el resto), y `estado` con `"pendiente"` por defecto si el pedido no trae uno. El segundo parámetro es un objeto de opciones con su propio valor por defecto, `{}`, que permite llamar a la función sin él. Este patrón, un objeto de opciones desestructurado, es la forma habitual en JavaScript de tener «argumentos con nombre».

Tres detalles que conviene saber. Primero, el valor por defecto solo se usa con `undefined`: `null` cuenta como un valor y no lo activa (ese contraste se explicó en el [capítulo 2](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html)). Segundo, un parámetro resto solo puede ir al final. Tercero, y aquí Python se comporta distinto: un valor por defecto **se calcula en cada llamada**. En Python, `def f(x=[])` crea la lista una sola vez, al definir la función, y todas las llamadas la comparten; en JavaScript, `function f(x = [])` crea una lista nueva cada vez. El archivo `funciones.mjs` lo comprueba con un contador:

```
let llamadas = 0;
const siguiente = () => ++llamadas;
function etiqueta(texto, numero = siguiente()) {
  return `${texto} #${numero}`;
}
etiqueta("pedido");      // "pedido #1"
etiqueta("pedido");      // "pedido #2"
etiqueta("pedido", 99);  // "pedido #99": con un argumento, siguiente() ni se llama
```

Antes de que existieran los parámetros resto, las funciones usaban un objeto llamado `arguments`, parecido a un arreglo pero sin sus métodos. Todavía existe en las funciones normales (no en las flechas), pero el resto de parámetros lo reemplazó en el código nuevo.

## Alcance global, de función y de bloque

El **alcance** (*scope*) es la región del programa donde un nombre existe. Imagina una casa con cuartos. Dentro de un cuarto ves lo que hay en él, y si no lo encuentras ahí, miras en la sala y después en el patio, es decir, hacia afuera. Lo que no puedes hacer es mirar dentro de otro cuarto cerrado. Así funcionan los alcances: cada uno es una caja, las cajas se anidan, y la búsqueda de un nombre empieza en la caja más interna y sube hacia afuera.

JavaScript tiene tres clases de caja. El **alcance global** (*global scope*) es la exterior (en un módulo, que es lo normal hoy, es la caja del módulo; los módulos se explican en el [capítulo 8](https://aaramirez.github.io/javascript/08-modulos.html)). El **alcance de función** (*function scope*) nace con cada llamada a una función y contiene sus parámetros y sus variables. El **alcance de bloque** (*block scope*) nace con cada par de llaves `{ }` de un `if`, un `for` o un bloque suelto, pero solo para las variables declaradas con `let` y `const`.

```
const tienda = "Tienda Amparo";                // alcance global (del módulo)

function anunciar(pedido) {                    // alcance de la función
  const hora = pedido.hora;
  if (pedido.estado === "entregado") {         // alcance del bloque
    const mensaje = tienda + " entregó el " + pedido.id;
    console.log(mensaje, hora);
  }
  console.log(typeof mensaje);                 // "undefined": mensaje ya no existe aquí
}
```

*Diagrama: **Cajas de alcance anidadas.** Cada color es un alcance: el global (gris), el de la función `anunciar` (azul) y el del bloque `if` (morado). A la derecha, la búsqueda de `tienda` desde el interior del bloque: no está en el bloque, no está en la función, está en el global. La búsqueda solo va hacia afuera: desde el global no se ve nada de lo que hay dentro de la función.* ([ver el diagrama](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html#03-diagrama-1))

Esta regla se llama **alcance léxico** (*lexical scope*): qué variables ve una función se decide por el lugar donde está **escrita**, no por quién la llama ni por lo que pasó antes de llamarla. Se puede leer el código y dibujar las cajas sin ejecutarlo. Lo contrario es el alcance dinámico (*dynamic scope*), que algunos lenguajes antiguos usaron y que se menciona en las preguntas para investigar. La teoría de las ligaduras y del alcance, comparada entre lenguajes, está en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/04-ligaduras-y-alcance.html).

Si una caja interior declara un nombre que ya existe afuera, lo **sombrea**: dentro de ella el nombre se refiere a la variable propia y la exterior queda tapada, sin cambiar. En `alcance.mjs`, una función declara `const impuesto = 0` y devuelve `0`, mientras que afuera `impuesto` sigue valiendo `0.12`.

La diferencia con Python es de fondo: Python tiene alcance de función, pero no de bloque. Una variable creada dentro de un `if` o de un `for` de Python sigue existiendo después. En JavaScript, `let` y `const` respetan los bloques, y la vieja `var` (la tercera manera de declarar, vista en el [capítulo 2](https://aaramirez.github.io/javascript/02-valores-tipos-y-coercion.html)) se comporta como Python: respeta las funciones, pero no los bloques. Por eso un `for (var i = 0; …)` deja `i` viva después del bucle. Además, una `var` en el nivel superior de un script suelto (no de un módulo) se convierte en una propiedad del objeto global (`window` en el navegador); `let` y `const` no.

## *Hoisting* y la zona muerta temporal

Mira este programa:

```
console.log(redondear(2.5));   // 3: funciona, aunque la función se escribe después
function redondear(x) {
  return Math.round(x);
}
```

Funciona porque, antes de ejecutar nada, el motor recorre cada alcance y **registra sus declaraciones**. Eso se conoce como **elevación** (*hoisting*), y el nombre engaña: nada se mueve de lugar en el código. Lo que pasa es que los nombres existen desde que se entra en el alcance, aunque su declaración esté más abajo. La especificación de ECMAScript no define *hoisting* como concepto: lo menciona solo de pasada, en algunas notas (y una de sus producciones se llama `HoistableDeclaration`), y describe en cambio cómo se crean los nombres al entrar en un alcance; es el término que usa la comunidad, y por eso aparece en todas partes.

Lo que importa es **qué valor tiene el nombre mientras tanto**, y depende de cómo se declaró:

| Declaración | Existe desde la entrada | Valor antes de su línea |
|---|---|---|
| `function f() {}` | Sí | La función completa, lista para llamar |
| `var x = 1` | Sí | `undefined` |
| `let x = 1` y `const x = 1` | Sí, pero sin inicializar | **Zona muerta**: tocarla lanza `ReferenceError` |
| `class C {}` | Sí, pero sin inicializar | Zona muerta, igual que `let` |

La **zona muerta temporal** (*temporal dead zone*, TDZ) es el tramo entre el inicio del alcance y la línea donde se declara un `let`, un `const` o una `class`. El nombre ya existe, pero no se puede leer ni escribir, y hacerlo lanza `ReferenceError: Cannot access 'propina' before initialization`. Ni siquiera `typeof` se salva de ella (ese operador solo es seguro con nombres que no existen en absoluto, como `mensaje` fuera del `if` de la sección anterior). La zona se llama «temporal» porque depende del **momento** de la ejecución, no del lugar del código.

```
function cobrar() {
  const saludo = etiqueta();   // funciona: la declaración se elevó completa
  var cambio = 5;
  let propina = 2;
  function etiqueta() { return "Total"; }
  return saludo + ": " + (cambio + propina);   // "Total: 7"
}
```

Ese `var` que vale `undefined` en lugar de lanzar un error es la razón por la que se prefiere `let` y `const`: un error que explota en el lugar del problema es mejor que un `undefined` que viaja por el programa y revienta tres funciones más adelante.

*Diagrama: **Tres declaraciones en una misma función, a lo largo del tiempo.** Las cuatro líneas verticales son: entrar a la función, la línea `var cambio = 5`, la línea `let propina = 2` y el final. La función declarada con `function` está lista desde la primera línea; `var` existe pero vale `undefined` hasta que se ejecuta su línea; `let` está en zona muerta (ámbar) hasta la suya.* ([ver el diagrama](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html#03-diagrama-2))

> **Laboratorio interactivo: Visualizador de alcances: ejecuta paso a paso y mira las cajas**
>
> Elige uno de los cinco fragmentos y avanza con «Paso» (o con «Iniciar»). El código resaltado es la línea que está a punto de ejecutarse; a la derecha se dibujan las cajas de cada alcance con sus variables, y la lectura dice qué se puede leer desde ahí. Prueba el de los bloques (mira desaparecer la caja del `if`), el de `hoisting` (mira la zona muerta) y los dos bucles: con `var` las tres flechas comparten una sola `i`, y con `let` cada vuelta tiene la suya. Las cajas con borde punteado son las que una closure sigue recordando aunque ya terminaron; eso se explica en la sección siguiente.
>
> Cada fragmento corre de verdad en Node; los valores de cada paso se comprobaron contra esa ejecución, y la animación sigue esa traza fija. Elige un fragmento y avanza con «Paso» o con «Iniciar».
>
> Se usa en la página: https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html#03-lab-1

## Closures: una función que recuerda dónde nació

> **Imagínalo así.** Piensa en una persona que sale de viaje con una mochila. En la mochila lleva lo que necesitaba de la casa donde nació: llaves, documentos, un cuaderno. Aunque la casa quede lejos y se cierre, la mochila sigue con ella, y solo ella puede abrirla. Una **closure** (*closure*, clausura) es una función con su mochila: cuando la función sale del lugar donde se creó, se lleva consigo las variables de ese lugar.

La idea ya está en lo que se vio: una función ve las variables del alcance donde está escrita. La sorpresa viene cuando esa función **sale** de su alcance. Cuando una función termina, sus variables normalmente se destruyen. Pero si dentro de ella se creó otra función que las usa, y esa otra función sale de la primera (porque se devuelve, o se guarda en una variable), las variables **no se destruyen**: quedan vivas mientras la función de adentro exista. Esa función, con las variables que recuerda, es la closure.

La caja del día de Tienda Amparo es el ejemplo. Cada caja necesita llevar la cuenta de lo vendido, y nadie debería poder cambiarla de afuera:

```
function crearCaja(nombre) {
  let centavos = 0;        // privada: vive en el alcance de crearCaja
  let pedidos = 0;
  return {
    nombre,
    registrar(pedido) {
      centavos += aCentavos(totalPedido(pedido));
      pedidos += 1;
      return centavos / 100;
    },
    total() { return centavos / 100; },
    cantidad() { return pedidos; },
  };
}

const manana = crearCaja("mañana");
const tarde = crearCaja("tarde");
```

`crearCaja` termina en la última línea de su cuerpo, y sin embargo `centavos` y `pedidos` siguen existiendo, porque `registrar`, `total` y `cantidad` los usan. Cada llamada a `crearCaja` crea **su propio** par de variables, de modo que `manana` y `tarde` no se mezclan. En `caja.mjs`, los pedidos entregados de antes de las 12:00 (101, 102 y 103) van a la caja de la mañana y el 105 va a la de la tarde: la mañana suma 40,84 USD y la tarde 20,05 USD, que juntas son los 60,89 USD de ventas del día.

*Diagrama: **Dos closures con el mismo código y entornos distintos.** A la izquierda, las variables globales `manana` y `tarde`. Cada una apunta a un objeto caja con su propio `registrar`, y cada `registrar` recuerda el entorno de la llamada a `crearCaja` que lo creó: uno con `centavos = 4084` y otro con `centavos = 2005`. Las llamadas a `crearCaja` ya terminaron, pero sus entornos siguen vivos mientras alguien los recuerde.* ([ver el diagrama](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html#03-diagrama-3))

Lo que hace especial a este patrón es la **privacidad**. Desde afuera, `manana.centavos` da `undefined`, y `Object.keys(manana)` solo muestra `nombre`, `registrar`, `total` y `cantidad`. La única forma de cambiar `centavos` es pasar por `registrar`, que es justo lo que la tienda quiere: nadie puede ponerle `0` a la caja del día por accidente. En Python, esto se escribe con `nonlocal` (que permite que una función interior cambie una variable de la exterior); en JavaScript no hace falta ninguna palabra especial, porque la función interior ya ve la variable y puede asignarla.

> **Laboratorio interactivo: Un contador privado hecho con una closure**
>
> Registra pedidos en la caja de la mañana o en la de la tarde y mira cómo cambia solo el entorno privado de la caja elegida. Después intenta tocar `centavos` desde afuera: leerla da `undefined`, y escribirla solo agrega una propiedad nueva al objeto sin cambiar el total. Todo corre con la misma `crearCaja` de arriba.
>
> Se usa en la página: https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html#03-lab-3

Las closures aparecen en todas partes, aunque no se las llame así: cada función que se pasa como callback y usa una variable de afuera es una closure. En la sección anterior, el bucle con `var` tenía el problema de que las tres flechas compartían **una** `i`; con `let`, cada vuelta crea su propia caja y cada flecha recuerda la suya. Es lo que mostraron los dos últimos fragmentos del laboratorio, y lo que imprime `alcance.mjs`: `[3, 3, 3]` con `var` y `[0, 1, 2]` con `let`.

Una advertencia: todas las funciones creadas dentro de una misma llamada comparten el mismo entorno (como `registrar`, `total` y `cantidad`, que ven el mismo `centavos`). Y una closure mantiene vivas las variables que usa, así que una función de larga vida que recuerda un arreglo enorme lo retiene en memoria. Antes de los módulos, este mismo truco se usaba para esconder el código de cada archivo en una **IIFE** (*immediately invoked function expression*, expresión de función invocada de inmediato: una función que se declara y se llama en el mismo sitio); esa historia está en [Aplicaciones web](https://aaramirez.github.io/aplicaciones-web/09-modulos-y-carga-diferida.html). La teoría de las clausuras en general, en [Lenguajes de programación](https://aaramirez.github.io/lenguajes-de-programacion/05-funciones-y-clausuras.html).

### Práctica (en la terminal): Ejecuta el alcance, la zona muerta y la caja de Amparo

Vas a usar el proyecto `tienda-js` del capítulo 1 (si no lo tienes, descárgalo de [tienda-js.zip](https://aaramirez.github.io/javascript/tienda-js.zip) y descomprímelo en tu carpeta personal). Necesitas Node.js 22 o más nuevo. Los programas de la carpeta del capítulo imprimen lo que pasa de verdad, incluidos los errores.

```
# Windows (PowerShell)
cd $HOME\tienda-js
node cap03-funciones-alcance-y-closures/funciones.mjs
node cap03-funciones-alcance-y-closures/alcance.mjs
node cap03-funciones-alcance-y-closures/caja.mjs
npm test

# macOS y Linux
cd ~/tienda-js
node cap03-funciones-alcance-y-closures/funciones.mjs
node cap03-funciones-alcance-y-closures/alcance.mjs
node cap03-funciones-alcance-y-closures/caja.mjs
npm test
```

1. Lee la salida de `funciones.mjs`: las tres formas de escribir la función dan `2.5`, y `etiqueta("pedido")` muestra que el valor por defecto se calcula en cada llamada.
2. En la salida de `alcance.mjs`, busca el `ReferenceError` de la zona muerta y la línea `var: [ 3, 3, 3 ]`.
3. En la salida de `caja.mjs`, mira lo que da `manana.centavos` desde afuera.
4. Abre `alcance.mjs` (está en la carpeta del capítulo), cambia `let propina = 2;` por `var propina = 2;` y vuelve a correr el segundo comando. Es tu propia copia del proyecto, así que no hay riesgo, pero deshaz el cambio al terminar (o haz antes una copia del archivo).

**Qué observar:** `alcance.mjs` imprime `ReferenceError: Cannot access 'propina' before initialization` y, justo antes, `cambio antes de su var: undefined`: la misma situación (leer antes de declarar) da un error con `let` y un `undefined` silencioso con `var`. Después del paso 4, el error desaparece y en su lugar aparece `undefined`. `caja.mjs` imprime `caja mañana: 3 pedido(s), 40.84 USD`, `caja tarde: 1 pedido(s), 20.05 USD` y `juntas: 60.89 USD`, y después `manana.centavos desde afuera: undefined` y las claves visibles `[ 'nombre', 'registrar', 'total', 'cantidad' ]`: el estado vive en la closure y no en el objeto. `npm test` corre también las pruebas del capítulo y debe terminar sin fallas.

> **En la práctica.** **Dónde viven las closures hoy.** Casi todo el código de interfaz que escribe un equipo es una closure: el manejador de un clic que usa una variable del componente donde nació, la función que se pasa a un temporizador, el *callback* que recuerda a qué pedido pertenece la respuesta del servidor. Funciones de bibliotecas muy usadas, como la que retrasa una acción hasta que el usuario deja de escribir (*debounce*), son una closure que guarda un temporizador entre llamada y llamada. Por eso los errores clásicos del oficio son los de este capítulo: un bucle con `var` que deja a todos los botones con el mismo valor, o una función que recuerda un dato viejo porque se creó antes de que cambiara. Los *callbacks* y el orden en que se ejecutan se explican en el [capítulo 6](https://aaramirez.github.io/javascript/06-event-loop.html).

## `this`: las cuatro reglas y las flechas

> **Imagínalo así.** La palabra «yo» no nombra a nadie en particular: nombra a quien la dice. Si Amparo dice «yo» es Amparo, y si lo dice su vecino, es el vecino, aunque la palabra y la frase sean idénticas. `this` es el «yo» de una función: no está fijado cuando la función se escribe, sino que se decide **cuando se la llama**, según cómo se la llame.

Esto es lo contrario del alcance, que se decide al escribir. Dos cosas con apariencia parecida se resuelven de manera opuesta: los nombres de variables, por dónde está escrita la función; `this`, por cómo se llama. En Python, el equivalente es `self`, pero ahí es un parámetro explícito que el método recibe por nombre; en JavaScript es una palabra reservada que aparece sola.

Para saber quién es `this` en una función normal hay cuatro reglas, numeradas de 1 a 4, que se aplican en este orden (la flecha, que no entra en ellas, es la regla 0):

1. **`new`.** Si se llama con `new Pedido(105)`, `this` es el objeto nuevo que `new` acaba de crear (el [capítulo 4](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html) explica sus pasos).
2. **Explícito.** Si se llama con `call`, `apply` o `bind`, `this` es el primer argumento que se les pasó.
3. **Método.** Si se llama como `pedido.describir()`, `this` es lo que está **antes del punto**, aquí `pedido`.
4. **Por omisión.** Si no se cumple ninguna, `this` es `undefined` en **modo estricto** (*strict mode*) o el objeto global en modo no estricto.

El **modo estricto** es una variante del lenguaje, de 2009, que convierte en errores algunas cosas que antes pasaban en silencio; se activa con `"use strict"`, y ya está activo siempre dentro de los módulos y de las clases. Por eso en el código moderno la regla 4 casi siempre da `undefined`.

Las **funciones flecha** no entran en las reglas: no tienen `this` propio, así que usan el del código que las rodea, el del lugar donde se escribieron. Es la regla 0 de la figura y del laboratorio, que numeran las reglas igual que este texto (0 flecha, 1 `new`, 2 explícito, 3 método, 4 por omisión).

*Diagrama: **Quién es `this`, como árbol de decisión.** Las reglas llevan el mismo número que en el texto y en el laboratorio (de 0 a 4). Se hacen las preguntas de arriba abajo y se para en la primera que se cumple: ¿es una flecha?, ¿se llamó con `new`?, ¿con `call`, `apply` o `bind`?, ¿como `objeto.metodo()`? Si ninguna, `this` es `undefined` (modo estricto) o el objeto global. El resultado de cada pregunta está a la derecha.* ([ver el diagrama](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html#03-diagrama-4))

El error más común con `this` es sacar un método de su objeto. Mira `this.mjs`:

```
const pedido = {
  id: 101,
  describir() {
    return this === undefined ? "this es undefined" : `this.id = ${this.id}`;
  },
};

pedido.describir();            // "this.id = 101": regla 3
const suelta = pedido.describir;
suelta();                      // "this es undefined": regla 4
[{ id: 102 }].map(pedido.describir);   // ["this es undefined"]: también regla 4
```

Al escribir `suelta()` no hay nada antes del punto, así que el método **ya no sabe** de qué pedido salió. Lo mismo pasa al pasar `pedido.describir` como callback: quien lo llama es `map`, no `pedido`. En modo estricto, `this.id` lanzaría `TypeError: Cannot read properties of undefined (reading 'id')`; en modo no estricto, `this` sería el objeto global y `this.id` daría `undefined` sin avisar, que es peor. Las salidas son dos: envolver la llamada en una flecha (`(p) => pedido.describir(p)`) o atar el método con `bind`, que se ve en la sección siguiente.

La flecha, en cambio, es la herramienta para el caso contrario: una función normal dentro de un método recibe su propio `this` y lo pierde, mientras que una flecha conserva el del método. En `this.mjs`, `conFlecha()` devuelve `101` y `conFuncion()`, que usa una función normal dentro de `map`, devuelve `undefined` (el archivo comprueba `this` para no lanzar el error).

> **Laboratorio interactivo: ¿Quién es `this`? La misma función llamada de cinco maneras**
>
> Elige el modo (estricto o no estricto) y una manera de llamar la función `describir`. El laboratorio ejecuta de verdad la llamada, dice qué valió `this` y enciende en la lista de reglas la que lo decidió. Mira qué pasa con la función suelta en cada modo, y cómo la flecha dentro de un método hereda el `this` del método.
>
> El laboratorio ejecuta de verdad cada llamada en tu navegador, con el modo que elijas, y te dice qué valió `this` y por qué.
>
> Se usa en la página: https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html#03-lab-2

### Práctica (en el navegador): Mira `this` y las cajas de una closure en las herramientas de desarrollo

Vas a usar la consola del navegador y su depurador. Abre una pestaña cualquiera (o `about:blank`) y las herramientas de desarrollo: F12 o Ctrl+Mayús+J en Chrome y Edge, Cmd+Opción+J en macOS, Ctrl+Mayús+K en Firefox. Pega este código en la consola y pulsa Enter (si repites el ejercicio, recarga la pestaña antes):

```
function suelta() { return this; }
console.log(suelta() === window);
console.log((function () { "use strict"; return this; })());

function crearCaja() {
  let centavos = 0;
  return function registrar(monto) {
    debugger;
    centavos = centavos + monto;
    return centavos;
  };
}
const manana = crearCaja();
manana(500);
```

1. Mira lo que imprimieron las dos primeras líneas de la consola.
2. Con las herramientas abiertas, la sentencia `debugger` detiene la ejecución dentro de `registrar`. En la pestaña **Sources** (en Firefox, **Debugger**) mira el panel de alcances, llamado **Scope** (en Firefox, **Scopes**).
3. Despliega cada sección: la local, la del cierre (algo como `Closure (crearCaja)`), la de script y la global.
4. Reanuda la ejecución (F8) y vuelve a escribir `manana(1250)` en la consola. Cuando se detenga otra vez, mira de nuevo el valor de `centavos` en la caja de la closure.

**Qué observar:** las dos primeras líneas imprimen `true` y `undefined`: una función suelta recibe el objeto global en modo no estricto (la consola es un script suelto) y `undefined` en modo estricto. En el panel de alcances, la sección local trae `monto` (y `this`), la de la closure trae `centavos` con su valor, y más afuera aparecen dos secciones más. En Chrome, el `const manana` de la consola está en la sección **Script**, no en la global, porque `let` y `const` de un script no se vuelven propiedades de `window`; la sección **Global** muestra `crearCaja` (una `function` suelta sí es propiedad de `window`). Otros navegadores pueden nombrar o repartir esas secciones de otra manera. Son las cajas del visualizador de alcances, dibujadas por el propio navegador. En la segunda parada `centavos` vale `500`, no `0`: la caja que recuerda `registrar` conservó el valor entre las dos llamadas.

## `call`, `apply` y `bind`

Las tres funciones son métodos de **toda** función, y sirven para decidir `this` a mano (la regla 2):

```
function describir(prefijo) { return `${prefijo}: pedido ${this.id}`; }

describir.call({ id: 103 }, "Entregado");      // "Entregado: pedido 103"
describir.apply({ id: 104 }, ["Cancelado"]);   // "Cancelado: pedido 104"
const atada = describir.bind({ id: 106 });
atada("Pendiente");                            // "Pendiente: pedido 106"
```

**`call`** ejecuta la función ahora, con `this` en el primer argumento y los demás argumentos uno por uno. **`apply`** hace lo mismo, pero recibe los argumentos en un arreglo; desde que existe el operador de propagación (*spread*, `describir.call(obj, ...argumentos)`) casi no se usa. **`bind`** no ejecuta nada: devuelve una **función nueva** con `this` fijo y, opcionalmente, con los primeros argumentos ya puestos (`describir.bind(obj, "Entregado")`). Es la manera de arreglar el callback perdido: `[1, 2].map(pedido.describir.bind(pedido))` conserva `this`.

Una función atada se queda atada: `atada.call({ id: 1 })` sigue usando `{ id: 106 }`, porque `bind` gana a `call`. Y `new` sí le gana a `bind`: llamar `new atada()` crea un objeto nuevo y descarta el `this` atado. Fijar argumentos de antemano con `bind` es una forma de **aplicación parcial** (*partial application*), que se retoma en el [capítulo 5](https://aaramirez.github.io/javascript/05-javascript-funcional.html).

Hoy se usan menos que antes, porque las flechas resuelven la mayoría de los casos en que se necesitaba `bind`, pero siguen apareciendo en bibliotecas y código existente, y entenderlas confirma la regla: `this` es lo que quien llama decide. Cómo funciona `this` dentro de una `class` se verá en el [capítulo 4](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html).

## Lo que te llevas

**La closure: datos privados que viven junto a la función que los usa.** El problema de Tienda Amparo era llevar la cuenta de la caja sin que nadie pudiera cambiarla de afuera, y la respuesta salió de dos ideas de este capítulo. Una función ve las variables del lugar donde está escrita (alcance léxico, en cajas anidadas), y si sale de ese lugar se lleva consigo esas variables (la closure). Por eso `crearCaja` puede guardar `centavos` en una variable que nadie más alcanza. Las otras piezas son los detalles que evitan sorpresas: `let` y `const` respetan los bloques y tienen zona muerta, `var` no; las declaraciones de función se elevan completas; y `this`, a diferencia de las variables, no se decide donde se escribe la función sino cuando se llama, con cuatro reglas y las flechas que no tienen `this` propio. Con esto, el [capítulo 4](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html) ya puede explicar los objetos y la cadena de prototipos.

## Pruébate

### Pruébate

- **¿Por qué `function f(x = [])` en JavaScript no tiene el problema de Python de compartir la lista entre llamadas?**
  Respuesta: Porque el valor por defecto se calcula en cada llamada, no una sola vez al definir la función; cada llamada sin argumento recibe un arreglo nuevo.
- **¿Qué valen `typeof mensaje` fuera del `if` donde se declaró un `const mensaje`, y `typeof propina` antes de su `let propina`?**
  Respuesta: Lo primero da `"undefined"`, porque el nombre no existe en ese alcance. Lo segundo lanza `ReferenceError`, porque el nombre existe pero está en la zona muerta temporal.
- **¿Por qué un bucle `for (var i = 0; i < 3; i++)` que guarda flechas `() => i` da `[3, 3, 3]`, y con `let` da `[0, 1, 2]`?**
  Respuesta: Con `var` hay una sola `i` para todo el bucle, y las tres flechas la leen cuando ya vale 3. Con `let` cada vuelta tiene su propia `i`, y cada flecha recuerda la de su vuelta.
- **¿Por qué `manana.centavos` da `undefined` si `registrar` puede cambiarlo?**
  Respuesta: Porque `centavos` no es una propiedad del objeto: es una variable del entorno de `crearCaja`, que solo ven las funciones creadas dentro de ella, como `registrar`, `total` y `cantidad`.
- **En `const suelta = pedido.describir; suelta()`, ¿por qué `this` ya no es `pedido`?**
  Respuesta: Porque `this` se decide al llamar, y `suelta()` no tiene nada antes del punto. Se aplica la regla por omisión: `undefined` en modo estricto o el objeto global en modo no estricto.
- **¿Por qué `atada.call({ id: 1 })` no cambia el `this` de una función creada con `bind`?**
  Respuesta: Porque `bind` devuelve una función con `this` fijo para siempre; `call` y `apply` no pueden cambiarlo. Solo `new` lo ignora.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué cambia el modo estricto (`"use strict"`), además de lo que pasa con `this`?
   Pista: busca «strict mode changes JavaScript».
2. ¿Qué son `WeakRef` y `FinalizationRegistry`, y por qué el momento en que se recoge la memoria no se puede predecir?
   Pista: busca «WeakRef FinalizationRegistry JavaScript».
3. ¿Qué es el alcance dinámico (*dynamic scope*) y en qué se diferencia del léxico?
   Pista: busca «lexical vs dynamic scope».
4. ¿Cuándo libera el motor la memoria de las variables que recuerda una closure?
   Pista: busca «JavaScript garbage collection closures».
5. ¿Qué es la currificación (*currying*) y qué relación tiene con `bind`?
   Pista: busca «currying vs partial application».

## Para saber más

### Para saber más

- [Closures](https://developer.mozilla.org/es/docs/Web/JavaScript/Closures) · la guía de MDN (MDN Web Docs, la documentación web de Mozilla) sobre closures, con el alcance léxico y los errores clásicos, en español
- [this](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Operators/this) · la referencia de MDN con todos los casos de this, en español
- [Elevación (hoisting)](https://developer.mozilla.org/es/docs/Glossary/Hoisting) · el glosario de MDN, con la zona muerta temporal, en español
- [Funciones flecha](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Functions/Arrow_functions) · lo que tienen y lo que no, en español
- [Ámbito de variables, closure](https://es.javascript.info/closure) · el capítulo de javascript.info sobre alcance léxico y entornos, con ejemplos paso a paso, en español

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

---

# El event loop

*Tienda Amparo pide sus pedidos a un servidor que tarda 800 milisegundos en responder. Mientras tanto el programa sigue escribiendo líneas, y el mensaje «llegaron los pedidos», aunque esté escrito antes, sale al final. Este capítulo explica por qué: JavaScript hace una sola cosa a la vez, y por debajo hay una pila, un entorno que espera y dos colas que deciden quién corre cuando la pila queda vacía. Entenderlo es lo que separa leer el orden del código de leer el orden en que de verdad se ejecuta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/06-event-loop.html.

## Un solo hilo: una cosa a la vez

Tienda Amparo tiene una función que pide los pedidos del día a un servidor. La respuesta tarda unos 800 milisegundos. Si el programa se quedara parado esperándola, la pantalla de la caja no respondería a ningún clic durante ese tiempo. Y no se queda parado, aunque JavaScript solo puede hacer una cosa a la vez. Cómo se resuelve esa aparente contradicción es todo este capítulo.

> **Imagínalo así.** Piensa en la caja de la tienda: Amparo cobra a un cliente a la vez, sin excepción. Cuando un cliente pide un producto que está en la bodega, ella no se va a buscarlo y deja la fila parada: le avisa al repartidor, que va a la bodega, y mientras tanto ella sigue cobrando al siguiente. Cuando el repartidor vuelve con el producto, se pone en la fila de «cosas por atender» y Amparo lo recibe apenas termina con el cliente que tiene enfrente. Amparo es el **hilo** (*thread*) de JavaScript: hace una cosa a la vez. La bodega y el repartidor son el entorno: esperan y trabajan afuera, sin ocupar la caja.

Un **hilo** (*thread*) es una línea de ejecución: una secuencia de instrucciones que el procesador sigue una tras otra. El código JavaScript de una página o de un programa de Node corre en **un solo hilo**: nunca hay dos líneas de tu código ejecutándose al mismo tiempo. Esto tiene una ventaja enorme, y es que dos funciones nunca se pisan entre sí, de modo que no hacen falta los candados y las sincronizaciones de otros lenguajes. La desventaja es que, mientras tu código corre, nada más puede correr. Una función que tarda tres segundos congela todo lo que dependa de ese hilo, incluidos los clics y el dibujo de la pantalla.

Entonces, ¿cómo atiende JavaScript muchas cosas a la vez? No las atiende a la vez: las **intercala**. Esa es la diferencia entre **concurrencia** (*concurrency*, varias tareas en curso que se turnan) y **paralelismo** (*parallelism*, varias tareas ejecutándose en el mismo instante en procesadores distintos). JavaScript es concurrente con un solo hilo. La espera (la red, el disco, un temporizador) no la hace JavaScript sino el entorno que lo rodea, el navegador o Node, y ese sí usa otros hilos y el sistema operativo por debajo. Python tiene un modelo parecido con `asyncio`: un solo hilo y un bucle de eventos que reparte turnos.

*Diagrama: **Un solo hilo, y la espera afuera.** Dos carriles en una línea de tiempo. Arriba, el hilo de JavaScript: ejecuta el script, que pide los pedidos al servidor, y sigue; después queda libre para atender clics y otros callbacks. Abajo, el entorno espera la respuesta del servidor durante unos 800 ms sin usar el hilo. Cuando la respuesta llega, el callback espera su turno en la cola y corre apenas el hilo está libre.* ([ver el diagrama](https://aaramirez.github.io/javascript/06-event-loop.html#06-diagrama-1))

El resto del capítulo tiene un objetivo: saber, mirando un fragmento de código, **en qué orden va a imprimir sus líneas**. Para eso hay que conocer las cuatro piezas que lo deciden: la pila, el entorno y las dos colas, con el event loop que las conecta. Los modelos de concurrencia de otros lenguajes (hilos, goroutines, actores) y cómo se comparan con este están en [Backend y APIs, capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html), y qué es un hilo para el sistema operativo, en [Sistemas operativos, capítulo 4](https://aaramirez.github.io/sistemas-operativos/04-hilos.html).

## La pila de llamadas

Cuando una función llama a otra, el motor tiene que acordarse de dónde volver. La estructura que lo recuerda es la **pila de llamadas** (*call stack*): una pila de **marcos** (*stack frames*), uno por cada función que está ejecutándose y no ha terminado. Se llama pila porque lo último que entra es lo primero que sale, como una pila de platos. El marco de la cima es el que se está ejecutando.

Cuando Amparo calcula el total de un pedido, el recorrido es este (simplificado):

```
function buscarProducto(codigo) { return PRODUCTOS.find((p) => p.codigo === codigo); }
function subtotalPedido(pedido) { /* … buscarProducto por cada línea … */ }
function totalPedido(pedido)    { /* … sub = subtotalPedido(pedido) … */ }

totalPedido(PEDIDOS[2]);
```

El script entra a la pila. Llama a `totalPedido`, que entra encima. Esta llama a `subtotalPedido`, que entra encima, y esta a `buscarProducto`. En ese momento hay cuatro marcos y el de la cima, `buscarProducto`, es el que corre. Cuando termina, sale de la pila y devuelve su resultado a quien lo llamó, `subtotalPedido`, que sigue desde donde se quedó. Así hasta que la pila queda vacía.

*Diagrama: **La pila de llamadas en cuatro momentos.** Cuatro columnas, de izquierda a derecha: en la primera solo está el script; en la segunda entra `totalPedido`; en la tercera, `subtotalPedido`; en la cuarta, `buscarProducto`, en la cima. La función de la cima es la que se ejecuta. Al terminar, cada una sale y el control vuelve a la de abajo. Una caja inferior muestra lo que pasa si una función se llama a sí misma sin parar: `RangeError: Maximum call stack size exceeded`.* ([ver el diagrama](https://aaramirez.github.io/javascript/06-event-loop.html#06-diagrama-2))

La pila tiene un tamaño máximo. Una función que se llama a sí misma sin condición de parada (una recursión infinita) la va llenando hasta que el motor se rinde con un error: `RangeError: Maximum call stack size exceeded`. Ese mensaje es el que aparece en la consola cuando un programa se queda en un ciclo de llamadas. La **traza** (*stack trace*, rastro de llamadas) que acompaña a todo error es una foto de la pila en el momento en que ocurrió: por eso lista las funciones de la más reciente a la más antigua.

Lo importante para lo que sigue es una regla: **mientras la pila no esté vacía, nada más corre**. Cada llamada se ejecuta hasta el final antes de que otra cosa pueda empezar. Esa propiedad se llama «ejecutar hasta terminar» (*run-to-completion*), y es lo que garantiza que dos funciones nunca se pisen.

## Las API del entorno: temporizadores, red y eventos

Si todo corriera solo en la pila, esperar sería imposible: no existe una instrucción de JavaScript que sea «espera 800 milisegundos» sin ocupar la pila. Lo que el lenguaje no trae lo ofrece el **entorno** (*host environment*), que es el navegador o Node: funciones que le piden a otro hilo, o al sistema operativo, que haga la espera. Son las **API del entorno** (*API*, de *Application Programming Interface*, interfaz de programación: el conjunto de funciones que una pieza ofrece para que otra las use; en el navegador se llaman *Web APIs*): `setTimeout` y `setInterval` (temporizadores), `fetch` (red), `addEventListener` (clics y teclas) y, en Node, las lecturas de archivos. No son parte del lenguaje JavaScript: `setTimeout` no está en la especificación del lenguaje, sino en la del navegador y en la documentación de Node.

El patrón es siempre el mismo. El código le entrega al entorno un **callback** (*callback*, la función que quiere que se llame cuando el trabajo termine) y sigue ejecutando:

```
console.log("1. pido los pedidos al servidor");
pedirPedidos({ demora: 100 }).then((pedidos) => {
  console.log("3. llegaron " + pedidos.length + " pedidos");
});
console.log("2. sigo con otra cosa mientras llegan");
```

`pedirPedidos` es el servidor simulado del curso: por dentro hace un `setTimeout` y devuelve una **promesa** (*promise*, un objeto que representa un resultado que todavía no llegó; el capítulo 7 la estudia a fondo). `pedirPedidos` termina enseguida, y el control pasa a la línea siguiente. Cuando pasan los 100 ms, es el entorno, no el código, quien se acuerda del callback. Es lo que imprime `cap06-event-loop/servidor.mjs` en el proyecto:

```
1. pido los pedidos al servidor
2. sigo con otra cosa mientras llegan
3. llegaron 6 pedidos
```

Una consecuencia directa: el **retraso** de un temporizador es un mínimo, nunca una garantía. `setTimeout(f, 100)` significa «no antes de 100 ms»; si la pila está ocupada cuando vence, el callback espera. Y `setTimeout(f, 0)` no significa «ahora»: significa «en cuanto se pueda, después de lo que ya está corriendo». En Node, un retraso menor que 1 se convierte en 1 ms; en los navegadores, tras cinco temporizadores anidados el mínimo sube a 4 ms.

Tampoco es el entorno quien ejecuta el callback. El entorno solo lo pone en la fila. Quién lo saca de ahí y lo mete a la pila es la pieza que da nombre al capítulo.

## La cola de tareas y la de microtareas

Cuando un temporizador vence, o llega una respuesta de red, o el usuario hace clic, el entorno tiene un callback listo para correr. No puede ponerlo directamente en la pila, porque quizá hay código corriendo. Lo deja en una **cola**: una fila donde el primero en llegar es el primero en salir. JavaScript tiene dos:

- La **cola de tareas** (*task queue*, a veces llamada *macrotask queue*) guarda los callbacks de temporizadores, de eventos del usuario y de red. Cada elemento es una **tarea** (*task*).
- La **cola de microtareas** (*microtask queue*) guarda los callbacks de las promesas (los de `then`, `catch` y `finally`), lo que sigue a cada `await` y lo que se pide con `queueMicrotask(f)`. Cada elemento es una **microtarea** (*microtask*).

Y entre las colas y la pila trabaja el **event loop** (*event loop*, bucle de eventos), un ciclo que se repite mientras el programa esté vivo y hace siempre lo mismo: mira si la pila está vacía; si lo está, saca algo de las colas y lo mete a la pila. La regla de la prioridad, que es la que explica casi todos los «misterios» de orden, tiene dos partes:

1. Cuando la pila queda vacía, el event loop **vacía por completo la cola de microtareas**, incluidas las que se agreguen mientras tanto.
2. Solo cuando no queda ninguna microtarea toma **una** tarea de la cola de tareas y la ejecuta.

*Diagrama: **Las piezas del event loop.** A la izquierda, la pila de llamadas, donde corre el código. Al centro, el entorno (navegador o Node) con temporizadores, red y eventos. A la derecha, la cola de microtareas (los `then` y los `await`) y la cola de tareas (temporizadores, red y clics). ① El código le pide trabajo al entorno con `setTimeout` o `fetch`. ② Al vencer, el entorno deja el callback en la cola de tareas. ③ Cuando una promesa se cumple, su `then` va a la cola de microtareas. ④ El event loop, cuando la pila está vacía, vacía primero las microtareas y después toma una tarea.* ([ver el diagrama](https://aaramirez.github.io/javascript/06-event-loop.html#06-diagrama-3))

Es el diagrama central del capítulo. Cada flecha corresponde a una frase que ya leíste: el código le pide trabajo al entorno, el entorno deja los callbacks en las colas, y solo el event loop los pasa a la pila. En Node, el mecanismo lo implementa una biblioteca llamada libuv, con varias fases por vuelta del ciclo; las ideas de este capítulo (la pila, las dos colas y la prioridad de las microtareas) valen igual.

> **Laboratorio interactivo: Animación del event loop: mira cómo se mueve cada llamada entre la pila y las colas**
>
> Elige un fragmento y avanza con Paso, o pulsa Iniciar para que corra solo. Cada traza se comprobó contra la ejecución real en Node 24, y lo que aparece en la consola al final es lo que imprime el programa de verdad. En cada paso mira la línea de código que se ejecuta, la pila de llamadas, el entorno, las dos colas y la consola. Empieza con «Un temporizador y una promesa»: observa que el callback del temporizador espera en la cola de tareas aunque venza enseguida, y que la microtarea de la promesa pasa primero. Después prueba «Una microtarea dentro de una tarea» y «async y await».
>
> Se usa en la página: https://aaramirez.github.io/javascript/06-event-loop.html#06-lab-1

Hay una excepción propia de Node que conviene conocer, porque confunde al comparar con el navegador. Node tiene una tercera cola, la de `process.nextTick(f)`, que corre antes que las microtareas de las promesas. En un archivo CommonJS (`.cjs`) el orden es `nextTick`, promesa, `queueMicrotask`; en un módulo ES (`.mjs`) es promesa, `queueMicrotask`, `nextTick`, porque el propio módulo se ejecuta dentro de una microtarea. El proyecto trae los dos archivos, `colas-de-node.mjs` y `colas-de-node.cjs`, y Node 24 imprime justo esos órdenes. En el navegador `process.nextTick` no existe, y para el resto de este capítulo no hace falta.

## El orden: código síncrono, microtareas y luego la siguiente tarea

Con las piezas en su lugar, el orden de ejecución de cualquier fragmento sale de una receta de tres pasos:

1. **Primero todo el código síncrono**: el script entero, línea por línea, hasta que la pila queda vacía. Lo que se pidió al entorno o a las promesas espera.
2. **Después, todas las microtareas**, por orden de llegada, hasta vaciar la cola. Si una microtarea agrega otra, también corre antes de seguir.
3. **Después, una tarea** de la cola de tareas. Al terminar vuelve al paso 2: se vacían otra vez las microtareas, y recién entonces sigue otra tarea.

Esta es la receta aplicada a `cap06-event-loop/orden-basico.mjs`:

```
console.log("A: pedido recibido");
setTimeout(() => console.log("D: aviso al repartidor"), 0);
Promise.resolve().then(() => console.log("C: existencias al día"));
console.log("B: fin del script");
```

El script imprime A, pide un temporizador de 0 ms, deja el `then` de una promesa ya cumplida en la cola de microtareas e imprime B. La pila queda vacía. El event loop vacía las microtareas: imprime C. Y solo después toma la tarea del temporizador: imprime D. La consola muestra A, B, C y D, en ese orden, aunque en el código aparezca D antes que C. Node 24 imprime exactamente eso.

*Diagrama: **El ciclo del event loop y un ejemplo.** A la izquierda, el diagrama de flujo: se ejecuta el script o una tarea; mientras haya microtareas se ejecutan una por una; en el navegador puede pintarse la pantalla; si hay tareas, se toma la más antigua y el ciclo vuelve a empezar; si no, se espera. A la derecha, el ejemplo `orden-basico.mjs`: el script imprime A y B, las microtareas imprimen C y una tarea imprime D.* ([ver el diagrama](https://aaramirez.github.io/javascript/06-event-loop.html#06-diagrama-4))

Dos detalles de la receta explican los casos que más sorprenden. El primero: una microtarea que nace **dentro de una tarea** corre antes de la tarea siguiente, aunque esa ya estuviera esperando. En `micro-en-tarea.mjs` hay dos temporizadores y el primero deja una promesa; la salida es `script`, `tarea 1`, `micro de la tarea 1`, `tarea 2`. El segundo: `await` parte una función en dos. Lo que está antes corre de forma síncrona, y lo que está después (la **continuación**, *continuation*) pasa a la cola de microtareas:

```
async function pedir() {
  console.log("2. pedir empieza");
  await null;
  console.log("4. pedir continúa");
}
console.log("1. antes");
pedir();
console.log("3. después");
```

La salida de `await.mjs` es 1, 2, 3 y 4, en ese orden: `pedir()` corre hasta el `await` e imprime el 2, vuelve al script para imprimir el 3, y solo cuando la pila queda vacía se ejecuta la continuación. Una `async function` no es magia: es una función que se pausa en cada `await` y se reanuda como microtarea. El capítulo 7 retoma `async` y `await` completos.

Hay un riesgo en la prioridad de las microtareas: si una microtarea agrega siempre otra, la cola nunca se vacía y ninguna tarea corre (tampoco se pinta la pantalla). Es una forma de congelar el hilo sin escribir un solo bucle.

### Práctica (en la terminal): Predice el orden y córrelo en Node

Vas a ejecutar los fragmentos del capítulo y a comprobar tu predicción contra lo que imprime Node. Necesitas Node 22 o más nuevo y el proyecto `tienda-js` ([tienda-js.zip](https://aaramirez.github.io/javascript/tienda-js.zip)). Antes de correr cada archivo, ábrelo, escribe en un papel el orden que esperas y después ejecútalo. Desde la carpeta `tienda-js`:

```
node cap06-event-loop/orden-basico.mjs
node cap06-event-loop/cadena.mjs
node cap06-event-loop/micro-en-tarea.mjs
node cap06-event-loop/await.mjs
node cap06-event-loop/servidor.mjs
node cap06-event-loop/colas-de-node.cjs
node cap06-event-loop/colas-de-node.mjs
```

1. Compara cada salida con tu predicción y anota dónde fallaste.
2. En `orden-basico.mjs`, cambia el `0` del `setTimeout` por `1000` y vuelve a correrlo.
3. En `cadena.mjs`, mueve la línea de `console.log("fin")` al principio del archivo y corre otra vez.
4. En `servidor.mjs`, cambia `demora: 100` por `demora: 0` y corre.
5. Compara las salidas de `colas-de-node.cjs` y `colas-de-node.mjs`: el mismo código, con el orden de `nextTick` cambiado.

**Qué observar:** en los cinco primeros casos lo síncrono sale primero, después las microtareas y por último las tareas. Con `1000`, la salida solo cambia en cuánto tarda en aparecer D; el orden es el mismo, porque el retraso decide cuándo entra la tarea, no su prioridad sobre el código síncrono. Con `demora: 0` el mensaje «3. llegaron 6 pedidos» sigue saliendo al final: incluso con 0 ms, el callback pasa por la cola y espera a que termine el script. Y con `console.log("fin")` al principio de `cadena.mjs`, «fin» sale primero, pero `then 1` y `then 2` siguen saliendo antes que los dos `timeout`. En los dos últimos, tras `script`, el `.cjs` imprime `nextTick`, `promesa` y `queueMicrotask`; el `.mjs` imprime `promesa`, `queueMicrotask` y `nextTick`.

> **Laboratorio interactivo: ¿En qué orden se imprime? Predice y luego ejecuta**
>
> Elige un fragmento, toca las letras en el orden en que crees que se imprimen y pulsa Ejecutar. El fragmento corre de verdad en tu navegador, con sus temporizadores y sus promesas, y el laboratorio compara tu predicción con lo que imprimió y explica el orden. Hay siete fragmentos, del más sencillo («un temporizador y una promesa») a uno que mezcla `setTimeout`, `async`/`await` y promesas. Si te equivocas, repite el fragmento y mira dónde falló tu regla.
>
> Se usa en la página: https://aaramirez.github.io/javascript/06-event-loop.html#06-lab-2

## Bloquear el hilo: lo que pasa con un bucle largo

Como solo hay un hilo, una función que tarda mucho en terminar deja a todo lo demás esperando: los temporizadores, los clics, el dibujo de la pantalla. A eso se le llama **bloquear el hilo** (*blocking the main thread*). `cap06-event-loop/bloqueo.mjs` lo provoca a propósito con un bucle que gira durante un segundo, y pide un temporizador de 100 ms antes de empezar:

```
function trabajar(ms) {
  const fin = performance.now() + ms;
  while (performance.now() < fin) { /* ocupado: no deja correr nada más */ }
}

setTimeout(() => { /* … imprime el retraso … */ }, 100);
trabajar(1000);
```

El temporizador venció a los 100 ms, pero su callback no pudo entrar a la pila hasta que el bucle terminó: llegó con más de 800 ms de retraso. Node 24 imprime `3. el temporizador llegó con más de 800 ms de retraso` después de la línea que dice que el bucle terminó. En un navegador pasa lo mismo, pero con consecuencias visibles: durante ese segundo la página no responde a clics, no se desplaza y no actualiza animaciones. Los navegadores llaman **tarea larga** (*long task*) a cualquier tarea que ocupa el hilo principal 50 ms o más, y las miden porque son la causa más común de una página que «se siente lenta».

*Diagrama: **Bloquear el hilo frente a dividir el trabajo.** Arriba, un bucle de 1000 ms: el hilo está ocupado de 0 a 1000 ms, y un temporizador de 100 ms que ya había vencido corre recién cerca del segundo, casi 900 ms tarde, mientras no se atiende ningún clic. Abajo, el mismo trabajo en tres trozos de 300 ms con un `setTimeout` entre trozo y trozo: el hilo queda libre un instante después de cada trozo, y el temporizador corre cerca de los 300 ms.* ([ver el diagrama](https://aaramirez.github.io/javascript/06-event-loop.html#06-diagrama-5))

La solución es el patrón del capítulo: **el trabajo largo se divide o se va a otro lado**. Dividirlo significa partirlo en trozos y dejar que el event loop respire entre uno y otro. `dividir.mjs` hace el mismo trabajo en tres trozos de 300 ms, y cada trozo programa el siguiente con `setTimeout(…, 0)`:

```
function trozo(n) {
  trabajar(300);
  console.log(`trozo ${n} listo`);
  if (n < 3) setTimeout(() => trozo(n + 1), 0);   // el siguiente trozo espera su turno en la cola de tareas
}
```

Entre trozo y trozo el hilo queda libre, y el temporizador de 100 ms, que ya estaba vencido, se cuela. La salida de Node 24 es `trozo 1 listo`, `el temporizador de 100 ms por fin corre`, `trozo 2 listo`, `trozo 3 listo`. Es una de las razones por las que `setTimeout(f, 0)` sigue vigente: no es «cero segundos», es «cuando termine lo que está corriendo». Ceder el turno de esta forma es lo que hacen las bibliotecas de interfaces cuando reparten un renderizado grande en varios pasos.

### Práctica (en la terminal): Bloquea el hilo y después divide el trabajo

Vas a correr el bucle largo y su versión dividida, y a medir con tus propios ojos qué cambia. Desde la carpeta `tienda-js`:

```
node cap06-event-loop/bloqueo.mjs
node cap06-event-loop/dividir.mjs
```

1. Corre `bloqueo.mjs` y lee las tres líneas, en el orden en que salen.
2. Abre el archivo y cambia `trabajar(1000)` por `trabajar(200)`; corre otra vez.
3. Corre `dividir.mjs` y mira en qué lugar de la salida aparece la línea del temporizador.
4. En `dividir.mjs`, cambia `if (n < 3)` por `if (n < 5)` y corre otra vez.

**Qué observar:** en `bloqueo.mjs` la línea 3, la del temporizador, sale después de la 2, aunque el temporizador se pidió antes de empezar el bucle y vencía a los 100 ms. Con `trabajar(200)` el retraso baja y deja de superar 800 ms: el programa imprime «poco retraso». En `dividir.mjs` la línea del temporizador aparece entre el trozo 1 y el 2, no al final: el hilo se liberó entre trozos. Con cinco trozos sigue apareciendo en el mismo lugar.

### Práctica (en el navegador): Congela una pestaña tres segundos, y observa el temporizador tardío

Vas a bloquear a propósito el hilo de una pestaña, que se recupera sola. Abre una pestaña cualquiera (o `about:blank`) y la consola de las herramientas de desarrollo: F12 o Ctrl+Mayús+J en Chrome y Edge, Cmd+Opción+J en macOS, Ctrl+Mayús+K en Firefox. Pega este código:

```
(() => {
  const inicio = Date.now();
  setTimeout(() => console.log("pedía 100 ms; llegó a los", Date.now() - inicio, "ms"), 100);
  while (Date.now() - inicio < 3000) { /* ocupado */ }
  console.log("el bucle terminó");
})();
```

1. Pega el código, pulsa Intro e inmediatamente intenta seleccionar texto o desplazar la página.
2. Espera a que termine y lee las dos líneas que imprime la consola.
3. Cambia `3000` por `300` y repite.

**Qué observar:** durante los tres segundos la pestaña no responde, porque el hilo está ocupado con el bucle. La consola imprime primero «el bucle terminó» y después la línea del temporizador, con un valor cercano a 3000 ms (algo más) en lugar de 100. Con `300` el retraso se nota menos. El orden de las dos líneas no depende del navegador: es la pila vaciándose antes de que la cola de tareas pueda entregar el callback.

## Web Workers en una línea

Si el trabajo es pesado de verdad y no se puede partir, existe otra salida: otro hilo. Un **Web Worker** (*Web Worker*, trabajador web) es un hilo aparte del navegador, con su propia pila, sus propias colas y su propio event loop, que corre un archivo de JavaScript sin tocar el del hilo principal. Los dos se comunican solo con mensajes: no comparten variables, y los datos del mensaje se copian.

```
const trabajador = new Worker("totales.js");
trabajador.postMessage(pedidos);                          // se copia al worker
trabajador.onmessage = (evento) => mostrar(evento.data);  // llega el resultado
```

*Diagrama: **Dos hilos, dos event loops, solo mensajes.** A la izquierda, el hilo principal con su pila y sus colas, que atiende la pantalla. A la derecha, el worker, con las suyas, que hace el cálculo largo. El principal envía `postMessage(pedidos)` y el worker responde con `postMessage(total)`; cada lado recibe el mensaje como un evento. Los datos se copian, no se comparten variables, y un worker no puede tocar la página.* ([ver el diagrama](https://aaramirez.github.io/javascript/06-event-loop.html#06-diagrama-6))

El worker no puede acceder a la página (el **DOM**, *Document Object Model*, el modelo de objetos de la página), y el mensaje de vuelta llega como un evento más, es decir, como una tarea en la cola del hilo principal. Node tiene el equivalente en el módulo `worker_threads`. Los workers son la forma de usar varios núcleos del procesador desde JavaScript; la comparación de este modelo con los hilos de otros lenguajes está en [Backend y APIs, capítulo 3](https://aaramirez.github.io/backend/03-concurrencia.html).

> **En la práctica.** Quien administra un servidor de Node sabe que un solo cálculo largo en el hilo principal retrasa a todos los clientes a la vez: mientras una petición saca cuentas, las demás esperan en la cola. La documentación oficial de Node tiene una guía entera, «Don't Block the Event Loop», con las reglas: evitar expresiones regulares catastróficas, no leer archivos grandes de forma síncrona y sacar los cálculos pesados a workers. En el navegador, el equivalente es la métrica **INP** (*Interaction to Next Paint*, de la interacción al siguiente dibujo), que mide cuánto tarda la página en responder a un clic, y las herramientas de rendimiento de Chrome marcan en rojo las tareas largas. El síntoma es el mismo en los dos lados: una cola que no avanza porque la pila no se vacía.

## Lo que te llevas

**No bloquear el hilo: el trabajo largo se divide o se va a otro lado.** El problema era entender por qué el mensaje «llegaron los pedidos» sale después de líneas que están escritas más abajo, y por qué un solo bucle puede congelar toda una página. La respuesta es un mecanismo de cuatro piezas. JavaScript corre en un solo hilo, con una **pila de llamadas** en la que cada función se ejecuta hasta terminar. Lo que espera (temporizadores, red, clics) lo atiende el **entorno**, que deja el callback en una de dos colas: la de **tareas** o la de **microtareas** (las promesas y lo que sigue a un `await`). Y el **event loop**, cuando la pila queda vacía, vacía primero todas las microtareas y después toma una sola tarea. De ahí sale la receta del orden: primero lo síncrono, luego las microtareas, luego la siguiente tarea. Y de ahí también la regla para escribir buen código: lo que ocupa la pila demasiado tiempo detiene todo lo demás, así que el trabajo largo se divide en trozos o se manda a otro hilo, como un worker. En el capítulo siguiente, las promesas y `async`/`await` aprovechan estas colas para que escribir código asíncrono se parezca a escribir código normal.

## Pruébate

### Pruébate

- **¿Por qué se dice que JavaScript es concurrente pero no paralelo?**
  Respuesta: Porque corre tu código en un solo hilo: nunca hay dos líneas ejecutándose al mismo tiempo (no hay paralelismo), pero varias tareas pueden estar en curso y turnarse (concurrencia), porque la espera la hace el entorno y los callbacks se intercalan.
- **¿Qué contiene la pila de llamadas y qué pasa cuando una función termina?**
  Respuesta: Un marco por cada función que se está ejecutando y no ha terminado, con la que corre ahora en la cima. Al terminar, su marco sale de la pila y el control vuelve a la función que estaba debajo.
- **¿Qué significa realmente `setTimeout(f, 0)`?**
  Respuesta: «Llama a `f` en cuanto se pueda, después de lo que ya está corriendo y después de las microtareas»: no es inmediato. El callback pasa por la cola de tareas y espera a que la pila quede vacía.
- **¿Qué cosas van a la cola de microtareas y cuáles a la de tareas?**
  Respuesta: Microtareas: los callbacks de `then`, `catch` y `finally`, lo que sigue a cada `await` y lo que se pide con `queueMicrotask`. Tareas: los callbacks de temporizadores, de eventos del usuario y de red.
- **¿Por qué en `Promise.resolve().then(() => console.log("C"))` y `setTimeout(() => console.log("D"), 0)` sale C antes que D?**
  Respuesta: Porque cuando la pila queda vacía el event loop vacía primero todas las microtareas (el `then`, C) y solo después toma una tarea de la cola de tareas (el temporizador, D).
- **¿Por qué el temporizador de 100 ms llega casi 900 ms tarde si antes corre un bucle de un segundo?**
  Respuesta: Porque el callback del temporizador solo puede entrar a la pila cuando está vacía, y el bucle la mantiene ocupada. El retraso de un temporizador es un mínimo, no una garantía.
- **¿Qué dos salidas tiene un trabajo largo que no debe bloquear el hilo?**
  Respuesta: Dividirlo en trozos, dejando que el event loop atienda lo demás entre uno y otro, o mandarlo a otro hilo, como un Web Worker (o un `worker_thread` en Node).

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Node usa libuv para su event loop: ¿cuáles son las fases de una vuelta y en cuál corre `setImmediate`?
   Pista: busca «libuv event loop phases timers poll check».
2. ¿Por qué el orden de `setImmediate` y `setTimeout(f, 0)` puede variar si se llaman desde el script principal, pero no dentro de un callback de lectura de archivo?
   Pista: busca «setImmediate vs setTimeout 0 Node».
3. ¿Cuándo corre `requestAnimationFrame` respecto a las tareas y a las microtareas?
   Pista: busca «HTML event loop processing model update the rendering».
4. ¿Qué umbral de INP considera «bueno» web.dev y cómo se mide en las herramientas de Chrome?
   Pista: busca «web.dev INP thresholds».
5. ¿Qué es un `SharedArrayBuffer` y qué permite hacer entre un worker y el hilo principal?
   Pista: busca «SharedArrayBuffer Atomics».

## Para saber más

### Para saber más

- [The Node.js Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick) · la guía oficial de Node sobre las fases del event loop, nextTick y setImmediate, en inglés
- [Don't Block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop) · la guía oficial de Node para no frenar el hilo principal, en inglés
- [Concurrencia y bucle de eventos](https://developer.mozilla.org/es/docs/Web/JavaScript/Event_loop) · MDN (Mozilla Developer Network) en español sobre la pila, el montículo y la cola de mensajes
- [Tasks, microtasks, queues and schedules](https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/) · el artículo de Jake Archibald con ejemplos que se pueden ejecutar y lo que cambia entre navegadores, en inglés
- [What the heck is the event loop anyway?](https://www.youtube.com/watch?v=8aGhZQkoFbQ) · la charla de Philip Roberts en la conferencia JSConf Europa de 2014, en video, en inglés
- [Using Web Workers](https://developer.mozilla.org/es/docs/Web/API/Web_Workers_API/Using_web_workers) · MDN en español: cómo crear un worker y comunicarse con él

---

# Asincronía: callbacks, promesas y async/await

*Los pedidos a domicilio de Tienda Amparo ya no viven en el programa: los guarda un servidor que tarda en responder y a veces no responde. Este capítulo muestra tres maneras de esperar ese resultado (callbacks, promesas y async/await), por qué la primera se volvió una escalera, cómo pedir varias cosas a la vez sin esperar de más, qué pasa con un error que nadie atrapa y cómo cancelar un pedido que ya no hace falta.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/07-asincronia.html.

Hasta el capítulo 5, los pedidos de Tienda Amparo estaban en una lista que ya vivía dentro del programa. Los pedidos a domicilio reales no: los guarda un servidor, y pedirlos toma tiempo (800 ms, dos segundos, o ninguna respuesta si el servidor está caído). En el capítulo 6 viste que JavaScript tiene un solo hilo y que no puede quedarse mirando la pantalla mientras espera: deja un aviso, sigue con lo demás y el event loop lo llama cuando llega la respuesta. Este capítulo trata de **cómo se escribe ese aviso**. Usa el servidor simulado `pedirPedidos({ demora, falla })` de `tienda.mjs`, que responde con los seis pedidos del sábado 5 de diciembre de 2026 después de `demora` milisegundos, o se rechaza con `503: servidor no disponible` si `falla` es `true` (el número imita los códigos de estado de HTTP, *HyperText Transfer Protocol*, el protocolo de la web: 503 es «servicio no disponible»).

## Callbacks y el «infierno de callbacks»

> **Imagínalo así.** Piensa en el mostrador de una panadería a la hora pico. Pides tu pan y no esperas parado frente al horno: dejas tu número de teléfono, te vas a hacer otra cosa y la panadería te llama cuando está listo. Ese número de teléfono es un **callback** (*callback*, función de retorno): una función que le entregas a quien va a tardar, para que te la llame cuando tenga el resultado. Funciona bien para un pedido. Se complica cuando el pan lleva a pedir la leche, y la leche a pedir el café, y en cada paso puede salir «no hay».

Un callback es solo una función que se pasa como argumento. La convención de Node, desde sus primeros años (2009 en adelante), es que el callback recibe primero el error y después el resultado: `(error, resultado) => …`, el llamado *error-first callback*. Así se escribe, con esa convención, el trabajo de cierre de día de Amparo: pedir los pedidos, calcular las ventas, guardar el resumen en el servidor y mandarle un aviso. Cada paso necesita el resultado del anterior.

```
import { pedirPedidosCb, guardarResumenCb, enviarAvisoCb } from "./asincronia.mjs";

pedirPedidosCb({ demora: 400 }, (error, pedidos) => {
  if (error) return listo(error);
  const ventas = ventasDelDia(pedidos);
  guardarResumenCb({ ventas }, { demora: 400 }, (error, guardado) => {
    if (error) return listo(error);
    enviarAvisoCb(`ventas del día ${formatear(guardado.ventas)}`, { demora: 400 }, (error, aviso) => {
      if (error) return listo(error);
      listo(null, aviso);
    });
  });
});
```

`ventasDelDia` y `formatear` vienen de `tienda.mjs`. Con tres pasos ya hay tres niveles de sangría, tres veces el mismo `if (error)` y un camino de lectura que baja en escalera hacia la derecha. Con ocho pasos es ilegible: de ahí el nombre «infierno de callbacks» (*callback hell*) o «pirámide de la perdición» (*pyramid of doom*). La sangría es el síntoma. Hay dos problemas más profundos.

El primero es el **error**: no hay un lugar único donde atraparlo. Un `try`/`catch` alrededor de `pedirPedidosCb(...)` no sirve de nada, porque cuando el callback corre, la llamada ya terminó hace rato y su `catch` ya no está en la pila (capítulo 6). Cada nivel tiene que revisar `error` por su cuenta, y olvidar un `if` deja pasar un error en silencio.

El segundo es la **inversión de control** (*inversion of control*): al pasar el callback entregas el control. Quien lo recibe decide cuándo llamarlo, cuántas veces y con qué. Una biblioteca mal escrita puede llamarlo dos veces (y Amparo recibe dos avisos), no llamarlo nunca (el programa se queda esperando) o llamarlo unas veces de inmediato y otras más tarde. Con una función propia de tres líneas eso se controla; con la de un tercero, no.

*Diagrama: **La escalera y la fila.** A la izquierda, los tres pasos con callbacks: cada paso vive dentro del anterior, la sangría crece hacia la derecha y el mismo `if (error)` se repite en cada nivel (en rojo). A la derecha, los mismos tres pasos con `async`/`await`: una fila, de arriba hacia abajo, con un solo `try`/`catch` alrededor que cubre todos los pasos. El trabajo es el mismo; cambia la forma en que se lee y dónde se atrapa el error.* ([ver el diagrama](https://aaramirez.github.io/javascript/07-asincronia.html#07-diagrama-1))

## Promesas: pendiente, cumplida y rechazada

> **Imagínalo así.** Cuando pagas en la panadería te dan un **ticket con número**. El ticket no es el pan: es la promesa de que el pan va a llegar. Mientras tanto puedes guardarlo en el bolsillo, pasárselo a otra persona o decidir qué harás cuando llegue («cuando esté listo, lo llevo a casa de mi vecina»). El ticket tiene tres estados posibles: **pendiente** (el pan se está horneando), **cumplido** (aquí está tu pan) o **rechazado** (se acabó la harina). Una vez cumplido o rechazado, no cambia: un ticket no se «des-cumple».

Una **promesa** (*promise*) es un objeto que representa un resultado que todavía no existe. Nació como idea en la comunidad de JavaScript (la especificación de bibliotecas Promises/A+ es de 2012) y entró al lenguaje en ES2015 (la edición de 2015 del estándar; capítulo 1). Tiene exactamente tres estados: **pendiente** (*pending*), **cumplida** (*fulfilled*, con un valor) y **rechazada** (*rejected*, con una razón, normalmente un `Error`). Cumplida o rechazada se llama **asentada** (*settled*) y ya no cambia nunca. Esa inmutabilidad es la ventaja sobre el callback: la promesa es un valor que puedes pasar de mano en mano, y quien la reciba no puede hacerla cumplir dos veces ni cambiar su resultado.

Así se crea una promesa: la función que recibe el constructor (el «ejecutor», *executor*) recibe dos funciones, una para cumplirla y otra para rechazarla. Esto es, casi tal cual, lo que hace `pedirPedidos` en `tienda.mjs`:

```
function pedirPedidos({ demora = 800, falla = false } = {}) {
  return new Promise((resolver, rechazar) => {
    setTimeout(() => (falla ? rechazar(new Error("503: servidor no disponible"))
                             : resolver(structuredClone(PEDIDOS))), demora);
  });
}
```

Quien la usa no pasa un callback a la función: recibe la promesa y le **engancha** lo que quiere hacer con `.then`. Y `.then` tiene una regla que conecta con el capítulo anterior: aunque la promesa ya esté cumplida, el código de `.then` **nunca** corre en el acto. Se encola como microtarea y corre cuando termina el código síncrono actual. Por eso el orden es siempre el mismo, y es el orden del que hablaba el capítulo 6.

*Diagrama: **Los tres estados de una promesa.** Nace **pendiente** (azul). Llamar a `resolver(valor)` la pasa a **cumplida** (verde, con su valor); llamar a `rechazar(error)` o lanzar un error dentro del ejecutor la pasa a **rechazada** (rojo, con su razón). Las dos flechas son de un solo sentido: una promesa asentada no vuelve a pendiente ni cambia de estado. Los `.then` enganchados a una promesa cumplida corren como microtareas con el valor; los `.catch` enganchados a una rechazada, con el error. Se puede enganchar un `.then` antes o después de que se asiente: recibe el mismo resultado.* ([ver el diagrama](https://aaramirez.github.io/javascript/07-asincronia.html#07-diagrama-2))

### Práctica (en el navegador): Mira los estados de una promesa en la consola

Vas a crear promesas a mano y ver cuándo cambian de estado y cuándo corre cada `.then`. Abre la consola de las herramientas de desarrollo (F12 o Ctrl+Mayús+J en Chrome y Edge, Cmd+Opción+J en macOS, Ctrl+Mayús+K en Firefox) en una pestaña cualquiera o en `about:blank`. Pega este código:

```
const espera = (ms, valor) => new Promise((resolver) => setTimeout(() => resolver(valor), ms));
const p = espera(1000, "listo");
console.log("1:", p);
p.then((valor) => console.log("3: then recibe", valor));
setTimeout(() => console.log("4:", p), 1500);
console.log("2: fin del código síncrono");
```

1. Mira en qué orden salen los cuatro mensajes y cuánto tarda cada uno.
2. Pega esta línea sola y mira lo que la consola escribe en rojo: `Promise.reject(new Error("503: servidor no disponible"))`.
3. Ahora pega esta, con el error atrapado: `Promise.reject(new Error("503: servidor no disponible")).catch((e) => console.log("atrapado:", e.message))`.

**Qué observar:** el mensaje 1 muestra `Promise {<pending>}` y el 2 sale antes que el 3: el código síncrono termina siempre antes de que corra un `.then`. Un segundo después sale el 3, y a los 1,5 segundos el 4 muestra `Promise {<fulfilled>: 'listo'}`: la misma promesa, ya asentada. En el paso 2 la consola escribe `Uncaught (in promise) Error: 503: servidor no disponible`: una promesa rechazada que nadie atrapó (la sección «Errores asíncronos que nadie atrapa» vuelve sobre eso). En el paso 3 no hay nada en rojo: el `.catch` recibió el error.

## Encadenar con `then` y atrapar con `catch`

El truco que arregla la escalera es que `.then` **devuelve otra promesa**. Lo que devuelve el callback de `.then` se convierte en el valor de esa nueva promesa; y si lo que devuelve es a su vez una promesa, la nueva espera a que esa se asiente. Así los pasos dejan de anidarse y se alinean. Aquí `guardarResumen` y `enviarAviso` son las versiones con promesas de `asincronia.mjs` (el ejemplo de callbacks importaba las `Cb`), y `ventasDelDia` y `formatear` siguen viniendo de `tienda.mjs`:

```
pedirPedidos({ demora: 400 })
  .then((pedidos) => guardarResumen({ ventas: ventasDelDia(pedidos) }, { demora: 400 }))
  .then((guardado) => enviarAviso(`ventas del día ${formatear(guardado.ventas)}`, { demora: 400 }))
  .then((aviso) => console.log(aviso))
  .catch((error) => console.log(`error: ${error.message}`))
  .finally(() => console.log("fin"));
```

Los tres pasos en fila, y un solo `.catch` al final. Si `pedirPedidos` se rechaza, la cadena **salta** los dos `.then` siguientes (no tienen un manejador para el error) y cae en el primer `.catch` que encuentre. El mismo `.catch` atrapa también un error lanzado con `throw` dentro de cualquier `.then`. Y `.finally` corre al final en cualquier caso, sin recibir nada: sirve para cerrar lo que se abrió (ocultar un «cargando…», por ejemplo).

La trampa más común es **olvidar el `return`**. Si el callback de un `.then` arma la promesa del paso siguiente pero no la devuelve, la cadena no la espera: el siguiente `.then` corre de inmediato con `undefined` y el error de ese paso queda sin atrapar. En la cadena de arriba, las flechas de una sola expresión devuelven sin escribir `return`; en cuanto uses llaves `{ … }`, el `return` hace falta.

*Diagrama: **Una cadena de promesas y el camino del error.** Arriba, el camino feliz: `pedirPedidos`, `.then(guardarResumen)`, `.then(enviarAviso)` y `.then(console.log)`, cada uno entregando su valor al siguiente. Abajo, el `.catch`. Si el primer paso se rechaza (flecha roja punteada), los `.then` intermedios se saltan y el error baja directo al `.catch`; si el error ocurre en el segundo, se salta solo lo que queda. Al final, `.finally` corre por cualquiera de los dos caminos. Una sola trampa de error cubre toda la cadena.* ([ver el diagrama](https://aaramirez.github.io/javascript/07-asincronia.html#07-diagrama-3))

## `async` y `await`

La cadena es mucho mejor que la escalera, pero sigue sin parecerse al código que lees todos los días: las variables de un paso no están a la vista en el siguiente y el error vive en un método aparte. `async` y `await`, que llegaron con ES2017 (la edición de 2017 del estándar), escriben lo mismo, con promesas por debajo, como código en fila:

```
export async function resumenConAsync({ demora = 400, falla = "ninguno" } = {}) {
  const pedidos = await pedirPedidos({ demora, falla: falla === "pedir" });
  const guardado = await guardarResumen({ ventas: ventasDelDia(pedidos) }, { demora, falla: falla === "guardar" });
  return enviarAviso(`ventas del día ${formatear(guardado.ventas)}`, { demora });
}

try {
  console.log(await resumenConAsync());
} catch (error) {
  console.log(`error: ${error.message}`);
} finally {
  console.log("fin");
}
```

Hay dos reglas, y con ellas se entiende todo:

- Una función `async` **siempre devuelve una promesa**. Lo que escribes con `return` se convierte en el valor con que se cumple; un `throw` o un error que se escapa la rechaza.
- `await` **pausa esa función**, no el hilo. Delante de una promesa, `await` suspende la función hasta que la promesa se asiente y devuelve su valor (o lanza su error, que el `try`/`catch` de siempre atrapa). Mientras tanto el hilo queda libre y el event loop atiende lo demás. Lo que viene después del `await` corre como una microtarea, igual que un `.then` (el mismo orden que ya viste en el capítulo 6). Dentro de módulos, `await` también se puede escribir fuera de una función; eso se llama *top-level await* y el [capítulo 8](https://aaramirez.github.io/javascript/08-modulos.html) lo explica.

El `try`/`catch` vuelve a funcionar porque el error **llega por el mismo camino que el valor**: `await` convierte «promesa rechazada» en «excepción». Es el punto donde el código asíncrono deja de parecer un caso aparte.

Una comparación con Python, por si lo conoces: `async def` y `await` se parecen mucho a los de `asyncio`, con una diferencia que sorprende. En Python, llamar a una corrutina (*coroutine*: una función que se puede pausar y reanudar) no la ejecuta hasta que alguien la espera o la agenda; en JavaScript, una promesa **ya está en marcha** desde el momento en que se crea. Por eso en JavaScript es fácil pedir dos cosas a la vez (la sección siguiente) y fácil, también, olvidar esperar una.

> **Laboratorio interactivo: El mismo trabajo de cierre en los tres estilos**
>
> Elige el estilo (callbacks, promesas o `async`/`await`), qué tan lento responde el servidor y dónde falla: en ninguna parte, al pedir los pedidos o al guardar el resumen. Pulsa «Ejecutar»: el laboratorio corre de verdad los tres pasos (pedir, guardar, avisar) con temporizadores reales y escribe cada mensaje con el tiempo en que ocurrió. Compara el resultado de los tres estilos: es el mismo.
>
> El laboratorio corre de verdad los tres pasos con temporizadores reales (los tiempos que ves se miden en tu navegador y varían unos milisegundos). El código que se muestra es el de cada estilo; las funciones del servidor simulado son las de `tienda.mjs`.
>
> Se usa en la página: https://aaramirez.github.io/javascript/07-asincronia.html#07-lab-1

## En paralelo: `Promise.all`, `allSettled`, `race` y `any`

Los tres pasos de arriba dependen unos de otros, así que esperan en fila. Pero a veces lo que se pide es independiente: Amparo quiere cargar, al abrir el tablero de la mañana, los pedidos, los productos y la lista de repartidores. Esperar uno tras otro suma los tiempos; pedirlos juntos solo espera al más lento. Con `await`, el error típico es escribirlo en fila por costumbre:

```
const a = await traer(400);   // espera 400 ms...
const b = await traer(700);   // ...y recién entonces empieza este (700 ms más)
const c = await traer(300);   // ...y recién entonces este (300 ms más): 1,4 s en total
```

La solución es **arrancar las tres promesas antes de esperar ninguna**. Las promesas ya están en marcha desde que se crean; lo que hay que hacer es esperar al grupo. Para eso hay cuatro **combinadores** (*combinators*: funciones que combinan varias promesas en una sola), que reciben una lista de promesas y devuelven otra. La última columna dice en qué edición del estándar llegó cada uno (ES2015 (2015), ES2020 (2020) y ES2021 (2021) son ediciones anuales del estándar):

| Combinador | Se cumple cuando… | Se rechaza cuando… | Llegó con |
|---|---|---|---|
| `Promise.all` | todas se cumplen (con la lista de valores, en orden) | una se rechaza (al primer rechazo) | ES2015 |
| `Promise.allSettled` | todas se asientan, bien o mal (con una lista de `{ status, value }` o `{ status, reason }`) | nunca | ES2020 |
| `Promise.race` | la primera que se asienta se cumple | la primera que se asienta se rechaza | ES2015 |
| `Promise.any` | la primera que se **cumple** | todas se rechazan (con un `AggregateError`) | ES2021 |

La elección depende de qué quieres hacer con un fallo. `all` es «todo o nada»: el tablero de Amparo no sirve sin los pedidos, así que si uno falla, falla todo. `allSettled` es «dime cómo le fue a cada uno»: sirve cuando cada parte se puede mostrar o no por separado (si falla la lista de repartidores, el tablero igual se abre sin ella). `race` sirve, sobre todo, para poner un límite de tiempo (una promesa contra un temporizador). `any` es «el primero que funcione»: pedir lo mismo a dos servidores y quedarse con el que conteste bien.

Un detalle que sorprende: **ninguno cancela a los demás**. Cuando `Promise.all` se rechaza al primer error, las otras peticiones siguen su camino y terminan igual; solo que su resultado se descarta. Para cancelar de verdad hay que usar `AbortController` (última sección).

```
const traer = (demora, falla = false) => pedirPedidos({ demora, falla }).then(() => demora);

await Promise.all([traer(400), traer(700), traer(300)]);              // [400, 700, 300] en ≈ 0,7 s
await Promise.allSettled([traer(400), traer(700), traer(300, true)]); // fulfilled, fulfilled, rejected en ≈ 0,7 s
```

*Diagrama: **Uno tras otro frente a juntos.** Una línea de tiempo en segundos con los tres pedidos de 400, 700 y 300 ms. Arriba, con `await` en fila, cada barra empieza cuando termina la anterior: el total es la suma, 1,4 s. Abajo, con `Promise.all`, las tres barras empiezan en el segundo 0 y el total es el de la más larga, 0,7 s. La marca vertical muestra cuándo termina cada estrategia: el ahorro es el tiempo que las barras más cortas dejaban de esperar.* ([ver el diagrama](https://aaramirez.github.io/javascript/07-asincronia.html#07-diagrama-4))

*Diagrama: **Los cuatro combinadores con el mismo caso.** Tres pedidos: uno de 400 ms, uno de 700 ms y uno de 300 ms que falla. Cada fila muestra qué hace el combinador y a qué segundo termina: `all` se rechaza a los 0,3 s con el error del que falló; `allSettled` espera a los tres y devuelve cumplida, cumplida, rechazada a los 0,7 s; `race` se rechaza a los 0,3 s, porque el primero en asentarse fue el que falló; `any` ignora el fallo y se cumple a los 0,4 s con el primero que funcionó.* ([ver el diagrama](https://aaramirez.github.io/javascript/07-asincronia.html#07-diagrama-5))

> **Laboratorio interactivo: Secuencial frente a paralelo, y qué hace cada combinador**
>
> Tres pedidos al servidor simulado: 400, 700 y 300 ms. Elige cómo se piden (uno tras otro, `Promise.all`, `allSettled`, `race` o `any`) y si el de 300 ms falla. Pulsa «Ejecutar»: el laboratorio los pide de verdad y dibuja una barra por pedido en una línea de tiempo real, con el resultado de cada combinador.
>
> Los tres pedidos se hacen de verdad al servidor simulado (`pedirPedidos` de `tienda.mjs`) con temporizadores reales: las barras y los tiempos se miden en tu navegador y varían unos milisegundos.
>
> Se usa en la página: https://aaramirez.github.io/javascript/07-asincronia.html#07-lab-2

### Práctica (en la terminal): Corre los tres estilos y compara los tiempos

Vas a correr el cierre de día de Amparo en los tres estilos y a medir cuánto ahorra el paralelismo. Necesitas Node 22 o más nuevo y el proyecto `tienda-js` (se descarga de [tienda-js.zip](https://aaramirez.github.io/javascript/tienda-js.zip); no hace falta `npm install`). Desde la carpeta `tienda-js`:

```
node cap07-asincronia/resumen-callbacks.mjs
node cap07-asincronia/resumen-promesas.mjs
node cap07-asincronia/resumen-async.mjs
node cap07-asincronia/resumen-async.mjs pedir
node cap07-asincronia/resumen-async.mjs guardar
node cap07-asincronia/paralelo.mjs
```

Para medir el tiempo del paso 1, antepón el comando de tu sistema (aquí con `resumen-async.mjs`; haz lo mismo con los otros dos):

```
# Windows (PowerShell)
Measure-Command { node cap07-asincronia/resumen-async.mjs }

# macOS y Linux
time node cap07-asincronia/resumen-async.mjs
```

1. Corre los tres estilos: deben imprimir lo mismo. Mide cuánto tarda cada uno (son tres pasos de 400 ms): en PowerShell mira la línea `TotalSeconds`; en macOS y Linux, la línea `real`.
2. Corre `resumen-async.mjs` con `pedir` y con `guardar`, y compara el mensaje de error.
3. Corre `paralelo.mjs` y lee las dos tablas.
4. Abre `cap07-asincronia/paralelo.mjs` y, en `conFalla`, mueve el fallo al pedido más lento: cambia `traer(700)` por `traer(700, true)` y `traer(300, true)` por `traer(300)`. Corre el archivo otra vez. Al terminar, deshaz el cambio.

**Qué observar:** los tres estilos imprimen `aviso enviado: ventas del día 60.89 USD` y `fin` después de unos 1,2 segundos. Con `pedir` falla `503: servidor no disponible` y con `guardar` falla `500: no se pudo guardar el resumen`: el mismo `catch` recibe errores de pasos distintos, y el mensaje dice cuál. En `paralelo.mjs`, uno tras otro tarda ≈ 1,4 s y `Promise.all`, ≈ 0,7 s. Con el pedido de 300 ms caído, `all` y `race` se rechazan a ≈ 0,3 s; `allSettled` espera a ≈ 0,7 s y cuenta un rechazo; `any` se cumple a ≈ 0,4 s con el pedido de 400 ms. En el paso 4, el que falla es el más lento: `all` se rechaza a ≈ 0,7 s, `allSettled` cuenta cumplida, rechazada, cumplida a ≈ 0,7 s, y `race` y `any` se cumplen a ≈ 0,3 s con el pedido de 300 ms. Los tiempos varían unas décimas de una máquina a otra.

## Errores asíncronos que nadie atrapa

Una promesa rechazada sin ningún manejador es un error que nadie atrapó. JavaScript no lo sabe en el momento del rechazo (a lo mejor alguien le engancha un `.catch` un instante después), así que espera a que termine el turno actual del event loop y, si sigue sin manejador, lo declara un **rechazo no manejado** (*unhandled rejection*). Lo que pasa entonces depende del entorno:

- **Node** detiene el programa: desde Node 15 el modo por omisión es `throw`, que imprime el error con su traza y termina con código de salida 1. Antes (Node 14 y anteriores) solo avisaba, y el programa seguía como si nada.
- **El navegador** no se detiene: escribe `Uncaught (in promise)` en la consola, dispara el evento `unhandledrejection` de la ventana y la página sigue funcionando, posiblemente en un estado a medias.

Hay cuatro formas de que un error asíncrono se pierda, y las primeras son las más frecuentes porque no se ven:

1. **Olvidar el `.catch`**, o dejar una promesa suelta: `pedirPedidos({ falla: true })` sin enganchar nada. Es el «dispara y olvida» (*fire and forget*).
2. **Olvidar el `await` dentro de un `try`**. El `try`/`catch` solo atrapa lo que ocurre mientras el código está dentro del bloque; una promesa sin `await` falla después de que el bloque terminó, y el `catch` ya no está.
3. **Un `async` dentro de `forEach`**: `pedidos.forEach(async (p) => { await guardar(p); })`. `forEach` ignora la promesa que devuelve cada callback; ni espera a que terminen ni atrapa sus errores. Para esperar a todos, se usa `Promise.all(pedidos.map(guardar))`, o un `for…of` con `await` si deben ir en fila.
4. **Un rechazo en una rama que ya no se espera**: las promesas que `Promise.all` o `race` dejaron atrás siguen corriendo y, si fallan después, no tienen quién las atrape (los combinadores les enganchan un manejador interno, así que no llegan a ser «no manejadas», pero su error se pierde sin avisar).

Como red de seguridad, Node ofrece `process.on("unhandledRejection", …)` y el navegador `window.addEventListener("unhandledrejection", …)`. Sirven para **registrar** el error (mandarlo a una herramienta de monitoreo, por ejemplo), no para arreglarlo: el código que falló ya perdió su oportunidad de reaccionar. El arreglo está en el sitio donde se hace la llamada: `await` dentro del `try`, o un `.catch` al final de la cadena.

Los cuatro modos de `cap07-asincronia/sin-atrapar.mjs` provocan los dos primeros casos, instalan la red de seguridad y muestran el arreglo con `await`; la práctica de la sección siguiente los corre.

## `fetch` y cancelar con `AbortController`

`fetch` es la función que pide recursos a un servidor desde JavaScript, y devuelve una promesa. Existe en todos los navegadores y Node la trae como función global desde la versión 18 (estable desde la 21). Con ella, el servidor simulado del capítulo se vuelve un pedido de verdad: pide `datos/pedidos.json` y recibe la lista en **JSON** (*JavaScript Object Notation*, un formato de texto para datos que JavaScript lee con `respuesta.json()`). Hay tres detalles que confunden a casi todos los que empiezan:

1. **`fetch` solo rechaza ante un error de red.** Un servidor que responde con un código de estado HTTP de error, como `404` (no encontrado) o `500` (falla del servidor), es una respuesta recibida: la promesa **se cumple**, con un `Response` cuyo `ok` es `false`. Hay que revisar `respuesta.ok` (o `respuesta.status`) a mano. Se rechaza con un `TypeError` cuando no hubo respuesta: servidor apagado, sin Internet, un bloqueo de CORS (*Cross-Origin Resource Sharing*, intercambio de recursos entre orígenes).
2. **El cuerpo es otra promesa.** `respuesta.json()` (o `.text()`) lee el cuerpo y devuelve otra promesa, de modo que se necesitan dos `await`.
3. **El error del servidor viene en el cuerpo.** Muchos servicios devuelven los datos envueltos como `{ "data": [...] }` y los errores con un cuerpo parecido a `{ "error": { "codigo": "servidor-no-disponible", "mensaje": "…" }, "traceId": "…" }`, un patrón que aparece en algunos lineamientos de referencia para las API (*Application Programming Interface*, interfaz de programación de aplicaciones). Un buen cliente lee ese cuerpo y lanza un `Error` con su mensaje.

```
async function pedirJSON(url, { signal } = {}) {
  const respuesta = await fetch(url, { signal });
  if (!respuesta.ok) throw new Error(`${respuesta.status} en ${url}`);
  return respuesta.json();
}
```

Para **cancelar** un pedido que ya no hace falta (el usuario cerró la pantalla, o escribió otra letra en el buscador y la búsqueda anterior sobra), el estándar usa dos piezas. Un **`AbortController`** (*controlador de aborto*) crea una señal, `controlador.signal`, que se le pasa a `fetch` como `{ signal }`. Llamar a `controlador.abort()` rechaza la promesa de `fetch` con un error de nombre `AbortError`. Para el caso más común, el límite de tiempo, `AbortSignal.timeout(ms)` crea una señal que se aborta sola y cuyo error se llama `TimeoutError`. Cancelar solo corta la espera del cliente: el servidor puede haber terminado el trabajo igual, así que cancelar un `POST` (la petición HTTP que envía datos para crear algo) no lo deshace.

*Diagrama: **¿Qué pasa con la promesa de `fetch`?** El centro es la llamada `fetch(url, { signal })`. A la izquierda, lo que **cumple** la promesa: el servidor responde `200` (con `ok: true`) o responde `404` o `500` (con `ok: false`: llegó una respuesta, aunque sea mala). A la derecha, lo que la **rechaza**: la red falla (`TypeError: fetch failed`), se llama a `abort()` (`AbortError`) o vence `AbortSignal.timeout` (`TimeoutError`). Por eso `try`/`catch` no basta: hay que mirar `ok` también.* ([ver el diagrama](https://aaramirez.github.io/javascript/07-asincronia.html#07-diagrama-6))

### Práctica (en la terminal): Deja un error sin atrapar y cancela un pedido

Vas a provocar a propósito un error sin atrapar, a probar la red de seguridad y el arreglo, y a ver los cinco desenlaces de `fetch` de la figura, sin salir de tu computadora: `cancelar.mjs` levanta un servidor en `127.0.0.1` y le hace los pedidos. Desde la carpeta `tienda-js`:

```
node cap07-asincronia/sin-atrapar.mjs olvidado
node cap07-asincronia/sin-atrapar.mjs sin-await
node cap07-asincronia/sin-atrapar.mjs vigilar
node cap07-asincronia/sin-atrapar.mjs con-await
node cap07-asincronia/cancelar.mjs
```

Para el código de salida del paso 2, escribe esto justo después de cada comando de `sin-atrapar.mjs`:

```
# Windows (PowerShell)
echo $LASTEXITCODE

# macOS y Linux
echo $?
```

1. Corre los cuatro modos de `sin-atrapar.mjs`: mira qué imprime primero, dónde aparece la traza del error y si entra el `catch` de `sin-await`.
2. Averigua el código de salida de cada uno con el comando de arriba.
3. Corre `cancelar.mjs`, lee las cinco líneas que imprime y busca, en el código, cuál es el `fetch` de cada una.
4. Abre `cap07-asincronia/cancelar.mjs`, cambia el `500` de `AbortSignal.timeout(500)` por `3000` y vuelve a correrlo. Al terminar, deshaz el cambio.

**Qué observar:** en `olvidado` y en `sin-await` sale `fin del script` primero, y la traza de `Error: 503: servidor no disponible` aparece cien milisegundos después, cuando la promesa se rechaza; el programa termina con código 1, y en `sin-await` el mensaje `atrapado:` nunca sale. Con `vigilar`, el manejador global escribe `sin atrapar: 503: servidor no disponible` (y el código es 1 porque el programa lo fija con `process.exitCode`). Con `con-await`, el `catch` imprime `atrapado: 503: servidor no disponible` y el código es 0; ahí `atrapado:` sale antes que `fin del script` porque el `await` de nivel superior detiene el script hasta que la promesa se asienta, así que el resto del archivo corre después. En `cancelar.mjs`, la línea 1 imprime `200, 6 pedidos, ventas 60.89 USD`: el `fetch` y el cálculo de ventas con los mismos datos del capítulo. La línea 2 muestra un `404` con la promesa **cumplida** y `ok = false`. Las líneas 3 y 4 son los dos nombres de un pedido cancelado, `AbortError` (a mano) y `TimeoutError` (por tiempo). La línea 5 es el único rechazo por la red: `TypeError: fetch failed`. Con `3000`, el `/lento` responde a los 2 segundos, antes del límite, y la línea 4 desaparece.

> **Un caso real.** Un tablero de ventas de una cadena de tiendas de la región pide, al abrirse, cuatro cosas distintas: los pedidos del día, el inventario, las metas y las alertas. Con `await` en fila, el tablero tardaba la suma de las cuatro respuestas. Cuando lo pasaron a `Promise.allSettled`, la carga bajó a lo que tarda la más lenta, y como cada tarjeta se dibuja con el resultado que le tocó, una API caída ya no tumbaba todo el tablero: la tarjeta afectada mostraba «no disponible» con un botón de reintento, y las otras tres funcionaban. El buscador de productos hace algo parecido: cada letra lanza un `fetch`, y cuando el usuario escribe la siguiente se aborta la petición anterior con su `AbortController`, para que una respuesta lenta de «ar» no pise la respuesta de «arroz». Los dos casos son los de este capítulo: decidir qué esperar junto y qué cancelar.

## Lo que te llevas

**Escribir código asíncrono que se lee como síncrono, sin olvidar el error.** El problema era esperar un resultado que tarda sin congelar el hilo. El callback lo resolvió con un número de teléfono: una función que otro llama cuando termina, con el costo de la escalera, el error repetido en cada nivel y el control en manos ajenas. La promesa lo convirtió en un valor (pendiente, cumplida o rechazada, y ya no cambia) que se encadena con `.then` y se atrapa con `.catch`. `async`/`await` lo escribió en fila, con el `try`/`catch` de siempre, sabiendo que `await` pausa la función y no el hilo. Los pasos independientes se piden juntos con `all`, `allSettled`, `race` o `any`, según qué se quiera hacer con un fallo. Y el error que nadie atrapa (una promesa suelta, un `await` olvidado, un `forEach` con `async`) detiene a Node o se pierde en la consola del navegador, así que el `await` y el `catch` van en el sitio de la llamada. En el [capítulo 8](https://aaramirez.github.io/javascript/08-modulos.html), el código se parte en archivos, y el `await` de nivel superior y `import()` dinámico usan lo que aprendiste aquí.

## Pruébate

### Pruébate

- **¿En qué estados puede estar una promesa y desde cuáles puede cambiar?**
  Respuesta: Pendiente, cumplida y rechazada. Solo la pendiente cambia, una vez, a cumplida o a rechazada; una promesa asentada no vuelve atrás ni cambia de valor.
- **¿Por qué el código de un `.then` nunca corre en el mismo instante en que se engancha, aunque la promesa ya esté cumplida?**
  Respuesta: Porque se encola como microtarea y espera a que termine el código síncrono actual. Así el orden es siempre el mismo: primero el código síncrono, luego las microtareas.
- **¿Qué devuelve una función `async` y qué hace `await` con el hilo?**
  Respuesta: Siempre devuelve una promesa. `await` pausa solo esa función; el hilo queda libre para el event loop, y lo que sigue al `await` corre después como una microtarea.
- **Dos pedidos independientes de 400 y 700 ms: ¿cuánto tarda cada forma de esperarlos?**
  Respuesta: Uno tras otro con `await`, 1,1 segundos (400 más 700); juntos con `Promise.all`, 0,7 segundos, lo que tarda el más lento.
- **¿Qué combinador usarías para mostrar un tablero con tarjetas que se cargan por separado, aunque alguna falle?**
  Respuesta: `Promise.allSettled`: espera a todas y devuelve el resultado de cada una, cumplida o rechazada, sin rechazarse nunca.
- **¿Por qué un `try`/`catch` alrededor de `pedirPedidos({ falla: true })` sin `await` no atrapa el error?**
  Respuesta: Porque la promesa se rechaza después de que el bloque terminó. Sin `await`, la función no espera a la promesa y el `catch` ya no está activo cuando llega el rechazo.
- **¿Qué devuelve `fetch` cuando el servidor responde 404?**
  Respuesta: Una promesa que se cumple con un `Response` cuyo `ok` es `false` y cuyo `status` es 404. `fetch` solo se rechaza ante un error de red o una cancelación.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace `for await…of` y con qué tipo de objetos sirve?
   Pista: busca «JavaScript for await of async iterator».
2. ¿Qué problema resuelve `Promise.withResolvers()` frente a crear la promesa con `new Promise(…)`?
   Pista: busca «Promise.withResolvers».
3. ¿Qué es un *thenable* y por qué `await` y `Promise.resolve` lo aceptan?
   Pista: busca «thenable Promises/A+».
4. ¿Qué es el *debounce* (esperar a que el usuario deje de escribir antes de pedir) y en qué se diferencia de abortar la petición anterior? ¿Se pueden usar juntos?
   Pista: busca «debounce vs abort fetch search input».
5. ¿Qué es el reintento con retroceso exponencial (*exponential backoff*) y cuándo conviene al pedir datos a un servidor?
   Pista: busca «exponential backoff retry».

## Para saber más

### Para saber más

- [Usar promesas](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide/Using_promises) · la guía de MDN (Mozilla Developer Network, la documentación abierta de Mozilla) sobre promesas, encadenado y manejo de errores, en español
- [Promise](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Global_Objects/Promise) · la referencia de MDN con all, allSettled, race y any, en español
- [async function](https://developer.mozilla.org/es/docs/Web/JavaScript/Reference/Statements/async_function) · la referencia de MDN para async y await, en español
- [AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) · cómo cancelar un fetch, con ejemplos, en inglés
- [fetch()](https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch) · la referencia de fetch: cuándo se rechaza y cuándo no, en inglés
- [Promises/A+](https://promisesaplus.com/) · la especificación de 2012 que ordenó las promesas antes de que entraran al lenguaje, en inglés
- [Event: unhandledRejection](https://nodejs.org/api/process.html) · la documentación de Node sobre los rechazos no manejados y sus modos, en inglés
- [Concurrencia en Backend y APIs](https://aaramirez.github.io/backend/03-concurrencia.html) · los modelos de concurrencia comparados: hilos, event loop, goroutines y actores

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

---

# npm y el ecosistema de paquetes

*Tienda Amparo ya procesa sus pedidos con código propio, pero tarde o temprano alguien dice «para eso hay un paquete», y una línea en un archivo hace llegar código de decenas de desconocidos. Este capítulo explica qué es npm, qué dice el package.json, por qué los números de versión tienen forma de rango y qué hace el archivo de bloqueo, cómo se arma el árbol de dependencias dentro de node_modules, en qué se distinguen pnpm y Yarn y cómo la cadena de suministro se volvió un riesgo real. Termina con una lista corta para decidir si un paquete merece entrar.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/09-npm.html.

## npm, el registro de paquetes más grande del mundo

La caja de Tienda Amparo ya imprime el ticket de cada pedido, pero las columnas salen torcidas: los importes de distinto largo no se alinean. Alguien le sugiere a Amparo «instala `left-pad`, que rellena un texto a la izquierda hasta que mida lo que pides». Con una línea de la terminal el código ajeno llega al proyecto y funciona. Este capítulo trata de lo que pasa entre esa línea y el resultado, porque ahí está casi todo lo bueno y casi todo lo peligroso de JavaScript hoy.

> **Imagínalo así.** Piensa en un mayorista de piezas. En lugar de fabricar cada tornillo, haces un pedido por catálogo y llega una caja. Pero cada pieza viene con su propia lista de piezas que a su vez vienen de otros proveedores, y tú solo conoces al primero. El catálogo es el registro; el pedido, el `package.json`; y las cajas dentro de las cajas, el árbol de dependencias que ocupa el resto del capítulo.

**npm** (*Node Package Manager*, gestor de paquetes de Node) son tres cosas con el mismo nombre. Es un **registro** (*registry*): un servidor público, `registry.npmjs.org`, donde cualquiera publica **paquetes** (*packages*), carpetas de código con un nombre único. Es un **programa de línea de comandos**, `npm`, que viene incluido con Node y que descarga, instala y publica paquetes. Y fue una empresa, npm, Inc., que GitHub (de Microsoft) compró y [anunció el 16 de marzo de 2020](https://github.blog/2020-03-16-npm-is-joining-github/); hoy el registro lo opera GitHub. Nació en 2010, un año después de Node, porque un entorno que corría JavaScript fuera del navegador necesitaba una manera de repartir bibliotecas, como `pip` y PyPI lo son para Python.

Cuántos paquetes hay no tiene una respuesta oficial: npm no publica una cifra oficial. El endpoint de replicación del registro (`replicate.npmjs.com/registry/`) informaba unos 4,7 millones de documentos el 11 de diciembre de 2026, y lo que cuente como paquete depende de cómo se traten los abandonados y los retirados. Lo importante es la escala: casi cualquier cosa que se te ocurra ya tiene un paquete, y casi cualquier paquete tiene a su vez dependencias.

Un paquete se identifica por su nombre (`express`) y, si lo publica una organización, por un **alcance** (*scope*) con arroba: `@eslint-community/eslint-utils`. Dentro del registro, cada paquete tiene muchas **versiones** publicadas e inmutables: una vez que `chalk@5.4.0` existe, su contenido no cambia. Lo que sí se puede es publicar una versión nueva o retirar una (más en la sección sobre cadena de suministro).

*Diagrama: **Lo que hace `npm install`, en cinco pasos.** Arriba, de izquierda a derecha: el `package.json` del proyecto con la dependencia `chalk` en el rango `^5.4.0`, el programa `npm` y el registro. El paso 1 es que npm lee lo que pide el proyecto; el 2, que le pregunta al registro qué versiones de `chalk` existen; el 3, que el registro devuelve la lista y el paquete comprimido con su hash. Abajo: en el paso 4 npm anota en `package-lock.json` la versión exacta que eligió (5.6.2) y en el 5 descomprime el código en `node_modules/`. Una nota dice que, con un archivo de bloqueo existente, el paso 2 se salta.* ([ver el diagrama](https://aaramirez.github.io/javascript/09-npm.html#09-diagrama-1))

### Práctica (en la terminal): Pregúntale al registro sin instalar nada

Vas a leer datos de paquetes reales con `npm view`, que solo consulta el registro: no instala ni cambia nada en tu computadora. Necesitas Node con npm (el [capítulo 1](https://aaramirez.github.io/javascript/01-historia.html) explica cómo instalarlo). Puedes correrlos desde cualquier carpeta.

```
npm view express version
npm view express dependencies
npm view left-pad deprecated
npm view chalk dist-tags
```

1. Cuenta los nombres de paquete que imprime `npm view express dependencies` (una por línea, sin contar las llaves): son las dependencias directas de `express`.
2. Lee el mensaje de `left-pad`: dice con qué se reemplaza hoy.
3. En `dist-tags` (las etiquetas que apuntan a una versión concreta), mira la etiqueta `latest`: es la versión que se instala si no pides otra.

**Qué observar:** las cifras cambian con el tiempo, pero la forma se mantiene. Al 11 de diciembre de 2026, `express` está en la versión 5.3.0 y pide 28 dependencias directas; `left-pad` sigue en el registro (1.3.0) con el aviso «use String.prototype.padStart()», porque el lenguaje ya trae lo que el paquete hacía; y `chalk` tiene `latest` en la 6.0.1 y una etiqueta `next`, que apunta a una versión de prueba (3.0.0-beta.2), de las que `latest` nunca elige.

## `package.json`: dependencias, scripts y campos importantes

El **`package.json`** es el documento de identidad de un proyecto: un archivo JSON (el formato que viste en el [capítulo 4](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html)) en la raíz de la carpeta. Lo crea `npm init`, y `npm init -y` lo crea con los valores por defecto sin preguntar. El de `tienda-js`, el proyecto de este curso, es corto, y sus campos se agrupan en tres tipos de pregunta: quién eres, cómo se corre y qué necesitas.

```
{
  "name": "tienda-js",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "engines": { "node": ">=22" },
  "scripts": { "test": "node --test \"tests/*.test.mjs\"" }
}
```

**Identidad.** `name` y `version` son los que tendría el paquete en el registro. `private: true` hace que `npm publish` se niegue a publicarlo: la protección contra el accidente de regalar el código de la tienda. **Cómo se corre.** `type` dice qué sistema de módulos usan los archivos `.js` del proyecto (`"module"` para ES Modules, los módulos estándar de ECMAScript; el [capítulo 8](https://aaramirez.github.io/javascript/08-modulos.html) explica la diferencia con CommonJS); `engines` avisa qué versión de Node se espera; y `scripts` define atajos que se corren con `npm run`. El nombre `test` es especial: `npm test` lo corre sin el `run`, y lo mismo pasa con `start`. **Qué necesitas.** Aquí van `dependencies` (lo que el programa usa al ejecutarse) y `devDependencies` (lo que solo hace falta al desarrollar: un verificador de estilo, las pruebas). Si `tienda-js` usara `chalk` para colorear la salida de la terminal y `eslint` (un *linter*: programa que revisa el código en busca de errores y descuidos de estilo), agregaría:

```
"dependencies": { "chalk": "^5.4.0" },
"devDependencies": { "eslint": "^10.16.0" }
```

Cada valor no es una versión sino un **rango** (*range*), y lo que significa `^` es el tema de la sección siguiente. Otro campo importa a quien publica una biblioteca: **`exports`** declara los **puntos de entrada** del paquete, es decir, qué archivos puede importar quien lo usa y con qué nombre (`import "paquete"` o `import "paquete/utilidad"`); lo que no está en la lista queda fuera de alcance. Con **condiciones** (`"import"`, `"require"`, `"default"`) apunta a un archivo distinto según cómo se cargue el paquete, y así uno solo puede publicarse en ES Modules y en CommonJS a la vez (publicación dual; los dos sistemas están en el [capítulo 8](https://aaramirez.github.io/javascript/08-modulos.html)). Hay otros dos tipos de dependencia que conviene reconocer: `peerDependencies`, con las que un complemento avisa «necesito que tú ya tengas este paquete» (un complemento de ESLint le pide ESLint al proyecto), y `optionalDependencies`, que pueden fallar al instalarse sin que la instalación se detenga.

*Diagrama: **Anatomía de un `package.json`.** A la izquierda, el archivo con sus líneas agrupadas en tres bandas de color. En rojo, la identidad: `name`, `version` y `private`. En violeta, cómo se corre: `type`, `engines` y `scripts`. En verde, lo que necesita: `dependencies` (con `chalk` en `^5.4.0`) y `devDependencies` (con `eslint` en `^10.16.0`). A la derecha, qué dice cada grupo. Una nota aclara que el `package.json` de verdad de `tienda-js` tiene solo los dos primeros grupos: no depende de ningún paquete.* ([ver el diagrama](https://aaramirez.github.io/javascript/09-npm.html#09-diagrama-2))

Una advertencia sobre los **scripts de ciclo de vida** (*lifecycle scripts*): `preinstall`, `install` y `postinstall`, entre otros, se ejecutan **automáticamente** cuando alguien instala el paquete, sin que escriba nada más. Sirven para compilar partes nativas, y por eso mismo son una puerta de entrada para código malicioso; la sección sobre cadena de suministro vuelve a ellos.

## Versiones: `^`, `~` y el archivo de bloqueo (SemVer a fondo está en DevOps)

Un paquete cambia con el tiempo, y quien lo usa necesita saber si una versión nueva le va a romper el código. La convención que el ecosistema adoptó se llama **versionado semántico** (*semantic versioning*, o **SemVer**): la versión son tres números, `MAYOR.MENOR.PARCHE` (`5.6.2`). El **parche** sube cuando se corrige un error sin cambiar lo que el paquete hace. El **menor**, cuando se suma algo nuevo sin romper lo anterior. El **mayor**, cuando algo deja de ser compatible y puede romper tu código. Las reglas completas, con las etiquetas de prelanzamiento y cómo se relaciona con los mensajes de commit, están en [DevOps, «Git»](https://aaramirez.github.io/devops/02-git.html); aquí basta con lo que npm hace con ellas.

Lo que npm escribe en tu `package.json` no es una versión sino un **rango**, y por defecto pone un acento circunflejo delante. Los operadores que vas a ver todo el tiempo:

| Se escribe | Significa | Acepta (con las versiones reales de `chalk`) |
|---|---|---|
| `5.4.0` | exactamente esa | solo la 5.4.0 |
| `~5.4.0` | parches: `>=5.4.0 <5.5.0` | la 5.4.0 y la 5.4.1 |
| `^5.4.0` | sin cambiar de mayor: `>=5.4.0 <6.0.0` | de la 5.4.0 a la 5.6.2; la 6.0.0 queda fuera |
| `5.x` | cualquier menor y parche de la 5 | de la 5.0.0 a la 5.6.2 |
| `>=5.0.0 <6.0.0` | un intervalo explícito | lo mismo que `5.x` |
| `*` | cualquiera | todas las que no son de prueba |

El caso especial es el cero. En SemVer, mientras el mayor es 0 el paquete se considera en desarrollo y «cualquier cosa puede cambiar»; por eso `^0.4.0` es más estricto que `^5.4.0`: solo acepta `0.4.x`. Y las versiones de prelanzamiento (`3.0.0-beta.1`) no entran en un rango que no las menciona: `^3.0.0` nunca instala la beta de la 3. Por eso `latest` jamás apunta a una beta.

*Diagrama: **Qué versiones acepta cada rango, con versiones reales de `chalk`.** Arriba, el número `5.6.2` partido en mayor, menor y parche, con lo que significa que cada uno suba. Abajo, una regla con once versiones publicadas, de la 4.1.2 a la 6.0.1, y cuatro barras: `5.4.0` cubre una sola; `~5.4.0`, la 5.4.0 y la 5.4.1; `^5.4.0`, desde la 5.4.0 hasta la 5.6.2, y se detiene antes de la 6.0.0; `>=5.0.0`, de la 5.0.0 en adelante, la 6 incluida. Una línea punteada marca el salto de versión mayor. La nota final recuerda que un rango dice qué se permite, y el archivo de bloqueo, qué se instaló.* ([ver el diagrama](https://aaramirez.github.io/javascript/09-npm.html#09-diagrama-3))

> **Laboratorio interactivo: Rango de versiones: escribe un rango y mira qué versiones publicadas acepta**
>
> Escribe un rango o elige uno de los ejemplos. El laboratorio dibuja las 45 versiones reales de `chalk` agrupadas por número mayor, rellena las que entran en el rango y marca la más alta, que es la que instalaría npm. También muestra cómo traduce npm el rango a comparaciones. Prueba `^0.4.0`, `^3.0.0` frente a `^3.0.0-beta.1`, y `^4.0.0 || ^6.0.0`.
>
> Las 45 versiones son las que publicó el paquete `chalk` según `npm view chalk versions` el 11 de diciembre de 2026. El comparador es una versión mínima de las reglas de rangos de npm; el real es el paquete `semver`, que es el que usa npm.
>
> Se usa en la página: https://aaramirez.github.io/javascript/09-npm.html#09-lab-2

Un rango resuelve un problema y crea otro. Resuelve que no tengas que editar el archivo cada vez que sale un parche. Pero el resultado de `npm install` ya no depende solo de tu proyecto sino del día en que lo corres: hoy `^5.4.0` instala la 5.6.2, y en seis meses podría instalar otra. Dos compañeras de trabajo que instalan con una semana de diferencia terminan con árboles distintos, y el error «en mi máquina funciona» tiene una causa que nadie escribió en ningún lado.

El **archivo de bloqueo** (*lockfile*), `package-lock.json`, lo resuelve. Al instalar, npm anota ahí, para **cada** paquete del árbol y no solo para los directos, la versión exacta, la dirección de donde la bajó y un **hash de integridad** (`sha512-…`), una huella del contenido que npm verifica al descargar. Mientras el archivo exista y concuerde con el `package.json`, `npm install` instala lo anotado y no vuelve a preguntar por versiones nuevas. Y `npm ci` (*clean install*, instalación limpia) es la versión estricta pensada para servidores y pruebas automáticas: borra `node_modules`, instala exactamente lo del archivo de bloqueo y se detiene con un error si el `package.json` y el archivo no concuerdan. La regla práctica: en una **aplicación**, el archivo de bloqueo se guarda en git; en una **biblioteca** que otros instalarán, no se publica (cada usuario resuelve con sus propios rangos).

Si vienes de Python, el equivalente es la pareja `requirements.txt` con rangos y el mismo archivo con `==` fijado (o el `poetry.lock`): npm lo hace automático.

### Práctica (en la terminal): Prueba los rangos con el comparador del proyecto

Vas a correr `rangos.mjs`, el comparador mínimo de `tienda-js`, sobre la lista de versiones que publicó `chalk`. No instala nada. Necesitas el proyecto `tienda-js` (se descarga de [tienda-js.zip](https://aaramirez.github.io/javascript/tienda-js.zip)) y Node 22 o más nuevo. Desde la raíz del proyecto:

```
node cap09-npm/rangos.mjs "^5.4.0"
node cap09-npm/rangos.mjs "~5.4.0"
node cap09-npm/rangos.mjs "^0.4.0"
node cap09-npm/rangos.mjs "^3.0.0"
node cap09-npm/rangos.mjs "^1.2.3" 1.2.9 1.3.0-beta.1 2.0.0
```

1. Con `^5.4.0`, mira cuántas versiones entran y cuál es la que instalaría npm.
2. Compara con `~5.4.0`: ¿cuántas entran ahora?
3. En `^3.0.0`, busca las dos versiones `3.0.0-beta` en la lista.
4. En el último comando le diste tus propias versiones: ¿entra la `1.3.0-beta.1`?

**Qué observar:** `^5.4.0` acepta cinco versiones y elige la 5.6.2, mientras que `~5.4.0` solo dos. `^0.4.0` acepta una sola, la 0.4.0, porque en 0.x el candado se cierra. Con `^3.0.0` las betas no entran aunque sean «de la 3», y con `^1.2.3` tampoco entra `1.3.0-beta.1`. El archivo `semver-mini.mjs` es un comparador mínimo de las reglas de rangos de npm, en poco más de cien líneas; el real es el paquete `semver`.

## El árbol de dependencias y `node_modules`

Cuando pides un paquete, él pide los suyos, y estos los suyos. Lo que se forma es un **árbol de dependencias** (*dependency tree*). Las que declaras tú en `package.json` son las **dependencias directas**; todo lo que llega porque otro paquete lo pide son las **dependencias transitivas** (*transitive dependencies*). Para llegar a una de ellas no escribiste nada, y sin embargo su código corre en tu programa.

El tamaño del árbol sorprende, y varía mucho. Medido el 11 de diciembre de 2026 instalando cada paquete solo en una carpeta vacía: `left-pad` y `chalk`, que no dependen de nada, traen **1** paquete; `axios`, que declara 3 dependencias directas, trae **26**; `express`, con 28 directas, **65**; y `eslint`, con 30, **78**. El laboratorio de abajo te deja recorrer cada uno.

> **Laboratorio interactivo: Explora el árbol de dependencias de un proyecto: instala un paquete y mira cuántos llegan con él**
>
> Elige uno de cinco paquetes (los árboles salen de instalaciones reales) y mueve el control de nivel: el laboratorio dibuja cuántos paquetes aparecen por primera vez en cada nivel y lista el árbol. Haz clic en cualquier nombre para marcar todas sus apariciones y ver quién lo pide. Compara `chalk` (cero dependencias) con `express` y fíjate en cuántos pedidos entre paquetes hay para tan pocos paquetes distintos.
>
> Los árboles son reales: salen de instalar cada paquete en una carpeta vacía con npm 11 y Node 24 (el 11 de diciembre de 2026) y leer `npm ls --all` y el `package-lock.json`. Si lo haces hoy, las versiones pueden ser otras. Haz clic en un nombre del árbol para ver cuántas veces aparece.
>
> Se usa en la página: https://aaramirez.github.io/javascript/09-npm.html#09-lab-1

Todo eso aterriza en una carpeta, **`node_modules`**, junto al `package.json`. La instalación de npm la arma así: cada nombre de paquete sube a la raíz de `node_modules` **una sola vez** (la **elevación**, *hoisting* en inglés, una idea parecida a la del [capítulo 3](https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html), aplicada a carpetas), y si dos paquetes necesitan versiones incompatibles del mismo nombre, la segunda se **anida** en un `node_modules` dentro del paquete que la pide. Cuando tu código hace `import "chalk"`, Node busca `node_modules/chalk` empezando en la carpeta del archivo y subiendo carpeta por carpeta hasta la raíz del disco: por eso un paquete anidado solo lo ve su paquete padre.

*Diagrama: **Del árbol a las carpetas, con un caso real: `eslint` 10.16.0.** A la izquierda, quién pide a quién: `eslint` pide `eslint-visitor-keys` en el rango `^5.0.1` y `@eslint-community/eslint-utils` en `^4.8.0`; este, a su vez, pide `eslint-visitor-keys` en `^3.4.3`. Dos versiones del mismo nombre que no caben en una carpeta. A la derecha, cómo queda `node_modules`: la 5.0.1 en la raíz, junto a `eslint`; la 3.4.3 anidada dentro de `@eslint-community/eslint-utils`. Debajo, la regla: cada nombre sube a la raíz una sola vez, y la segunda versión se anida dentro del paquete que la necesita.* ([ver el diagrama](https://aaramirez.github.io/javascript/09-npm.html#09-diagrama-4))

Este diseño trae dos problemas conocidos. El primero es el **tamaño**: ese mismo `eslint` ocupa unos 15 MB en 78 carpetas, y `express`, unos 3,6 MB en 65; `node_modules` nunca se sube a git, porque se reconstruye desde el archivo de bloqueo. El segundo es la **dependencia fantasma** (*phantom dependency*): como los paquetes elevados quedan en la raíz, tu código puede importar uno que **no declaraste**. Funciona hoy porque otro paquete lo trajo, y se rompe el día en que ese paquete deje de pedirlo. Cuando no sabes por qué algo está instalado, `npm ls` dibuja el árbol y `npm explain nombre` imprime las cadenas de quién lo pidió: por ejemplo, `npm explain qs` en un proyecto con `express` muestra que lo piden `body-parser` y el propio `express`.

## pnpm, Yarn y otros gestores

`npm` no es el único programa que instala paquetes del mismo registro. **Yarn** lo anunció Facebook el 11 de octubre de 2016, junto con Exponent, Google y Tilde, para resolver problemas de consistencia, seguridad y velocidad que entonces tenía npm: entre otras cosas hizo del archivo de bloqueo (`yarn.lock`) algo que se genera siempre. npm ya tenía `npm-shrinkwrap.json`, un archivo parecido pensado para publicarse con el paquete, y desde npm 5 (mayo de 2017) crea `package-lock.json` por defecto. **pnpm** (*performant npm*, npm eficiente), creado por Zoltan Kochan, cambia la forma de instalar: guarda cada versión de cada paquete **una sola vez** en una tienda global del disco, direccionada por su contenido (*content-addressable store*), y en cada proyecto pone enlaces a esos archivos en lugar de copias; además, en la raíz de `node_modules` deja solo tus dependencias directas, así que la dependencia fantasma de la sección anterior deja de funcionar. **Bun**, que verás en el capítulo siguiente, trae su propio `bun install`.

| Tarea | npm | pnpm | Yarn | Bun |
|---|---|---|---|---|
| Instalar todo | `npm install` | `pnpm install` | `yarn install` | `bun install` |
| Agregar un paquete | `npm install chalk` | `pnpm add chalk` | `yarn add chalk` | `bun add chalk` |
| Correr un script | `npm run test` | `pnpm run test` | `yarn run test` | `bun run test` |
| Correr una herramienta sin instalarla | `npx` | `pnpm dlx` | `yarn dlx` | `bunx` |
| Archivo de bloqueo | `package-lock.json` | `pnpm-lock.yaml` | `yarn.lock` | `bun.lock` |

`npx` es el comando de npm que descarga un paquete, ejecuta su programa y no lo deja instalado en el proyecto.

*Diagrama: **Una copia por proyecto frente a una tienda compartida.** A la izquierda, npm y Yarn clásico: los proyectos A y B tienen cada uno su `chalk/` dentro de `node_modules`, así que en disco hay tantas copias como proyectos, y todo lo que sube a la raíz se puede importar aunque no esté declarado. A la derecha, pnpm: una sola copia de `chalk` en una tienda global y, en cada proyecto, enlaces a ella; en la raíz solo están las dependencias directas. Abajo, el nombre del archivo de bloqueo de cada gestor, que cumplen la misma función con otro formato.* ([ver el diagrama](https://aaramirez.github.io/javascript/09-npm.html#09-diagrama-5))

Todos hacen lo mismo en lo esencial: leen el `package.json`, resuelven rangos, escriben un archivo de bloqueo y arman `node_modules`. Cuál usar es una decisión de equipo, no del lenguaje, y la regla es **uno solo por proyecto**: si dos personas usan gestores distintos, cada uno genera su archivo de bloqueo y los árboles se separan. El gestor que cada proyecto usa se reconoce por el archivo de bloqueo que trae.

## La cadena de suministro: `left-pad`, paquetes maliciosos y `npm audit`

La **cadena de suministro** (*supply chain*) de software es todo lo que ocurre entre quien escribe el código que usas y tu computadora: los autores, el registro, tus dependencias directas y las de ellas. En el árbol de `express` hay 64 paquetes ajenos; cada uno tiene un autor, y cada autor tiene una cuenta, una contraseña y una vida. Que todo ese código corra con tus permisos (sobre tus archivos, tu red, tus claves) es lo que hace de la cadena un riesgo, y tiene cuatro puertas de entrada conocidas.

**La desaparición.** El 22 de marzo de 2016, Azer Koçulu retiró de npm sus paquetes, 273 en total, entre ellos `left-pad`, tras una disputa por el nombre de otro con la empresa Kik. Miles de proyectos que dependían de `left-pad` directa o indirectamente dejaron de construir. En unos diez minutos un tercero publicó una copia idéntica con el mismo nombre, y npm, con el aviso de que republicar una versión es normalmente imposible, restauró la original 0.0.3 desde una copia; la interrupción duró unas dos horas y media. [El relato de npm](https://blog.npmjs.org/post/141577284765/kik-left-pad-and-npm) es corto y vale la pena. Desde entonces npm limita cuándo se puede retirar un paquete que otros usan.

**La cuenta tomada.** El 8 de septiembre de 2025, un correo de *phishing* (un mensaje falso que se hace pasar por un servicio conocido para robar accesos) que imitaba a npm convenció a un mantenedor (*maintainer*, la persona que cuida un paquete y puede publicar sus versiones) de dar acceso a su cuenta, y los atacantes publicaron versiones con código para robar criptomonedas de unos veinte paquetes muy usados, entre ellos `chalk` 5.6.1 y `debug` 4.4.2. Fueron retiradas del registro poco después. Pocos días más tarde apareció «Shai-Hulud», un gusano que usaba las claves robadas para publicar versiones infectadas de otros paquetes de las mismas víctimas. La agencia estadounidense de ciberseguridad CISA (*Cybersecurity and Infrastructure Security Agency*) recomendó en su [alerta](https://www.cisa.gov/news-events/alerts/2025/09/23/widespread-supply-chain-compromise-impacting-npm-ecosystem) fijar las versiones a las que existían antes del 16 de septiembre. La versión 5.6.1 de `chalk` ya no está en el registro: es la que falta en la lista del laboratorio de rangos.

**El nombre parecido.** El **typosquatting** (*typosquatting*, «ocupación de erratas») es publicar un paquete con el nombre de uno popular escrito con una letra cambiada, esperando que alguien se equivoque al teclear `npm install`.

**El script de instalación.** Los `postinstall` de la sección sobre `package.json` corren al instalar: un paquete puede ejecutar cualquier cosa en tu máquina antes de que importes una sola línea. `npm install --ignore-scripts` los desactiva (a costa de los paquetes que de verdad necesitan compilar algo), y pnpm, desde su versión 10, no ejecuta los scripts de las dependencias salvo que los apruebes.

*Diagrama: **La cadena de suministro y sus cuatro puertas de entrada.** Arriba, un proyecto con una sola dependencia directa que se abre en un árbol de decenas de paquetes ajenos, cada uno código de otras personas. Abajo, cuatro cuadros, uno por puerta: la desaparición (`left-pad`, marzo de 2016), la cuenta tomada (`chalk` y `debug`, septiembre de 2025), el nombre parecido (*typosquatting*) y el script de instalación. Una franja final con las defensas: archivo de bloqueo con `npm ci`, pocas dependencias, `npm audit` y revisar cada actualización; con la aclaración de que ninguna es completa.* ([ver el diagrama](https://aaramirez.github.io/javascript/09-npm.html#09-diagrama-6))

Las defensas son modestas, y todas se apoyan en lo que ya viste. **Fijar** las versiones con el archivo de bloqueo y `npm ci` hace que quien instala con el archivo intacto siga con la versión anterior mientras una nueva está comprometida; quien resuelve un rango otra vez en esa ventana puede recibirla. **Reducir** las dependencias reduce la superficie: cada una que no instalas es una puerta menos. Y **vigilar** con `npm audit`: el comando manda al registro la lista de paquetes y versiones de tu proyecto y recibe de vuelta los **avisos de seguridad** (*advisories*) conocidos que les corresponden, con su gravedad. Su límite es claro: solo ve lo que ya se reportó, no lo que todavía nadie descubrió. Terminar con código distinto de cero cuando encuentra algo permite usarlo en la integración continua, como cuenta [DevOps, «Integración continua»](https://aaramirez.github.io/devops/03-integracion-continua.html). La cadena de suministro en general, con otros ecosistemas y las defensas de una organización, está en [Seguridad informática, «Cadena de suministro»](https://aaramirez.github.io/seguridad-informatica/11-cadena-de-suministro.html).

### Práctica (en la terminal): Mira un aviso de seguridad real en una carpeta de prueba

Vas a instalar a propósito una versión vieja de `lodash` (4.17.20), con avisos conocidos, **en una carpeta nueva y aparte** (no dentro de `tienda-js`: si estás en el proyecto, sube antes a tu carpeta personal con `cd ..`), a pedirle a npm que la audite y a mirar el árbol. Es solo lectura salvo la carpeta que creas; al final la borras. Nunca uses esa versión en un proyecto real.

```
mkdir prueba-npm
cd prueba-npm
npm init -y
npm install lodash@4.17.20
npm audit
npm ls
```

Cuando termines, borra la carpeta:

```
# Windows (PowerShell)
cd ..
Remove-Item -Recurse -Force prueba-npm

# macOS y Linux
cd ..
rm -r prueba-npm
```

1. En `npm audit`, lee la gravedad, el rango de versiones afectado y cuántos avisos enumera.
2. Mira la línea final: dice con qué comando se arregla.
3. Abre el `package.json` de la carpeta y mira cómo quedó escrita la dependencia.
4. Corre `npm ls` y compara con lo que dijo `audit`.

**Qué observar:** el 11 de diciembre de 2026 `npm audit` reportaba 1 vulnerabilidad de gravedad alta en `lodash` (rango afectado hasta la 4.17.23), con varios avisos (inyección de comandos, denegación de servicio por expresiones regulares, inyección de código en `_.template`, contaminación de prototipos) y ofrecía `npm audit fix`. Cuando lo hagas tú, la lista puede ser otra, porque los avisos se agregan con el tiempo. El `package.json` quedó con `"lodash": "^4.17.20"`: npm escribe el rango con `^` aunque pediste una versión concreta, y es el archivo de bloqueo el que fija la 4.17.20. `npm ls` muestra el árbol de un solo paquete. Y `npm audit` terminó con código distinto de cero, lo que lo hace útil como alarma en un proceso automático.

> **Un caso real.** En una tienda de barrio no hay equipo de seguridad: lo que instala Amparo es lo que corre. El episodio de septiembre de 2025 muestra el límite de cada defensa. Los atacantes no vulneraron npm: engañaron a una persona; el registro retiró las versiones poco después y, por eso, el daño dependió de **cuándo** instaló cada quien. Un proyecto con archivo de bloqueo y `npm ci` siguió con lo anotado; uno que resolvió un rango nuevo en esa ventana pudo recibir la versión maligna. Y `npm audit` no avisa de lo que aún no está en la base de avisos. Quien publica paquetes puede además dar a sus lectores una prueba de origen: npm permite publicar con una [declaración de procedencia](https://docs.npmjs.com/generating-provenance-statements) (*provenance statement*) que enlaza cada versión con el código y el proceso automático que la construyó.

## Elegir una dependencia: mantenimiento, tamaño y licencia

Antes de escribir `npm install` hay una pregunta que casi nadie se hace: ¿necesito un paquete? Para el ticket de Amparo, `left-pad` ya no hace falta: `"12,54".padStart(10)` rellena a la izquierda con lo que el lenguaje trae desde ES2017, y para dar formato a un importe como 12,54 USD existe `Intl.NumberFormat`. La biblioteca estándar y las **API** (*Application Programming Interface*, interfaz de programación) de Node (`fetch`, `node:test`, `structuredClone`, `node:util` con `parseArgs`) han ido absorbiendo paquetes que antes eran obligatorios, y el [capítulo 10](https://aaramirez.github.io/javascript/10-node.html) muestra varias. Si de verdad hace falta, tres cosas se miran:

- **Mantenimiento.** ¿Cuándo fue la última versión? ¿Hay una persona detrás, o varias? Se ve con `npm view paquete time`, que lista la fecha de cada versión publicada (la última es la más reciente; `time.modified` también cambia con ajustes de metadatos y engaña), y con `npm view paquete maintainers`. Un paquete sin cambios desde hace años puede estar terminado (por ejemplo, uno de once líneas) o abandonado, y la diferencia se ve en si arrastra dependencias que sí envejecen.
- **Tamaño y dependencias.** `npm view paquete dist.unpackedSize` da el peso del paquete y `npm view paquete dependencies`, lo que arrastra. Para código que va al navegador, el tamaño que importa es el que pesa en la página, y herramientas como [Bundlephobia](https://bundlephobia.com) lo estiman.
- **Licencia.** `npm view paquete license` dice bajo qué términos puedes usarlo. MIT, ISC y Apache-2.0 son licencias permisivas: permiten usarlo en un producto comercial casi sin condiciones (MIT e ISC, muy cortas, piden sobre todo conservar el aviso de autoría; Apache-2.0 añade una concesión de patentes). Otras, como la GPL (*GNU General Public License*), imponen condiciones que tu organización debe revisar antes. `left-pad` usa la WTFPL, una licencia de tono humorístico, poco común, que casi no impone nada.

Estos son los datos reales de cinco paquetes, leídos con `npm view` el 11 de diciembre de 2026:

| Paquete | Versión | Licencia | Dependencias directas | Tamaño desempaquetado | Última versión publicada |
|---|---|---|---|---|---|
| `left-pad` | 1.3.0 | WTFPL | 0 | 9,5 KB | 9 abr. 2018 |
| `chalk` | 6.0.1 | MIT | 0 | 55 KB | 27 sep. 2026 |
| `axios` | 1.22.0 | MIT | 3 | 2,2 MB | 2 dic. 2026 |
| `express` | 5.3.0 | MIT | 28 | 75 KB | 9 oct. 2026 |
| `eslint` | 10.16.0 | MIT | 30 | 2,8 MB | 27 nov. 2026 |

El tamaño de un paquete y el de lo que arrastra son cosas distintas: `express` pesa 75 KB, pero su árbol llega a 65 paquetes. La fecha de la última versión da una pista: `left-pad` no cambia desde 2018 porque hace una sola cosa y está terminado. Pero que sea reciente tampoco dice si hay alguien cuidando el código con atención. Ninguno de estos criterios decide solo; juntos ayudan a decidir si lo que ganas por no escribirlo compensa el código ajeno que invitas a correr.

## Lo que te llevas

**Cada dependencia es código ajeno que corre con tus permisos: elige pocas y fija sus versiones.** El problema era que alguien le sugiere a Amparo un paquete para alinear las columnas del ticket y una línea de la terminal trae a su proyecto lo que ni ella ni nosotros escribimos. npm es el registro, el programa y la convención con que eso ocurre. El `package.json` dice qué pide tu proyecto en forma de rangos de versiones (`^`, `~`, `x`); el archivo de bloqueo dice qué se instaló, con su hash, y `npm ci` lo reproduce idéntico en otra máquina. Lo que pides arrastra un árbol: `express` son 28 dependencias que se vuelven 65 paquetes en `node_modules`, y cada nombre sube a la raíz una sola vez con la segunda versión anidada. pnpm y Yarn arman lo mismo con otra estrategia. Y la cadena de suministro tiene cuatro puertas (la desaparición, la cuenta tomada, el nombre parecido, el script de instalación), con defensas modestas: fijar, reducir y vigilar. Antes de instalar, la mejor pregunta es si el lenguaje ya lo trae. En el capítulo siguiente, Node, que usa todo esto, sale del navegador: es el entorno donde `npm` y los paquetes tienen su casa.

## Pruébate

### Pruébate

- **¿Qué instala `npm install chalk` cuando `package.json` dice `"chalk": "^5.4.0"` y el registro tiene las versiones 5.4.0, 5.4.1, 5.5.0, 5.6.0, 5.6.2, 6.0.0 y 6.0.1?**
  Respuesta: La mayor que entra en el rango sin cambiar de versión mayor: la 5.6.2. La 6.0.0 y la 6.0.1 quedan fuera porque `^5.4.0` significa `>=5.4.0 <6.0.0`. Si ya existe un archivo de bloqueo que concuerda, instala la que anota.
- **¿En qué se distinguen `~1.2.3` y `^1.2.3`?**
  Respuesta: `~1.2.3` acepta solo parches (`>=1.2.3 <1.3.0`); `^1.2.3`, también versiones menores (`>=1.2.3 <2.0.0`). Con un mayor igual a 0 el `^` es más estricto: `^0.2.3` solo acepta `0.2.x`.
- **¿Para qué sirve el archivo de bloqueo si el `package.json` ya tiene rangos?**
  Respuesta: Para que dos instalaciones en días o máquinas distintas den el mismo árbol: anota la versión exacta y el hash de cada paquete, directo o transitivo. El `package.json` dice qué se permite; el archivo de bloqueo, qué se instaló.
- **¿Qué diferencia hay entre `npm install` y `npm ci`?**
  Respuesta: `npm install` puede actualizar el archivo de bloqueo si los rangos lo permiten; `npm ci` borra `node_modules`, instala exactamente lo anotado y falla si el `package.json` y el archivo no concuerdan. Por eso se usa en servidores y pruebas automáticas.
- **¿Por qué `eslint` tiene dos copias de `eslint-visitor-keys` en `node_modules`?**
  Respuesta: Porque dos paquetes piden versiones incompatibles (`^5.0.1` y `^3.4.3`) y no caben en la misma carpeta: una sube a la raíz y la otra se anida dentro del paquete que la necesita.
- **¿Qué cubre `npm audit` y qué no?**
  Respuesta: Compara las versiones de tu árbol con los avisos de seguridad conocidos y da su gravedad. No ve vulnerabilidades que nadie ha reportado todavía ni garantiza que un paquete nuevo no sea malicioso.
- **¿Por qué un `postinstall` es un riesgo?**
  Respuesta: Porque se ejecuta automáticamente al instalar el paquete, con tus permisos, antes de que escribas una sola línea que lo use.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un SBOM (lista de materiales de software) y qué formatos usan las organizaciones para generarlo desde un proyecto de JavaScript?
   Pista: busca «SBOM SPDX CycloneDX npm».
2. ¿Qué es un CVE y cómo se calcula la puntuación CVSS de gravedad que muestra `npm audit`?
   Pista: busca «CVE CVSS score severity».
3. ¿Qué es un ataque de confusión de dependencias (*dependency confusion*) y por qué los paquetes con alcance (`@organización/nombre`) ayudan a evitarlo?
   Pista: busca «dependency confusion Alex Birsan».
4. ¿Qué es un registro privado de paquetes y por qué lo usa una empresa en lugar de bajar todo del registro público?
   Pista: busca «Verdaccio» y «GitHub Packages».
5. ¿Qué es una licencia *copyleft* y en qué se diferencian la GPL (*GNU General Public License*), la LGPL (su variante *Lesser*) y la AGPL (su variante *Affero*, pensada para servicios en red)?
   Pista: busca «GPL LGPL AGPL copyleft diferencias».

## Para saber más

### Para saber más

- [Auditing package dependencies for security vulnerabilities](https://docs.npmjs.com/auditing-package-dependencies-for-security-vulnerabilities) · la guía de npm para npm audit y sus arreglos, en inglés
- [package-lock.json](https://docs.npmjs.com/cli/v11/configuring-npm/package-lock-json) · qué guarda el archivo de bloqueo y cómo se usa, en inglés
- [Semantic Versioning 2.0.0](https://semver.org/lang/es/) · la especificación completa de SemVer, en español
- [Kik, left-pad, and npm](https://blog.npmjs.org/post/141577284765/kik-left-pad-and-npm) · el relato que publicó npm sobre el 22 de marzo de 2016, en inglés
- [npmgraph](https://npmgraph.js.org/) · dibuja en el navegador el grafo de dependencias de cualquier paquete, sin registro
- [pnpm: Motivation](https://pnpm.io/motivation) · por qué pnpm usa una tienda compartida y enlaces, en inglés

---

# Node.js como entorno, Deno y Bun

*Cada noche, Amparo quiere saber cuánto vendió la tienda sin abrir el navegador: un programa que lea el archivo de pedidos y escriba el total. Eso es JavaScript fuera de la página, y este capítulo explica cómo se hace posible. Cuenta cómo nació Node.js al juntar el motor V8 con un bucle de eventos, qué le falta y qué le sobra frente al navegador, cómo instalarlo y ejecutar un script en cada sistema operativo, y qué traen sus módulos propios (fs, path, process). Termina con Deno y Bun, los entornos que vinieron después, y con el programa de línea de comandos que saca el total del día de la tienda.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/javascript/10-node.html.

## Node.js (2009): V8 más un event loop fuera del navegador

Los pedidos de Tienda Amparo ya se leen, se transforman y se suman, pero todo eso corre dentro de una página. Amparo quiere un programa que, al cerrar la tienda, lea el archivo `datos/pedidos.json` (**JSON**, *JavaScript Object Notation*, notación de objetos de JavaScript: el formato de texto del [capítulo 4](https://aaramirez.github.io/javascript/04-objetos-y-prototipos.html)) y escriba el total del día, sin abrir ningún navegador. Para eso hace falta ejecutar JavaScript fuera de una página, y durante los primeros catorce años del lenguaje no existió una forma popular y sencilla de hacerlo (hubo intentos antes, como el motor Rhino o el grupo ServerJS que cuenta el [capítulo 8](https://aaramirez.github.io/javascript/08-modulos.html)).

> **Imagínalo así.** El motor de un coche no es el coche. El mismo motor puede ir en una camioneta, en una lancha o en un generador: lo que cambia es lo que lo rodea (ruedas, hélice, un tablero). JavaScript funciona igual: el **motor** (*engine*) es la pieza que entiende el lenguaje y lo ejecuta, y el navegador es solo uno de los vehículos en que viaja. Node.js es otro: el mismo motor, pero con un tablero de archivos, procesos y red en lugar de ventanas y botones.

**Node.js** (*Node*, de «nodo») lo presentó Ryan Dahl en JSConf EU (la conferencia europea de JavaScript), en Berlín, en noviembre de 2009. Su idea fue tomar **V8**, el motor de JavaScript que Google había publicado como código abierto un año antes para Chrome, y ponerle al lado un **bucle de eventos** (*event loop*), el mecanismo del [capítulo 6](https://aaramirez.github.io/javascript/06-event-loop.html) que atiende varias esperas con un solo hilo. Las páginas ya vivían con ese modelo (esperar un clic, esperar una respuesta), y un servidor que atiende a mucha gente también pasa casi todo su tiempo esperando: un archivo, una base de datos, una conexión. Un lenguaje hecho para esperar sin bloquearse resultó una buena base.

Por dentro, Node son cuatro capas: tu programa, los módulos de Node (`node:fs`, `node:http`…, escritos en JavaScript), unos enlaces en C++ que los unen con el sistema, y debajo V8 y **libuv**, la biblioteca en C que da a Node su bucle de eventos y la entrada y salida asíncrona en Windows, macOS y Linux.

*Diagrama: **Las capas de Node.** De arriba abajo: tu programa (`total-del-dia.mjs`); los módulos de Node escritos en JavaScript (`node:fs`, `node:path`, `node:http`, `process`); los enlaces en C++ que unen JavaScript con el sistema; dos piezas lado a lado, V8, que ejecuta el JavaScript, y libuv, que da el bucle de eventos y la entrada y salida asíncrona; y el sistema operativo. Una flecha lateral sigue un `readFile`: baja hasta el disco, libuv lo manda a un hilo aparte mientras el hilo principal sigue, y el resultado vuelve como una promesa cumplida.* ([ver el diagrama](https://aaramirez.github.io/javascript/10-node.html#10-diagrama-2))

Hasta la versión 26, las versiones se numeran con una regla fija, que se consulta en el [calendario oficial de versiones](https://github.com/nodejs/Release). Las de número par pasan a **LTS** (*long-term support*, soporte de largo plazo) y reciben correcciones durante unos tres años desde su estreno; las de número impar son de vida corta. Al 11 de diciembre de 2026, Node 26 (nombre en clave «Lithium») es LTS desde el 28 de octubre, Node 24 («Krypton») entró en mantenimiento el 20 de octubre y Node 22 («Jod») recibe correcciones hasta el 30 de abril de 2027. Desde Node 27 el calendario cambia, según el [anuncio del proyecto](https://nodejs.org/en/blog/announcements/evolving-the-nodejs-release-schedule): sale una sola versión mayor al año, en abril, y todas pasan a LTS en octubre, sin la distinción entre pares e impares. El proyecto `tienda-js` pide Node 22 o más nuevo.

## Lo que cambia: sin DOM, con archivos, procesos y red

Si ya conoces JavaScript del navegador, lo que se pierde en Node es lo que dependía de una página: no existen `window`, ni `document`, ni el **DOM** (*Document Object Model*, modelo de objetos del documento: la representación de la página), ni `alert()`. Lo que rodea al lenguaje en cada entorno son sus **API** (*Application Programming Interface*, interfaz de programación de aplicaciones): las funciones y objetos que el entorno le ofrece al programa. Y lo que se gana es lo que un navegador nunca te dejaría hacer: leer y escribir archivos, lanzar otros programas, abrir una conexión de red y leer los argumentos y las **variables de entorno** (*environment variables*: valores con nombre que el sistema le pasa al programa, como el idioma o una clave) con que se arrancó el programa. El **objeto global** (*global object*) que en el navegador es `window` se llama `globalThis` en los dos.

*Diagrama: **El mismo lenguaje con distintas API.** Tres columnas. A la izquierda, el navegador, con motores como V8, SpiderMonkey y JavaScriptCore y sus API propias (`window`, `document`, `localStorage`, `alert`, `navigator`). A la derecha, Node, con V8 y las suyas (`process`, `node:fs`, `node:path`, `node:http`, `node:child_process`, `Buffer`). En el centro, lo que comparten: el lenguaje (`let`, `class`, `async`/`await`, `Promise`, módulos) y varias API de la web (`console`, `setTimeout`, `fetch`, `URL`, `structuredClone`). Una nota recuerda que lo que cambia no es el lenguaje sino lo que lo rodea, y que la columna del centro creció con los años.* ([ver el diagrama](https://aaramirez.github.io/javascript/10-node.html#10-diagrama-1))

La columna del centro de la figura es la que más cambió. Cuando Node nació, casi nada de la web existía allí. Hoy `fetch` viene incluido (activado por defecto desde Node 18 y sin etiqueta de experimental desde Node 21), igual que `structuredClone`, `URL` y `AbortController`, con los mismos nombres y casi el mismo comportamiento que en el navegador. Es la razón por la que el código del [capítulo 7](https://aaramirez.github.io/javascript/07-asincronia.html) corre igual en los dos entornos. Lo que de verdad es propio de cada uno lo ves ejecutando un archivo del proyecto, que pregunta qué existe aquí.

Una diferencia importante es de **seguridad**. Una página web corre en una jaula: no puede leer tus archivos ni lanzar programas, salvo lo que el navegador te deje autorizar. Un script de Node no tiene jaula: lo que ejecuta puede hacer lo mismo que tú desde esa terminal (borrar una carpeta, leer tus claves, mandar datos a otro servidor). Eso es lo que lo hace útil, y lo que hace que un paquete malicioso del capítulo anterior sea tan peligroso. Más abajo verás cómo Node, y sobre todo Deno, agregan permisos.

## Instalar Node y ejecutar un script, con los comandos de cada sistema operativo

El camino más simple es el instalador de la página [nodejs.org](https://nodejs.org/en/download), que da la versión LTS para Windows y macOS. Con un gestor de paquetes también se puede: en Windows, el que trae el propio sistema (`winget`, el gestor de paquetes de Windows); en macOS, Homebrew (un gestor de paquetes para macOS); en Linux, el de tu distribución (aunque suele traer versiones antiguas: la página de descargas explica otras rutas). Node trae `npm` incluido.

### Práctica (en la terminal): Instala Node, ejecuta un script y mira lo que existe aquí

Vas a comprobar que Node funciona, a correr `entorno.mjs` (un archivo de `tienda-js` que pregunta qué hay en el entorno) y a pasarle argumentos. Si ya tienes Node 22 o más nuevo (`node --version`), salta el primer bloque.

```
# Windows (PowerShell)
winget install OpenJS.NodeJS.LTS

# macOS
brew install node

# Linux (con nvm, uno de los métodos que propone nodejs.org; el primer comando descarga y ejecuta un script)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.41.0/install.sh | bash
nvm install 26
```

Cierra y abre la terminal para que encuentre el programa nuevo. Después, desde la raíz del proyecto `tienda-js` (se descarga de [tienda-js.zip](https://aaramirez.github.io/javascript/tienda-js.zip)):

```
node --version
npm --version
node cap10-node/entorno.mjs uno dos
npm test
```

1. Lee la versión que imprime `node --version`: tiene que ser 22 o mayor.
2. En la salida de `entorno.mjs`, mira la línea «Argumentos»: son `uno` y `dos`, lo que escribiste después del nombre del archivo.
3. Compara `typeof window` y `typeof document` con `typeof fetch` y `typeof process`.
4. Corre `npm test`: son las pruebas del proyecto, y deben pasar todas.

**Qué observar:** `window` y `document` son `undefined`: en Node no hay página. `fetch` y `setTimeout` son `function`: la parte compartida con el navegador. `process` existe solo aquí, y `require` es `undefined` porque el archivo es un módulo ES (ver el [capítulo 8](https://aaramirez.github.io/javascript/08-modulos.html)). Los argumentos aparecen porque Node se los pasa al programa en `process.argv`. El resto de las líneas (la versión, el sistema) dependen de tu máquina.

Con Node instalado, hay tres formas de ejecutar JavaScript. **El REPL** (*read-eval-print loop*, lectura-evaluación-impresión): escribes `node` sin nada más y queda un prompt donde cada línea se evalúa y se muestra; se sale con `.exit`. **Un archivo**: `node archivo.mjs`, la que usarás casi siempre. Y **un script de `package.json`**: `npm run nombre`, como el `npm test` de la práctica. Desde las versiones recientes, Node también ejecuta archivos de TypeScript quitándoles los tipos al leerlos: lo activó por defecto Node 22.18 y quedó estable en la 24.12; sirve para los tipos «borrables» y no para construcciones como los `enum`. Por qué JavaScript necesitó tipos está en [TypeScript, «El problema»](https://aaramirez.github.io/typescript/01-el-problema.html).

*Diagrama: **La vida de un programa de Node, en ocho pasos.** Al ejecutar `node cap10-node/total-del-dia.mjs datos/pedidos.json`: la terminal recibe el comando; Node arranca y carga V8; resuelve las importaciones (`node:fs` y `node:path` vienen con Node, `tienda.mjs` es un archivo del proyecto); ejecuta el módulo hasta el `await readFile`; libuv lee el archivo en otro hilo mientras el hilo principal queda libre; la promesa se cumple, se convierte el JSON y se hacen las cuentas; `console.log` escribe en la salida estándar (*stdout*, el canal normal de texto del programa) y los errores van a la salida de errores (*stderr*, un canal aparte para los avisos); y el proceso termina con un código de salida (*exit code*, un número que le dice al sistema cómo terminó), 0 si todo salió bien y 1 si algo falló.* ([ver el diagrama](https://aaramirez.github.io/javascript/10-node.html#10-diagrama-3))

## Módulos propios de Node: `fs`, `path` y `process`

Node trae decenas de módulos propios, que se importan con el prefijo `node:` para distinguirlos de los paquetes de npm. Tres alcanzan para el programa de la tienda.

**`node:fs`** (*file system*, sistema de archivos) lee y escribe archivos. Tiene tres estilos, los mismos del [capítulo 7](https://aaramirez.github.io/javascript/07-asincronia.html): con callback (`fs.readFile(ruta, cb)`), síncrono (`fs.readFileSync`, que bloquea el hilo) y con promesas, en `node:fs/promises`, que es el que se usa con `await`. **`node:path`** arma y descompone rutas (`join`, `resolve`, `basename`, `extname`) con el separador correcto de cada sistema: `\` en Windows y `/` en los demás; por eso se escribe `path.join("datos", "pedidos.json")` en lugar de pegar textos con la barra. Y **`process`**, un global, describe el programa que está corriendo: `process.argv` (la lista de argumentos), `process.env` (las variables de entorno), `process.cwd()` (la carpeta desde donde se lanzó), `process.platform`, `process.exitCode` y `process.stdout`.

`process.argv` merece un ejemplo. Si corres `node cap10-node/entorno.mjs uno dos`, su valor es una lista de cuatro textos: la ruta del programa `node`, la ruta del archivo y luego `"uno"` y `"dos"`; por eso el código suele hacer `process.argv.slice(2)` para quedarse con lo que escribió quien lo ejecuta.

Ya se puede escribir el programa de Amparo. Esto es lo esencial de `cap10-node/total-del-dia.mjs`, que primero trae los datos de la tienda (el capítulo 8 explicó cómo):

```
import { readFile } from "node:fs/promises";
import { resolve } from "node:path";
import process from "node:process";
import { formatear, ventasDelDia } from "../tienda.mjs";

const args = process.argv.slice(2);
const nombre = args.find((a) => !a.startsWith("--")) ?? "datos/pedidos.json";
const ruta = resolve(process.cwd(), nombre);

let pedidos;
try {
  pedidos = JSON.parse(await readFile(ruta, "utf8"));
} catch (error) {
  if (error.code === "ENOENT") {
    console.error(`No encontré el archivo: ${nombre}`);
  } else if (error instanceof SyntaxError) {
    console.error(`El archivo no es JSON válido: ${nombre}`);
  } else {
    throw error;
  }
  process.exitCode = 1;
}
if (pedidos) console.log(`Ventas del día: ${formatear(ventasDelDia(pedidos))}`);
```

(El archivo del proyecto agrega la lectura de la bandera (*flag*, una opción que se escribe con guiones en la línea de comandos) `--por-estado`, una revisión de que el JSON sea de verdad una lista de pedidos y, sin argumento, la lectura de `datos/pedidos.json` junto al programa.) Tres detalles. El `await` suelto, en el nivel superior, funciona porque el archivo es un módulo ES. Los errores **esperados** (un archivo que falta, un JSON mal escrito) se atrapan y se convierten en un mensaje claro en la salida de errores; los **inesperados** se vuelven a lanzar con `throw`, porque esconderlos sería peor. Y `process.exitCode = 1` es la forma de decirle al sistema que el programa falló: **cero** significa «todo bien» y cualquier otro número, «algo salió mal», convención que comparten todos los lenguajes y que usan los scripts y la integración continua para decidir si seguir. Si vienes de Python, es el mismo papel que `sys.argv` y `sys.exit(1)`.

> **Laboratorio interactivo: Un pequeño programa de línea de comandos que lee los pedidos de la tienda de un archivo y saca el total**
>
> Elige qué archivo le das al programa y agrega la bandera `--por-estado`: la página ejecuta la lógica del programa del proyecto (con archivos simulados, no en Node), etapa por etapa, con la terminal simulada y el código de salida. Prueba el archivo roto, el que no existe y el de productos, que es JSON válido pero no es una lista de pedidos: cada uno falla en una etapa distinta y el programa dice cuál.
>
> El programa de esta página es el mismo `total-del-dia.mjs` del proyecto, con la lectura de archivos reemplazada por tres archivos de mentira guardados aquí (y un cuarto nombre, `no-existe.json`, que no existe); la conversión del JSON y las cuentas de la caja se ejecutan de verdad. No corre en Node, así que la salida es la del programa pero no la del sistema: el mensaje que Node daría por dentro (`ENOENT`, un `SyntaxError`) el programa lo cambia por uno propio.
>
> Se usa en la página: https://aaramirez.github.io/javascript/10-node.html#10-lab-2

### Práctica (en la terminal): Corre el programa de la tienda y mira su código de salida

Vas a correr `total-del-dia.mjs` con el archivo bueno, con la bandera de estados y con dos archivos que fallan, y a leer el código de salida de cada uno. Desde la raíz del proyecto `tienda-js`:

```
# Windows (PowerShell)
node cap10-node/total-del-dia.mjs
node cap10-node/total-del-dia.mjs datos/pedidos.json --por-estado
node cap10-node/total-del-dia.mjs cap10-node/pedidos-roto.json
echo $LASTEXITCODE
node cap10-node/total-del-dia.mjs no-existe.json
echo $LASTEXITCODE

# macOS y Linux
node cap10-node/total-del-dia.mjs
node cap10-node/total-del-dia.mjs datos/pedidos.json --por-estado
node cap10-node/total-del-dia.mjs cap10-node/pedidos-roto.json
echo $?
node cap10-node/total-del-dia.mjs no-existe.json
echo $?
```

1. En el primer comando, busca la línea de ventas: debe dar 60.89 USD.
2. Con `--por-estado`, suma las tres líneas de abajo y compara con los seis pedidos.
3. Con el archivo roto y con el que no existe, mira el mensaje y el número que imprime el último `echo`.
4. Abre `cap10-node/pedidos-roto.json` y busca por qué no es JSON válido.

**Qué observar:** el programa imprime `Ventas del día: 60.89 USD` (el punto decimal es el del código; en el texto se escribe 60,89 USD): cuatro pedidos entregados, 5,26 + 12,54 + 23,04 + 20,05. Con `--por-estado`, el reparto es 4 entregados (60,89 USD), 1 cancelado (5,71 USD) y 1 pendiente (10,30 USD): los seis pedidos, de los cuales la caja solo cuenta los entregados. Los dos archivos que fallan no imprimen en la salida normal sino en la de errores, y el código es 1 en los dos; el archivo bueno termina con 0. En `pedidos-roto.json` el texto se corta a la mitad: faltan los corchetes y las llaves que lo cierran, y por eso `JSON.parse` lanza un `SyntaxError`.

## Deno: seguro por defecto y con TypeScript

El propio Ryan Dahl presentó en 2018, en la misma conferencia, la charla [«10 cosas de las que me arrepiento de Node.js»](https://www.youtube.com/watch?v=M3BM9TB-8yA) (en inglés), y de esa lista nació **Deno**, cuya versión 1.0 salió el 13 de mayo de 2020. Está construido sobre V8 y escrito en Rust. Dos ideas lo distinguen, y las dos responden a quejas de la lista. La primera: **seguro por defecto** (*secure by default*). Un script de Deno corre en una especie de caja: no puede leer archivos, usar la red ni mirar variables de entorno hasta que se lo permitas con una bandera. La segunda: **TypeScript sin configurar**: `deno run archivo.ts` ejecuta TypeScript directamente.

Deno 2.0, de octubre de 2024, aceptó el mundo de Node: entiende `package.json` y `node_modules`, y deja importar paquetes de npm con el prefijo `npm:`, de modo que un proyecto hecho para Node se puede ejecutar allí con pocos cambios. El mismo programa de la tienda se corre así (los comandos de Deno y Bun vienen de su documentación; aquí no se ejecutan):

```
deno run --allow-read=datos/pedidos.json cap10-node/total-del-dia.mjs
```

La bandera `--allow-read=datos/pedidos.json` le da permiso para leer ese archivo y ninguno más. Sin ella, Deno se detiene en la primera lectura con un mensaje que dice qué permiso falta, y en una terminal interactiva pregunta antes si quieres concederlo. Hay una bandera por tipo de permiso (`--allow-write`, `--allow-net`, `--allow-env`), y `-A` los concede todos: cómodo, y apaga justo lo que lo distingue.

*Diagrama: **Una línea de tiempo de los tres entornos.** Tres filas sobre un eje de 2009 a 2026. Node: Ryan Dahl lo presenta en JSConf EU, en Berlín, en noviembre de 2009, y en 2026 sus líneas de versión estable son la 22, la 24 y la 26. Deno: se anuncia en 2018, sale la versión 1.0 el 13 de mayo de 2020 y la 2.0 en octubre de 2024. Bun: la versión 1.0 sale el 8 de septiembre de 2023 y, en diciembre de 2025, Anthropic lo adquiere y sigue siendo de código abierto.* ([ver el diagrama](https://aaramirez.github.io/javascript/10-node.html#10-diagrama-4))

Node respondió a esa presión. Su propio **modelo de permisos** (*permission model*) apareció en Node 20 y dejó de ser experimental en las versiones 22.13 y 23.5. Se activa con `--permission` y se abren puertas con `--allow-fs-read`, `--allow-fs-write` y otras. Desde Node 25 existe también `--allow-net`, que controla la red (en la documentación figura todavía como «en desarrollo activo»). En Node 22 y 24 la red no queda bajo el modelo, y en ninguna versión lo quedan las variables de entorno.

### Práctica (en la terminal): Ponle una caja a un script de Node

Vas a ejecutar el programa de la tienda con el modelo de permisos de Node y a ver qué pasa cuando le falta un permiso. No cambia nada del proyecto. Necesitas Node 22.13 o más nuevo. Desde la raíz de `tienda-js`:

```
node --permission cap10-node/total-del-dia.mjs
node --permission --allow-fs-read=./cap10-node --allow-fs-read=./tienda.mjs cap10-node/total-del-dia.mjs
node --permission --allow-fs-read=./cap10-node --allow-fs-read=./tienda.mjs --allow-fs-read=./datos cap10-node/total-del-dia.mjs
```

1. En el primer comando, lee el error: Node ni siquiera puede abrir el programa.
2. En el segundo, el programa arranca (puede leer su propio código y `tienda.mjs`) y falla al abrir el archivo de datos. Mira `code` y `resource` al final del error.
3. En el tercero, el programa funciona.

**Qué observar:** con `--permission`, Node empieza sin permiso de leer nada, ni siquiera el archivo que ejecuta (primer comando). El segundo da `ERR_ACCESS_DENIED` con `permission: 'FileSystemRead'` y la ruta de `datos/pedidos.json` en `resource`: el programa estaba bien escrito y el permiso era lo que faltaba. El tercero imprime `Ventas del día: 60.89 USD` porque ya puede leer la carpeta `datos`. Es la misma idea de las banderas `--allow-read` de Deno, con otros nombres y sin la pregunta interactiva.

## Bun: rápido y con todo incluido

**Bun** lo creó Jarred Sumner, y su versión 1.0 salió el 8 de septiembre de 2023. En lugar de V8 usa **JavaScriptCore**, el motor de Safari. Su apuesta es el «todo incluido» (*all-in-one*): un solo programa que es entorno de ejecución, gestor de paquetes (`bun install`, con su archivo de bloqueo `bun.lock`, como en el capítulo anterior), ejecutor de pruebas y empaquetador (*bundler*, el programa que junta módulos en pocos archivos para la web, como en el capítulo 8), y que se presenta como rápido. Ejecuta TypeScript y JSX (*JavaScript XML*, la sintaxis que mezcla marcas con JavaScript) sin configuración. El programa de la tienda se corre así, según su documentación:

```
bun cap10-node/total-del-dia.mjs
```

Y `bunx` es su equivalente de `npx`. Bun busca ser compatible con las API de Node (`node:fs`, `node:path`, `process`), de modo que `total-del-dia.mjs` no cambia ni una línea. A diferencia de Deno, Bun no tiene un modelo de permisos propio: el programa corre con los permisos de tu usuario, como en Node sin `--permission`. En diciembre de 2025, Anthropic [adquirió Bun](https://bun.sh/blog/bun-joins-anthropic); según el anuncio de Bun, sigue siendo de código abierto y con licencia MIT.

El rendimiento de los tres depende del programa y de la máquina, y las cifras que circulan por la red cambian con cada versión; por eso el laboratorio de abajo no muestra tiempos. Si quieres comparar, instala los otros dos y mídelo tú con tu propio script (en PowerShell, `Measure-Command { … }`; en macOS y Linux, `time …`).

> **Laboratorio interactivo: El mismo script en Node, Deno y Bun: mira qué pide cada uno y qué permisos exige**
>
> Elige qué hace el script además de leer los pedidos (guardar un archivo, leer una variable de entorno, pedir algo por la red) y cómo lo ejecutas: sin banderas, con solo los permisos necesarios o con todo permitido. El laboratorio muestra, para cada entorno, la línea de comandos exacta y qué puertas quedan libres, permitidas o bloqueadas. Prueba «sin banderas» con las tres acciones activadas y compara cómo se detiene Deno frente a cómo siguen Node y Bun.
>
> Las banderas y los mensajes de Deno, la columna de Bun y lo que hace Node con la red (`--allow-net`, de la documentación de Node 26) vienen de la documentación de cada entorno; aquí no se ejecutan, y el laboratorio no muestra tiempos (dependen de tu máquina). Los permisos de archivos de Node sí puedes probarlos tú con la práctica del capítulo. El script base es `cap10-node/total-del-dia.mjs`, que solo lee los pedidos: imagina un script como este que además hace lo que marques abajo.
>
> Se usa en la página: https://aaramirez.github.io/javascript/10-node.html#10-lab-1

*Diagrama: **Qué puede hacer un programa en cada entorno.** Una matriz con cinco filas (una página en el navegador, Node por defecto, Node con `--permission`, Deno por defecto, Bun) y cuatro columnas (leer archivos, escribir archivos, la red, variables de entorno). La página web casi no puede nada del equipo y no tiene variables de entorno. Node y Bun, por defecto, lo pueden todo. Con `--permission`, Node pide una bandera para los archivos (y para la red, desde Node 25) y deja libres las variables de entorno. Deno bloquea todo hasta que se permite con `--allow-read`, `--allow-write`, `--allow-net` o `--allow-env`, y `-A` lo apaga.* ([ver el diagrama](https://aaramirez.github.io/javascript/10-node.html#10-diagrama-6))

*Diagrama: **Node, Deno y Bun en seis filas.** Motor (V8, V8 y JavaScriptCore), primera versión estable (2009, 2020 y 2023), permisos (libres con opción de limitar, denegados por defecto, sin modelo propio), TypeScript (Node quita los tipos al ejecutar; Deno y Bun lo ejecutan directo), paquetes (npm y `node_modules`; `package.json` e imports `npm:`; `bun install` incluido) y la forma de correr un script (`node`, `deno run` y `bun`).* ([ver el diagrama](https://aaramirez.github.io/javascript/10-node.html#10-diagrama-5))

Elegir entre los tres no es una cuestión de moda. Node es el que tiene el ecosistema más grande y el que más se usa en producción; Deno ofrece los permisos y TypeScript sin ruido; Bun, la comodidad de una sola herramienta. Como los tres entienden `node:fs` y los paquetes de npm, cambiar de uno a otro cuesta mucho menos que cambiar de lenguaje.

> **En la práctica.** Mucho de lo que usas a diario es Node sin parecerlo. El editor Visual Studio Code corre sobre Electron (una plataforma para armar aplicaciones de escritorio con tecnología web), que junta Node con Chromium (el proyecto de código abierto sobre el que se construye Chrome). `npm`, ESLint y el servidor de desarrollo de casi cualquier proyecto web son programas de Node. Y si un día un compañero de sistemas escribe un script para revisar un archivo de pedidos antes de cargarlo a otro sistema, es probable que sea un programa muy parecido al de Amparo: lee un archivo, valida su forma, imprime un resultado y termina con un código que el siguiente paso de la cadena sabe leer.

## Los servidores con Node están en Backend y APIs

Con Node no solo se escriben scripts: el módulo `node:http` abre un servidor que atiende peticiones, y sobre él se construyen los *frameworks* (marcos de trabajo: bibliotecas que dan la estructura de una aplicación) que sostienen buena parte de los servicios web. Cómo se organiza un servidor (rutas, errores, validación), cómo atiende a muchas personas con un solo hilo comparado con hilos, corrutinas y actores, y cómo se compara Node con otros entornos están en [Backend y APIs, «Concurrencia»](https://aaramirez.github.io/backend/03-concurrencia.html) y [«Frameworks»](https://aaramirez.github.io/backend/08-frameworks.html). Aquí importa lo que ya viste: el servidor es el mismo JavaScript, el mismo bucle de eventos y los mismos módulos; solo agrega el de red.

## Lo que te llevas

**Un lenguaje, varios entornos: lo que cambia son las API que rodean al lenguaje.** El problema era que Amparo quería el total del día sin abrir un navegador, y JavaScript había nacido para vivir dentro de uno. Node lo resolvió en 2009 al poner el motor V8 junto a un bucle de eventos y, alrededor, una colección de módulos propios: `node:fs` para archivos, `node:path` para rutas, `process` para los argumentos y el código de salida. Lo que se pierde es lo que dependía de la página (`window`, `document`) y lo que se gana, lo que el navegador no deja (archivos, procesos, red); y la parte del medio, `fetch` y compañía, es la misma en los dos. Un programa de línea de comandos es un archivo que lee sus argumentos, hace su trabajo y termina con un código: el de la tienda sale con 0 o con 1. Deno y Bun muestran el otro lado de la idea: otro motor, otros permisos, otro gestor, y el mismo lenguaje y las mismas API de Node, de modo que el programa de Amparo corre en los tres. Con esto termina el curso: el lenguaje (capítulos 1 a 4), las funciones y el tiempo (5 a 7) y el ecosistema (8 a 10) forman el mapa para leer cualquier proyecto de JavaScript, y [TypeScript](https://aaramirez.github.io/typescript/01-el-problema.html) es el siguiente paso natural.

## Pruébate

### Pruébate

- **¿Qué dos piezas juntó Node en 2009 para ejecutar JavaScript fuera del navegador?**
  Respuesta: El motor V8 (el de Chrome) y un bucle de eventos (con libuv), más un conjunto de módulos propios para archivos, red y procesos.
- **¿Qué existe en el navegador y no en Node, y al revés?**
  Respuesta: En el navegador existen `window`, `document` (el DOM) y `localStorage`; en Node, `process`, `node:fs`, `node:path` y `node:http`. Las dos tienen `console`, `setTimeout`, `fetch` y `URL`.
- **¿Qué trae `process.argv` cuando corres `node programa.mjs uno dos`?**
  Respuesta: Una lista con la ruta de `node`, la ruta de `programa.mjs`, `"uno"` y `"dos"`; por eso se usa `process.argv.slice(2)` para quedarse con lo que escribió quien lo ejecutó.
- **¿Para qué sirve `process.exitCode = 1` y por qué importa?**
  Respuesta: Para decirle al sistema que el programa falló: cero es «todo bien» y cualquier otro número, un error. Los scripts y la integración continua leen ese número para decidir si seguir.
- **¿Por qué `total-del-dia.mjs` atrapa `ENOENT` y `SyntaxError` pero vuelve a lanzar los demás errores?**
  Respuesta: Porque esos dos son errores esperados que se pueden explicar con un mensaje claro; los demás son inesperados, y esconderlos con un mensaje genérico dificultaría encontrar el problema.
- **¿Qué cambia entre ejecutar un script con Deno y con Node sin banderas?**
  Respuesta: Deno bloquea el acceso a archivos, red y variables de entorno hasta que se permite con `--allow-…`; Node, sin `--permission`, deja al script hacer lo mismo que tu usuario.

## Para investigar

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hace la primera línea `#!/usr/bin/env node` de muchos archivos y para qué sirve el campo `bin` de `package.json`?
   Pista: busca «shebang» y «npm bin field».
2. ¿Cómo se redirige cada una de las dos salidas a un archivo desde la terminal (`>`, `2>`, `2>&1`) y para qué sirve separarlas?
   Pista: busca «redirect stdout stderr bash PowerShell».
3. ¿Para qué sirve la variable de entorno `UV_THREADPOOL_SIZE` y qué operaciones de Node usan el grupo de hilos de libuv?
   Pista: busca «libuv threadpool UV_THREADPOOL_SIZE».
4. ¿Qué es WebAssembly y cómo lo ejecutan Node, Deno y Bun?
   Pista: busca «WebAssembly Node.js».
5. ¿Qué es una aplicación de ejecutable único (*single executable application*) de Node y qué hace `deno compile`?
   Pista: busca «Node.js single executable applications».
6. ¿Quién gobierna Node.js hoy y qué es la OpenJS Foundation?
   Pista: busca «OpenJS Foundation Node.js technical steering committee».

## Para saber más

### Para saber más

- [Introduction to Node.js](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs) · la introducción oficial de Node.js, en inglés
- [Node.js releases](https://nodejs.org/en/about/previous-releases) · el calendario de versiones y soporte, en inglés
- [Permissions](https://nodejs.org/api/permissions.html) · el modelo de permisos de Node, con todas sus banderas, en inglés
- [Security and permissions](https://docs.deno.com/runtime/fundamentals/security/) · cómo Deno bloquea y concede permisos, en inglés
- [Bun runtime](https://bun.com/docs/runtime) · la documentación del entorno de Bun, en inglés
- ["10 Things I Regret About Node.js" by Ryan Dahl](https://www.youtube.com/watch?v=M3BM9TB-8yA) · la charla de JSConf EU 2018 de la que nació Deno, en video, en inglés
