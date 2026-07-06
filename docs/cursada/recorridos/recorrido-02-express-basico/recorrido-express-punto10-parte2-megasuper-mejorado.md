# Recorrido Express — Punto 10, Parte 2

## MegaSuper mejorado — versión pragmática

> **Sobre este documento:** Esta es la segunda versión del MegaSuper. A diferencia de la Parte 1 (que replicaba la clase con los bugs arreglados), acá vamos un **paso más allá**: mejoras puntuales que hacen el código más profesional, más robusto y más mantenible, **sin salirnos del enfoque de un solo archivo con lista en memoria**. La separación en capas (routes/controllers/services) queda para cuando los profes lo expliquen en la próxima clase. Este archivo muestra lo que podrías escribir vos, hoy, con lo que ya sabés, si pusieras un poco más de oficio.

---

## 1. Qué cambia respecto a la Parte 1

Manteniendo el mismo enfoque general (un archivo, memoria, sin capas), estas son las mejoras:

| Área | Parte 1 | Parte 2 |
|---|---|---|
| **IDs** | Son el índice del array. Frágil (si borrás, todo se corre). | IDs propios, estables, nunca reutilizados. |
| **Búsqueda por id** | `productos[id]` asume que id = índice. | `productos.find(p => p.id === id)`. |
| **Borrado** | `splice` por índice. | Borrado por id real, sin depender de posiciones. |
| **Mensajes de error** | Strings libres, algunos en español, otros en código. | Formato consistente: `{ error: { code, message } }`. |
| **Constantes de errores** | Repetidas como strings mágicos. | Centralizadas en un objeto. |
| **Validación de id numérico** | Inexistente. Si mandan `/abc` explota raro. | Se valida que el id sea un número válido. |
| **Conflictos POST/PUT** | Nombre + categoría. | Solo nombre (más simple y natural). |
| **Mensajes de Zod** | En inglés por default. | Mensajes en español cuando tiene sentido. |

Nada de esto es "avanzado" — todo lo podés aplicar con lo que ya viste en los 9 puntos del recorrido. Son **decisiones de oficio** que mejoran la calidad del código.

---

## 2. `package.json`, `.gitignore` y estructura

Sin cambios respecto a la Parte 1:

```json
{
  "name": "ejercicio-api-rest-2026",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  },
  "type": "module",
  "dependencies": {
    "express": "^5.2.1",
    "zod": "^4.3.6"
  }
}
```

Sigue siendo **un solo archivo `index.js`**. La filosofía es "todo lo que ya sabés, bien aplicado".

---

## 3. `index.js` — versión mejorada

```js
// ============================================================================
// IMPORTS
// ============================================================================

import express from "express";
import { z } from "zod";


// ============================================================================
// CONSTANTES DE CONFIGURACIÓN
// ============================================================================

const PATH_PRODUCTOS_V1 = "/v1/productos";
const PUERTO = 3000;


// ============================================================================
// CONSTANTES DE ERRORES
// ============================================================================
// Centralizo los códigos y mensajes de error para que el resto del código use
// nombres simbólicos en vez de strings mágicos. Si mañana cambio el mensaje,
// lo hago en un solo lugar. También hace más fácil que un cliente entienda
// los errores: el `code` es estable, el `message` es legible.

const ERRORES = {
  PRODUCTO_NO_ENCONTRADO: {
    code: "PRODUCTO_NO_ENCONTRADO",
    message: "No existe un producto con ese id",
  },
  PRODUCTO_YA_EXISTE: {
    code: "PRODUCTO_YA_EXISTE",
    message: "Ya existe un producto con ese nombre",
  },
  ID_INVALIDO: {
    code: "ID_INVALIDO",
    message: "El id debe ser un número entero positivo",
  },
};


// ============================================================================
// SETUP DE LA APP
// ============================================================================

const app = express();
app.use(express.json());


// ============================================================================
// ESQUEMA DE VALIDACIÓN (ZOD)
// ============================================================================
// Uso los `.min()` y `.max()` con un segundo argumento para personalizar los
// mensajes de error en español. Esto mejora la experiencia del cliente: en vez
// de leer "String must contain at least 3 character(s)", lee un mensaje claro.

const productSchema = z.object({
  nombre: z
    .string()
    .min(3, "El nombre debe tener al menos 3 caracteres")
    .max(10, "El nombre debe tener como máximo 10 caracteres"),
  descripcion: z.string(),
  precioBase: z.number().nonnegative("El precio base debe ser mayor o igual a 0"),
  categoria: z.enum(["Bebidas", "Alimentos"], {
    message: "La categoría debe ser Bebidas o Alimentos",
  }),
});


// ============================================================================
// DATOS INICIALES EN MEMORIA
// ============================================================================
// Ahora cada producto tiene un `id` propio (no es su posición en el array).
// Esto lo hace más robusto: si borro el producto id=2, los otros siguen
// teniendo los mismos ids. El id es la identidad del producto.

let productos = [
  { id: 1, nombre: "Coca-Cola", precioBase: 2500, descripcion: "1,5lt", categoria: "Bebidas" },
  { id: 2, nombre: "Harina", precioBase: 1000, descripcion: "1kg", categoria: "Alimentos" },
  { id: 3, nombre: "Fideos", precioBase: 1000, descripcion: "1 paquete", categoria: "Alimentos" },
  { id: 4, nombre: "Aceite", precioBase: 6000, descripcion: "1lt", categoria: "Alimentos" },
];

// Contador para ids nuevos. Arranca en 5 porque ya hay 4 productos iniciales
// con ids del 1 al 4. Siempre incrementa, nunca reutiliza. Un producto borrado
// deja un "hueco" que no se vuelve a ocupar — esto es buena práctica porque
// evita confusiones (un cliente podría tener cacheado un id ya borrado).
let proximoId = 5;


// ============================================================================
// HELPERS
// ============================================================================
// Funciones auxiliares para operaciones comunes. Mantiene los handlers limpios.

/**
 * Parsea y valida un id numérico que llegó como string en una path variable.
 * Devuelve el id como número, o null si no es válido.
 */
function parsearId(idRaw) {
  const id = Number(idRaw);
  // Number.isInteger rechaza NaN, decimales, Infinity, etc.
  // La condición id > 0 asegura que sea positivo.
  if (!Number.isInteger(id) || id <= 0) {
    return null;
  }
  return id;
}

/**
 * Busca un producto por su id en el array. Devuelve el objeto o undefined.
 */
function buscarProductoPorId(id) {
  return productos.find((p) => p.id === id);
}

/**
 * Chequea si ya existe otro producto con el mismo nombre. El parámetro
 * `excluirId` permite excluir un producto del chequeo (útil para PUT/PATCH,
 * donde no queremos que el producto que estamos modificando se acuse a sí
 * mismo de duplicado si no le cambiamos el nombre).
 */
function existeProductoConNombre(nombre, excluirId = null) {
  return productos.some(
    (p) => p.nombre === nombre && p.id !== excluirId
  );
}


// ============================================================================
// RUTA: HEALTHCHECK
// ============================================================================

app.get("/v1/healthcheck", (req, res) => {
  res.json({ status: "ok" });
});


// ============================================================================
// RUTA: GET /v1/productos
// ============================================================================

app.get(PATH_PRODUCTOS_V1, (req, res) => {
  // Convierto el query param a número apenas lo leo, para evitar los problemas
  // de comparación string vs number.
  const precioMenorQue = req.query.precio_lt
    ? Number(req.query.precio_lt)
    : undefined;
  const categoria = req.query.categoria;

  let resultado = productos;

  // Verifico que precioMenorQue sea un número válido antes de usarlo.
  // Si alguien manda ?precio_lt=abc, Number("abc") es NaN, y filtrar con NaN
  // da siempre false (ningún producto pasaría). Mejor ignorar el filtro
  // malformado que devolver array vacío silenciosamente.
  if (precioMenorQue !== undefined && !Number.isNaN(precioMenorQue)) {
    resultado = resultado.filter((p) => p.precioBase < precioMenorQue);
  }

  if (categoria) {
    resultado = resultado.filter((p) => p.categoria === categoria);
  }

  res.json(resultado);
});


// ============================================================================
// RUTA: GET /v1/productos/:id
// ============================================================================

app.get(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  const id = parsearId(req.params.id);

  // Si el id no es un número entero positivo, 400.
  // Es distinto del 404: 404 significa "el id es válido pero no existe
  // ningún producto con ese id"; 400 significa "ni siquiera me mandaste
  // un id válido en formato".
  if (id === null) {
    return res.status(400).json({ error: ERRORES.ID_INVALIDO });
  }

  const producto = buscarProductoPorId(id);

  if (!producto) {
    return res.status(404).json({ error: ERRORES.PRODUCTO_NO_ENCONTRADO });
  }

  res.json(producto);
});


// ============================================================================
// RUTA: POST /v1/productos
// ============================================================================

app.post(PATH_PRODUCTOS_V1, (req, res) => {
  // Validación de formato con Zod.
  const result = productSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({ errors: result.error.issues });
  }

  const datosNuevoProducto = result.data;

  // Regla de negocio: no puede haber dos productos con el mismo nombre.
  // En la Parte 1 el criterio era nombre+categoría, pero es raro que un
  // producto con el mismo nombre pueda estar en categorías distintas.
  // Acá simplificamos a "nombre único".
  if (existeProductoConNombre(datosNuevoProducto.nombre)) {
    return res.status(409).json({ error: ERRORES.PRODUCTO_YA_EXISTE });
  }

  // Creamos el producto con su id propio y lo agregamos.
  const nuevoProducto = {
    id: proximoId,
    ...datosNuevoProducto,
  };
  proximoId++;
  productos.push(nuevoProducto);

  res.status(201).json(nuevoProducto);
});


// ============================================================================
// RUTA: PUT /v1/productos/:id
// ============================================================================
// Reemplaza totalmente los campos de un producto. Mantiene el mismo id.

app.put(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  const id = parsearId(req.params.id);

  if (id === null) {
    return res.status(400).json({ error: ERRORES.ID_INVALIDO });
  }

  const result = productSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({ errors: result.error.issues });
  }

  const productoExistente = buscarProductoPorId(id);

  if (!productoExistente) {
    return res.status(404).json({ error: ERRORES.PRODUCTO_NO_ENCONTRADO });
  }

  const datosActualizados = result.data;

  // Chequeo conflicto de nombre, excluyendo al producto que estoy modificando.
  if (existeProductoConNombre(datosActualizados.nombre, id)) {
    return res.status(409).json({ error: ERRORES.PRODUCTO_YA_EXISTE });
  }

  // Reasigno todos los campos del producto existente.
  // Object.assign(destino, fuente) copia todas las propiedades de fuente a destino.
  // El id no se toca porque no viene en datosActualizados.
  Object.assign(productoExistente, datosActualizados);

  res.json(productoExistente);
});


// ============================================================================
// RUTA: PATCH /v1/productos/:id
// ============================================================================
// Modifica parcialmente un producto. Solo los campos enviados se actualizan.

app.patch(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  const id = parsearId(req.params.id);

  if (id === null) {
    return res.status(400).json({ error: ERRORES.ID_INVALIDO });
  }

  // .partial() marca todos los campos del esquema como opcionales.
  // Así aceptamos bodies con cualquier subconjunto de campos.
  const patchSchema = productSchema.partial();
  const result = patchSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json({ errors: result.error.issues });
  }

  const productoExistente = buscarProductoPorId(id);

  if (!productoExistente) {
    return res.status(404).json({ error: ERRORES.PRODUCTO_NO_ENCONTRADO });
  }

  const cambios = result.data;

  // Si el PATCH incluye un nombre nuevo, chequear conflicto.
  if (cambios.nombre && existeProductoConNombre(cambios.nombre, id)) {
    return res.status(409).json({ error: ERRORES.PRODUCTO_YA_EXISTE });
  }

  // Aplicar solo los cambios presentes. Los otros campos quedan como estaban.
  Object.assign(productoExistente, cambios);

  res.json(productoExistente);
});


// ============================================================================
// RUTA: DELETE /v1/productos/:id
// ============================================================================

app.delete(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  const id = parsearId(req.params.id);

  if (id === null) {
    return res.status(400).json({ error: ERRORES.ID_INVALIDO });
  }

  // findIndex devuelve la posición del producto con ese id, o -1 si no existe.
  const indice = productos.findIndex((p) => p.id === id);

  if (indice === -1) {
    return res.status(404).json({ error: ERRORES.PRODUCTO_NO_ENCONTRADO });
  }

  // Splice en el índice real (que es distinto del id).
  productos.splice(indice, 1);

  res.status(204).send();
});


// ============================================================================
// ARRANQUE DEL SERVIDOR
// ============================================================================

app.listen(PUERTO, () => {
  console.log(`Servidor corriendo en http://localhost:${PUERTO}`);
});
```

---

## 4. Explicación de las mejoras

### 4.1 IDs propios, no índices

En la Parte 1, el id de un producto era su posición en el array. Esto rompe la primera vez que borrás algo del medio:

```
productos = [Coca(0), Harina(1), Fideos(2), Aceite(3)]
DELETE /v1/productos/1    ← borro Harina
productos = [Coca(0), Fideos(1), Aceite(2)]
                            ↑
                  Fideos ahora tiene id=1. Cambió de identidad.
```

Con ids propios:

```
productos = [Coca(id:1), Harina(id:2), Fideos(id:3), Aceite(id:4)]
DELETE /v1/productos/2    ← borro Harina
productos = [Coca(id:1), Fideos(id:3), Aceite(id:4)]
                            ↑
                  Fideos sigue siendo id=3. Su identidad se mantiene.
```

El contador `proximoId` **nunca se decrementa**: si borraste el 2, el próximo producto será el 5, no reutiliza el 2. Esto evita confusiones: un cliente que tenía cacheado "producto 2" no va a obtener otro producto distinto.

### 4.2 Mensajes de error consistentes

En la Parte 1, los errores eran inconsistentes:

```js
res.status(404).json({ error: "No existe un producto con ese ID" });
res.status(409).json({ error: "PRODUCTO_EXISTENTE" });
res.status(409).json({ error: "Ya existe otro producto con ese nombre" });
```

Algunos son strings descriptivos, otros códigos. Un cliente que quiere reaccionar a errores tiene que hacer string matching, que es frágil.

En la Parte 2, el formato es siempre:

```json
{
  "error": {
    "code": "PRODUCTO_NO_ENCONTRADO",
    "message": "No existe un producto con ese id"
  }
}
```

El `code` es la referencia estable (el cliente revisa `error.code === 'PRODUCTO_NO_ENCONTRADO'`). El `message` es para mostrarle al usuario final.

### 4.3 Centralización de errores en un objeto

Todos los errores viven en la constante `ERRORES`. Ventajas:

1. Si hay que cambiar un mensaje, se toca un solo lugar.
2. El código usa nombres simbólicos (`ERRORES.PRODUCTO_NO_ENCONTRADO`) en lugar de repetir strings.
3. Autocompletado del editor te sugiere los errores disponibles cuando empezás a escribir `ERRORES.`.

### 4.4 Helpers para operaciones repetidas

Funciones auxiliares como `parsearId`, `buscarProductoPorId`, `existeProductoConNombre` evitan repetir código en cada endpoint. Cuando veas el mismo chequeo en varios lugares, es señal de que corresponde extraerlo a una función.

### 4.5 Validación explícita del formato del id

La Parte 1 hacía `productos[id]` y confiaba en que la cosa funcionaba por las particularidades de JavaScript con arrays. La Parte 2 valida explícitamente que el id sea un número entero positivo:

```js
if (id === null) {
  return res.status(400).json({ error: ERRORES.ID_INVALIDO });
}
```

La distinción **400 vs 404** es importante:
- **400 Bad Request:** el cliente ni siquiera mandó un id válido (ej: `/productos/abc`). Problema de formato.
- **404 Not Found:** el cliente mandó un id bien formado, pero no hay ningún producto con ese id. Problema de contenido.

### 4.6 Object.assign para aplicar cambios

En la Parte 1, el PUT hacía asignación campo por campo:

```js
productoExistente.nombre = updateData.nombre;
productoExistente.precioBase = updateData.precioBase;
productoExistente.descripcion = updateData.descripcion;
productoExistente.categoria = updateData.categoria;
```

En la Parte 2:

```js
Object.assign(productoExistente, datosActualizados);
```

Una línea hace lo mismo. Si mañana agregás un campo al producto (por ejemplo, `stock`), la Parte 1 requiere agregar una línea más; la Parte 2 funciona sin cambios.

---

## 5. Lo que esta versión TODAVÍA no tiene

Importante marcarlo para que sepas qué queda para la próxima clase y para las entregas siguientes:

| Lo que falta | Cuándo aparece |
|---|---|
| Separación en capas (routes / controllers / services) | Próxima clase — los profes lo explican |
| Persistencia real (base de datos) | Entrega 2 del TP (26/05) |
| Manejo centralizado de errores con middleware | Próximas clases |
| Tests automatizados | Más adelante |
| Frontend | Entrega 3 del TP (16/06) |
| Deploy con Docker | Entrega 4 del TP (07/07) |

Esta versión mejorada está pensada para ser **la versión máxima que podés hacer con un único archivo**. Si querés ir más allá, ya empezás a necesitar las estructuras que los profes van a introducir en clase.

---

## 6. Para qué te sirve este archivo

Dos usos principales:

1. **Referencia de estilo.** Cuando escribas tu propio código para el TP, mirá este archivo para recordar:
   - Cómo centralizar errores.
   - Cómo estructurar los chequeos en cascada.
   - Cómo usar helpers para evitar repetir.
   - Qué código HTTP devolver en cada caso.

2. **Comparación con la Parte 1.** Poner los dos archivos lado a lado te muestra cómo el mismo código puede evolucionar sin cambiar el enfoque, solo mejorando la calidad. Es el tipo de mejora que vas a empezar a ver naturalmente a medida que programes más.

---

## 7. Checklist de buenas prácticas aplicadas

Si mañana tenés que escribir desde cero una API similar, esta es la checklist que podés seguir:

- [ ] Importar Express y Zod.
- [ ] Constantes arriba para paths y puerto.
- [ ] Objeto de errores centralizado.
- [ ] `app = express()` + `app.use(express.json())`.
- [ ] Esquemas de Zod declarados arriba, con mensajes claros.
- [ ] Datos iniciales con ids propios, nunca usando índices.
- [ ] Contador `proximoId` que siempre incrementa.
- [ ] Helpers para operaciones repetidas (parsear id, buscar por id, chequear duplicados).
- [ ] En cada endpoint:
  - [ ] Validar id (si aplica) → 400 si es inválido.
  - [ ] Validar body con Zod (si aplica) → 400 si falla.
  - [ ] Buscar recurso (si aplica) → 404 si no existe.
  - [ ] Chequear reglas de negocio (conflictos) → 409 si aplica.
  - [ ] Ejecutar la operación.
  - [ ] Responder con el código apropiado.
- [ ] Siempre `return res.status(X).json(...)` en los `if` de error.

---

## 8. Qué NO metí acá y por qué

Decisiones conscientes para mantener el foco:

- **No separé en múltiples archivos.** Los profes van a explicar capas en la próxima clase, mejor esperar su enfoque.
- **No usé async/await.** No tenemos base de datos todavía, todo es síncrono. En la entrega 2 va a aparecer.
- **No puse middleware de logging ni de errores.** Los profes los pueden introducir más adelante; por ahora, el código es suficiente sin eso.
- **No agregué tests.** Son parte de entregas siguientes.

La filosofía fue: **todo lo que sabés ahora, bien aplicado**. Sin adelantarme a contenido que todavía no se vio.

---

**FIN DEL PUNTO 10 PARTE 2**
