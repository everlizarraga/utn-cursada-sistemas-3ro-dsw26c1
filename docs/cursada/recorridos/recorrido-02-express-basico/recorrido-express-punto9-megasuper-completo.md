# Recorrido Express — Punto 9

## Armar el MegaSuper completo — lectura del código real

> **Sobre este documento:** Último paso del recorrido. Los 8 puntos anteriores te dieron las herramientas conceptuales. Ahora vamos a leer el **código real de tu repo** (`index.js`) de principio a fin, línea por línea, y cada cosa va a tener sentido. También vamos a marcar los **bugs** que tiene ese código y explicar por qué están mal y cómo se arreglan.

---

## 1. Estructura general del archivo

Así está organizado el `index.js` del repo:

```
Línea 1-2     → Imports (express, zod)
Línea 4       → Constante del path base
Línea 6-7     → Setup de la app + middleware JSON
Línea 9-14    → Esquema Zod de producto
Línea 16-44   → Lista inicial de productos en memoria
Línea 46-50   → Ruta: GET /v1/healthcheck
Línea 52-69   → Ruta: GET /v1/productos (lista con filtros)
Línea 71-79   → Ruta: GET /v1/productos/:id
Línea 81-107  → Ruta: POST /v1/productos (crear)
Línea 109-146 → Ruta: PUT /v1/productos/:id (modificar)
Línea 148-153 → Ruta: DELETE /v1/productos/:id (borrar)
Línea 155-158 → Arrancar el servidor
```

Lo vamos a recorrer en orden.

---

## 2. Setup inicial

```js
import express from "express";
import { z } from "zod";

const PATH_PRODUCTOS_V1 = "/v1/productos";

const app = express();
app.use(express.json());
```

Ya conocés cada línea:
- **Imports** de Express y Zod (puntos 1 y 8).
- **`PATH_PRODUCTOS_V1`**: una constante con el path base. Evita repetir `"/v1/productos"` en 5 rutas distintas. Si mañana deciden cambiar a `/v2/productos`, se toca un solo lugar.
- **`app = express()`**: crea la aplicación Express (punto 2).
- **`app.use(express.json())`**: registra el middleware que parsea bodies JSON (punto 4).

El prefijo `/v1/` en las rutas es **versionado de API**. La idea: si mañana la API cambia de forma incompatible, lanzás `/v2/productos` sin romperle nada a los clientes que todavía usan `/v1/`. En el TP real no lo vas a necesitar (son solo tus propios clientes), pero es buena práctica y así lo pide la cátedra.

---

## 3. El esquema Zod

```js
const productSchema = z.object({
  nombre: z.string().min(3).max(10),
  descripcion: z.string(),
  precioBase: z.number().nonnegative(),
  categoria: z.enum(["Bebidas", "Alimentos"]),
});
```

Declaración del esquema que todo producto debe cumplir (punto 8):
- **`nombre`**: string de 3 a 10 caracteres.
- **`descripcion`**: cualquier string.
- **`precioBase`**: número no negativo (≥ 0).
- **`categoria`**: solo "Bebidas" o "Alimentos".

Este mismo esquema se va a reutilizar en el POST y en el PUT. Declarado una vez, usado en varios lados.

---

## 4. Datos en memoria

```js
const cocaCola = {
  nombre: "Coca-Cola",
  precioBase: 2500,
  descripcion: "1,5lt",
  categoria: "Bebidas",
};
// ... harina, fideos, aceite ...

const productos = [cocaCola, harina, fideos, aceite];
```

Lista inicial de productos. Se guarda como array en memoria — no hay base de datos todavía (eso viene en la entrega 2 del TP).

Como es memoria: **cada vez que reiniciás el servidor, los datos vuelven a los iniciales**. Los cambios (crear, modificar, borrar) se pierden. Es temporal por diseño, solo para la entrega 1 (POC).

Detalle: los productos **no tienen `id` propio**. En el código se usa **la posición en el array como id** (índice 0, 1, 2, 3). Eso está bien para un POC pero es frágil — si borrás un producto del medio, los índices se corren y todo se desordena.

---

## 5. Ruta: healthcheck

```js
app.get("/v1/healthcheck", (req, res) => {
  res.json({
    status: "ok",
  });
});
```

El "¿estás vivo?" clásico. Útil para:
- Verificar manualmente que el servidor arrancó bien.
- Herramientas de monitoreo en producción que periódicamente hacen `GET /healthcheck` para saber si la app está sana.

Simple y funcional. No tiene nada que profundizar.

---

## 6. Ruta: GET /v1/productos (lista con filtros)

```js
app.get(PATH_PRODUCTOS_V1, (req, res) => {
  // query param: precio_lt
  console.log(req.query);
  const precioMenorQue = req.query.precio_lt;
  const categoria = req.query.categoria;
  let productosFiltrados = productos;
  if (precioMenorQue) {
    productosFiltrados = productosFiltrados.filter(
      (p) => p.precioBase < precioMenorQue,
    );
  }
  if (categoria) {
    productosFiltrados = productosFiltrados.filter(
      (p) => p.categoria === categoria,
    );
  }
  res.json(productosFiltrados);
});
```

Exacto ejemplo del punto 5 del recorrido: filtrado con query params.

- **`req.query.precio_lt`** y **`req.query.categoria`** extraen los filtros de la URL.
- Arranca con todos los productos y va aplicando los filtros si están presentes.
- Responde con la lista filtrada.

### 🐛 Bug 1: comparación string vs number

Mirá esta línea:

```js
(p) => p.precioBase < precioMenorQue
```

`precioMenorQue` viene de `req.query`, así que es **string** (punto 5 del recorrido, trampa clave). Pero `p.precioBase` es número. La comparación `número < string` es traicionera en JavaScript: a veces funciona por casualidad, a veces no.

**Arreglo:**

```js
const precioMenorQue = Number(req.query.precio_lt);
```

O dejar la variable como está y convertir en la comparación:

```js
(p) => p.precioBase < Number(precioMenorQue)
```

Cualquiera de las dos resuelve el bug.

---

## 7. Ruta: GET /v1/productos/:id (uno específico)

```js
app.get(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  const id = req.params.id;
  const producto = productos[id];
  if (!producto) {
    res.status(404);
    return;
  }
  res.json(producto);
});
```

Path variable (punto 6 del recorrido). El `:id` es variable, se lee con `req.params.id`.

Nota curiosa: `productos[id]` funciona aunque `id` sea string. JavaScript interpreta `productos["0"]` igual que `productos[0]` por cómo funcionan los arrays. Es una particularidad del lenguaje, no una buena práctica — sería más prolijo hacer `Number(id)`.

### 🐛 Bug 2: respuesta 404 sin cerrar

```js
if (!producto) {
  res.status(404);   // ← solo setea el código, no envía nada
  return;            // ← corta la función, pero la respuesta quedó abierta
}
```

Esto es **exactamente el caso que vimos en el punto 3 del recorrido, sección 9**. `res.status(404)` por sí solo no envía nada: solo setea el código que se usará cuando se envíe la respuesta. El `return` corta la función JavaScript, pero la respuesta HTTP **nunca se cierra**. El cliente queda esperando hasta que se cansa y tira timeout.

**Arreglo:**

```js
if (!producto) {
  return res.status(404).json({ error: "Producto no encontrado" });
}
```

O al menos:

```js
if (!producto) {
  return res.status(404).send();
}
```

Lo importante es que haya un `send()`, `json()` o `end()` que **cierre** la respuesta.

---

## 8. Ruta: POST /v1/productos (crear)

```js
app.post(PATH_PRODUCTOS_V1, (req, res) => {
  const body = req.body;
  const result = productSchema.safeParse(body);
  if (result.error) {
    res.status(400);
    res.json(result.error.issues);
  }

  const nuevoProducto = result.data;

  const productoExistente = productos.find(
    (p) =>
      p.nombre === nuevoProducto.nombre &&
      p.categoria === nuevoProducto.categoria,
  );

  if (productoExistente) {
    res.status(409);
    res.json({
      error: "PRODUCTO_EXISTENTE",
    });
  }

  productos.push(nuevoProducto);
  res.status(201);
  res.json(nuevoProducto);
});
```

Ensambla puntos 7 y 8 del recorrido: leer body, validar con Zod, aplicar regla de negocio, crear.

El flujo correcto sería:
1. Validar el body con Zod → si falla, 400 y cortar.
2. Chequear si ya existe otro con el mismo nombre+categoría → si sí, 409 y cortar.
3. Si todo ok, agregar a la lista y responder 201.

### 🐛 Bug 3: falta `return` en el 400

```js
if (result.error) {
  res.status(400);
  res.json(result.error.issues);
  // ← FALTA return
}

const nuevoProducto = result.data;   // si result.error existía, result.data es undefined
```

Si la validación de Zod falla:
- `res.status(400)` setea el código.
- `res.json(result.error.issues)` envía la respuesta con los errores.
- Pero **la función sigue corriendo**: llega a `const nuevoProducto = result.data` y como `result.error` existía, `result.data` es `undefined`.
- Sigue hasta el final, intenta `productos.push(undefined)` y `res.json(undefined)`, y Express explota con "Cannot set headers after they are sent".

**Arreglo:**

```js
if (result.error) {
  return res.status(400).json(result.error.issues);
}
```

### 🐛 Bug 4: mismo problema en el 409

```js
if (productoExistente) {
  res.status(409);
  res.json({ error: "PRODUCTO_EXISTENTE" });
  // ← FALTA return
}

productos.push(nuevoProducto);   // se ejecuta igual, AGREGA EL DUPLICADO
res.status(201);
res.json(nuevoProducto);         // intenta enviar otra respuesta → crash
```

Exactamente el mismo bug. Si ya existe un producto con el mismo nombre+categoría, Express manda el 409, pero la función sigue corriendo, agrega el duplicado a la lista (contradiciendo el 409 que acabamos de mandar) e intenta mandar otra respuesta.

**Arreglo:**

```js
if (productoExistente) {
  return res.status(409).json({ error: "PRODUCTO_EXISTENTE" });
}
```

### Versión correcta del POST completo

```js
app.post(PATH_PRODUCTOS_V1, (req, res) => {
  const result = productSchema.safeParse(req.body);

  if (result.error) {
    return res.status(400).json(result.error.issues);
  }

  const nuevoProducto = result.data;

  const productoExistente = productos.find(
    (p) => p.nombre === nuevoProducto.nombre && p.categoria === nuevoProducto.categoria,
  );

  if (productoExistente) {
    return res.status(409).json({ error: "PRODUCTO_EXISTENTE" });
  }

  productos.push(nuevoProducto);
  return res.status(201).json(nuevoProducto);
});
```

Tres `return`. El código ahora es correcto y legible.

---

## 9. Ruta: PUT /v1/productos/:id (modificar)

```js
app.put(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  const body = req.body;
  const resultBody = productSchema.safeParse(body);

  if (resultBody.error) {
    res.status(400).json(resultBody.error.issues);
    return;
  }

  const updateData = resultBody.data;
  const id = req.params.id;

  const productoExistente = productos[id];

  if (!productoExistente) {
    res.status(404).json({ error: "No existe un producto con ese ID" });
    return;
  }

  const productoExistenteNombre = productos.find(
    (p, index) =>
      p.nombre === updateData.nombre &&
      p.categoria === updateData.categoria &&
      index != id,
  );

  if (productoExistenteNombre) {
    res.status(409).json({ error: "Ya existe otro producto con ese nombre" });
    return;
  }

  productoExistente.nombre = updateData.nombre;
  productoExistente.precioBase = updateData.precioBase;
  productoExistente.descripcion = updateData.descripcion;
  productoExistente.categoria = updateData.categoria;

  res.status(200).json(productoExistente);
});
```

Este es **el endpoint mejor escrito del archivo**. Juani lo subió por Discord después de la clase, con más cuidado que el código en vivo. Fijate el patrón:

```js
if (algo mal) {
  res.status(...).json({...});
  return;   // ← siempre, siempre, siempre
}
```

Cada validación tiene su `return`. Ningún bug como los del POST.

El flujo:
1. Validar el body con Zod → si falla, 400.
2. Verificar que el id exista → si no, 404.
3. Verificar que no haya otro producto con el mismo nombre+categoría (excluyendo el actual) → si sí, 409.
4. Actualizar los campos del producto existente.
5. Responder 200 con el producto actualizado.

El paso 3 tiene una sutileza linda: al usar `find((p, index) => ... && index != id)`, se asegura de **no contar el producto que estás modificando** como conflicto consigo mismo. Si modificás el producto 2 y no le cambiás el nombre, el código no te tira 409 acusándolo de duplicado con sí mismo. Buena atención al detalle.

(El `index != id` usa `!=` en lugar de `!==` porque `index` es número y `id` es string — el `!=` hace conversión automática. Es funcional pero un poco impreciso; lo correcto sería `index !== Number(id)`.)

---

## 10. Ruta: DELETE /v1/productos/:id (borrar)

```js
app.delete(PATH_PRODUCTOS_V1 + "/:id", (req, res) => {
  const id = req.params.id;
  productos.splice(id, 1);
  res.status(204);
  res.send();
});
```

El más corto:
- **`productos.splice(id, 1)`** borra un elemento de la lista a partir del índice `id`. Es un método de arrays que modifica el array original (no devuelve uno nuevo).
- **`res.status(204).send()`** responde con 204 No Content (DELETE exitoso sin body).

### Observación: no valida si el producto existía

Este DELETE no chequea si el id existe antes de borrar. Si le mandás `DELETE /v1/productos/999`, `splice(999, 1)` simplemente no hace nada (el índice no existe), pero el servidor responde **204 igual**, como si hubiera borrado algo.

En una API de producción esto sería incorrecto: deberías responder 404 si el recurso no existía. Para el TP de la POC es aceptable, pero tenelo en mente para cuando escalen a la entrega 2 con base de datos.

---

## 11. Arranque del servidor

```js
const puerto = 3000;
app.listen(puerto, () => {
  console.log("El servidor inicializo correctamente en el puerto " + puerto);
});
```

Exactamente lo que vimos en el punto 2 del recorrido. El servidor queda escuchando en el puerto 3000.

---

## 12. Resumen de los 4 bugs del repo

| # | Dónde | Qué hace | Arreglo |
|---|---|---|---|
| 1 | GET /productos, línea 60 | Compara string con número en el filtro | `Number(precioMenorQue)` |
| 2 | GET /productos/:id, líneas 74-77 | Responde 404 sin cerrar la respuesta | `return res.status(404).json({...})` |
| 3 | POST /productos, líneas 84-87 | No `return` tras el 400 | Agregar `return` antes de `res.status(400)` |
| 4 | POST /productos, líneas 97-102 | No `return` tras el 409 | Agregar `return` antes de `res.status(409)` |

Un patrón común une los bugs 2, 3 y 4: **olvidarse del `return`** después de responder, o **no cerrar la respuesta** con `send`/`json`/`end`. Si los internalizás, vas a evitar el 90% de los errores comunes en Express.

---

## 13. Comparación mental con lo que escribirías sin Express

Valga el ejercicio mental final: el MegaSuper tiene ~160 líneas de código. Si lo hicieras con el módulo `http` nativo de Node, sin Express, serían fácilmente **500+ líneas**. Y la mayoría serían `if` gigantes para matchear URLs, parsear bodies a mano, setear headers, y manejar todos los casos edge.

Express es el 70% del laburo ya hecho. Zod es el otro 20%. Lo que queda es tu lógica de negocio, que es lo que realmente importa.

Eso es lo que significa tener buenas herramientas: **trabajás en el problema real, no en la plomería**.

---

## 14. Checkpoint final (todo el recorrido)

Si podés responder estas preguntas sin dudar, el objetivo del recorrido está cumplido:

1. ¿Qué es Express y qué te ahorra comparado con Node puro?
2. Explicá qué hace cada línea del setup mínimo: `const app = express()`, `app.use(express.json())`, `app.listen(3000, ...)`.
3. Si definís `app.get('/productos/:id', (req, res) => {...})`:
   - ¿Qué hay en `req.params.id`?
   - ¿Qué hay en `req.query.filtro` si el cliente pide `/productos/3?filtro=X`?
   - ¿Qué hay en `req.body` si es un GET sin body?
4. ¿Por qué siempre se pone `return` después de responder en un `if`?
5. ¿Cuál es la diferencia entre `res.status(404)` y `res.status(404).json({})`?
6. ¿Para qué sirve Zod? ¿Qué te devuelve `safeParse` cuando falla?
7. ¿Por qué `express.json()` se registra antes de las rutas?
8. Si un cliente manda un POST con un body que pasa la validación de Zod pero el nombre del producto ya existe:
   - ¿Qué código HTTP respondés?
   - ¿Por qué no lo maneja Zod?
9. En el MegaSuper, ¿por qué el PUT está mejor escrito que el POST?
10. Mirá el código del repo y señalá mentalmente los 4 bugs. ¿Los identificás sin mirar este apunte?

---

## 15. Próximos pasos

Con el recorrido terminado, ya tenés la base para:

1. **Entender cualquier código de Express** que te muestren — en clase, en el TP, en Stack Overflow.
2. **Escribir tu propia API** desde cero sin copiar ciegamente.
3. **Debuggear** los bugs más comunes (sin `return`, sin cerrar la respuesta, comparación de tipos).
4. **Avanzar con la entrega 1 del TP (POC)** con confianza real, no aparente.

Cuando hayas digerido los 9 puntos, avisame. Ahí sí podemos generar los entregables formales de la semana 3 (apunte maestro, complemento, autoevaluación, bitácora) con el mismo contenido pero condensado y en formato oficial del proyecto.

Y si en algún punto del recorrido algo no te cerró, volvé al archivo correspondiente con preguntas puntuales. Mejor resolverlas ahora que arrastrarlas al TP.

---

**FIN DEL PUNTO 9 — FIN DEL RECORRIDO**
