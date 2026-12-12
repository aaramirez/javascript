---
titulo: "Tabla de contenido"
curso: "JavaScript"
url: https://aaramirez.github.io/javascript/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
