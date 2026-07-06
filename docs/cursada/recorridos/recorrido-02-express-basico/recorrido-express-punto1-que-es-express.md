# Recorrido Express — Punto 1

## Qué es Express y por qué existe

> **Sobre este documento:** Este es el primer paso de un recorrido de 9 puntos para que el backend con Express te cierre de verdad. Acá no hay código que tengas que escribir todavía — esto es conceptual. El objetivo es que cuando veas el código de Express, sepas qué está haciendo por detrás y qué te está ahorrando.

---

## 1. La pregunta de fondo

Cuando escribiste `npm install express` en clase, instalaste algo. Pero… ¿qué cosa? ¿Y por qué hacía falta instalarla?

La respuesta corta:

> **Express es código que otra gente ya escribió para que vos no tengas que escribirlo cada vez que querés hacer un servidor web.**

Pero para que esa oración signifique algo real, tenés que ver *qué* es lo que Express te ahorra. Así que vamos a hacer el viaje al revés:

1. Primero te muestro cómo sería la vida **sin Express**, usando solo Node.js pelado.
2. Después ves lo mismo **con Express**.
3. La diferencia va a ser obvia.

---

## 2. La vida sin Express: servidor "a mano" con Node

Node.js viene con un módulo nativo que se llama `http`. Con eso solo, ya podés hacer un servidor web. Pero mirá cómo se ve el código:

```js
import http from 'node:http';

// Creo el servidor y le paso una función que se ejecuta CADA VEZ
// que alguien le manda una petición.
const server = http.createServer((req, res) => {

  // Tengo que mirar la URL a mano para saber qué me pidieron
  const url = req.url;              // ej: "/productos/3"
  const metodo = req.method;        // ej: "GET" o "POST"

  // ¿Es un GET a /productos?
  if (metodo === 'GET' && url === '/productos') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ mensaje: 'lista de productos' }));
    return;
  }

  // ¿Es un GET a /productos/ALGO? (obtener un producto por id)
  if (metodo === 'GET' && url.startsWith('/productos/')) {
    const id = url.split('/')[2];   // tengo que parsear el id a mano
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify({ id: id }));
    return;
  }

  // ¿Es un POST a /productos?
  if (metodo === 'POST' && url === '/productos') {
    // Leer el body acá es un quilombo aparte:
    // los datos llegan de a pedazos y hay que ir juntándolos
    let body = '';
    req.on('data', chunk => { body += chunk; });
    req.on('end', () => {
      const datos = JSON.parse(body);   // y ojo si viene mal formado, explota
      res.writeHead(201, { 'Content-Type': 'application/json' });
      res.end(JSON.stringify({ creado: datos }));
    });
    return;
  }

  // Si nada matchea, 404 a mano
  res.writeHead(404);
  res.end('Not Found');
});

server.listen(3000);
```

### Mirá todo lo que tuviste que hacer vos a mano:

1. **Comparar la URL con `if` y `startsWith`** para decidir qué ruta era.
2. **Parsear el id** de la URL con `split('/')`.
3. **Setear los headers** de respuesta (`Content-Type: application/json`) cada vez que respondés.
4. **Convertir el objeto a JSON** con `JSON.stringify` manualmente.
5. **Leer el body de a pedazos** con eventos (`req.on('data')`, `req.on('end')`). Los datos llegan en chunks y vos los vas concatenando.
6. **Parsear el JSON del body** con `JSON.parse` (y si viene mal, tenés que catcher el error).
7. **Manejar el 404** a mano para cuando ninguna ruta matchea.
8. **Query params, path variables, cookies, archivos subidos** → todo eso también a mano.

Ahora imaginate una aplicación real con 30 rutas. Ese `if/else if/else if...` gigante es el infierno. Y es lo mismo que todos los desarrolladores del mundo tuvieron que escribir durante años.

---

## 3. La vida con Express: el mismo servidor

Mismo servidor que arriba, ahora con Express:

```js
import express from 'express';

const app = express();
app.use(express.json());   // esto te deja leer bodies JSON sin drama

// GET a /productos
app.get('/productos', (req, res) => {
  res.json({ mensaje: 'lista de productos' });
});

// GET a /productos/:id (el :id es una variable)
app.get('/productos/:id', (req, res) => {
  const id = req.params.id;          // Express ya lo parseó por vos
  res.json({ id: id });
});

// POST a /productos
app.post('/productos', (req, res) => {
  const datos = req.body;            // Express ya leyó y parseó el body
  res.status(201).json({ creado: datos });
});

app.listen(3000);
```

### Mirá las diferencias:

| Lo que hacías a mano con Node | Lo que hacés con Express |
|---|---|
| `if (metodo === 'GET' && url === '/productos')` | `app.get('/productos', ...)` |
| `url.split('/')[2]` para sacar el id | `req.params.id` |
| Leer body con `req.on('data')` y eventos | `req.body` directamente |
| `res.writeHead(200, { 'Content-Type': ... })` + `JSON.stringify` | `res.json({...})` |
| 404 a mano al final | Express lo maneja solo |

El código pasó de **~30 líneas confusas** a **~10 líneas claras**. Y la app escala bien: agregar una ruta nueva es una línea más, no un `else if` más en un monstruo creciendo.

---

## 4. Entonces, ¿qué es Express?

Ahora sí, la definición con significado real:

> **Express es un *framework* para Node.js que te da herramientas listas para construir servidores web.** No te agrega nada que Node no pueda hacer — simplemente te evita repetir el mismo código aburrido y propenso a errores una y otra vez.

Express te da:
- Una forma limpia de **definir rutas** según método y path (`app.get(...)`, `app.post(...)`, etc.).
- **Parseo automático** de path variables (`:id`), query params (`?precio=100`) y bodies JSON.
- Helpers para **responder** (`res.json`, `res.status`, `res.send`).
- Un sistema de **middlewares** (lo vemos en el punto 4 del recorrido) para agregar funcionalidades como validación, autenticación, logging, etc.

### ¿Por qué se llama "framework" y no "biblioteca"?

Pequeña distinción conceptual, importante para el parcial teórico del martes (ya te lo van a preguntar tarde o temprano):

- **Biblioteca (library):** vos tenés el control. Llamás funciones de la biblioteca cuando las necesitás. Ejemplo: Lodash, Moment.
- **Framework:** el framework tiene el control. Vos le decís a Express "cuando llegue un GET a /productos, hacé esto", y Express decide cuándo ejecutar tu código. A esto se le dice **inversión de control** — el framework te llama a vos, no vos al framework.

Express es un framework porque vos no controlás el loop principal del servidor. Express controla eso y te llama cuando corresponde.

---

## 5. El nombre completo: "Express para Node"

Una confusión común: la gente dice "hice una API en Express" como si Express fuera un lenguaje o un runtime. No lo es.

```
JavaScript         ← lenguaje
   └─ Node.js      ← runtime que ejecuta JavaScript fuera del navegador
        └─ Express ← framework que corre sobre Node para hacer servidores web
```

Express **no reemplaza** a Node. Express **usa** Node por detrás. Cuando hacés `app.listen(3000)` en Express, Express internamente está llamando al `http.createServer` de Node que vimos arriba. Simplemente te oculta toda esa complejidad.

---

## 6. Alternativas a Express (contexto de la industria)

Solo para que sepas que existen. No los vas a usar en la materia, pero te aseguro que en algún momento alguien los va a mencionar y no quiero que te sientas perdido:

- **Fastify** — similar a Express, más moderno, más rápido.
- **NestJS** — framework más grande, inspirado en Angular, con arquitectura por capas opinada.
- **Koa** — hecho por los mismos creadores de Express, más minimalista.
- **Hono** — ultra liviano, pensado para edge computing.

Express sigue siendo el **estándar de facto**: el más usado, el más enseñado, el que más documentación tiene, el que más gente sabe. Por eso la cátedra lo eligió.

---

## 7. Resumen en una sola oración

> **Express es un framework que corre sobre Node.js y te ahorra escribir a mano todo el código repetitivo de un servidor web: parsear URLs, leer bodies, manejar métodos HTTP, responder JSON, etc. Te permite enfocarte en la lógica de tu app, no en los detalles del protocolo HTTP.**

---

## Checkpoint rápido

Antes de pasar al punto 2, respondete mentalmente (o en voz alta):

1. ¿Express reemplaza a Node o corre sobre Node?
2. ¿Qué diferencia hay entre una biblioteca y un framework?
3. Si tuvieras que explicarle a un compañero qué hace Express en una oración, ¿qué le dirías?
4. ¿Por qué es un problema hacer un servidor solo con el módulo `http` de Node si tu app va a tener muchas rutas?

No hay respuestas al final a propósito — son preguntas para vos, no para evaluar. Si alguna te genera duda, mencionámela en el chat antes de avanzar.

---

## Qué viene después

**Punto 2 del recorrido: "El servidor más mínimo posible"** — vamos a escribir, línea por línea, las 4-5 líneas que prenden un servidor Express y nada más. Sin rutas, sin complicaciones. Solo el esqueleto pelado para que veas la forma.

---

**FIN DEL PUNTO 1**
