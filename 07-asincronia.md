---
titulo: "Asincronía: callbacks, promesas y async/await"
curso: "JavaScript"
posicion: "Capítulo 07 de 10"
url: https://aaramirez.github.io/javascript/07-asincronia.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
