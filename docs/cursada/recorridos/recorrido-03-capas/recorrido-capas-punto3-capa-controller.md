# Recorrido Capas — Punto 3

## La capa Controller

> **Sobre este documento:** Tercer punto del recorrido. Acá nos metemos con el primer archivo de capa: `ProductoController.js`. Vas a entender qué hace un controller, qué NO hace, cómo se implementa la inyección de dependencias con defaults, qué son los extractores, y por qué decimos que "un buen controller es delegador y explícito". Es uno de los archivos más largos del repo, pero también uno de los más claros una vez que ves el patrón.
>
> **De dónde venís:** Del Punto 2 ya sabés cómo se estructura el servidor (server.js + app.js + routers) y cómo llega una request hasta un método del controller. Ahora entramos al controller mismo.

---

## 1. Qué hace un Controller 🔴

El controller es la **frontera entre el mundo HTTP y tu sistema**. Es el único archivo que sabe que existe algo llamado "request" y "response". El resto del sistema no sabe de Express, no sabe de HTTP, no sabe de status codes. Eso vive solo acá.

Sus responsabilidades concretas, en orden de ejecución:

1. **Leer la request.** Sacar los datos de `req.body`, `req.params`, `req.query`.
2. **Validar que los datos tengan la forma correcta** (tipos básicos, campos obligatorios). Validaciones superficiales.
3. **Delegar al Service** llamando al método apropiado. Pasarle los datos ya parseados.
4. **Recibir el resultado** del Service (o un error).
5. **Armar la response.** Elegir status code, llamar a `res.json()`.
6. **Manejar errores:** si algo salió mal, traducir el error interno a un código HTTP apropiado.

### Qué NO hace

- **No tiene lógica de negocio.** No decide si un precio es válido, no chequea si un nombre está duplicado, no calcula descuentos. Eso es del Service o del Domain.
- **No accede a los datos.** No toca la lista de productos. No hace queries. Si necesita datos, se los pide al Service.
- **No sabe cómo se guardan las cosas.** No le importa si hay memoria, archivo, Mongo o Postgres abajo.

### "Delegador y explícito"

Esta frase de Valen resume bien el espíritu:

- **Delegador:** casi todo lo que hace el controller es pasarle la pelota al Service. El patrón típico es: parsear request → llamar al Service → armar response. Tres líneas reales, más manejo de errores.
- **Explícito:** cada paso se ve. No hay magia escondida. Si el controller hace algo, está en el código del controller, no en un decorador o un framework por atrás.

---

## 2. Anatomía general del archivo

Antes de entrar método por método, fijate la estructura general:

```js
// server/controllers/ProductoController.js

import { AppError, BadRequestError, ... } from "../errors/AppError.js"
import { ProductoService } from "../services/ProductoService.js";

export class ProductoController {
    constructor({ productoService = new ProductoService() } = {}) {
        this.productoService = productoService;
    }

    // Métodos de endpoints (uno por cada ruta)
    findAll = async (req, res) => { ... }
    create = async (req, res) => { ... }
    findById = async (req, res) => { ... }
    update = async (req, res) => { ... }
    delete = async (req, res) => { ... }
    seed = async (req, res) => { ... }

    // Métodos auxiliares (parseo, validación superficial)
    parsearId(idParam) { ... }
    extraerYValidarBodyProducto(body) { ... }
    extraerFiltros(query) { ... }
    extraerPaginacion(query) { ... }
    validarEnteroPositivo(numero, parametro) { ... }

    // Traducción de errores a HTTP
    manejarError(res, error) { ... }
}
```

Tres bloques claros: constructor + métodos de endpoints + auxiliares + manejo de errores. Cada método de endpoint tiene siempre la misma forma:

```js
metodo = async (req, res) => {
    try {
        // 1. Extraer de req
        // 2. Llamar al service
        // 3. Armar response
    } catch (error) {
        return this.manejarError(res, error)
    }
}
```

Esta forma canónica se repite 6 veces con variantes. Si la tenés en la cabeza, todo el controller te resulta predecible.

---

## 3. El constructor y la inyección de dependencias 🔴

Esta es una de las ideas más importantes de todo el recorrido. Prestá atención.

```js
constructor({ productoService = new ProductoService() } = {}) {
    this.productoService = productoService;
}
```

Parece complicado pero se desarma así:

### Parte 1: destructuring del objeto de parámetros

Si escribimos una versión más simple, se entiende mejor:

```js
constructor(opciones) {
    this.productoService = opciones.productoService;
}
```

Y lo instanciarías así:

```js
const controller = new ProductoController({ productoService: miService });
```

El constructor recibe un **objeto** con una propiedad `productoService`. Eso se llama "pasar argumentos nombrados", y es útil porque:

- Podés omitir parámetros sin tener que pasar `undefined`.
- Es legible: al ver la instanciación sabés qué es cada cosa sin mirar la firma.
- Es extensible: si mañana agregás otras dependencias, no rompés el orden.

### Parte 2: destructuring directo en el parámetro

En vez de `opciones.productoService`, se puede destructurar directamente en la firma:

```js
constructor({ productoService }) {
    this.productoService = productoService;
}
```

Mismo efecto, más compacto.

### Parte 3: default value con `= new ProductoService()`

Acá viene la parte crucial:

```js
constructor({ productoService = new ProductoService() }) {
    this.productoService = productoService;
}
```

Si al instanciar no te pasan un `productoService`, el default es crear uno nuevo. Esto permite dos cosas:

**Caso A: uso normal (sin pasar nada).**
```js
const controller = new ProductoController();  // ❌ falla, no le pasás el objeto
```

Pero si hacemos esto:

### Parte 4: default al objeto entero con `= {}`

```js
constructor({ productoService = new ProductoService() } = {}) {
    this.productoService = productoService;
}
```

La parte `= {}` al final le da un default al **parámetro entero**. Si no le pasás nada, es como si hubieras pasado `{}`. Y al destructurar `{}`, no encuentra `productoService`, así que cae al default y crea uno nuevo.

Ahora:

**Caso A: uso normal (en producción).**
```js
const controller = new ProductoController();
// Equivale a: new ProductoController({})
// Que internamente crea: new ProductoService()
// Y ese service crea su Repository default, y así en cadena.
```

**Caso B: para testear.**
```js
const serviceFalso = {
    obtenerTodos: () => ({ productos: [], totalProductos: 0, ... }),
    crear: () => { throw new Error("simulado") },
    // ... mockeamos los métodos que nos interesen
};
const controller = new ProductoController({ productoService: serviceFalso });
```

Al test le pasás un "service falso" (un mock) que simula los comportamientos que querés probar, sin depender del Service real ni del Repository real. Eso es **testear el controller aislado**.

### ¿Por qué importa esto?

Porque resuelve un problema que tendría el código "ingenuo". Mirá qué pasaría si el controller creara su dependencia adentro:

```js
// ❌ Mal
constructor() {
    this.productoService = new ProductoService();  // creado adentro
}
```

Problema: no podés cambiar ese service **desde afuera**. Si en un test querés un service falso, no tenés cómo inyectarlo. El controller está **acoplado duro** a `new ProductoService()`.

Con el patrón de inyección:

```js
// ✓ Bien
constructor({ productoService = new ProductoService() } = {}) {
    this.productoService = productoService;
}
```

Le das un default práctico (uso normal, funciona sin configurar nada), pero dejás la puerta abierta a reemplazarlo desde afuera (testeo, o casos especiales). Es **inyección de dependencias con fallback razonable**.

> **Para el parcial, si te preguntan:**
> La **inyección de dependencias** es un patrón donde un objeto no crea sus dependencias internamente, sino que las recibe desde afuera. Esto reduce el acoplamiento y facilita el testeo, porque permite reemplazar las dependencias reales con mocks o versiones controladas. El default value permite que el objeto funcione sin configuración explícita en uso normal.

---

## 4. `findAll` — listar con paginación y filtros 🔴

Este es el endpoint que corresponde a `GET /productos`. Vamos al código:

```js
findAll = async (req, res) => {
    try {
        const paginacion = this.extraerPaginacion(req.query)
        const filtros = this.extraerFiltros(req.query)
        const resultado = this.productoService.obtenerTodos({ ...paginacion, filtros })

        return res.status(200).json({
            status: "success",
            data: resultado.productos,
            paginacion: {
                numeroPagina: resultado.numeroPagina,
                limitePorPagina: resultado.limitePorPagina,
                totalPaginas: resultado.totalPaginas,
                totalProductos: resultado.totalProductos
            }
        })
    } catch (error) {
        return this.manejarError(res, error)
    }
}
```

**Paso por paso:**

1. **`this.extraerPaginacion(req.query)`** → saca los parámetros `page` y `limit` de la query string y los convierte a números. Si no vinieron, aplica defaults. Vas a ver esta función abajo en detalle.

2. **`this.extraerFiltros(req.query)`** → saca los filtros opcionales (`precioMin`, `precioMax`, `categoria`) de la query string.

3. **`this.productoService.obtenerTodos({ ...paginacion, filtros })`** → llama al service pasándole todo en un objeto. Acá `{ ...paginacion, filtros }` es el spread: expande las propiedades de `paginacion` (`numeroPagina`, `limitePorPagina`) y agrega `filtros`. El service recibe un objeto con tres cosas: `numeroPagina`, `limitePorPagina`, `filtros`.

4. **`return res.status(200).json({...})`** → arma la response con la estructura que espera el cliente. Notá la estructura: hay un campo `status` con "success" (útil para que el cliente sepa a un vistazo si algo salió bien), un `data` con los productos, y un `paginacion` con la metadata.

5. **`catch (error)`** → si algo en cualquiera de los pasos anteriores tiró un error, lo atrapa y delega a `manejarError`.

### El patrón del "resultado con metadata"

La response tiene esta forma:

```json
{
  "status": "success",
  "data": [ ... productos ... ],
  "paginacion": {
    "numeroPagina": 1,
    "limitePorPagina": 10,
    "totalPaginas": 5,
    "totalProductos": 47
  }
}
```

Eso es lo que mostró Valen en la slide. Cumple con lo que espera un cliente que va a paginar: le dice qué página recibió, cuántos elementos por página, cuántas páginas hay en total, y cuántos elementos en total. Con eso el cliente puede armar botones de "siguiente/anterior", o calcular "estoy en la página 2 de 5", etc.

---

## 5. `extraerPaginacion` — el auxiliar de paginación 🔴

```js
extraerPaginacion(query) {
    const numeroPagina = query?.page === undefined ? 1 : Number(query.page)
    const limitePorPagina = query?.limit === undefined ? 10 : Number(query.limit)

    this.validarEnteroPositivo(numeroPagina, "page")
    this.validarEnteroPositivo(limitePorPagina, "limit")

    return { numeroPagina, limitePorPagina }
}
```

**Análisis:**

- **`query?.page === undefined ? 1 : Number(query.page)`** → si no vino `page`, usa 1 como default. Si vino, lo convierte a número.
- **`query?.limit === undefined ? 10 : Number(query.limit)`** → análogo para `limit`, con default 10.
- **`this.validarEnteroPositivo(numeroPagina, "page")`** → valida que lo que obtuvimos sea un entero positivo. Si no lo es, tira un `BadRequestError` con un mensaje útil.
- **`return { numeroPagina, limitePorPagina }`** → devuelve los dos valores parseados en un objeto.

### ¿Por qué este método está en el Controller y no en el Service?

Porque **parsear query strings es responsabilidad del Controller**. El Service no debería saber que los parámetros vienen de una URL — él espera recibir `numeroPagina` y `limitePorPagina` ya parseados. Si en el futuro reemplazás Express por otro framework que lea parámetros distinto, el Service sigue igual. Lo único que cambia es cómo el Controller extrae esos valores.

**Principio general:** todo lo que depende del protocolo HTTP vive en el Controller. El Service vive "abstraído" de dónde vienen los datos.

### ¿Por qué valida en el Controller y también en el Service?

Porque la regla es: **fallá lo antes posible**. Si el Controller puede cazar un error obvio (un `page=-3` mal formado), no hay razón para pasarlo al Service. Se detecta acá y se devuelve 400.

El Service **también valida** la paginación (lo vas a ver en el Punto 4), por defensa en profundidad: si algún día otro controller o código llama al Service con valores inválidos, el Service se protege.

---

## 6. `extraerFiltros` — el auxiliar de filtros 🟡

```js
extraerFiltros(query) {
    const filtros = {}

    if (query.precioMin !== undefined) {
        const precioMin = Number(query.precioMin)
        if (!Number.isFinite(precioMin)) {
            throw new BadRequestError("precioMin debe ser un número válido")
        }
        filtros.precioMin = precioMin
    }

    if (query.precioMax !== undefined) {
        const precioMax = Number(query.precioMax)
        if (!Number.isFinite(precioMax)) {
            throw new BadRequestError("precioMax debe ser un número válido")
        }
        filtros.precioMax = precioMax
    }

    if (query.categoria !== undefined) {
        filtros.categoria = query.categoria
    }

    return filtros
}
```

**Análisis:**

Esto es un armador de un objeto `filtros` que solo incluye las propiedades que vinieron en la query. Si el cliente solo mandó `?precioMax=5000`, el objeto resultante es `{ precioMax: 5000 }`, sin `precioMin` ni `categoria`. Si mandó los tres, están los tres.

- **`query.precioMin !== undefined`** → solo entra al if si vino el parámetro.
- **`Number(query.precioMin)`** → convierte a número (recordá que todo lo que viene por query string es string).
- **`!Number.isFinite(precioMin)`** → chequea que el número sea válido (no `NaN`, no `Infinity`). `Number("abc")` devuelve `NaN`, por eso este chequeo es necesario.
- **`throw new BadRequestError(...)`** → si el parseo falló, tira un error que va a ser cazado por el `catch` del endpoint y convertido a HTTP 400 por `manejarError`.
- **`filtros.categoria = query.categoria`** → la categoría se pasa como string tal cual viene, sin conversión.

**Uso de filtros en la URL:**

```
GET /productos?page=1&limit=10&precioMin=1000&precioMax=5000&categoria=Bebidas
```

Todos son opcionales. Podés mandar ninguno, uno, o los tres.

---

## 7. `create` — crear un producto 🔴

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

**Tres líneas de código útil:**

1. **Extraer y validar el body** (la forma, no el contenido).
2. **Delegar al service** para que lo cree.
3. **Responder 201 con el producto creado.**

La belleza de un controller delegador: el método es chico. No hay ifs anidados, no hay validaciones de negocio, no hay manipulación de datos. Pasá → Ejecutá → Respondé.

---

## 8. `extraerYValidarBodyProducto` — validar la forma del body 🔴

```js
extraerYValidarBodyProducto(body) {
    if (!body || typeof body !== "object" || Array.isArray(body)) {
        throw new BadRequestError("El cuerpo de la request es inválido")
    }

    const camposPermitidos = ["nombre", "precio", "cantidad", "categoria"]
    const camposBody = Object.keys(body)
    const camposNoPermitidos = camposBody.filter((campo) => !camposPermitidos.includes(campo))

    if (camposNoPermitidos.length > 0) {
        throw new BadRequestError(`Campos no permitidos en la request: ${camposNoPermitidos.join(", ")}`)
    }

    const camposFaltantes = camposPermitidos.filter((campo) => body[campo] === undefined)

    if (camposFaltantes.length > 0) {
        throw new BadRequestError(`Faltan campos obligatorios en la request: ${camposFaltantes.join(", ")}`)
    }

    return {
        nombre: body.nombre,
        precio: body.precio,
        cantidad: body.cantidad,
        categoria: body.categoria
    }
}
```

**Análisis:**

Este método hace tres chequeos, en orden:

1. **El body es un objeto válido.** No es `null`, no es un array, no es un string. Esto previene casos como `POST /productos` con body `"hola"` o `[1, 2, 3]`.

2. **No hay campos de más.** Si el cliente mandó un campo que no conocemos (`"color": "rojo"`), tiramos error. Esto evita que se pasen campos raros que se guarden sin querer.

3. **No faltan campos obligatorios.** Si el cliente no mandó `nombre`, tiramos error.

**Al final devuelve un objeto nuevo** con solo los campos esperados. Eso es **sanitización**: cualquier cosa rara que hubiera en el body, queda fuera. Solo salen los 4 campos esperados.

### ¿Esto no lo hacía Zod en clase 3?

Sí. En clase 3 todo esto lo hacía Zod con una sola línea (`productSchema.safeParse(body)`). Valen decidió hacerlo a mano en clase 4 para no sumar otra biblioteca y porque "prefiere hacerlo a mano". Las dos opciones son válidas:

- **Con Zod:** más compacto, maneja casos complejos (unions, refinements, transforms). Toda la cátedra lo acepta.
- **A mano:** más verboso, pero no sumás dependencia. Total control sobre el mensaje de error.

Valen eligió a mano. Lo seguimos así para la materia. Pero si tenés que armar algo tuyo fuera de la materia, Zod sigue siendo una excelente opción.

### ¿Por qué validar la forma del body acá y las reglas de negocio en el Service?

Porque son dos niveles distintos de "estar mal":

- **Forma mal = 400 Bad Request.** El cliente mandó algo que no tiene el formato esperado. Ni siquiera podés intentar procesarlo. Esta validación va en el Controller.
- **Contenido mal = 409 Conflict o 422 Unprocessable Entity.** El cliente mandó algo que formalmente está bien (todos los campos, tipos correctos), pero que choca con una regla de negocio (nombre duplicado, precio negativo). Esa validación va en el Service o el Domain.

Un `body = "hola"` (un string) → 400, se detiene en el Controller.
Un `body = { nombre: "Cocacola", precio: -5, ... }` → 422, se detiene en el Service o el Domain (el precio negativo lo chequea el Domain).

---

## 9. `findById` — obtener uno por id 🟡

```js
findById = async (req, res) => {
    try {
        const id = this.parsearId(req.params.id)
        const producto = this.productoService.obtenerPorId(id)

        return res.status(200).json({ status: "success", data: producto })
    } catch (error) {
        return this.manejarError(res, error)
    }
}

parsearId(idParam) {
    const id = Number(idParam)
    this.validarEnteroPositivo(id, "id")
    return id
}
```

Muy similar a `create`, pero más simple:

1. Parsear el `id` de `req.params.id` y validar que sea un entero positivo.
2. Pedirle al service el producto.
3. Responder 200.

Si el producto no existe, el Service va a tirar `NotFoundError`, que `manejarError` convierte en 404.

### ¿Por qué parsear el id si JS podría comparar strings con números?

Buena pregunta. En clase 3, cuando hacías `productos[id]` con `id` siendo un string, JS se las arreglaba. Pero ahora el Service y el Repository esperan un número. Si llega un string, la validación del Service falla (va a chequear `Number.isInteger(id)` y `"5"` no es un entero en JS — es un string).

Además, parsear acá te permite validar explícitamente. Si alguien pasa `/productos/abc`, queremos decir "400: el id tiene que ser un entero positivo", no dejar que explote más abajo con un error menos claro.

---

## 10. `update` y `delete` 🟡

```js
update = async (req, res) => {
    try {
        const id = this.parsearId(req.params.id)
        const datosProducto = this.extraerYValidarBodyProducto(req.body)
        const productoActualizado = this.productoService.actualizar(id, datosProducto)

        return res.status(200).json({ status: "success", data: productoActualizado })
    } catch (error) {
        return this.manejarError(res, error)
    }
}

delete = async (req, res) => {
    try {
        const id = this.parsearId(req.params.id)
        const productoEliminado = this.productoService.eliminar(id)

        return res.status(200).json({ status: "success", data: productoEliminado })
    } catch (error) {
        return this.manejarError(res, error)
    }
}
```

**`update`:** parsea id + body, llama al service, responde 200 con el producto actualizado.

**`delete`:** parsea id, llama al service, responde 200 con el producto eliminado (como "recibo" de la eliminación).

> **Detalle:** en clase 3 el DELETE respondía con 204 No Content. Acá Valen eligió 200 con el producto devuelto como confirmación. Las dos opciones son aceptables en REST. Lo que importa es que sea consistente dentro de tu API y que el cliente sepa qué esperar.

---

## 11. `seed` — endpoint bonus para cargar datos de prueba 🟢

```js
seed = async (req, res) => {
    const PRODUCTOS_INICIALES = [
        { nombre: "Coca-Cola 1.5L", precio: 2500, cantidad: 50, categoria: "Bebidas" },
        { nombre: "Agua Mineral 500ml", precio: 800, cantidad: 100, categoria: "Bebidas" },
        // ... 8 productos más
    ]

    try {
        const lista = Array.isArray(req.body) && req.body.length > 0 ? req.body : PRODUCTOS_INICIALES
        const productosCreados = this.productoService.crearVarios(lista)

        return res.status(201).json({ status: "success", data: productosCreados })
    } catch (error) {
        return this.manejarError(res, error)
    }
}
```

**Qué hace:** crea 10 productos en una sola request. Útil para probar la paginación sin cargar manualmente a mano.

**Cómo usarlo:** mandás un `POST /productos/seed` sin body, y se crean los 10 productos predefinidos. Si mandás un array en el body, usa ese array en vez del predefinido.

**No se vio en clase en vivo**, pero está en el repo. Lo pusieron para facilitar el testeo. No es parte del CRUD estándar — en un sistema real no tendrías un endpoint de "seed" público (sería un script interno).

---

## 12. `manejarError` — la traducción de errores a HTTP 🔴

Este método cierra el círculo: convierte los errores que vienen del Service, Repository o Domain en códigos HTTP apropiados.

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

**Tabla resumen:**

| Tipo de error | Status HTTP | Cuándo se usa |
|---|---|---|
| `NotFoundError` | 404 | El recurso buscado no existe (id inexistente) |
| `ConflictError` | 409 | Conflicto con el estado actual (nombre duplicado) |
| `BadRequestError` | 400 | La request está mal formada (campos de más, tipos incorrectos) |
| `UnprocessableEntityError` / `AppError` | 422 | La request está bien formada pero los datos no pasan validaciones de negocio |
| Cualquier otro error | 500 | Error interno del servidor (bug en nuestro código, por ejemplo) |

El detalle del diseño de la jerarquía de errores lo vemos en el Punto 7. Por ahora quedate con que:

- El Service / Repository / Domain tiran errores de tipos específicos.
- El Controller los cacha con `try/catch`.
- `manejarError` los convierte a HTTP.

**Notá que el status es `"fail"` para errores esperados (4xx) y `"error"` para errores del servidor (5xx).** Esa distinción entre fail (algo que es responsabilidad del cliente) y error (algo que se rompió nuestro) es una convención útil en APIs.

---

## 13. Patrón canónico del endpoint 🔴

Si destilás los 6 métodos de endpoint, este es el patrón esencial:

```js
metodoEndpoint = async (req, res) => {
    try {
        // 1. Extraer y validar la request (usando auxiliares)
        const datosParseados = this.extraerAlgo(req.xxx)

        // 2. Delegar al service
        const resultado = this.productoService.hacerAlgo(datosParseados)

        // 3. Armar response
        return res.status(CODIGO_EXITO).json({ status: "success", data: resultado })
    } catch (error) {
        // 4. Si algo falló, traducir a HTTP
        return this.manejarError(res, error)
    }
}
```

Cuatro pasos canónicos. Si entendés esta forma, entendés todos los endpoints del controller. Cuando tengas que armar un controller nuevo (por ejemplo `UsuarioController` para la entrega 2 del TP), escribís esta plantilla y la rellenás.

---

## 14. Para el parcial, si te preguntan 🔴

**¿Qué responsabilidad tiene la capa Controller?**

El Controller es la frontera entre HTTP y el sistema. Lee la request (body, params, query), hace validaciones superficiales (tipos, campos obligatorios), delega la lógica al Service, arma la response eligiendo el status code, y maneja los errores convirtiéndolos a códigos HTTP apropiados. No tiene lógica de negocio ni accede a los datos.

**¿Qué es la inyección de dependencias y qué ventaja concreta aporta?**

Es el patrón por el cual un objeto no crea sus dependencias internamente, sino que las recibe desde afuera. La ventaja es que permite reemplazar esas dependencias para testeo (inyectando mocks) o para configuraciones especiales, sin cambiar el código del objeto. Reduce el acoplamiento.

**¿Por qué un controller debe ser "delegador y explícito"?**

Porque su rol es coordinar, no ejecutar lógica. Si el controller tiene ifs anidados y lógica compleja, está absorbiendo responsabilidades del Service y del Domain, y viola la separación de capas. Un controller delegador es fácil de leer (2-3 líneas por método) y fácil de cambiar. "Explícito" significa que cada paso se ve en el código, sin magia por detrás.

**¿Dónde se valida la forma del body (ejemplo: faltan campos) y dónde se valida la regla de negocio (ejemplo: nombre duplicado)?**

La forma se valida en el Controller (400 Bad Request). Las reglas de negocio se validan en el Service o el Domain (409 Conflict, 422 Unprocessable Entity). Esta separación permite fallar lo antes posible con un mensaje claro para cada situación.

---

## 15. Checkpoint

Antes de pasar al Punto 4, respondete:

1. Nombrá al menos cuatro responsabilidades del Controller.
2. ¿Qué NO hace el Controller? Nombrá tres cosas.
3. Explicá en tus palabras qué hace `constructor({ productoService = new ProductoService() } = {})`.
4. ¿Qué ventaja da usar defaults en el constructor en vez de crear `new ProductoService()` adentro?
5. ¿Por qué `extraerPaginacion` está en el Controller y no en el Service?
6. Si el cliente manda un POST con el body `"hola"`, ¿qué error tira, dónde se detecta, y con qué status HTTP responde?
7. Si el cliente manda un POST con body válido pero con un nombre que ya existe, ¿qué error tira, dónde se detecta, y con qué status HTTP responde?
8. Escribí el patrón canónico de los 4 pasos que tiene cualquier método de endpoint.
9. ¿Cuál es la diferencia entre un `BadRequestError` y un `UnprocessableEntityError` en términos de status HTTP y semántica?
10. Si mañana cambiás Express por otro framework, ¿qué capas cambian y cuáles no?

---

## 16. Qué viene en el Punto 4

**Punto 4: La capa Service.** Entramos al cerebro orquestador. Vas a ver qué significa "orquestar un caso de uso", el pivote de Zod (clase 3) a validaciones a mano (clase 4) con sus razones, cómo se implementa `crear`, `actualizar`, `eliminar`, y vamos a desambiguar la pregunta de Fede: "¿qué validación va en Service y qué va en Domain?". También aterrizamos el concepto de "cómo hacer algo vs cuándo hacer algo".

---

**FIN DEL PUNTO 3**
