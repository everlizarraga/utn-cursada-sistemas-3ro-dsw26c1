# Recorrido Capas — Punto 5

## La capa Repository

> **Sobre este documento:** Quinto punto del recorrido. Acá vemos el almacén: `ProductoRepository.js`. Entendés cómo se implementa la persistencia en memoria (con diccionario, no con array), por qué el cambio respecto a clase 3, cómo funciona la paginación con filtros, y por qué Valen decidió implementar la paginación en el Repository en vez del Service.
>
> **De dónde venís:** Del Punto 4 sabés que el Service le pide datos al Repository y le dice que persista. Ahora vemos cómo el Repository hace esas dos cosas.

---

## 1. Qué hace un Repository 🔴

El Repository **encapsula el acceso al medio persistente**. Es el único archivo que sabe cómo están almacenados los datos por debajo: si viven en memoria, en un archivo, en una base de datos relacional, o en una NoSQL. Para el resto del sistema, el Repository es una caja negra con una interfaz clara: "guardar este producto", "traer el producto con este id", "listar todos paginados".

### Responsabilidades concretas

1. **CRUD sobre el almacenamiento.** Métodos como `guardar`, `obtenerPorId`, `obtenerTodos`, `eliminar`.
2. **Asignación de identificadores.** Cuando se guarda un producto nuevo, el Repository le asigna un id.
3. **Paginación y filtros a nivel de almacenamiento.** Trae solo lo que se pide, eficientemente.
4. **Traducción entidad ↔ formato persistible.** En nuestro caso con memoria es casi transparente (guardamos instancias de `Producto` directamente), pero con una base de datos habría que convertir entre objetos y filas.

### Qué NO hace

- **No valida reglas de negocio.** Que el nombre no se duplique, que el precio sea positivo, etc., es responsabilidad del Service y del Domain. El Repository solo guarda lo que le pasen.
- **No sabe qué caso de uso lo está llamando.** Si es un "crear" o un "seed" o un "actualizar", el repo hace lo mismo: guardar.
- **No conoce a HTTP ni a Express.** Como el Service y el Domain, vive abstraído de todo eso.

### Pequeña validación de integridad, sin embargo

El Repository sí hace validaciones **mínimas** para protegerse de entradas absurdas: chequear que lo que le pasan es efectivamente una instancia de `Producto`, que un id es un entero positivo, etc. Eso es para evitar corromper la estructura interna, no para validar reglas de negocio.

---

## 2. Anatomía general del archivo

```js
// server/repositories/ProductoRepository.js

import { Producto } from "../domain/Producto.js"
import { BadRequestError, NotFoundError, UnprocessableEntityError } from "../errors/AppError.js"

export class ProductoRepository {
    constructor() {
        this.productos = {}
        this.nextId = 1
    }

    // Operaciones de lectura
    obtenerTodos() { ... }
    obtenerPaginados(numeroPagina, limitePorPagina, filtros) { ... }
    obtenerPorId(id) { ... }
    obtenerPorNombre(nombre) { ... }

    // Operaciones de escritura
    guardar(producto) { ... }
    guardarTodos(productos) { ... }
    eliminar(id) { ... }

    // Validaciones internas de integridad
    validarProducto(producto) { ... }
    validarId(id) { ... }
    validarNombre(nombre) { ... }
}
```

Notá que el constructor **no recibe dependencias**. A diferencia del Controller y del Service, el Repository es el último eslabón de la cadena — no depende de nada más (en el caso de una DB real, dependería de un cliente de DB, pero acá estamos en memoria).

---

## 3. El constructor y el cambio respecto a clase 3 🔴

```js
constructor() {
    this.productos = {}
    this.nextId = 1
}
```

Dos atributos:

- **`this.productos = {}`** → un **diccionario** (objeto literal) donde las claves son los ids y los valores son las instancias de `Producto`.
- **`this.nextId = 1`** → un contador que arranca en 1 y se incrementa cada vez que se crea un producto nuevo. Garantiza que cada producto tenga un id único.

### El cambio respecto a clase 3

En clase 3, los datos vivían en un **array**:

```js
const productos = [cocaCola, harina, fideos, aceite];
```

Y el id de un producto era **su posición en el array** (0, 1, 2, 3). Ese enfoque tiene dos problemas:

1. **Fragilidad con el `splice`.** Si borrabas el producto en la posición 1 (la harina), el fideos pasaba de posición 2 a posición 1, y el aceite de 3 a 2. Todos los ids "se corren". Un cliente que tenía guardado "el producto 2 es fideos" ahora recibe "el producto 2 es aceite". Caos.
2. **IDs no permanentes.** El concepto de id en una API es una promesa: "este identificador se refiere al mismo objeto siempre". Los índices de array no cumplen esa promesa.

El **diccionario con contador** resuelve ambos problemas:

1. **Los ids son propios, no derivados de la posición.** Cada producto tiene un id que se guarda junto con él. Da igual en qué orden estén.
2. **Borrar uno no afecta a los demás.** `delete this.productos[3]` deja el id 3 libre, y los demás quedan iguales.

**Visualización:**

Clase 3:
```
productos = [
  { nombre: "Cocacola", ... },      ← id = 0
  { nombre: "Harina", ... },        ← id = 1
  { nombre: "Fideos", ... },        ← id = 2
  { nombre: "Aceite", ... }         ← id = 3
]

// Borro Harina con splice:
productos.splice(1, 1);

productos = [
  { nombre: "Cocacola", ... },      ← id = 0
  { nombre: "Fideos", ... },        ← ¡id = 1 ahora! antes era 2
  { nombre: "Aceite", ... }         ← ¡id = 2 ahora! antes era 3
]
```

Clase 4:
```
productos = {
  1: { id: 1, nombre: "Cocacola", ... },
  2: { id: 2, nombre: "Harina", ... },
  3: { id: 3, nombre: "Fideos", ... },
  4: { id: 4, nombre: "Aceite", ... }
}
nextId = 5

// Borro Harina:
delete productos[2];

productos = {
  1: { id: 1, nombre: "Cocacola", ... },
  3: { id: 3, nombre: "Fideos", ... },     ← id sigue siendo 3
  4: { id: 4, nombre: "Aceite", ... }       ← id sigue siendo 4
}
nextId = 5
```

Los ids son estables. El cliente que pida `GET /productos/3` siempre va a recibir fideos, aunque haya borrados en el medio.

---

## 4. `guardar` — el corazón del Repository 🔴

```js
guardar(producto) {
    this.validarProducto(producto)

    const id = producto.id ?? this.nextId++
    producto.id = id
    this.productos[id] = producto

    return producto
}
```

**Análisis:**

1. **`this.validarProducto(producto)`** → chequea que lo recibido sea efectivamente una instancia de `Producto`. Si no lo es, tira error.

2. **`const id = producto.id ?? this.nextId++`** → este es el truco clave. Usa el operador **nullish coalescing** (`??`):
   - Si `producto.id` es `null` o `undefined` (producto nuevo, sin id), usa `this.nextId++`.
   - Si `producto.id` ya existe (caso del update, que crea un Producto nuevo pero le pone el id del existente), usa ese.
   - **`this.nextId++` es post-incremento:** devuelve el valor actual de `nextId` y DESPUÉS lo incrementa. Si `nextId` valía 5, se usa 5 y después pasa a valer 6.

3. **`producto.id = id`** → asigna el id al producto. Si era un producto sin id, ahora lo tiene. Si ya tenía, queda igual.

4. **`this.productos[id] = producto`** → lo guarda en el diccionario usando el id como clave. Si el id ya existía, reemplaza al anterior (caso del update).

5. **`return producto`** → devuelve el producto con id asignado.

### El doble rol de `guardar`: crear y actualizar

Este método sirve para **dos casos**:

- **Crear:** viene un `Producto` sin id. Se le asigna `nextId`, se guarda en una posición nueva del diccionario.
- **Actualizar:** viene un `Producto` con id (el del producto que se está actualizando). Se guarda en la misma posición del diccionario, pisando al anterior.

En ambos casos el método hace lo mismo. El "crear" y el "actualizar" lo diferencia el caller (el Service), al decidir si le pasa un Producto con id o sin id.

### Efecto secundario importante

**El método MUTA el producto que le pasaron.** Le asigna el id si no lo tenía. Esto es intencional: después del `guardar`, quien lo llame tiene una referencia a un producto con id asignado.

---

## 5. `obtenerPorId` y `obtenerPorNombre` 🟡

```js
obtenerPorId(id) {
    this.validarId(id)

    return this.productos[id] ?? null
}

obtenerPorNombre(nombre) {
    this.validarNombre(nombre)
    const nombreNormalizado = nombre.trim().toLowerCase()

    return (
        Object.values(this.productos).find((producto) => {
            return producto.nombre.trim().toLowerCase() === nombreNormalizado
        }) ?? null
    )
}
```

**`obtenerPorId`:**

- Valida que el id sea válido.
- Accede al diccionario por la clave.
- Si no existe, devuelve `null` explícitamente.

**`obtenerPorNombre`:**

- Valida que el nombre sea un string no vacío.
- **Normaliza el nombre:** hace `trim` (quita espacios) y `toLowerCase`. Esto permite que "cocacola" y "Coca-Cola  " sean distintos pero "cocacola" y "COCACOLA" sean el mismo (búsqueda case-insensitive).
- Recorre todos los productos con `Object.values()` y `find`.
- Si ninguno matchea, devuelve `null`.

### ¿Por qué el Repository devuelve null y el Service tira error?

Buena pregunta. El Repository es una capa de bajo nivel: simplemente reporta si encontró algo o no. `null` significa "no existe" — es un dato, no un error. Desde el punto de vista del Repository, no existe en el almacén, punto.

El **Service**, al llamar a `obtenerPorId` y recibir `null`, tiene contexto para decidir: "en este caso de uso, no encontrar el producto es un error". Y tira `NotFoundError`.

Esa distinción permite que el Repository sea usado en múltiples contextos. A veces el caller quiere saber "¿existe?" (es feliz con null). Otras veces quiere usarlo (se rompe si no existe). El Repository no decide, devuelve el dato. El caller le da semántica.

---

## 6. `eliminar` 🟡

```js
eliminar(id) {
    this.validarId(id)

    const productoAEliminar = this.productos[id]

    if (!productoAEliminar) {
        throw new NotFoundError("El id no pertenece a un producto")
    }

    delete this.productos[id]
    return productoAEliminar
}
```

**Análisis:**

1. Valida el id.
2. Busca el producto. Si no existe, tira `NotFoundError` (el repo, a diferencia de `obtenerPorId`, acá sí tira error).
3. Lo elimina del diccionario con `delete`.
4. Devuelve el producto eliminado (para que el caller tenga el dato como "recibo").

**¿Por qué acá el repo sí tira error y en `obtenerPorId` no?**

Porque eliminar un producto que no existe es **inequívocamente un problema**. No hay caso de uso razonable donde "intentar eliminar algo inexistente" tenga sentido como operación exitosa. En cambio, "buscar algo que puede o no existir" es una consulta válida en sí misma.

**Detalle técnico:** `delete this.productos[id]` remueve la clave del objeto. Si después hacés `this.productos[id]` obtenés `undefined`.

---

## 7. `obtenerPaginados` — el método grande 🔴

Este es el método más complejo del Repository. Implementa la paginación y los filtros. Veamos todo junto:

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
        productos = productos.filter((p) => p.categoria.trim().toLowerCase() === categoriaNormalizada)
    }

    const inicio = (numeroPagina - 1) * limitePorPagina
    const fin = inicio + limitePorPagina

    return {
        productos: productos.slice(inicio, fin),
        totalProductos: productos.length
    }
}
```

**Análisis dividido en tres fases:**

### Fase 1: arrancar con todos los productos

```js
let productos = Object.values(this.productos)
```

`Object.values(this.productos)` agarra todos los valores del diccionario y los devuelve como array. Si el diccionario era `{1: A, 2: B, 3: C}`, el array es `[A, B, C]`.

Se usa `let` (no `const`) porque vamos a reasignar la variable en cada paso de filtrado.

### Fase 2: aplicar filtros

Cada filtro se aplica **solo si vino en el parámetro `filtros`**:

```js
if (filtros.precioMin !== undefined) {
    productos = productos.filter((p) => p.precio >= filtros.precioMin)
}
```

- Si no vino `precioMin`, el filtro se saltea.
- Si vino, filtra la lista: se queda solo con los productos cuyo precio es ≥ a ese valor.

Lo mismo para `precioMax` (pero con `≤`) y `categoria` (con comparación case-insensitive).

**Después de los tres filtros**, `productos` es la lista filtrada completa. No paginada todavía.

### Fase 3: calcular la porción de la página

```js
const inicio = (numeroPagina - 1) * limitePorPagina
const fin = inicio + limitePorPagina
```

Esta es **la fórmula canónica de paginación**. La explicamos:

- Página 1 con límite 10: inicio = 0, fin = 10 → elementos 0, 1, 2, ..., 9.
- Página 2 con límite 10: inicio = 10, fin = 20 → elementos 10, 11, 12, ..., 19.
- Página 3 con límite 5: inicio = 10, fin = 15 → elementos 10, 11, 12, 13, 14.

En clase, Valen habló de **offset**. El `inicio` ES el offset — es "cuántos elementos saltás antes de empezar a tomar". En el ejemplo de la slide, con offset 4 y limit 5, arrancás en el índice 4 y tomás los 5 siguientes.

```js
return {
    productos: productos.slice(inicio, fin),
    totalProductos: productos.length
}
```

- **`productos.slice(inicio, fin)`** → toma la porción de la lista. `slice(3, 8)` devuelve los elementos en posiciones 3, 4, 5, 6, 7 (no incluye el 8).
- **`totalProductos: productos.length`** → el total de productos **después de filtrar**, no el total del diccionario. Esto es importante: si filtrás por categoría y hay 5 productos de esa categoría, el total es 5, no todos los del diccionario.

### Salida del método

El método devuelve un objeto con dos propiedades:
- `productos` — la lista paginada (la página actual con los filtros aplicados).
- `totalProductos` — el total de productos que matchean los filtros (sin paginar).

Con esos dos datos, el Service calcula `totalPaginas` y devuelve todo al Controller.

---

## 8. ¿Por qué la paginación está en el Repository y no en el Service? 🔴

Esta pregunta la respondió el mismo Valen en clase: *"Lo puse en el repo porque les va a resultar útil cuando usemos Mongoose"*.

Traducido: **en una base de datos real, la paginación se delega al motor de la DB, no se hace en memoria**. Cuando tengas una base de datos con 100.000 productos, traer todos a memoria y después paginar sería absurdo. Le decís a la DB "dame los primeros 10 productos a partir del 20" y la DB hace el trabajo eficientemente con índices.

Mongoose (la biblioteca que van a usar en la entrega 2 para conectarse a MongoDB) tiene paginación integrada. Si ya implementaste la paginación en el Repository, cuando migres a Mongoose solo cambiás **la implementación interna** del Repository (en vez de `Object.values(...).slice(...)`, usás `Model.find().skip().limit()`). El Service no se entera.

Si hubieras puesto la paginación en el Service:

- En memoria: el Service traía todos del Repository y paginaba.
- Con DB: el Service sigue trayendo todos, después paginando. Ineficiente.

Poniendo la paginación en el Repository, la **interfaz pública del Service no cambia**. El Repository puede usar slice hoy y usar `.skip().limit()` mañana, y el Service llama igual.

**Principio general:** las decisiones relacionadas con el almacenamiento (índices, paginación, joins, transacciones) viven en el Repository.

### ¿Los filtros también van en el Repository por la misma razón?

Exacto. En una DB, los filtros se convierten en `WHERE` (SQL) o `.find({ precio: { $gte: 1000 } })` (Mongo). Son responsabilidad del motor. Poniéndolos en el Repository, la abstracción queda limpia.

---

## 9. `guardarTodos` — para el endpoint seed 🟢

```js
guardarTodos(productos) {
    if (!Array.isArray(productos)) {
        throw new BadRequestError("Debe enviar una lista de productos")
    }

    return productos.map((producto) => this.guardar(producto))
}
```

**Qué hace:** itera sobre la lista y llama a `guardar` para cada uno. Devuelve un array con los productos ya con id asignado.

**Detalle:** cada llamada a `guardar` incrementa `nextId`, así que los productos reciben ids secuenciales: 1, 2, 3, 4...

---

## 10. `obtenerTodos` — el método sin paginar 🟢

```js
obtenerTodos() {
    return Object.values(this.productos)
}
```

Devuelve la lista completa, sin filtrar ni paginar. No se usa actualmente en ningún lado (el `findAll` del Controller usa `obtenerPaginados`), pero está ahí como método "por si las moscas".

En una API real habría que tener cuidado con este tipo de métodos: si el diccionario tiene 100.000 elementos, devolverlos todos puede colgar el servidor. Por eso existe la paginación.

---

## 11. Validaciones internas del Repository 🟡

```js
validarProducto(producto) {
    if (!(producto instanceof Producto)) {
        throw new UnprocessableEntityError("El producto es inválido")
    }
}

validarId(id) {
    if (!Number.isInteger(id) || id <= 0) {
        throw new BadRequestError("El id no es válido")
    }
}

validarNombre(nombre) {
    if (typeof nombre !== "string" || nombre.trim().length === 0) {
        throw new BadRequestError("El nombre del producto es obligatorio")
    }
}
```

**Estas validaciones son defensivas, no de negocio.** No chequean "si el precio es mayor a 0" ni "si el nombre tiene al menos 3 caracteres" — eso es responsabilidad del Service y del Domain.

Lo que sí chequean:

- **`validarProducto`:** que lo que te pasen sea efectivamente una instancia de `Producto`, no un objeto literal cualquiera. Esto garantiza que las validaciones del Domain ya pasaron (el objeto fue creado con el constructor).
- **`validarId`:** que el id sea un entero positivo. Protege contra ids inválidos que podrían corromper el diccionario o generar bugs raros.
- **`validarNombre`:** que el nombre sea un string no vacío. Sin eso, `.trim().toLowerCase()` en `obtenerPorNombre` explotaría.

**Estas son las validaciones que protegen la integridad del Repository.** Aunque Service/Domain ya validaron antes, el Repository se defiende por si algún día alguien lo llama directo sin pasar por el Service.

---

## 12. Comparación resumen: clase 3 vs clase 4 🔴

| Aspecto | Clase 3 (array) | Clase 4 (Repository) |
|---|---|---|
| Estructura de datos | Array: `const productos = [...]` | Objeto literal + contador: `{}` y `nextId` |
| Cómo se identifica un producto | Por su índice en el array (0, 1, 2...) | Por un id propio asignado al guardar |
| Borrar un producto | `productos.splice(id, 1)` — corre los índices de los demás | `delete productos[id]` — no afecta a los demás |
| Buscar por nombre | Inline en cada endpoint con `productos.find(...)` | Método `obtenerPorNombre()` del repo |
| Paginación | No existía | Implementada en el repo, con filtros |
| Ubicación de la lógica de acceso | Mezclada con los endpoints en `index.js` | Aislada en `ProductoRepository.js` |
| Cambio a DB real | Habría que reescribir cada endpoint | Solo cambia la implementación del repo |

El Repository es la capa que **más cambia** cuando migras a una base de datos real, y es la que **protege al resto del sistema** de ese cambio.

---

## 13. Para el parcial, si te preguntan 🔴

**¿Qué responsabilidad tiene la capa Repository?**

Encapsular el acceso al medio persistente. Provee una interfaz para guardar, buscar, listar y eliminar datos sin que el resto del sistema sepa cómo están almacenados (memoria, archivo, base de datos). También asigna identificadores a los nuevos registros e implementa paginación y filtros a nivel de almacenamiento.

**¿Por qué la paginación se implementa en el Repository y no en el Service?**

Porque la paginación es una operación de acceso a datos, no una regla de negocio. Con una base de datos real, la paginación se delega al motor (queries `LIMIT`/`OFFSET` en SQL o `.skip().limit()` en Mongo), evitando traer todos los datos a memoria. Implementándola en el Repository, la interfaz pública del Service queda estable: al migrar de memoria a DB solo cambia la implementación interna del Repository.

**¿Qué ventaja tiene usar un diccionario con ids propios en vez de un array con índices?**

Los ids son estables: borrar un producto no afecta los ids de los demás. Con un array, al usar `splice` los índices se corren y los identificadores cambian, lo que rompe la promesa de que un id identifica al mismo objeto permanentemente. Además, con un diccionario el acceso por id es directo (`productos[id]`) sin recorrer el array.

**¿Por qué `obtenerPorId` devuelve null si no encuentra, pero `eliminar` tira error?**

Porque son semánticas distintas. Consultar algo que puede o no existir es una operación válida: el Repository devuelve el dato (null si no hay). Eliminar algo que no existe es inequívocamente un problema: no hay un caso de uso razonable de "elimino pero no pasa nada si no está". Por eso `eliminar` tira `NotFoundError` y el Service lo propaga.

---

## 14. Checkpoint

Antes de pasar al Punto 6, respondete:

1. ¿Qué ventaja tiene usar un diccionario en vez de un array?
2. Explicá qué hace `producto.id ?? this.nextId++` paso por paso.
3. ¿Por qué `obtenerPorId` devuelve null y no tira error?
4. Si vienen 20 productos y el filtro `categoria=Bebidas` deja 7, y el límite por página es 5, ¿qué devuelve `obtenerPaginados` para la página 2?
5. ¿Cuál es la fórmula del `inicio` (offset)?
6. ¿Por qué `obtenerPaginados` devuelve `totalProductos` si ya tenemos la lista en `productos`?
7. Si migras de memoria a MongoDB, ¿qué capa cambia? ¿Y qué capas NO cambian?
8. ¿Qué validaciones hace el Repository y por qué son distintas de las del Service?
9. Si el nombre viene con espacios (`"  Cocacola  "`), ¿qué hace `obtenerPorNombre` al compararlo?
10. En `actualizar` del Service, ¿cómo sabe el Repository que tiene que pisar un producto existente en vez de crear uno nuevo?

---

## 15. Qué viene en el Punto 6

**Punto 6: La capa Domain.** Llegamos al corazón del negocio: las entidades. `Producto.js` y `Descuento.js`. Vas a ver cómo una entidad se auto-valida en el constructor, por qué las reglas de una entidad viven en la entidad (no en el Service), el polimorfismo de descuentos (que conecta directo con Paradigmas), y vamos a hacer un ejercicio de pensamiento con los **dos bugs** que tiene `DescuentoPorCantidad` en el repo. Avisado: uno de esos bugs lo descubrí yo revisando el código. El profe no lo mencionó.

---

**FIN DEL PUNTO 5**
