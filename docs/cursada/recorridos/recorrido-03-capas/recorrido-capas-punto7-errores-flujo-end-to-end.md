# Recorrido Capas — Punto 7

## Jerarquía de errores + flujo end-to-end

> **Sobre este documento:** Séptimo y último punto del recorrido. Acá cerramos dos cosas. Primero, entendemos a fondo el sistema de errores personalizados (`AppError` y sus hijos) y cómo se mapean a códigos HTTP, comparándolo con el enfoque Zod de clase 3. Segundo — y más importante — hacemos **recorridos end-to-end** de cuatro requests reales atravesando las 4 capas. Cuando veas las piezas moverse coordinadas, todo el recorrido se consolida en una imagen mental clara.
>
> **De dónde venís:** Tenés las 4 capas entendidas por separado: Controller (Punto 3), Service (Punto 4), Repository (Punto 5), Domain (Punto 6). Ahora las juntamos.

---

## 1. El archivo `AppError.js` 🔴

Este es uno de los archivos más cortos del proyecto pero de los más importantes conceptualmente:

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

Siete líneas útiles. Pero esas siete líneas resuelven un problema de diseño importante: **cómo propagar información semántica de errores a través de las capas sin acoplar el Domain/Service/Repository a HTTP**.

---

## 2. Qué es `AppError` 🔴

```js
export class AppError extends Error {
    constructor(message) {
        super(message)
        this.timestamp = new Date().toISOString()
    }
}
```

**Análisis:**

- **`extends Error`** → `AppError` extiende la clase `Error` nativa de JavaScript. Eso significa que cualquier `AppError` es también un `Error`. Tiene todas las propiedades de un error (`message`, `stack`), y se puede tirar con `throw`, cachear con `catch`, etc.

- **`super(message)`** → llama al constructor de `Error` con el mensaje. Esto setea la propiedad `message` que después vas a poder leer.

- **`this.timestamp = new Date().toISOString()`** → agrega una propiedad custom: el momento exacto en que se creó el error. Esto no viene con `Error` nativo. Es útil para logs y para la response (el `manejarError` del Controller lo incluye en el JSON que manda al cliente).

**`AppError` es la clase base.** Por sí sola no se usa — es el "tronco" del árbol. Las hojas son las subclases específicas.

---

## 3. La jerarquía de errores 🔴

```js
export class BadRequestError extends AppError {}
export class NotFoundError extends AppError {}
export class ConflictError extends AppError {}
export class UnprocessableEntityError extends AppError {}
```

**Cuatro subclases vacías.** No tienen constructor propio, no tienen métodos. Solo heredan de `AppError`.

**¿Para qué sirven si no agregan nada?**

Para **llevar información semántica**. El Service puede tirar un `ConflictError` con el mismo código que tiraría un `NotFoundError`, pero son dos tipos diferentes. El Controller puede distinguirlos con `instanceof` y mapearlos a códigos HTTP distintos.

### Mapeo semántico

| Clase de error | Significado | Código HTTP | Ejemplo |
|---|---|---|---|
| `BadRequestError` | El cliente mandó algo mal formado | **400** | Body con campos de más, query param no numérico |
| `NotFoundError` | El recurso pedido no existe | **404** | `GET /productos/9999` y no hay producto con id 9999 |
| `ConflictError` | La operación choca con el estado actual | **409** | Crear un producto con un nombre que ya existe |
| `UnprocessableEntityError` | La request está bien formada pero los datos violan una regla | **422** | Precio = -500, cantidad = 0 |
| `AppError` (base) | Error no clasificado pero esperado | **422** (fallback) | Fallback para AppErrors sin subclase específica |

### ¿Por qué esta jerarquía específica?

Son los 4 errores HTTP más comunes de una API REST cuando las cosas "salen mal por culpa del cliente" (4xx). Corresponden a:

- **400 Bad Request** — "no entendí tu pedido porque está mal formado".
- **404 Not Found** — "lo que pedís no existe".
- **409 Conflict** — "tu pedido choca con algo que ya está".
- **422 Unprocessable Entity** — "entendí tu pedido pero las reglas de negocio no lo permiten".

Cualquier error que no sea un `AppError` (por ejemplo, un `TypeError` porque se rompió algo nuestro) cae a **500 Internal Server Error** — "se rompió algo acá, no es culpa tuya".

---

## 4. Cómo se usa la jerarquía en cada capa 🟡

### En el Domain

```js
// Producto.js
validarPrecio(precio) {
    if (!Number.isFinite(precio) || precio <= 0) {
      throw new UnprocessableEntityError("El precio debe ser un número mayor a 0");
    }
}
```

El Domain tira `UnprocessableEntityError` cuando los datos violan una regla del modelo. La entidad existe conceptualmente, pero con estos datos no se puede crear.

### En el Service

```js
// ProductoService.js
crear(datosProducto) {
    this.validarDatosProducto(datosProducto)         // → BadRequestError o UnprocessableEntityError
    this.validarNombreDisponible(datosProducto.nombre) // → ConflictError
    // ...
}

obtenerPorId(id) {
    // ...
    if (!producto) {
        throw new NotFoundError("Producto no encontrado")
    }
}
```

El Service tira distintos errores según el caso:
- `BadRequestError` — forma de los datos mala.
- `UnprocessableEntityError` — contenido viola reglas de negocio.
- `ConflictError` — nombre duplicado.
- `NotFoundError` — el recurso no existe.

### En el Repository

```js
// ProductoRepository.js
eliminar(id) {
    // ...
    if (!productoAEliminar) {
        throw new NotFoundError("El id no pertenece a un producto")
    }
}
```

El Repository tira errores también, pero casi siempre son `BadRequestError` (id inválido) o `NotFoundError` (id inexistente al eliminar).

### En el Controller

El Controller **no tira** estos errores — los **cacha**. Con `try/catch` rodea cada método y delega a `manejarError`:

```js
// ProductoController.js
manejarError(res, error) {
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

Cada tipo de error se mapea a un código HTTP. El Controller es el único lugar del sistema que sabe que existe HTTP.

---

## 5. Comparación con el enfoque Zod de clase 3 🔴

En clase 3 no tenías esta jerarquía de errores. El patrón era:

```js
// Clase 3
app.post('/v1/productos', (req, res) => {
    const result = productSchema.safeParse(req.body);
    if (result.error) {
        return res.status(400).json(result.error.issues);
    }
    
    const productoExistente = productos.find(p => p.nombre === result.data.nombre);
    if (productoExistente) {
        return res.status(409).json({ error: "PRODUCTO_EXISTENTE" });
    }
    
    productos.push(result.data);
    res.status(201).json(result.data);
});
```

**Cada endpoint manejaba sus propios errores inline:** `if (algo mal) return res.status(N).json(...)`. Funciona pero tiene dos problemas:

1. **Repetición.** Cada endpoint repite el mismo patrón: chequear → responder con error. Si hay 10 endpoints y 4 tipos de error posibles, tenés 40 bloques `if` repetidos.
2. **Acoplamiento.** La lógica de "cuándo esto es un 400 vs un 409" está mezclada con la lógica de negocio. Para cambiar el mapeo tenés que tocar todos los endpoints.

**En clase 4, la jerarquía de errores resuelve ambas cosas:**

1. **Sin repetición.** La validación tira error una vez, se cacha una vez en `manejarError`. El mapeo está centralizado.
2. **Sin acoplamiento.** El Service tira `ConflictError` sin saber que eso es 409. El Controller decide el mapeo. Si mañana cambiás "conflict → 400" (no tiene sentido, pero supongamos), tocás una línea de `manejarError` y listo.

### Tabla comparativa

| Aspecto | Clase 3 (Zod) | Clase 4 (jerarquía de errores) |
|---|---|---|
| Dónde se genera el error | En el endpoint | En la capa que detecta el problema (Service/Domain/Repository) |
| Cómo se propaga | `return res.status(X).json(...)` inline | `throw new XError(...)` + catch en Controller |
| Mapeo HTTP | Inline en cada endpoint | Centralizado en `manejarError()` |
| Acoplamiento | Endpoint sabe de HTTP y de lógica | Cada capa solo sabe su rol |
| Cambiar un mapeo | Tocar cada endpoint | Tocar `manejarError` |
| Reusabilidad | Baja | Alta (cualquier caller recibe errores tipados) |

**Ninguno está mal.** El enfoque inline es más simple para apps chicas. La jerarquía es más escalable para apps medianas/grandes. La cátedra va con la jerarquía porque el objetivo es aprender el patrón.

---

## 6. El `timestamp` y la response del Controller 🟡

Recordá que `AppError` agrega `timestamp = new Date().toISOString()`. Eso se propaga:

```js
// ProductoController.js - manejarError
manejarError(res, error) {
    const message = error?.message || "Error interno"
    const timestamp = error?.timestamp || new Date().toISOString()
    // ...
    return res.status(404).json({ status: "fail", message, timestamp })
}
```

La response que recibe el cliente cuando hay un error es así:

```json
{
  "status": "fail",
  "message": "Ya existe un producto con el mismo nombre",
  "timestamp": "2026-04-21T14:23:45.123Z"
}
```

**Utilidad del timestamp:**

- Para **logs del cliente**: si algo falla, el cliente sabe exactamente cuándo pasó (útil para reportar bugs).
- Para **debugging en producción**: cuando un cliente reporta "me falló X a las 14hs", podés buscar en los logs del servidor por ese timestamp.
- Para **auditoría**: si hay errores sistemáticos, podés correlacionarlos temporalmente.

**Convención:** `status: "fail"` para errores del cliente (4xx), `status: "error"` para errores del servidor (5xx). `"success"` para respuestas exitosas. Esa convención ayuda a un cliente a categorizar la respuesta de un vistazo sin parsear el código HTTP.

---

## 7. Un punto de atención: el patrón try/catch repetido 🟡

Fijate que cada método del Controller tiene esta estructura:

```js
metodo = async (req, res) => {
    try {
        // lógica
        return res.status(200).json(...)
    } catch (error) {
        return this.manejarError(res, error)
    }
}
```

Los 6 métodos tienen ese `try/catch` repetido. Es **boilerplate** — código repetitivo que no aporta lógica pero hay que escribir.

**¿Por qué no se simplifica?**

Porque Express 5 todavía no maneja automáticamente errores en funciones async. Si no ponés `try/catch`, un error tirado por el Service **no llega** al middleware de errores de Express — se pierde y la request queda colgada.

**Valen dijo explícitamente en clase:**

> *"Esto de `manejarError` lo estamos haciendo acá en el controller porque todavía no vimos error handler. El sábado que viene vamos a ver cómo manejar esto como un middleware de error."*

Entonces: este patrón **es transitorio**. En la próxima clase (clase 5) Valen va a mostrar cómo convertir esto en un middleware de errores de Express, que elimina el `try/catch` de cada endpoint y centraliza todo.

Por ahora, usá el patrón con `try/catch` tal como está en el repo. Es lo que Valen enseñó y es lo que te va a evaluar.

---

## 8. Recorrido end-to-end 1: POST /productos exitoso 🔴

Ahora la parte buena. Vamos a seguir una request real desde que entra al servidor hasta que el cliente recibe la response, cruzando las 4 capas.

**Request del cliente:**

```
POST /productos
Content-Type: application/json

{
  "nombre": "Cocacola 1.5L",
  "precio": 2500,
  "cantidad": 10,
  "categoria": "Bebidas"
}
```

### Paso 1: llega al servidor

```
server.js (escuchando localhost:3000)
    ↓
app.js: procesa middleware globales
    - express.json() parsea el body → req.body = { nombre: "Cocacola 1.5L", ... }
    - cors() agrega headers
    ↓
router.js (maestro)
    - ve que es /productos → delega a productoRouter
    ↓
productoRoutes.js
    - es POST / → ejecuta productoController.create(req, res)
```

Hasta acá, **solo configuración de Express**. No hay lógica del sistema todavía.

### Paso 2: entra al Controller

```js
create = async (req, res) => {
    try {
        const datosProducto = this.extraerYValidarBodyProducto(req.body)
        // ↓
```

**`extraerYValidarBodyProducto`** chequea:
- ¿`req.body` es un objeto? ✓ Sí.
- ¿Tiene campos de más? ✓ No, solo los 4 esperados.
- ¿Faltan campos? ✓ No, están los 4.
- **Devuelve:** `{ nombre: "Cocacola 1.5L", precio: 2500, cantidad: 10, categoria: "Bebidas" }`.

Notá que `extraerYValidarBodyProducto` **podría haber tirado `BadRequestError`** si faltaba algo. Como no falló, seguimos.

```js
        const productoCreado = this.productoService.crear(datosProducto)
        // ↓
```

Ahora llamamos al Service. Pasamos a la segunda capa.

### Paso 3: entra al Service

```js
crear(datosProducto) {
    this.validarDatosProducto(datosProducto)
    // ↓
```

**`validarDatosProducto`** chequea:
- ¿Nombre es string con al menos 3 caracteres? ✓ "Cocacola 1.5L" tiene 14.
- ¿Precio es número finito > 0? ✓ 2500.
- ¿Cantidad es entero > 0? ✓ 10.
- ¿Categoría es string con al menos 3 caracteres? ✓ "Bebidas".

No tira error. Seguimos.

```js
    this.validarNombreDisponible(datosProducto.nombre)
    // ↓
```

**`validarNombreDisponible`**:

```js
validarNombreDisponible(nombre, idActual = null) {
    const productoExistente = this.productoRepository.obtenerPorNombre(nombre)
    // ↓
```

Llama al Repository. Vamos a la tercera capa.

### Paso 4: entra al Repository (para chequear nombre)

```js
obtenerPorNombre(nombre) {
    this.validarNombre(nombre)
    const nombreNormalizado = nombre.trim().toLowerCase()
    // "cocacola 1.5l"

    return (
        Object.values(this.productos).find((producto) => {
            return producto.nombre.trim().toLowerCase() === nombreNormalizado
        }) ?? null
    )
}
```

- Valida que el nombre sea válido ✓.
- Normaliza a "cocacola 1.5l".
- Recorre `this.productos` (el diccionario). Asumamos que está vacío (primer producto).
- `find` no encuentra nada → devuelve `undefined` → el `?? null` lo convierte en `null`.

**Vuelve `null` al Service.**

### Paso 5: volvemos al Service

```js
    const productoExistente = this.productoRepository.obtenerPorNombre(nombre)
    // productoExistente = null
    const existeProductoConMismoNombre = productoExistente && productoExistente.id !== idActual
    // false porque productoExistente es null
    
    if (existeProductoConMismoNombre) {
        throw new ConflictError("Ya existe un producto con el mismo nombre")
    }
    // no entra al if, no tira error
}
```

Volvemos a `crear`:

```js
    const producto = new Producto(
        datosProducto.nombre,
        datosProducto.precio,
        datosProducto.cantidad,
        datosProducto.categoria
    )
    // ↓
```

Instanciamos. Vamos a la cuarta capa.

### Paso 6: entra al Domain

```js
constructor(nombre, precio, cantidad, categoria) {
    this.validarNombre(nombre);     // ✓ pasa
    this.validarPrecio(precio);     // ✓ pasa
    this.validarCantidad(cantidad); // ✓ pasa
    this.validarCategoria(categoria); // ✓ pasa

    this.nombre = nombre.trim();    // "Cocacola 1.5L"
    this.precio = precio;           // 2500
    this.cantidad = cantidad;       // 10
    this.categoria = categoria.trim(); // "Bebidas"
    this.descuentos = [];           // []
}
```

Se crea la instancia `producto` con id `undefined` (el Repository lo asignará).

**Vuelve el producto al Service.**

### Paso 7: el Service persiste

```js
    return this.productoRepository.guardar(producto)
}
```

Llamamos al Repository para guardar. Tercera capa otra vez.

### Paso 8: entra al Repository (para guardar)

```js
guardar(producto) {
    this.validarProducto(producto)  // ✓ es instancia de Producto

    const id = producto.id ?? this.nextId++
    // producto.id es undefined → usa nextId (= 1), incrementa nextId a 2
    // id = 1
    producto.id = id
    // producto.id = 1
    this.productos[id] = producto
    // this.productos = { 1: producto }

    return producto
}
```

**Vuelve el producto con id = 1 al Service.**

### Paso 9: vuelve al Service, después al Controller

El Service devuelve `productoCreado = { id: 1, nombre: "Cocacola 1.5L", ... }`.

Volvemos al Controller:

```js
        const productoCreado = this.productoService.crear(datosProducto)
        return res.status(201).json({ status: "success", data: productoCreado })
```

### Paso 10: la response llega al cliente

```
HTTP/1.1 201 Created
Content-Type: application/json

{
  "status": "success",
  "data": {
    "id": 1,
    "nombre": "Cocacola 1.5L",
    "precio": 2500,
    "cantidad": 10,
    "categoria": "Bebidas",
    "descuentos": []
  }
}
```

### Resumen visual del flujo exitoso

```
Cliente → server.js → app.js → router.js → productoRoutes.js
                                                    ↓
                                            ProductoController.create()
                                                    ↓
                                 extraerYValidarBodyProducto(req.body) ✓
                                                    ↓
                                      ProductoService.crear()
                                                    ↓
                                         validarDatosProducto() ✓
                                                    ↓
                                      validarNombreDisponible()
                                                    ↓
                                 Repository.obtenerPorNombre() → null ✓
                                                    ↓
                                         new Producto(...) ✓
                                                    ↓
                                         Repository.guardar()
                                                    ↓
                                         id = 1, this.productos[1] = producto
                                                    ↓
                                         return producto con id
                                                    ↓
                                      return productoCreado al Controller
                                                    ↓
                                    res.status(201).json({...})
                                                    ↓
                                              Cliente ✓
```

**10 pasos, 4 capas, ninguna falla.** Este es el camino feliz.

---

## 9. Recorrido end-to-end 2: POST con nombre duplicado → 409 🔴

Mismo endpoint, pero esta vez ya existe un producto llamado "Cocacola 1.5L".

**Request:**

```
POST /productos
{
  "nombre": "Cocacola 1.5L",
  "precio": 3000,
  "cantidad": 5,
  "categoria": "Bebidas"
}
```

Los primeros pasos son idénticos (1 al 3). Cuando llega a `validarNombreDisponible`:

### Paso crítico: el Repository sí encuentra el producto

```js
obtenerPorNombre(nombre) {
    // ...
    return Object.values(this.productos).find((producto) => {
        return producto.nombre.trim().toLowerCase() === nombreNormalizado
    }) ?? null
}
// Devuelve: el producto con id 1 (la cocacola que ya existe)
```

### El Service detecta el conflicto

```js
validarNombreDisponible(nombre, idActual = null) {
    const productoExistente = this.productoRepository.obtenerPorNombre(nombre)
    // productoExistente = { id: 1, nombre: "Cocacola 1.5L", ... }
    const existeProductoConMismoNombre = productoExistente && productoExistente.id !== idActual
    // productoExistente es truthy
    // productoExistente.id = 1, idActual = null → 1 !== null es true
    // existeProductoConMismoNombre = true

    if (existeProductoConMismoNombre) {
        throw new ConflictError("Ya existe un producto con el mismo nombre")
        // ↑ ACÁ se interrumpe el flujo
    }
}
```

**`throw new ConflictError(...)`** interrumpe todo. La ejecución se propaga hacia arriba:

- Sale de `validarNombreDisponible`.
- Sale de `crear` (el `new Producto` ni se ejecuta).
- Sale de `this.productoService.crear(datosProducto)` en el Controller.

El `try` del Controller no atrapó nada todavía — sigue propagándose hasta el `catch`.

### El Controller cacha

```js
create = async (req, res) => {
    try {
        const datosProducto = this.extraerYValidarBodyProducto(req.body)
        const productoCreado = this.productoService.crear(datosProducto)
        // ↑ ACÁ se tiró error, nunca se llegó a la próxima línea
        return res.status(201).json({ status: "success", data: productoCreado })
    } catch (error) {
        // error = instancia de ConflictError con message "Ya existe un producto con el mismo nombre"
        return this.manejarError(res, error)
    }
}
```

### `manejarError` mapea a 409

```js
manejarError(res, error) {
    const message = error?.message  // "Ya existe un producto con el mismo nombre"
    const timestamp = error?.timestamp  // "2026-04-21T14:25:11.456Z"

    if (error instanceof NotFoundError) { ... }
    if (error instanceof ConflictError) {
        return res.status(409).json({ status: "fail", message, timestamp })
        // ↑ ACÁ entra
    }
    // ...
}
```

### Response al cliente

```
HTTP/1.1 409 Conflict
Content-Type: application/json

{
  "status": "fail",
  "message": "Ya existe un producto con el mismo nombre",
  "timestamp": "2026-04-21T14:25:11.456Z"
}
```

### Resumen del flujo con error

```
Cliente → Express → Controller.create()
                         ↓
                  Service.crear()
                         ↓
                  validarNombreDisponible()
                         ↓
                  Repository.obtenerPorNombre() → encuentra el producto
                         ↓
                  throw new ConflictError ❌
                         ↓
                  [sale de Service]
                         ↓
                  [llega al catch del Controller]
                         ↓
                  manejarError → 409
                         ↓
                  Cliente recibe 409 ⛔
```

**El error se "propaga" naturalmente por la pila de llamadas**, desde donde se detectó hasta donde se traduce a HTTP. Cada capa intermedia no hizo nada especial para manejarlo — simplemente dejó que subiera.

---

## 10. Recorrido end-to-end 3: GET /productos/:id con id inexistente → 404 🟡

**Request:**

```
GET /productos/999
```

### El router enruta

```
router.js → /productos → productoRoutes.js
productoRoutes.js → GET /:id → productoController.findById(req, res)
```

### El Controller

```js
findById = async (req, res) => {
    try {
        const id = this.parsearId(req.params.id)
        // req.params.id es el string "999"
        // parsearId lo convierte a Number → 999
        // validarEnteroPositivo(999) pasa ✓
        // id = 999

        const producto = this.productoService.obtenerPorId(id)
        // ↓
```

### El Service

```js
obtenerPorId(id) {
    this.validarEnteroPositivo(id, "Id")  // ✓ pasa

    const producto = this.productoRepository.obtenerPorId(id)
    // ↓
```

### El Repository

```js
obtenerPorId(id) {
    this.validarId(id)  // ✓ pasa
    return this.productos[id] ?? null
    // this.productos[999] es undefined → devuelve null
}
```

### De vuelta en el Service

```js
    const producto = this.productoRepository.obtenerPorId(id)
    // producto = null

    if (!producto) {
        throw new NotFoundError("Producto no encontrado")
        // ↑ se tira el error
    }

    return producto
}
```

### El Controller cacha

```js
findById = async (req, res) => {
    try {
        const id = this.parsearId(req.params.id)
        const producto = this.productoService.obtenerPorId(id)
        // ↑ ACÁ se tiró
        return res.status(200).json({ status: "success", data: producto })
    } catch (error) {
        // error es NotFoundError con message "Producto no encontrado"
        return this.manejarError(res, error)
    }
}
```

### `manejarError` mapea a 404

```js
if (error instanceof NotFoundError) {
    return res.status(404).json({ status: "fail", message, timestamp })
}
```

### Response

```
HTTP/1.1 404 Not Found
Content-Type: application/json

{
  "status": "fail",
  "message": "Producto no encontrado",
  "timestamp": "2026-04-21T14:26:02.789Z"
}
```

**Detalle notable:** el Repository devolvió `null` (no tiró error). El Service convirtió ese null en `NotFoundError`. Cada capa aportó lo suyo: Repository reporta datos, Service da semántica.

---

## 11. Recorrido end-to-end 4: GET /productos?page=0 → 400 🟢

**Request:**

```
GET /productos?page=0&limit=10
```

### El Controller

```js
findAll = async (req, res) => {
    try {
        const paginacion = this.extraerPaginacion(req.query)
        // req.query = { page: "0", limit: "10" }
        // ↓
```

### `extraerPaginacion`

```js
extraerPaginacion(query) {
    const numeroPagina = query?.page === undefined ? 1 : Number(query.page)
    // numeroPagina = Number("0") = 0

    const limitePorPagina = query?.limit === undefined ? 10 : Number(query.limit)
    // limitePorPagina = 10

    this.validarEnteroPositivo(numeroPagina, "page")
    // ↓
```

### `validarEnteroPositivo`

```js
validarEnteroPositivo(numero, parametro) {
    if (!Number.isInteger(numero) || numero <= 0) {
        // Number.isInteger(0) es true → primera parte es false
        // 0 <= 0 es true → segunda parte es true
        // entra al if
        throw new BadRequestError(`El parámetro ${parametro} debe ser un entero positivo`)
        // ↑ tira error con message "El parámetro page debe ser un entero positivo"
    }
}
```

**El error se propaga:**
- Sale de `validarEnteroPositivo`.
- Sale de `extraerPaginacion`.
- Sale del `try` antes de llegar al Service.

### El Controller cacha

```js
    try {
        const paginacion = this.extraerPaginacion(req.query)
        // ↑ tiró error, no sigue
        // ...
    } catch (error) {
        // error es BadRequestError
        return this.manejarError(res, error)
    }
```

### `manejarError` mapea a 400

```js
if (error instanceof BadRequestError) {
    return res.status(400).json({ status: "fail", message, timestamp })
}
```

### Response

```
HTTP/1.1 400 Bad Request
Content-Type: application/json

{
  "status": "fail",
  "message": "El parámetro page debe ser un entero positivo",
  "timestamp": "2026-04-21T14:26:55.112Z"
}
```

**Detalle importante:** este error se detectó en el **Controller** antes de llegar al Service ni al Repository. Es la validación "superficial" de la que habla Valen — una que se puede hacer solo con lo que ya venía en la request, sin consultar nada. **Fail fast**: el error se descubre lo antes posible.

---

## 12. La imagen mental consolidada 🔴

Después de los 4 recorridos, esta es la foto que queda:

```
┌─────────────────────────────────────────────────────────────┐
│                         CLIENTE                              │
└───────────────────────────┬─────────────────────────────────┘
                            │ HTTP Request
                            ↓
┌─────────────────────────────────────────────────────────────┐
│     EXPRESS (server.js, app.js, routers)                    │
│     - Recibe la request                                      │
│     - Aplica middleware (json, cors)                         │
│     - Ruta al controller correspondiente                     │
└───────────────────────────┬─────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│     CONTROLLER                                               │
│     - Parsea req.body, req.params, req.query                 │
│     - Validaciones superficiales (forma, tipos básicos)      │
│     - try/catch global                                        │
│     - Llama al Service                                       │
│     - Si hay error: manejarError → mapea a HTTP              │
└───────────────────────────┬─────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────────┐
│     SERVICE                                                  │
│     - Orquesta el caso de uso                                │
│     - Valida reglas de negocio                               │
│     - Llama al Repository para leer/escribir                 │
│     - Llama al Domain para instanciar entidades              │
│     - Tira errores semánticos si algo falla                  │
└───────────┬───────────────────────┬─────────────────────────┘
            ↓                       ↓
┌─────────────────────┐   ┌──────────────────────────────────┐
│   REPOSITORY        │   │   DOMAIN                         │
│   - Guarda/lee      │   │   - Entidades autocontenidas     │
│   - Asigna ids      │   │   - Lógica pura de negocio       │
│   - Pagina/filtra   │   │   - Auto-validación              │
│   - Valida datos    │   │   - Polimorfismo de descuentos   │
│     superficial     │   │                                  │
└─────────────────────┘   └──────────────────────────────────┘
```

**Flujo de datos:** de arriba a abajo (request) y después de abajo a arriba (response).

**Flujo de errores:** desde cualquier capa se tira un error → se propaga hacia arriba → se atrapa en el Controller → se mapea a HTTP.

**Direcciones de dependencias:**
- Controller **conoce** al Service.
- Service **conoce** al Repository y al Domain.
- Repository **conoce** al Domain (para validar instancias).
- Domain **no conoce a nadie** (solo al sistema de errores).

Ninguna flecha va hacia arriba. Eso es la arquitectura por capas.

---

## 13. Tabla resumen: qué validación va dónde 🔴

Esta tabla condensa todo el criterio que se fue armando a lo largo del recorrido:

| Validación | Dónde vive | Error que tira | Código HTTP |
|---|---|---|---|
| `req.body` es un objeto con los 4 campos esperados | Controller | `BadRequestError` | 400 |
| `req.params.id` es un entero positivo | Controller | `BadRequestError` | 400 |
| `req.query.page/limit` es un entero positivo | Controller | `BadRequestError` | 400 |
| `precioMin/Max` es un número válido | Controller | `BadRequestError` | 400 |
| Nombre es string con al menos 3 caracteres | Service | `UnprocessableEntityError` | 422 |
| Precio es número finito mayor a 0 | Service (+ Domain) | `UnprocessableEntityError` | 422 |
| Cantidad es entero mayor a 0 | Service (+ Domain) | `UnprocessableEntityError` | 422 |
| Categoría es string con al menos 3 caracteres | Service | `UnprocessableEntityError` | 422 |
| El nombre no está duplicado | Service | `ConflictError` | 409 |
| El producto con ese id existe (al leer/actualizar/eliminar) | Service (+ Repository en `eliminar`) | `NotFoundError` | 404 |
| El producto es una instancia de Producto (al guardar) | Repository | `UnprocessableEntityError` | 422 |
| El id es un entero positivo (defensa del repo) | Repository | `BadRequestError` | 400 |
| El descuento tiene método `valorDescontado` | Domain | `UnprocessableEntityError` | 422 |
| El precio aplicado con descuentos es finito | Domain | `UnprocessableEntityError` | 422 |

**Patrón general:**
- Validaciones de **forma** (tipos, campos de más/faltantes) → Controller → 400.
- Validaciones de **contenido** (reglas de valores) → Service y Domain → 422.
- **Conflictos** (algo ya existe) → Service → 409.
- **Ausencia** (algo no existe) → Service o Repository → 404.

---

## 14. Para el parcial, si te preguntan 🔴

**¿Qué ventaja tiene una jerarquía de errores propia sobre manejar errores inline con `if/return res.status(N)`?**

Separa la capa de detección del error (Service, Domain, Repository) de la capa de traducción a HTTP (Controller). Cada capa que detecta un problema tira un error tipado sin saber qué código HTTP le corresponde; el Controller centraliza el mapeo en un solo lugar. Esto reduce duplicación, desacopla las capas inferiores de HTTP, y permite cambiar el mapeo en un solo punto.

**¿Cómo se relaciona el sistema de errores con la analogía del café?**

El mesero es el único que sabe hablar con el cliente. Si el barista descubre que no hay leche, no va a hablarle al cliente — le avisa al mesero, y el mesero decide cómo decirle al cliente ("lo siento, no tenemos leche en este momento"). El barista tira un error del tipo "SinStockError"; el mesero lo traduce a una frase que el cliente entienda ("404 Not Found: no hay leche disponible").

**¿Qué significa que un error se "propaga" a través de las capas?**

Significa que cuando una capa inferior tira un `throw`, la ejecución de esa capa se interrumpe, y el error sube automáticamente por la pila de llamadas hasta encontrar un `catch` que lo atrape. En esta arquitectura, el catch está en el Controller. Las capas intermedias no tienen que manejar el error explícitamente — lo dejan pasar.

**¿Por qué las capas inferiores no deberían conocer códigos HTTP?**

Porque HTTP es un detalle del protocolo de comunicación con el cliente, no del sistema. El Service y el Domain existirían igual si la app fuera una CLI, un job batch o una librería — ninguno de esos contextos tiene códigos HTTP. Acoplarlos a HTTP los hace menos reusables y mezcla capas.

---

## 15. Checkpoint final del recorrido 🔴

Este checkpoint abarca los 7 puntos. Si podés responder todo, estás listo.

**Conceptuales:**

1. Nombrá las 4 capas y la responsabilidad de cada una en una frase.
2. ¿Qué personaje de la analogía del café corresponde a cada capa?
3. ¿Qué significa "bajo acoplamiento y alta cohesión"?
4. ¿Por qué las capas superiores no deben saltear niveles?
5. ¿Por qué las entidades no deben orquestar casos de uso?

**Estructurales:**

6. ¿Qué responsabilidad tiene `server.js` y qué tiene `app.js`?
7. ¿Para qué sirve `express.Router()` y cómo se usa en este proyecto?
8. ¿Qué diferencia hay entre el router maestro y `productoRoutes.js`?

**Del Controller:**

9. ¿Cuáles son las responsabilidades del Controller? ¿Cuáles NO?
10. Explicá qué hace `constructor({ productoService = new ProductoService() } = {})`.
11. ¿Por qué `extraerPaginacion` va en el Controller y no en el Service?
12. ¿Cuál es el patrón canónico de un método de endpoint (los 4 pasos)?

**Del Service:**

13. ¿Qué significa "orquestar casos de uso"?
14. ¿Por qué en clase 4 se abandonó Zod por validaciones a mano? ¿Cuál es mejor?
15. ¿Para qué sirve el parámetro `idActual` en `validarNombreDisponible`?
16. Si una validación está en Service y también en Domain, ¿está mal?

**Del Repository:**

17. ¿Qué ventaja tiene usar un diccionario con `nextId` en vez de un array?
18. Explicá `producto.id ?? this.nextId++`.
19. ¿Por qué la paginación se implementa en el Repository?
20. ¿Cuál es la fórmula del offset (inicio) en paginación?

**Del Domain:**

21. ¿Qué significa que una entidad sea "autocontenida y validada"?
22. ¿Cuándo se disparan las validaciones del Domain?
23. ¿Cómo se aplica polimorfismo en la familia de Descuentos?
24. ¿Cuáles son los dos bugs de `DescuentoPorCantidad`?

**De errores + flujo:**

25. Nombrá las 4 subclases de `AppError` y a qué código HTTP se mapea cada una.
26. ¿Qué hace `AppError` que `Error` no hace?
27. Si un `ConflictError` se tira en el Service, ¿quién lo cacha y a qué HTTP se traduce?
28. ¿Dónde se detecta un `?page=0` y con qué código responde?
29. ¿Dónde se detecta un nombre duplicado y con qué código responde?
30. ¿Cuál es la única capa que conoce HTTP?

---

## 16. Qué sigue después del recorrido

Llegaste al final de los 7 puntos del recorrido de clase 4. Estas son las siguientes etapas:

### Siguiente paso inmediato: el complemento

Vamos a armar un archivo `complemento-recorrido-capas-semana4-practica.md` con las **respuestas desarrolladas** de todos los checkpoints de los 7 puntos. Eso te sirve para auto-evaluarte: respondés a vos mismo, después comparás con las respuestas del complemento para ver qué te faltó.

### Después: el apunte maestro oficial

Una vez que el recorrido esté digerido y el complemento respondido, sale el `apunte-maestro-semana4-practica.md` — el documento consolidado y condensado que sirve como referencia rápida. No va a agregar contenido nuevo; va a ser "la clase dada sin errores ni interrupciones", con todo lo que viste acá pero en formato de consulta rápida.

### Lo que viene en clase 5

Valen anticipó en clase que la próxima clase se ve:

- **Error handler como middleware de Express.** El `manejarError` del Controller se convierte en un middleware global, elimina el `try/catch` repetido.
- **Posiblemente inicio de Mongoose** si llegan. Con MongoDB real, el Repository cambia por dentro — la interfaz con el Service queda igual, que es el punto. Ahí vas a ver el beneficio de haber separado en capas.

Cuando llegue ese contenido, hacemos otro recorrido igual. Por ahora, consolidá esto.

---

## 17. Cierre

Si llegaste hasta acá y respondés la mayoría de las preguntas del checkpoint, **tenés la arquitectura por capas entendida bien**. No memorizada — entendida. Esa diferencia se nota: memorizada es "sé que hay 4 capas". Entendida es "sé por qué hay 4 capas, qué problema resuelve cada una, y podría inventar la quinta si hiciera falta".

El TP1 (semana 5, entrega 28/04) pide modelado de dominio y healthcheck — con lo de clase 3 ya te alcanza para eso. El TP2 (semana 9, entrega 26/05) es donde esta arquitectura se vuelve central: vas a tener que implementar Sweet Medical con las 4 capas completas. Tenés 5 semanas para afianzar esto antes de que sea tu deliverable principal.

Para el parcial: la arquitectura por capas es contenido asegurado. Las preguntas conceptuales de este checkpoint te dan la forma de las que pueden caer.

Ahora tomate tu tiempo, revisá los 7 puntos, volvé acá cuando tengas dudas, y seguimos cuando quieras.

---

**FIN DEL PUNTO 7 — FIN DEL RECORRIDO DE CLASE 4**
