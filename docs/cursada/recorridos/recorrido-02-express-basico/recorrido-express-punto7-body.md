# Recorrido Express — Punto 7

## POST con body → `req.body`

> **Sobre este documento:** Séptimo paso del recorrido. Vimos query params (punto 5) y path variables (punto 6). Ahora toca la **tercera forma** de recibir datos del cliente: el **body** de la petición. Es la que se usa para mandar datos cuando **creás o modificás** un recurso.

---

## 1. Qué es el body

Una petición HTTP puede tener tres partes principales:

```
POST /productos HTTP/1.1           ← línea de solicitud (método + ruta)
Content-Type: application/json     ← headers (metadatos)

{"nombre": "Pepsi", "precio": 1500}  ← BODY (cuerpo)
```

El **body** es el contenido principal del mensaje. Es donde viajan los **datos pesados**: el objeto que querés crear, las modificaciones que querés aplicar, los datos de un formulario.

### Cuándo hay body y cuándo no

| Método | ¿Lleva body? |
|---|---|
| GET | No (o casi nunca — convención) |
| POST | Sí, para mandar los datos del recurso a crear |
| PUT | Sí, para mandar los datos completos actualizados |
| PATCH | Sí, para mandar solo los cambios |
| DELETE | No (generalmente) |

GET y DELETE no usan body: toda la info que necesitan va en path + query. Cuando querés que el cliente **te entregue datos**, usás POST, PUT o PATCH, y esos datos viajan en el body.

---

## 2. Qué formato tiene el body

El body es **texto crudo**. Puede venir en cualquier formato:

- JSON (el estándar moderno).
- XML (más viejo).
- Formato de formulario HTML (`nombre=Juan&edad=30`).
- Archivos binarios (para subir imágenes).
- Texto plano.

El cliente te avisa en qué formato viene con el header `Content-Type`. El más común es:

```
Content-Type: application/json
```

En la materia **siempre** vas a trabajar con JSON.

---

## 3. Recordatorio crucial: el middleware `express.json()`

Ya lo vimos en el punto 4 del recorrido, pero es el momento de ponerlo a trabajar. **Sin el middleware `express.json()`, `req.body` no existe.**

El body, cuando llega al servidor, viene como string crudo:

```
{"nombre":"Pepsi","precio":1500}
```

Eso es **texto**, no un objeto. El middleware `express.json()`:
1. Detecta que el header es `application/json`.
2. Lee el string del body.
3. Lo parsea con `JSON.parse()`.
4. Guarda el resultado (ya como objeto) en `req.body`.

Sin el middleware, te olvidás del punto 4: `req.body` sería `undefined`.

### La línea mágica

Siempre, al principio de tu servidor, antes de las rutas:

```js
const app = express();
app.use(express.json());   // ← esta
```

Sin esa línea, ningún POST/PUT/PATCH va a funcionar bien.

---

## 4. Ejemplo mínimo: crear un producto

```js
import express from 'express';

const app = express();
app.use(express.json());   // ← imprescindible

const productos = [];

app.post('/productos', (req, res) => {
  // El body ya viene parseado, gracias al middleware
  const nuevoProducto = req.body;

  console.log('Me mandaron:', nuevoProducto);

  // Lo agrego a la lista en memoria
  productos.push(nuevoProducto);

  // Respondo con 201 Created y el producto creado
  res.status(201).json(nuevoProducto);
});

app.get('/productos', (req, res) => {
  res.json(productos);
});

app.listen(3000);
```

### Cómo probarlo con Postman

1. Creás una request `POST http://localhost:3000/productos`.
2. En la pestaña **Body**, seleccioná `raw` y elegí el formato `JSON`.
3. Pegás algo así:

```json
{
  "nombre": "Pepsi",
  "precioBase": 2500,
  "categoria": "Bebidas"
}
```

4. Le das Send.

El servidor responde con `201 Created` y el JSON del producto creado. Si después hacés `GET /productos`, vas a ver el producto en la lista.

---

## 5. Ejemplo más completo: crear con validación a mano

Acabamos de hacer un POST que **acepta lo que le manden sin validar nada**. Peligroso: el cliente podría mandarte cualquier cosa.

```json
{ "hola": "chau" }                           // sin nombre, sin precio
{ "nombre": "", "precio": -1000 }            // nombre vacío, precio negativo
{ "nombre": "x", "precio": "no un número" }  // tipos incorrectos
```

Para evitar guardar basura, hay que **validar** el body antes de aceptarlo. Veamos una validación a mano:

```js
app.post('/productos', (req, res) => {
  const { nombre, precioBase, categoria } = req.body;

  // Validación manual campo por campo
  if (!nombre || typeof nombre !== 'string') {
    return res.status(400).json({ error: 'nombre es requerido y debe ser string' });
  }
  if (nombre.length < 3 || nombre.length > 10) {
    return res.status(400).json({ error: 'nombre debe tener entre 3 y 10 caracteres' });
  }
  if (typeof precioBase !== 'number' || precioBase < 0) {
    return res.status(400).json({ error: 'precioBase debe ser un número no negativo' });
  }
  if (!['Bebidas', 'Alimentos'].includes(categoria)) {
    return res.status(400).json({ error: 'categoria debe ser Bebidas o Alimentos' });
  }

  // Si llegamos acá, está todo bien
  productos.push({ nombre, precioBase, categoria });
  res.status(201).json({ nombre, precioBase, categoria });
});
```

Funciona, pero mirá qué engorroso: **10 líneas de validación** para 3 campos. Si tuvieras 10 campos, serían 30+ líneas. Y cada nueva regla (mínimo, máximo, formato, etc.) suma más código.

Este es el motivo por el que existe **Zod**, que es el punto 8 del recorrido. Zod te deja hacer lo mismo en 4 líneas declarativas. Pero primero era importante que vieras **el problema** — para que cuando veas la solución, te guste.

---

## 6. Dos patrones de extracción del body

Las dos formas que vas a ver en el código son equivalentes:

### Opción A: acceder por propiedad

```js
app.post('/productos', (req, res) => {
  const nombre = req.body.nombre;
  const precio = req.body.precioBase;
  // ...
});
```

### Opción B: destructuring

```js
app.post('/productos', (req, res) => {
  const { nombre, precioBase, categoria } = req.body;
  // ...
});
```

La opción B es más moderna y prolija, pero ambas funcionan igual. Usá la que te resulte más cómoda.

---

## 7. Qué pasa si el body llega malformado

Si el cliente manda algo que no es JSON válido (por ejemplo, se olvidó una coma), el middleware `express.json()` **detecta el error** y responde automáticamente con `400 Bad Request` antes de que tu handler se ejecute. No tenés que manejar ese caso.

Si el cliente manda JSON válido pero **semánticamente incorrecto** (por ejemplo, un campo faltante), eso **sí** es responsabilidad tuya validarlo — como vimos arriba.

---

## 8. Combinando todo: POST con path variable + body

Un patrón habitual: actualizar un recurso específico. Se combina path variable (para identificar) + body (para los datos nuevos).

```js
app.put('/productos/:id', (req, res) => {
  const id = Number(req.params.id);          // identificación del recurso
  const nuevosData = req.body;               // datos a modificar

  const producto = productos.find(p => p.id === id);
  if (!producto) {
    return res.status(404).json({ error: 'No encontrado' });
  }

  // Aplico los cambios (sin validación por ahora)
  producto.nombre = nuevosData.nombre;
  producto.precioBase = nuevosData.precioBase;
  producto.categoria = nuevosData.categoria;

  res.json(producto);
});
```

Ahora ya tenés las tres formas de input en un solo endpoint: el `id` viene por path, los datos por body. No se pisan entre sí, cada uno vive en su lugar.

---

## 9. Las tres formas, vista de conjunto

| Forma | Ejemplo | Acceso | Uso típico |
|---|---|---|---|
| **Query param** | `?precio_lt=1500&categoria=X` | `req.query.campo` | Filtros |
| **Path variable** | `/productos/:id` | `req.params.campo` | Identificar recurso |
| **Body** | JSON en el cuerpo | `req.body.campo` | Crear/modificar datos |

Y un ejemplo que las combina todas:

```
PUT /productos/7?notificar=true
Content-Type: application/json

{"nombre": "Pepsi", "precioBase": 2000}
```

En tu handler tendrías:

```js
req.params.id === "7"              // identificación del recurso
req.query.notificar === "true"     // opción extra
req.body === { nombre: "Pepsi", precioBase: 2000 }   // datos nuevos
```

Cada forma cumple un rol distinto. No se pisan.

---

## 10. Forma mental

> **El body es el "paquete pesado" que el cliente te manda cuando quiere crear o modificar algo. Llega como texto en formato JSON y es `express.json()` (como middleware) el que lo convierte en un objeto JavaScript accesible desde `req.body`. Validar el contenido del body es tu responsabilidad, no de Express.**

---

## Checkpoint rápido

Antes de avanzar al punto 8:

1. ¿Qué métodos HTTP llevan body típicamente? ¿Y cuáles no?
2. Si te olvidás de registrar `app.use(express.json())`, ¿qué valor tiene `req.body` en un POST? ¿Por qué?
3. ¿Cuál es la diferencia entre un body que llega malformado (JSON inválido) y un body con campos faltantes? ¿Quién maneja cada caso?
4. Si un cliente hace `PUT /productos/7` con body `{nombre: "X"}`, ¿qué parte de la petición accedés con `req.params.id` y cuál con `req.body.nombre`?
5. ¿Por qué validar a mano campo por campo se vuelve insostenible rápidamente?

---

## Qué viene después

**Punto 8 del recorrido: "Zod — validación de bodies como adultos"** — en el punto 7 viste que validar a mano es un quilombo. Ahora vas a ver cómo Zod te deja declarar el **esquema de lo que esperás** y la validación la hace él. Es la última pieza antes de ensamblar todo el MegaSuper en el punto 9.

---

**FIN DEL PUNTO 7**
