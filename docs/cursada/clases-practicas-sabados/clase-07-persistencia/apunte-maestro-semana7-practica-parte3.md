# Apunte Maestro — Semana 7 Práctica (Sábado 16/05/2026) — Parte 3

## Referencias entre Colecciones, Populate, Agregaciones y Transacciones

---

### Sobre este documento

**Qué cubre esta Parte 3:**
- **Referencias entre colecciones** — cómo se modela una relación con `ObjectId` + `ref` en el schema.
- **`populate`** — el "mostrame el objeto referenciado" de Mongoose. Manual vs automático con middleware.
- **Save unificado (create-or-update)** — el patrón con `findOneAndUpdate` + `upsert` que aparece en el repo de Reserva.
- **Bidireccionalidad solo en memoria** — atributos de la clase de dominio que NO se persisten y por qué.
- **Integridad referencial en código** — Mongo no la garantiza, vos sí. Qué validar y dónde.
- **Lógica de dominio sobre objetos cargados** — patrón `toObject()` + spread para devolver objetos calculados.
- **Agregaciones** — pipelines con `$group`, `$lookup`, `$unwind`, `$project`. El equivalente a JOIN + GROUP BY de SQL.
- **Transacciones y sesiones** — qué son, por qué requieren replica set, cómo se ven en código.

**De dónde venís:** En la Parte 1 viste cómo conectar Mongo y armar el schema. En la Parte 2 dominaste el CRUD, soft delete, paginación y manejo de errores. Ahora cerramos con cómo **relacionar dos entidades persistidas** y cómo hacer **consultas más sofisticadas** que un simple CRUD.

**Después de esto:** ya tenés todo lo que necesitás para la persistencia del TP2 de Sweet Medical (martes 26/05).

---

## Panorama de la Parte 3

Hasta ahora trabajamos con `Alojamiento` aislado. Ahora le metemos `Reserva` — que **apunta a un alojamiento**. Esa relación nos obliga a tomar decisiones:

```
┌──────────────────┐         ┌──────────────────┐
│   Alojamiento    │         │     Reserva      │
│  - nombre        │         │  - diaInicio     │
│  - precioPorNoche│  ◄──────│  - diaFin        │
│                  │ apunta  │  - nombreHuesped │
│                  │  via    │  - alojamiento ◄─┼── ObjectId del alojamiento
└──────────────────┘ ref     └──────────────────┘
```

**Decisión ya tomada en Parte 1**: usamos referencias, no embebido. Cada entidad tiene vida propia. Ahora vemos cómo se implementa.

---

## 1. Referencias entre colecciones 🔴

### El campo `alojamiento` en el schema de Reserva

```js
// schemas/reservaSchema.js
import mongoose from "mongoose";
import { Reserva } from "../models/entities/reserva.js";

const ReservaSchema = new mongoose.Schema({
    diaInicio: {
        type: Date,
        required: true
    },
    diaFin: {
        type: Date,
        required: true
    },
    nombreHuesped: {
        type: String,
        required: true,
        trim: true,
        validate: {
            validator: function(v) {
                return v && v.length >= 3;
            },
            message: 'El nombre del huésped debe tener al menos 3 caracteres.'
        }
    },
    alojamiento: {                                  // ← el campo de la referencia
        type: mongoose.Schema.Types.ObjectId,       //    su tipo es ObjectId
        ref: 'Alojamiento',                          //    apunta al modelo 'Alojamiento'
        required: false
    }
}, {
    timestamps: true
});

ReservaSchema.loadClass(Reserva);
export const ReservaModel = mongoose.model('Reserva', ReservaSchema);
```

### Lo importante del campo de referencia

**Tres cosas que cambian respecto a un campo común:**

1. **`type: mongoose.Schema.Types.ObjectId`** — el tipo es `ObjectId`, no `String` ni `Number`. Mongoose internamente lo guarda como el tipo BSON correspondiente.

2. **`ref: 'Alojamiento'`** — le decimos a Mongoose: "esto referencia un documento del modelo `Alojamiento`". Esto es lo que después permite hacer `populate`.

3. **`required: false`** — opcional. En el ejemplo del repo, una reserva puede crearse sin alojamiento (probablemente para casos de borrador). En tu modelo podés decidir distinto.

### `ref` apunta al **nombre del modelo**, no al de la colección 🔴

Esto generó una pregunta clave en clase. La cadena es así:

```
mongoose.model('Alojamiento', alojamientoSchema)
              ↑
              │
              └─── este es el nombre que va en `ref`

NO es 'alojamientos' (la colección)
NO es alojamientoSchema (la variable del schema)
```

Si pusieras `ref: 'alojamientos'` (en plural), Mongoose no encuentra el modelo y `populate` no funciona.

### Qué queda guardado en la base

Cuando creás una reserva con un alojamiento, en Mongo queda algo así:

```json
{
    "_id": "ObjectId('reserva001')",
    "diaInicio": "2026-11-30T00:00:00.000Z",
    "diaFin": "2026-12-05T00:00:00.000Z",
    "nombreHuesped": "Juan Pérez",
    "alojamiento": "ObjectId('alojamiento042')",   // ← solo el ID
    "createdAt": "...",
    "updatedAt": "..."
}
```

**El campo `alojamiento` guarda solo el `ObjectId`**, no el documento completo del alojamiento. Esa es exactamente la diferencia con un documento embebido.

Si querés ver el alojamiento completo cuando consultás la reserva, necesitás "popular" la referencia. Eso es la próxima sección.

> **Para el parcial, si te preguntan:**
>
> *¿Cómo se modela una referencia entre dos colecciones en MongoDB con Mongoose?*
>
> Se define un campo en el schema con tipo `mongoose.Schema.Types.ObjectId` y se le agrega la opción `ref` con el nombre del modelo al que apunta. En la base solo se guarda el `ObjectId` del documento referenciado, no su contenido. Para acceder al documento completo se usa `populate` al hacer la consulta. La opción `ref` apunta al nombre del modelo registrado con `mongoose.model(...)`, no al nombre de la colección.

---

## 2. Populate — "rellenar" la referencia 🔴

### El problema que resuelve

Sin populate, cuando consultás una reserva, el campo `alojamiento` viene como un `ObjectId`. Útil si lo único que necesitás es el id — inútil si querés mostrar al usuario "el Hotel Cristal".

**Populate trae el documento referenciado y lo "mete" en lugar del id**, solo en la consulta (la base sigue teniendo el id nomás).

### Populate manual en el repo

```js
async findById(id) {
    return await this.model.findById(id).populate('alojamiento');
}
```

Encadenado al `findById` (o `find`, `findOne`, etc.), `.populate('campo')` le dice a Mongoose: "después de traer la reserva, hacé otra query a la colección referenciada por ese campo y reemplazá el id con el documento".

El resultado en la respuesta es:

```json
{
    "_id": "reserva001",
    "diaInicio": "...",
    "nombreHuesped": "Juan Pérez",
    "alojamiento": {                       // ← ahora es el documento completo
        "_id": "alojamiento042",
        "nombre": "Hotel Cristal",
        "precioPorNoche": 3000,
        ...
    }
}
```

### Populate automático con middleware

Si **siempre** querés populate al hacer cualquier `find`, podés ponerlo en el schema como middleware (un hook que se ejecuta antes de la query):

```js
// En reservaSchema.js, después de definir el schema:

ReservaSchema.pre(/^find/, function(next) {
    this.populate('alojamiento');
    next();
});
```

Desarmemos qué hace cada parte:

- **`pre(/^find/, ...)`** — registra un hook que se ejecuta **antes** de cualquier método que empiece con "find" (`find`, `findOne`, `findById`, `findByIdAndUpdate`, `findByIdAndDelete`, etc.). El `^find` es una expresión regular.
- **`function(next) { ... }`** — la función a ejecutar. Importante: tiene que ser una `function` clásica (no arrow), porque necesita el `this`.
- **`this.populate('alojamiento')`** — agrega el populate a la query.
- **`next()`** — sigue al siguiente paso (la query original).

Con esto registrado, **todos los `find*` automáticamente vienen con el alojamiento populado**. No necesitás repetirlo en cada método del repo.

### Manual vs automático — cuándo usar cada uno

| Opción | Cuándo |
|---|---|
| **Manual** (`.populate('alojamiento')` por método) | Cuando solo algunos métodos necesitan populate, o cuando querés controlar campo por campo lo que se popla |
| **Middleware automático** | Cuando la referencia se necesita en casi todas las consultas |

### Populate NO modifica la base de datos 🔴

Algo que se confunde fácil: populate **es solo para la consulta**. La base de Mongo sigue teniendo solo el `ObjectId` en el campo `alojamiento`. Mongoose hace una query extra detrás de escena para traer el documento referenciado y "armar" la respuesta.

Si después del populate borrás el documento referenciado, **la próxima vez que hagas populate sobre la misma reserva, te devuelve `null` en el campo `alojamiento`** (porque ya no existe el doc referenciado). El id sigue ahí, pero la "resolución" del populate falla.

> En clase un alumno preguntó qué pasa si borrás físicamente el alojamiento de una reserva. El profe mostró que el sistema no rompe — `populate` simplemente devuelve `null` para ese campo. Pero la lógica queda mal: tenés una "reserva huérfana". Eso conecta con la sección 5 sobre integridad referencial.

> **Para el parcial, si te preguntan:**
>
> *¿Qué hace `populate` en Mongoose? ¿Modifica la base de datos?*
>
> `populate` permite que al hacer una consulta sobre una colección con referencias, Mongoose ejecute automáticamente una consulta adicional a la colección referenciada y reemplace el `ObjectId` por el documento completo en la respuesta. **No modifica la base de datos**: el documento original sigue guardando solo el `ObjectId`. La sustitución ocurre únicamente en el resultado de la consulta, no en los datos persistidos.

---

## 3. Save unificado (create-or-update) 🟡

En la Parte 2 vimos un `save` que solo crea (`new this.model(data).save()`). En el repo de Reserva hay **un patrón alternativo más conciso** que sirve tanto para crear como para actualizar en un solo método:

```js
async save(reserva) {
    // Si la reserva trae id, es un update. Si no, es un create.
    const query = reserva.id
        ? { _id: reserva.id }
        : { _id: new this.model()._id };

    return await this.model.findOneAndUpdate(
        query,
        reserva,
        {
            new: true,           // devuelve el documento actualizado (visto en Parte 2)
            runValidators: true, // corre las validaciones del schema (ver abajo)
            upsert: true         // si no existe, lo crea
        }
    ).populate('alojamiento');
}
```

### Por qué este patrón puede ser útil

- **Un solo método para create y update** — la decisión de qué hacer la toma el método mismo según si viene un id o no.
- **Validaciones corren igual** — gracias a `runValidators: true`.
- **Atómico** — la búsqueda y la actualización son una sola operación en Mongo, sin race conditions.

### `upsert: true`

"Upsert" = update + insert. Significa: "si el filtro no encuentra documento, creá uno nuevo".

Combinado con un `_id` generado en el momento (`new this.model()._id`), el patrón funciona así:
- Si vino con id existente → busca por ese id y actualiza.
- Si vino sin id → busca por un id nuevo random (que no va a encontrar), y entonces lo crea.

### `runValidators: true` 🔴

**Atención a este detalle:** por default, las validaciones del schema **NO corren en operaciones de update** (solo en `save()`). Esto es una decisión de diseño de Mongoose porque las validaciones a veces son caras y los updates pueden ser frecuentes.

Para forzar que las validaciones corran en updates, hay que pasar `runValidators: true` en las opciones.

Esto importa porque si actualizás una reserva con `nombreHuesped: "Jo"` (menos de 3 caracteres), sin `runValidators` Mongoose lo acepta. Con `runValidators: true`, falla con el mensaje del validator.

### Cuándo usar este patrón vs separar

| Patrón | Cuándo |
|---|---|
| Save unificado (create-or-update) | Si tu modelo se trata como "guardar el estado actual" y no te importa la distinción explícita |
| Métodos separados (`save` y `update`) | Si necesitás lógica diferente al crear vs actualizar (ej: validaciones distintas, eventos específicos) |

Ambos son válidos. El profe lo mostró como "otra forma de hacerlo, más limpia".

---

## 4. Bidireccionalidad solo en memoria 🟡

### El concepto

A veces en el modelo de dominio querés que dos entidades se conozcan mutuamente. Por ejemplo:
- Una Reserva sabe a qué Alojamiento pertenece.
- Un Alojamiento sabe qué Reservas tiene.

En SQL esto se modela con dos foreign keys cruzadas o tablas pivote. En Mongo con referencias en ambos lados.

**Pero hay una alternativa "intermedia": guardar la referencia solo en un lado, y en el otro mantenerla solo en memoria.**

### El ejemplo del repo

Acá está la entidad `Alojamiento`:

```js
export class Alojamiento {
    id
    nombre
    precioPorNoche
    reservas = []   // ← bidireccionalidad solo en memoria

    constructor(nombre, precioPorNoche) {
        this.nombre = nombre;
        this.precioPorNoche = precioPorNoche;
    }

    agregarReserva(reserva) {
        this.reservas.push(reserva);
    }

    tieneConflictoConFechas(fechaInicio, fechaFin) {
        return this.reservas.some(
            (reserva) => fechaInicio < reserva.diaFin && fechaFin > reserva.diaInicio
        );
    }
}
```

`reservas = []` está en la **clase de dominio**, pero **NO está en el schema de Mongoose**. La Reserva tiene `alojamiento: ObjectId`, pero el Alojamiento NO tiene `reservas: [ObjectId]`.

### Por qué se hace así

- **Evita duplicar la referencia.** El dato está en un solo lado (en la Reserva). Si la duplicáramos, tendríamos que mantener consistencia entre las dos copias.
- **Evita documentos que crecen sin límite.** Si guardaras todas las reservas dentro del alojamiento, el documento Alojamiento crecería indefinidamente.
- **La relación se consulta cuando se necesita**, no se guarda permanentemente.

### La implicancia: `tieneConflictoConFechas` no funciona en frío

Esto es algo importante. Como `this.reservas` NO se persiste:

- Cuando hacés `await repo.findById(alojamientoId)`, el `Alojamiento` que volvés tiene `reservas: []` (vacío).
- Si llamás a `alojamiento.tieneConflictoConFechas(fIni, fFin)` sobre eso, **siempre devuelve `false`** porque está iterando un array vacío.
- Para que funcione, antes tendrías que cargar manualmente las reservas: hacer una query a la colección de reservas filtrando por ese alojamiento, asignarlas a `alojamiento.reservas`, y recién ahí llamar al método.

> **Es exactamente esto lo que el repo del ejercicio NO hace.** El método `tieneConflictoConFechas` queda "muerto" en el repo tal cual está. Es un buen ejemplo conceptual de la bidireccionalidad en memoria, pero la implementación completa requeriría algo más. Si en tu TP necesitás validar conflictos de fechas en turnos médicos, vas a tener que cargar manualmente los turnos del médico antes de hacer la validación.

### Diferentes formas de manejar la bidireccionalidad

| Estrategia | Cuándo |
|---|---|
| **Referencia en un solo lado** (este caso) | Lo más común. Se evita duplicación. |
| **Referencia en ambos lados** | Cuando se consultan ambos sentidos frecuentemente y el costo de mantener sincronía es aceptable. |
| **Embebido** | Solo si la entidad "hija" no tiene vida propia (ej: items de un carrito embebidos en el carrito). |

---

## 5. Integridad referencial: tu responsabilidad 🔴

### El problema

En SQL, si tenés una foreign key de `reserva.alojamiento_id` → `alojamiento.id`, la base te impide borrar el alojamiento si tiene reservas. Es **integridad referencial nativa** (a menos que uses `ON DELETE CASCADE`).

**En Mongo NO existe esto.** Podés borrar un alojamiento aunque haya reservas apuntando a él. La base no te dice nada. Las reservas quedan "huérfanas" con un `ObjectId` que ya no apunta a ningún lado.

> Como confirmó el profe en clase, alguien tiró una búsqueda en Google: "la integridad referencial en MongoDB no se gestiona como las bases relacionales, sino que se mantiene a través del modelo de datos y la lógica de aplicación".

Traducido: **la integridad referencial la hacés vos, en tu código**.

### Qué pasa al borrar físicamente un alojamiento referenciado

Si hacés `findByIdAndDelete` sobre un alojamiento que tiene reservas:

1. El alojamiento se borra de Mongo. Adiós.
2. Las reservas siguen existiendo, con `alojamiento: ObjectId(...)` apuntando a nada.
3. Si hacés `find().populate('alojamiento')` sobre esas reservas, te viene `alojamiento: null`.
4. El sistema NO rompe — Mongoose maneja graciosamente el null. Pero la lógica queda inconsistente.

### Cómo validar en el código

La responsabilidad va en el **service** del Alojamiento — antes de borrar, validar:

```js
// Versión conceptual (no está en el repo, lo agregás vos)
async delete(id) {
    const alojamiento = await this.alojamientoRepository.findById(id);
    if (!alojamiento) {
        throw new NotFoundError("Alojamiento no encontrado");
    }

    // VALIDACIÓN DE INTEGRIDAD REFERENCIAL
    const reservas = await this.reservaRepository.findByAlojamientoId(id);
    if (reservas.length > 0) {
        throw new ConflictError(
            "No se puede borrar el alojamiento porque tiene reservas asociadas"
        );
    }

    await this.alojamientoRepository.delete(id);
    return this.toDTO(alojamiento);
}
```

### Soft delete + integridad

El soft delete (Parte 2) cambia el escenario:

- Al hacer soft delete del alojamiento, las reservas siguen apuntando válidamente a un alojamiento existente (solo está marcado como `eliminado: true`).
- Si en el `findAll` filtrás por `eliminado: false`, las reservas con populate seguirán mostrando el alojamiento (porque por id sigue existiendo), aunque esté marcado como borrado.
- Tenés que decidir: ¿la lógica de tu app trata los alojamientos eliminados como visibles para reservas viejas, o no?

> **El profe lo dejó como punto de discusión:** "Pensen como diseñan esto en el TP. Si van a hacer soft delete, fíjense si les conviene este tag o usar otra base de borrados, ahí ya filtras un poco más. O correr en cada borrado de alojamientos a revisar las reservas a ver si hay alguna que la tiene y lanzar un error".

### Dónde más valida la integridad referencial

No es solo al borrar. También al crear:

- ¿Existe el alojamiento al que la reserva apunta? Validar antes de guardar.
- ¿Hay solapamiento de fechas con otras reservas del mismo alojamiento? Validar en el service.

Ambas son **lógica de negocio que vive en el service**, no en el schema ni en la base.

> **Para el parcial, si te preguntan:**
>
> *¿Cómo se garantiza la integridad referencial en MongoDB?*
>
> MongoDB no provee integridad referencial nativa (a diferencia de las bases relacionales con foreign keys). Si se borra un documento referenciado por otros, esos documentos quedan con referencias inválidas. La integridad referencial debe garantizarse desde la **lógica de aplicación**, típicamente en la capa de servicio: validar antes de borrar si hay documentos que referencian al que se quiere eliminar, validar al crear que las referencias apunten a documentos existentes, o usar borrado lógico para preservar la consistencia histórica.

---

## 6. Lógica de dominio sobre objetos cargados 🔴

Vuelvo a algo que vimos en la Parte 1 pero ahora aplicado a un caso concreto: **el documento que vuelve del repo es un objeto vivo con métodos**, y podés operarlo como un objeto JS común.

Caso de uso: queremos calcular el precio total de una reserva.

- La Reserva tiene `diaInicio` y `diaFin` → calculamos los días.
- El Alojamiento tiene `precioPorNoche`.
- Total = días × precio.

### El método del service

```js
async obtenerReservaConTotal(id) {
    // 1) Traer la reserva (con populate, porque necesitamos el alojamiento)
    const reserva = await this.reservaRepository.findById(id);

    // 2) En este punto, `reserva.alojamiento` es el documento Mongoose completo,
    //    no solo el ObjectId. Esto funciona porque findById hace populate.

    // 3) Calcular días entre fechas
    const fechaInicio = new Date(reserva.diaInicio);
    const fechaFin = new Date(reserva.diaFin);
    const dias = Math.ceil((fechaFin - fechaInicio) / (1000 * 60 * 60 * 24));
    //                                                  ^^^
    //                                          milisegundos en un día

    // 4) Calcular total
    const total = dias * reserva.alojamiento.precioPorNoche;

    // 5) Devolver un OBJETO NUEVO que combina la reserva con los campos calculados
    return {
        ...reserva.toObject(),    // ← lo explicamos abajo
        cantidadDias: dias,
        totalReserva: total
    };
}
```

### El patrón `toObject()` + spread

¿Por qué no devolvemos `reserva` directamente y le agregamos campos?

Porque la `reserva` que viene del repo **NO es un objeto JS plano** — es un documento Mongoose con metadata interna, métodos, getters/setters, etc. Si le agregás propiedades arbitrarias, podés tener comportamientos inesperados.

`reserva.toObject()` convierte el documento Mongoose a un objeto JavaScript plano, con solo los datos. Después con el spread (`...`) podés combinarlo libremente con otros campos.

Resultado:

```json
{
    "_id": "reserva001",
    "diaInicio": "...",
    "diaFin": "...",
    "nombreHuesped": "Juan Pérez",
    "alojamiento": { "_id": "...", "nombre": "Hotel Cristal", "precioPorNoche": 3000 },
    "cantidadDias": 5,
    "totalReserva": 15000
}
```

### Importante: este objeto no existe en la base

El objeto que devuelve `obtenerReservaConTotal` **es nuevo, no está persistido**. Los campos `cantidadDias` y `totalReserva` son cálculos derivados que solo viven en la respuesta. La base sigue teniendo solo `diaInicio`, `diaFin`, `nombreHuesped`, `alojamiento`.

### Cuándo usar este patrón

- Cuando necesitás devolver datos derivados (sumas, agregaciones, cálculos).
- Cuando querés enriquecer la respuesta con info del cliente HTTP (no de la DB).
- Cuando armás respuestas compuestas que mezclan varios documentos.

> **Comparación con el `toDTO`:** El `toDTO` (Parte 2) hace algo similar — devuelve un objeto plano armado. La diferencia es que el DTO típicamente **reduce** (oculta campos), mientras que el `toObject + spread` típicamente **enriquece** (agrega campos calculados). Pero la mecánica es la misma: armar un objeto nuevo, no mutar el doc Mongoose.

---

## 7. Agregaciones — el equivalente a JOIN + GROUP BY 🔴

Hasta acá las consultas eran de una colección a la vez (con populate como ayuda visual). Pero hay casos donde necesitás cruzar y agrupar datos al estilo SQL:

> *"¿Cuántas reservas tiene cada alojamiento?"*
> *"¿Qué huéspedes hicieron reservas en el último mes agrupado por mes?"*
> *"¿Cuál es el promedio de noches por reserva?"*

Para esto Mongo tiene el **framework de agregaciones**. Permite definir un **pipeline** (cadena de etapas) que transforma documentos paso a paso.

### El concepto de pipeline

Imaginate una cinta transportadora con varias máquinas en línea:

```
Documentos
de la colección  →  [ETAPA 1]  →  [ETAPA 2]  →  [ETAPA 3]  →  Resultado
                   ej: filtrar    ej: agrupar    ej: ordenar
```

Cada etapa **transforma** los datos y los pasa a la siguiente. Las etapas se ejecutan en orden y el resultado final llega al cliente.

### Las 4 etapas principales

Para el alcance de la cursada, las que más vas a usar:

| Etapa | Qué hace | Equivalente SQL |
|---|---|---|
| `$match` | Filtra documentos | `WHERE` |
| `$group` | Agrupa por algún criterio | `GROUP BY` |
| `$lookup` | Cruza con otra colección | `JOIN` |
| `$unwind` | Desarma un array a múltiples docs | (no hay directo) |
| `$project` | Elige/renombra campos | `SELECT` |
| `$sort` | Ordena | `ORDER BY` |
| `$limit` | Limita resultados | `LIMIT` |

### Ejemplo completo: "cuántas reservas tiene cada alojamiento"

Es el ejemplo que mostró Santi en clase. Vamos etapa por etapa.

```js
async reservasPorAlojamiento() {
    return await this.model.aggregate([
        // ETAPA 1: agrupar reservas por alojamiento y contar
        {
            $group: {
                _id: "$alojamiento",         // criterio de agrupación
                totalReservas: { $sum: 1 }    // contador
            }
        },

        // ETAPA 2: traer info del alojamiento desde la otra colección
        {
            $lookup: {
                from: "alojamientos",          // nombre real de la colección
                localField: "_id",             // el _id de este resultado (que es el ObjectId del alojamiento)
                foreignField: "_id",           // el _id en la colección alojamientos
                as: "alojamiento"              // dónde poner el resultado
            }
        },

        // ETAPA 3: desarmar el array que devolvió $lookup
        {
            $unwind: "$alojamiento"
        },

        // ETAPA 4: elegir qué mostrar
        {
            $project: {
                _id: 0,                            // ocultar _id
                alojamiento: "$alojamiento.nombre", // tomar solo el nombre del alojamiento
                totalReservas: 1                   // mostrar el contador
            }
        }
    ]);
}
```

### Etapa por etapa, qué pasa con los datos

Partamos de las reservas en la base:

```
Reserva 1: { ..., alojamiento: ObjectId('A') }
Reserva 2: { ..., alojamiento: ObjectId('A') }
Reserva 3: { ..., alojamiento: ObjectId('B') }
```

**Después de `$group`:**

```
{ _id: ObjectId('A'), totalReservas: 2 }
{ _id: ObjectId('B'), totalReservas: 1 }
```

> ¿Por qué `"$alojamiento"`? El símbolo `$` adelante significa "usá el valor de este campo". Sin `$` sería el string literal "alojamiento".
> ¿Por qué `{ $sum: 1 }`? Es como decir "por cada documento del grupo, sumá 1". Es decir, contar.

**Después de `$lookup`:**

```
{
    _id: ObjectId('A'),
    totalReservas: 2,
    alojamiento: [{ _id: ObjectId('A'), nombre: "Hotel Cristal", ... }]  // ← array, siempre
}
{
    _id: ObjectId('B'),
    totalReservas: 1,
    alojamiento: [{ _id: ObjectId('B'), nombre: "Hotel Hilton", ... }]
}
```

**Importante:** `$lookup` SIEMPRE devuelve un array, aunque haya un solo match. Por eso después hace falta `$unwind`.

**Después de `$unwind`:**

```
{
    _id: ObjectId('A'),
    totalReservas: 2,
    alojamiento: { _id: ObjectId('A'), nombre: "Hotel Cristal", ... }  // ← ahora objeto
}
{
    _id: ObjectId('B'),
    totalReservas: 1,
    alojamiento: { _id: ObjectId('B'), nombre: "Hotel Hilton", ... }
}
```

**Después de `$project`:**

```
{ alojamiento: "Hotel Cristal", totalReservas: 2 }
{ alojamiento: "Hotel Hilton", totalReservas: 1 }
```

Ese es el resultado final que se devuelve al cliente.

### `$lookup` vs `populate` — ¿no es lo mismo?

Pregunta clave de la clase. **No es lo mismo**, aunque conceptualmente ambos "traen el documento referenciado":

| `populate` | `$lookup` |
|---|---|
| Es de Mongoose (cliente) | Es de MongoDB (server-side) |
| Solo sirve para "mostrar" el referenciado | Forma parte de un pipeline complejo de transformación |
| Hace una query separada después de la principal | Todo se resuelve en una sola operación en el motor |
| Sintaxis simple | Sintaxis verbosa pero potente |
| Limitado a relaciones simples | Permite agregar, agrupar, transformar mientras cruza |

**Regla práctica:** si solo querés mostrar el doc referenciado, usá populate. Si necesitás cruzar + agrupar + transformar, usá agregación con `$lookup`.

### Dónde va la lógica de agregación

**Las agregaciones van en el Repository.** Son una consulta a la base (al motor de Mongo, concretamente al pipeline de agregación). El service llama al método del repo y, si hace falta, hace transformaciones adicionales después.

### Compass tiene IA para generar agregaciones

Algo que el profe mencionó explícitamente: **Compass (la GUI oficial de Mongo) tiene IA integrada para generar agregaciones**. Escribís en lenguaje natural lo que querés ("dame las 10 reservas más recientes agrupadas por mes") y te genera el pipeline.

Para el TP, es una buena herramienta para descubrir el pipeline correcto y después llevarlo a código.

> **Para el parcial, si te preguntan:**
>
> *¿Qué es el framework de agregaciones de MongoDB?*
>
> Es un sistema de procesamiento de datos que permite definir un **pipeline** (cadena de etapas) que transforma documentos paso a paso, donde cada etapa recibe los documentos de la anterior y aplica una transformación. Las etapas más comunes son: `$match` (filtra), `$group` (agrupa por un criterio), `$lookup` (cruza con otra colección, equivalente a JOIN), `$unwind` (desarma arrays a múltiples documentos), `$project` (selecciona o renombra campos). Es el mecanismo de Mongo para consultas que requieren agregación, agrupación o cruce entre colecciones.

---

## 8. Transacciones y sesiones — mención conceptual 🟢

Este tema el profe lo mencionó al final, sin profundizar. Quedó como referencia para que sepan que existe. Lo cubro acá brevemente.

### El concepto: transacción

Una **transacción** es un conjunto de operaciones que se ejecutan como una unidad atómica:
- O se aplican TODAS exitosamente (`commit`).
- O ninguna se aplica (`rollback`).

Útil cuando un caso de uso involucra varias operaciones que no pueden quedar a medias. Ejemplo clásico: transferencia bancaria — descontar de una cuenta + sumar a la otra. Si lo segundo falla, lo primero también debe revertirse.

### En MongoDB

Las transacciones existen en Mongo, pero **requieren `replica set`** — una configuración con múltiples instancias replicadas, pensada para alta disponibilidad y consistencia.

- En **producción**: típicamente se usa MongoDB Atlas (servicio en la nube) o clusters replicados que ya vienen configurados con replica set.
- En **local con Docker**: por default suele venir desactivado. Si querés probar transacciones, hay que configurar el replica set específicamente.

### Cómo se ven en código (Mongoose)

```js
import mongoose from 'mongoose';

async createReserva(data) {
    // 1) Iniciamos una sesión
    const session = await mongoose.startSession();

    try {
        // 2) Iniciamos la transacción
        session.startTransaction();

        // 3) Las operaciones dentro de la transacción usan la sesión
        const reserva = await this.reservaRepository.create(data, session);

        // (más operaciones acá si hicieran falta)

        // 4) Si todo salió bien, confirmamos
        await session.commitTransaction();
        return reserva;

    } catch (error) {
        // 5) Si algo falla, revertimos
        await session.abortTransaction();
        throw error;
    } finally {
        // 6) Siempre cerramos la sesión
        session.endSession();
    }
}
```

Y en el Repository, hay que aceptar la `session` y pasarla a la operación:

```js
async create(data, session) {
    return await this.model.create([data], { session });
}
```

### Dónde vive esto en las capas

**La transacción es lógica de negocio**, no de persistencia. Va en el **service**.
- El service decide qué operaciones agrupar.
- El repository solo recibe la sesión y la usa para sus operaciones.

### Por qué casi siempre lo vas a omitir en el TP

- En local con Docker, sin replica set configurado, las transacciones fallan al iniciar.
- Para los casos de uso típicos de un CRUD, la atomicidad de cada operación de Mongoose ya es suficiente.
- Solo aparece como necesidad cuando un caso de uso involucra modificar múltiples documentos en distintas colecciones y la consistencia entre ellos es crítica.

> **Recordá del repo:** En el código del ejercicio hay un método `createReserva` en el service con un ejemplo conceptual de transacciones. Está marcado como ejemplo educativo y **no se ejecuta** en el flujo normal — el endpoint `POST /reserva` llama a `create`, no a `createReserva`. Es una referencia visual para que sepas cómo se ve, no algo que use el sistema.

---

## Resumen visual — el sistema completo

Ya con todo lo que vimos en las 3 partes, así queda armado el ejemplo del repo:

```
┌─────────────────────────────────────────────────────────────────────┐
│  REQUEST                                                            │
│  POST /reserva                                                      │
│  { diaInicio, diaFin, nombreHuesped, alojamiento: ObjectId }        │
└──────────────────────────────┬──────────────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  ROUTE                                                              │
│  routes/reservaRoutes.js → controller.create                        │
└──────────────────────────────┬──────────────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  CONTROLLER                                                         │
│  try { await service.create(req.body) }                             │
│  catch { next(error) }                                              │
└──────────────────────────────┬──────────────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  SERVICE                                                            │
│  - Valida campos requeridos                                         │
│  - Valida integridad referencial (existe el alojamiento)            │
│  - Valida reglas de negocio (no solapamiento, etc.)                 │
│  - Llama a repository.save(...)                                     │
│  - Devuelve toDTO(guardado)                                         │
└──────────────────────────────┬──────────────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  REPOSITORY                                                         │
│  - findOneAndUpdate con upsert + runValidators (save unificado)     │
│  - Devuelve el doc con populate del alojamiento                     │
└──────────────────────────────┬──────────────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  MONGOOSE                                                           │
│  - Valida contra el schema (required, trim, custom validator, etc.) │
│  - Aplica middlewares pre/post                                      │
│  - Convierte a BSON y persiste en Mongo                             │
└──────────────────────────────┬──────────────────────────────────────┘
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│  MONGODB (en Docker)                                                │
│  - Guarda en colección 'reservas'                                   │
│  - El campo alojamiento se guarda como ObjectId                     │
│  - timestamps automáticos (createdAt, updatedAt)                    │
└──────────────────────────────┬──────────────────────────────────────┘
                               ▼
                       RESPONSE 201 Created
                       { id, diaInicio, diaFin, nombreHuesped,
                         alojamiento: { id, nombre, precioPorNoche, ... } }
```

---

## Checkpoint

Las preguntas que cierran el contenido de la clase. Si podés responderlas, estás listo para el TP2:

1. ¿Cómo se define una referencia entre dos colecciones en Mongoose? ¿A qué apunta el valor de `ref`?
2. ¿Qué hace `populate`? ¿Modifica la base de datos?
3. ¿Cuál es la diferencia entre `populate` y `$lookup`? ¿Cuándo usar cada uno?
4. ¿Cómo se hace para que un campo se popule automáticamente en todas las consultas, sin tener que escribirlo en cada método del repo?
5. ¿Para qué sirve `runValidators: true` en operaciones de update? ¿Qué pasa si no lo pasás?
6. ¿Qué significa "bidireccionalidad solo en memoria"? Dame un ejemplo y explicá por qué se hace así.
7. ¿Cómo se garantiza la integridad referencial en MongoDB? ¿Por qué se diferencia de SQL?
8. ¿Qué hace `toObject()` y por qué se combina con el spread operator (`...`) en algunos métodos del service?
9. Explicá el pipeline de agregación que cuenta reservas por alojamiento: ¿qué hace cada una de las etapas `$group`, `$lookup`, `$unwind`, `$project`?
10. ¿Qué es una transacción en MongoDB y por qué típicamente no se usan en desarrollo local? ¿En qué capa del sistema vive la lógica de transacción?

---

## Cierre

Con esto cerrás la clase 7 completa. Tenés:

- **Parte 1**: el modelo mental de MongoDB y la infraestructura para conectarse desde Node.
- **Parte 2**: el CRUD completo con todas las piezas del flujo (controller, service, repo, errores, paginación, soft delete).
- **Parte 3**: relaciones entre colecciones, consultas avanzadas y patrones de uso.

**Para el TP2 (martes 26/05)** vas a necesitar todo esto. Sweet Medical requiere:
- Endpoints completos con persistencia (lo de Parte 2).
- Relaciones entre Turno, Médico, Paciente, etc. (lo de Parte 3).
- Probablemente alguna agregación para listar turnos del médico/paciente.
- Validaciones de integridad (no permitir turnos en horarios no disponibles, etc.).

Si algo no cierra después de leer las tres partes, pasame puntos específicos y lo desarrollamos por chat o generamos profundizaciones.

---

**FIN DEL APUNTE MAESTRO — SEMANA 7 PRÁCTICA — PARTE 3**
