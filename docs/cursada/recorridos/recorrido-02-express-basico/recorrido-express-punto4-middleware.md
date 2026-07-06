# Recorrido Express — Punto 4

## `app.use(express.json())` — qué es un middleware

> **Sobre este documento:** Cuarto paso del recorrido. En el punto 3 vimos cómo definir rutas con `app.get`. Ahora toca una línea que aparece en el 99% de los servidores Express y que casi nadie explica bien: `app.use(express.json())`. Para entenderla, primero hay que entender **qué es un middleware**.

---

## 1. El problema que resuelve un middleware

Imaginate que tu servidor tiene 15 rutas, y en todas querés:
- Loguear en consola qué petición llegó (método + URL + hora).
- Chequear que el usuario esté autenticado (salvo algunas pocas rutas).
- Parsear el JSON del body si es un POST o PUT.
- Medir cuánto tarda en responder.

Si metieras todo eso **dentro** de cada handler, terminarías repitiendo el mismo código 15 veces. Horrible.

La solución de Express es permitirte **insertar funciones "en el medio"** entre la llegada de una petición y el handler de la ruta. A esas funciones se las llama **middleware** (literalmente: "software del medio").

---

## 2. El ciclo de vida de una petición

Así es como Express procesa una petición sin middlewares:

```
Cliente manda petición  →  Express busca ruta que matchee  →  Ejecuta handler  →  Respuesta
```

Con middlewares, se inserta una cadena de pasos en el medio:

```
Cliente manda petición
       ↓
Middleware 1 (ej: logger)
       ↓
Middleware 2 (ej: parsear JSON)
       ↓
Middleware 3 (ej: verificar autenticación)
       ↓
Handler de la ruta
       ↓
Respuesta
```

Cada middleware es una función que recibe `req`, `res` y un tercer parámetro `next`, que es otra función. Cuando el middleware termina lo suyo, llama a `next()` y Express pasa al siguiente eslabón de la cadena.

---

## 3. Analogía: seguridad del aeropuerto

Pensalo así: cuando vas a tomar un avión, no vas directo a la puerta de embarque. Pasás por varios filtros en cadena:

1. **Check-in:** registran tu equipaje, te dan el boarding pass.
2. **Migraciones:** revisan tu pasaporte.
3. **Seguridad:** pasás por el escáner, te sacan el agua.
4. **Puerta de embarque:** acá sí, finalmente subís al avión.

Cada filtro puede:
- **Dejarte pasar** al siguiente (como `next()`).
- **Modificarte** un poco en el camino (te sacan el agua, te sellan el pasaporte).
- **Frenarte definitivamente** (no te dejan pasar, te mandan de vuelta).

Un middleware es exactamente eso: un filtro en la cadena por la que pasa la petición antes de llegar al "avión" (el handler de la ruta).

---

## 4. Cómo se registra un middleware

Con `app.use()`:

```js
app.use(funcionMiddleware);
```

Ejemplo de un middleware casero que loguea cada petición:

```js
app.use((req, res, next) => {
  console.log(`${req.method} ${req.url}`);
  next();   // ← muy importante: pasarle el control al siguiente eslabón
});
```

Si en ese middleware **no llamás a `next()`**, la cadena se interrumpe y la petición queda colgada para siempre. El cliente nunca recibe respuesta (igual que el bug que vimos en el punto 3 cuando hacés `res.status(404); return;`).

---

## 5. `express.json()` — el middleware estrella

Ahora sí, con esta base ya podemos entender esta línea:

```js
app.use(express.json());
```

`express.json()` es una **función que devuelve un middleware**. Cuando la llamás con `()`, te da una función `(req, res, next) => {...}` que hace lo siguiente:

- Mira si la petición tiene un body.
- Si el body viene en formato JSON (header `Content-Type: application/json`), lo **parsea** (lo convierte de string crudo a un objeto JavaScript).
- Mete ese objeto en `req.body`.
- Llama a `next()` para seguir la cadena.

### Por qué es necesario

El body de una petición HTTP, cuando llega al servidor, viene como **texto crudo**. No como un objeto JavaScript. Pensá lo que te manda Postman cuando hacés un POST:

```http
POST /productos HTTP/1.1
Content-Type: application/json

{"nombre": "Pepsi", "precioBase": 2500}
```

Ese `{"nombre": "Pepsi", "precioBase": 2500}` es un **string**. Un chorizo de texto. No es un objeto JavaScript.

Si en tu handler hacés esto **sin el middleware**:

```js
app.post('/productos', (req, res) => {
  console.log(req.body);   // undefined o vacío
});
```

No vas a ver nada, porque nadie leyó y parseó ese texto.

Con `app.use(express.json())` registrado antes de las rutas, Express se encarga de:
1. Leer el body crudo.
2. Hacer `JSON.parse()` de ese string.
3. Guardar el resultado en `req.body`.

Y entonces:

```js
app.post('/productos', (req, res) => {
  console.log(req.body);   // { nombre: "Pepsi", precioBase: 2500 }
});
```

---

## 6. El orden importa

Los middlewares se ejecutan **en el orden en que fueron registrados**. Por eso se registra `app.use(express.json())` **antes** de las rutas:

```js
const app = express();

app.use(express.json());   // ← primero el middleware

app.post('/productos', (req, res) => {
  // Para cuando llega acá, req.body ya está parseado
  console.log(req.body);
});

app.listen(3000);
```

Si lo pusieras al revés (primero las rutas, después `app.use`), el middleware no correría antes de las rutas registradas antes y `req.body` estaría vacío.

---

## 7. Middlewares que frenan el flujo

Un middleware puede también **cortar la cadena** y responder directamente, sin llamar a `next()`. Ejemplo típico: autenticación.

```js
app.use((req, res, next) => {
  const token = req.headers.authorization;

  if (!token) {
    // No tiene token → cortamos acá, no llamamos a next()
    return res.status(401).json({ error: 'No autorizado' });
  }

  // Tiene token → validarlo... y dejamos pasar
  next();
});
```

Si el middleware responde con `res.json()` y retorna sin llamar a `next()`, la petición nunca llega al handler de la ruta. Es el "no pasás migraciones" de la analogía del aeropuerto.

En la materia no van a implementar autenticación, pero es la forma mental que vale la pena tener: **un middleware o deja pasar (`next()`) o corta el flujo respondiendo**. Nunca ambas.

---

## 8. Middlewares específicos para rutas

También podés aplicar un middleware **solo a ciertas rutas**, pasándolo como argumento intermedio:

```js
app.post('/productos', miMiddleware, (req, res) => {
  // Solo esta ruta pasa por miMiddleware antes del handler
});
```

Esto no lo usamos en el MegaSuper (por ahora), pero lo vas a ver cuando la materia avance con autenticación y validaciones más sofisticadas.

---

## 9. Ejemplos de middlewares comunes en la industria

Solo para que los nombres te suenen si alguna vez los ves:

| Middleware | Para qué sirve |
|---|---|
| `express.json()` | Parsear bodies JSON |
| `express.urlencoded()` | Parsear bodies de formularios HTML |
| `cors` | Permitir peticiones desde otros dominios (viene más adelante en la materia) |
| `morgan` | Logger de peticiones con formato lindo |
| `helmet` | Añade headers de seguridad |
| `express-rate-limit` | Limita cuántas peticiones puede hacer un IP por minuto |

Todos siguen el mismo patrón: `app.use(middleware())`.

---

## 10. Resumen conceptual

> **Un middleware es una función que se ejecuta entre la llegada de una petición y el handler de la ruta. Puede leer o modificar `req` y `res`, puede llamar a `next()` para seguir la cadena, o puede cortar el flujo respondiendo directamente.**
>
> **`express.json()` es un middleware que lee el body crudo de la petición, lo parsea como JSON, y lo deja disponible en `req.body` para que lo uses en tus handlers.**

Cuando veas esa línea mágica al principio de cualquier archivo Express:

```js
app.use(express.json());
```

Ya no es magia. Ahora sabés exactamente qué hace y por qué está ahí.

---

## Checkpoint rápido

Antes de avanzar al punto 5:

1. ¿Qué es un middleware? Respondé con tus palabras, sin tecnicismos.
2. ¿Para qué sirve el tercer parámetro `next` en un middleware?
3. ¿Qué pasa si un middleware no llama a `next()` ni responde?
4. Si omitís `app.use(express.json())` del servidor, ¿qué pasa cuando hacés un POST con body JSON? ¿Por qué?
5. ¿Por qué `app.use(express.json())` se registra antes de las rutas y no después?

---

## Qué viene después

**Punto 5 del recorrido: "Query params → `req.query`"** — ya tenemos rutas funcionando y sabemos qué es un middleware. Ahora empezamos a ver las tres formas de **recibir datos** del cliente. La primera: los filtros que van en la URL después del `?`.

---

**FIN DEL PUNTO 4**
