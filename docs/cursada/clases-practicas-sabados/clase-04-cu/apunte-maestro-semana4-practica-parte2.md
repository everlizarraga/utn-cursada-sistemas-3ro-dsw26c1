# Apunte Maestro — Semana 4 Práctica, Parte 2

## El MegaSuper en capas: implementación

> **Semana 4 — Sábado 19/04 — Profe: Valentín (lidera), Fede y Juani (soporte)**
>
> **Sobre esta parte:** Segunda y última parte del apunte de la semana. Si la Parte 1 fue "qué es y por qué", esta es "cómo se hace". Acá refactorizamos el MegaSuper de un `index.js` monolítico a una arquitectura por capas completa: estructura de archivos, código de cada capa, sistema de errores, y un recorrido end-to-end de una request.
>
> **Sobre el nivel de detalle:** Este apunte asume que ya leíste la Parte 1. También asume que si necesitás explicación paso a paso de algún tema (qué es un router, qué hace `dotenv`, qué es una dependencia, los bugs de `DescuentoPorCantidad`), está disponible en el **recorrido de capas** (`recorrido-capas-punto1` a `punto7`) y en el **complemento del recorrido**. Esta parte es la versión condensada, "la clase dada en código sin tropiezos".

---

## 0. Conexión con la Parte 1

En la Parte 1 vimos los conceptos: orquestación de casos de uso, las 4 capas, la analogía del café, las cualidades del diseño, paginación. Ahora aterrizamos todo eso en código real sobre el MegaSuper.

El punto de partida es el `index.js` monolítico de clase 3, que tenía todo en un archivo: rutas, validaciones con Zod, datos en memoria, lógica inline. **El destino es una estructura en 4 capas con archivos especializados**, donde cada cosa vive en su lugar y el sistema queda preparado para crecer.

---

## 1. Estructura de archivos del proyecto 🔴

```
megasuper/
├── package.json
└── server/
    ├── server.js                    ← arranca el servidor
    ├── app.js                       ← configura Express
    ├── routes/
    │   ├── router.js                ← router maestro
    │   └── productoRoutes.js        ← rutas de /productos
    ├── controllers/
    │   └── ProductoController.js    ← capa Controller
    ├── services/
    │   └── ProductoService.js       ← capa Service
    ├── repositories/
    │   └── ProductoRepository.js    ← capa Repository
    ├── domain/
    │   ├── Producto.js              ← entidad principal
    │   └── Descuento.js             ← polimorfismo de descuentos
    └── errors/
        └── AppError.js              ← jerarquía de errores
```

**Por qué la carpeta `server/`:** marca explícitamente "esto es la parte del servidor". En un proyecto fullstack el frontend iría en una carpeta hermana (`client/`). Para el MegaSuper actual no hay frontend todavía, pero la estructura ya queda preparada.

**Cómo se navega esta estructura mentalmente:**

- ¿Cómo arranca el servidor? → `server.js`
- ¿Cómo está configurado Express? → `app.js`
- ¿Qué endpoints existen? → `routes/`
- ¿Qué hace cada endpoint? → `controllers/`
- ¿Cuál es la lógica de cada caso de uso? → `services/`
- ¿Cómo se persisten los datos? → `repositories/`
- ¿Qué entidades existen y cómo se comportan? → `domain/`
- ¿Qué errores puede tirar el sistema? → `errors/`

Cada pregunta tiene una sola carpeta donde buscar. Eso es la organización por capas en acción.

---

## 2. Entry point: `server.js` y `app.js` 🟡

Dos archivos chiquitos pero con roles distintos.

### 2.1 `server.js`: arranca el servidor

```js
// server/server.js

import app from "./app.js"
import dotenv from "dotenv"

const port = process.env.PORT || 3000
const host = 'localhost'

app.listen(port, host, () => {
  console.log(`🚀 Servidor corriendo en http://${host}:${port}`);
});
```

**Responsabilidad única:** poner el servidor a escuchar. Una sola llamada a `app.listen()`. Si mañana cambia la forma de arrancar (HTTPS, múltiples puertos, clustering), tocás este archivo y nada más.

**Sobre `dotenv`:** es una librería que lee un archivo `.env` desde el directorio donde se ejecuta `node` y carga sus variables al objeto `process.env` del proceso Node. **No persiste en el sistema operativo** — solo viven durante la ejecución del proceso. `process.env.PORT || 3000` significa "usá el puerto que vino por variable de entorno; si no vino, usá 3000 como default". Ver explicación completa en complemento del recorrido (Parte A.1).

### 2.2 `app.js`: configura Express

```js
// server/app.js

import express from "express"
import cors from "cors"
import dotenv from "dotenv"
import router from "./routes/router.js"

dotenv.config()

const app = express()

app.use(express.json())
app.use(cors())
app.use(router)

export default app
```

**Responsabilidad única:** crear y configurar la app Express. Registra los middleware globales y monta el router. Exporta la app configurada **sin arrancarla**.

**Por qué se separa de `server.js`:** para poder testear la app sin levantar un servidor real. Herramientas como `supertest` importan la app configurada y simulan requests sin abrir un puerto. Si todo estuviera en un archivo, no habría forma de hacer esa importación sin que el servidor arranque automáticamente.

**Middlewares globales:**

- `express.json()`: parsea bodies JSON (ya conocido de clase 3).
- `cors()`: permite que clientes de otros orígenes (frontend en otro puerto) hagan pedidos al servidor.

> **Para el parcial, si te preguntan:**
> *¿Qué diferencia hay entre `app.js` y `server.js`?*
> `app.js` crea y configura la aplicación Express (middleware, rutas) pero no la arranca. `server.js` importa la app configurada y la arranca con `app.listen()`. La separación permite testear la app sin levantar un servidor real.

---

## 3. Routers: `router.js` y `productoRoutes.js` 🟡

En clase 3 todas las rutas estaban inline con `app.get(...)`, `app.post(...)`. Ahora se organizan en dos niveles: un router maestro que monta los recursos, y un router por recurso que define sus rutas específicas.

### 3.1 Concepto de router

**Un router en Express es una mini-tabla de rutas separada de `app`.** Tiene los mismos métodos (`.get`, `.post`, `.use`, etc.) pero no escucha en ningún puerto — es una tabla suelta. Para que reciba requests, hay que **montarlo** en `app` o en otro router bajo un prefijo de URL.

### 3.2 `router.js`: router maestro

```js
// server/routes/router.js

import express from "express"
import productoRouter from "./productoRoutes.js"

const router = express.Router()

router.use('/productos', productoRouter)

export default router
```

Hace una sola cosa: **monta `productoRouter` bajo el prefijo `/productos`**. Cuando llegan requests a este router maestro, las que empiezan con `/productos` se delegan al router de productos.

Cuando agregues recursos nuevos:

```js
router.use('/productos', productoRouter)
router.use('/usuarios', usuarioRouter)
router.use('/pedidos', pedidoRouter)
```

Una línea por recurso. Sin tocar `app.js`.

### 3.3 `productoRoutes.js`: rutas del recurso

```js
// server/routes/productoRoutes.js

import express from "express"
import { ProductoController } from "../controllers/ProductoController.js"

const productoController = new ProductoController()

const router = express.Router()

router.route('/')
    .get((req, res) => productoController.findAll(req, res))
    .post((req, res) => productoController.create(req, res))

router.route('/seed')
    .post((req, res) => productoController.seed(req, res))

router.route('/:id')
    .get((req, res) => productoController.findById(req, res))
    .put((req, res) => productoController.update(req, res))
    .delete((req, res) => productoController.delete(req, res))

export default router
```

**Tres detalles importantes:**

- **Una sola instancia del Controller**, creada al arrancar (`new ProductoController()`). El default del constructor encadena la creación del Service y el Repository por inyección de dependencias.
- **`router.route('/path')`** es sintaxis compacta para encadenar verbos del mismo path. Hace lo mismo que llamadas individuales `.get`, `.post`, `.put`, `.delete`, pero queda más prolijo.
- **Los handlers están envueltos en arrow functions** (`(req, res) => productoController.findAll(req, res)`). Esto es para preservar el `this` cuando Express invoca los métodos.

**Cómo se arma la URL final:** `/productos` (montaje del maestro) + `/:id` (definición en productoRoutes) = `/productos/:id`. La concatenación la hace Express automáticamente al rutear.

> **Para el parcial, si te preguntan:**
> *¿Para qué sirve `express.Router()` y qué significa montar un router?*
> `express.Router()` crea un router separado de `app`, que funciona como una mini-tabla de rutas sin puerto. Se "monta" usando `app.use('/prefijo', router)` o `routerMayor.use('/prefijo', routerMenor)`: después del montaje, las rutas del router montado quedan accesibles con el prefijo antepuesto. Permite organizar las rutas en archivos separados y escalar el sistema sumando recursos sin tocar la configuración de `app`.

---

## 4. La capa Controller 🔴

### 4.1 Estructura del archivo

```js
// server/controllers/ProductoController.js

import {
    AppError, BadRequestError, NotFoundError,
    ConflictError, UnprocessableEntityError
} from "../errors/AppError.js"
import { ProductoService } from "../services/ProductoService.js";

export class ProductoController {
    constructor({ productoService = new ProductoService() } = {}) {
        this.productoService = productoService;
    }

    // Métodos de endpoints
    findAll = async (req, res) => { ... }
    create = async (req, res) => { ... }
    findById = async (req, res) => { ... }
    update = async (req, res) => { ... }
    delete = async (req, res) => { ... }
    seed = async (req, res) => { ... }

    // Auxiliares de parseo y validación superficial
    parsearId(idParam) { ... }
    extraerYValidarBodyProducto(body) { ... }
    extraerFiltros(query) { ... }
    extraerPaginacion(query) { ... }
    validarEnteroPositivo(numero, parametro) { ... }

    // Mapeo de errores a HTTP
    manejarError(res, error) { ... }
}
```

### 4.2 Inyección de dependencias

```js
constructor({ productoService = new ProductoService() } = {}) {
    this.productoService = productoService;
}
```

Esta línea condensa **inyección de dependencias con default razonable**. Desarmada:

- El parámetro es un objeto con propiedad `productoService`.
- Si al instanciar no se pasa nada, el `= {}` aplica un objeto vacío como default.
- Al destructurar el objeto vacío, `productoService` no aparece y cae al default `new ProductoService()`.
- Si alguien pasa explícitamente un service (típicamente un test con un mock), se usa ese.

**Ventaja concreta:** el Controller no está casado con `ProductoService`. En producción usa el default; en tests podés inyectar un mock; en escenarios especiales podés inyectar otro service. Esto es **bajo acoplamiento aplicado al constructor**.

> **Para el parcial, si te preguntan:**
> *¿Qué es la inyección de dependencias y qué ventaja aporta?*
> Es un patrón donde un objeto recibe sus dependencias desde afuera (por constructor o argumento) en vez de crearlas internamente. La ventaja es que permite reemplazar esas dependencias para testeo (con mocks) o para configuraciones especiales, sin modificar el código del objeto. Reduce el acoplamiento y facilita el testeo.

### 4.3 Patrón canónico de un endpoint

Todos los métodos del Controller siguen la misma forma:

```js
metodoEndpoint = async (req, res) => {
    try {
        // 1. Extraer y validar (con auxiliares)
        const datosParseados = this.extraerAlgo(req.xxx)

        // 2. Delegar al Service
        const resultado = this.productoService.hacerAlgo(datosParseados)

        // 3. Armar response
        return res.status(CODIGO).json({ status: "success", data: resultado })
    } catch (error) {
        // 4. Si algo falló, mapear a HTTP
        return this.manejarError(res, error)
    }
}
```

**Cuatro pasos:** extraer, delegar, responder, manejar errores. Si entendés esta forma, todos los endpoints son predecibles.

### 4.4 Ejemplo: `create`

```js
create = async (req, res) => {
    try {
        const datosProducto = this.extraerYValidarBodyProducto(req.body)
        const productoCreado = this.productoService.crear(datosProducto)
        return res.status(201).json({ status: "success", data: productoCreado })
    } catch (error) {
        return this.manejarError(res, error)
    }
}
```

**Tres líneas de lógica útil:**
1. Extraer y validar la forma del body.
2. Delegar al Service.
3. Responder 201 con el producto creado.

La belleza de un Controller delegador: cada método es chico y predecible.

### 4.5 Auxiliares de parseo

Tres auxiliares clave:

**`extraerYValidarBodyProducto(body)`**: chequea que el body sea un objeto, sin campos de más, sin campos faltantes. Si algo está mal, tira `BadRequestError`. Si está bien, devuelve un objeto limpio con solo los 4 campos esperados.

**`extraerPaginacion(query)`**: saca `page` y `limit` de la query string, los convierte a número (recordá que todo lo que viene por query string es string), aplica defaults (1 y 10), y valida que sean enteros positivos. Devuelve `{ numeroPagina, limitePorPagina }`.

**`extraerFiltros(query)`**: arma un objeto con los filtros opcionales (`precioMin`, `precioMax`, `categoria`) que efectivamente vinieron en la query. Lo que no vino, no aparece. Valida tipos.

**Por qué estos auxiliares viven en el Controller y no en el Service:** porque parsear query strings es responsabilidad de la capa que conoce HTTP. El Service espera valores ya parseados, no se entera de dónde vinieron.

### 4.6 `manejarError`: mapeo a HTTP

```js
manejarError(res, error) {
    const message = error?.message || "Error interno"
    const timestamp = error?.timestamp || new Date().toISOString()

    if (error instanceof NotFoundError) {
        return res.status(404).json({ status: "fail", message, timestamp })
    }
    if (error instanceof ConflictError) {
        return res.status(409).json({ status: "fail", message, timestamp })
    }
    if (error instanceof BadRequestError) {
        return res.status(400).json({ status: "fail", message, timestamp })
    }
    if (error instanceof UnprocessableEntityError || error instanceof AppError) {
        return res.status(422).json({ status: "fail", message, timestamp })
    }
    return res.status(500).json({ status: "error", message: "Error interno del servidor", timestamp })
}
```

Cada subclase de error se mapea a un código HTTP específico. Cualquier error que no sea un `AppError` (un bug, un `TypeError`) cae a 500.

**Convención:** `status: "fail"` para errores del cliente (4xx), `status: "error"` para errores del servidor (5xx), `"success"` para respuestas exitosas. Le facilita al cliente categorizar la respuesta de un vistazo.

> **Nota sobre el `try/catch` repetido:** en este Controller, cada método de endpoint tiene su propio `try/catch` con la misma estructura. Es boilerplate. Valentín lo dejó así porque todavía no se vio **error handler como middleware de Express**, que es lo que viene la próxima clase. Cuando se vea, este patrón se reemplaza por un middleware global que centraliza el manejo y elimina los `try/catch` de cada endpoint.

---

## 5. La capa Service 🔴

### 5.1 Estructura del archivo

```js
// server/services/ProductoService.js

import { Producto } from "../domain/Producto.js"
import {
    BadRequestError, ConflictError, NotFoundError, UnprocessableEntityError
} from "../errors/AppError.js"
import { ProductoRepository } from "../repositories/ProductoRepository.js";

export class ProductoService {
    constructor({ productoRepository = new ProductoRepository() } = {}) {
        this.productoRepository = productoRepository;
    }

    // Casos de uso
    obtenerTodos({ numeroPagina, limitePorPagina, filtros }) { ... }
    obtenerPorId(id) { ... }
    crear(datosProducto) { ... }
    crearVarios(listaProductos) { ... }
    actualizar(id, datosProducto) { ... }
    eliminar(id) { ... }

    // Validaciones de negocio
    validarDatosProducto(datosProducto) { ... }
    validarNombreDisponible(nombre, idActual) { ... }
    validarFiltros(filtros) { ... }
    validarPaginacion(numeroPagina, limitePorPagina) { ... }
    validarEnteroPositivo(numero, parametro) { ... }
}
```

Mismo patrón de inyección de dependencias que el Controller.

### 5.2 El cambio de estilo: de Zod a validaciones a mano

En clase 3 las validaciones se hacían con Zod (`productSchema.safeParse(body)`). En clase 4 Valentín cambió de enfoque: validaciones a mano con funciones `validarX()` que tiran errores personalizados.

**No es que Zod esté mal.** Las dos opciones son válidas:

- **Zod:** más compacto, declarativo, maneja casos complejos.
- **A mano:** más verboso, sin agregar dependencia, control fino sobre los mensajes y los tipos de error.

Valentín eligió a mano porque:

1. Permite distinguir entre `BadRequestError` (forma mala → 400) y `UnprocessableEntityError` (contenido viola regla → 422), con mensajes específicos.
2. Se integra con la jerarquía de errores del sistema.
3. No agrega una dependencia más al proyecto.

Para esta materia: seguimos el estilo de Valentín. Para proyectos personales fuera de la materia, Zod sigue siendo una excelente opción.

### 5.3 Caso de uso `crear`

```js
crear(datosProducto) {
    this.validarDatosProducto(datosProducto)
    this.validarNombreDisponible(datosProducto.nombre)

    const producto = new Producto(
        datosProducto.nombre,
        datosProducto.precio,
        datosProducto.cantidad,
        datosProducto.categoria
    )

    return this.productoRepository.guardar(producto)
}
```

**Cuatro pasos ordenados:**

1. **Validar forma de los datos** (tipos, longitudes, rangos). Fail-fast si algo está mal.
2. **Validar regla de negocio**: nombre no duplicado.
3. **Instanciar la entidad** del Domain. Las validaciones del constructor del Producto se ejecutan acá.
4. **Persistir** vía Repository.

**Por qué este orden:** las validaciones más baratas primero. La forma de los datos se chequea sin tocar el Repository. El nombre duplicado requiere consulta. Instanciar dispara las validaciones del Domain. Persistir es el último paso, después de que todo está validado.

### 5.4 `validarDatosProducto`

```js
validarDatosProducto(datosProducto) {
    if (!datosProducto || typeof datosProducto !== "object" || Array.isArray(datosProducto)) {
        throw new BadRequestError("Los datos del producto son inválidos")
    }

    const { nombre, precio, cantidad, categoria } = datosProducto

    if (typeof nombre !== "string" || nombre.trim().length < 3) {
        throw new UnprocessableEntityError("El nombre del producto debe tener al menos 3 caracteres")
    }
    if (!Number.isFinite(precio) || precio <= 0) {
        throw new UnprocessableEntityError("El precio debe ser mayor a 0")
    }
    if (!Number.isInteger(cantidad) || cantidad <= 0) {
        throw new UnprocessableEntityError("La cantidad debe ser un entero mayor a 0")
    }
    if (typeof categoria !== "string" || categoria.trim().length < 3) {
        throw new UnprocessableEntityError("La categoría debe tener al menos 3 caracteres")
    }
}
```

Detalles finos:

- **`Number.isFinite(x)`** vs `typeof x === "number"`: el primero rechaza `NaN`, `Infinity`, `-Infinity`. El segundo no.
- **`Number.isInteger(x)`**: solo acepta enteros. `Number.isInteger(3.5)` es `false`. Útil para cantidades.
- **`.trim().length < 3`**: `trim()` quita espacios, así un nombre de espacios en blanco no pasa.
- **`BadRequestError` vs `UnprocessableEntityError`**: el primero para body malformado (no es objeto); el segundo para datos que violan reglas. Distinción importante, mapea a 400 vs 422.

### 5.5 `validarNombreDisponible`

```js
validarNombreDisponible(nombre, idActual = null) {
    const productoExistente = this.productoRepository.obtenerPorNombre(nombre)
    const existeProductoConMismoNombre = productoExistente && productoExistente.id !== idActual

    if (existeProductoConMismoNombre) {
        throw new ConflictError("Ya existe un producto con el mismo nombre")
    }
}
```

**El parámetro `idActual` es la clave.** En el caso de **crear**, no hay producto actual, `idActual = null`. En el caso de **actualizar** se pasa el id del producto que se está actualizando, para que `validarNombreDisponible` no lo acuse a sí mismo de duplicado.

### 5.6 ¿Por qué hay validaciones duplicadas en Service y Domain?

El Service valida `nombre.trim().length < 3` y el Domain valida `nombre.trim().length === 0`. Las dos validan el nombre, pero con criterios distintos: el Domain es más laxo.

**Es defensa en profundidad:**

- **Service:** valida las **reglas políticas** del negocio actual ("para esta cátedra, mínimo 3 caracteres"). Pueden cambiar con el tiempo.
- **Domain:** valida las **reglas esenciales** de la entidad ("un producto sin nombre no es un producto"). Son inmutables.

Si el flujo siempre pasa por el Service, las validaciones del Service son las que aplican. Pero si alguien instancia un `new Producto(...)` sin pasar por el Service (un test, un script, otro contexto), las del Domain protegen la integridad.

### 5.7 `obtenerTodos`: el caso con paginación

```js
obtenerTodos({ numeroPagina = 1, limitePorPagina = 10, filtros = {} } = {}) {
    this.validarPaginacion(numeroPagina, limitePorPagina)
    this.validarFiltros(filtros)

    const { productos, totalProductos } = this.productoRepository.obtenerPaginados(
        numeroPagina,
        limitePorPagina,
        filtros
    )

    const totalPaginas = totalProductos === 0 ? 0 : Math.ceil(totalProductos / limitePorPagina)

    return {
        productos,
        numeroPagina,
        limitePorPagina,
        totalPaginas,
        totalProductos
    }
}
```

El Service valida los parámetros, le pide al Repository la página y el total, calcula `totalPaginas`, y devuelve todo en un objeto. El Controller después lo envuelve en la response final.

### 5.8 El resto de los casos de uso

- **`obtenerPorId(id)`**: valida id, busca en el Repository, si no existe tira `NotFoundError`.
- **`actualizar(id, datosProducto)`**: valida id y datos, busca el existente (tira `NotFoundError` si no está), valida nombre disponible pasando `idActual`, instancia un nuevo `Producto` con los datos nuevos, le copia el id, y guarda.
- **`eliminar(id)`**: valida id, asegura que existe (vía `obtenerPorId`), y delega al Repository para eliminar.
- **`crearVarios(listaProductos)`**: valida cada producto, instancia todos, y guarda todos en un solo paso (semántica todo-o-nada).

> **Para el parcial, si te preguntan:**
> *¿Qué responsabilidad tiene la capa Service?*
> Orquestar los casos de uso del negocio: para cada caso de uso (crear, actualizar, listar, eliminar), coordina la secuencia de pasos validando reglas de negocio, llamando al Domain para instanciar entidades, y al Repository para persistir o leer datos. Separa el "cómo se hace algo" (Domain) del "cuándo y en qué orden" (Service). Tira errores semánticos sin saber de HTTP.

---

## 6. La capa Repository 🔴

### 6.1 El cambio respecto a clase 3

En clase 3 los datos vivían en un array (`const productos = [...]`) y el id era el índice del array. Eso tiene un problema crítico: al borrar con `splice`, los índices se corren y los ids "cambian" (un producto que era id 3 pasa a ser id 2).

**En clase 4 se usa un diccionario con un contador `nextId`.** Los ids son propios y estables: borrar un producto no afecta los ids de los demás.

```js
constructor() {
    this.productos = {}
    this.nextId = 1
}
```

Visualización del cambio:

```
CLASE 3 (array)                    CLASE 4 (diccionario + contador)
─────────────────                  ──────────────────────────────────
productos[0] = Cocacola            productos[1] = Cocacola
productos[1] = Harina              productos[2] = Harina
productos[2] = Fideos              productos[3] = Fideos
productos[3] = Aceite              productos[4] = Aceite
                                   nextId = 5

Borro Harina → splice(1,1)         Borro Harina → delete productos[2]

productos[0] = Cocacola            productos[1] = Cocacola
productos[1] = Fideos  ← ¡cambió!  productos[3] = Fideos  ← sigue siendo 3
productos[2] = Aceite  ← ¡cambió!  productos[4] = Aceite  ← sigue siendo 4
                                   nextId = 5
```

### 6.2 `guardar`: el corazón del Repository

```js
guardar(producto) {
    this.validarProducto(producto)

    const id = producto.id ?? this.nextId++
    producto.id = id
    this.productos[id] = producto

    return producto
}
```

**Línea por línea:**

- `this.validarProducto(producto)`: chequea que sea instancia de `Producto`. Validación defensiva.
- `const id = producto.id ?? this.nextId++`: si el producto no tiene id (caso crear), usa `nextId` y lo incrementa. Si ya tiene id (caso actualizar), usa ese.
- `producto.id = id`: asigna el id al objeto.
- `this.productos[id] = producto`: guarda en el diccionario. Si el id ya existía, pisa.
- `return producto`: devuelve el producto con id asignado.

**Doble rol:** este método sirve para **crear** (sin id) y **actualizar** (con id). El Service decide cuál es cuál pasando o no el id.

### 6.3 `obtenerPaginados`: paginación con filtros

```js
obtenerPaginados(numeroPagina, limitePorPagina, filtros = {}) {
    let productos = Object.values(this.productos)

    if (filtros.precioMin !== undefined) {
        productos = productos.filter((p) => p.precio >= filtros.precioMin)
    }
    if (filtros.precioMax !== undefined) {
        productos = productos.filter((p) => p.precio <= filtros.precioMax)
    }
    if (filtros.categoria !== undefined) {
        const categoriaNormalizada = filtros.categoria.trim().toLowerCase()
        productos = productos.filter(
            (p) => p.categoria.trim().toLowerCase() === categoriaNormalizada
        )
    }

    const inicio = (numeroPagina - 1) * limitePorPagina
    const fin = inicio + limitePorPagina

    return {
        productos: productos.slice(inicio, fin),
        totalProductos: productos.length
    }
}
```

**Tres fases:**

1. Arrancar con todos los productos (`Object.values()` convierte el diccionario a array).
2. Aplicar filtros uno por uno (solo si vinieron).
3. Calcular el offset y devolver la porción + el total después de filtrar.

**Importante:** `totalProductos` es el total **después de los filtros**, no el total del diccionario. Si hay 100 productos y 7 son de la categoría "Bebidas", el total para `?categoria=Bebidas` es 7.

### 6.4 Los demás métodos

- **`obtenerPorId(id)`**: devuelve el producto o `null` (no tira error — eso lo hace el Service).
- **`obtenerPorNombre(nombre)`**: busca con `find`, normalizando con `trim().toLowerCase()` para que la búsqueda sea case-insensitive.
- **`eliminar(id)`**: si no existe, tira `NotFoundError`. Si existe, lo borra del diccionario y lo devuelve.
- **`obtenerTodos()`**: devuelve la lista completa sin paginar (no se usa en el flujo principal).

> **Para el parcial, si te preguntan:**
> *¿Qué ventaja tiene un diccionario con `nextId` sobre un array con índices?*
> Los ids son estables: borrar un elemento no afecta los ids de los demás. Con un array y `splice`, los índices se corren al borrar, rompiendo el contrato de que un id identifica al mismo objeto siempre. Además, el acceso por id es directo (`productos[id]`) sin recorrer la estructura.

---

## 7. La capa Domain 🔴

### 7.1 La entidad `Producto`

```js
// server/domain/Producto.js

import { UnprocessableEntityError } from "../errors/AppError.js"

export class Producto {
  id;
  nombre;
  precio;
  cantidad;
  categoria;
  descuentos;

  constructor(nombre, precio, cantidad, categoria) {
    this.validarNombre(nombre);
    this.validarPrecio(precio);
    this.validarCantidad(cantidad);
    this.validarCategoria(categoria);

    this.nombre = nombre.trim();
    this.precio = precio;
    this.cantidad = cantidad;
    this.categoria = categoria.trim();
    this.descuentos = [];
  }

  precioFinal() {
    const precioBaseTotal = this.precio * this.cantidad;
    const precioFinal = this.descuentos.reduce((precioAnterior, descuento) => {
      const valorDescuento = descuento.valorDescontado(this);
      if (!Number.isFinite(valorDescuento) || valorDescuento < 0) {
        throw new UnprocessableEntityError("El descuento aplicado no es válido");
      }
      return precioAnterior - valorDescuento;
    }, precioBaseTotal);
    return Math.max(0, precioFinal);
  }

  agregarDescuento(nuevoDescuento) {
    if (!nuevoDescuento || typeof nuevoDescuento.valorDescontado !== "function") {
      throw new UnprocessableEntityError("El descuento es inválido");
    }
    this.descuentos.push(nuevoDescuento);
  }

  validarNombre(nombre) { ... }
  validarPrecio(precio) { ... }
  validarCantidad(cantidad) { ... }
  validarCategoria(categoria) { ... }
}
```

### 7.2 Auto-validación

El constructor primero **valida**, después **asigna**. Si una validación falla, el objeto nunca se crea. **Una entidad no puede existir en estado inválido.**

Las validaciones del Domain son más laxas que las del Service (ver sección 5.6 sobre defensa en profundidad).

### 7.3 `precioFinal()`: lógica del Producto

Calcula el precio total aplicando los descuentos:

1. Precio base total: `precio * cantidad`.
2. Por cada descuento, restar lo que descuenta.
3. Si el descuento devuelve algo raro (NaN, negativo), tirar error.
4. Si el resultado final es negativo, devolver 0 (no se regala plata).

### 7.4 Los Descuentos: polimorfismo

```js
// server/domain/Descuento.js

export class DescuentoFijo {
  constructor(valor) { this.valor = valor; }
  valorDescontado(_producto) {
    return this.valor;
  }
}

export class DescuentoPorcentual {
  constructor(porcentaje) { this.porcentaje = porcentaje; }
  valorDescontado(producto) {
    return producto.cantidad * producto.precio * (this.porcentaje / 100);
  }
}

export class DescuentoPorCantidad {
  constructor(cantidadComprada, cantidadPagada) {
    this.cantidadComprada = cantidadComprada
    this.cantidadPagada = cantidadPagada
  }
  valorDescontado(producto) { /* ... ver advertencia abajo ... */ }
}
```

**Tres clases distintas, misma interfaz.** Todas tienen `valorDescontado(producto)`. El `Producto.precioFinal()` las usa polimórficamente sin saber el tipo concreto. Esto es la conexión directa con Paradigmas: polimorfismo en estado puro.

**Validación con duck typing:** `agregarDescuento` chequea `typeof nuevoDescuento.valorDescontado === "function"`, no `instanceof Descuento`. No existe una clase base `Descuento` — se acepta cualquier objeto que tenga el método. Esto permite agregar nuevos tipos de descuento sin heredar de nada (`DescuentoDobleJueves`, `DescuentoPrimeraCompra`, etc.).

### 7.5 ⚠️ Advertencia sobre `DescuentoPorCantidad`

**El repo tiene dos bugs en la implementación de `DescuentoPorCantidad`:**

1. Usa `cantidad` sin prefijo en lugar de `producto.cantidad` → tira `ReferenceError` al ejecutarse.
2. Devuelve lo que el cliente paga en vez de lo que se descuenta → incoherente con el nombre del método y con cómo lo usa `precioFinal()` (que resta el valor devuelto).

`DescuentoPorCantidad` no se usa en ningún endpoint del MegaSuper actual, así que los bugs no afectan el funcionamiento del repo. Pero si en algún momento del TP se aplica este tipo de descuento, hay que arreglarlos. La explicación detallada está en el Punto 6 del recorrido de capas y en la nota correspondiente del complemento.

### 7.6 Independencia del Domain

Mirá los imports de `Producto.js`: solo `UnprocessableEntityError`. **No importa Express, ni el Repository, ni el Service.** El Domain es totalmente independiente de la infraestructura. Podés usar `Producto` en un test, en un script, en otro framework, y funciona igual.

> **Para el parcial, si te preguntan:**
> *¿Qué significa que una entidad sea "autocontenida y validada"?*
> Que tiene toda la información y los métodos necesarios para garantizar su integridad sin depender de contexto externo. Las validaciones viven en el constructor: si los datos no cumplen las reglas, el objeto no se crea (se tira error). Cualquier instancia que existe cumple las reglas básicas del modelo.

---

## 8. Sistema de errores y mapeo a HTTP 🔴

### 8.1 La jerarquía

```js
// server/errors/AppError.js

export class AppError extends Error {
    constructor(message) {
        super(message)
        this.timestamp = new Date().toISOString()
    }
}

export class BadRequestError extends AppError {}
export class NotFoundError extends AppError {}
export class ConflictError extends AppError {}
export class UnprocessableEntityError extends AppError {}
```

Siete líneas. Una clase base `AppError` que extiende de `Error` nativo y agrega `timestamp`. Cuatro subclases vacías que heredan todo y solo agregan **información semántica**: el tipo del error.

### 8.2 Mapeo a códigos HTTP

| Clase | HTTP | Cuándo se usa |
|---|---|---|
| `BadRequestError` | **400** | Body mal formado, query params malos, id no parseable |
| `NotFoundError` | **404** | Recurso no existe (id inexistente) |
| `ConflictError` | **409** | Conflicto con el estado actual (nombre duplicado) |
| `UnprocessableEntityError` | **422** | Datos bien formados pero violan regla de negocio (precio negativo) |
| `AppError` (base) | 422 | Fallback para AppError sin subclase específica |
| Cualquier otro `Error` | **500** | Bug del sistema (TypeError, error de programación) |

### 8.3 Quién tira qué error y dónde

- **Domain:** tira `UnprocessableEntityError` cuando los datos violan reglas esenciales de la entidad.
- **Service:** tira `BadRequestError` (forma), `UnprocessableEntityError` (regla de negocio), `ConflictError` (duplicado), `NotFoundError` (recurso inexistente).
- **Repository:** tira `BadRequestError` (id inválido) y `NotFoundError` (al eliminar, si no existe).
- **Controller:** **no tira** estos errores — los **cacha** en su `try/catch` y los traduce a HTTP con `manejarError`.

### 8.4 Por qué este patrón es mejor que el de clase 3

En clase 3 cada endpoint manejaba sus errores inline: `if (algo mal) return res.status(N).json(...)`. Funciona pero genera repetición y acoplamiento.

Con la jerarquía:

- Cada capa que detecta un problema tira un error tipado **sin saber qué código HTTP le corresponde**.
- El Controller centraliza el mapeo en `manejarError`.
- Si mañana cambia un mapeo (por ejemplo, "estos casos ahora son 422 en vez de 400"), se toca una sola línea.
- Las capas inferiores quedan independientes de HTTP — son reutilizables fuera de un contexto web.

> **Para el parcial, si te preguntan:**
> *¿Qué ventaja tiene una jerarquía de errores propia sobre manejar errores inline en cada endpoint?*
> Separa la capa de detección del error (Service, Domain, Repository) de la capa de traducción a HTTP (Controller). Cada capa que detecta un problema tira un error tipado sin saber qué código HTTP le corresponde; el Controller centraliza el mapeo en un solo lugar. Reduce duplicación, desacopla las capas inferiores de HTTP, y permite cambiar el mapeo en un único punto.

---

## 9. Flujo end-to-end: una request atravesando todas las capas 🔴

Para consolidar, recorremos un POST exitoso. El flujo de errores se cubre en el complemento del recorrido (Punto 7).

**Request:** `POST /productos` con body `{nombre: "Cocacola 1.5L", precio: 2500, cantidad: 10, categoria: "Bebidas"}`.

```
1. Express recibe la request
   ├─ express.json() parsea el body
   ├─ cors() agrega headers
   └─ router maestro: matchea /productos → productoRouter
                       productoRouter: matchea POST / → productoController.create()
        ↓
2. CONTROLLER: ProductoController.create()
   ├─ extraerYValidarBodyProducto(req.body) → ok, devuelve datos limpios
   └─ delega: productoService.crear(datosProducto)
        ↓
3. SERVICE: ProductoService.crear()
   ├─ validarDatosProducto() → ok
   ├─ validarNombreDisponible() → consulta al Repository
        ↓
4.    REPOSITORY: obtenerPorNombre()
      └─ no encuentra el producto, devuelve null
        ↑
5. SERVICE (sigue): no hay duplicado, sigue
   ├─ new Producto(...) ← se ejecuta el constructor
        ↓
6.    DOMAIN: Producto.constructor()
      ├─ validarNombre() → ok
      ├─ validarPrecio() → ok
      ├─ validarCantidad() → ok
      ├─ validarCategoria() → ok
      └─ asigna atributos, devuelve la instancia
        ↑
7. SERVICE (sigue): le pasa el producto al Repository para guardar
        ↓
8.    REPOSITORY: guardar(producto)
      ├─ validarProducto() → ok (es instancia de Producto)
      ├─ asigna id (nextId = 1, lo incrementa a 2)
      └─ this.productos[1] = producto
        ↑
9. SERVICE: devuelve el producto creado al Controller
        ↑
10. CONTROLLER: arma la response
    └─ res.status(201).json({ status: "success", data: productoCreado })
        ↑
11. Cliente recibe HTTP 201 con el producto creado.
```

**Cuatro capas atravesadas en un viaje de ida y vuelta.** Cada una hizo su parte y devolvió control a la de arriba. Si en cualquier paso se hubiera tirado un error, habría subido por la pila hasta el `try/catch` del Controller, donde `manejarError` lo habría traducido a HTTP.

---

## 10. Tabla resumen: dónde va cada validación 🔴

Esta tabla condensa todo el criterio del manejo de validaciones que se construyó a lo largo del recorrido. Es la guía rápida para cuando estés escribiendo el TP2.

| Validación | Capa | Tipo de error | HTTP |
|---|---|---|---|
| `req.body` es un objeto con los campos esperados | Controller | `BadRequestError` | 400 |
| `req.params.id` es entero positivo | Controller | `BadRequestError` | 400 |
| `req.query.page/limit` es entero positivo | Controller | `BadRequestError` | 400 |
| Nombre con al menos 3 caracteres | Service | `UnprocessableEntityError` | 422 |
| Precio número finito > 0 | Service + Domain | `UnprocessableEntityError` | 422 |
| Cantidad entero > 0 | Service + Domain | `UnprocessableEntityError` | 422 |
| Categoría con al menos 3 caracteres | Service | `UnprocessableEntityError` | 422 |
| Nombre no duplicado | Service | `ConflictError` | 409 |
| Producto con ese id existe | Service (+ Repository en `eliminar`) | `NotFoundError` | 404 |
| El producto es instancia de `Producto` | Repository | `UnprocessableEntityError` | 422 |
| El descuento tiene método `valorDescontado` | Domain | `UnprocessableEntityError` | 422 |

**Patrón general:**

- Validaciones de **forma** → Controller → 400.
- Validaciones de **contenido** (reglas) → Service y Domain → 422.
- **Conflictos** (duplicados) → Service → 409.
- **Ausencia** → Service o Repository → 404.

---

## 11. Conexión con el TP

- **TP1 (lunes 28/04):** modelado del Sweet Medical + healthcheck. **No vas a aplicar arquitectura por capas todavía.** El healthcheck es un endpoint trivial; el peso está en el modelado del dominio.
- **TP2 (26/05, semana 9):** acá entra **toda esta arquitectura aplicada al Sweet Medical**. Cada entidad (Médico, Turno, Cobertura, etc.) va a tener su propio Controller, Service, Repository y entidades del Domain. Tenés ~5 semanas para afianzar esto.

**Recomendación operativa:**

1. **Esta semana:** dominá el patrón conceptualmente (recorrido + complemento + apunte).
2. **Semanas 5–7:** practicalo aplicándolo a casos chicos. Si tenés un proyecto personal o un ejercicio extra, refactorizá con esta arquitectura.
3. **Semana 8:** arrancá la implementación del TP2 cuando tengas el patrón bajo control.

No dejes el TP2 para la última semana. La arquitectura por capas se siente extraña hasta que la aplicás dos o tres veces. Después se vuelve natural.

---

## Checkpoint Parte 2

Antes de cerrar el apunte, verificá que podés responder estas preguntas:

1. ¿Qué responsabilidad tiene `server.js` y qué tiene `app.js`? ¿Por qué se separan?
2. ¿Qué es un router en Express? ¿Qué significa "montar" un router?
3. Explicá la inyección de dependencias del constructor del Controller. ¿Qué ventaja aporta el default?
4. ¿Cuál es el patrón canónico de un método de endpoint (los 4 pasos)?
5. ¿Por qué los auxiliares `extraerPaginacion` y `extraerFiltros` viven en el Controller y no en el Service?
6. ¿Qué cambió respecto a clase 3 sobre cómo validar los datos? ¿Por qué?
7. ¿Para qué sirve el parámetro `idActual` en `validarNombreDisponible`?
8. Si una validación está en Service y también en Domain, ¿está mal? Justificá.
9. ¿Qué ventaja tiene un diccionario con `nextId` sobre un array con índices?
10. ¿Por qué `obtenerPorId` del Repository devuelve `null` y no tira error?
11. Explicá `producto.id ?? this.nextId++` paso por paso.
12. ¿Qué significa que una entidad del Domain sea "autocontenida y validada"?
13. ¿Cómo se aplica polimorfismo en la familia de Descuentos? ¿Qué es duck typing?
14. ¿Qué hace `AppError` que `Error` nativo no hace?
15. Si un `ConflictError` se tira en el Service, ¿quién lo cacha y a qué HTTP se traduce?
16. ¿Cuál es la única capa que conoce HTTP?
17. Si llega un POST con body `"hola"` (un string en vez de un objeto), ¿qué error tira, dónde se detecta, y con qué HTTP responde?
18. Si llega un POST con body válido pero con un nombre que ya existe, ¿qué error tira, dónde se detecta, y con qué HTTP responde?

> Las respuestas en formato examen están en `complemento-recorrido-capas-semana4-practica.md` (Parte B). Las aclaraciones extendidas sobre routers, dependencias, dotenv y otros temas que pueden generar duda están en la Parte A del mismo complemento.

---

**FIN DEL APUNTE MAESTRO — SEMANA 4 PRÁCTICA, PARTE 2**
