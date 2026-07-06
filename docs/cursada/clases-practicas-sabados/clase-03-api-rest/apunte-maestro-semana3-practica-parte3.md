# Apunte Maestro — Semana 3 Práctica, Parte 3

## Desarrollo del backend con Express + Zod

> **Semana 3 — Sábado 11/04 — Profes: Juani (lidera), Valen (soporte en chat)**
>
> **Sobre esta parte:** Tercera y última parte del apunte de la semana. La más extensa y la más importante para el TP. Pasamos del "entender HTTP/REST" (Partes 1 y 2) a **construir la API desde cero**. Express como framework, Zod como validador, y el MegaSuper como caso práctico.
>
> **Sobre el nivel de detalle:** Este apunte asume que si necesitás profundizar en algún concepto específico, tenés disponible el **recorrido Express** (`recorrido-express-punto1` a `punto10`), donde cada tema se explica paso a paso desde cero. Esta parte condensa y consolida esos puntos; mirala como "la clase dada sin interrupciones".

---

## 0. Conexión con las partes anteriores

- **Parte 1 (HTTP):** vimos el protocolo, requests, responses, verbos, códigos.
- **Parte 2 (REST y Postman):** vimos cómo diseñar una API bien, y cómo consumirla con Postman.

En ambas fuimos **clientes**: consumiendo APIs existentes (JSONPlaceholder). Ahora damos la vuelta: somos **el lado servidor**. Vamos a exponer nuestra propia API REST que otros podrán consumir.

---

## 1. Arquitectura general: Node, Express, y el lugar de Zod 🔴

### 1.1 La pila de tecnologías

```
JavaScript         ← el lenguaje
   └─ Node.js      ← runtime que ejecuta JavaScript fuera del navegador
        └─ Express ← framework para hacer servidores web
             └─ Nuestro código  ← rutas, lógica, validaciones
```

**Node.js** es el runtime que nos permite correr código JavaScript en el servidor (fuera del navegador). **Express** es un framework que corre sobre Node y simplifica la construcción de servidores HTTP.

### 1.2 ¿Qué es Express?

**Respuesta directa:** Express es un framework para Node.js que te da herramientas listas para construir servidores web. No hace nada que Node no pueda hacer — te evita repetir código aburrido y propenso a errores.

**Desarrollo:** Con Node pelado, construir un servidor requiere un `if` gigante comparando `req.method` y `req.url` a mano, parsear path variables con `split`, leer bodies como streams de chunks, hacer `JSON.parse` con try/catch, setear headers de respuesta en cada endpoint, y manejar 404 manualmente. Express abstrae todo eso con una API declarativa (`app.get('/ruta', handler)`) y reduce el código a una fracción.

### 1.3 ¿Qué es Zod?

Zod es una **biblioteca de validación de esquemas**. No es parte de Express — se usa junto con Express para validar los bodies que llegan en POST/PUT/PATCH. En lugar de escribir ifs a mano para cada campo (tipo, longitud, rango), declarás un esquema y Zod valida los inputs contra él.

### 1.4 Framework vs biblioteca: inversión de control

Pequeña distinción importante para el parcial (puede caer):

- **Biblioteca:** vos tenés el control. Llamás funciones cuando las necesitás.
- **Framework:** el framework tiene el control. Vos registrás comportamiento y el framework decide cuándo ejecutarlo.

Con Express, vos registrás `app.get('/productos', handler)`. Cuando llega una petición, **Express decide** cuándo ejecutar tu handler. Eso es **inversión de control**: el framework te llama a vos, no al revés. Por eso Express es framework y Lodash (por ejemplo) es biblioteca.

> **Para el parcial, si te preguntan:** *Un framework tiene inversión de control: vos registrás comportamiento y el framework decide cuándo ejecutarlo. En una biblioteca, vos sos quien decide cuándo llamar sus funciones. Express es framework por esta razón.*

---

## 2. Setup de un proyecto Node + Express 🔴

### 2.1 Inicializar el proyecto

Desde una carpeta vacía:

```bash
npm init -y
```

Crea el archivo `package.json` con valores por default. La flag `-y` acepta todas las preguntas sin interrumpir.

El `package.json` es el archivo central del proyecto: guarda metadatos (nombre, versión), scripts de comandos, y las dependencias.

### 2.2 Habilitar ESM (ECMAScript Modules)

En el `package.json` creado, agregar:

```json
"type": "module"
```

Esto habilita la sintaxis moderna `import ... from ...` en lugar de la vieja `const x = require('...')`. Es un cambio opcional pero conveniente: sintaxis más limpia y consistente con cómo se escribe JavaScript en navegadores y en librerías modernas.

### 2.3 Instalar dependencias

```bash
npm install express zod
```

Este comando:
- Descarga Express y Zod en la carpeta `node_modules/`.
- Agrega ambos a `dependencies` del `package.json`.
- Crea/actualiza `package-lock.json` con las versiones exactas.

### 2.4 Ignorar `node_modules` en Git

Crear un archivo `.gitignore` en la raíz del proyecto:

```
node_modules/
```

`node_modules/` puede pesar cientos de MB y es código que se puede reinstalar en cualquier momento con `npm install`. No pertenece al repositorio.

### 2.5 Scripts útiles

En el `package.json`, agregar:

```json
"scripts": {
  "start": "node index.js",
  "dev": "node --watch index.js"
}
```

- **`npm start`** → corre `node index.js`.
- **`npm run dev`** → corre con la flag `--watch`, que reinicia el servidor automáticamente cada vez que cambiás un archivo. Es la que vas a usar mientras desarrollás.

La flag `--watch` es nativa de Node moderno. Cumple el mismo rol que la herramienta externa `nodemon` que podrías ver en otros lugares — hace lo mismo sin instalar nada extra.

### 2.6 `package.json` resultante

Deberías tener algo así:

```json
{
  "name": "api-megasuper",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node index.js",
    "dev": "node --watch index.js"
  },
  "dependencies": {
    "express": "^5.2.1",
    "zod": "^4.3.6"
  }
}
```

> **Para el parcial, si te preguntan:** *Para arrancar un proyecto Node con Express: `npm init -y`, configurar `"type": "module"` en package.json, `npm install express zod`, crear `.gitignore` con `node_modules/`, agregar scripts `start` y `dev`.*

---

## 3. El servidor más mínimo en Express 🔴

```js
import express from 'express';

const app = express();

app.listen(3000, () => {
  console.log('Servidor corriendo en puerto 3000');
});
```

Cuatro líneas. Análisis:

- **`import express from 'express'`** → importa Express de `node_modules/`.
- **`const app = express()`** → crea el objeto aplicación. Esto es solo la configuración en memoria; el servidor todavía no corre.
- **`app.listen(3000, callback)`** → pone el servidor a escuchar en el puerto 3000. El callback se ejecuta una sola vez, cuando el servidor terminó de arrancar.

Si corrés ese código y abrís `http://localhost:3000` en el navegador, verás **Cannot GET /**. No es un error: es Express respondiendo 404 educadamente porque no definiste ninguna ruta. El servidor funciona; falta llenarlo de contenido.

### Puerto: qué es

Un **puerto** es un número que identifica un programa específico dentro de tu computadora. Analogía: tu IP es la dirección del edificio, el puerto es el número de oficina. En desarrollo se usa 3000 (convención informal).

---

## 4. Definir rutas: el corazón de Express 🔴

Una **ruta** en Express es una regla del tipo *"cuando llegue un X a Y, ejecutá Z"*:

```js
app.METODO(ruta, handler)
```

Donde METODO es `get`, `post`, `put`, `patch`, o `delete`.

### 4.1 Ejemplo mínimo: healthcheck

```js
app.get('/healthcheck', (req, res) => {
  res.json({ status: 'ok' });
});
```

- **`app.get('/healthcheck', ...)`** → registra una ruta que responde a GETs en `/healthcheck`.
- **`(req, res) => {...}`** → el handler: función que se ejecuta cuando llega una petición que matchea.
- **`res.json({...})`** → construye y envía la respuesta en formato JSON.

### 4.2 Los dos objetos: `req` y `res`

Cuando llega una petición que matchea, Express llama al handler pasándole dos objetos:

- **`req`** (request): toda la información de la petición que llegó.
- **`res`** (response): métodos para construir y enviar la respuesta.

Los nombres son convención, pero se respetan. Todo el ecosistema Express usa `req` y `res`.

### 4.3 Inversión de control en acción

Fijate que **vos no llamás** al handler. Vos lo registrás con `app.get(...)`, y después **Express** lo llama cuando llega una petición. Ni siquiera sabés cuándo va a ejecutarse — dependerá de cuándo alguien mande una petición a esa URL.

Esa es la inversión de control que mencionamos en la sección 1.4. En Node puro, vos manejarías el flujo manualmente; acá, Express lo maneja por vos.

### 4.4 Orden de evaluación de rutas

Si registrás múltiples rutas:

```js
app.get('/healthcheck', handler1);
app.get('/productos', handler2);
app.get('/usuarios', handler3);
```

Express las evalúa en orden cuando llega una petición. La primera que matchea se ejecuta; las demás se ignoran. Si ninguna matchea → 404 automático.

---

## 5. Los tres objetos importantes de `req` 🔴

`req` tiene mucha información, pero las tres formas principales de recibir datos del cliente son:

| Forma | Ejemplo | Acceso | Uso típico |
|---|---|---|---|
| **Path variable** | `/productos/:id` | `req.params.id` | Identificar un recurso |
| **Query param** | `?precio_lt=1500` | `req.query.precio_lt` | Filtrar, ordenar, paginar |
| **Body** | JSON en el cuerpo | `req.body.campo` | Crear/modificar datos |

### 5.1 Path variables (`req.params`)

Se definen en la ruta con `:nombre` y se leen desde `req.params.nombre`:

```js
app.get('/productos/:id', (req, res) => {
  const id = req.params.id;  // "7" (siempre string)
  res.json({ id: id });
});
```

Si el cliente pide `GET /productos/7`, `req.params` vale `{ id: "7" }`.

**Importante:** los valores siempre llegan como **string**. Si necesitás número, convertir con `Number(req.params.id)`.

### 5.2 Query params (`req.query`)

Van después del `?` en la URL, separados por `&`. Express los parsea en el objeto `req.query`:

```js
app.get('/productos', (req, res) => {
  const categoria = req.query.categoria;     // ?categoria=Bebidas → "Bebidas"
  const precio = req.query.precio_lt;        // ?precio_lt=1500 → "1500"
  // ...
});
```

**Mismo detalle:** los valores son strings. Si vas a comparar un precio numérico, `Number(req.query.precio_lt)`. Si no convertís, `1000 < "500"` puede dar resultados raros por comparación lexicográfica de strings.

### 5.3 Body (`req.body`)

Cuando el cliente manda datos en POST/PUT/PATCH, viajan en el body. Para acceder a ellos se necesita el middleware `express.json()` (ver sección siguiente).

```js
app.post('/productos', (req, res) => {
  const producto = req.body;    // { nombre: "Pepsi", precioBase: 2500, ... }
});
```

> **Para el parcial, si te preguntan:** *Express expone los datos del cliente en tres lugares: `req.params` (path variables, para identificar recursos), `req.query` (query params, para filtros), `req.body` (body del mensaje, para crear/modificar datos). Los valores de params y query siempre son strings.*

---

## 6. Middlewares y `express.json()` 🔴

### 6.1 Qué es un middleware

**Respuesta directa:** Un middleware es una función que se ejecuta entre que llega una petición y que se ejecuta el handler de la ruta. Puede leer o modificar `req`/`res`, y elige entre dos caminos: llamar a `next()` para pasar al siguiente eslabón de la cadena, o cortar el flujo respondiendo directamente.

**Desarrollo:** El ciclo completo de una petición con middlewares es:

```
Petición llega
   ↓
Middleware 1  → llama a next() → sigue
   ↓
Middleware 2  → llama a next() → sigue
   ↓
...
   ↓
Handler de la ruta
   ↓
Respuesta
```

Cada middleware recibe `(req, res, next)`. Si llama a `next()`, Express continúa con el siguiente middleware o handler. Si responde con `res.json()` sin llamar a `next()`, la cadena se corta.

### 6.2 Registro

Se registran con `app.use()`:

```js
app.use(funcionMiddleware);
```

Y se ejecutan **en el orden en que fueron registrados**.

### 6.3 `express.json()`: el middleware estrella

```js
app.use(express.json());
```

**Qué hace:** lee el body crudo de la petición (cuando viene en formato JSON), lo parsea con `JSON.parse()`, y guarda el resultado como objeto en `req.body`.

**Por qué es necesario:** el body llega al servidor como texto plano, no como objeto JavaScript. Sin este middleware, `req.body` es `undefined` y no podés leer nada del cuerpo de la petición.

**Dónde va:** arriba, antes de las rutas. Los middlewares se ejecutan en orden, así que para que las rutas tengan `req.body` parseado, el middleware debe estar registrado antes.

### 6.4 Qué hace `next()` realmente

Detalle sutil pero importante: `next()` **no ejecuta código propio**. Es una señal que le da al middleware el OK para que Express pase al siguiente eslabón. Tu función JavaScript **sigue corriendo** después de llamarlo.

```js
app.use((req, res, next) => {
  console.log('A');
  next();         // avisa a Express, pero no corta la función
  console.log('B');   // ESTO SE EJECUTA
});
```

Salida: primero `A`, después `B`, y recién después el siguiente middleware. Para cortar la función propia, se usa `return next()` (convención fuerte).

### 6.5 Regla de oro de los middlewares

> **Un middleware hace UNA de dos cosas: o llama a `next()` para seguir, o responde (con `res.json()` / `send()` / `end()`) para cortar. Nunca ambas.**

Si hace ambas, el handler siguiente intentará responder de nuevo y Express tira "Cannot set headers after they are sent".

> **Para el parcial, si te preguntan:** *Un middleware es una función registrada con `app.use()` que se ejecuta antes del handler de la ruta. Recibe `(req, res, next)`. Llama a `next()` para pasar al siguiente o responde directamente para cortar. `express.json()` es el middleware que parsea bodies JSON y los deja en `req.body`.*

---

## 7. Construir respuestas con `res` 🔴

El objeto `res` tiene varios métodos para construir la respuesta:

| Método | Qué hace |
|---|---|
| `res.status(codigo)` | Setea el código de estado HTTP. No envía nada por sí solo. |
| `res.json(objeto)` | Convierte el objeto a JSON y envía la respuesta. |
| `res.send(texto)` | Envía texto plano (o cualquier cosa). |
| `res.end()` | Termina la respuesta sin body. |

### 7.1 Encadenamiento

`res.status()` devuelve el mismo `res`, así que se puede encadenar:

```js
res.status(201).json({ id: 5, nombre: 'Pepsi' });
```

Esto lee como: *"código 201, body este JSON, enviar"*.

### 7.2 Status por default

Si no especificás código, Express usa **200** por default en `res.json(...)`.

### 7.3 El bug clásico: 404 sin cerrar la respuesta

Este es el error más común en principiantes de Express. Mirá:

```js
if (!producto) {
  res.status(404);    // ← solo setea el código
  return;             // ← corta la función, pero no cerró la respuesta
}
```

**Problema:** `res.status(404)` no envía nada. Solo marca *"el código será 404"*. Con `return`, la función JS corta, pero **la respuesta HTTP nunca se cierra**. El cliente queda esperando indefinidamente hasta tirar timeout.

**Solución:**

```js
if (!producto) {
  return res.status(404).json({ error: 'No encontrado' });
}
```

`status` setea, `json` (o `send` o `end`) envían. **Siempre cerrar con uno de los tres.**

### 7.4 El otro bug clásico: falta de `return` después de responder

```js
if (algoMalo) {
  res.status(400).json({ error: 'x' });   // respondió
}
// Sin return, el código sigue ejecutándose
res.json({ ok: true });   // intenta responder de nuevo → CRASH
```

`res.json()` envía la respuesta pero **no detiene la función JavaScript**. El código sigue línea por línea. Si más abajo hay otro intento de responder, Express tira "Cannot set headers after they are sent".

**Solución:** siempre `return` después de responder en un `if`:

```js
if (algoMalo) {
  return res.status(400).json({ error: 'x' });
}
```

### 7.5 Patrón canónico

Después de ver estos dos bugs, el patrón seguro que conviene tatuarse:

```js
if (algoNoVa) {
  return res.status(CODIGO).json({ error: 'mensaje' });
}
```

- `return` corta la función.
- `res.status(X).json(Y)` cierra la respuesta.

Si aplicás este patrón consistentemente, evitás el 90% de los bugs de Express.

> **Para el parcial, si te preguntan:** *`res.status()` setea el código pero no envía. Los métodos que envían son `.json()`, `.send()`, `.end()`. Después de responder en un `if`, siempre usar `return` para no seguir ejecutando código que intente responder de nuevo.*

---

## 8. Validación con Zod 🔴

### 8.1 El problema a resolver

Cuando llega un POST, el body puede venir con cualquier cosa: campos faltantes, tipos incorrectos, valores fuera de rango. Validar a mano con `if` se vuelve insostenible rápido:

```js
if (!nombre || typeof nombre !== 'string') { ... }
if (nombre.length < 3 || nombre.length > 10) { ... }
if (typeof precio !== 'number' || precio < 0) { ... }
if (!['Bebidas', 'Alimentos'].includes(categoria)) { ... }
// ... y así por cada campo
```

Crece geométricamente: más campos o más reglas significa más código. Además es propenso a errores: te olvidás un caso, copiás y olvidás adaptar un nombre, etc.

### 8.2 La solución: declarar el esquema

Zod te deja declarar **cómo debe verse un objeto** y valida inputs contra esa declaración:

```js
import { z } from 'zod';

const productSchema = z.object({
  nombre: z.string().min(3).max(10),
  descripcion: z.string(),
  precioBase: z.number().nonnegative(),
  categoria: z.enum(['Bebidas', 'Alimentos']),
});
```

Ese esquema declara en 5 líneas lo que a mano tomaría 15 o más. Lee casi como texto en inglés: *"un producto es un objeto donde el nombre es un string de 3 a 10 caracteres, la descripción es un string, el precio base es un número no negativo, y la categoría es Bebidas o Alimentos"*.

### 8.3 Validar un input con `safeParse`

Para validar un input contra el esquema, se usa `safeParse`:

```js
const resultado = productSchema.safeParse(req.body);

if (!resultado.success) {
  return res.status(400).json(resultado.error.issues);
}

const datos = resultado.data;   // objeto validado y limpio
```

`safeParse` devuelve:
- **Si pasa:** `{ success: true, data: {...} }` con los datos validados.
- **Si falla:** `{ success: false, error: {...} }` donde `error.issues` es un array con todos los problemas.

### 8.4 `safeParse` vs `parse`

Zod tiene otro método: `parse(input)`. Hace lo mismo pero **tira excepción** si la validación falla. Tendrías que envolver en `try/catch`:

```js
try {
  const datos = schema.parse(req.body);
  // ...
} catch (error) {
  return res.status(400).json({ error: 'Inválido' });
}
```

**En la materia siempre usamos `safeParse`.** El flujo con `if (!result.success)` es más limpio que con `try/catch`, y una validación fallida no es realmente "excepcional" (es un caso esperado en cualquier API).

### 8.5 Qué valida Zod y qué no

**Zod valida:**
- Estructura (qué campos tiene el objeto).
- Tipos (string, number, boolean, enum, etc.).
- Restricciones de formato (longitud mínima/máxima, valores permitidos, patrones).

**Zod NO valida:**
- Reglas de negocio que dependen del estado actual de la app.

Ejemplo: Zod puede chequear que `nombre` sea un string de 3-10 caracteres. Pero no puede chequear que *"no exista ya un producto con ese nombre en la lista"* — eso depende del array actual de productos, no del formato del input.

Las reglas de negocio las validás vos, **después** de Zod:

```js
// Paso 1: Zod (formato)
const result = productSchema.safeParse(req.body);
if (!result.success) return res.status(400).json(result.error.issues);

// Paso 2: vos (negocio)
if (productos.find(p => p.nombre === result.data.nombre)) {
  return res.status(409).json({ error: 'Ya existe' });
}
```

Dos códigos HTTP distintos para dos tipos distintos de error:
- **400 Bad Request** → formato mal (Zod lo detecta).
- **409 Conflict** → regla de negocio rota (vos lo detectás).

> **Para el parcial, si te preguntan:** *Zod es una biblioteca de validación de esquemas. `safeParse` devuelve `{success, data|error}` sin tirar excepciones. Zod valida estructura y tipos; las reglas de negocio (como unicidad) las validás vos después con código 409.*

---

## 9. El MegaSuper: API REST completa paso a paso 🔴

Toda la teoría anterior aterriza acá. Construimos una API REST completa para el recurso "productos", con sus 5 endpoints CRUD (más un healthcheck).

### 9.1 Estructura del archivo

```
index.js
  ├── Imports (express, zod)
  ├── Constantes (path base)
  ├── Setup (app, middleware)
  ├── Esquema Zod
  ├── Datos en memoria
  ├── Rutas (healthcheck, GET, POST, PUT, DELETE)
  └── app.listen
```

### 9.2 Setup inicial

```js
import express from 'express';
import { z } from 'zod';

const PATH_PRODUCTOS_V1 = '/v1/productos';

const app = express();
app.use(express.json());
```

**Observación del `/v1/`:** es **versionado de API**. Si mañana la API cambia de forma incompatible, se lanza `/v2/productos` sin romper clientes existentes. En el TP no es estrictamente necesario (los únicos clientes son vos), pero es buena práctica y así lo pide la cátedra.

### 9.3 Esquema Zod

```js
const productSchema = z.object({
  nombre: z.string().min(3).max(10),
  descripcion: z.string(),
  precioBase: z.number().nonnegative(),
  categoria: z.enum(['Bebidas', 'Alimentos']),
});
```

Se reutiliza en POST y PUT.

### 9.4 Datos iniciales en memoria

```js
const productos = [
  { nombre: 'Coca-Cola', precioBase: 2500, descripcion: '1,5lt', categoria: 'Bebidas' },
  { nombre: 'Harina', precioBase: 1000, descripcion: '1kg', categoria: 'Alimentos' },
  { nombre: 'Fideos', precioBase: 1000, descripcion: '1 paquete', categoria: 'Alimentos' },
  { nombre: 'Aceite', precioBase: 6000, descripcion: '1lt', categoria: 'Alimentos' },
];
```

Array en memoria. Al reiniciar el servidor, los datos vuelven a estos iniciales (los cambios se pierden). Es aceptable para la POC; en la entrega 2 se migra a base de datos.

**Sobre los ids:** en el código de clase, el id de un producto es **su posición en el array** (0, 1, 2, 3). Esto funciona para la POC pero es frágil (si borrás uno del medio, los índices se corren).

### 9.5 Healthcheck

```js
app.get('/v1/healthcheck', (req, res) => {
  res.json({ status: 'ok' });
});
```

Endpoint para verificar que el servidor esté vivo. Útil para pruebas manuales y herramientas de monitoreo.

### 9.6 GET `/v1/productos` — listar con filtros

```js
app.get(PATH_PRODUCTOS_V1, (req, res) => {
  const precioMenorQue = req.query.precio_lt
    ? Number(req.query.precio_lt)
    : undefined;
  const categoria = req.query.categoria;

  let productosFiltrados = productos;

  if (precioMenorQue !== undefined) {
    productosFiltrados = productosFiltrados.filter(
      p => p.precioBase < precioMenorQue
    );
  }
  if (categoria) {
    productosFiltrados = productosFiltrados.filter(
      p => p.categoria === categoria
    );
  }

  res.json(productosFiltrados);
});
```

**Puntos clave:**

- **`Number(req.query.precio_lt)`:** query params llegan como string. Sin esta conversión, `p.precioBase < "1500"` puede dar resultados raros por comparación lexicográfica. Este fue el **Bug 1** del código original de clase — el profe no convirtió y el filtro funcionaba por casualidad.
- Si `precio_lt` no viene, no se aplica el filtro. El `if` protege contra eso.
- Si ningún producto matchea los filtros, respondemos **200 con array vacío**. No 404 (el recurso existe, solo la búsqueda no tuvo resultados).

### 9.7 GET `/v1/productos/:id` — obtener uno específico

```js
app.get(PATH_PRODUCTOS_V1 + '/:id', (req, res) => {
  const id = req.params.id;
  const producto = productos[id];

  if (!producto) {
    return res.status(404).json({ error: 'Producto no encontrado' });
  }

  res.json(producto);
});
```

**Puntos clave:**

- `req.params.id` es string, pero `productos[id]` funciona igual (JS convierte automáticamente en accesos a arrays).
- Si el producto no existe → 404 con `return`. Este fue el **Bug 2** del código original: el profe hacía `res.status(404); return;` sin cerrar la respuesta, dejándola colgada.

### 9.8 POST `/v1/productos` — crear

```js
app.post(PATH_PRODUCTOS_V1, (req, res) => {
  // 1. Validar formato con Zod
  const result = productSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json(result.error.issues);
  }

  const nuevoProducto = result.data;

  // 2. Validar regla de negocio (no duplicados)
  const existente = productos.find(
    p => p.nombre === nuevoProducto.nombre && p.categoria === nuevoProducto.categoria
  );
  if (existente) {
    return res.status(409).json({ error: 'PRODUCTO_EXISTENTE' });
  }

  // 3. Crear y responder
  productos.push(nuevoProducto);
  res.status(201).json(nuevoProducto);
});
```

**Puntos clave:**

- **Dos capas de validación:** primero Zod (formato) → 400 si falla. Después regla de negocio (duplicado) → 409 si falla.
- **`return` después del 400 y del 409:** sin esos returns, el código sigue ejecutándose y termina agregando el producto + respondiendo 201, contradiciendo el error previo. Estos fueron los **Bugs 3 y 4** del código original.
- **201 Created** como código de éxito del POST. Convención REST.

### 9.9 PUT `/v1/productos/:id` — modificar total

```js
app.put(PATH_PRODUCTOS_V1 + '/:id', (req, res) => {
  // 1. Validar body con Zod
  const result = productSchema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json(result.error.issues);
  }

  const id = req.params.id;
  const producto = productos[id];

  // 2. Verificar que exista
  if (!producto) {
    return res.status(404).json({ error: 'No existe' });
  }

  // 3. Verificar que no haya conflicto de nombre con OTRO producto
  const conflicto = productos.find(
    (p, index) =>
      p.nombre === result.data.nombre &&
      p.categoria === result.data.categoria &&
      index != id
  );
  if (conflicto) {
    return res.status(409).json({ error: 'Ya existe otro con ese nombre' });
  }

  // 4. Aplicar cambios
  producto.nombre = result.data.nombre;
  producto.precioBase = result.data.precioBase;
  producto.descripcion = result.data.descripcion;
  producto.categoria = result.data.categoria;

  res.status(200).json(producto);
});
```

**Puntos clave:**

- **Sutileza del `index != id`:** al buscar conflicto, excluimos el producto que estamos modificando (si no le cambiamos el nombre, no queremos que se acuse a sí mismo de duplicado).
- Este endpoint está **mejor escrito** que el POST en el código original. Fue subido por Juani después de clase con más cuidado. Cada `if` tiene su `return` correctamente — el patrón canónico aplicado.

### 9.10 DELETE `/v1/productos/:id` — eliminar

```js
app.delete(PATH_PRODUCTOS_V1 + '/:id', (req, res) => {
  const id = req.params.id;

  if (!productos[id]) {
    return res.status(404).json({ error: 'No existe' });
  }

  productos.splice(id, 1);
  res.status(204).send();
});
```

**Puntos clave:**

- **`splice(id, 1)`:** remueve 1 elemento del array empezando en `id`. Modifica el array original.
- **204 No Content** como código de éxito: DELETE se hizo, no hay body que devolver. `.send()` sin argumentos cierra la respuesta.

### 9.11 Arranque del servidor

```js
const puerto = 3000;
app.listen(puerto, () => {
  console.log('Servidor en puerto ' + puerto);
});
```

---

## 10. Los 4 bugs del código original de clase 🔴

En la clase en vivo, Juani escribió el código apurado hacia el final y subió al repo una versión con **4 bugs**. Vale la pena conocerlos porque caen en patrones típicos que se repiten en principiantes:

| # | Endpoint | Problema | Arreglo |
|---|---|---|---|
| 1 | GET `/productos` | Comparación string vs number en filtro | `Number(req.query.precio_lt)` |
| 2 | GET `/productos/:id` | 404 sin cerrar respuesta | `return res.status(404).json({...})` |
| 3 | POST `/productos` | Falta `return` después del 400 | Agregar `return` |
| 4 | POST `/productos` | Falta `return` después del 409 | Agregar `return` |

**Patrón común en 2, 3 y 4:** olvidarse del `return` después de responder, o no cerrar la respuesta. Son la familia de bugs más común en Express.

El PUT del código original **no tiene estos bugs** porque Juani lo subió después con más cuidado. Podés compararlos lado a lado para ver la diferencia entre código apurado y código prolijo.

Para la versión corregida completa del MegaSuper (con PATCH agregado como bonus), están disponibles los archivos `recorrido-express-punto10-parte1` (fiel a clase con bugs arreglados) y `recorrido-express-punto10-parte2` (mejorado con ids propios y patterns más prolijos).

---

## 11. Tabla de respuestas típicas por endpoint 🟡

Resumen de códigos HTTP esperados para cada endpoint del MegaSuper:

| Método | Ruta | Éxito | Errores posibles |
|---|---|---|---|
| GET | `/v1/healthcheck` | 200 | — |
| GET | `/v1/productos` | 200 (incluso con `[]`) | — |
| GET | `/v1/productos/:id` | 200 | 404 si no existe |
| POST | `/v1/productos` | 201 | 400 (formato), 409 (duplicado) |
| PUT | `/v1/productos/:id` | 200 | 400 (formato), 404 (no existe), 409 (duplicado) |
| DELETE | `/v1/productos/:id` | 204 | 404 si no existe |

---

## 12. La forma mental a internalizar 🔴

Si pudieras llevar una sola cosa de esta clase, que sea esto:

> **Express es un framework de inversión de control. Vos registrás rutas y middlewares. Express decide cuándo ejecutarlos. Cada handler recibe `(req, res)` con los datos del cliente y los métodos para responder.**
>
> **Para validar inputs, declarás un esquema Zod arriba del archivo y usás `safeParse` en cada endpoint. Zod valida formato; las reglas de negocio las validás vos.**
>
> **En cualquier `if` de error: `return res.status(CODIGO).json({ error: ... })`. Siempre. Sin excepciones. El 90% de los bugs vienen de olvidarte de eso.**

---

## 13. Resumen compacto para repaso rápido

| Concepto | Dato clave |
|---|---|
| Express | Framework Node que simplifica servidores HTTP con inversión de control |
| Zod | Biblioteca de validación de esquemas (no es parte de Express) |
| Setup | `npm init -y`, `"type": "module"`, `npm install express zod`, `.gitignore` |
| Script dev | `"dev": "node --watch index.js"` |
| Servidor mínimo | `express()` + `app.listen(puerto, callback)` |
| Ruta | `app.METODO('/path', (req, res) => {...})` |
| `req.params` | Path variables (`/:id`). Strings. |
| `req.query` | Query params (`?x=y`). Strings. |
| `req.body` | Body JSON parseado. Requiere `express.json()`. |
| Middleware | Función que se ejecuta antes del handler. Registrada con `app.use()`. |
| `next()` | Avisa a Express para pasar al siguiente. No corta la función JS. |
| `res.status(N)` | Setea código, no envía. |
| `res.json(x)` | Convierte a JSON y envía. |
| Bug clásico 1 | `res.status(404); return;` sin cerrar respuesta. |
| Bug clásico 2 | `res.json()` sin `return`, sigue ejecutando código. |
| Esquema Zod | `z.object({ campo: z.tipo().restriccion() })` |
| Validar | `schema.safeParse(req.body)` → `{ success, data | error }` |
| Zod valida | Estructura y tipos. No reglas de negocio. |
| 400 vs 409 | 400 = formato mal; 409 = regla de negocio rota. |

---

## Checkpoint final de la Parte 3

Preguntas para chequear comprensión (de la práctica del sábado):

1. ¿Qué es Express y qué te ahorra comparado con Node puro?
2. ¿Qué significa "inversión de control" en el contexto de Express?
3. Explicá cada línea del setup mínimo de Express: `express()`, `app.use(express.json())`, `app.listen()`.
4. Si definís `app.get('/productos/:id', (req, res) => {...})`, ¿qué hay en `req.params.id` cuando llega un GET a `/productos/7`? ¿Y en `req.body`?
5. ¿Por qué siempre se pone `return` después de responder en un `if`?
6. Si un middleware no llama a `next()` ni responde, ¿qué pasa?
7. Para un POST con validación: ¿qué código HTTP devuelve cuando el body está mal formado? ¿Y cuando choca con una regla de negocio?
8. Diferencia entre lo que valida Zod y lo que validás vos.
9. ¿Cuál es la diferencia entre `res.status(404)` y `res.status(404).json({...})`?
10. En el código real del MegaSuper, mencioná al menos 3 de los 4 bugs que tiene y cómo se arreglan.

Las respuestas consolidadas están en el **complemento-semana3-practica**.

---

## Qué viene la próxima semana

**Semana 4 práctica.** Anuncio del profe al final de clase: en la próxima clase van a empezar a **separar el código en capas** (routes, controllers, services). El archivo `index.js` actual mezcla todo — lógica de rutas, reglas de negocio, acceso a datos. Eso funciona para una POC, pero no escala. La próxima clase introduce la arquitectura en capas que va a ser central para todo el resto del TP.

Spoiler: Juani usó brevemente la palabra **"controller"** al final de la clase para describir lo que estábamos escribiendo. Esa es la primera capa que vas a conocer formalmente la semana que viene.

---

**FIN DE PARTE 3 — FIN DEL APUNTE MAESTRO DE SEMANA 3 PRÁCTICA**
