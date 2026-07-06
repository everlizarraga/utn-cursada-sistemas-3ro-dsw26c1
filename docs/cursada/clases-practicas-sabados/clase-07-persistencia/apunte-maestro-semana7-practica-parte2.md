# Apunte Maestro — Semana 7 Práctica (Sábado 16/05/2026) — Parte 2

## CRUD con Mongoose, Soft Delete, Paginación y Manejo de Errores

---

### Sobre este documento

**Qué cubre esta Parte 2:**
- Los métodos CRUD que Mongoose le da "gratis" al Repository (`find`, `findById`, `save`, `findByIdAndUpdate`, `findByIdAndDelete`).
- El truco crítico del `new: true` en update.
- Filtros con operadores de Mongo (`$gt`, `$lt`, `$in`, etc.).
- **Soft delete** — qué es, por qué casi siempre se prefiere al borrado físico, cómo se implementa.
- **Paginación** con `skip` + `limit` — y la discusión sobre dónde debe vivir esa lógica.
- La capa **Service** — DTOs, validaciones de negocio, lanzamiento de errores tipados.
- **Errores tipados** con jerarquía (`AppError`, `NotFoundError`, `ValidationError`, `ConflictError`).
- **Middleware global de errores** y comportamiento distinto entre dev y prod.
- La capa **Controller** — el orquestador delgado con `next(error)`.

**De dónde venís:** En la Parte 1 viste cómo conectar Mongo, definir un schema, conectar la clase de dominio con `loadClass`, y exportar el modelo de Mongoose. Ahora ese modelo entra en juego — es lo que el Repository usa para hablar con la base.

**Qué viene después:** Parte 3 cubre referencias entre colecciones (`ref`), `populate`, lógica de dominio sobre objetos cargados, agregaciones (`aggregate`, `$group`, `$lookup`) y mención de transacciones.

---

## Panorama de la Parte 2

Vamos a ir de adentro hacia afuera:

```
Cliente (Postman) → Controller → Service → Repository → Mongoose → MongoDB
                       ↑          ↑           ↑
                    Parte 2     Parte 2     Parte 2 (núcleo)
                  Lo más fino  Lo medular   Aquí está la magia
```

El Repository es donde realmente vas a usar Mongoose. Las otras capas (Service y Controller) son las mismas que ya conocés de semana 4, ahora orquestadas alrededor del Repository.

Recordá del flujo general (visto desde semana 4):
- **Controller** → recibe el HTTP request, llama al service, devuelve la response.
- **Service** → la lógica de negocio. Decide qué validar, qué errores lanzar, qué transformar.
- **Repository** → habla con la base. Es lo único que conoce Mongoose.

---

## 1. La capa Repository con Mongoose 🔴

El Repository se vuelve **drásticamente más simple** con Mongoose. La mayoría de los métodos son de una sola línea, porque Mongoose ya implementa el CRUD.

### Estructura base

```js
import { AlojamientoModel } from "../../schemas/alojamientoSchema.js";

export class AlojamientoRepository {
    constructor() {
        // Recordá de la Parte 1: AlojamientoModel viene de mongoose.model('Alojamiento', schema)
        // Es lo que provee todos los métodos de DB.
        this.model = AlojamientoModel;
    }

    // ...métodos
}
```

> **Nota lateral:** El profe lo hizo con `new` del modelo directo en el constructor por didáctica. Hubo una pregunta en clase sobre si convenía **inyectarlo por constructor** (en vez de importarlo y asignarlo). La respuesta fue: sí, en general es mejor inyección de dependencias para que la clase no dependa de un import fijo, pero para el alcance del TP lo dejamos así. Si en el TP querés ser más prolijo, podés pasar el modelo por constructor.

### Métodos básicos del repo

#### `findAll()` — traer todos

```js
async findAll() {
    return await this.model.find({eliminado: false});
}
```

- `find()` con un objeto vacío `{}` te trae **todos** los documentos.
- Pasarle un objeto con criterios filtra (acá filtramos por `eliminado: false`, lo vemos en sección 4).
- Devuelve una Promise que resuelve a un **array** de documentos.
- Si la colección está vacía, devuelve `[]`, no `null`.

#### `findOne(filtro)` — traer uno por algún criterio

```js
async findByName(nombre) {
    return await this.model.findOne({ nombre });
}
```

- `findOne()` devuelve el **primer** documento que matchea, o `null` si no encuentra.
- Útil cuando buscás por un campo único que no es `_id` (un nombre, un email, etc.).
- Si hay más de un match, te devuelve el primero (orden no garantizado).

#### `findById(id)` — traer uno por su `_id` 🔴

```js
async findById(id) {
    return await this.model.findById(id);
}
```

- Es un atajo de Mongoose para `findOne({ _id: id })`.
- Le pasás el id como string — Mongoose lo convierte a `ObjectId` internamente.
- Devuelve el documento o `null`.

#### `save(objeto)` — crear nuevo

```js
async save(alojamiento) {
    // Mongoose construye un documento a partir del objeto plano (o de la instancia de la clase de dominio).
    const nuevoAlojamiento = new this.model(alojamiento);
    // .save() lo persiste en Mongo y devuelve el documento guardado (ya con _id, timestamps, etc.).
    return await nuevoAlojamiento.save();
}
```

Cómo funciona:
1. `new this.model(alojamiento)` crea una **instancia del modelo de Mongoose** (no es lo mismo que un documento ya guardado).
2. `.save()` lo persiste en Mongo, dispara las validaciones del schema, y devuelve el documento ya con `_id`, `createdAt`, `updatedAt`.

#### `update(id, modificaciones)` — actualizar 🔴

```js
async update(id, alojamientoModificado) {
    return await this.model.findByIdAndUpdate(
        id,
        alojamientoModificado,
        { new: true }   // ← CRÍTICO
    );
}
```

`findByIdAndUpdate` es la combinación de buscar + actualizar en una sola operación atómica de Mongoose. Pero **ojo con `new: true`**:

- **Por default**, `findByIdAndUpdate` te devuelve el documento **viejo** (cómo estaba antes del update).
- **Con `new: true`**, te devuelve el documento **actualizado** (cómo quedó después).

En el 99% de los casos querés el nuevo (por eso casi siempre va `new: true`). Si te olvidás, el código compila y corre — pero te trae el doc viejo y eso confunde mucho cuando hacés pruebas.

> **Para el parcial, si te preguntan:**
>
> *¿Qué hace `new: true` en `findByIdAndUpdate` de Mongoose?*
>
> Por defecto, `findByIdAndUpdate` retorna el documento como estaba **antes** de aplicar la actualización. La opción `{ new: true }` le indica a Mongoose que retorne el documento **después** de la actualización, es decir, ya con los cambios aplicados. Es la opción que se necesita en la mayoría de los casos.

#### `delete(id)` — borrar físicamente

```js
async delete(id) {
    return await this.model.findByIdAndDelete(id);
}
```

- Borra el documento de la base **físicamente**. Adiós para siempre.
- Devuelve el documento que borró (útil para confirmaciones), o `null` si no existía.
- En general **no se usa** — preferimos borrado lógico (sección 5). Acá lo dejamos por completitud y para casos donde realmente se quiere borrar.

#### `countDocuments(filtro)` — contar

```js
async count() {
    return this.model.countDocuments();
}
```

- Cuenta cuántos documentos hay (con filtro opcional).
- Útil para paginación, estadísticas, dashboards.

### Tabla rápida — métodos esenciales del modelo

| Método de Mongoose | Qué hace | Devuelve |
|---|---|---|
| `find(filtro)` | Trae todos los que matcheen | Array (vacío si no hay) |
| `findOne(filtro)` | Trae el primero que matchee | Documento o `null` |
| `findById(id)` | Trae uno por su `_id` | Documento o `null` |
| `new Model(data).save()` | Crea y persiste | Documento guardado |
| `findByIdAndUpdate(id, datos, opts)` | Busca y actualiza | Documento (viejo o nuevo según `new: true`) |
| `findByIdAndDelete(id)` | Busca y borra | Documento borrado o `null` |
| `countDocuments(filtro)` | Cuenta | Número |

---

## 2. Filtros con operadores de Mongo 🔴

Hasta acá los filtros eran simples (`{ nombre: "Hotel Cristal" }` — igualdad exacta). Pero Mongo provee **operadores** para hacer queries más expresivas. Se usan dentro del objeto de filtro, con la sintaxis `{ campo: { $operador: valor } }`.

### Operadores de comparación

| Operador | Significado | Ejemplo |
|---|---|---|
| `$eq` | Igual a (explícito) | `{ edad: { $eq: 25 } }` (equivalente a `{ edad: 25 }`) |
| `$ne` | Distinto de | `{ edad: { $ne: 18 } }` |
| `$gt` | Mayor que | `{ edad: { $gt: 18 } }` |
| `$gte` | Mayor o igual que | `{ edad: { $gte: 18 } }` |
| `$lt` | Menor que | `{ edad: { $lt: 65 } }` |
| `$lte` | Menor o igual que | `{ edad: { $lte: 30 } }` |
| `$in` | Está en una lista | `{ pais: { $in: ["AR", "BR", "UY"] } }` |
| `$nin` | NO está en una lista | `{ pais: { $nin: ["US", "UK"] } }` |
| `$exists` | El campo existe (o no) | `{ email: { $exists: true } }` |
| `$type` | Por tipo BSON | `{ edad: { $type: "int" } }` |
| `$regex` | Por expresión regular | `{ nombre: { $regex: "^Lu", $options: "i" } }` |

### Operadores lógicos

| Operador | Significado | Ejemplo |
|---|---|---|
| `$and` | AND explícito | `{ $and: [ { edad: { $gte: 18 } }, { pais: "AR" } ] }` |
| `$or` | OR | `{ $or: [ { edad: { $lt: 18 } }, { pais: "AR" } ] }` |

> **Tip:** El AND es implícito si simplemente listás varios campos en el objeto de filtro. `{ edad: { $gte: 18 }, pais: "AR" }` ya es un AND. El `$and` explícito solo hace falta cuando tenés que combinar varios criterios sobre el **mismo campo**.

### Ejemplos del repo del ejercicio

```js
// Buscar alojamientos cuyo precio por noche sea MAYOR a minPrice
async findByMinPrice(minPrice) {
    return await this.model.find({
        precioPorNoche: { $gt: minPrice }
    });
}

// Buscar alojamientos cuyo precio por noche esté ENTRE min y max
async findByPriceRange(min, max) {
    return await this.model.find({
        precioPorNoche: { $gt: min, $lt: max }
    });
}
```

Cuando combinás dos operadores sobre el mismo campo (como `$gt` y `$lt` en el rango), no hace falta `$and` — Mongo lo entiende.

### Otros operadores útiles para queries

```js
// Ordenar por edad descendente y limitar a 5 resultados
this.model.find().sort({ edad: -1 }).limit(5);

// El sort recibe: 1 (ascendente) o -1 (descendente)
this.model.find().sort({ createdAt: -1 });  // los más nuevos primero
```

---

## 3. Soft delete — borrado lógico 🔴

### El concepto

**Borrado físico** = el documento se va de la base. Para siempre. No hay vuelta atrás.

**Borrado lógico (soft delete)** = marcás el documento como "eliminado" con un flag, pero **sigue en la base**. En las consultas habituales lo filtrás como si no existiera, pero queda disponible para auditoría, recuperación, reportes.

### Por qué casi siempre se prefiere soft delete

- **Auditoría:** muchas empresas/regulaciones exigen no perder datos.
- **Recuperación:** si un usuario borra algo por error, lo podés "des-borrar".
- **Trazabilidad:** tracking histórico de qué se borró y cuándo.
- **Integridad referencial:** si otra entidad apuntaba al documento, no queda "huérfana".

> **Para el TP de Sweet Medical:** seguramente vas a querer soft delete para turnos cancelados (el médico podría querer ver el historial de cancelaciones), disponibilidades modificadas, etc. Pensá esto cuando modeles.

### Cómo se implementa

**Paso 1 — agregar el campo en el schema:**

```js
// schemas/alojamientoSchema.js
const alojamientoSchema = new mongoose.Schema({
    nombre: { type: String, required: true, trim: true },
    precioPorNoche: { type: Number, required: true, min: 0 },
    eliminado: {                  // ← campo nuevo
        type: Boolean,
        default: false            // ← cuando creás uno nuevo, queda en false
    }
}, {
    timestamps: true,
    collection: 'alojamientos'
});
```

**Paso 2 — método específico en el repo para "soft-eliminar":**

```js
async softDelete(id) {
    return await this.model.findByIdAndUpdate(
        id,
        { eliminado: true },     // marcamos el flag
        { new: true }            // devuelve el doc actualizado
    );
}
```

**Paso 3 — filtrar los eliminados en las consultas:**

```js
async findAll() {
    return await this.model.find({ eliminado: false });  // solo los activos
}
```

Eso es todo. Tres lugares (schema, método, filtro) y tenés borrado lógico.

### ⚠️ Cuidado con documentos viejos

Esto es importante y se relaciona con la flexibilidad de Mongo: **si tenías documentos creados antes de agregar el campo `eliminado`, esos documentos NO tienen el campo**.

Cuando hacés `find({ eliminado: false })`:
- Documentos creados después: aparecen (tienen `eliminado: false` por el default).
- Documentos creados antes: **NO aparecen**, porque el filtro `eliminado: false` no matchea documentos donde el campo no existe.

Esto el profe lo mostró en clase con un ejemplo en Postman: tenía 7 alojamientos en la base, pero el `findAll` con el filtro le devolvía 6. Uno era de antes de agregar el campo.

**Soluciones posibles:**
- Actualizar manualmente los documentos viejos con `{ eliminado: false }`.
- Usar `$ne: true` en el filtro: `find({ eliminado: { $ne: true } })` — matchea documentos donde el campo es `false` o donde el campo no existe.

Es un recordatorio de que **la flexibilidad de Mongo es un arma de doble filo**: te deja agregar campos sin migrar, pero entonces tenés que manejar la heterogeneidad vos.

> **Para el parcial, si te preguntan:**
>
> *¿Qué es el borrado lógico y por qué se prefiere al borrado físico?*
>
> El borrado lógico (soft delete) marca un documento como eliminado mediante un flag (típicamente un campo booleano `eliminado`), pero el documento sigue persistido en la base. Las consultas habituales filtran por ese flag para no mostrarlo. Se prefiere al borrado físico porque permite auditoría histórica, recuperación de datos borrados por error, mantiene integridad referencial con otras entidades, y trazabilidad.

---

## 4. Paginación 🔴

Cuando tu colección crece, traer todos los documentos en cada query no escala. Pensalo: si Airbnb tuviera que devolver todos sus 23 mil millones de alojamientos cada vez que abrís la app, sería inviable. **Paginación** = traer los datos de a "páginas" (chunks de N elementos).

### `skip` y `limit` — las dos primitivas

Mongoose te da dos métodos encadenables sobre `find()`:

- **`skip(n)`** — saltea los primeros N documentos.
- **`limit(n)`** — devuelve como máximo N documentos.

Combinándolos podés ir a "página X de Y resultados por página".

Ejemplo: querés la página 2 con 5 resultados por página.
- Página 1: del 1 al 5 → `skip(0).limit(5)`
- Página 2: del 6 al 10 → `skip(5).limit(5)`
- Página 3: del 11 al 15 → `skip(10).limit(5)`

Fórmula: `skip = (página - 1) × limit`.

### Implementación completa en el repo

```js
async findAllPaginated(page = 1, limit = 5) {
    // 1) Calcular cuántos documentos saltear
    const skip = (page - 1) * limit;

    // 2) Traer los documentos de esta página, usando skip y limit DE MONGO
    const alojamientos = await this.model
        .find()                  // (acá podríamos filtrar también: .find({ eliminado: false }))
        .skip(skip)
        .limit(limit);

    // 3) Contar el total (para calcular total de páginas)
    const total = await this.model.countDocuments();

    // 4) Devolver los datos + metadatos de paginación
    return {
        alojamientos,
        total,
        page,
        // Si tenés 23 docs con páginas de 5, necesitás 5 páginas: techo(23/5) = 5
        totalPages: Math.ceil(total / limit)
    };
}
```

### ¿Dónde va la lógica de paginación: repo o service? 🟡

Esta es una discusión que apareció en clase. Hay matices:

**Paginación pura (sin lógica adicional) → en el repo.**
- Si solo es "dame de a N", el repo es el lugar correcto.
- Porque la paginación se resuelve en la base con `skip`/`limit`, ni siquiera trae todos los documentos a memoria.
- El service no debería conocer detalles de cómo Mongo pagina.

**Paginación con lógica de negocio → en el service.**
- Ejemplo: en una app tipo Spotify, los suscriptores premium ven más resultados que los gratuitos. Esa decisión es de negocio, va en el service.
- Pero la **mecánica** de paginar sigue en el repo.

### ⚠️ Anti-patrón: NUNCA hagas `find()` y paginás en memoria

Tentación común: usar `findAll()` (que trae todo) y después hacer `.slice(skip, skip+limit)` en JavaScript.

**No lo hagas.** Razones:
- Traés TODOS los documentos a memoria de Node aunque solo necesites 5.
- En una base de 10 millones de documentos, Node se cae antes de poder paginar.
- Mongoose con `skip`/`limit` empuja la paginación a Mongo, que lo resuelve eficientemente con índices y algoritmos optimizados.

> Como dijo el profe en clase: "Imagínense la base de Airbnb, 23 mil millones de alojamientos. Si hacen `findAll` y paginan en memoria, eso es muy ineficiente. Le decimos a Mongo: de esos 23 mil millones, dame estos 5 — y eso funciona muchísimo mejor".

### Validaciones de query params — en el controller

Para el paginado, el cliente manda `page` y `limit` por query string (`?page=2&limit=5`). Estos son datos sin sanitizar — podrían venir negativos, vacíos, no numéricos, etc.

**Validación de query params es la única lógica que sí puede ir en el controller** (no en el service ni en el repo). Ejemplos:
- Que `page` no sea negativa.
- Que `limit` no sea mayor a un máximo razonable (ej: 100).
- Que ambos sean números válidos.

En el controller:

```js
async findAllPaginated(req, res, next) {
    try {
        const page = Number(req.query.page) || 1;       // default 1 si no viene
        const limit = Number(req.query.limit) || 5;     // default 5

        // Acá podrías validar: if (page < 1) throw new ValidationError(...);

        const resultado = await this.alojamientoService.findAllPaginated(page, limit);
        res.json(resultado);
    } catch(error) {
        next(error);
    }
}
```

> **Para el parcial, si te preguntan:**
>
> *¿Por qué la lógica de paginado debería resolverse en la base (con `skip`/`limit`) y no en memoria?*
>
> Porque resolver la paginación en memoria (traer todos los documentos y filtrar en JavaScript) obliga a cargar la colección completa en RAM, lo que es inviable con colecciones grandes. Usando `skip` y `limit` de Mongoose/Mongo, la paginación se resuelve directamente en el motor de la base, que la optimiza con índices y no carga datos innecesarios. La diferencia es entre traer 10 documentos o traer 10 millones para devolver 10.

---

## 5. La capa Service — orquestación, DTOs y validaciones 🔴

El Repository se encarga de hablar con la base. El **Service** se encarga de la **lógica de negocio**: qué validar, qué errores lanzar, qué transformar antes de devolver al controller.

### Estructura general del service

```js
import { Alojamiento } from "../models/entities/alojamiento.js";
import { ValidationError, NotFoundError, ConflictError } from "../error/appError.js";

export class AlojamientoService {
    constructor(alojamientoRepository) {
        this.alojamientoRepository = alojamientoRepository;
    }

    // toDTO, findAll, create, findById, update, delete, etc.
}
```

> **Ojo, bug del repo:** En el repo del ejercicio, este archivo `alojamientoService.js` usa `ValidationError`, `NotFoundError` y `ConflictError` pero **falta el import** al inicio. Por eso si lo corrés tal cual y se dispara cualquier validación, te explota con un `ReferenceError`. La forma correcta es la que ves arriba — asegurate de tener ese import. El service de Reserva sí lo tiene bien.

### El método `toDTO` — qué se devuelve al exterior

**DTO** = Data Transfer Object. Es un objeto plano (sin métodos) que vos diseñás para el formato de respuesta. Permite **desacoplar la representación interna de los datos** de lo que exponés a los clientes.

```js
toDTO(alojamiento) {
    return {
        id: alojamiento.id || alojamiento._id,   // mongoose pone _id, lo mostramos como id
        nombre: alojamiento.nombre,
        // precioPorNoche: alojamiento.precioPorNoche,   // ejemplo: podrías no mostrarlo
    };
}
```

¿Para qué sirve esto?
- **Ocultar campos sensibles** (passwords, datos internos).
- **Renombrar campos** (`_id` → `id`).
- **Combinar o transformar** datos antes de mandarlos.
- **No mostrar metadatos** que Mongoose agregó (timestamps, `__v`).

En la clase el profe enseñó esto omitiendo el `precioPorNoche` del DTO de `findAll` como ejemplo. Dijo: "podría querer mostrar solo el nombre en la lista, y dejar el precio para cuando se pida el detalle".

### El flujo `create` — validaciones + creación + DTO

```js
async create(data) {
    const { nombre, precioPorNoche } = data;

    // 1) Validación: campos obligatorios
    if (!nombre || !precioPorNoche) {
        throw new ValidationError('Nombre y precioPorNoche son requeridos');
    }

    // 2) Validación: unicidad (no duplicar nombre)
    const existente = await this.alojamientoRepository.findByName(nombre);
    if (existente) {
        throw new ConflictError(`Ya existe un alojamiento con el nombre ${nombre}`);
    }

    // 3) Crear instancia de la clase de dominio
    const nuevo = new Alojamiento(nombre, precioPorNoche);

    // 4) Guardar en la base
    const guardado = await this.alojamientoRepository.save(nuevo);

    // 5) Mapear a DTO de salida
    return this.toDTO(guardado);
}
```

Observaciones:
- **Las validaciones del schema (`required`, `min`, `validator`) también corren** cuando se guarda. Las validaciones del service son un nivel adicional, generalmente para reglas de negocio que el schema no expresa (como "el nombre no debe duplicarse").
- **El `new Alojamiento(...)` SÍ se usa acá** porque estamos creando algo nuevo que aún no está en la DB. Recordá la regla de la Parte 1: nunca uses `new` con lo que viene del repo.
- **Lanzar errores tipados** en vez de devolver `null` o flags — limpia el código del controller (sección 7).

### El flujo `findById` — buscar + manejar el no-encontrado

```js
async findById(id) {
    const alojamiento = await this.alojamientoRepository.findById(id);

    if (!alojamiento) {
        throw new NotFoundError("Alojamiento no encontrado");
    }

    return this.toDTO(alojamiento);
}
```

Recordá que el repo devuelve `null` si no encuentra. **El que decide qué hacer ante un "no encontrado" es el service** (lanzar 404 lógicamente), no el repo.

### El flujo `update`

```js
async update(id, data) {
    // 1) Verificar que existe
    const alojamiento = await this.alojamientoRepository.findById(id);
    if (!alojamiento) {
        throw new NotFoundError("Alojamiento no encontrado");
    }

    // 2) Aplicar solo los cambios provistos (PATCH-style)
    if (data.nombre !== undefined) alojamiento.nombre = data.nombre;
    if (data.precioPorNoche !== undefined) alojamiento.precioPorNoche = data.precioPorNoche;

    // 3) Guardar y devolver DTO del actualizado
    const actualizado = await this.alojamientoRepository.save(alojamiento);
    return this.toDTO(actualizado);
}
```

> Esta es **una de varias formas** de hacer update. En el `reservaRepository.save` hay un patrón alternativo más conciso usando `findOneAndUpdate` con `upsert: true` (sirve para crear o actualizar en un solo método). Lo vemos en la Parte 3.

### El flujo `delete`

```js
async delete(id) {
    const alojamiento = await this.alojamientoRepository.findById(id);
    if (!alojamiento) {
        throw new NotFoundError("Alojamiento no encontrado");
    }

    await this.alojamientoRepository.delete(id);
    return this.toDTO(alojamiento);  // devuelvo el que borré (útil para confirmaciones)
}
```

> **Lógica de integridad referencial:** En este service, antes de borrar un alojamiento, deberías verificar si tiene reservas activas. **Mongo no te impide borrar un alojamiento referenciado por reservas** (no hay foreign keys nativas). Esa validación la tenés que hacer vos. El profe lo dijo en clase: "en el `delete` del alojamiento, deberías preguntar si tiene alguna reserva con ese alojamiento". Esto lo vemos en detalle en Parte 3.

---

## 6. Errores tipados — la jerarquía 🔴

En vez de lanzar `Error` genéricos o devolver objetos `{ error: "..." }` que el controller tiene que interpretar, se define una **jerarquía de errores con códigos HTTP asociados**.

### La jerarquía

```js
// error/appError.js

export class AppError extends Error {
    constructor(message, statusCode) {
        super(message);
        this.statusCode = statusCode;
        // Marcamos si es "fail" (errores 4xx, culpa del cliente) o "error" (5xx, del server)
        this.status = `${statusCode}`.startsWith('4') ? 'fail' : 'error';
        // Marcamos que es un error "operacional" — esperado, manejable
        this.isOperational = true;
        Error.captureStackTrace(this, this.constructor);
    }
}

export class NotFoundError extends AppError {
    constructor(message = 'Recurso no encontrado') {
        super(message, 404);
    }
}

export class ValidationError extends AppError {
    constructor(message = 'Datos de validación inválidos') {
        super(message, 400);
    }
}

export class ConflictError extends AppError {
    constructor(message = 'Conflicto con el recurso existente') {
        super(message, 409);
    }
}
```

### Por qué heredar de `Error`

- Mantiene la semántica del `throw`/`catch` nativo de JS.
- Conserva el stack trace (`Error.captureStackTrace`).
- Te permite distinguir errores tuyos (`isOperational: true`) de errores inesperados (bugs).

### El concepto de "error operacional"

- **Operacional (`isOperational: true`):** error que esperabas que pudiera pasar. Validaciones, no-encontrados, conflictos. El usuario debería ver el mensaje.
- **No operacional:** bug inesperado (TypeError, ReferenceError, falla de conexión). Al usuario NO le mostramos detalles — son problemas del backend.

### Códigos HTTP que cubrimos

| Error | Código HTTP | Significado |
|---|---|---|
| `ValidationError` | 400 Bad Request | Los datos que mandó el cliente están mal |
| `NotFoundError` | 404 Not Found | El recurso pedido no existe |
| `ConflictError` | 409 Conflict | Conflicto con el estado actual (ej: duplicado) |
| (cualquier otro) | 500 Internal Server Error | Algo inesperado, el server falló |

### El middleware global de errores

```js
// middlewares/errorHandler.js

export const errorHandler = (err, req, res, next) => {
    err.statusCode = err.statusCode || 500;
    err.status = err.status || 'error';

    if (process.env.NODE_ENV === 'development') {
        // En DEV: mostramos todo (stack, detalles internos)
        res.status(err.statusCode).json({
            status: err.status,
            error: err,
            message: err.message,
            stack: err.stack
        });
    } else {
        // En PROD: solo mostramos errores operacionales
        if (err.isOperational) {
            res.status(err.statusCode).json({
                status: err.status,
                message: err.message
            });
        } else {
            // Bug del backend: log interno + mensaje genérico al usuario
            console.error('ERROR 💥', err);
            res.status(500).json({
                status: 'error',
                message: 'Algo salió mal'
            });
        }
    }
};
```

### Diferencias dev vs prod

- **En desarrollo** queremos ver TODO: el stack, los detalles del error, qué pasó adentro.
- **En producción** queremos:
  - Mostrarle al usuario solo lo justo (sin revelar internals).
  - Loguear el error completo del lado del servidor (para que el equipo de devops lo investigue).
  - Para bugs no-operacionales, dar un mensaje genérico ("Algo salió mal") sin filtrar info técnica.

### Cómo se conecta todo

En `server.js`:

```js
// Después de registrar todas las rutas...

// 1) Middleware para rutas no encontradas (404 si nadie matcheó)
this.#app.use((req, res, next) => {
    res.status(404).json({
        status: 'fail',
        message: "La ruta solicitada no existe"
    });
});

// 2) Middleware global de errores (al final de todo)
this.#app.use(errorHandler);
```

El `errorHandler` se registra al final. Express lo identifica como manejador de errores por tener 4 parámetros (`err, req, res, next`). Cualquier `next(error)` en cualquier controller termina cayendo acá.

> **Para el parcial, si te preguntan:**
>
> *¿Qué es un error operacional y por qué se distingue de los demás errores?*
>
> Un error operacional es un error que el sistema espera que pueda ocurrir como parte del flujo normal: datos inválidos del cliente, recursos no encontrados, conflictos de unicidad, etc. Se modelan con clases específicas (`ValidationError`, `NotFoundError`, etc.) y se marcan con un flag `isOperational: true`. Se distinguen de los errores no operacionales (bugs, fallas de infraestructura) porque en producción los operacionales sí pueden mostrar su mensaje al cliente, mientras que los no operacionales solo se loguean internamente y al usuario se le devuelve un mensaje genérico para no exponer detalles del backend.

---

## 7. La capa Controller — orquestador delgado 🟡

El controller es el más liviano de los tres. Su trabajo:
1. Recibir el HTTP request.
2. Extraer los datos relevantes (`req.body`, `req.params`, `req.query`).
3. Llamar al service.
4. Devolver la respuesta como JSON.
5. Si algo falla, mandar el error al middleware con `next(error)`.

### Estructura estándar de un controller

```js
export class AlojamientoController {
    constructor(alojamientoService) {
        this.alojamientoService = alojamientoService;
    }

    async findAll(req, res, next) {
        try {
            const alojamientos = await this.alojamientoService.findAll();
            res.json(alojamientos);
        } catch (error) {
            next(error);   // el middleware errorHandler lo procesa
        }
    }

    async create(req, res, next) {
        try {
            const alojamiento = await this.alojamientoService.create(req.body);
            res.status(201).json(alojamiento);
        } catch (error) {
            next(error);
        }
    }

    async findById(req, res, next) {
        try {
            const alojamiento = await this.alojamientoService.findById(req.params.id);
            res.json(alojamiento);
        } catch (error) {
            next(error);
        }
    }

    async update(req, res, next) {
        try {
            const alojamiento = await this.alojamientoService.update(req.params.id, req.body);
            res.json(alojamiento);
        } catch (error) {
            next(error);
        }
    }

    async delete(req, res, next) {
        try {
            const alojamiento = await this.alojamientoService.delete(req.params.id);
            res.json({ message: "Alojamiento eliminado" });
        } catch (error) {
            next(error);
        }
    }
}
```

### Patrones recurrentes

1. **Todos los métodos son `async`** porque internamente el service llama a operaciones de I/O (DB) que son asíncronas.
2. **Todo va en try/catch** — sin esto, un error async no propaga correctamente al middleware de errores en Express. (Express 5 mejora esto, pero como práctica sigue siendo recomendable el try/catch explícito.)
3. **`next(error)`** entrega el control al middleware de errores. Es la forma estándar en Express de "este error que no manejé, manejalo el sistema".
4. **Códigos HTTP en respuestas exitosas:** 200 por default en `res.json()`. Para creación, `res.status(201).json(...)`. Para borrados sin contenido, `res.status(204).send()`.

### Métodos especiales — paginación y soft delete

Estos métodos del controller son los que llaman a los métodos especiales del service:

```js
async findAllPaginated(req, res, next) {
    try {
        const page = Number(req.query.page) || 1;
        const limit = Number(req.query.limit) || 5;
        const resultado = await this.alojamientoService.findAllPaginated(page, limit);
        res.json(resultado);
    } catch(error) {
        next(error);
    }
}

async softDelete(req, res, next) {
    try {
        const resultado = await this.alojamientoService.softDelete(req.params.id);
        res.json(resultado);
    } catch(error) {
        next(error);
    }
}
```

### Lo que el controller NO debe hacer

- **No lógica de negocio.** Si te encontrás escribiendo `if`s con reglas de aplicación en un controller, esa lógica va en el service.
- **No queries directas a la DB.** Eso va en el repo.
- **No transformaciones de datos complejas.** Eso va en el service (toDTO).

**Excepción:** validaciones formales de los inputs HTTP (que `page` sea un número, que `limit` no sea negativo, etc.). Esas SÍ pueden ir en el controller — son del lenguaje HTTP, no de negocio.

---

## 8. Las rutas — Express Router

Las rutas conectan los métodos HTTP + paths con los métodos del controller. Esto ya lo viste en semana 4, pero refresco rápido cómo queda con esta estructura:

```js
import { AlojamientoController } from "../controllers/alojamientoController.js";
import express from 'express';

const pathAlojamiento = "/alojamiento";

export default function alojamientoRoutes(getController) {
    const router = express.Router();
    const controller = getController(AlojamientoController);

    router.get(pathAlojamiento, (req, res, next) => {
        controller.findAll(req, res, next);
    });

    router.post(pathAlojamiento, (req, res, next) => {
        controller.create(req, res, next);
    });

    // ⚠️ El /paginado VA ANTES que /:id, sino Express interpreta "paginado" como un id
    router.get(pathAlojamiento + "/paginado", (req, res, next) => {
        controller.findAllPaginated(req, res, next);
    });

    router.get(pathAlojamiento + "/:id", (req, res, next) => {
        controller.findById(req, res, next);
    });

    router.put(pathAlojamiento + "/:id", (req, res, next) => {
        controller.update(req, res, next);
    });

    router.delete(pathAlojamiento + "/:id", (req, res, next) => {
        controller.delete(req, res, next);
    });

    router.delete(pathAlojamiento + "/soft/:id", (req, res, next) => {
        controller.softDelete(req, res, next);
    });

    return router;
}
```

**Detalle de orden de rutas** 🟡: cuando tenés un path estático (`/alojamiento/paginado`) y uno con parámetro (`/alojamiento/:id`), el estático tiene que ir **antes**. Si no, Express toma `paginado` como un id y nunca llega a la ruta correcta. Es un error sutil pero clásico.

---

## Resumen del flujo completo de una request

Para fijar todo lo que vimos, sigamos un POST de alta de alojamiento de punta a punta:

```
1. Cliente: POST http://localhost:3000/alojamiento
   Body: { nombre: "Hotel Cristal", precioPorNoche: 3000 }

2. Express recibe la request, matchea con la ruta POST /alojamiento.

3. Llama a controller.create(req, res, next).

4. Controller extrae req.body y llama a service.create({ nombre, precioPorNoche }).

5. Service:
   a) Valida que nombre y precioPorNoche existan.
      Si falta alguno → throw new ValidationError(...)
   b) Llama a repository.findByName(nombre) para chequear duplicados.
      Si existe → throw new ConflictError(...)
   c) Crea: const nuevo = new Alojamiento(nombre, precioPorNoche)
   d) Llama a repository.save(nuevo).

6. Repository:
   a) Hace new this.model(alojamiento).
   b) Llama a .save() del modelo Mongoose.
   c) Mongoose valida contra el schema (required, min, etc.).
   d) Mongoose persiste en MongoDB.
   e) Mongoose devuelve el documento guardado (con _id, createdAt, updatedAt).

7. Service:
   a) Recibe el documento de Mongoose (es un Alojamiento vivo gracias a loadClass).
   b) Llama a toDTO(guardado) para limpiarlo.
   c) Retorna el DTO.

8. Controller:
   a) Recibe el DTO del service.
   b) res.status(201).json(dto).

9. Cliente recibe:
   Status: 201 Created
   Body: { id: "68fe...e514", nombre: "Hotel Cristal" }

Si en cualquier paso 5-7 hay un error:
   → el throw se propaga
   → el try/catch del controller lo captura
   → next(error) lo manda al middleware errorHandler
   → el middleware le mete el status code y mensaje correcto al cliente
```

---

## Checkpoint

Chequeá que podés responder esto antes de pasar a la Parte 3:

1. ¿Qué hace `findByIdAndUpdate(id, datos, { new: true })`? ¿Qué cambia si no se pasa `new: true`?
2. Dame un ejemplo de uso de cada uno: `$gt`, `$in`, `$exists`. ¿Cuándo se usa `$and` explícito?
3. ¿Qué es el borrado lógico y por qué se prefiere al físico? ¿Cómo se implementa?
4. ¿Qué problema podés tener con documentos creados antes de agregar el campo `eliminado`? ¿Cómo se soluciona?
5. ¿Por qué la paginación va típicamente en el Repository y no en el Service? ¿Cuándo podría ir en el Service?
6. ¿Por qué es un anti-patrón hacer `findAll` y paginar en memoria con `.slice()`?
7. ¿Qué es un DTO y cuáles son las razones para usarlo en lugar de devolver el documento de Mongo crudo?
8. ¿Qué diferencia hay entre un error operacional y uno no operacional? ¿Cómo se comportan de forma distinta en producción?
9. ¿Por qué el middleware `errorHandler` se registra al final de todo y por qué tiene 4 parámetros?
10. ¿Por qué la ruta `/alojamiento/paginado` tiene que registrarse antes que `/alojamiento/:id`?

---

## Qué viene en la Parte 3

- **Referencias entre colecciones** — definición con `ObjectId` + `ref` en el schema.
- **`populate`** — traer el documento referenciado en la consulta. Manual vs automático con middleware.
- **Bidireccionalidad solo en memoria** — el dato de la entidad `Alojamiento.reservas` que no se persiste y por qué.
- **Lógica de dominio sobre objetos cargados** — patrón `toObject()` + spread para devolver objetos calculados (ej: `obtenerReservaConTotal`).
- **Integridad referencial en código** — Mongo no la garantiza, vos sí.
- **Agregaciones** — pipelines con `$group`, `$lookup`, `$unwind`, `$project`. El equivalente a JOINs + GROUP BY de SQL.
- **Mención de transacciones / sesiones** — qué son y por qué requieren replica set.

---

**FIN DEL APUNTE MAESTRO — SEMANA 7 PRÁCTICA — PARTE 2**
