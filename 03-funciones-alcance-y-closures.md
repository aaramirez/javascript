---
titulo: "Funciones, alcance, closures y `this`"
curso: "JavaScript"
posicion: "Capítulo 03 de 10"
url: https://aaramirez.github.io/javascript/03-funciones-alcance-y-closures.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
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
