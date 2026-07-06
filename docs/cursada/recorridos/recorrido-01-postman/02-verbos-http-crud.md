# 📘 02 — Verbos HTTP y CRUD

> **Qué vas a aprender acá:** los cinco verbos HTTP fundamentales (GET, POST, PUT, PATCH, DELETE), cuándo usar cada uno, y cómo aplicarlos con Postman. Vas a hacer un CRUD completo sobre una API pública.

> **Pre-requisito:** haber leído el [capítulo 01](./01-primeros-pasos.md) y tener una colección `JSONPlaceholder - Práctica` vacía creada.

---

## 2.1 Breve repaso conceptual

Antes de mandar requests, asegurate de tener esto claro (lo más probable es que lo hayas visto en la semana 2 de teoría):

- **REST** es un estilo de arquitectura para APIs. Las URLs describen **recursos** (sustantivos), no acciones. `/posts` está bien, `/obtenerPosts` no.
- Los **verbos HTTP** definen la acción sobre el recurso.
- El mapeo verbo → operación CRUD:

```
┌──────────┬────────────┬──────────────────────────────────┐
│  VERBO   │   CRUD     │   DESCRIPCIÓN                    │
├──────────┼────────────┼──────────────────────────────────┤
│  GET     │  Read      │  Leer (no modifica nada)         │
│  POST    │  Create    │  Crear un recurso nuevo          │
│  PUT     │  Update    │  Reemplazar recurso completo     │
│  PATCH   │  Update    │  Modificar parcialmente          │
│  DELETE  │  Delete    │  Eliminar un recurso             │
└──────────┴────────────┴──────────────────────────────────┘
```

🔴 **Central:** GET y DELETE **no llevan body**. POST, PUT y PATCH **sí**.

> 💬 **Para el parcial:** "Muere un gatito bebé cada vez que alguien hace un GET con body" — frase literal de los profes. Si necesitás mandar datos al server para que haga algo, no es un GET, es un POST.

---

## 2.2 Paso 1 — GET simple (listar recursos)

Este paso ya lo hiciste en el capítulo 01. Si lo tenés fresco, saltá a 2.3.

```
GET https://jsonplaceholder.typicode.com/posts
```

**Response esperado:** 200 OK + array de 100 posts.

**Guardalo en la colección:**

1. Click en **Save** (arriba a la derecha, al lado de Send).
2. Nombre: `GET - Listar todos los posts`.
3. Save to: `JSONPlaceholder - Práctica`.

📌 **Convención de nombres recomendada:** `VERBO - Acción en lenguaje natural`. Es más largo que la URL pero cuando tengas 15 requests en el TP vas a agradecerlo.

---

## 2.3 Paso 2 — GET con path variable (pedir un recurso puntual)

Ahora queremos pedir **un post específico**, no la lista completa. La URL sería:

```
https://jsonplaceholder.typicode.com/posts/1
```

Eso te devuelve solo el post con id=1. Probalo: cambiá el `1` por `50` y obtenés otro post. Probá con `99999` (no existe) y obtenés un **404 Not Found**.

### La forma "Postman": path variables declaradas

Cambiar la URL a mano cada vez es engorroso. Postman tiene una sintaxis para declarar partes variables:

```
https://jsonplaceholder.typicode.com/posts/:id
                                           ↑
                             los dos puntos indican "variable"
```

Al escribir `:id`, Postman automáticamente detecta la variable y te muestra un campo para su valor:

```
┌──────────────────────────────────────────────────────────┐
│  [GET ▼] ...typicode.com/posts/:id          [Send]       │
│                                                          │
│  Params   Authorization   Headers   Body   Scripts       │
│  ─────                                                   │
│                                                          │
│   Query Params                                           │
│   Key                Value                               │
│   ────────────────────────────────────                   │
│                                                          │
│   Path Variables          ← aparece automáticamente      │
│   Key     Value                                          │
│   ──────────────────                                     │
│   id      1               ← acá ponés el valor           │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

Ahora cambiar de post es solo cambiar el value de `id`, sin tocar la URL.

### ¿Por qué molestarse con path variables?

1. **Edición rápida:** cambiar un valor en un campo es más limpio que editar una URL larga.
2. **Documentación:** Postman entiende que `id` es un parámetro, no parte fija de la ruta.
3. **Consistencia con el TP:** todos los endpoints del TP tienen IDs (`/medicos/:id`, `/turnos/:id`).

🎯 **Aplicación al TP:** usá path variables para todos los endpoints que tengan un ID. Guardalo como `GET - Obtener un post por ID`.

### 🤔 Curiosidad: ¿cómo es un response 404?

Probá con `id = 99999`. Vas a ver:

```
┌─────────────────────────────────────────────┐
│  Body   Headers   Test Results      │ 404 Not Found │
│                                     │ 304 ms, 1.07KB│
│  {} JSON                                    │
│  ┌────────────────────────────────────────┐ │
│  │ {}                                     │ │
│  └────────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

El body es `{}` — un objeto JSON **vacío**. Eso es una decisión de diseño de JSONPlaceholder.

🔴 **Concepto clave:** **status code y body son independientes**. El status comunica "qué pasó" (404: no se encontró), el body puede traer info adicional o no. Otras APIs responderían algo como:

```json
{ "error": "Post not found", "id": 99999 }
```

**Para tu TP:** cuando alguien pida `GET /medicos/99999` y no exista, es recomendable devolver un body con info útil, no solo `{}`. Algo así:

```json
{ "error": "Médico no encontrado", "id": 99999 }
```

Esto facilita debuggear al frontend que consume tu API.

---

## 2.4 Paso 3 — GET con query params (filtrar)

Los **query params** son parámetros opcionales que van después del `?` en la URL. Se usan para filtrar, ordenar, paginar.

Recordá del apunte de teoría:

```
/cursos/K3553/estudiantes?orderBy=surnameDesc&filterBy=surname
                         └──────────── query params ──────────┘
```

**Diferencia clave con path variables:**

```
Path variables identifican el recurso:
  /posts/1           → "dame EL post con id=1"

Query params modifican la pedida:
  /posts?userId=1    → "dame LOS posts filtrados por userId=1"
```

### Ejercicio

Nueva pestaña de request:

- Verbo: GET
- URL: `https://jsonplaceholder.typicode.com/posts`
- Pestaña **Params** → llenar la tabla de Query Params:

```
┌─────────────────────────────────────────────────────────┐
│  Query Params                                           │
│  ┌────────────────┬──────────┬──────────────────┐       │
│  │ Key            │ Value    │ Description      │       │
│  ├────────────────┼──────────┼──────────────────┤       │
│  │ ☑ userId       │ 1        │                  │       │
│  │ ☑ id           │ 5        │                  │       │
│  └────────────────┴──────────┴──────────────────┘       │
│                                                         │
│  URL resultante (Postman la arma sola):                 │
│  /posts?userId=1&id=5                                   │
└─────────────────────────────────────────────────────────┘
```

Send. Debería devolver **un solo post** (el que cumple ambas condiciones).

### Tip útil: desactivar filtros sin borrarlos

Cada fila tiene un **checkbox a la izquierda**. Si lo destildás, el param queda en la tabla pero no se envía. Es oro para debuggear:

```
┌────┬──────────┬──────────┐
│ ☑  │ userId   │ 1        │ ← se envía
│ ☐  │ id       │ 5        │ ← NO se envía (destildado)
└────┴──────────┴──────────┘
URL: /posts?userId=1
```

Podés tener 5 filtros armados y prenderlos/apagarlos según la combinación que quieras probar.

### 🔴 Para el parcial: diferencia con path variables

Esta distinción es sutil pero importante:

```
GET /posts/5
  → Pide EL post con id=5.
  → Si no existe: 404 Not Found.

GET /posts?id=5
  → Pide LA LISTA de posts filtrada por id=5.
  → Si no matchea nada: 200 OK con body []  (lista vacía).
  → El recurso "la lista de posts" siempre existe.
```

**Preguntate:** "si no hay resultados, ¿es un error o es una lista vacía?" → eso te dice si usar path o query.

Guardá como `GET - Filtrar posts por usuario`.

---

## 2.5 Paso 4 — POST (crear un recurso)

Hasta acá solo **pediste** info. Ahora vas a **mandar** info al servidor para que cree algo nuevo.

### Armar el request

Nueva pestaña:

- Verbo: **POST**
- URL: `https://jsonplaceholder.typicode.com/posts` (**la misma** URL que el GET)

⚠️ **Importante:** la URL es la misma que para listar. Eso es una propiedad central de REST: **la URL identifica el recurso ("posts"), el verbo define la acción**.

- Misma URL + GET = listar.
- Misma URL + POST = crear.

### Configurar el body

Click en la pestaña **Body** (debajo de la URL). Elegí **raw**. A la derecha aparece un dropdown que dice "Text" — **cambialo a JSON**.

```
┌──────────────────────────────────────────────────────────┐
│  Params  Authorization  Headers  Body  Scripts           │
│                                  ───                     │
│                                                          │
│  ○ none  ○ form-data  ○ x-www-form-urlencoded            │
│  ● raw   ○ binary     ○ GraphQL              JSON ▼      │
│                                               ────       │
│                                               cambiar    │
│                                               a JSON     │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │ {                                                  │  │
│  │   "title": "Mi primer post desde Postman",         │  │
│  │   "body": "Aprendiendo a hacer POST",              │  │
│  │   "userId": 1                                      │  │
│  │ }                                                  │  │
│  └────────────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────┘
```

> ⚠️ **Cuidado con esto:** si dejás "Text" en vez de "JSON", Postman manda el body con `Content-Type: text/plain` y el servidor lo rechaza o interpreta mal. Cambiar a JSON setea automáticamente `Content-Type: application/json`. **Es un error clásico de quien empieza** — lo vas a cometer al menos una vez y perder 15 minutos debuggeando.

Click en **Send**.

### Qué esperar

```
┌─────────────────────────────────────────────────────┐
│  Body    Headers    Test Results  │ 201 Created     │
│                                   │ 2712 ms, 1.34KB │
│                                                     │
│  {                                                  │
│    "title": "Mi primer post desde Postman",         │
│    "body": "Aprendiendo a hacer POST",              │
│    "userId": 1,                                     │
│    "id": 101            ← ESTO es nuevo             │
│  }                                                  │
└─────────────────────────────────────────────────────┘
```

**Dos cosas para notar:**

1. 🔴 **Status code: 201 Created**, no 200. Esto es la convención REST para creación exitosa. Los profes dijeron que cae en parcial.
2. **El response trae el recurso creado con un `id` asignado por el server.** El cliente no conocía el ID antes — el server lo genera y se lo devuelve.

### ⚠️ Ojo: JSONPlaceholder es fake

JSONPlaceholder **simula** que creó el recurso y te devuelve 201 + id=101, pero **no persiste nada**. Si ahora hacés `GET /posts/101` te tira 404.

Es solo una API de aprendizaje. Tu Express del TP sí va a persistir (en memoria para Entrega 1, en base de datos después).

Guardá como `POST - Crear un post`.

---

## 2.6 Paso 5 — PUT vs PATCH (modificar)

Acá está uno de los puntos que los profes preguntan seguro: **la diferencia entre PUT y PATCH**. Lo mejor es verla en vivo.

### Setup: ver el estado actual

Abrí tu `GET - Obtener un post por ID` con id=1. Send. Deberías ver algo así:

```json
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident...",
  "body": "quia et suscipit..."
}
```

Cuatro campos: `userId`, `id`, `title`, `body`. **Memorizá esta estructura** — la vas a comparar.

### Parte A — PUT (reemplazo completo)

Nueva pestaña:

- Verbo: **PUT**
- URL: `https://jsonplaceholder.typicode.com/posts/1`
- Body (raw, JSON) — **a propósito incompleto, solo 2 campos**:

```json
{
  "title": "Título actualizado con PUT",
  "body": "Cuerpo actualizado con PUT"
}
```

Send. Response:

```json
{
  "title": "Título actualizado con PUT",
  "body": "Cuerpo actualizado con PUT",
  "id": 1
}
```

**Mirá qué pasó:** desaparecieron `userId` y todos los campos que no mandaste. Solo quedaron los que enviaste + el `id` (que el server conserva).

```
ANTES del PUT:              DESPUÉS del PUT:
┌─────────────┐             ┌─────────────┐
│ userId: 1   │             │ id: 1       │   (pisaste todo)
│ id: 1       │             │ title: ...  │
│ title: ...  │  ───────>   │ body: ...   │
│ body: ...   │             │             │   (userId ya no está)
└─────────────┘             └─────────────┘
```

**PUT = "acá tenés el recurso completo nuevo, reemplazá todo lo viejo".**

### Parte B — PATCH (modificación parcial)

Otra pestaña:

- Verbo: **PATCH**
- URL: **la misma** `https://jsonplaceholder.typicode.com/posts/1`
- Body con **un solo campo**:

```json
{
  "title": "Título actualizado con PATCH"
}
```

Send. Response:

```json
{
  "userId": 1,
  "id": 1,
  "title": "Título actualizado con PATCH",
  "body": "quia et suscipit..."
}
```

**Mirá qué pasó:** `userId` y `body` **siguen ahí** con sus valores originales. Solo cambió el `title`.

```
ANTES del PATCH:            DESPUÉS del PATCH:
┌─────────────┐             ┌─────────────────────────┐
│ userId: 1   │             │ userId: 1               │  (se mantiene)
│ id: 1       │             │ id: 1                   │  (se mantiene)
│ title: X    │  ───────>   │ title: actualizado ...  │  (cambia)
│ body: ...   │             │ body: ...               │  (se mantiene)
└─────────────┘             └─────────────────────────┘
```

**PATCH = "parchá estos campos, el resto dejalo como está".**

### La diferencia destilada

```
┌──────────┬─────────────────────────────────┐
│  Verbo   │  Qué pasa con campos no enviados│
├──────────┼─────────────────────────────────┤
│  PUT     │  Se borran / se pierden         │
│  PATCH   │  Se conservan                   │
└──────────┴─────────────────────────────────┘
```

### Cuándo usar cada uno

- **PUT** → edición "completa" donde el usuario ve un formulario con todos los campos. El frontend manda el objeto entero.
- **PATCH** → actualización puntual. Cambiar solo el estado de un turno de `RESERVADO` a `CONFIRMADO`, sin tocar nada más.

🎯 **Aplicación al TP:** para "cambiar estado de turno" → **PATCH** es la decisión correcta. Para "editar el perfil completo de un médico" → cualquiera funciona, pero PUT es conceptualmente más claro.

### 💬 Para el parcial

> PUT reemplaza el recurso completo: el nuevo estado del recurso es exactamente lo que se envía en el body. PATCH actualiza parcialmente: solo modifica los campos enviados y conserva los demás. Ambos tienen éxito con 200 OK y llevan body.

Guardá los dos requests: `PUT - Reemplazar un post` y `PATCH - Modificar un post parcialmente`.

---

## 2.7 Paso 6 — DELETE

El más simple. Nueva pestaña:

- Verbo: **DELETE**
- URL: `https://jsonplaceholder.typicode.com/posts/1`
- **Sin body.** Pestaña Body → dejala en "none".

Send. Respuesta: **200 OK** con body `{}`.

### 200 vs 204 — una decisión de diseño

Para un DELETE exitoso hay dos códigos válidos:

- **200 OK** — todo bien y devuelvo algo en el body.
- **204 No Content** — todo bien y no hay nada en el body (Content-Length: 0).

**Las dos son correctas.** JSONPlaceholder usa 200. Muchas APIs modernas usan 204 para DELETE.

🎯 **Para el TP:** la convención más limpia es **204 cuando no devolvés body**, 200 cuando sí. En Express:
- `res.sendStatus(204)` para DELETE sin body.
- `res.status(200).json(...)` cuando devolvés algo.

### Baja lógica vs baja física (conceptual)

Cuando hacés un DELETE, no necesariamente se borra el registro de verdad:

- **Baja física:** el registro se borra. `DELETE FROM...` o `array.splice()`.
- **Baja lógica:** el registro se queda pero se marca como `activo: false` o `estado: CANCELADO`.

🎯 **Aplicación al TP:** el enunciado dice que al dar de baja un turno "debería poder hacerse solo una hora antes". Esto sugiere **baja lógica** — necesitás historial de turnos cancelados. Además, el diagrama del enunciado tiene un `EstadoTurno` con valor `CANCELADO`, lo que confirma que cancelar = cambiar estado.

Te deja una decisión: **¿cancelar un turno es DELETE o PATCH del estado?** Ambas son defendibles:
- `DELETE /turnos/:id` → semánticamente "cancelar". Internamente hacés baja lógica.
- `PATCH /turnos/:id` con body `{"estado": "CANCELADO"}` → expone la verdad.

En la defensa, cualquiera es válida si la justificás.

### DELETE es idempotente

Probá mandar el mismo DELETE dos o tres veces seguidas. ¿Qué pasa?

Todas las veces devuelve 200. **DELETE es idempotente**: hacer la misma operación N veces tiene el mismo efecto que hacerla una sola vez.

Regla general (viene en semana 3 de teoría):

```
┌─────────┬──────────────────┐
│ Verbo   │  Idempotente?    │
├─────────┼──────────────────┤
│ GET     │  Sí              │
│ PUT     │  Sí              │
│ PATCH   │  Sí              │
│ DELETE  │  Sí              │
│ POST    │  NO              │  ← crear 2 veces = 2 recursos nuevos
└─────────┴──────────────────┘
```

Guardá como `DELETE - Eliminar un post`.

---

## 2.8 Resumen del CRUD completo

```
┌──────────┬────────────────────┬─────────┬───────────┐
│  Verbo   │  URL               │  Body   │  Status   │
├──────────┼────────────────────┼─────────┼───────────┤
│  GET     │  /posts            │  no     │  200 OK   │
│  GET     │  /posts/:id        │  no     │  200 OK   │
│  POST    │  /posts            │  sí     │  201 Crd  │
│  PUT     │  /posts/:id        │  sí     │  200 OK   │
│  PATCH   │  /posts/:id        │  sí     │  200 OK   │
│  DELETE  │  /posts/:id        │  no     │ 200/204   │
└──────────┴────────────────────┴─────────┴───────────┘
```

**Esto es el 95% de lo que vas a hacer en el TP.** Todo lo demás son variaciones.

---

## 2.9 Tu sidebar debería verse así

```
COLLECTIONS
│
└── JSONPlaceholder - Práctica
    ├── GET - Listar todos los posts
    ├── GET - Obtener un post por ID
    ├── GET - Filtrar posts por usuario
    ├── POST - Crear un post
    ├── PUT - Reemplazar un post
    ├── PATCH - Modificar un post parcialmente
    └── DELETE - Eliminar un post
```

Si la tuya se ve así, ya aprendiste lo fundamental de hacer requests en Postman. Ahora falta aprender a **organizar** (cap. 03), **parametrizar** (cap. 04) y **ejecutar en masa** (cap. 05).

---

**Siguiente:** [03 — Organización de colecciones](./03-organizacion-colecciones.md)
