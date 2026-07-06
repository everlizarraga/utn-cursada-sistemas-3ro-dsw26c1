# Recorrido Express — Punto 3

## La primera ruta: `app.get`, `req` y `res`

> **Sobre este documento:** Tercer paso del recorrido. En el punto 2 levantamos un servidor vacío que respondía 404 a todo. Ahora vamos a agregarle **la primera ruta**, la pieza fundamental de Express. Y en el camino vamos a conocer a los dos personajes principales: `req` (la petición) y `res` (la respuesta).

---

## 1. El concepto: una ruta es un "cuando pase X, hacé Y"

Una ruta en Express es básicamente una regla de este tipo:

> *"Cuando llegue una petición **GET** a la URL **/healthcheck**, ejecutá esta función."*

Y vos definís esa regla con un método de `app` que se corresponde con el verbo HTTP. Los más comunes:

| Método de Express | Verbo HTTP | Sirve para... |
|---|---|---|
| `app.get()` | GET | Obtener un recurso |
| `app.post()` | POST | Crear un recurso |
| `app.put()` | PUT | Modificar un recurso completo |
| `app.patch()` | PATCH | Modificar parcialmente un recurso |
| `app.delete()` | DELETE | Borrar un recurso |

Todos tienen la misma firma:

```js
app.METODO(ruta, funcionQueSeEjecuta)
```

---

## 2. Ejemplo mínimo: un healthcheck

Vamos a agregar una ruta que, cuando alguien le mande un GET a `/healthcheck`, responda con `{ status: 'ok' }`. Es el "¿estás vivo?" clásico de cualquier API.

```js
import express from 'express';

const app = express();

// Ruta: cuando llegue un GET a /healthcheck, ejecutá esta función
app.get('/healthcheck', (req, res) => {
  res.json({ status: 'ok' });
});

app.listen(3000, () => {
  console.log('Servidor corriendo en puerto 3000');
});
```

Con ese código, si abrís el navegador en `http://localhost:3000/healthcheck`, vas a ver:

```json
{ "status": "ok" }
```

Y si probás con Postman con `GET http://localhost:3000/healthcheck`, misma respuesta, con código 200.

¡Perfecto! Ya tenés una ruta viva. Ahora vamos a entender **todo lo que acaba de pasar**.

---

## 3. Analicemos la ruta línea por línea

```js
app.get('/healthcheck', (req, res) => {
  res.json({ status: 'ok' });
});
```

### `app.get(...)`

Le estás diciendo a `app`: *"Registrate una ruta para el método GET."*

Los argumentos son dos:
1. **La ruta (path):** `/healthcheck` — la URL a la que tiene que venir la petición.
2. **El handler (manejador):** la función que se va a ejecutar cuando llegue una petición que matchee.

### La función handler: `(req, res) => { ... }`

Esta función es **código que escribiste vos, pero que no llamás vos**. La llama Express automáticamente cada vez que llega una petición que matchea con esta ruta.

Esto es exactamente la **inversión de control** que vimos en el punto 1: vos no decidís cuándo se ejecuta. Express decide.

Cuando Express la llama, le pasa **dos argumentos** a tu función:
- **`req`** (de *request*): un objeto con toda la información de la petición que llegó.
- **`res`** (de *response*): un objeto con métodos para construir la respuesta.

Los nombres `req` y `res` son pura convención. Podés ponerles `pepe` y `juan` y funcionaría igual. Pero toda la documentación del mundo usa `req` y `res`, así que respetalo.

---

## 4. El objeto `req` — qué te pidió el cliente

`req` tiene **todo** lo que el cliente mandó. Algunas propiedades clave:

| Propiedad | Qué contiene | Ejemplo |
|---|---|---|
| `req.method` | El verbo HTTP usado | `"GET"`, `"POST"` |
| `req.url` | La URL completa pedida | `"/productos/3?categoria=Bebidas"` |
| `req.params` | Las variables de ruta parseadas | `{ id: "3" }` |
| `req.query` | Los query params parseados | `{ categoria: "Bebidas" }` |
| `req.body` | El cuerpo del mensaje (en POST/PUT/PATCH) | `{ nombre: "Pepsi", precio: 1500 }` |
| `req.headers` | Los encabezados HTTP | `{ "content-type": "application/json", ... }` |

No te preocupes por `req.params`, `req.query` y `req.body` todavía — cada uno tiene su punto dedicado más adelante (puntos 5, 6 y 7 del recorrido).

Lo importante ahora es la idea general:

> **`req` es la ventana a lo que te mandaron. Todo lo que sepas del cliente, lo sabés mirando `req`.**

---

## 5. El objeto `res` — cómo le respondés

`res` tiene **métodos** (no propiedades) para construir la respuesta que le vas a mandar de vuelta al cliente. Los más usados:

| Método | Qué hace |
|---|---|
| `res.status(codigo)` | Setea el código de estado HTTP (200, 404, 500, etc.) |
| `res.json(objeto)` | Convierte el objeto a JSON y lo envía como respuesta |
| `res.send(texto)` | Envía texto plano como respuesta |
| `res.end()` | Termina la respuesta sin enviar body |

Importante: **`res.json()` y `res.send()` terminan la respuesta.** Una vez que los llamás, la respuesta se fue. No podés llamarlos dos veces seguidas (Express se queja).

En cambio, **`res.status()` no termina nada** — solo setea el código. Por eso lo podés **encadenar**:

```js
res.status(201).json({ id: 1, nombre: 'Pepsi' });
```

Eso lee: *"Respondé con código 201, y el body va a ser este JSON."*

---

## 6. Códigos de estado comunes (repaso rápido)

Cuando respondés, Express por defecto usa el **código 200 (OK)** si no le decís otra cosa. Pero muchas veces querés un código distinto:

| Código | Nombre | Cuándo usarlo |
|---|---|---|
| 200 | OK | Todo salió bien (default en GET) |
| 201 | Created | Creaste un recurso (POST exitoso) |
| 204 | No Content | Todo salió bien pero no hay nada que devolver (típico en DELETE) |
| 400 | Bad Request | El cliente mandó algo mal (ej: falta un campo) |
| 404 | Not Found | El recurso pedido no existe |
| 409 | Conflict | Conflicto con el estado actual (ej: ya existe un recurso con ese nombre) |
| 500 | Internal Server Error | Explotó algo en tu código |

---

## 7. Algunos ejemplos de respuestas

### Respuesta exitosa con JSON

```js
app.get('/healthcheck', (req, res) => {
  res.json({ status: 'ok' });   // Código 200 por default
});
```

### Respuesta con código explícito

```js
app.post('/productos', (req, res) => {
  // ... lógica de crear ...
  res.status(201).json({ id: 5, nombre: 'Pepsi' });
});
```

### Respuesta de error

```js
app.get('/productos/:id', (req, res) => {
  // ... lógica ...
  if (!productoEncontrado) {
    res.status(404).json({ error: 'Producto no encontrado' });
    return;   // ← importantísimo, te cuento ya por qué
  }
  res.json(productoEncontrado);
});
```

### Respuesta sin body (DELETE exitoso)

```js
app.delete('/productos/:id', (req, res) => {
  // ... lógica ...
  res.status(204).send();   // 204 = No Content
});
```

---

## 8. El error silencioso más común: olvidarse del `return`

Esto es clave y te va a pasar más de una vez. Mirá este código:

```js
app.get('/productos/:id', (req, res) => {
  if (noEncontrado) {
    res.status(404).json({ error: 'No encontrado' });
    // ← ACÁ FALTA UN RETURN
  }
  res.json(producto);   // ← esto se ejecuta IGUAL
});
```

¿El problema? Después de `res.status(404).json(...)`, **la función JavaScript sigue corriendo**. `res.json()` no es `return` — solo envía la respuesta HTTP. La función sigue, llega a la última línea, intenta mandar `producto` (que puede ser `undefined`), y Express te tira un error feo:

```
Error: Cannot set headers after they are sent to the client
```

Traducción: *"Ya mandaste una respuesta, no podés mandar otra."*

**La solución** es agregar `return` después de cada respuesta que cierra el flujo:

```js
app.get('/productos/:id', (req, res) => {
  if (noEncontrado) {
    res.status(404).json({ error: 'No encontrado' });
    return;   // ← corta la ejecución de la función
  }
  res.json(producto);
});
```

O, más compacto, aprovechando que `res.status().json()` devuelve algo que podés retornar:

```js
if (noEncontrado) {
  return res.status(404).json({ error: 'No encontrado' });
}
```

Tatuate esto: **después de responder, `return`.**

---

## 9. Otro error sutil: responder sin cerrar la respuesta

Mirá este código trampa:

```js
app.get('/productos/:id', (req, res) => {
  if (noEncontrado) {
    res.status(404);   // ← solo setea código, no envía nada
    return;
  }
  res.json(producto);
});
```

Parece razonable: seteás el 404 y cortás con `return`. Pero `res.status(404)` **por sí solo no envía la respuesta**. Solo marca "el código va a ser 404 cuando la envíe". Al hacer `return` sin cerrar la respuesta con `.send()` o `.json()` o `.end()`, la petición **queda colgada** — el cliente se queda esperando una respuesta que nunca llega, hasta que el navegador o Postman se cansa y tira timeout.

Lo correcto:

```js
if (noEncontrado) {
  return res.status(404).json({ error: 'No encontrado' });
  // O al menos: return res.status(404).send();
}
```

**Regla:** `status` setea, `json`/`send`/`end` envían. Siempre cerrá la respuesta con uno de los tres.

---

## 10. Múltiples rutas: se evalúan en orden de registro

Podés tener todas las rutas que quieras en el mismo `app`:

```js
app.get('/healthcheck', (req, res) => {
  res.json({ status: 'ok' });
});

app.get('/productos', (req, res) => {
  res.json([{ nombre: 'Coca' }, { nombre: 'Harina' }]);
});

app.get('/usuarios', (req, res) => {
  res.json([{ nombre: 'Juan' }]);
});
```

Express las evalúa en orden: cuando llega una petición, recorre las rutas registradas de arriba hacia abajo hasta encontrar una que matchee. La primera que matchea, se ejecuta. Las demás se ignoran.

Si ninguna matchea → 404 automático.

---

## 11. La forma mental que te conviene tener

> **Express es una función gigante que dice: "cuando llegue una petición, fijate si matchea con alguna ruta registrada. Si sí, ejecutá el handler pasándole `req` y `res`. Si no, 404."**
>
> Tu trabajo es escribir los handlers. El resto lo hace Express.

---

## Checkpoint rápido

Antes de avanzar al punto 4:

1. ¿Cuáles son los dos argumentos que recibe un handler en Express? ¿Qué representa cada uno?
2. ¿Quién llama a la función handler? ¿Vos o Express?
3. ¿Qué diferencia hay entre `res.status(404)` y `res.status(404).json({...})`? ¿Por qué es importante?
4. Si no ponés `return` después de responder, ¿qué pasa? Explicalo con tus palabras.
5. ¿En qué orden evalúa Express las rutas cuando llega una petición?

---

## Qué viene después

**Punto 4 del recorrido: "`app.use(express.json())` — qué es un middleware"** — ahora vamos a hablar de una línea que aparece en todos los servidores Express del mundo, pero que casi nadie explica. Vas a ver qué es un middleware, para qué sirve, y por qué sin `express.json()` el `req.body` llega vacío.

---

**FIN DEL PUNTO 3**
