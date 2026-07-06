# Apunte Maestro — Semana 6 Práctica, Parte 2

## Linting (ESLint) y Documentación (OpenAPI/Swagger)

> **Semana 6 — Sábado 02/05 — Asueto docente — Material asincrónico — Profe: Valentín**
>
> **Sobre esta parte:** Segunda y última parte del apunte de la semana. Cubre dos herramientas que complementan al testing: **ESLint** (análisis estático del código, para detectar errores antes de ejecutar) y **OpenAPI/Swagger** (documentación profesional de la API REST).
>
> **Sobre el formato del material:** la cátedra grabó **dos videos asincrónicos complementarios**, ambos de Valentín:
>
> - **Video 1 — Testing + ESLint** (~1h, sábado 02/05). Cubierto en la Parte 1 del apunte y en la sección sobre ESLint de esta Parte 2.
>
> - **Video 2 — Swagger** (~13 min, viernes 01/05 con el feriado, comunicado por Discord). Cubre específicamente la documentación de APIs con OpenAPI/Swagger, presenta el editor online y herramientas alternativas, y muestra la integración con `swagger-ui-express` levantando el `/api-docs` sobre el ejemplo del MegaSuper. La sección sobre Swagger de este apunte refleja ese video, complementado con las slides oficiales (slides 17-19) y el `swaggerSpec.yaml` del repo.
>
> **Para el TP2 (26/05):** ESLint es opcional pero altamente recomendable. **Swagger es obligatorio** (*"Documentación de la API REST"*, con *"Swagger como Herramienta de Documentación de APIs"*).
>
> **Sobre lo que asumo:** Que ya leíste la Parte 1 de esta semana (testing con Jest, mocking, Supertest, buildTestApp, etc.) y que dominás la arquitectura por capas con Express. No re-explico nada de eso acá.

---

## Info operativa (recordatorio)

- **Material relacionado:** repo `ejercicio-megasuper-2026-clase6-testing`, archivos clave para esta parte: `eslint.config.js`, `server/docs/swaggerSpec.yaml`, `server/docs/swaggerSpec.json`, y las dos líneas de `server/app.js` que sirven la documentación en `/api-docs`.
- **Dependencias relevantes:** `eslint` (devDependency), `swagger-ui-express` (dependencia normal).
- **Herramientas externas que Valentín presenta en el video 2:** [Swagger Editor online](https://editor-next.swagger.io/) y [Apicurito](https://www.apicur.io/apicurito/pwa/) (ver sección 12).

---

# PARTE A — ESLint (Linting)

## 1. 🔴 Qué es ESLint y por qué importa

### 1.1 La diferencia entre testing y linting

En la Parte 1 viste que **los tests** verifican que tu código se comporte correctamente **cuando se ejecuta**. Si una función devuelve mal el resultado, el test falla. Si tira una excepción que no debería, el test falla. Todo eso requiere **correr el código**.

**ESLint trabaja en otra dimensión**: revisa tu código **sin ejecutarlo**. Lee el archivo, lo analiza estructuralmente, y te avisa de problemas que puede detectar **antes de que el código corra una sola vez**.

Esto se llama **análisis estático**. La palabra "estático" significa "del código quieto, sin movimiento" — opuesto a "dinámico" (cuando el código corre y los valores fluyen).

```
┌──────────────────────────────────────────────────────────────────┐
│                  Las dos dimensiones complementarias              │
├──────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ESLint:                                                         │
│    Lee el código → detecta problemas estructurales              │
│    Sin ejecutar nada                                             │
│    Captura: variables no definidas, imports no usados,          │
│    sintaxis sospechosa, errores tipográficos                    │
│                                                                  │
│  Jest:                                                           │
│    Ejecuta el código → verifica comportamiento esperado          │
│    Con datos reales o mockeados                                  │
│    Captura: lógica incorrecta, edge cases no manejados,         │
│    integración rota entre componentes                            │
│                                                                  │
└──────────────────────────────────────────────────────────────────┘
```

Las dos se complementan, no se reemplazan. Un test puede detectar que `precioFinal()` devuelve mal el resultado. ESLint puede detectar que escribiste `cantitad` en vez de `cantidad` antes de que ningún test haya corrido.

### 1.2 Qué cosas detecta ESLint típicamente

- **Variables no definidas.** Escribiste `cantidad` cuando la variable real se llama `producto.cantidad`. Sin ESLint, esto solo aparece cuando el código se ejecuta y JavaScript dice "cantidad is not defined".
- **Variables / imports declarados pero no usados.** Importaste una clase que nunca usás. Es código muerto.
- **Sintaxis sospechosa.** Comparar con `==` en vez de `===`. Usar `var` en vez de `let`/`const`. Tener un `if` sin llaves.
- **Convenciones de estilo.** Indentación mezclada, comillas inconsistentes, semicolons faltantes (si así lo configurás).
- **Errores tipográficos en nombres reservados.** Como `funtion` en vez de `function`.
- **Patterns peligrosos.** Funciones que reciben demasiados parámetros, funciones demasiado largas, etc. (con plugins).

### 1.3 🔴 Anécdota real: el bug que estuvo 5 clases oculto

Valentín durante la grabación demuestra ESLint sobre el código del MegaSuper. Lo corre por primera vez y aparece este error en `server/domain/Descuento.js`, dentro de `DescuentoPorCantidad`:

```js
// La línea problemática (versión de la clase 5)
const unidadesPagadas = Math.floor(cantidad / this.cantidadComprada) * this.cantidadPagada + producto.cantidad % this.cantidadComprada
//                                  ^^^^^^^
//                                  ¿de dónde sale "cantidad"? No existe en este scope.
```

**El bug:** `cantidad` (a secas) no es una variable que exista. La variable correcta es `producto.cantidad`. Sin embargo, el código **compiló sin problemas** y nunca explotó porque… el método `valorDescontado` de `DescuentoPorCantidad` **nunca fue ejecutado en clase**. Hasta semana 6, los descuentos que se usaban en el código de ejemplo eran `DescuentoFijo` y `DescuentoPorcentual`. `DescuentoPorCantidad` existe en el archivo desde hace tiempo pero nadie lo llamó.

Valentín literalmente dice en la grabación:

> *"Este es un error que hasta recién estuvimos cinco clases con este error presente y nunca nos saltó."*

**Cómo se corrige:**

```js
// Versión corregida (clase 6, después de pasar ESLint)
const unidadesPagadas = Math.floor(producto.cantidad / this.cantidadComprada) * this.cantidadPagada + producto.cantidad % this.cantidadComprada
//                                  ^^^^^^^^^^^^^^^^
//                                  con producto. adelante, ahora sí existe
```

Una palabra de diferencia. Imposible de encontrar revisando a ojo, especialmente en código que "anda" porque nunca se ejecuta esa rama. **ESLint lo encontró en milisegundos** la primera vez que corrió.

### 1.4 🔴 Segundo caso real: imports muertos en `productoRoutes.js`

Al correr ESLint, también apareció esto en `server/routes/productoRoutes.js`:

**Antes (clase 5):**
```js
import express from "express"
import { ProductoController } from "../controllers/ProductoController.js"
import { ProductoService } from "../services/ProductoService.js"          // ← nunca usado
import { ProductoRepository } from "../repositories/ProductoRepository.js" // ← nunca usado

const productoController = new ProductoController()
// ...resto del archivo, usa solo productoController
```

`ProductoService` y `ProductoRepository` se importaban pero **nunca se usaban en este archivo**. Probablemente quedaron de cuando se estaba refactorizando algo y nadie las borró. Son inofensivas (no rompen nada) pero son **ruido**: alguien que lea el archivo va a pensar que se usan en alguna parte y va a perder tiempo buscando.

ESLint las marca con el warning de `no-unused-vars`. Solución: borrar los imports.

**Después (clase 6, post-ESLint):**
```js
import express from "express"
import { ProductoController } from "../controllers/ProductoController.js"

const productoController = new ProductoController()
// ...
```

Más limpio, más legible, sin código muerto.

### 1.5 La conclusión a internalizar

**ESLint paga su costo en el primer error real que encuentra.** Una vez que lo instalás y configurás (10 minutos), corre en segundos y te avisa de cosas que de otra forma vivirían silenciosas en tu código durante semanas.

En un proyecto chico no se nota. En un TP de 4 entregas con un equipo de 3-4 personas tocando el mismo código, sí.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué diferencia hay entre análisis estático y testing? ¿Para qué sirve cada uno?*
> El **análisis estático** (ej. ESLint) revisa el código **sin ejecutarlo**: detecta problemas estructurales como variables no definidas, imports sin uso, sintaxis sospechosa y errores tipográficos. El **testing** (ej. Jest) **ejecuta el código** con datos concretos y verifica que el comportamiento sea el esperado: detecta lógica incorrecta, edge cases mal manejados y problemas de integración. Son **complementarios**: ESLint atrapa errores que existen incluso si nunca corrés el código; los tests atrapan errores que solo se manifiestan al ejecutarlo.

---

## 2. 🔴 Instalación y setup

### 2.1 Instalación

Como devDependency (no se necesita en producción):

```bash
npm install --save-dev eslint
```

### 2.2 Script en `package.json`

Para correr ESLint con un comando corto:

```json
{
  "scripts": {
    "start": "node ./server/server.js",
    "test": "node --experimental-vm-modules node_modules/jest/bin/jest.js",
    "lint": "eslint ."
  }
}
```

El **punto** después de `eslint` significa "analizá todos los archivos `.js` del proyecto **desde la carpeta actual hacia abajo**, recursivamente". ESLint sabe excluir `node_modules` automáticamente (si lo configurás).

Lo corrés con:

```bash
npm run lint
```

### 2.3 Archivo de configuración: `eslint.config.js` (flat config)

Para que ESLint sepa qué reglas aplicar, necesita un archivo de configuración. **A partir de la versión 9 de ESLint, el formato oficial es "flat config"**: un archivo `eslint.config.js` en la raíz del proyecto que exporta un array de configuraciones.

(Quizás te encuentres con tutoriales viejos que usen `.eslintrc.json` o `.eslintrc.js` — ese es el formato anterior, todavía funciona pero la cátedra adopta el nuevo.)

Este es el archivo que viene en el repo del MegaSuper:

```js
// eslint.config.js
export default [
    {
        ignores: ["node_modules/**", "index.js", "funciones.js"]
    },
    {
        languageOptions: {
            ecmaVersion: 2022,
            sourceType: "module",
            globals: {
                console: "readonly",
                process: "readonly",
            }
        },
        rules: {
            "no-unused-vars": ["warn", { argsIgnorePattern: "^_" }],
            "no-console": "off",
            "no-undef": "error",
        }
    }
]
```

Lo desglosamos en las próximas secciones.

---

## 3. 🔴 Anatomía del `eslint.config.js`

### 3.1 El export es un array

```js
export default [ /* ... config 1 ... */, /* ... config 2 ... */ ]
```

Cada elemento del array es **un bloque de configuración**. ESLint procesa los bloques en orden y los combina. En el repo hay dos bloques: uno solo de `ignores`, otro con `languageOptions` y `rules`.

### 3.2 `ignores`: archivos a NO analizar

```js
{
    ignores: ["node_modules/**", "index.js", "funciones.js"]
}
```

- `node_modules/**` → ignora todo lo que está adentro de `node_modules`. Eso no es código tuyo, no tiene sentido analizarlo.
- `index.js` y `funciones.js` → son archivos que están en el repo del MegaSuper pero quedaron de versiones anteriores del ejercicio y no son parte del backend actual. Se ignoran para que ESLint no los marque con problemas.

> **🟡 Conexión con `.gitignore`:** la idea es la misma — un archivo que dice "estas cosas se excluyen". Pero el alcance es distinto: `.gitignore` excluye del control de versiones; `ignores` de ESLint excluye del análisis estático. No se reemplazan.

### 3.3 `languageOptions`: qué dialecto de JS estás escribiendo

```js
languageOptions: {
    ecmaVersion: 2022,         // qué versión de JavaScript
    sourceType: "module",       // ESM (import/export) en vez de CommonJS (require)
    globals: {
        console: "readonly",    // console existe (es global) y es de solo lectura
        process: "readonly",    // process existe y es de solo lectura
    }
}
```

Tres cosas que ESLint necesita saber para no marcar cosas válidas como errores:

- **`ecmaVersion: 2022`** — JavaScript moderno. Permite usar arrow functions, destructuring, optional chaining, etc.
- **`sourceType: "module"`** — el código usa `import`/`export` (ESM), no `require`/`module.exports` (CommonJS). Si esto estuviera mal, ESLint te marcaría todos los `import` como sintaxis inválida.
- **`globals`** — variables que **existen sin haber sido declaradas explícitamente** porque las da el entorno. En Node, `console` y `process` están siempre disponibles aunque no las importes. Sin esta sección, ESLint con la regla `no-undef` activa marcaría `console.log(...)` como "console is not defined".

### 3.4 `rules`: las reglas que ESLint aplica

Esta es la sección que más vas a tocar. El repo trae tres reglas:

```js
rules: {
    "no-unused-vars": ["warn", { argsIgnorePattern: "^_" }],
    "no-console": "off",
    "no-undef": "error",
}
```

Cada regla tiene **un nivel de severidad**:

- **`"off"`** — la regla está apagada. No se chequea.
- **`"warn"`** — si la regla se viola, ESLint imprime un warning (texto amarillo). El comando `npm run lint` termina con éxito (exit code 0), pero te avisa.
- **`"error"`** — si la regla se viola, ESLint imprime un error (texto rojo). El comando termina con error (exit code 1). En CI/CD esto fallaría el build.

> **🟡 Para qué importa la severidad en CI/CD:** si configurás GitHub Actions para correr `npm run lint` y el comando devuelve exit code 1, el pipeline falla y nadie puede mergear el PR. Eso convierte ESLint en un guardia automático: el código con `error`-level no entra a `main` nunca. Las reglas con `warn` no bloquean pero te las muestran.

---

## 4. 🔴 Las tres reglas del repo, explicadas

### 4.1 `no-unused-vars`

```js
"no-unused-vars": ["warn", { argsIgnorePattern: "^_" }]
```

**Qué hace:** marca como warning cualquier variable, función o import **declarado pero nunca usado**.

**Por qué importa:** código muerto es ruido. Confunde al que lee, hace los archivos más largos sin razón, y a veces señala bugs (declaraste una variable pero te olvidaste de usarla → ¿quizás el código no hace lo que pensabas?).

**La opción `argsIgnorePattern: "^_"`:** ignora los **parámetros de funciones** cuyo nombre empiece con guión bajo. Esto es para casos donde **una función tiene que recibir un parámetro por su firma, pero no lo usa internamente**.

Caso real del repo del MegaSuper, en `Descuento.js`:

```js
export class DescuentoFijo {
    constructor(valor) {
        this.valor = valor
    }

    // El método recibe un producto pero NO lo usa
    // (es un descuento fijo, no depende del producto).
    // Sin embargo, la firma tiene que respetar la "interfaz" Descuento.
    valorDescontado(_producto) {     // ← guión bajo: "sé que no se usa, ignoralo"
        return this.valor
    }
}
```

`DescuentoFijo` recibe un `producto` por firma (porque otros descuentos lo necesitan: `DescuentoPorcentual` calcula `producto.precio * producto.cantidad * pct`). Pero `DescuentoFijo` no lo usa. Sin la convención del `_`, ESLint marcaría warning. Con `_producto`, ESLint entiende: "ya sé que no se usa, fue intencional, no me avises".

> **🟡 ¡Cuidado, el `_` solo aplica a parámetros de funciones, no a imports!** Esto es algo que Valentín muestra en vivo: cuando descubrió los imports muertos en `productoRoutes.js`, intentó poner `_` adelante (`import { _ProductoService } ...`) esperando que ESLint los ignorara. **No funciona.** La opción `argsIgnorePattern` se aplica únicamente al matching de **argumentos de funciones** — los nombres de imports caen en otra categoría interna de ESLint y el `^_` no los alcanza. Si tenés imports que querés mantener pero ESLint te molesta, la solución es agregar otra regla específica de imports (`varsIgnorePattern: "^_"` también dentro de `no-unused-vars`) o directamente borrarlos. Para los imports muertos del repo, la decisión correcta fue **eliminarlos**, no esconderlos con `_`.

> **🟢 Conexión con polimorfismo:** este patrón se da en cualquier lugar donde múltiples clases comparten una interfaz pero no todas usan todos los parámetros. Si alguna vez viste herencia o polimorfismo en una materia anterior, esto es lo mismo bajado a una convención de naming.

**Por qué `warn` y no `error`:** porque a veces dejás imports temporarios mientras desarrollás (los usaste en una versión anterior del archivo, todavía no decidís si los borrás). El warn te avisa, no te bloquea.

### 4.2 `no-console`

```js
"no-console": "off"
```

**Qué hace (cuando está activa):** marca el uso de `console.log`, `console.error`, etc., como problema.

**Por qué existiría una regla así:** en código de **frontend en producción**, dejar `console.log` esparcidos es un problema porque queda visible en la consola del browser del usuario, expone información, y es código muerto.

**Por qué está en `off` en este repo:** porque es un **backend** donde `console.log` es la forma legítima de loguear información a la consola del servidor (acordate del `errorLogger` de la semana 5, que usa `console.error`). Si esta regla estuviera en `warn` o `error`, ESLint tiraría warnings por todos lados.

> **🟢 En el frontend (que vas a ver desde la semana 7):** muy probable que esta misma regla se ponga en `warn` o `error`, justamente para que no queden `console.log` de debug en la versión final.

### 4.3 `no-undef`

```js
"no-undef": "error"
```

**Qué hace:** marca como **error** el uso de una variable que **no está definida ni declarada**.

**Por qué error y no warn:** porque una variable no definida es **casi siempre un bug real**. Si escribís `cantidad` en lugar de `producto.cantidad`, no es un descuido cosmético — el código va a explotar cuando se ejecute. Mejor que el build falle ahora.

**Este es el regla que pescó el bug en `DescuentoPorCantidad`.** El código tenía `Math.floor(cantidad / ...)` y `cantidad` no estaba declarada en ningún lado (no era parámetro, no era variable local, no era global). ESLint lo marcó instantáneamente.

**Importante: necesita conocer los globals.** Acordate de la sección 3.3: si no le decís que `console` y `process` existen, ESLint los marcaría como `no-undef` también. Por eso van listadas en `globals`.

### 4.4 Resumen de las tres reglas

| Regla | Severidad | Qué cubre | Por qué |
|---|---|---|---|
| `no-unused-vars` | `warn` | Variables, funciones, imports declarados y no usados | Detecta código muerto y posibles bugs por variables olvidadas |
| `no-console` | `off` | Uso de `console.*` | Apagada porque en backend es uso legítimo |
| `no-undef` | `error` | Uso de variables no definidas | **El que pescó el bug real**. Bloquea bugs antes de la ejecución |

---

## 5. 🟡 Más allá del repo: reglas útiles para ampliar

El repo trae solo tres reglas para no agobiar. Pero ESLint tiene **cientos** disponibles. Estas son algunas que vale la pena conocer porque te aparecen en proyectos profesionales:

- **`eqeqeq`** — fuerza `===` en lugar de `==`. La igualdad floja (`==`) en JS hace conversiones automáticas (`"1" == 1` es `true`) que casi siempre son bugs.
- **`prefer-const`** — si declarás una variable con `let` y nunca le reasignás, te dice "usá `const`".
- **`no-var`** — prohíbe usar `var`. En JS moderno casi nunca tiene sentido (usá `let` o `const`).
- **`no-unreachable`** — código después de un `return` que nunca se ejecuta.
- **`no-undef-init`** — `let x = undefined` no aporta vs `let x`.
- **`curly`** — fuerza que los `if`/`for`/`while` tengan llaves siempre (`if (x) y` → `if (x) { y }`).

Para el TP **no hace falta** activar todas. Las tres del repo cubren lo crítico. Si querés ampliar, hay paquetes "preset" como `eslint-config-airbnb` o `eslint-config-standard` que traen decenas de reglas ya seleccionadas con un criterio de estilo profesional. Para esta cursada con lo del repo alcanza y sobra.

---

## 6. 🔴 Cómo se usa ESLint en el flujo de trabajo

### 6.1 Tres lugares donde corre

1. **Manualmente en la terminal:** `npm run lint`. Imprime todos los problemas en la salida estándar.
2. **En el editor mientras escribís.** VS Code (y otros) tiene extensiones de ESLint que te subrayan los problemas en tiempo real, mientras tipeás. Es la forma más cómoda — los errores aparecen instantáneamente, no esperás hasta correr el comando.
3. **En CI/CD.** Cuando hacés push o abrís un PR, GitHub Actions (u otro) corre `npm run lint` automáticamente. Si hay errores (severidad `error`), el build falla y el PR no se puede mergear.

### 6.2 Salida típica de `npm run lint`

Cuando corrés el comando y hay problemas, ves algo así:

```
/path/server/domain/Descuento.js
  28:24  error    'cantidad' is not defined          no-undef

/path/server/routes/productoRoutes.js
  3:10  warning  'ProductoService' is defined but never used      no-unused-vars
  4:10  warning  'ProductoRepository' is defined but never used   no-unused-vars

✖ 3 problems (1 error, 2 warnings)
```

Estructura:
- **Archivo afectado** (path completo).
- **Línea:columna** del problema.
- **Severidad** (`error` o `warning`).
- **Mensaje descriptivo**.
- **Nombre de la regla** que se violó (te sirve para buscar más info o para desactivarla puntualmente si fuese necesario).

### 6.3 Cuando todo está limpio

```
$ npm run lint
$ 
```

Sin output, exit code 0. Eso significa "todo OK".

---

# PARTE B — Documentación con OpenAPI / Swagger

> **🟢 Nota sobre esta parte:** este bloque está armado a partir del **segundo video asincrónico de Valentín** (~13 min, dedicado específicamente a Swagger), las **slides oficiales** de la cátedra (slides 17-19) y el **repo** (que trae un `swaggerSpec.yaml` profesional de 404 líneas y la configuración para servirlo en `/api-docs`). El video es más corto que el de Testing pero cubre las decisiones clave: estructura del archivo, schemas con `$ref`, integración con `swagger-ui-express`, y dos herramientas externas (Swagger Editor online y Apicurito) que se ven en la **sección 12**.

## 7. 🔴 Qué es OpenAPI / Swagger y por qué importa

### 7.1 El problema que resuelve

Imaginate la situación: el equipo backend del TP terminó la API de Sweet Medical. El equipo frontend tiene que consumirla, pero **no sabe** cuáles son los endpoints, qué parámetros aceptan, qué devuelven, qué códigos de error pueden tirar.

Las opciones tradicionales:

1. **Que el back le mande un Word con la doc.** Se desactualiza el día 1.
2. **Que el front le pregunte al back por Slack cada vez.** Pierden ambos tiempo.
3. **Que el front lea el código del back para entender los endpoints.** No es su trabajo y es propenso a errores.

**Lo que se necesita** es una forma estándar, máquina-legible y siempre actualizada de describir una API. Algo que cualquiera (humano o herramienta) pueda leer y saber: rutas, métodos, parámetros, formato de request, formato de response, códigos de error.

**OpenAPI** es esa forma estándar. **Swagger** es el conjunto de herramientas más popular para trabajar con OpenAPI.

### 7.2 OpenAPI vs Swagger (cuál es cuál)

Es una distinción que genera confusión porque históricamente los nombres se mezclaron:

- **Swagger** fue el nombre original del proyecto (creado en 2011). El equipo definió tanto la **especificación** (cómo se describe una API) como las **herramientas** (la UI, los generadores de código).
- En 2015 la especificación fue donada a la Linux Foundation y rebautizada **OpenAPI Specification**. Las herramientas siguieron llamándose **Swagger** (Swagger UI, Swagger Editor, Swagger Codegen).

Hoy en día:

- **OpenAPI** = la especificación (el "idioma" para describir APIs). Versiones: 2.0 (vieja), 3.0, 3.1 (actual).
- **Swagger** = las herramientas para trabajar con OpenAPI (Swagger UI, etc.).

En la práctica la gente sigue diciendo "Swagger" para referirse a todo. Para esta materia, podés tratarlos como sinónimos sin problema.

### 7.3 Qué te da exactamente

Cuando tu API tiene un archivo OpenAPI bien escrito, obtenés tres cosas:

1. **Documentación interactiva.** Swagger UI renderiza el archivo como una página web donde podés ver cada endpoint, expandir su descripción, ver los schemas de request/response, y **probarlo desde el navegador** (con un botón "Try it out" que dispara un HTTP request real).
2. **Documentación siempre sincronizada.** Si tu archivo OpenAPI vive en el repo, viaja con el código. Se versiona. Se actualiza junto con los cambios. No hay un Word perdido en Drive.
3. **Generadores automáticos.** Hay herramientas que toman un archivo OpenAPI y generan código cliente automáticamente (un SDK para que el front consuma la API sin escribirlo a mano). Esto excede esta cursada pero existe.

### 7.4 Lo que pide TP2

La consigna textual del TP2 dice:

> *"Swagger como Herramienta de Documentación de APIs. Está permitido la utilización de alguna dependencia que genere el contenido de Swagger."*

O sea: tu API REST de Sweet Medical tiene que tener un archivo OpenAPI (típicamente YAML o JSON) que describa **todos los endpoints**, y tiene que estar publicado para que sea consultable. Lo de "alguna dependencia que genere el contenido" se refiere a paquetes como `swagger-jsdoc` que te permiten escribir la doc como comentarios en el código en vez de mantener un YAML separado. **No es obligatorio usar esos paquetes**; podés escribir el YAML/JSON directo, como hace el MegaSuper.

---

## 8. 🔴 Estructura básica de un archivo OpenAPI

OpenAPI se puede escribir en **YAML** o en **JSON**. Son intercambiables (son dos formas de escribir lo mismo). El repo del MegaSuper trae las dos: `swaggerSpec.yaml` para que vos lo edites y leas, y `swaggerSpec.json` derivado (es el que sirve `swagger-ui-express`).

YAML es **más legible** para humanos. JSON es más explícito (no depende de la indentación). Para escribir a mano, YAML conviene.

### 8.1 Anatomía mínima

Un archivo OpenAPI básico tiene tres bloques de primer nivel:

```yaml
openapi: "3.0.3"        # versión de la especificación

info:                    # metadata de la API
  title: MegaSuper
  description: "API REST para la gestión de productos del supermercado"
  version: "1.0.0"

paths:                   # los endpoints
  /productos:
    get:                 # GET /productos
      summary: Listar productos
      # ... detalles ...
    post:                # POST /productos
      summary: Crear producto
      # ...
  /productos/{id}:
    get:                 # GET /productos/:id
      summary: Obtener producto por ID
      # ...
```

Tres conceptos clave:

- **`openapi`** — versión de la especificación. El repo usa `3.0.3`. Es la versión estable más común.
- **`info`** — metadata: título, descripción, versión de **tu API** (no de OpenAPI).
- **`paths`** — el corazón del archivo. Por cada ruta, describís qué métodos HTTP acepta y qué hace cada uno.

### 8.2 Estructura típica completa

Una API en producción suele tener cuatro bloques de primer nivel:

```yaml
openapi: "3.0.3"
info: { ... }
tags: [ ... ]         # agrupaciones de endpoints (opcional pero útil)
paths: { ... }        # los endpoints
components:           # piezas reutilizables (schemas, parámetros, responses)
  schemas: { ... }
  parameters: { ... }
  responses: { ... }
```

El bloque `components` es la clave para que el archivo no se vuelva un monstruo de duplicación. Lo vemos en detalle en la sección 10.

---

## 9. 🔴 Documentar un endpoint: paso a paso

Vamos a recorrer cómo se documenta **un endpoint completo del MegaSuper**, sobre código real del repo. Voy a usar `GET /productos` (listar productos paginados con filtros) como ejemplo porque es el más rico.

### 9.1 La estructura del endpoint en YAML

```yaml
paths:
  /productos:
    get:
      tags:
        - Productos
      summary: Listar productos
      description: "Devuelve una lista paginada de productos activos. Admite filtros por precio y categoría."
      parameters:
        - name: page
          in: query
          description: "Número de página (debe ser entero positivo)"
          schema:
            type: integer
            minimum: 1
            default: 1
        - name: limit
          in: query
          description: "Cantidad de productos por página"
          schema:
            type: integer
            minimum: 1
            default: 10
        - name: precioMin
          in: query
          description: "Precio mínimo para filtrar"
          schema:
            type: number
            minimum: 0
        - name: precioMax
          in: query
          schema:
            type: number
            minimum: 0
        - name: categoria
          in: query
          schema:
            type: string
            example: Bebidas
      responses:
        200:
          description: Lista de productos obtenida correctamente
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    example: success
                  data:
                    type: array
                    items:
                      $ref: "#/components/schemas/Producto"
                  paginacion:
                    $ref: "#/components/schemas/Paginacion"
        400:
          $ref: "#/components/responses/BadRequest"
```

### 9.2 Pieza por pieza

- **`tags: - Productos`** — etiqueta para agrupar endpoints en la UI. Todos los de productos quedan juntos en una sección plegable.
- **`summary`** — título corto que aparece en el listado de endpoints.
- **`description`** — explicación más larga, visible cuando expandís el endpoint.
- **`parameters`** — lista de parámetros aceptados. Cada uno tiene:
  - `name`: el nombre.
  - `in`: dónde va (`query`, `path`, `header`, `cookie`). Acá son query strings.
  - `description`: explicación.
  - `schema`: tipo de dato, restricciones, default. Acá vemos `type: integer/number/string`, `minimum: 1`, `default: 1`.
- **`responses`** — los códigos de respuesta posibles. Cada uno tiene:
  - El código HTTP como clave (`200`, `400`, etc.).
  - `description`: qué significa.
  - `content`: si devuelve algo, qué formato (`application/json`) y qué estructura (`schema`).

### 9.3 La forma de la respuesta exitosa

Mirá cómo se describe el JSON que devuelve un `200`:

```yaml
schema:
  type: object
  properties:
    status:
      type: string
      example: success          # ejemplo de valor: "success"
    data:
      type: array
      items:
        $ref: "#/components/schemas/Producto"   # referencia a un schema
    paginacion:
      $ref: "#/components/schemas/Paginacion"   # otra referencia
```

Notá los **`$ref`** — son referencias a definiciones que están en otra parte del archivo (en `components/schemas`). Esto es lo que evita duplicar. Si tenés que documentar 20 endpoints que devuelven `Producto`, definís el schema **una vez** y lo referencias 20 veces. La próxima sección lo desarrolla.

### 9.4 Documentar un endpoint con body (POST)

Para los endpoints que reciben body (POST, PUT, PATCH), se agrega un bloque `requestBody`:

```yaml
post:
  tags:
    - Productos
  summary: Crear producto
  requestBody:
    required: true
    content:
      application/json:
        schema:
          $ref: "#/components/schemas/ProductoInput"
        example:
          nombre: Yerba Tradicional
          precio: 3200
          cantidad: 20
          categoria: Alimentos
  responses:
    201:
      description: Producto creado correctamente
      content:
        application/json:
          schema:
            type: object
            properties:
              status:
                type: string
                example: success
              data:
                $ref: "#/components/schemas/Producto"
    400:
      $ref: "#/components/responses/BadRequest"
    409:
      $ref: "#/components/responses/Conflict"
    422:
      $ref: "#/components/responses/UnprocessableEntity"
```

`requestBody` describe el body esperado: si es obligatorio (`required: true`), el `content-type` (`application/json`), y el `schema` del body. Más un `example` que aparece en la UI como sugerencia.

### 9.5 🟡 Otros endpoints habituales: el `seed` (caso real del repo)

Cuando documentes tu API en el TP2, vas a tener probablemente más operaciones que las del CRUD clásico. **Valentín menciona explícitamente** el caso del **endpoint `seed`** del MegaSuper: una ruta que **carga datos de prueba** en el repository de un saque, para que la API arranque con productos disponibles sin tener que crearlos a mano uno por uno con POST.

Es muy común tener un `seed` (o `bulk`, o `cargar-datos-prueba`) en aplicaciones de cursada porque facilita el testing manual y las demos. **Hay que documentarlo igual que el resto**. El swagger del MegaSuper trae uno especialmente bien diseñado, mostrando dos patrones interesantes:

```yaml
paths:
  /productos/seed:
    post:
      tags:
        - Productos
      summary: Cargar productos de prueba
      description: "Inserta un conjunto de productos en lote. Si no se envía cuerpo, usa una lista de 10 productos por defecto."
      requestBody:
        required: false       # ← El body es OPCIONAL (patrón 1)
        content:
          application/json:
            schema:
              type: array     # ← El body es un ARRAY (patrón 2)
              items:
                $ref: "#/components/schemas/ProductoInput"
            example:
              - nombre: Coca-Cola 1.5L
                precio: 2500
                cantidad: 50
                categoria: Bebidas
              - nombre: Agua Mineral 500ml
                precio: 800
                cantidad: 100
                categoria: Bebidas
      responses:
        201:
          description: Productos cargados correctamente
          content:
            application/json:
              schema:
                type: object
                properties:
                  status:
                    type: string
                    example: success
                  data:
                    type: array
                    items:
                      $ref: "#/components/schemas/Producto"
```

**Dos patrones a notar:**

1. **`required: false`** — el cuerpo del request es opcional. Si el cliente manda un array de productos, se cargan esos. Si manda el request vacío, el servidor usa **una lista de 10 productos por defecto** (la lógica está hardcodeada en el service). Esto está bueno porque permite usar el endpoint para una demo rápida (sin cuerpo) o para cargar tus propios datos de prueba (con cuerpo).
2. **`schema: type: array`** — el body **no es un objeto individual**, sino una **lista** de objetos. La sintaxis para indicarlo es `type: array` + `items: { $ref: ... }`. Esto se aplica también a cualquier endpoint que reciba o devuelva una colección.

**Recomendación para Sweet Medical:** si vas a tener un seed (probablemente sí, para cargar médicos, especialidades, planes, etc.), documentalo siguiendo este mismo patrón: body opcional, datos por defecto en el servicio, y `type: array` para el body en caso de que se mande. Los compañeros y los docentes van a poder probar la app más rápido si ven cómo cargar datos de un toque.

---

## 10. 🔴 Reutilización con `components` y `$ref`

Esta sección es la que separa una doc OpenAPI "para salir del paso" de una doc profesional. Sin esto, terminás copiando los mismos schemas en cada endpoint y el archivo se vuelve inmantenible.

### 10.1 La idea

El bloque `components` al final del archivo define **piezas reutilizables**:

- `schemas` — formas de objetos (un `Producto`, una `Paginacion`, etc.).
- `parameters` — parámetros que se repiten en varios endpoints (un `id` de path, por ejemplo).
- `responses` — respuestas que se repiten (todos los `400` del MegaSuper devuelven el mismo formato).

Cualquier endpoint puede referenciar una pieza con `$ref: "#/components/.../Nombre"`.

### 10.2 Schemas en el MegaSuper

El `swaggerSpec.yaml` define varios schemas. Te muestro tres:

```yaml
components:
  schemas:

    Producto:
      type: object
      properties:
        id:
          type: integer
          example: 1
        nombre:
          type: string
          minLength: 3
          example: Coca-Cola 1.5L
        precio:
          type: number
          minimum: 0
          example: 2500
        cantidad:
          type: integer
          minimum: 1
          example: 50
        categoria:
          type: string
          minLength: 3
          example: Bebidas
        eliminado:
          type: boolean
          example: false
        descuentos:
          type: array
          items:
            $ref: "#/components/schemas/Descuento"

    ProductoInput:
      # Sin id ni eliminado: son campos que setea el sistema, no el cliente
      type: object
      required:
        - nombre
        - precio
        - cantidad
        - categoria
      properties:
        nombre:
          type: string
          minLength: 3
        precio:
          type: number
          minimum: 0
        cantidad:
          type: integer
          minimum: 1
        categoria:
          type: string
          minLength: 3

    Paginacion:
      type: object
      properties:
        numeroPagina:
          type: integer
          example: 1
        limitePorPagina:
          type: integer
          example: 10
        totalPaginas:
          type: integer
          example: 3
        totalProductos:
          type: integer
          example: 25

    ErrorResponse:
      type: object
      properties:
        status:
          type: string
          example: fail
        message:
          type: string
          example: Descripción del error
        timestamp:
          type: string
          format: date-time
          example: "2026-04-30T12:00:00.000Z"
```

### 10.3 Diferencia entre `Producto` y `ProductoInput`

Esto es una sutileza importante que vale para tu TP:

- **`Producto`** describe el objeto **tal como sale del backend**. Tiene `id` (lo asigna el sistema), `eliminado` (lo maneja el sistema), `descuentos` (lista vacía al crear).
- **`ProductoInput`** describe el objeto **tal como entra al backend** en un POST/PUT. **NO tiene `id`** (lo asigna el servidor) ni `eliminado` (no es del cliente). Tiene `required: [...]` con los campos obligatorios.

Esa separación entre "schema de salida" y "schema de entrada" es **práctica estándar profesional**. Para el TP del Sweet Medical, vas a querer hacer lo mismo con tus entidades (`Turno` vs `TurnoInput`, `Paciente` vs `PacienteInput`, etc.).

### 10.4 Parámetros reutilizables

Si un parámetro (como `id` de path) se repite en varios endpoints, se define una vez en `components.parameters`:

```yaml
components:
  parameters:
    ProductoId:
      name: id
      in: path
      required: true
      description: "ID del producto (entero positivo)"
      schema:
        type: integer
        minimum: 1
        example: 1
```

Y se referencia donde haga falta:

```yaml
paths:
  /productos/{id}:
    get:
      parameters:
        - $ref: "#/components/parameters/ProductoId"
      # ...
    put:
      parameters:
        - $ref: "#/components/parameters/ProductoId"
      # ...
    delete:
      parameters:
        - $ref: "#/components/parameters/ProductoId"
      # ...
```

Tres usos, una sola definición.

### 10.5 Responses reutilizables

Lo mismo con las respuestas de error. Todos los `400` del MegaSuper tienen la misma estructura:

```yaml
components:
  responses:
    BadRequest:
      description: "Solicitud inválida — parámetros o cuerpo mal formados"
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/ErrorResponse"
          example:
            status: fail
            message: "El campo 'precio' debe ser un número mayor a 0"
            timestamp: "2026-04-30T12:00:00.000Z"

    NotFound:
      description: Producto no encontrado o eliminado
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/ErrorResponse"
          example:
            status: fail
            message: Producto con id 99 no encontrado
            timestamp: "2026-04-30T12:00:00.000Z"

    Conflict:
      description: Ya existe un producto con ese nombre
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/ErrorResponse"
          example:
            status: fail
            message: "Ya existe un producto con el nombre 'Coca-Cola 1.5L'"
            timestamp: "2026-04-30T12:00:00.000Z"

    UnprocessableEntity:
      description: Los valores del cuerpo no cumplen las reglas de negocio
      content:
        application/json:
          schema:
            $ref: "#/components/schemas/ErrorResponse"
          example:
            status: fail
            message: El nombre debe tener al menos 3 caracteres
            timestamp: "2026-04-30T12:00:00.000Z"
```

Cada response referencia el `ErrorResponse` schema (definido en `schemas`), y los endpoints referencian la response completa.

Esto es **muy** consistente con lo que viene del manejo de errores de la semana 5: cada error tira un `AppError` con un código HTTP específico (400/404/409/422) y un formato JSON estándar. El swagger refleja exactamente eso.

### 10.6 La sintaxis del `$ref`

La sintaxis es **siempre la misma**:

```
$ref: "#/components/<tipo>/<NombreDelComponente>"
```

- `#` significa "en este mismo archivo".
- `/components/<tipo>/` indica qué tipo de componente: `schemas`, `parameters`, `responses`, etc.
- `<NombreDelComponente>` es la clave que le pusiste.

Si vieras `$ref: "shared.yaml#/components/schemas/Foo"`, eso referencia un componente en **otro archivo**. Para tu TP probablemente alcance con referencias internas (`#/`).

### 10.7 Beneficios concretos

1. **Mantenibilidad.** Si cambiás el formato de `ErrorResponse` (agregás un campo `code`, por ejemplo), lo cambiás en un solo lugar.
2. **Legibilidad.** Los endpoints quedan mucho más cortos porque no repiten schemas.
3. **Consistencia.** No hay riesgo de que dos endpoints describan "el mismo error" con dos formatos ligeramente distintos.

> **🎯 Para el parcial, si te preguntan:**
> *¿Para qué sirve `$ref` en OpenAPI?*
> Permite **referenciar componentes reutilizables** definidos en `components/schemas`, `components/parameters` o `components/responses`. En lugar de copiar la misma definición en varios endpoints (un schema de `Producto`, un parámetro `id`, una respuesta `400 BadRequest`), se define una vez y se referencia con `$ref: "#/components/.../Nombre"`. Esto mejora **mantenibilidad** (un solo lugar para cambiar), **legibilidad** (endpoints más cortos) y **consistencia** (la misma definición en todos lados).

---

## 11. 🔴 Publicación: servir Swagger UI con `swagger-ui-express`

Tener el archivo `swaggerSpec.yaml` está bien, pero solo es útil si alguien lo **lee renderizado como página web**. El paquete `swagger-ui-express` toma el archivo y lo monta como una ruta en tu app de Express, donde queda accesible desde el navegador.

### 11.1 Instalación

```bash
npm install swagger-ui-express
```

(Es una dependencia normal, no dev — porque la app de producción la usa para servir la documentación.)

### 11.2 Cómo se monta en el `app.js` del MegaSuper

Estas son las **dos líneas que sí son nuevas de esta semana** en `server/app.js`:

```js
import express from "express"
import cors from "cors"
import dotenv from "dotenv"
import router from "./routes/router.js"
import { notFoundHandler } from "./middlewares/notFoundHandler.js"
import { errorLogger } from "./middlewares/errorLogger.js"
import { errorHandler } from "./middlewares/errorHandler.js"

// ↓ Imports nuevos para Swagger
import { createRequire } from "module"
import swaggerUi from "swagger-ui-express"

const require = createRequire(import.meta.url)
const swaggerSpec = require("./docs/swaggerSpec.json")

dotenv.config()

const app = express()

app.use(express.json())
app.use(cors())

// ↓ La línea que monta la doc en /api-docs
app.use("/api-docs", swaggerUi.serve, swaggerUi.setup(swaggerSpec))

app.use(router)
app.use(notFoundHandler)
app.use(errorLogger)
app.use(errorHandler)

export default app
```

### 11.3 Desglose

**El `createRequire` para cargar JSON:**

```js
import { createRequire } from "module"
const require = createRequire(import.meta.url)
const swaggerSpec = require("./docs/swaggerSpec.json")
```

¿Por qué este lío en lugar de `import swaggerSpec from "./docs/swaggerSpec.json"`?

Porque el proyecto usa **ESM** (`"type": "module"` en `package.json`) y la versión estable de Node todavía considera los `import` de JSON como experimental. `createRequire` te da un `require` al estilo CommonJS específicamente para cargar archivos no-JS (como el JSON). En versiones futuras de Node esto se va a poder hacer con `import` directo, pero hoy por hoy esta es la forma robusta.

**Notá que se carga el `.json`, no el `.yaml`.** El paquete `swagger-ui-express` espera el objeto JS plano (o algo equivalente). El YAML es para que vos lo edites cómodo; el JSON es el "compilado" que la app consume. En proyectos reales hay herramientas que convierten YAML → JSON automáticamente al hacer build. En este repo se mantienen los dos sincronizados a mano (o probablemente con algún script externo).

**El `app.use("/api-docs", ...)`:**

```js
app.use("/api-docs", swaggerUi.serve, swaggerUi.setup(swaggerSpec))
```

Esta línea **monta dos middlewares** sobre el prefijo `/api-docs`:

1. **`swaggerUi.serve`** — sirve los archivos estáticos de Swagger UI (HTML, CSS, JS) que vienen empaquetados en el paquete.
2. **`swaggerUi.setup(swaggerSpec)`** — devuelve un handler que arma la página HTML específica para tu spec.

Cuando alguien visita `http://localhost:3000/api-docs`, ve la página de Swagger UI con tu API documentada interactivamente.

### 11.4 Qué se ve en `/api-docs`

Cuando todo está montado y la app levantada, abrís un navegador en `http://localhost:3000/api-docs` y aparece una página con:

- El título y descripción de la API (de `info`).
- Una lista plegable de endpoints, agrupados por `tags` (Productos, en el caso del MegaSuper).
- Cada endpoint se puede **expandir** para ver: parámetros, request body esperado, ejemplos, y todos los códigos de respuesta posibles con sus schemas.
- Un botón **"Try it out"** en cada endpoint que te permite **ejecutar el request desde el navegador**. Llenás los parámetros, apretás "Execute", y ves la respuesta real del servidor.

Es prácticamente "Postman dentro de la página de tu API". Muy útil para QA, para que el equipo frontend explore, y para demos rápidas.

### 11.5 Convención de URL

`/api-docs` es la convención **más común** pero no la única. Otros nombres habituales: `/docs`, `/swagger`, `/api/docs`. La cátedra usa `/api-docs`; mantenelo así en tu TP por consistencia.

### 11.6 🟢 Forma alternativa que vas a encontrar en otros tutoriales (y en las slides)

El método que mostramos arriba (con `createRequire`) **no es el único**. Las slides oficiales de la cátedra muestran una forma distinta para cargar el archivo de spec, usando `readFile` de `fs/promises`:

```js
import express from "express"
import swaggerUiExpress from "swagger-ui-express"
import { readFile } from "fs/promises"

const swaggerDocument = JSON.parse(
    await readFile(new URL("../docs/api-docs.json", import.meta.url)),
)

export function swaggerRoutes() {
    const router = express.Router()
    router.use("/api-docs", swaggerUiExpress.serve)
    router.get("/api-docs", swaggerUiExpress.setup(swaggerDocument))
    return router
}
```

**Diferencias con el método del repo:**

| Aspecto | Método del repo (createRequire) | Método de las slides (readFile) |
|---|---|---|
| **Cómo carga el JSON** | `createRequire` + `require()` (síncrono) | `readFile` + `JSON.parse` (asíncrono, top-level await) |
| **Sintaxis** | 3 líneas en `app.js` | Función `swaggerRoutes()` aparte |
| **Montaje en Express** | `app.use("/api-docs", serve, setup(spec))` | Router separado con `router.use` + `router.get` |
| **Resultado final** | Idéntico — el browser ve la misma UI en `/api-docs` |

**Cuál elegir:** la del repo es más directa y es la que muestra el video. La de las slides separa la responsabilidad en una función exportable, lo que puede ser útil si tu `app.js` ya es muy grande. **Las dos son válidas**; no hay una "correcta". Si vas a copiar código de algún tutorial externo, podés encontrarte con cualquiera de las dos — saber que existen evita confusión.

> **🟡 Atención al detalle del archivo:** las slides usan `api-docs.json` como nombre de archivo, el repo usa `swaggerSpec.json`. Es solo una convención de naming, vos elegís. Para mantener consistencia con el repo del MegaSuper, usá `swaggerSpec.{yaml,json}`.

---

## 12. 🟡 Herramientas auxiliares: Swagger Editor online y Apicurito

Valentín dedica buena parte del video 2 a mostrar **dos editores externos** que pueden ayudarte a trabajar con OpenAPI sin tener que escribir todo el YAML a mano desde cero. No son obligatorios para el TP — el repo del MegaSuper escribe el `swaggerSpec.yaml` directamente y eso alcanza — pero son útiles especialmente cuando estás aprendiendo o cuando querés iterar rápido sobre una doc grande.

### 12.1 Swagger Editor online

**URL:** [https://editor-next.swagger.io/](https://editor-next.swagger.io/)

Es un editor web de la propia gente de Swagger, con tres características que lo hacen muy práctico:

1. **Editor YAML a la izquierda, preview renderizado a la derecha**, en tiempo real. Cada vez que modificás el YAML, la vista de la derecha se actualiza inmediatamente mostrando cómo se verá la doc final.
2. **Plantillas de ejemplo precargadas**. Cuando entrás, viene con ejemplos cargables (PetStore, streetlights, etc.) que sirven como punto de partida — abrís uno, ves cómo está armado, y lo modificás para tu caso.
3. **Detección de errores en vivo**. Si te equivocás en la indentación de YAML o referencias algo que no existe (un `$ref` apuntando a un schema inexistente, por ejemplo), el editor te lo marca con un mensaje claro.

**Flujo típico**: armás tu doc en el editor → cuando está lista, copiás el YAML al archivo `swaggerSpec.yaml` de tu proyecto.

> **🟢 Notá:** el editor también permite cargar tu archivo existente para verificarlo. Si ya tenés un `swaggerSpec.yaml` armado y querés chequear que esté bien antes de subirlo, lo pegás ahí y verificás que la preview se renderice sin errores.

### 12.2 Apicurito (alternativa low-code)

**URL:** [https://www.apicur.io/apicurito/pwa/](https://www.apicur.io/apicurito/pwa/)

Es una herramienta **alternativa** al Swagger Editor. La diferencia clave: en vez de obligarte a escribir YAML/JSON, **te muestra formularios visuales** para definir endpoints, parámetros y schemas. Es un editor *low-code* (más visual, menos texto).

**Flujo típico:**

1. Entrás a Apicurito.
2. Importás tu archivo OpenAPI existente (`swaggerSpec.json` o `swaggerSpec.yaml`).
3. Te muestra una vista con los **paths** de tu API a la izquierda. Hacés clic en uno (`/productos`, por ejemplo) y aparece a la derecha un panel con los verbos HTTP que acepta (GET, POST, etc.).
4. Para cada verbo, podés editar `summary`, `description`, `tags`, `parameters`, `responses`, etc. — todo desde formularios, sin tocar YAML.
5. Cuando terminás, exportás de vuelta a YAML o JSON.

**Ejemplo concreto: agregar un endpoint nuevo desde la UI**

Valentín muestra en vivo cómo agregar un endpoint que no existe. Imaginate que en tu Sweet Medical querés agregar un `/servicios` que el MegaSuper no tiene:

1. **Crear el path**: hacés clic en "Add Path" (o el botón equivalente). Te aparece un input donde escribís `/servicios`.
2. **Definir verbos**: una vez creado el path, te aparecen botones para agregar cada verbo HTTP (GET, POST, PUT, DELETE). Hacés clic en GET, por ejemplo.
3. **Completar metadata del verbo**: aparecen formularios para `summary`, `description` y `tags`. Llenás cada uno.
4. **Agregar parámetros y responses**: en sub-paneles, agregás query params, path params, request body (si aplica) y todas las respuestas posibles con sus schemas (referenciando los `components` que ya tenés).
5. **Exportar**: una vez listo, "Export" → te baja un YAML o JSON con todo lo nuevo más lo que ya tenías.

El YAML resultante de este paso es exactamente equivalente al que escribirías a mano — la diferencia es que el formulario te guía sobre qué campos pueden ir, qué tipos aceptan y previene errores típicos (indentación, claves mal escritas, referencias rotas).

**Cuándo conviene cada uno:**

| Herramienta | Cuándo conviene |
|---|---|
| Swagger Editor online | Querés ver y editar el YAML directamente, con preview en vivo. Aprendizaje del formato. Cambios chicos. |
| Apicurito | Preferís editar visualmente sin manejar YAML. Cuando vas a agregar muchos endpoints nuevos. Para equipos donde no todos están cómodos con YAML. |
| Editor de archivos (VS Code) | Cuando ya manejás bien el formato y querés editar dentro de tu proyecto con git, autocomplete y resaltado. La forma "definitiva" cuando tu doc ya es estable. |

### 12.3 🟢 Mención: uso de IA generativa para Swagger

Valentín comenta explícitamente que **se puede usar IA generativa** (Claude, ChatGPT, etc.) para generar la primera versión del swagger a partir del código del backend, **con una salvedad importante** que cita textualmente:

> *"Siempre que [se] prompt[ee de modo que] no [dé] respuestas que no esperamos, o rutas que quizás no tienen que ver con lo que tiene este proyecto."*

Traducido: la IA puede acelerarte mucho el primer borrador, pero **tenés que revisarlo línea por línea**. Es propensa a inventar endpoints que no existen, inventar parámetros, o no respetar exactamente las convenciones de tu proyecto.

**Flujo recomendado si usás IA:**

1. Le pasás el código de tus controllers/routers y le pedís que genere un Swagger inicial.
2. **Revisás endpoint por endpoint** comparando contra el código real.
3. Verificás que los schemas coincidan con la forma real de tus objetos (no que la IA haya inventado campos).
4. Pegás el resultado revisado en el Swagger Editor para validar sintaxis.
5. Ajustás los detalles a mano.

Esto te ahorra horas de tipeo pero **no** te ahorra el trabajo de pensar la doc — solo el de escribirla físicamente.

### 12.4 La decisión práctica para el TP2

Para Sweet Medical, una combinación pragmática:

1. **Primera versión rápida**: IA generativa con el código del backend como input → revisión exhaustiva contra el código real.
2. **Validación y preview**: pegás el YAML en Swagger Editor online y verificás que renderice limpio + no haya errores de referencias.
3. **Edición continua**: archivo `swaggerSpec.yaml` en tu repo, editado desde VS Code con un plugin de YAML si querés.

Apicurito queda como **opción si tu equipo prefiere editar visualmente** o si te resulta cómodo para iteraciones grandes.

---

## 13. 🟡 Aplicación al TP2: tu checklist de Swagger

Para que la consigna de "Documentación de la API REST" del TP2 esté cubierta, necesitás:

### 13.1 Archivo de spec

- **Un archivo OpenAPI 3.0** (YAML o JSON, dale a YAML por legibilidad) en `server/docs/swaggerSpec.yaml` (o donde te quede cómodo). Si lo escribís en YAML, generá el JSON correspondiente (con un script o online, hay varios convertidores).
- **`info`** completo: título "Sweet Medical", descripción real, versión.
- **Todos los endpoints** que tu API expone, con `summary`, `description`, parámetros, request body (si aplica) y todos los códigos de respuesta posibles.

### 13.2 Schemas

- **Por cada entidad de dominio**, un schema en `components.schemas`: `Turno`, `Medico`, `Paciente`, `Especialidad`, `Plan`, `ObraSocial`, etc.
- **Por cada entidad que se crea/actualiza**, un schema separado `<Entidad>Input` (sin campos que setea el sistema como `id`, timestamps, etc., con `required`).
- **`Paginacion`** y **`ErrorResponse`** como schemas separados (los vas a referenciar muchas veces).

### 13.3 Components reutilizables

- **Parámetros que se repiten** (típicamente los `id` de path) → `components.parameters`.
- **Respuestas de error que se repiten** (todos los 400, 404, 409, 422) → `components.responses`.

### 13.4 Publicación

- **`swagger-ui-express`** instalado.
- **Línea en `app.js`** que sirve la doc en `/api-docs`.
- Verificación manual: corré la app, abrí `http://localhost:3000/api-docs`, comprobá que cargue y que los endpoints estén todos.

### 13.5 Algo a tener en cuenta

**La documentación se hace EN PARALELO al desarrollo**, no al final. Si lo dejás para la última semana, vas a tener un yaml gigante por documentar de cero. Si vas agregando endpoints al swagger a medida que los implementás, queda al día con esfuerzo distribuido.

> **🎯 Para el parcial, si te preguntan:**
> *¿Qué es OpenAPI/Swagger? ¿Para qué se usa?*
> OpenAPI es una **especificación estandarizada para describir APIs REST** (formato YAML o JSON). Permite documentar, de forma máquina-legible, todos los endpoints de una API: rutas, métodos HTTP, parámetros, formato de request/response, códigos de error. **Swagger** es el conjunto de herramientas más popular para trabajar con OpenAPI; en particular, **Swagger UI** renderiza el archivo como una página interactiva donde se pueden ver y probar los endpoints desde el navegador. Beneficios: documentación siempre sincronizada con el código, posibilidad de generar SDKs cliente automáticamente, y un único lugar de verdad sobre el contrato de la API.

---

## 14. Checkpoint

### Sobre ESLint

1. ¿Qué diferencia hay entre análisis estático y testing? Dá un ejemplo de bug que solo uno de los dos podría encontrar.
2. ¿Qué tipo de error real detectó ESLint en el repo del MegaSuper que estuvo 5 clases oculto? ¿Por qué nunca había aparecido antes?
3. Explicá la diferencia entre los tres niveles de severidad de ESLint: `off`, `warn`, `error`. ¿Cuál de los tres bloquea un build en CI/CD?
4. ¿Por qué la regla `no-console` está en `"off"` en el repo del MegaSuper? ¿En qué tipo de proyecto la activarías?
5. ¿Para qué sirve la opción `argsIgnorePattern: "^_"` en `no-unused-vars`? Dá un caso del repo donde se aplica.
6. ¿Qué pasa si no listás `console` y `process` en `globals` y tenés `no-undef: "error"` activado?
7. Explicá por qué `no-undef` se configura como `"error"` (no como `"warn"`).

### Sobre OpenAPI / Swagger

8. ¿Cuál es la diferencia entre OpenAPI y Swagger?
9. ¿Qué tres bloques de primer nivel tiene como mínimo un archivo OpenAPI?
10. ¿Por qué se separan los schemas `Producto` y `ProductoInput`? ¿Qué campos están en uno y no en el otro?
11. ¿Para qué sirve `$ref`? Dá un ejemplo de qué se duplicaría si no existiera.
12. ¿Qué hace exactamente la línea `app.use("/api-docs", swaggerUi.serve, swaggerUi.setup(swaggerSpec))`?
13. ¿Por qué el repo usa `createRequire` para cargar el `swaggerSpec.json` en vez de `import swaggerSpec from "./..."?
14. Si en tu TP2 cambiás el formato de las respuestas de error (agregás un campo `errorCode`, por ejemplo), ¿en cuántos lugares del archivo OpenAPI tenés que modificar la definición, asumiendo que usaste `components.responses` correctamente?
15. ¿Qué diferencia hay entre el **Swagger Editor online** y **Apicurito**? ¿Cuándo elegirías cada uno?
16. Si usás IA generativa (Claude, ChatGPT) para crear el primer borrador del Swagger, ¿qué advertencia explícita hace Valentín sobre ese flujo? ¿Por qué tenés que revisar siempre la salida?

> Las respuestas en formato examen van a estar en `complemento-semana6-practica.md` cuando lo generemos.

---

## Conexión con lo que viene

Esta semana cerró el bloque de **Desarrollo Backend** que arrancó en semana 3 (Express básico) → semana 4 (capas) → semana 5 (manejo de errores) → semana 6 (testing + linting + documentación).

A partir de la **semana 7** se incorpora **persistencia con MongoDB y Mongoose**, lo que convierte al repository — que hasta ahora era un `Map` en memoria — en una capa real contra una base. Todo lo que viste de testing sigue valiendo: los tests del Service van a mockear el repository igual que ahora, los tests de integración van a mockear el repository igual. La gran diferencia es que el repository va a tener lógica de verdad que también querrás testear (en aislamiento o con una base de datos de testing).

Y desde la **semana 7 también** arranca el frontend (HTML/CSS, después React/Next.js), donde varios de los conceptos de esta semana se replican con matices distintos: hay tests E2E en el frontend (semana 13 async), hay linting de JSX, y la documentación de la API que armaste ahora va a ser **consumida** por el front que desarrolles después. Lo de hoy es la base.

---

**FIN DEL APUNTE MAESTRO — SEMANA 6 PRÁCTICA, PARTE 2**

*Con esta Parte 2 queda cerrado el apunte maestro completo de la semana 6 práctica.*

