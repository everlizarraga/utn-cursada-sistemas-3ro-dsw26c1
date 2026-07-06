# Recorrido Capas — Punto 4

## La capa Service

> **Sobre este documento:** Cuarto punto del recorrido. Acá entramos al cerebro orquestador del sistema: `ProductoService.js`. Es la capa que coordina los casos de uso llamando al Domain y al Repository. También es donde se da un cambio de estilo importante respecto a clase 3: en clase 3 validabas con Zod, en clase 4 Valen lo hace a mano con funciones `validarX()` que tiran errores personalizados. No es que uno esté mal y el otro bien — son dos enfoques válidos, y explicamos por qué.
>
> **De dónde venís:** Del Punto 3 sabés que el Controller delega al Service. Ahora vemos qué hace el Service cuando lo llaman.

---

## 1. Qué hace un Service 🔴

El Service es el **orquestador de casos de uso**. Cada método del Service corresponde a una operación de negocio: "crear producto", "actualizar producto", "listar con filtros", "eliminar producto". Y cada operación implica una secuencia de pasos coordinados.

Valen lo resumió así en clase: **el Service separa el "cómo se hace algo" del "cuándo y en qué orden se hace".**

- **El "cómo" vive en el Domain.** Cómo se instancia un Producto, cómo se calcula su precio final, cómo se aplica un descuento — eso lo resuelven las entidades del Domain.
- **El "cuándo y en qué orden" vive en el Service.** Cuándo hay que validar, cuándo hay que chequear duplicados, cuándo hay que instanciar, cuándo hay que persistir — ese es el flujo del caso de uso, y lo decide el Service.

### Responsabilidades concretas del Service

1. **Validar reglas de negocio** que no son propias de una sola entidad. Por ejemplo: "no puede haber dos productos con el mismo nombre". Esa es una regla que involucra a la lista completa, no a un producto individual — es responsabilidad del Service.
2. **Orquestar los pasos del caso de uso.** Llamar al Repository para traer datos, al Domain para instanciar entidades, al Repository de nuevo para persistir.
3. **Lanzar errores de negocio** cuando algo no cumple las reglas (tira `ConflictError`, `NotFoundError`, etc.).
4. **Devolver el resultado** al Controller en un formato útil (producto creado, lista paginada con metadata, etc.).

### Qué NO hace

- **No sabe de HTTP.** Nunca toca `req`, `res`, status codes. Si le pasás directamente `numeroPagina = 1` o `datosProducto = {...}`, hace su trabajo.
- **No accede a los datos directamente.** Todo lo que es lectura o escritura pasa por el Repository.
- **No tiene las reglas de cada entidad.** Esas están en el Domain (por ejemplo, "el precio debe ser mayor a 0" es regla del Producto, no del Service).

---

## 2. Anatomía general del archivo

```js
// server/services/ProductoService.js

import { Producto } from "../domain/Producto.js"
import { BadRequestError, ConflictError, NotFoundError, UnprocessableEntityError } from "../errors/AppError.js"
import { ProductoRepository } from "../repositories/ProductoRepository.js";

export class ProductoService {
    constructor({ productoRepository = new ProductoRepository() } = {}) {
        this.productoRepository = productoRepository;
    }

    // Métodos de casos de uso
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

Estructura predecible: constructor con DI igual que el Controller, métodos de casos de uso (uno por cada acción del dominio), y métodos de validación auxiliares.

---

## 3. El pivote: de Zod a validaciones a mano 🔴

Este es el cambio de estilo más grande respecto a clase 3. Vale la pena detenerse.

### Cómo lo hacías en clase 3

```js
const productSchema = z.object({
  nombre: z.string().min(3).max(10),
  descripcion: z.string(),
  precioBase: z.number().nonnegative(),
  categoria: z.enum(["Bebidas", "Alimentos"]),
});

app.post(PATH_PRODUCTOS_V1, (req, res) => {
  const result = productSchema.safeParse(req.body);
  if (result.error) {
    return res.status(400).json(result.error.issues);
  }
  // ... validaciones adicionales de negocio (nombre duplicado) ...
  productos.push(result.data);
  res.status(201).json(result.data);
});
```

**Esto funciona bien y es limpio.** Zod hace el heavy lifting de validar tipos, rangos, enums. Vos escribís un schema y punto.

### Cómo lo hace Valen en clase 4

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

**Más verboso, pero:**

- **Ningún import externo.** No dependés de Zod.
- **Total control sobre los mensajes de error.** Podés personalizar cada uno.
- **Separás los errores por tipo.** Algunos son `BadRequestError` (body mal formado → 400), otros son `UnprocessableEntityError` (datos del body correctos en forma pero mal en contenido → 422). Con Zod, todo era 400.
- **Te integra con la jerarquía de errores del sistema.** Los errores que tira se mapean automáticamente en `manejarError` del Controller.

### ¿Por qué Valen eligió este estilo?

Valen lo dijo en clase: *"Zod está muy bueno, pero yo lo preferí hacer a mano"*. Hay dos razones prácticas:

1. **Control fino sobre la semántica.** En una API real, podés querer distinguir "esto está mal formado" (400) de "esto está bien formado pero viola una regla" (422). Con Zod mezclado con tus errores, hay que hacer esa distinción afuera. A mano te queda más explícito.

2. **No sumar dependencia.** Zod es una gran biblioteca, pero es una dependencia más. Para una app chica, a veces está bien hacerlo a mano.

### ¿Tenés que elegir uno?

**Para la materia: seguimos lo de Valen** (a mano con errores personalizados). Esa es la regla de oro: el profe es quien evalúa, y el parcial va a tomar el estilo que se enseñó.

**Para un proyecto personal:** usá Zod si querés velocidad, usá a mano si querés control. Se pueden combinar también (Zod para validar formato de input + validaciones a mano para reglas de negocio).

**Lo que NO tirás a la basura:** tu conocimiento de Zod de clase 3 sigue siendo útil. El profe no te va a evaluar contra Zod, pero entenderlo te suma para proyectos propios.

---

## 4. `obtenerTodos` — el caso de uso "listar con filtros y paginación" 🔴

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

**Análisis:**

1. **Defaults en el destructuring.** `{ numeroPagina = 1, limitePorPagina = 10, filtros = {} } = {}` aplica defaults si el caller no pasa algo. Defensa en profundidad: el Controller ya valida, pero el Service también se protege.

2. **`validarPaginacion` y `validarFiltros`.** Duplican la validación del Controller. Esto NO es redundancia innecesaria: es defensa en profundidad. Si el Service se usa desde otro lugar que no sea este Controller, las validaciones siguen protegiendo.

3. **`this.productoRepository.obtenerPaginados(...)`.** Le pedís al Repository los productos ya paginados y filtrados. El Repository devuelve un objeto con la página actual y el total. Lo vas a ver en el Punto 5.

4. **Cálculo de `totalPaginas`.** `Math.ceil(total / limit)`. Si hay 47 productos con límite 10: `ceil(47/10) = 5` páginas. Caso especial: si hay 0 productos, `totalPaginas = 0` (en vez de `ceil(0/10) = 0`, que daría lo mismo, pero es más explícito tenerlo con el ternario).

5. **Return con toda la metadata.** Devuelve un objeto con los productos, los parámetros usados, y los totales. El Controller después envuelve esto en la response.

### ¿Por qué la paginación se calcula acá y no en el Controller?

Porque es una **regla de negocio** cómo se calcula "el total de páginas". El Controller solo presenta. El Service calcula. Si mañana querés cambiar la lógica (por ejemplo, "el total es `floor` en vez de `ceil` porque la última página incompleta no cuenta"), lo cambiás en un solo lugar.

---

## 5. `obtenerPorId` — el caso más simple 🟡

```js
obtenerPorId(id) {
    this.validarEnteroPositivo(id, "Id")

    const producto = this.productoRepository.obtenerPorId(id)

    if (!producto) {
        throw new NotFoundError("Producto no encontrado")
    }

    return producto
}
```

**Análisis:**

1. **Validar el id.** Que sea un entero positivo. Si no, tira `BadRequestError`.
2. **Pedir al repo.** El repo devuelve el producto o `null`.
3. **Si es `null`, tirar `NotFoundError`.** Esto es la forma en la que el Service "devuelve 404" sin saber que existe el concepto de HTTP. El `NotFoundError` después se mapea a 404 en el Controller.
4. **Si existe, devolverlo.**

**Cosa importante:** el Service no devuelve `null` ni `undefined`. **Siempre devuelve el producto, o tira un error.** Eso le simplifica la vida al Controller, que solo tiene que preocuparse por el happy path (producto existe → devolver) o delegarle a `manejarError` (producto no existe → se convirtió en 404).

Si el Service devolviera `null`, el Controller tendría que escribir:

```js
// ❌ Menos elegante
const producto = service.obtenerPorId(id);
if (!producto) return res.status(404).json({...});
return res.status(200).json({...producto});
```

En vez de:

```js
// ✓ Con errores
const producto = service.obtenerPorId(id);
return res.status(200).json({...producto});
// (si no existe, se cayó por el catch y lo maneja manejarError)
```

**Principio:** cuando una operación puede "fallar por ausencia", tirar error es más limpio que devolver null/undefined.

---

## 6. `crear` — el caso de uso más rico 🔴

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

**Tres pasos ordenados:**

1. **Validar forma de datos** (tipos, longitudes, rangos de valores).
2. **Validar regla de negocio** (nombre no duplicado).
3. **Instanciar la entidad.** El `new Producto(...)` dispara las validaciones del Domain (las que vas a ver en el Punto 6).
4. **Persistir** usando el Repository.

**¿Por qué el orden importa?**

- La **validación de forma** viene primero porque es la más barata. Si los datos están malformados, ni siquiera tiene sentido consultar el Repository para chequear duplicados.
- La **validación de nombre duplicado** va después, pero antes de instanciar. Evita crear una entidad que después no vas a poder guardar.
- La **instanciación** viene tercera. El Domain tiene sus propias validaciones (por si algo se nos escapó arriba). Si algo está mal, tira error antes de llegar a persistir.
- **Persistir** al final. Una vez que está todo validado y la entidad está armada, se guarda.

**Principio:** fallar lo antes posible (fail fast). Mientras más rápido detectás un error, menos recursos gastás en vano.

---

## 7. `validarDatosProducto` 🔴

Ya la mostramos arriba al comparar con Zod. La repetimos con comentarios:

```js
validarDatosProducto(datosProducto) {
    // 1. El objeto existe y es un objeto real.
    if (!datosProducto || typeof datosProducto !== "object" || Array.isArray(datosProducto)) {
        throw new BadRequestError("Los datos del producto son inválidos")
    }

    const { nombre, precio, cantidad, categoria } = datosProducto

    // 2. El nombre es un string con al menos 3 caracteres.
    if (typeof nombre !== "string" || nombre.trim().length < 3) {
        throw new UnprocessableEntityError("El nombre del producto debe tener al menos 3 caracteres")
    }

    // 3. El precio es un número finito mayor a 0.
    if (!Number.isFinite(precio) || precio <= 0) {
        throw new UnprocessableEntityError("El precio debe ser mayor a 0")
    }

    // 4. La cantidad es un entero mayor a 0.
    if (!Number.isInteger(cantidad) || cantidad <= 0) {
        throw new UnprocessableEntityError("La cantidad debe ser un entero mayor a 0")
    }

    // 5. La categoría es un string con al menos 3 caracteres.
    if (typeof categoria !== "string" || categoria.trim().length < 3) {
        throw new UnprocessableEntityError("La categoría debe tener al menos 3 caracteres")
    }
}
```

**Detalles finos:**

- **`Number.isFinite(x)` vs `typeof x === "number"`**: `Number.isFinite` devuelve `false` para `NaN`, `Infinity`, `-Infinity`. `typeof` devuelve `"number"` para todos ellos. Por eso `isFinite` es más seguro.
- **`Number.isInteger(x)`**: devuelve `true` solo para enteros. `Number.isInteger(3.5)` es `false`. Útil para cantidades (no tiene sentido "2.3 coca-colas").
- **`.trim().length < 3`**: `trim` quita espacios al principio y al final. Así `"   "` no pasa como nombre válido.
- **`BadRequestError` para el chequeo inicial, `UnprocessableEntityError` para los demás.** Razón: si el objeto no es ni siquiera un objeto, la request está mal formada (400). Si el objeto está bien pero algún campo no cumple las reglas de negocio, es "no procesable" (422).

---

## 8. `validarNombreDisponible` — la validación de unicidad 🔴

```js
validarNombreDisponible(nombre, idActual = null) {
    const productoExistente = this.productoRepository.obtenerPorNombre(nombre)
    const existeProductoConMismoNombre = productoExistente && productoExistente.id !== idActual

    if (existeProductoConMismoNombre) {
        throw new ConflictError("Ya existe un producto con el mismo nombre")
    }
}
```

**Análisis:**

- **Busca en el repo un producto con ese nombre.** Puede devolver un producto o `null`.
- **Si existe Y no es el "actual" (en el caso de update):** conflicto.

### ¿Para qué el parámetro `idActual`?

Para no acusar al propio producto de duplicado cuando se hace un **update**.

Imaginate que estás actualizando el producto con id 5, y no cambiás el nombre. Si `validarNombreDisponible` buscara el nombre y dijera "ya existe un producto con ese nombre", estaría detectando al propio producto 5 como duplicado. Absurdo.

Pasando `idActual = 5`, la función sabe "el que ya existe con id 5 soy yo, no es un conflicto". Solo grita si el nombre choca con **otro** producto.

En el caso de **create**, no hay producto actual — por eso `idActual = null` es el default.

---

## 9. `validarFiltros` y `validarPaginacion` 🟡

```js
validarFiltros({ precioMin, precioMax, categoria } = {}) {
    if (precioMin !== undefined && precioMin <= 0) {
        throw new BadRequestError("precioMin debe ser mayor a 0")
    }
    if (precioMax !== undefined && precioMax <= 0) {
        throw new BadRequestError("precioMax debe ser mayor a 0")
    }
    if (precioMin !== undefined && precioMax !== undefined && precioMin > precioMax) {
        throw new BadRequestError("precioMin no puede ser mayor que precioMax")
    }
    if (categoria !== undefined && (typeof categoria !== "string" || categoria.trim().length === 0)) {
        throw new BadRequestError("La categoría debe ser una cadena de texto no vacía")
    }
}

validarPaginacion(numeroPagina, limitePorPagina) {
    this.validarEnteroPositivo(numeroPagina, "Numero de página")
    this.validarEnteroPositivo(limitePorPagina, "Límite por página")
}

validarEnteroPositivo(numero, parametro) {
    if (!Number.isInteger(numero) || numero <= 0) {
        throw new BadRequestError(`${parametro} debe ser un entero positivo`)
    }
}
```

**Notable:** `validarFiltros` valida también la **coherencia entre filtros** (`precioMin` no puede ser mayor a `precioMax`). No es solo validar cada uno por separado: algunas reglas son cruzadas. Esto es parte de la lógica de negocio del "caso de uso listar".

---

## 10. `actualizar` — un caso de uso con truco 🔴

```js
actualizar(id, datosProducto) {
    this.validarEnteroPositivo(id, "Id")
    this.validarDatosProducto(datosProducto)

    const productoExistente = this.obtenerPorId(id)
    this.validarNombreDisponible(datosProducto.nombre, id)

    const productoActualizado = new Producto(
        datosProducto.nombre,
        datosProducto.precio,
        datosProducto.cantidad,
        datosProducto.categoria
    )

    productoActualizado.id = productoExistente.id
    return this.productoRepository.guardar(productoActualizado)
}
```

**Paso a paso:**

1. Validar que el id sea un entero positivo.
2. Validar la forma de los datos nuevos.
3. **Buscar el producto existente** (si no existe, `obtenerPorId` tira `NotFoundError` → 404).
4. **Validar nombre disponible con el `id` actual** para no acusarse a sí mismo (caso trucho explicado en el punto 8).
5. **Crear un nuevo Producto** con los datos actualizados. Esto dispara las validaciones del Domain.
6. **Copiar el id** del existente al nuevo (para que al guardar, pise al existente en el repo).
7. Llamar al repo para guardar.

### ¿Por qué crear un Producto nuevo y no mutar el existente?

Podrías hacerlo así también:

```js
productoExistente.nombre = datosProducto.nombre;
productoExistente.precio = datosProducto.precio;
// ... etc
return this.productoRepository.guardar(productoExistente);
```

Pero hay dos razones para crear uno nuevo:

1. **Las validaciones del Domain se disparan en el constructor.** Si creás una instancia nueva, pasa por el constructor y valida todo. Si mutás atributos, te salteás las validaciones.
2. **Es más defensivo.** Si algo falla en el medio (por ejemplo, al validar el descuento), el producto existente no quedó mutado. Si fallabas en la mutación, ibas a dejar el producto original corrupto en memoria.

---

## 11. `eliminar` — corto pero completo 🟢

```js
eliminar(id) {
    this.validarEnteroPositivo(id, "Id")
    this.obtenerPorId(id)

    return this.productoRepository.eliminar(id)
}
```

**Análisis:**

1. Validar el id.
2. **`obtenerPorId(id)`**: esto tiene doble función. Primera, validar que el producto exista (si no, tira `NotFoundError`). Segunda, devolver el producto — pero acá ni siquiera guardamos ese resultado. Solo lo usamos por su efecto secundario de tirar error si no existe.
3. Pedirle al repo que elimine. El repo devuelve el producto eliminado.

**Detalle:** el Service no guarda el producto en una variable `productoExistente` ni nada. Confía en que si `obtenerPorId` no tiró error, el producto existe. Después el repo hace su trabajo.

---

## 12. `crearVarios` — el método del endpoint seed 🟢

```js
crearVarios(listaProductos) {
    if (!Array.isArray(listaProductos) || listaProductos.length === 0) {
        throw new BadRequestError("Debe enviar una lista de productos no vacía")
    }

    const productos = listaProductos.map((datos) => {
        this.validarDatosProducto(datos)
        this.validarNombreDisponible(datos.nombre)
        return new Producto(datos.nombre, datos.precio, datos.cantidad, datos.categoria)
    })

    return this.productoRepository.guardarTodos(productos)
}
```

**Análisis:**

1. Validar que llegue una lista no vacía.
2. **Para cada producto en la lista:** validar sus datos, validar nombre no duplicado, instanciar. Si alguno falla, el `map` lanza error y corta todo.
3. **Guardar todos** usando `guardarTodos` del repo.

**Detalle:** si el sexto producto de la lista tiene un nombre duplicado, el método tira error **antes** de guardar el séptimo. Es **todo o nada**: o se guardan los 10, o se tira error y no se guarda ninguno.

Esa semántica no está 100% garantizada porque no hay transacción real (estamos en memoria), pero el patrón está ahí. Con una base de datos real, usarías una transacción para asegurar atomicidad.

---

## 13. ¿Validación del Service duplica la del Domain? 🟡

Esta es la pregunta que hizo Fede al final de la clase. Es importante.

Mirá: el **Service** valida:
- `if (typeof nombre !== "string" || nombre.trim().length < 3)` — tipos y longitudes.
- `if (!Number.isFinite(precio) || precio <= 0)` — tipos y rangos.

El **Domain** (`Producto.js`) también valida en su constructor:
- `if (typeof nombre !== "string" || nombre.trim().length === 0)` — que sea string no vacío.
- `if (!Number.isFinite(precio) || precio <= 0)` — mismo chequeo que Service.

**¿Se duplica? Parcialmente sí. ¿Está mal? No necesariamente.**

### Por qué no está mal

Es **defensa en profundidad**. El Service valida *antes* de instanciar (fail fast: te ahorra crear un objeto que después no vas a poder usar). El Domain valida en el constructor como **última línea de defensa**: si algún día alguien crea un `new Producto(...)` sin pasar por el Service (por ejemplo, un script, un test, otro Service), las validaciones del Domain siguen protegiendo a la entidad.

### Por qué sí hay un tema

Que las reglas estén en dos lugares significa que si cambiás una (por ejemplo, "el nombre ahora debe tener al menos 5 caracteres"), tenés que cambiarla en dos lugares. Es fácil olvidarse de uno.

### Cómo lo piensa la industria

Hay dos escuelas:

- **Escuela "purista":** solo valida el Domain. El Service confía en que el constructor va a tirar error si hay problema. Ventaja: una sola fuente de verdad. Desventaja: no aprovechás fail fast (a veces querés cachear un error antes, con mensajes específicos).
- **Escuela "pragmática":** valida en las dos capas. El Service valida rápido para dar mensajes útiles al cliente, el Domain valida en el constructor para garantizar invariantes. Ventaja: mensajes claros y seguridad. Desventaja: duplicación.

**Valen (y la cátedra):** pragmática. Valida en las dos capas.

### Lo que dijo Fede en clase

> *"Al principio siempre hay un gris. A veces cuesta decidir dónde validar y cuándo validar. Lo importante ahora va a ser que valides. Cuando lo hagas, te vas a dar cuenta, vas a empezar a oler si una validación acá te resulta rara."*

Traducción: **no te obsesiones con el dónde perfecto.** Validá donde tenga sentido. Con la práctica se afina el criterio. El TP no se evalúa por dónde pusiste una validación exacta — se evalúa por que estén las validaciones que corresponden.

### Mi recomendación práctica para el TP

- **Forma de los datos recibidos (tipos, faltantes, de más):** Controller o Service.
- **Reglas de negocio que afectan a una entidad individual (precio positivo, nombre no vacío):** Domain.
- **Reglas de negocio que involucran a la lista (nombre único):** Service.
- **Si dudás, poné la validación en el Service y agregá una en el Domain.** Estás a salvo.

---

## 14. Para el parcial, si te preguntan 🔴

**¿Qué responsabilidad tiene la capa Service?**

Orquestar los casos de uso del negocio. Para cada caso de uso (crear, actualizar, eliminar, listar), coordina la secuencia de pasos: valida reglas de negocio, llama al Domain para instanciar entidades, llama al Repository para persistir o leer datos, y devuelve el resultado. Separa el "cómo se hace algo" (en el Domain) del "cuándo y en qué orden" (en el Service).

**¿Qué diferencia hay entre validar en el Service y validar en el Domain?**

El Service valida reglas que involucran el contexto del caso de uso (por ejemplo, "no debe haber otro producto con este nombre" requiere mirar la lista completa). El Domain valida invariantes propios de una entidad individual (por ejemplo, "el precio debe ser mayor a 0"). Además, el Service hace fail fast para detectar errores antes de instanciar, y el Domain valida en el constructor para garantizar que ninguna entidad se cree en estado inválido.

**¿Por qué usar errores personalizados en vez de `throw new Error("...")` a secas?**

Porque el error lleva información semántica. Un `NotFoundError` no es lo mismo que un `BadRequestError` — el Controller puede distinguirlos con `instanceof` y traducirlos a códigos HTTP distintos (404 vs 400). Con un `Error` genérico, todos los errores se verían iguales y no podrías mapearlos correctamente.

**Si una validación se repite en el Service y en el Domain, ¿está mal?**

No necesariamente. Es defensa en profundidad: el Service valida antes para dar mensajes claros rápidamente, y el Domain valida en el constructor para garantizar que ninguna entidad se cree en estado inválido, aun si el Service es bypasseado. La desventaja es que hay que mantener la regla en dos lugares.

---

## 15. Checkpoint

Antes de pasar al Punto 5, respondete:

1. ¿Qué significa que el Service "orquesta casos de uso"? Dá un ejemplo.
2. Explicá la frase "separar el cómo del cuándo".
3. Comparando clase 3 (Zod) con clase 4 (a mano): ¿qué ventaja tiene cada enfoque?
4. En `crear`, ¿por qué se valida ANTES de instanciar el Producto?
5. En `actualizar`, ¿para qué sirve el parámetro `idActual` en `validarNombreDisponible`?
6. ¿Por qué `obtenerPorId` tira error si no existe, en vez de devolver null?
7. ¿Qué hace `crearVarios` si uno de los productos de la lista es inválido?
8. Explicá con tus palabras por qué hay validaciones en Service y en Domain que parecen duplicadas.
9. Si tuvieras que armar un `UsuarioService` para la entrega 2, ¿qué métodos tendría? ¿Qué validaciones harías?
10. ¿Qué diferencia semántica hay entre `BadRequestError` y `UnprocessableEntityError`?

---

## 16. Qué viene en el Punto 5

**Punto 5: La capa Repository.** Entramos al almacén. Vas a ver cómo se implementa la persistencia en memoria con un diccionario y un contador `nextId`, por qué en clase 4 se usa diccionario en vez del array de clase 3, cómo funciona la paginación por dentro (con filtros), y por qué Valen decidió poner la paginación en el Repository y no en el Service.

---

**FIN DEL PUNTO 4**
