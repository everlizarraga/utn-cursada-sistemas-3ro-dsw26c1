# Recorrido Express — Punto 10, Parte 1

## MegaSuper corregido — versión fiel a la clase

> **Sobre este documento:** Este archivo es una versión de referencia del `index.js` del MegaSuper tal como se vio en clase, con **los 4 bugs arreglados** y el endpoint **PATCH agregado** (que no se vio en clase pero se espera en el TP). No incorpora mejoras más allá de lo necesario — estructura igual a la de clase, mismas variables, mismo enfoque de un único archivo con lista en memoria. Pensalo como "lo que debería haber sido el código de clase si hubiera estado prolijo". En la **Parte 2** de este mismo punto vas a encontrar la misma app pero con mejoras pragmáticas (ids propios, consistencia, etc).

---

## 1. Contexto

En el punto 9 del recorrido analizamos el `index.js` real del repo y encontramos 4 bugs:

1. Comparación string vs number en el filtro de precios.
2. Respuesta 404 sin cerrar la respuesta en GET `/:id`.
3. Falta de `return` después del 400 en POST.
4. Falta de `return` después del 409 en POST.

Este archivo es la versión con esos 4 bugs corregidos, manteniendo todo lo demás **idéntico** al código de clase. Además se suma el endpoint `PATCH` para que tengas referencia completa del CRUD.

---

## 2. `package.json`

Sin cambios respecto al repo original:

```json
{
  "name": "ejercicio-api-rest-2026",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "type": "module",
  "dependencies": {
    "express": "^5.2.1",
    "zod": "^4.3.6"
  }
}
```

Recordatorio: `"type": "module"` habilita la sintaxis `import` moderna. `node --watch` reinicia el servidor al cambiar archivos, sin necesidad de nodemon.

---

## 3. `.gitignore`

También sin cambios:

```
node_modules/
```

---

## 4. `index.js` — código completo con comentarios

```js
// ============================================================================
// IMPORTS
// ============================================================================

// Importo Express: el framework que maneja el servidor HTTP por debajo.
import express from "express";

// Importo Zod: biblioteca de validación de esquemas. Usamos el objeto `z`
// como punto de entrada para construir schemas.
import { z } from "zod";


// ============================================================================
// CONSTANTES DE CONFIGURACIÓN
// ============================================================================

// Guardo el path base en una constante para no repetirlo en 5 rutas distintas.
// Si mañana versiono a /v2/productos, toco un solo lugar.
const PATH_PRODUCTOS_V1 = "/v1/productos";


// ============================================================================
// SETUP DE LA APP
// ============================================================================

// Creo la aplicación Express. Esto es el objeto central al que le voy a
// registrar rutas, middlewares y configuración.
const app = express();

// Registro el middleware que parsea bodies JSON: lee el texto crudo que llega
// en las peticiones POST/PUT/PATCH y lo convierte en un objeto JS accesible
// desde req.body. Sin esta línea, req.body sería undefined.
app.use(express.json());


// ============================================================================
// ESQUEMA DE VALIDACIÓN (ZOD)
// ============================================================================

// Este esquema declara cómo debe verse un producto válido.
// Se reutiliza en POST, PUT y PATCH.
const productSchema = z.object({
  nombre: z.string().min(3).max(10),
  descripcion: z.string(),
  precioBase: z.number().nonnegative(),
  categoria: z.enum(["Bebidas", "Alimentos"]),
});


// ============================================================================
// DATOS INICIALES EN MEMORIA
// ============================================================================

// Productos inicializados como objetos literales. Se guardan en el array
// `productos`, que actúa como "base de datos" temporal. Al reiniciar el
// servidor, se resetea a estos valores.

const cocaCola = {
  nombre: "Coca-Cola",
  precioBase: 2500,
  descripcion: "1,5lt",
  categoria: "Bebidas",
};

const harina = {
  nombre: "Harina",
  precioBase: 1000,
  descripcion: "1kg",
  categoria: "Alimentos",
};

const fideos = {
  nombre: "fideos",
  precioBase: 1000,
  descripcion: "1 paquete",
  categoria: "Alimentos",
};

const aceite = {
  nombre: "aceite",
  precioBase: 6000,
  descripcion: "1lt",
  categoria: "Alimentos",
};

// Lista de productos: los ids son las posiciones en el array (0, 1, 2, 3...).
const productos = [cocaCola, harina, fideos, aceite];


// ============================================================================
// RUTA: HEALTHCHECK
// ============================================================================

// Endpoint simple para verificar que el servidor está vivo.
// Útil para pruebas manuales y herramientas de monitoreo.
app.get("/v1/healthcheck", (req, res) => {
  res.json({ status: "ok" });
});


// ============================================================================
// RUTA: GET /v1/productos
// ============================================================================
// Lista todos los productos, con filtros opcionales por query params:
//   ?precio_lt=NUMERO  → solo productos con precioBase menor a ese valor
//   ?categoria=TEXTO   → solo productos de esa categoría

app.get(PATH_PRODUCTOS_V1, (req, res) => {
  // req.query siempre trae strings. Si me mandan ?precio_lt=1500,
  // `req.query.precio_lt` es el string "1500", no el número 1500.
  // Por eso hay que convertir explícitamente a Number para comparar bien.
  // ⬅ CORREGIDO (Bug 1): antes comparaba string con number, resultados raros.
  const precioMenorQue = req.query.precio_lt
    ? Number(req.query.precio_lt)
    : undefined;
  const categoria = req.query.categoria;

  // Arranco con la lista completa y voy filtrando según qué query params vinieron.
  let productosFiltrados = productos;

  if (precioMenorQue !== undefined) {
    productosFiltrados = productosFiltrados.filter(
      (p) => p.precioBase < precioMenorQue,
    );
  }

  if (categoria) {
    productosFiltrados = productosFiltrados.filter(
      (p) => p.categoria === categoria,
    );
  }

  // Si ningún producto matchea, devuelvo array vacío con 200 (NO 404).
  // 404 sería solo si el recurso no existiera, no si el filtro no encontró nada.
  res.json(productosFiltrados);
});


// ============================================================================
// RUTA: GET /v1/productos/:id
// ============================================================================
// Obtiene un producto específico por su id (que es el índice en el array).

app.get(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  // Path variables también llegan como string. Acá no convierto a Number
  // porque productos[id] funciona igual (JS interpreta "0" como 0 en arrays).
  const id = req.params.id;
  const producto = productos[id];

  // ⬅ CORREGIDO (Bug 2): antes hacía `res.status(404); return;`, lo cual no
  // enviaba respuesta y dejaba la petición colgada. Ahora cerramos con .json().
  if (!producto) {
    return res.status(404).json({ error: "Producto no encontrado" });
  }

  res.json(producto);
});


// ============================================================================
// RUTA: POST /v1/productos
// ============================================================================
// Crea un nuevo producto. Valida el body con Zod y chequea que no exista
// otro producto con el mismo nombre+categoría.

app.post(PATH_PRODUCTOS_V1, (req, res) => {
  // Paso 1: validar el formato del body con Zod.
  const result = productSchema.safeParse(req.body);

  // ⬅ CORREGIDO (Bug 3): falta el return, seguía ejecutando código con
  // result.data = undefined, rompía todo. Ahora return + json en una línea.
  if (!result.success) {
    return res.status(400).json(result.error.issues);
  }

  const nuevoProducto = result.data;

  // Paso 2: validación de regla de negocio — no duplicar nombre+categoría.
  // Zod no hace esto porque depende del estado actual del array, no del formato.
  const productoExistente = productos.find(
    (p) =>
      p.nombre === nuevoProducto.nombre &&
      p.categoria === nuevoProducto.categoria,
  );

  // ⬅ CORREGIDO (Bug 4): mismo problema que Bug 3, faltaba return. Sin él,
  // el código seguía, agregaba el duplicado e intentaba responder dos veces.
  if (productoExistente) {
    return res.status(409).json({ error: "PRODUCTO_EXISTENTE" });
  }

  // Paso 3: si todo ok, agregar a la lista y responder 201 Created.
  productos.push(nuevoProducto);
  res.status(201).json(nuevoProducto);
});


// ============================================================================
// RUTA: PUT /v1/productos/:id
// ============================================================================
// Modifica TODOS los campos de un producto existente.
// Espera el objeto completo en el body (si falta un campo, Zod falla).

app.put(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  // Paso 1: validar el body contra el esquema.
  const result = productSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json(result.error.issues);
  }

  const updateData = result.data;
  const id = req.params.id;

  // Paso 2: verificar que exista un producto con ese id.
  const productoExistente = productos[id];

  if (!productoExistente) {
    return res.status(404).json({ error: "No existe un producto con ese ID" });
  }

  // Paso 3: verificar que no haya OTRO producto con el mismo nombre+categoría.
  // El `index != id` excluye al producto actual del chequeo (si no cambias el
  // nombre, no queremos que el producto se acuse a sí mismo de duplicado).
  const productoConMismoNombre = productos.find(
    (p, index) =>
      p.nombre === updateData.nombre &&
      p.categoria === updateData.categoria &&
      index != id,
  );

  if (productoConMismoNombre) {
    return res.status(409).json({ error: "Ya existe otro producto con ese nombre" });
  }

  // Paso 4: aplicar los cambios sobre el producto existente.
  // Como es el mismo objeto, mutarlo actualiza también la lista.
  productoExistente.nombre = updateData.nombre;
  productoExistente.precioBase = updateData.precioBase;
  productoExistente.descripcion = updateData.descripcion;
  productoExistente.categoria = updateData.categoria;

  res.status(200).json(productoExistente);
});


// ============================================================================
// RUTA: PATCH /v1/productos/:id
// ============================================================================
// Modifica PARCIALMENTE un producto. A diferencia del PUT, acepta un body con
// solo los campos que querés cambiar. Los no enviados se mantienen como están.
//
// NOTA: Este endpoint no se vio en clase. Lo agrego acá como referencia porque
// forma parte del CRUD completo de REST y puede aparecer en el parcial.

app.patch(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  // Para PATCH necesitamos un esquema que acepte que cualquier campo falte.
  // .partial() de Zod hace exactamente eso: marca todos los campos como opcionales.
  const patchSchema = productSchema.partial();
  const result = patchSchema.safeParse(req.body);

  if (!result.success) {
    return res.status(400).json(result.error.issues);
  }

  const updateData = result.data;
  const id = req.params.id;

  const productoExistente = productos[id];

  if (!productoExistente) {
    return res.status(404).json({ error: "No existe un producto con ese ID" });
  }

  // Si viene nombre en el patch, validar que no choque con otro producto.
  // Si no viene nombre, no hace falta chequear.
  if (updateData.nombre !== undefined) {
    const categoriaAChequear = updateData.categoria ?? productoExistente.categoria;
    const productoConMismoNombre = productos.find(
      (p, index) =>
        p.nombre === updateData.nombre &&
        p.categoria === categoriaAChequear &&
        index != id,
    );

    if (productoConMismoNombre) {
      return res.status(409).json({ error: "Ya existe otro producto con ese nombre" });
    }
  }

  // Aplicar solo los campos que vinieron en el body.
  // Object.assign copia propiedades desde updateData a productoExistente.
  // Los campos no presentes en updateData quedan como estaban.
  Object.assign(productoExistente, updateData);

  res.status(200).json(productoExistente);
});


// ============================================================================
// RUTA: DELETE /v1/productos/:id
// ============================================================================
// Elimina un producto del array.

app.delete(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  const id = req.params.id;

  // Chequeo que exista antes de borrar, para responder 404 si no existe.
  // (En el código original de clase no se chequeaba, pero es buena práctica.)
  if (!productos[id]) {
    return res.status(404).json({ error: "No existe un producto con ese ID" });
  }

  // splice(indice, cantidad) remueve elementos del array, empezando en `indice`
  // y borrando `cantidad` elementos. Modifica el array original.
  productos.splice(id, 1);

  // 204 No Content: la operación fue exitosa pero no hay body para devolver.
  // send() sin argumentos cierra la respuesta sin cuerpo.
  res.status(204).send();
});


// ============================================================================
// ARRANQUE DEL SERVIDOR
// ============================================================================

const puerto = 3000;
app.listen(puerto, () => {
  console.log("El servidor inicializó correctamente en el puerto " + puerto);
});
```

---

## 5. Tabla de endpoints

Resumen de todos los endpoints implementados, para referencia rápida:

| Método | Ruta | Qué hace | Códigos de respuesta |
|---|---|---|---|
| GET | `/v1/healthcheck` | Verifica que el servidor esté vivo | 200 |
| GET | `/v1/productos` | Lista productos con filtros opcionales | 200 |
| GET | `/v1/productos/:id` | Obtiene un producto por id | 200, 404 |
| POST | `/v1/productos` | Crea un producto nuevo | 201, 400, 409 |
| PUT | `/v1/productos/:id` | Reemplaza todos los campos de un producto | 200, 400, 404, 409 |
| PATCH | `/v1/productos/:id` | Modifica parcialmente un producto | 200, 400, 404, 409 |
| DELETE | `/v1/productos/:id` | Elimina un producto | 204, 404 |

---

## 6. Resumen de las correcciones

Comparado con el código real del repo, los cambios son:

| # | Endpoint | Problema original | Arreglo |
|---|---|---|---|
| 1 | GET `/productos` | Comparación string < number sin convertir | `Number(req.query.precio_lt)` |
| 2 | GET `/productos/:id` | 404 sin cerrar respuesta (`res.status(404); return;`) | `return res.status(404).json({...})` |
| 3 | POST `/productos` | Falta `return` después del 400 | Agregado |
| 4 | POST `/productos` | Falta `return` después del 409 | Agregado |
| 5 | PATCH `/productos/:id` | No estaba implementado | Agregado |
| 6 | DELETE `/productos/:id` | No validaba si el producto existía | Ahora responde 404 si no existe |

---

## 7. El patrón recurrente que hay que tatuarse

Si mirás los 4 bugs del archivo original, **todos** eran la misma familia de error: olvidarse de `return` después de responder, o responder sin cerrar la respuesta.

La regla que te evita el 90% de los bugs de Express:

> **En cualquier `if` que termine respondiendo al cliente, la respuesta debe:**
> 1. **Cerrar la respuesta** (con `.json()`, `.send()`, o `.end()`).
> 2. **Retornar de la función** (con `return` antes o como parte de la expresión).

Patrón canónico:

```js
if (algoNoVa) {
  return res.status(CODIGO).json({ error: "mensaje" });
}
```

Si te tatuás eso, evitás la mayoría de errores estúpidos cuando escribís tu propio TP.

---

## 8. Cómo probarlo

Con el servidor corriendo (`npm run dev`), podés probar cada endpoint con Postman o con curl:

```bash
# Healthcheck
curl http://localhost:3000/v1/healthcheck

# Listar todos los productos
curl http://localhost:3000/v1/productos

# Filtrar por precio máximo
curl "http://localhost:3000/v1/productos?precio_lt=2000"

# Filtrar por precio Y categoría
curl "http://localhost:3000/v1/productos?precio_lt=2000&categoria=Alimentos"

# Obtener producto por id
curl http://localhost:3000/v1/productos/0

# Crear un producto
curl -X POST http://localhost:3000/v1/productos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Pepsi","descripcion":"1,5lt","precioBase":2500,"categoria":"Bebidas"}'

# Modificar totalmente un producto
curl -X PUT http://localhost:3000/v1/productos/0 \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Sprite","descripcion":"2lt","precioBase":2700,"categoria":"Bebidas"}'

# Modificar parcialmente un producto
curl -X PATCH http://localhost:3000/v1/productos/0 \
  -H "Content-Type: application/json" \
  -d '{"precioBase":3000}'

# Eliminar un producto
curl -X DELETE http://localhost:3000/v1/productos/0
```

---

## 9. Qué querías tener con este archivo

Este documento cumple el propósito de ser tu **referencia rápida del MegaSuper bien hecho**. Cuando en el futuro necesites recordar:

- Cómo se arma un CRUD completo en Express.
- Qué patrón usar para validar con Zod.
- Cómo estructurar una ruta con varios chequeos en cadena.
- Qué código HTTP corresponde a cada situación.

Venís acá y tenés todo junto, en un solo archivo, con comentarios que te explican cada decisión.

Para una versión con mejoras adicionales (ids propios en vez de índices, mejor consistencia de mensajes de error, más patterns), mirá la **Parte 2** de este mismo punto.

---

**FIN DEL PUNTO 10 PARTE 1**
