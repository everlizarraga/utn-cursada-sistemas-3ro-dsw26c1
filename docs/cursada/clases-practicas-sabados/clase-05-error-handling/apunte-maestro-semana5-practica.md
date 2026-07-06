# Apunte Maestro — Semana 5 Práctica

## Manejo de errores como middleware (+ cierre de semana 4)

> **Semana 5 — Sábado 26/04 — Profe: Valentín (lidera), Fede (soporte)**
>
> **Sobre este apunte:** La clase tuvo dos mitades. Los primeros ~19 min fueron cierre de lo que quedó pendiente de la semana 4 (findById, update, delete, baja lógica). El resto fue manejo de errores como middleware, que es el tema central. Acá lo cubro todo en un solo hilo coherente.
>
> **Sobre el nivel de detalle:** Asumo que dominás la arquitectura por capas de la semana 4 (controller → service → repository → domain), que sabés cómo se registran middlewares con `app.use()`, y que entendés `try/catch` en JS. No te voy a re-explicar nada de eso.
>
> **Sobre los baches de la clase:** Valentín tropezó en vivo con un par de cosas (olvido de `next`, paréntesis faltantes, falta del parámetro en una firma). En el apunte vas directo a la versión correcta del código. Los baches están consolidados en la sección 11 como "errores clásicos a evitar" porque son cosas que te pueden pasar a vos también.

---

## Info operativa

- **Horario sábados:** 9:00 a ~11:30 virtual, todas las comisiones juntas.
- **Profe del sábado:** Valentín. Fede acompañó esta clase.
- **Comunicación:** Discord para consultas.
- **Material subido al Drive:** grabación + slides ("Clase Práctica 05 - Manejo de errores") + repo `ejercicio-megasuper-2026-clase5-error-handling`.
- **TP1:** ya entregado el lunes 28/04.
- **Próxima clase (clase 6 — sábado 03/05):** Valentín mencionó **linters** como tema que va a presentar. La planificación marca como próximo tema **persistencia** (Mongoose). Vienen juntos. Mongoose se anticipó en la clase 4 pero no llegó a esta.
- **Para el TP2 (entrega 26/05, semana 9):** lo de esta clase pesa directamente. La consigna pide manejo de errores con códigos HTTP correctos y respuesta JSON consistente. Esto es exactamente eso.

---

## 0. Cierre de semana 4: lo que quedó pendiente

Antes del tema central, Valentín cerró los tres casos de uso que habían quedado a medias de la clase de capas (findById, update, delete). Lo más importante de este bloque está acoplado a lo que viene después: la baja lógica y la sintaxis de defaults con destructuring vuelven a aparecer en el manejo de errores.

### 0.1 `findById` — el pasamanos limpio

Cuando una capa no tiene casi lógica propia y solo redirige a la siguiente, el patrón se llama "pasamanos". El `findById` es el ejemplo clásico.

**Flujo end-to-end** (request `GET /productos/:id`):

```
Cliente
  ↓ GET /productos/8
Router (productoRoutes.js)
  ↓ matchea GET /:id → productoController.findById
Controller (ProductoController.findById)
  ↓ parsearId(req.params.id)              ← shape HTTP
  ↓ productoService.obtenerPorId(id)
Service (ProductoService.obtenerPorId)
  ↓ validarEnteroPositivo(id, "Id")        ← defensa en profundidad
  ↓ productoRepository.obtenerPorId(id)
Repository (ProductoRepository.obtenerPorId)
  ↓ this.productos[id]
  ↑ devuelve producto (o null si está eliminado)
Service
  ↑ if (!producto) throw new NotFoundError(...)
  ↑ devuelve producto
Controller
  ↑ res.status(200).json({ status: "success", data: producto })
```

**Código del controller** (lo que verdaderamente le toca a esta capa):

```javascript
findById = async (req, res, next) => {
    try {
        const id = this.parsearId(req.params.id)         // valida que el id sea un entero positivo
        const producto = this.productoService.obtenerPorId(id)

        return res.status(200).json({ status: "success", data: producto })
    } catch (error) {
        return next(error)                                // 👈 esto cobra sentido en la sección 8
    }
}
```

**Lo que tenés que retener:** cada capa hace una sola cosa antes de delegar. El controller solo se ocupa del shape de la request HTTP (parsear el id del path param) y del shape de la response. El service hace la lógica del caso de uso. El repository solo accede al almacenamiento.

### 0.2 `update` y `validarNombreDisponible`

El `update` tiene dos sutilezas que no vimos en clase 3:

**Sutileza 1 — Validar campos permitidos.** Antes de pasar los datos al service, el controller revisa que el body no traiga campos extra:

```javascript
extraerYValidarBodyProducto(body) {
    if (!body || typeof body !== "object" || Array.isArray(body)) {
        throw new BadRequestError("El cuerpo de la request es inválido")
    }

    const camposPermitidos = ["nombre", "precio", "cantidad", "categoria"]
    const camposBody = Object.keys(body)
    const camposNoPermitidos = camposBody.filter((c) => !camposPermitidos.includes(c))

    if (camposNoPermitidos.length > 0) {
        throw new BadRequestError(`Campos no permitidos en la request: ${camposNoPermitidos.join(", ")}`)
    }

    // ...validación de campos faltantes...

    return { nombre: body.nombre, precio: body.precio, cantidad: body.cantidad, categoria: body.categoria }
}
```

Si intentás mandar `{ id: 11, nombre: "Arroz" }` en un PUT, te va a rebotar con un 400. Esto es importante: **el `id` del recurso viene por path param, nunca por body.** Si lo aceptás por body, abrís la puerta a inconsistencias.

**Sutileza 2 — Verificar que el nombre no esté ocupado por OTRO producto.** En el service:

```javascript
actualizar(id, datosProducto) {
    this.validarEnteroPositivo(id, "Id")
    this.validarDatosProducto(datosProducto)

    const productoExistente = this.obtenerPorId(id)              // 404 si no existe
    this.validarNombreDisponible(datosProducto.nombre, id)        // 409 si otro lo tiene
    // ...
}

validarNombreDisponible(nombre, idActual = null) {
    const productoExistente = this.productoRepository.obtenerPorNombre(nombre)
    const existeProductoConMismoNombre = productoExistente && productoExistente.id !== idActual

    if (existeProductoConMismoNombre) {
        throw new ConflictError("Ya existe un producto con el mismo nombre")
    }
}
```

El `idActual` es el truco. En un `crear`, no se pasa (queda `null`) y entonces cualquier nombre repetido falla. En un `actualizar`, se pasa el id del producto que estás modificando — así, si ese mismo producto ya se llamaba "Arroz" y le mandás `{ nombre: "Arroz" }`, no rebota (porque el conflicto sería contra sí mismo, lo cual no es conflicto).

> **Para el parcial, si te preguntan:**
> *¿Por qué el método `validarNombreDisponible` recibe un `idActual`?*
> Porque la validación se usa tanto en alta como en modificación. En alta, no hay un producto previo, así que cualquier nombre que ya exista rebota. En modificación, el producto que se está editando ya existe con su nombre actual; al recibir el `idActual` excluimos a ese producto de la búsqueda y solo nos quejamos si el nombre choca con OTRO producto distinto.

### 0.3 `delete` como baja lógica 🟡

Hay dos formas de eliminar un registro:

| Tipo | Qué hace | Cuándo conviene |
|---|---|---|
| **Baja física** | Borra el registro del almacenamiento (`delete this.productos[id]`). | Sistemas que no necesitan auditoría ni recuperación. |
| **Baja lógica** | Marca el registro con un flag (`eliminado = true`) pero lo mantiene en memoria/base. | Cuando necesitás trazabilidad: saber qué se eliminó, cuándo, poder recuperar, hacer reportes históricos. |

Para el MegaSuper se eligió **baja lógica**. El service no borra nada del repository — solo cambia el flag y guarda:

```javascript
eliminar(id) {
    this.validarEnteroPositivo(id, "Id")
    const producto = this.obtenerPorId(id)        // 404 si no existe o ya está eliminado

    producto.eliminado = true                      // baja lógica: marca el flag

    return this.productoRepository.guardar(producto)
}
```

**Consecuencia importante:** todos los métodos de lectura del repository deben filtrar productos eliminados por default, o la baja lógica no tiene sentido (porque seguirían apareciendo en los listados).

```javascript
// Repository
obtenerTodos() {
    return Object.values(this.productos).filter((p) => !p.eliminado)
}

obtenerPorId(id, { incluirEliminados = false } = {}) {
    this.validarId(id)
    const producto = this.productos[id] ?? null
    if (!producto) return null
    if (!incluirEliminados && producto.eliminado) return null   // por default, filtra
    return producto
}
```

El parámetro `incluirEliminados` queda como escape hatch: si algún caso especial necesita ver hasta los eliminados (un endpoint admin, una migración, etc.), podés pedirlo. Por default queda en `false`.

**Una consecuencia útil:** un producto eliminado no se puede actualizar. ¿Por qué? Porque `actualizar()` llama a `obtenerPorId()`, que llama al repository, que con `incluirEliminados = false` devuelve `null`, y entonces `obtenerPorId()` del service tira `NotFoundError`. Si querés "revivir" un producto eliminado vas a necesitar un endpoint distinto (por ejemplo, un `PATCH /productos/:id/restaurar`).

> **Para el parcial, si te preguntan:**
> *¿Qué diferencia hay entre baja lógica y baja física? ¿Cuándo conviene cada una?*
> En la baja física el registro se elimina del almacenamiento; queda como si nunca hubiera existido. En la baja lógica el registro se marca con un atributo (típicamente `eliminado: true`) y se mantiene en el almacenamiento, pero los métodos de lectura lo filtran. La baja lógica conviene cuando se necesita trazabilidad, auditoría, recuperación o reportes históricos; la baja física conviene cuando no hay esos requerimientos y se prefiere mantener limpio el almacenamiento.

### 0.4 La sintaxis `{ x = default } = {}` 🟡

Esta sintaxis combina **dos cosas de JS moderno**: parámetros con valor por defecto, y destructuring de objetos. Vale la pena entenderla porque va a aparecer mucho.

**Caso 1 — Solo destructuring:**
```javascript
function f({ x, y }) { return x + y }
f({ x: 1, y: 2 })   // 3
f()                  // 💥 TypeError: Cannot destructure property 'x' of 'undefined'
```
Si llamás `f()` sin nada, intenta hacer destructuring sobre `undefined`, lo cual revienta.

**Caso 2 — Destructuring + default del objeto entero:**
```javascript
function f({ x, y } = {}) { return x + y }
f({ x: 1, y: 2 })   // 3
f()                  // NaN (undefined + undefined), pero no revienta
```
El `= {}` al final dice: "si no me pasan el objeto, usá un objeto vacío como default". Ya no revienta.

**Caso 3 — Destructuring + default por propiedad + default del objeto entero:**
```javascript
function f({ x = 10, y = 20 } = {}) { return x + y }
f({ x: 1, y: 2 })   // 3
f({ x: 1 })          // 21 (y toma el default 20)
f()                  // 30 (ambos toman default)
```
Esto es **lo que usa el repository**:
```javascript
obtenerPorId(id, { incluirEliminados = false } = {}) { ... }
```

Quiere decir: "el segundo argumento es opcional. Si lo pasás, esperá un objeto que puede tener una key `incluirEliminados`. Si no la trae, asumo `false`. Si no me pasás nada como segundo argumento, asumo un objeto vacío y por lo tanto `incluirEliminados` es `false`."

**Ventaja sobre `function f(id, incluirEliminados = false)`:** podés agregar más opciones (`incluirInactivos`, `incluirHistorico`, etc.) sin romper la firma. La API queda flexible.

---

## 1. El problema que vamos a resolver 🔴

Hasta la semana 4, cuando un endpoint fallaba, el flujo era así:

```javascript
// Versión vieja del controller (antes de esta clase)
findById = async (req, res) => {
    try {
        const id = this.parsearId(req.params.id)
        const producto = this.productoService.obtenerPorId(id)
        return res.status(200).json({ status: "success", data: producto })
    } catch (error) {
        return this.manejarError(res, error)        // 👈 cada controller respondía el error a mano
    }
}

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

Notá que la response ya tenía la forma final que vamos a usar también en clase 5: `status: "fail" | "error"`, `message`, `timestamp`. Esa convención no es novedad de esta clase. Lo que sí va a cambiar es **dónde vive** la lógica que arma esa response.

**¿Qué tiene esto de mal?** Tres cosas:

1. **El controller tiene una responsabilidad que no es suya.** El controller debería ocuparse de recibir requests HTTP, parsear inputs y delegar al service. Decidir qué status code corresponde a qué error es lógica transversal que no le toca a *cada* controller.

2. **Si tenés varios recursos (`UsuarioController`, `PedidoController`, etc.), cada uno necesita su propio `manejarError`.** O duplicás la función, o la importás de un archivo aparte. Cualquiera de las dos opciones rompe el sentido de la arquitectura: la decisión sobre cómo se traduce un error a HTTP debería estar centralizada.

3. **Si querés agregar lógica adicional al manejo de errores (loguear, monitorear, mandar a Sentry, alertar a un canal de Slack), tenés que tocar cada controller.** No escala.

**Lo que vamos a hacer:** sacar el manejo de errores del controller. El controller solo va a atrapar el error y **delegarlo** a una función específica (un middleware) que se ocupa solo de eso. Cada subclase de error sabrá qué status code le corresponde, y el middleware solo lee ese status code y arma la response.

**Beneficios concretos:**
- Separación de responsabilidades clara: controller resuelve el camino feliz, middleware resuelve el camino de error.
- Centralización: un solo lugar para todas las respuestas de error.
- Loggear es trivial: agregás otro middleware antes del que responde y listo.
- Si mañana cambia el formato de la response de error (agregás un `requestId` o algo), tocás un solo archivo.

> **Para el parcial, si te preguntan:**
> *¿Por qué conviene manejar los errores en un middleware global en lugar de hacerlo en cada controller?*
> Porque decidir qué respuesta HTTP corresponde a cada tipo de error es una responsabilidad transversal a todos los recursos, no propia de cada controller. Centralizarlo en un middleware logra alta cohesión (cada componente con una sola responsabilidad), evita duplicar lógica entre controllers, y permite extender el manejo de errores (logging, monitoreo, alertas) sin tocar la lógica de negocio.

---

## 2. Errores custom refactorizados: el `AppError` 2.0 🔴

Para que el middleware pueda decidir el status code sin un if/else gigante, vamos a meter esa información **adentro de cada error**. Cada subclase va a saber qué status code le corresponde.

### 2.1 De dónde venimos

En la semana 4, `AppError.js` se veía así:

```javascript
// Versión vieja (semana 4)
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

Las subclases eran **cuerpos vacíos** — sin constructor propio, sin `this.name` asignado. Esto tiene una consecuencia importante: como ninguna subclase setea su `name`, **todas las instancias heredan `name === "Error"`** del prototipo nativo de `Error`. Si en runtime hacés `new BadRequestError("...").name`, te da `"Error"`, no `"BadRequestError"`.

Por eso el `manejarError` no podía distinguir errores con un string match sobre `name` (no le servía: todos eran `"Error"`). La distinción se hacía con `instanceof`. Cada error sabía su mensaje y su timestamp. Listo. La decisión de qué status code mandar vivía afuera, en el if/else gigante del controller.

### 2.2 Lo nuevo: `statusCode` encapsulado

```javascript
// errors/AppError.js — versión nueva
export class AppError extends Error {
    constructor(message, statusCode) {
        super(message)
        this.name = this.constructor.name                    // 👈 ver 2.3
        this.statusCode = statusCode                          // 👈 nuevo: cada error lleva su código
        this.status = statusCode >= 500 ? "error" : "fail"   // 👈 ver 2.4
        this.timestamp = new Date().toISOString()
    }
}
```

Ahora `AppError` recibe **dos** argumentos: el mensaje y el `statusCode`. Cada subclase pasa el suyo:

```javascript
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

**Implicación:** el middleware que responda al cliente solo tiene que hacer `res.status(err.statusCode).json(...)`. Sin if/else. El error se autodescribe.

### 2.3 El truco `this.name = this.constructor.name` 🟡

`this.constructor` apunta a la clase concreta que se está instanciando. Para una instancia de `BadRequestError`, vale `BadRequestError`. Para una de `NotFoundError`, vale `NotFoundError`.

`this.constructor.name` es el **string con el nombre de esa clase**: `"BadRequestError"`, `"NotFoundError"`, etc.

Como `AppError` está en lo alto de la jerarquía y todas las subclases pasan por su constructor (vía `super`), basta con poner esta línea **una vez** en `AppError` y todas las subclases heredan el comportamiento: cada una se autonombra.

**Comparar con la alternativa fea (que es lo que mostraban las slides del profe, no lo que estaba en el repo):**
```javascript
// Sin el truco — habría que setear el name en cada subclase
export class BadRequestError extends AppError {
    constructor(message) {
        super(message, 400)
        this.name = "BadRequestError"   // 😞 repetido en cada subclase, propenso a typos
    }
}
```

**Con el truco:**
```javascript
export class BadRequestError extends AppError {
    constructor(message) { super(message, 400) }   // 🙂 nada más
}
```

Si renombrás la clase, el `name` se actualiza solo. Si agregás una nueva subclase, te olvidás de pensar en el name. Es JavaScript reflexivo bien usado.

### 2.4 El discriminador `status`: `fail` vs `error` 🟡

Esta convención viene de buenas prácticas de diseño de APIs (JSend, entre otras) y **ya se usaba en clase 4** — el `manejarError` del controller armaba la response con `status: "fail"` para los 4xx y `status: "error"` para el 500. Lo que cambia en clase 5 **no** es la convención, sino que ese discriminador se mueve adentro del error mismo: ahora cada instancia de `AppError` calcula su `status` en el constructor y el handler simplemente lo lee.

Distingue dos tipos de respuestas no exitosas:

| Valor | Cuándo | Status codes típicos | Quién tiene la culpa |
|---|---|---|---|
| `"fail"` | La request no se pudo procesar por culpa del cliente (datos mal, recurso inexistente, etc.). | 4xx | El que llama |
| `"error"` | Algo se rompió en el servidor (excepción no contemplada, base de datos caída, bug). | 5xx | Nosotros |

```javascript
this.status = statusCode >= 500 ? "error" : "fail"
```

Para los 4 errores definidos (400, 404, 409, 422), el `status` va a ser `"fail"`. Si más adelante agregás un `InternalServerError` con status 500 o un `BadGatewayError` con 502, el `status` va a ser `"error"`.

**Por qué importa para el cliente que consume la API:** un frontend puede decidir su comportamiento mirando el `status`. Si es `"fail"`, le muestra al usuario el mensaje (que es algo que el usuario hizo mal). Si es `"error"`, muestra un mensaje genérico ("algo salió mal, intentá de nuevo") porque no le interesa al usuario el detalle de un crash interno.

### 2.5 Las subclases que tenemos disponibles

| Clase | Status | Cuándo tirarla |
|---|---|---|
| `BadRequestError` | 400 | Shape de la HTTP request inválido: id no es entero, falta un campo, query mal formado. |
| `NotFoundError` | 404 | Recurso pedido no existe (o está eliminado). |
| `ConflictError` | 409 | Choca con el estado actual: nombre duplicado, intentar crear algo que ya existe. |
| `UnprocessableEntityError` | 422 | Reglas de negocio violadas: precio ≤ 0, nombre demasiado corto, formato semánticamente inválido. |

**400 vs 422 — criterio de la cátedra:**

Hay debate público sobre esto y vas a encontrar APIs que usan 400 para todo. La división de la cátedra es:

- **400 (BadRequest):** el servidor no puede ni procesar la request porque está malformada (sintácticamente o estructuralmente). Ej: mandaste `"abc"` donde se esperaba un número.
- **422 (UnprocessableEntity):** la request está bien formada, el servidor la entendió, pero los datos no cumplen las reglas de negocio. Ej: mandaste `{ precio: -100 }` — sintácticamente correcto, semánticamente inválido.

Para el parcial respondés con esta división. Si te preguntan en una entrevista de trabajo, decí que es contextual y depende del estilo de API.

### 2.6 La jerarquía completa, lista para usar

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

> **Para el parcial, si te preguntan:**
> *¿Qué beneficio tiene encapsular el `statusCode` adentro de cada subclase de error?*
> Invierte la responsabilidad: en lugar de que el manejador de errores decida con un if/else qué código corresponde a qué tipo de error, cada subclase es la que sabe su propio código. El manejador queda simple (`res.status(err.statusCode)`), las decisiones quedan junto a la información (alta cohesión) y agregar un nuevo tipo de error solo requiere crear una subclase nueva sin tocar el manejador.

---

## 3. Anatomía de un middleware 🔴

Antes de seguir, necesitamos entender bien qué es un middleware en Express. Vimos `app.use(express.json())` y `app.use(cors())` desde la semana 3, pero sin abrir la caja.

### 3.1 Definición

**Un middleware es una función que recibe una request, opcionalmente la procesa o la transforma, y decide si responde al cliente o pasa la ejecución al siguiente middleware en la cadena.**

Visualmente:

```
Request entrante
      ↓
  Middleware 1  ← decide: responde o llama next()
      ↓
  Middleware 2  ← decide: responde o llama next()
      ↓
  Middleware 3  ← decide: responde o llama next()
      ↓
   Response
```

Express mantiene una cadena interna de middlewares. Cuando entra una request, recorre la cadena en orden. Cada middleware tiene dos opciones:

- **Responder** (`res.status(...).json(...)`, `res.send(...)`, etc.) → la cadena termina ahí.
- **Pasar al siguiente** (`next()`) → Express ejecuta el próximo middleware de la cadena.

Si un middleware ni responde ni llama a `next()`, **la cadena se cuelga** y el cliente nunca recibe respuesta. Esto es un bug clásico y es una de las cosas más importantes para internalizar.

### 3.2 Middleware normal (3 parámetros)

```javascript
function middlewareNormal(req, res, next) {
    // hacer algo
    next()    // o res.send(...)
}
```

Los 3 parámetros:
- **`req`** — el request entrante (URL, headers, body, etc.).
- **`res`** — el response que vamos a devolver.
- **`next`** — una función que **Express inyecta**. Llamarla pasa el control al siguiente middleware.

Ejemplos que ya viste:
- `express.json()` — parsea el body como JSON y lo deja en `req.body`.
- `cors()` — agrega headers de CORS a la response.
- Tu `router` — busca qué endpoint matchea con la URL y método, y si matchea, ejecuta el handler correspondiente.

### 3.3 Error handler (4 parámetros) 🔴

```javascript
function errorHandler(err, req, res, next) {
    // manejar el error
}
```

**La diferencia es solo cuántos parámetros tiene la función.** Una función con 4 parámetros es un error handler. Una función con 3 es un middleware normal. Eso es todo.

El primer parámetro de un error handler es el **error** que se está propagando. Los otros tres son los mismos que en un middleware normal.

**Detalle no negociable:** aunque no uses el cuarto parámetro `next`, **tenés que declararlo**. Si declarás solo 3 parámetros, Express piensa que es un middleware normal y no lo va a usar para manejar errores. Es una decisión de diseño que duele al principio pero es la única forma que tiene Express de saber si una función es un error handler o no.

```javascript
// ❌ Mal — solo 3 params, Express no lo trata como error handler
function errorHandler(err, req, res) { /* ... */ }

// ✅ Bien — los 4 declarados, aunque no usemos next
function errorHandler(err, req, res, next) { /* ... */ }
```

### 3.4 Cómo Express decide qué función es qué

Express no te pide que le digas "esto es un middleware normal" o "esto es un error handler". Vos hacés `app.use(...)` siempre igual; **Express mira cuántos parámetros tiene la función** y decide.

```javascript
app.use(loggerSimple)         // 3 params → middleware normal
app.use(authChecker)          // 3 params → middleware normal
app.use(errorLogger)          // 4 params → error handler
app.use(errorResponder)       // 4 params → error handler
```

### 3.5 `next()` vs `next(err)` 🔴

`next` no se llama solo de una forma. Hay dos:

**`next()` (sin argumentos):** "todo bien, seguí con el próximo middleware en la cadena". Express busca el siguiente middleware **normal** (3 params).

**`next(err)` (con cualquier argumento que no sea `undefined`):** "ocurrió un error, salteá los middlewares normales y andá al primer **error handler** (4 params) que encuentres". Express busca el siguiente middleware con **4 params**.

Esto es el mecanismo central. Cuando un controller atrapa una excepción y hace `next(error)`, está diciéndole a Express: "pateá esto al sistema de manejo de errores".

```javascript
// Dentro del controller
try {
    // ...lógica...
} catch (error) {
    return next(error)    // ⬅ pasa al primer error handler
}
```

### 3.6 Una sutileza importante

Cuando se llama `next(err)`, Express **no busca al siguiente middleware en la cadena**. Busca al **siguiente middleware con 4 parámetros** en la cadena. Los middlewares normales que estén entre la fuente del error y el primer error handler se saltean automáticamente.

```
app.use(express.json())      ← 3 params: middleware normal
app.use(router)              ← 3 params: middleware normal (acá nace el error)
app.use(notFoundHandler)     ← 3 params: SE SALTEA si viene un error
app.use(errorLogger)         ← 4 params: ¡acá entra el error!
app.use(errorHandler)        ← 4 params
```

Esto es lo que permite intercalar middlewares normales y error handlers sin pensar mucho: Express los enruta solo según los parámetros y según si llamaste `next()` o `next(err)`.

> **Para el parcial, si te preguntan:**
> *¿En qué se diferencia un middleware normal de un error handler en Express?*
> En la cantidad de parámetros. Un middleware normal recibe `(req, res, next)` y se ejecuta como parte del flujo regular. Un error handler recibe `(err, req, res, next)` y solo se ejecuta cuando un middleware previo llama `next(err)` con un argumento. Express elige cuál ejecutar mirando el largo de la función (3 o 4 parámetros). El cuarto parámetro debe declararse aunque no se use; si no, Express no lo trata como error handler.

---

## 4. Inspiración: `@ControllerAdvice` de Spring Boot 🟢

> **No es contenido evaluable, pero ayuda a entender de dónde viene el patrón.**

Spring Boot es un framework Java muy usado en backends empresariales. Tiene una anotación llamada `@ControllerAdvice` que permite definir una clase global que captura las excepciones de cualquier controller de la aplicación y decide cómo responder. Es la misma idea que vamos a implementar: centralizar el manejo de errores en un lugar único.

```java
// En Spring Boot
@ControllerAdvice
public class GlobalExceptionHandler {
    @ExceptionHandler(NotFoundException.class)
    public ResponseEntity<?> handleNotFound(NotFoundException ex) {
        return ResponseEntity.status(404).body(ex.getMessage())
    }
    // ...
}
```

En Express no tenemos anotaciones, así que el equivalente es **el error handler middleware**: una función global que Express ejecuta cuando alguien llama `next(err)`.

Si más adelante laburás con Java/Spring, el concepto se traslada directo.

---

## 5. `notFoundHandler` — el middleware de rutas no encontradas 🟡

Empezamos a implementar. Tres middlewares nuevos: `notFoundHandler`, `errorLogger`, `errorHandler`. Vamos uno por uno.

### 5.1 Qué problema resuelve

Cuando una request llega y **ninguna ruta del router la matchea**, Express por default responde con un **404 con cuerpo HTML**. Algo así:

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="utf-8"><title>Error</title></head>
<body><pre>Cannot GET /servicios</pre></body>
</html>
```

Esto es un problema porque nuestra API es JSON: todas las respuestas (exitosas y de error) deberían ser JSON con un formato consistente. Un cliente que consuma la API y reciba HTML va a explotar al intentar parsearlo.

**Solución:** un middleware que se ejecute **después** del router. Si llegó hasta ahí, es porque ninguna ruta matcheó. Ese middleware tira un `NotFoundError` que después es atrapado por el error handler global y respondido en formato JSON.

### 5.2 Implementación

```javascript
// middlewares/notFoundHandler.js
import { NotFoundError } from "../errors/AppError.js"

export function notFoundHandler(req, res, next) {
    next(new NotFoundError(`Ruta ${req.originalUrl} no encontrada`))
}
```

Tres parámetros (es un middleware normal). Lo único que hace es llamar `next(...)` pasándole un `NotFoundError` recién instanciado.

### 5.3 Por qué no usa `throw`

Podría parecer más natural escribirlo así:

```javascript
// ❌ Esto NO funciona como esperás
export function notFoundHandler(req, res, next) {
    throw new NotFoundError(`Ruta ${req.originalUrl} no encontrada`)
}
```

Pero las excepciones **sincrónicas** que tires desde un middleware en Express 5 sí son atrapadas por el sistema de error handling (en Express 4 había que envolver en try/catch). Sin embargo, la convención en Express es **siempre usar `next(err)`**: es explícita, funciona igual en Express 4 y 5, y deja claro al lector del código que el error va a viajar por la cadena de middlewares.

**Regla práctica:** dentro de middlewares y handlers de Express, usá `next(err)`, no `throw`. Reservá `throw` para tus capas de dominio/servicio/repository (donde la excepción la atrapa el `try/catch` del controller, que después hace `next(err)`).

### 5.4 Demo visible

Si comentás el `notFoundHandler` en `app.js` y pegás a una ruta que no existe (`GET /servicios`), vas a ver el HTML feo del default de Express. Si lo dejás activo, vas a ver un JSON consistente con el resto de tu API.

---

## 6. `errorLogger` — primer error handler 🔴

### 6.1 Qué hace

Cuando algo falló (alguien llamó `next(err)`), antes de responderle al cliente queremos **dejar registro** del error en algún lado. Los logs son esenciales para debuggear en producción, para detectar patrones de fallas, para alertar cuando algo se rompe.

`errorLogger` es un error handler (4 params) cuyo único trabajo es loggear el error y **pasarle el control al siguiente error handler**.

### 6.2 Por qué un error handler aparte

Podríamos meter el log dentro del `errorHandler` que responde, en una sola función. ¿Por qué separarlos?

**Por la misma razón por la que hay capas:** alta cohesión y separación de responsabilidades.

- **`errorLogger`** sabe cómo registrar errores. Mañana puede cambiar para mandar a Sentry, a CloudWatch, a un servicio de logging estructurado con formato JSON, con filtros por severidad, con sampling. Toda esa configuración vive ahí.
- **`errorHandler`** sabe cómo traducir un error a una respuesta HTTP. Su único trabajo es decidir status code y body.

Si los mezclás, una clase tiene dos responsabilidades. Si las separás, podés cambiarlas independientemente. Es el mismo argumento de SRP que viste en arquitectura de capas.

Hoy parece overkill ("el logger es una sola línea"). Va a parecer menos overkill cuando agregues formato estructurado, niveles de log, integración con servicios externos.

### 6.3 Tipos de `console.*` 🟢

`console` tiene varios métodos para distintos niveles:

| Método | Nivel | Cuándo usar |
|---|---|---|
| `console.log` | genérico | Salida general durante desarrollo. En producción, evitar. |
| `console.info` | informativo | Eventos normales del negocio: "se creó producto X", "se aplicó descuento Y". |
| `console.warn` | advertencia | Algo huele mal pero no rompió: deprecated API, configuración default usada, etc. |
| `console.error` | error | Algo se rompió o salió de un camino esperado. |

En producción, los logs típicamente se envían a un sistema (CloudWatch, Datadog, Loki, etc.) que los indexa y permite buscarlos. Esos sistemas filtran por nivel: tener bien tipados los logs te permite, por ejemplo, alertar solo por `error` y revisar `warn` semanalmente.

Para el `errorLogger`, usamos `console.error`: lo que estamos loggeando es por definición un error.

### 6.4 Implementación

```javascript
// middlewares/errorLogger.js
export function errorLogger(err, req, res, next) {
    console.error({
        timestamp: new Date().toISOString(),
        method: req.method,                    // GET, POST, PUT, DELETE
        path: req.originalUrl,                  // /productos/8?page=1
        error: {
            name: err.name,                     // BadRequestError, NotFoundError, etc.
            message: err.message,
            stack: err.stack,                   // traza completa
        },
    })

    next(err)    // 🔑 sin esto, la app se cuelga (ver 6.5)
}
```

Loggeamos un objeto estructurado (no un string). Esto facilita parsearlo después con herramientas de análisis de logs.

**Qué tiene el objeto:**
- **`timestamp`**: cuándo pasó.
- **`method`**: qué verbo HTTP se usó.
- **`path`**: a qué URL le pegaron. `originalUrl` mantiene la URL completa tal como vino (incluye query params), a diferencia de `req.url` que puede ser modificada por middlewares.
- **`error.name`**: el nombre de la clase (`"BadRequestError"`, etc.) — fácil de filtrar.
- **`error.message`**: el mensaje humano.
- **`error.stack`**: el stack trace. Te dice exactamente qué archivos y líneas del código se ejecutaron antes de que el error se levantara. Es la herramienta principal de debugging.

### 6.5 Por qué llama `next(err)` al final 🔴

**Punto crítico.** Después de loggear, **el `errorLogger` no responde al cliente**. No hace `res.send(...)` ni `res.json(...)`.

Si no llama a `next(err)` al final, **la app se cuelga**: el cliente nunca recibe respuesta porque ningún middleware terminó la cadena.

Llamar `next(err)` le pasa el control al **próximo error handler** (que va a ser `errorHandler`, el que sí responde). Es la misma regla que vale para cualquier middleware: o respondés, o pasás al siguiente. Si no hacés ni una ni otra, la request muere muda.

**Esto es uno de los errores clásicos** (ver sección 11). Si te olvidás el `next(err)` al final del `errorLogger`, el síntoma es que la request se queda esperando para siempre y Postman muestra "Sending..." indefinidamente. No hay error visible — la app simplemente no responde.

---

## 7. `errorHandler` — segundo error handler 🔴

Este es el que **termina la cadena**: convierte el error en una respuesta HTTP y la manda al cliente.

### 7.1 Implementación

```javascript
// middlewares/errorHandler.js
import { AppError } from "../errors/AppError.js"

export function errorHandler(err, req, res, next) {
    // 1. Si por algún motivo ya se mandó parte de la respuesta, no podemos volver a responder.
    //    Delegamos al manejador default de Express.
    if (res.headersSent) {
        return next(err)
    }

    // 2. Si es un error nuestro (lo declaramos en AppError.js), confiamos en su statusCode.
    if (err instanceof AppError) {
        return res.status(err.statusCode).json({
            status: err.status,           // "fail" o "error"
            message: err.message,
            timestamp: err.timestamp,
        })
    }

    // 3. Si es un error desconocido (alguna excepción que no contemplamos),
    //    es un bug nuestro o algo externo. Respondemos 500 genérico sin filtrar detalles.
    return res.status(500).json({
        status: "error",
        message: "Error interno del servidor",
        timestamp: new Date().toISOString(),
    })
}
```

### 7.2 El check `res.headersSent` 🟡

`res.headersSent` es una propiedad booleana que indica si Express ya empezó a enviar la respuesta. Hay casos raros donde un controller pudo haber escrito parte de la response (por ejemplo, streaming) y después se levantó una excepción. En esos casos no podés responder de vuelta (ya se mandaron los headers).

Si pasa, delegamos al manejador default de Express con `next(err)`. Express lo va a manejar como puede (probablemente cerrar la conexión).

**No es lo común**, pero es un cinturón de seguridad que vale la pena tener. En proyectos chicos suele no importar; en proyectos con streaming, server-sent events o respuestas largas, importa mucho.

### 7.3 `instanceof AppError` vs `err.name === '...'` ⚠️

Las **slides del profe** muestran una versión que detecta el tipo de error con string match:

```javascript
// Versión de las slides (más simple pero frágil)
if (err.name === 'ValidationError') {
    return res.status(400).json({ error: err.message })
}
```

El **repo del profe** (la versión "buena") usa `instanceof`:

```javascript
// Versión del repo (más robusta, la que vamos a usar)
if (err instanceof AppError) {
    return res.status(err.statusCode).json({ ... })
}
```

**¿Por qué es mejor `instanceof`?**

1. **Funciona con herencia.** `err instanceof AppError` es `true` para `BadRequestError`, `NotFoundError`, etc. — todas las subclases. Con string match tendrías que escribir un if por cada subclase.
2. **No depende de un string mágico.** Si renombrás la clase y olvidás actualizar el `"BadRequestError"` literal en algún if, el bug es silencioso: el error pasa por todos los ifs sin matchear y cae al fallback 500. Con `instanceof` no pasa porque dependés del nombre real de la clase, no de un string.
3. **Lo idiomático en JavaScript.** Cuando lo veas en código profesional, vas a ver `instanceof`.

**Para el parcial:** respondé con cualquiera de las dos versiones, pero `instanceof` es lo que muestra el repo y es lo más idiomático.

### 7.4 Fallback para errores desconocidos

Si llegamos al tercer bloque del handler (el `return res.status(500)...`), es porque el error que se propagó **no** es una instancia de `AppError`. Significa una de dos cosas:

- **Un bug nuestro:** una excepción que no contemplamos (un `TypeError` por acceder a una propiedad de algo undefined, una división por cero, etc.).
- **Un error externo:** algo de Node, una librería, falla de I/O.

En ambos casos:
- **No exponemos el mensaje real al cliente** (`"Error interno del servidor"`). Detalles del stack o del mensaje pueden filtrar información sensible (rutas de archivos, queries de base de datos, nombres de variables internas).
- **Respondemos 500** porque es genuinamente un error del lado del servidor.
- **Generamos el timestamp en el momento** porque el error no es un `AppError` y no lo trae.

El detalle completo del error queda en los logs (que sí imprimió el `errorLogger` antes). Como dev, podés debuggear con eso.

### 7.5 Por qué este no llama `next()`

Porque es el final de la cadena. **Siempre responde al cliente.** Si fuera un caso muy raro que no respondiera, ahí sí podría llamar `next(err)` para que se encargue el handler default de Express, pero ese caso no debería pasar nunca con este código.

---

## 8. Refactor del controller: del `manejarError` al `next(error)` 🔴

Ahora bajamos los cambios al controller. Esto es lo que cierra el patrón.

### 8.1 Cómo era

```javascript
// Versión vieja
findById = async (req, res) => {
    try {
        const id = this.parsearId(req.params.id)
        const producto = this.productoService.obtenerPorId(id)
        return res.status(200).json({ status: "success", data: producto })
    } catch (error) {
        return this.manejarError(res, error)      // 👈 el controller resolvía el error
    }
}
```

Y el `manejarError` era una función gigante con if/else que decidía status code y armaba la response.

### 8.2 Cómo queda

```javascript
// Versión nueva
findById = async (req, res, next) => {       // 👈 ojo: ahora la firma incluye `next`
    try {
        const id = this.parsearId(req.params.id)
        const producto = this.productoService.obtenerPorId(id)
        return res.status(200).json({ status: "success", data: producto })
    } catch (error) {
        return next(error)                     // 👈 delega al middleware de errores
    }
}
```

**Cambios:**
1. La firma del handler ahora declara `next` como tercer parámetro.
2. El `catch` ya no llama a `manejarError`. Llama a `next(error)`, que dispara el viaje del error a través de la cadena de middlewares.
3. La función `manejarError` del controller **se borra**. Ya no existe.

El controller queda haciendo lo único que le corresponde: orquestar shape de la HTTP request, delegar al service para el caso de uso, devolver la response del camino feliz. El camino de error solo se delega.

### 8.3 El detalle del `next` en la firma 🟡

Cuando una función handler está en un controller, **`next` no aparece mágicamente**. Tiene que llegar desde la ruta. En `productoRoutes.js`:

```javascript
// routes/productoRoutes.js
const router = express.Router()
const productoController = new ProductoController()

router.route('/')
    .get((req, res, next) => productoController.findAll(req, res, next))   // 👈 next se pasa
    .post((req, res, next) => productoController.create(req, res, next))

router.route('/:id')
    .get((req, res, next) => productoController.findById(req, res, next))
    .put((req, res, next) => productoController.update(req, res, next))
    .delete((req, res, next) => productoController.delete(req, res, next))

export default router
```

Cada arrow function en la ruta recibe `(req, res, next)` (los tres que Express le inyecta) y los **reenvía** al método del controller. Si te olvidás de declarar `next` en el arrow function o de pasárselo al método, el `next` que tenés disponible en el controller va a ser `undefined` y al hacer `next(error)` vas a tener un `TypeError`.

Es un error clásico (ver sección 11). El síntoma: hacés `npm start`, pegás a un endpoint con un error, y la app revienta con `TypeError: next is not a function`. La traza apunta al `catch` del controller.

### 8.4 Lo que ya no hace el controller

| Antes | Ahora |
|---|---|
| Atrapaba el error con `try/catch`. | ✅ Sigue igual. |
| Decidía status code (`if instanceof NotFoundError → 404`, etc.). | ❌ Ya no — eso lo decide el error. |
| Armaba el body de error (`{ message: ... }`). | ❌ Ya no — eso lo decide el `errorHandler`. |
| Llamaba `res.status(...).json(...)` para el error. | ❌ Ya no — solo el `errorHandler` responde errores. |
| Llamaba a un helper `manejarError(...)`. | ❌ Ya no — `next(error)` y listo. |

> **Para el parcial, si te preguntan:**
> *¿Qué hace un controller cuando atrapa una excepción si el manejo de errores está centralizado en un middleware?*
> Solo delega: hace `next(error)` para que el error viaje por la cadena de middlewares hasta el primer error handler (4 parámetros). El controller no decide status code, no arma response de error, no loggea — todas esas responsabilidades viven en los middlewares de error. El controller mantiene únicamente la lógica del camino feliz.

---

## 9. Pipeline completo: orden de registro = orden de ejecución 🔴

Llegó el momento de pegar todo. Así queda `app.js`:

```javascript
// server/app.js
import express from "express"
import cors from "cors"
import dotenv from "dotenv"
import router from "./routes/router.js"
import { notFoundHandler } from "./middlewares/notFoundHandler.js"
import { errorLogger } from "./middlewares/errorLogger.js"
import { errorHandler } from "./middlewares/errorHandler.js"

dotenv.config()
const app = express()

// 1. Middlewares de "preparación" — corren en TODA request
app.use(express.json())          // parsea body JSON → req.body
app.use(cors())                   // headers de CORS

// 2. El router — matchea la URL con un handler del controller
app.use(router)

// 3. Si llegamos hasta acá, ninguna ruta matcheó
app.use(notFoundHandler)          // tira NotFoundError

// 4. Manejo de errores — solo se ejecutan si alguien llamó next(err)
app.use(errorLogger)              // loggea y pasa al siguiente
app.use(errorHandler)              // responde al cliente

export default app
```

### 9.1 Por qué este orden

**El orden de registro es el orden de ejecución.** Cada `app.use()` agrega un middleware al final de la cadena interna de Express. Cuando entra una request, Express recorre la cadena de arriba hacia abajo.

Tres reglas que necesitás para internalizar el orden:

**Regla 1: middlewares de preparación primero.** `express.json()` tiene que correr antes que el router, porque el router (y los controllers que llama) van a usar `req.body`, que es lo que `express.json()` parsea. Si `express.json()` corre después, `req.body` está vacío.

**Regla 2: el `notFoundHandler` va después del router.** Si una ruta matcheó, el handler del router corta la cadena (porque responde). Si llegamos al `notFoundHandler`, es porque ningún handler del router atrapó la request. Es el cinturón de seguridad de rutas.

**Regla 3: los error handlers siempre al final.** Express solo va a usarlos cuando alguien llame `next(err)`. Pero si llamás `next(err)` desde el router y los error handlers están **antes** del router, no los va a encontrar. Tienen que estar después.

### 9.2 Por qué `errorLogger` antes que `errorHandler` 🔴

Acá hay una decisión sensible que **vale como pregunta de parcial**:

```javascript
app.use(errorLogger)       // 1ro
app.use(errorHandler)      // 2do
```

Si invertís el orden:

```javascript
app.use(errorHandler)      // 1ro  ❌
app.use(errorLogger)       // 2do  ❌
```

**El logger nunca se ejecuta**, porque cuando viene un error, Express lo manda al primer error handler (que ahora es `errorHandler`). El `errorHandler` responde al cliente y **no llama `next()`**. La cadena muere ahí. El `errorLogger` nunca corre.

La consecuencia: **respondés bien al cliente pero perdés el log**. En producción es un desastre, porque cuando algo falle no vas a tener trazabilidad.

**Regla práctica:** entre múltiples error handlers, los que llaman `next(err)` (delegan al siguiente) van **antes** que los que terminan la cadena (responden al cliente).

### 9.3 El flujo visualizado

```
Request entrante  ─→  express.json()  ─→  cors()  ─→  router
                                                         │
                          ┌──────── matcheó ─────────────┤
                          ▼                              ▼ no matcheó
                       handler                       notFoundHandler
                          │                              │
                ┌─────────┴─────────┐                    │
                ▼                   ▼                    │
            res.json(...)        next(error)             │
                │                   │                    │
                ▼                   │  ┌─────────────────┘
            Response               │  │  next(new NotFoundError(...))
                                   │  │
                                   ▼  ▼
                              errorLogger ──── next(err)
                                                  │
                                                  ▼
                                            errorHandler ──── res.json(...)
                                                                   │
                                                                   ▼
                                                              Response
```

> **Para el parcial, si te preguntan:**
> *¿Por qué el orden de registro de los middlewares en Express importa?*
> Porque Express mantiene una cadena interna de middlewares y la recorre en el orden en que se registraron con `app.use()`. Cada middleware decide si responde o pasa al siguiente; los middlewares que dependen de algo que produjo un middleware anterior (como `req.body` parseado por `express.json()`) tienen que ir después. En el caso de los error handlers, el orden también determina qué handler se ejecuta primero cuando se llama `next(err)`.

---

## 10. Demo end-to-end: el flujo completo en acción

Levantamos el servidor (`npm start`) y vemos qué pasa en tres escenarios.

### Caso 1: paginación inválida

Request: `GET /productos?page=0&limit=10`

**Qué pasa internamente:**

1. La request entra, pasa `express.json()` (no había body) y `cors()`.
2. El router matchea `GET /productos` con `productoController.findAll`.
3. `findAll` llama a `extraerPaginacion(req.query)` que valida que `page` sea un entero positivo.
4. Como `page=0`, se ejecuta `validarEnteroPositivo(0, "page")` que tira `new BadRequestError("El parámetro page debe ser un entero positivo")`.
5. El `try/catch` del controller atrapa el error.
6. `catch (error) { return next(error) }` despacha el error a la cadena de middlewares de error.
7. Express ve que hay un error y busca el primer middleware con 4 params. **Salta** `notFoundHandler` (3 params).
8. Llega a `errorLogger`. Loggea por consola un objeto estructurado con el método, path, name, message y stack. Llama `next(err)`.
9. Llega a `errorHandler`. `err instanceof AppError` es `true`. Responde con status 400 y body:
   ```json
   { "status": "fail", "message": "El parámetro page debe ser un entero positivo", "timestamp": "2026-04-26T..." }
   ```

**Lo que ve el cliente:** un 400 con JSON consistente.
**Lo que ve el dev en consola:** el log con el stack trace.

### Caso 2: ruta inexistente

Request: `GET /servicios`

**Qué pasa internamente:**

1. La request entra, pasa `express.json()` y `cors()`.
2. El router no matchea ninguna ruta (no hay `/servicios` registrado).
3. El router llama `next()` (sin error) — la request sigue.
4. Llega a `notFoundHandler`. Llama `next(new NotFoundError("Ruta /servicios no encontrada"))`.
5. Express ve que hay error, busca el primer middleware con 4 params.
6. Llega a `errorLogger`. Loggea. Llama `next(err)`.
7. Llega a `errorHandler`. `err instanceof AppError` es `true` (porque `NotFoundError extends AppError`). Responde 404 con JSON.

**Lo que ve el cliente:** un 404 con JSON consistente (mismo formato que el caso 1, solo que con status 404 y otro mensaje).

### Caso 3: error desconocido (no es `AppError`)

Suponé que en algún lugar tiraste un error sin tipar — por ejemplo, una llamada a `JSON.parse("texto inválido")` que tira un `SyntaxError`.

**Qué pasa internamente:**

1-7 igual que antes hasta llegar a `errorHandler`.
8. `err instanceof AppError` es **`false`** (es un `SyntaxError`).
9. Cae al fallback: 500 con `"Error interno del servidor"` (sin filtrar el mensaje real).

**Lo que ve el cliente:** un 500 genérico, sin información sensible.
**Lo que ve el dev:** el stack completo del `SyntaxError` en los logs, suficiente para debuggear.

---

## 11. Errores clásicos a evitar ⚠️

Cinco trampas comunes que te van a pasar al implementar esto si no las tenés en mente.

### 11.1 Olvidarse del `next(err)` al final del `errorLogger`

```javascript
// ❌ Mal
export function errorLogger(err, req, res, next) {
    console.error({ ... })
    // 👈 falta next(err)
}
```

**Síntoma:** la app no se cuelga al arrancar, pero cuando viene un error, la request se queda esperando indefinidamente. Postman muestra "Sending..." para siempre.

**Causa:** el `errorLogger` ni responde ni delega. La cadena de middlewares muere ahí y el cliente nunca recibe respuesta.

**Solución:** siempre que un error handler no responda al cliente (porque su rol es solo loggear, monitorear, etc.), tiene que llamar `next(err)` al final para pasarle el error al próximo handler.

### 11.2 Olvidarse de pasar `next` desde la ruta al controller

```javascript
// ❌ Mal — falta declarar next y pasarlo
router.route('/:id').get((req, res) => productoController.findById(req, res))
```

```javascript
// ✅ Bien
router.route('/:id').get((req, res, next) => productoController.findById(req, res, next))
```

**Síntoma:** todo anda bien hasta que algún endpoint tira un error. Ahí explota con `TypeError: next is not a function` y el stack apunta al `catch` del controller.

**Causa:** Express inyecta `next` en el arrow function de la ruta, pero si no lo declarás y reenviás, el método del controller lo recibe como `undefined`. Al llamarlo, revienta.

**Solución:** declarar los tres parámetros en cada ruta y reenviarlos al método del controller.

### 11.3 Invertir el orden de `errorLogger` y `errorHandler`

```javascript
// ❌ Mal — el logger nunca se ejecuta
app.use(errorHandler)
app.use(errorLogger)
```

**Síntoma:** las respuestas al cliente están bien, pero no aparece nada en consola cuando hay un error.

**Causa:** `errorHandler` responde y muere la cadena. `errorLogger` nunca se ejecuta.

**Solución:** los error handlers que delegan (`next(err)` al final) van antes que los que responden.

### 11.4 Olvidarse de declarar el cuarto parámetro

```javascript
// ❌ Express NO lo trata como error handler — son solo 3 params
app.use((err, req, res) => res.status(500).json({ message: err.message }))
```

**Síntoma:** los errores nunca llegan a este middleware. Caen al manejador default de Express y respondés HTML feo o nada.

**Causa:** Express identifica error handlers por la cantidad de parámetros. Si declarás solo 3, lo trata como middleware normal.

**Solución:** siempre los 4 parámetros declarados, incluso si no usás `next`:
```javascript
app.use((err, req, res, next) => res.status(500).json({ message: err.message }))
```

### 11.5 Confundir `next()` con `next(err)`

```javascript
try {
    // ...
} catch (error) {
    return next()       // ❌ pasa al siguiente middleware NORMAL, no a un error handler
}
```

**Síntoma:** los errores no llegan a tu sistema de manejo de errores. La request termina en algún lugar inesperado.

**Causa:** `next()` sin argumentos sigue al próximo middleware **normal** (3 params). `next(err)` con argumento salta a los error handlers (4 params).

**Solución:** dentro de un `catch`, siempre `next(error)` con el error como argumento.

---

## 12. Spoiler: autenticación y orquestación entre recursos 🟡

Sobre el final de la clase, un compañero (Pablo) preguntó algo que es útil aclarar antes de que llegue formalmente la clase de autenticación.

### 12.1 La pregunta

> *"Si quiero que el DELETE de un producto solo lo pueda hacer un usuario con ciertos privilegios, ¿desde el `ProductoController` llamo al `UsuarioController`, o eso se hace a nivel service (`ProductoService` llama a `UsuarioService`)?"*

La respuesta tiene dos partes: **dónde NO va** la orquestación entre recursos, y **cómo se implementa** en una arquitectura real.

### 12.2 Dónde NO va la orquestación 🔴

**Los controllers no orquestan entre recursos.**

El `ProductoController` no conoce al `UsuarioController` ni al `UsuarioService`. Su responsabilidad es:
1. Recibir una request HTTP relacionada a productos.
2. Parsear inputs (path params, query, body).
3. Delegar al `ProductoService`.
4. Devolver una response (camino feliz) o delegar el error (camino de error).

Punto.

**¿Dónde va la orquestación entre recursos?** En la **capa de service**. Si una operación de producto necesita verificar algo de un usuario, el `ProductoService` recibe los datos necesarios y, si hace falta, llama al `UsuarioService`:

```javascript
// ProductoService — orquestación legítima entre servicios
eliminar(id, datosUsuario) {
    const usuario = this.usuarioService.obtenerPorDatos(datosUsuario)
    if (!usuario.tienePermiso("eliminar_productos")) {
        throw new ForbiddenError("Usuario sin permiso para eliminar")
    }
    // ...continuar con la baja lógica del producto
}
```

Esto respeta la **regla de oro de la arquitectura por capas** (visto en semana 4): las capas inferiores no orquestan entre recursos; los Services sí.

### 12.3 Middleware de autenticación: el otro enfoque

Hay un patrón complementario que también va a aparecer en la clase de autenticación: **un middleware de autenticación que corre antes del router**.

```javascript
// app.js (versión futura, ilustrativa)
app.use(express.json())
app.use(cors())
app.use(authMiddleware)      // 👈 corre antes del router
app.use(router)
app.use(notFoundHandler)
app.use(errorLogger)
app.use(errorHandler)
```

`authMiddleware` revisa que el header `Authorization` tenga un token válido. Si no, llama `next(new UnauthorizedError(...))` y la request muere antes de tocar ningún controller. Si sí, decodifica los datos del usuario, los pega en `req.user` o similar, y llama `next()`.

**Ventaja:** los controllers no saben nada de autenticación — el usuario ya está validado cuando llegan. Si una ruta no necesita auth, se monta antes del middleware. Si la app entera necesita auth, se monta antes del router.

**Esto NO es responsabilidad del manejo de errores de esta clase.** Es un middleware aparte. Pero usa exactamente el mismo mecanismo: si la auth falla, se hace `next(err)` con un error tipado, que después es atrapado por el `errorHandler` y traducido a 401/403.

### 12.4 Para el TP

Cuando llegue la entrega 2 del TP (Sweet Medical, semana 9), vas a tener que decidir dónde poner las validaciones de permisos:

- **Si una operación requiere un usuario autenticado pero no permisos especiales** → middleware de autenticación general.
- **Si una operación requiere permisos específicos del usuario** → validación dentro del service correspondiente.
- **Nunca:** validaciones de permisos dentro del controller, ni controllers llamando a otros controllers.

> **Para el parcial, si te preguntan:**
> *¿En qué capa va la lógica de verificar permisos para una operación entre recursos?*
> En la capa de service. Los controllers no orquestan entre recursos; cada controller habla solo con su service. Si una operación de un recurso requiere consultar otro (por ejemplo, verificar permisos del usuario para una acción sobre un producto), esa orquestación vive en el service correspondiente, que puede llamar al service del otro recurso.

---

## 13. Notas de precisión

Dos detalles técnicos que vale la pena tener internalizados.

### 13.1 Express 5 y la propagación de errores async ⚠️

En **Express 4**, si una función handler era `async` y tiraba una excepción **dentro de un `await`**, esa excepción **no** se propagaba automáticamente al sistema de error handling. Había que envolver todo en `try/catch` o usar una librería como `express-async-errors`.

En **Express 5** (que es la versión que usás vos), esto cambió: **las excepciones de funciones async se propagan automáticamente al `next(err)`**. Ya no es necesario el `try/catch` para que funcione.

**¿Entonces por qué el repo igual usa `try/catch`?**

Tres razones:

1. **Costumbre / compatibilidad mental.** El patrón `try/catch + next(err)` se ve igual en Express 4 y 5. Lo aprendiste así.
2. **Sintaxis explícita.** Cualquiera que lea el código entiende qué pasa con los errores sin tener que recordar de qué versión de Express depende.
3. **No es incorrecto.** Funciona igual. La redundancia no rompe nada.

**Conclusión:** está bien dejar `try/catch` aunque sea redundante. Si en algún momento querés sacarlo en una función async de Express 5, técnicamente podés.

```javascript
// Express 5 — esto también funciona (sin try/catch explícito)
findById = async (req, res, next) => {
    const id = this.parsearId(req.params.id)
    const producto = await this.productoService.obtenerPorId(id)    // si tira, Express lo agarra
    return res.status(200).json({ status: "success", data: producto })
}
```

Para el parcial, **respondé con `try/catch` explícito**, que es lo que muestra el repo y lo que el profe enseñó.

### 13.2 Las slides difieren del repo (ya lo cubrimos)

Solo para recordarlo: si comparás los slides del PDF con el código del repo, vas a ver dos diferencias.

| Aspecto | Slides | Repo (lo bueno) |
|---|---|---|
| Detección de tipo | `err.name === 'ValidationError'` | `err instanceof AppError` |
| `name` de la subclase | hardcodeado por subclase | automático con `this.constructor.name` |
| Status code | hardcodeado en el handler | encapsulado en cada subclase |

**El repo es la versión "correcta" para estudiar.** Las slides muestran una versión simplificada pedagógicamente. Para el parcial, podés responder con cualquiera de las dos versiones — pero entendé las dos.

---

## 14. Conexión con el TP

- **TP1 (ya entregado):** no requería este patrón. El healthcheck no tira errores.
- **TP2 (entrega 26/05, semana 9):** acá entra fuerte. Sweet Medical va a tener varios endpoints que pueden fallar (paciente no encontrado, turno no disponible, conflicto de horario, datos inválidos). El patrón de esta clase es exactamente lo que se espera implementar:
  - Jerarquía `AppError` + subclases.
  - Tres middlewares de errores en `app.js`.
  - Controllers que solo hacen `try/catch + next(error)`.
  - Status codes correctos según el tipo de error.
  - Respuestas JSON consistentes.

**Recomendación operativa:** copiá `errors/AppError.js`, `middlewares/notFoundHandler.js`, `middlewares/errorLogger.js`, `middlewares/errorHandler.js` del MegaSuper a tu repo del TP2 desde el primer commit. Es código que va a aplicar igual y te evita reescribirlo. Lo que va a cambiar es qué subclases de error usás según los casos del Sweet Medical.

---

## Checkpoint

Antes de cerrar, verificá que podés responder estas preguntas:

1. ¿Cuál es la diferencia entre un middleware normal y un error handler en Express?
2. ¿Qué pasa cuando se llama `next()` sin argumentos? ¿Y `next(err)` con un argumento?
3. ¿Por qué el `errorLogger` tiene que llamar `next(err)` al final pero el `errorHandler` no?
4. ¿Qué diferencia hay entre baja lógica y baja física? ¿Cuándo conviene cada una?
5. ¿Qué hace `this.name = this.constructor.name` dentro del constructor de `AppError`? ¿Por qué se usa?
6. ¿Por qué encapsular el `statusCode` dentro de cada subclase de error es mejor que decidirlo con un if/else en el handler?
7. ¿Qué problema resuelve el `notFoundHandler`? ¿Qué pasa si lo sacás?
8. ¿Qué diferencia hay entre `status: "fail"` y `status: "error"` en la response? ¿Cuándo se usa cada uno?
9. Si invertís el orden de `errorLogger` y `errorHandler` en `app.js`, ¿qué deja de funcionar y por qué?
10. ¿En qué capa va la verificación de permisos de usuario para una operación sobre un producto? ¿Por qué no en el controller?
11. ¿Por qué dentro de un middleware de Express conviene usar `next(err)` en lugar de `throw`?
12. Si una función `async` de Express 5 tira un error sin estar envuelta en `try/catch`, ¿llega al sistema de error handling? ¿Y en Express 4?

> Las respuestas en formato examen van a estar en `complemento-semana5-practica.md` cuando lo generemos.

---

**FIN DEL APUNTE MAESTRO — SEMANA 5 PRÁCTICA**
