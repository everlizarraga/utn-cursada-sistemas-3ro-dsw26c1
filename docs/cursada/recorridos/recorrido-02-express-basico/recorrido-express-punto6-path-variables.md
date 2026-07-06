# Recorrido Express — Punto 6

## Path variables → `req.params`

> **Sobre este documento:** Sexto paso del recorrido. Ya vimos los query params en el punto 5. Ahora toca la **segunda forma** de recibir datos del cliente: las **path variables**, que van dentro del path de la URL. Se usan para identificar un recurso específico.

---

## 1. Qué es una path variable

Mirá estas URLs:

```
GET /productos/3
GET /productos/5
GET /productos/42
```

Las tres tienen la misma **estructura**: `/productos/<algo>`. Ese `<algo>` cambia: en un caso es `3`, en otro `5`, en otro `42`. Es un **valor variable** dentro del path. A eso le decimos **path variable** (o *path parameter*, o *variable de ruta*).

Otros ejemplos cotidianos:

```
GET /usuarios/37                    ← usuario con id 37
GET /posts/hola-mundo               ← post con slug "hola-mundo"
DELETE /productos/7                 ← borrar producto 7
PUT /usuarios/100/direcciones/2     ← dirección 2 del usuario 100
```

La idea central: **las path variables identifican un recurso específico dentro de una colección**.

---

## 2. Cómo se define una path variable en Express

Cuando definís una ruta en Express, marcás las partes variables con `:` seguido de un nombre:

```js
app.get('/productos/:id', (req, res) => {
  // ...
});
```

Ese `:id` le dice a Express: *"Esta parte del path es una variable, capturala y llamala `id`."*

El nombre `id` es **elección tuya**. Podés ponerle cualquier cosa:

```js
app.get('/productos/:productoId', ...)
app.get('/productos/:codigo', ...)
app.get('/productos/:xyz', ...)   // funciona pero feo
```

La convención de la industria es usar `:id` cuando es un identificador genérico, o un nombre más específico cuando tiene sentido (por ejemplo `:slug` para URLs tipo blog).

---

## 3. Cómo leerla en el handler: `req.params`

Express te parsea la path variable y la deja disponible en **`req.params`**, un objeto donde la clave es el nombre que pusiste después del `:`.

Ejemplo completo:

```js
app.get('/productos/:id', (req, res) => {
  const id = req.params.id;
  console.log('Buscando producto con id:', id);
  res.json({ id: id, mensaje: 'Este es el producto' });
});
```

Si el cliente hace `GET /productos/7`, `req.params` vale:

```js
{ id: "7" }
```

Y `req.params.id` vale `"7"`.

Observación importante (igual que con query params): **los valores en `req.params` también vienen como strings, siempre**. Si necesitás un número, convertí:

```js
const id = Number(req.params.id);
```

---

## 4. Múltiples path variables

Podés tener más de una en la misma ruta:

```js
app.get('/usuarios/:userId/direcciones/:direccionId', (req, res) => {
  const userId = req.params.userId;
  const direccionId = req.params.direccionId;
  res.json({ userId, direccionId });
});
```

Si el cliente pide `GET /usuarios/100/direcciones/2`:

```js
req.params = { userId: "100", direccionId: "2" }
```

Esto se llama **recurso anidado**: "la dirección 2 del usuario 100". Es una forma de expresar relaciones entre entidades dentro del path. En el MegaSuper no lo vas a necesitar, pero es bueno saber que existe por si aparece en el parcial o en alguna discusión en clase.

---

## 5. Ejemplo completo: obtener un producto por id

Agreguémoslo al ejemplo que venimos armando:

```js
import express from 'express';

const app = express();
app.use(express.json());

const productos = [
  { id: 1, nombre: 'Coca', precioBase: 2500 },
  { id: 2, nombre: 'Harina', precioBase: 1000 },
  { id: 3, nombre: 'Fideos', precioBase: 1200 },
];

app.get('/productos/:id', (req, res) => {
  // Path variable → string, la convierto a número para comparar
  const id = Number(req.params.id);

  // Busco el producto en la lista
  const producto = productos.find(p => p.id === id);

  // Si no existe, devuelvo 404
  if (!producto) {
    return res.status(404).json({ error: 'Producto no encontrado' });
  }

  // Si existe, lo devuelvo
  res.json(producto);
});

app.listen(3000);
```

Casos a probar:

| Petición | Respuesta |
|---|---|
| `GET /productos/1` | `200` — `{ id: 1, nombre: "Coca", ... }` |
| `GET /productos/3` | `200` — `{ id: 3, nombre: "Fideos", ... }` |
| `GET /productos/99` | `404` — `{ error: "Producto no encontrado" }` |
| `GET /productos/abc` | `404` — `{ error: "Producto no encontrado" }` (porque `Number("abc")` es `NaN`, y ningún `p.id === NaN` matchea) |

Fijate que usamos `return` después del `res.status(404).json(...)`, tal como vimos en el punto 3 del recorrido. Sin ese `return`, el código seguiría de largo e intentaría ejecutar el último `res.json(producto)`, tirando el error clásico de "headers already sent".

---

## 6. Cuándo usar path variable vs query param

Esta pregunta suele confundir. La regla práctica:

| Usá path variable | Usá query param |
|---|---|
| Para identificar **un recurso específico** | Para filtrar, ordenar o modificar una búsqueda |
| `GET /productos/3` | `GET /productos?categoria=Bebidas` |
| `DELETE /usuarios/100` | `GET /usuarios?edad_min=18` |
| `PUT /posts/42` | `GET /posts?orden=fecha` |

### Ejemplo comparativo

Imaginate que querés:

- **"Traeme el producto 7"** → path variable: `GET /productos/7`
- **"Traeme los productos baratos"** → query param: `GET /productos?precio_lt=1000`
- **"Traeme el producto 7, que quiero verlo en formato XML"** → ambas cosas: `GET /productos/7?formato=xml`

Las path variables son **parte de la identidad** del recurso. Los query params son **modificadores** de la consulta.

### Una excepción interesante

A veces tenés *filtros que parecen path variables*. Por ejemplo: "traeme todos los posts del usuario 7". Dos formas válidas:

1. Recurso anidado: `GET /usuarios/7/posts`
2. Filtro: `GET /posts?userId=7`

Las dos son legítimas. La primera enfatiza la **relación** (posts del usuario); la segunda es un filtro más. En la materia cualquiera de las dos es aceptable. En la industria depende del estilo del equipo.

---

## 7. Qué pasa si la URL no matchea

Supongamos que definiste:

```js
app.get('/productos/:id', (req, res) => { ... });
```

¿Qué pasa con estas peticiones?

| Petición | Qué hace Express |
|---|---|
| `GET /productos/7` | Matchea → ejecuta el handler con `req.params.id = "7"` |
| `GET /productos` | **No matchea** (le falta el segmento `:id`) → 404 |
| `GET /productos/7/algo-mas` | **No matchea** (hay un segmento extra) → 404 |
| `GET /otra-ruta/7` | **No matchea** (el path fijo es distinto) → 404 |

Express es estricto: la URL tiene que coincidir exactamente en estructura. Si querés manejar `GET /productos` por separado, necesitás otra ruta:

```js
app.get('/productos', (req, res) => { ... });       // lista completa
app.get('/productos/:id', (req, res) => { ... });   // uno específico
```

Las dos conviven sin conflicto porque Express las distingue por la estructura del path.

---

## 8. Path variables opcionales (solo dato)

A veces vas a ver este tipo de sintaxis:

```js
app.get('/productos/:id?', ...)
```

El `?` al final hace que `:id` sea **opcional**. Si el cliente pide `GET /productos`, el handler se ejecuta igual, con `req.params.id === undefined`. No lo vas a usar en el TP, pero si lo ves por ahí, ya sabés qué es.

---

## 9. Forma mental

> **Una path variable es una parte de la URL que varía. Se define con `:nombre` en la ruta y se lee con `req.params.nombre` en el handler. Sirve para identificar un recurso específico. Como los query params, siempre llega como string — si necesitás número, convertí.**

---

## 10. Tres formas de recibir datos (vista comparada)

Ya llevás dos de tres:

| Forma | Dónde va | Cómo se accede | Sirve para |
|---|---|---|---|
| **Query param** | Después del `?` | `req.query.nombre` | Filtrar, ordenar, paginar |
| **Path variable** | Dentro del path con `:` | `req.params.nombre` | Identificar recurso |
| **Body** | Cuerpo de la petición | `req.body.nombre` | Crear/modificar datos |

La tercera (body) viene en el próximo punto del recorrido.

---

## Checkpoint rápido

Antes de avanzar al punto 7:

1. ¿Cuál es la diferencia entre una path variable y un query param? ¿Cuándo usás cada una?
2. Si definís la ruta `app.get('/usuarios/:userId', ...)` y el cliente pide `GET /usuarios/42`, ¿qué vale `req.params`?
3. ¿Por qué convertís las path variables a número cuando corresponde? ¿En qué formato llegan siempre?
4. ¿Qué pasa si el cliente pide `GET /productos` pero solo tenés definida `GET /productos/:id`?
5. Si quisieras obtener "la dirección 3 del usuario 5", ¿cómo diseñarías la ruta?

---

## Qué viene después

**Punto 7 del recorrido: "POST con body → `req.body`"** — la tercera y última forma de recibir datos del cliente. Esta es la más importante porque es la que usás cuando el cliente te manda **datos para crear un recurso** (por ejemplo, los datos de un producto nuevo).

---

**FIN DEL PUNTO 6**
