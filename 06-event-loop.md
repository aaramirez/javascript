---
titulo: "El event loop"
curso: "JavaScript"
posicion: "Capítulo 06 de 10"
url: https://aaramirez.github.io/javascript/06-event-loop.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
