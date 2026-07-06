# Repaso Rápido — Semana 5 Práctica

## Manejo de errores como middleware

> **Sobre este archivo:** machete de repaso pre-parcial. Asume que ya entendiste el apunte maestro (`apunte-maestro-semana5-practica.md`). No reemplaza al maestro: el maestro tiene el "por qué", esto solo el "qué".
>
> **Leyenda:** las secciones marcadas con **ⓘ** no surgieron de tus elecciones explícitas — las condensé yo al mismo nivel de compresión. Si alguna te queda rara, avisame y la ajustamos.

---

## 0. Cierre de semana 4 ⓘ

### 0.1 `findById` como pasamanos

Cada capa hace una sola cosa antes de delegar. Controller: parsea `params.id`, llama al service, devuelve la response. Service: valida defensivamente, llama al repository, tira `NotFoundError` si no existe. Repository: lee del storage.

```javascript
findById = async (req, res, next) => {
    try {
        const id = this.parsearId(req.params.id)
        const producto = this.productoService.obtenerPorId(id)
        return res.status(200).json({ status: "success", data: producto })
    } catch (error) { return next(error) }
}
```

### 0.2 `update` y `validarNombreDisponible`

Dos sutilezas:
- **Validar campos permitidos** en el body antes de pasarlo al service. Rechaza con `BadRequestError` si trae campos extra o falta alguno. El `id` viene siempre por path, **nunca por body**.
- **Validar nombre disponible** recibiendo un `idActual`. En alta queda `null` (cualquier nombre repetido falla); en modificación se pasa el id del producto editado para excluirlo de la búsqueda (un producto no choca consigo mismo).

```javascript
validarNombreDisponible(nombre, idActual = null) {
    const existente = this.productoRepository.obtenerPorNombre(nombre)
    if (existente && existente.id !== idActual) {
        throw new ConflictError("Ya existe un producto con el mismo nombre")
    }
}
```

### 0.3 `delete` como baja lógica

- **Baja física:** borra el registro del storage. Pierde trazabilidad.
- **Baja lógica:** marca con flag (`eliminado = true`). Mantiene trazabilidad, permite reportes históricos, recuperación.

MegaSuper usa baja lógica. El service marca el flag y guarda; los métodos de lectura del repository filtran eliminados por default.

```javascript
eliminar(id) {
    const producto = this.obtenerPorId(id)    // 404 si no existe
    producto.eliminado = true
    return this.productoRepository.guardar(producto)
}
```

Consecuencia: un producto eliminado **no se puede actualizar** (porque `obtenerPorId` lo filtra y tira `NotFoundError`).

### 0.4 Sintaxis `{ x = default } = {}`

Combina destructuring + default del objeto entero + default por propiedad.

```javascript
function f({ x = 10, y = 20 } = {}) { return x + y }
f({ x: 1, y: 2 })   // 3
f({ x: 1 })          // 21 (y toma default)
f()                  // 30 (ambos toman default, objeto vacío como default)
```

Si sacás el `= {}` final, `f()` revienta con `TypeError: Cannot destructure property 'x' of 'undefined'`. **Ventaja sobre `f(id, opcion = false)`:** podés agregar opciones nuevas sin romper la firma.

---

## 1. El problema a resolver ⓘ

**Cómo era antes:** cada controller atrapaba excepciones con un helper `manejarError` que decidía status code y armaba la response con if/else sobre `instanceof`.

```javascript
catch (error) { return this.manejarError(res, error) }

manejarError(res, error) {
    if (error instanceof NotFoundError) return res.status(404).json(...)
    if (error instanceof ConflictError) return res.status(409).json(...)
    // ...
}
```

**Tres problemas:**
1. Decidir status code es responsabilidad **transversal**, no de cada controller.
2. Con varios recursos (`UsuarioController`, `PedidoController`), cada uno duplica el helper.
3. Agregar logging/monitoreo/alertas obliga a tocar cada controller.

**Solución:** sacar el manejo de errores del controller y centralizarlo en un middleware global. Cada subclase de error sabe su status code; el middleware solo lo lee.

---

## 2.1 De dónde venimos

Las subclases eran cuerpos vacíos: sin constructor propio, sin `this.name` asignado. Eso significa que todas las instancias heredan `name === "Error"` del prototipo nativo, así que el `manejarError` no podía distinguir errores por `name` — lo hacía con `instanceof`. La decisión del status code vivía afuera, en el if/else del controller.

```javascript
// Versión vieja (clase 4)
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

---

## 2.2 `statusCode` encapsulado ⓘ

Lo nuevo de clase 5: `AppError` recibe `(message, statusCode)`. Cada subclase pasa el suyo a `super`. El middleware después solo hace `res.status(err.statusCode)` sin if/else.

```javascript
export class AppError extends Error {
    constructor(message, statusCode) {
        super(message)
        this.name = this.constructor.name
        this.statusCode = statusCode
        this.status = statusCode >= 500 ? "error" : "fail"
        this.timestamp = new Date().toISOString()
    }
}
```

---

## 2.3 El truco `this.constructor.name`

`this.constructor` apunta a la clase concreta que se está instanciando, y `this.constructor.name` es el string con su nombre (`"BadRequestError"`, `"NotFoundError"`, etc.). Como todas las subclases pasan por el constructor de `AppError` vía `super`, basta con poner esa línea una vez ahí y cada subclase se autonombra sola.

---

## 2.4 Discriminador `status: fail` vs `error`

`status: "fail"` para 4xx (culpa del cliente), `status: "error"` para 5xx (culpa del servidor). Convención de JSend. Ya se usaba en clase 4 manualmente en el `manejarError`; la novedad es encapsularlo en el error.

```javascript
this.status = statusCode >= 500 ? "error" : "fail"
```

---

## 2.5 Subclases: 400 vs 422

**400** → request malformada (ej: `"abc"` donde va número). **422** → bien formada pero viola reglas de negocio (ej: `{ precio: -100 }`). División de la cátedra; muchas APIs usan 400 para todo. Para el parcial, esta división.

| Clase | Status | Cuándo |
|---|---|---|
| `BadRequestError` | 400 | Shape HTTP inválido |
| `NotFoundError` | 404 | Recurso no existe |
| `ConflictError` | 409 | Choque con estado actual (nombre duplicado) |
| `UnprocessableEntityError` | 422 | Reglas de negocio violadas |

---

## 2.6 Jerarquía completa ⓘ

```javascript
// errors/AppError.js
export class AppError extends Error {
    constructor(message, statusCode) {
        super(message)
        this.name = this.constructor.name
        this.statusCode = statusCode
        this.status = statusCode >= 500 ? "error" : "fail"
        this.timestamp = new Date().toISOString()
    }
}

export class BadRequestError extends AppError {
    constructor(message) { super(message, 400) }
}
export class NotFoundError extends AppError {
    constructor(message) { super(message, 404) }
}
export class ConflictError extends AppError {
    constructor(message) { super(message, 409) }
}
export class UnprocessableEntityError extends AppError {
    constructor(message) { super(message, 422) }
}
```

---

## 3. Anatomía de un middleware

**Middleware** = función que recibe una request, decide si responde o pasa al siguiente con `next()`. Si no hace ninguna de las dos, la app se cuelga.

Express distingue dos tipos por la **cantidad de parámetros**:
- **Normal** `(req, res, next)` — 3 params. Corre en el flujo regular.
- **Error handler** `(err, req, res, next)` — 4 params. Solo corre cuando alguien llama `next(err)`. El 4to param hay que declararlo aunque no se use.

**`next()`** → siguiente middleware normal. **`next(err)`** → saltea los normales y va al próximo error handler.

---

## 4. Inspiración: `@ControllerAdvice` de Spring ⓘ

Patrón que viene de Spring Boot (Java): una clase global con `@ControllerAdvice` captura excepciones de cualquier controller y decide cómo responder. En Express no hay anotaciones, el equivalente es **el error handler middleware global**. No evaluable, sirve como conexión con Java/Spring si lo ves más adelante.

---

## 5. `notFoundHandler`

Middleware normal (3 params), se monta después del router para capturar rutas que no matchearon. Sin él, Express devuelve HTML por default y rompe el formato JSON de la API.

```javascript
import { NotFoundError } from "../errors/AppError.js"

export function notFoundHandler(req, res, next) {
    next(new NotFoundError(`Ruta ${req.originalUrl} no encontrada`))
}
```

Usa `next(err)` en vez de `throw` por convención: explícito y consistente con el resto del flujo. `throw` queda para dominio/servicio/repository.

---

## 6. `errorLogger`

Primer error handler (4 params): loggea y delega con `next(err)`. **No responde** al cliente. Si te olvidás del `next(err)` final, la app se cuelga.

Separado de `errorHandler` por SRP (Single Responsibility Principle): logger sabe cómo registrar, handler sabe cómo traducir a HTTP. Permite extender (Sentry, formato estructurado) sin tocar el handler. Usa `console.error` para que sistemas de logging filtren por nivel.

```javascript
export function errorLogger(err, req, res, next) {
    console.error({
        timestamp: new Date().toISOString(),
        method: req.method,
        path: req.originalUrl,
        error: { name: err.name, message: err.message, stack: err.stack },
    })
    next(err)
}
```

---

## 7. `errorHandler`

Segundo error handler (4 params). **Termina la cadena**: traduce el error a response HTTP y responde al cliente.

```javascript
export function errorHandler(err, req, res, next) {
    if (res.headersSent) return next(err)   // ya se mandó parte de la response → delega al default

    if (err instanceof AppError) {
        return res.status(err.statusCode).json({
            status: err.status, message: err.message, timestamp: err.timestamp,
        })
    }

    // error desconocido → 500 genérico sin filtrar detalles
    return res.status(500).json({
        status: "error", message: "Error interno del servidor", timestamp: new Date().toISOString(),
    })
}
```

**Tres bloques:**
1. `res.headersSent` → cinturón de seguridad si ya se empezó a responder (streaming, etc.).
2. `instanceof AppError` → lee el `statusCode` que el error trae encapsulado, sin if/else.
3. Fallback 500 genérico para errores desconocidos. **No filtra el mensaje real** (puede tener info sensible: paths, queries, etc.). El detalle queda en los logs.

**No llama `next()`** porque es el final de la cadena.

---

## 8. Refactor del controller

El `catch` ya no resuelve el error, lo **delega** con `next(error)`. La función `manejarError` del controller **se borra**.

**Antes:**
```javascript
findById = async (req, res) => {
    try { /* ... */ }
    catch (error) { return this.manejarError(res, error) }
}
```

**Después:**
```javascript
findById = async (req, res, next) => {    // 👈 ahora la firma incluye next
    try { /* ... */ }
    catch (error) { return next(error) }   // 👈 delega al middleware
}
```

**Detalle clave — `next` desde la ruta:** Express inyecta `next` en el arrow function de la ruta, no aparece mágicamente en el controller. Hay que **declararlo y reenviarlo**:

```javascript
router.route('/:id').get((req, res, next) => productoController.findById(req, res, next))
```

Si te olvidás de pasar `next`, el controller lo recibe como `undefined` y al hacer `next(error)` revienta con `TypeError: next is not a function`.

---

## 9. Pipeline completo

`app.js` final — el orden de registro = el orden de ejecución:

```javascript
app.use(express.json())     // 1. parsea body
app.use(cors())              // 2. headers CORS
app.use(router)              // 3. matchea rutas
app.use(notFoundHandler)     // 4. captura rutas no matcheadas
app.use(errorLogger)         // 5. loggea errores
app.use(errorHandler)         // 6. responde al cliente
```

**Tres reglas de orden:**
1. **Preparación antes del router:** `express.json()` antes que el router, porque el router usa `req.body`.
2. **`notFoundHandler` después del router:** si llegamos ahí, ninguna ruta matcheó.
3. **Error handlers al final:** solo se ejecutan con `next(err)`, tienen que estar después de quien lo emite.

**Sub-regla crítica — `errorLogger` antes que `errorHandler`:** si invertís el orden, el handler responde y muere la cadena → **el logger nunca corre**. Regla: entre múltiples error handlers, los que **delegan** (`next(err)`) van antes que los que **responden**.

---

## 10. Flujo end-to-end

Tres casos del flujo end-to-end:
- **Paginación inválida** (`page=0`) → `BadRequestError` desde el service → `next(error)` → logger → handler con `instanceof AppError` → **400 JSON**.
- **Ruta inexistente** (`/servicios`) → router no matchea → `notFoundHandler` tira `NotFoundError` → mismo camino → **404 JSON**.
- **Error desconocido** (no `AppError`) → `instanceof` falla → fallback **500 genérico** sin filtrar el mensaje. Stack queda en logs.

---

## 11. Errores clásicos a evitar

| # | Error | Síntoma | Solución |
|---|---|---|---|
| 1 | Falta `next(err)` al final del `errorLogger` | Request colgada indefinidamente ("Sending..." eterno) | Siempre `next(err)` si el handler no responde |
| 2 | Falta `next` en la ruta hacia el controller | `TypeError: next is not a function` al fallar un endpoint | Declarar y reenviar los 3 params en cada ruta |
| 3 | Invertir orden `errorLogger` / `errorHandler` | Respuestas OK pero **nada en consola** ante errores | Los que delegan (`next(err)`) van antes que los que responden |
| 4 | Declarar solo 3 params en un error handler | Errores no llegan al middleware (Express lo trata como normal) | Siempre 4 params, aunque no uses `next` |
| 5 | `next()` sin args en un `catch` | Errores no llegan al sistema de manejo de errores | Dentro del `catch`, siempre `next(error)` |

---

## 12. Autenticación + orquestación entre recursos

**Regla de orquestación entre recursos:** los controllers **no se llaman entre sí**. Cada controller habla solo con su service. Si una operación de producto necesita verificar permisos de usuario, eso vive en `ProductoService` → `UsuarioService`, **nunca** en `ProductoController` → `UsuarioController`.

**Para autenticación,** patrón complementario: middleware de auth antes del router, que valida token y hace `next()` o `next(new UnauthorizedError(...))`. Aprovecha el sistema de errores ya armado.

---

## 13. Notas de precisión

**Express 5 propaga errores async automáticamente al `next(err)`** (en v4 era obligatorio `try/catch`). El repo usa `try/catch` igual por consistencia — está bien dejarlo, para el parcial respondé así.

**Slides vs repo:** las slides simplifican (`err.name === '...'`, `name` hardcodeado, status code en el handler). El repo es la versión idiomática (`instanceof`, `constructor.name` automático, `statusCode` en el error). Cualquiera sirve para el parcial.

---

## 14. Conexión con el TP

**TP1:** no aplica. **TP2 (26/05):** aplica directo. Copiá los 4 archivos del MegaSuper desde el primer commit:
- `errors/AppError.js`
- `middlewares/notFoundHandler.js`
- `middlewares/errorLogger.js`
- `middlewares/errorHandler.js`

Lo único que cambia son las subclases concretas según los casos de Sweet Medical (paciente no encontrado, turno no disponible, etc.).

---

**FIN DEL REPASO RÁPIDO — SEMANA 5 PRÁCTICA**
