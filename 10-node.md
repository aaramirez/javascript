---
titulo: "Node.js como entorno, Deno y Bun"
curso: "JavaScript"
posicion: "Capítulo 10 de 10"
url: https://aaramirez.github.io/javascript/10-node.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
