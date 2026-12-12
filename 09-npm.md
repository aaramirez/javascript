---
titulo: "npm y el ecosistema de paquetes"
curso: "JavaScript"
posicion: "Capítulo 09 de 10"
url: https://aaramirez.github.io/javascript/09-npm.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
