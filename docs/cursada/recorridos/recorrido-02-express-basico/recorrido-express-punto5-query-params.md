# Recorrido Express — Punto 5

## Query params → `req.query`

> **Sobre este documento:** Quinto paso del recorrido. Ya sabés crear rutas y entendés cómo responder. Ahora toca la primera de tres formas de **recibir datos** del cliente: los **query params**. Son los valores que van después del `?` en la URL y se usan principalmente para filtros y búsquedas.

---

## 1. Qué es un query param

Cuando buscás algo en Mercado Libre o Google, mirá la URL:

```
https://listado.mercadolibre.com.ar/telefonos?price=100000-200000&condition=new
```

Todo lo que va después del `?` son **query params** (parámetros de consulta). En ese ejemplo hay dos:
- `price=100000-200000`
- `condition=new`

Se separan entre sí con `&`. La sintaxis general es:

```
/ruta?clave1=valor1&clave2=valor2&clave3=valor3
```

Los query params son pares **clave-valor** que viajan en la URL. Sirven para que el cliente le pase información extra al servidor, típicamente **filtros** de búsqueda.

---

## 2. Ejemplos típicos

Algunos casos donde tienen sentido:

```
GET /productos?categoria=Bebidas
GET /productos?precio_lt=1000
GET /productos?precio_lt=1000&categoria=Bebidas
GET /usuarios?pais=Argentina&edad_min=18
GET /articulos?orden=fecha&direccion=desc
```

Todos son GETs con filtros. La regla general es: **si es para filtrar, ordenar o paginar una búsqueda, va como query param**.

---

## 3. Cómo los lee Express: `req.query`

Express los parsea por vos y te los deja listos en un objeto: **`req.query`**.

Si el cliente pide:

```
GET /productos?categoria=Bebidas&precio_lt=1500
```

Dentro de tu handler, `req.query` vale:

```js
{
  categoria: "Bebidas",
  precio_lt: "1500"
}
```

Y lo usás así:

```js
app.get('/productos', (req, res) => {
  const categoria = req.query.categoria;     // "Bebidas"
  const precioMax = req.query.precio_lt;     // "1500"

  console.log(categoria, precioMax);
  res.json({ categoria, precioMax });
});
```

---

## 4. Ejemplo completo: filtrar productos

Veamos un ejemplo real de filtrado de productos, paso a paso:

```js
import express from 'express';

const app = express();
app.use(express.json());

// Lista en memoria (más adelante será una base de datos)
const productos = [
  { nombre: 'Coca', precioBase: 2500, categoria: 'Bebidas' },
  { nombre: 'Harina', precioBase: 1000, categoria: 'Alimentos' },
  { nombre: 'Fideos', precioBase: 1200, categoria: 'Alimentos' },
  { nombre: 'Aceite', precioBase: 6000, categoria: 'Alimentos' },
];

app.get('/productos', (req, res) => {
  // Extraigo los posibles filtros de req.query
  const precioMax = req.query.precio_lt;
  const categoria = req.query.categoria;

  // Arranco con la lista completa
  let resultado = productos;

  // Si me mandaron precio_lt, filtro por ese criterio
  if (precioMax) {
    resultado = resultado.filter(p => p.precioBase < Number(precioMax));
  }

  // Si me mandaron categoria, filtro por esa categoría
  if (categoria) {
    resultado = resultado.filter(p => p.categoria === categoria);
  }

  // Devuelvo lo que quedó después de aplicar los filtros
  res.json(resultado);
});

app.listen(3000);
```

Probalo con Postman:

| Petición | Qué devuelve |
|---|---|
| `GET /productos` | Los 4 productos |
| `GET /productos?categoria=Bebidas` | Solo la Coca |
| `GET /productos?precio_lt=1500` | Harina y Fideos |
| `GET /productos?precio_lt=1500&categoria=Alimentos` | Harina y Fideos |
| `GET /productos?precio_lt=500` | `[]` (array vacío) |

---

## 5. Trampa clave: los query params llegan como STRINGS

Este es un detalle sutil que confunde a todo el mundo la primera vez:

> **Los valores en `req.query` siempre son strings. SIEMPRE.**

Aunque en la URL escribas `?precio_lt=1500` y el `1500` se vea como un número, en `req.query.precio_lt` llega como el **string** `"1500"`. Esto es así porque la URL es texto — no hay forma de distinguir un "1500 número" de un "1500 texto" en la URL.

### Por qué te puede explotar en la cara

Mirá esta línea:

```js
resultado = resultado.filter(p => p.precioBase < precioMax);
```

Si `precioMax` llegó como `"1500"` (string) y `p.precioBase` es `1000` (número), JavaScript hace **comparación extraña**: convierte el string a número si puede, y la compara.

En este caso `1000 < "1500"` → JavaScript convierte `"1500"` a número y devuelve `true`. Funciona.

Pero pruebas con otros casos:

```js
"1000" < 500    // true!  (compara como strings: "1" es menor que "5")
"500" < 100     // false!  (mismo problema)
"abc" < 100     // false   (NaN en comparación)
```

Un día tu filtro funciona y otro día devuelve basura. Clásico bug nocturno.

### La solución: siempre convertir explícitamente

```js
resultado = resultado.filter(p => p.precioBase < Number(precioMax));
```

Con `Number(precioMax)`, forzás la conversión a número antes de comparar. Ahora la comparación es número vs número, predecible.

Alternativas equivalentes:

```js
Number(precioMax)   // "1500" → 1500
parseInt(precioMax) // "1500" → 1500
+precioMax          // "1500" → 1500 (el operador unario + convierte)
```

**Regla:** si el query param representa un número, convertilo apenas lo leés. Mejor aún, convertilo una sola vez y usá la variable convertida:

```js
const precioMax = Number(req.query.precio_lt);
// ... ahora usás precioMax, ya es número
```

---

## 6. Qué pasa si no mandan el query param

Si el cliente hace `GET /productos` **sin** query params, `req.query` es un objeto **vacío** `{}`. Y `req.query.precio_lt` vale `undefined`.

Por eso en el ejemplo del filtro usamos `if (precioMax)` antes de aplicar el filter:

```js
if (precioMax) {
  resultado = resultado.filter(...);
}
```

Si `precioMax` es `undefined`, el `if` es falso y no filtramos. Si es cualquier otro valor, filtramos. Simple y limpio.

---

## 7. Query params con el mismo nombre: arrays

Caso menos común pero útil: si el cliente manda el mismo query param varias veces, Express te lo da como **array**:

```
GET /productos?categoria=Bebidas&categoria=Alimentos
```

`req.query.categoria` vale `["Bebidas", "Alimentos"]`.

No lo vas a necesitar en el TP pero buen dato para no sorprenderte.

---

## 8. ¿Cuándo usar query params y cuándo no?

| Usar query params para... | No usar query params para... |
|---|---|
| Filtrar búsquedas (`?categoria=X`) | Identificar un recurso específico (`/productos/:id`) |
| Ordenar (`?orden=precio`) | Mandar datos para crear/modificar (va en el body) |
| Paginar (`?page=2&limit=10`) | Credenciales, tokens (van en headers) |
| Opciones de formato (`?formato=xml`) | Datos sensibles (se ven en la URL, quedan en logs) |

La regla de oro:

> **Si es información opcional que modifica una búsqueda, va en query params. Si es la identificación de un recurso específico, va en el path. Si son datos que se crean o modifican, van en el body.**

Los otros dos (path variables y body) vienen en los puntos 6 y 7 del recorrido.

---

## 9. Forma mental

> **`req.query` es un objeto que Express te arma automáticamente con todos los pares clave-valor que vinieron después del `?` en la URL. Sus valores siempre son strings — si necesitás un número, convertilo vos.**

---

## Checkpoint rápido

Antes de avanzar al punto 6:

1. ¿Dónde van los query params en una URL? Dame dos ejemplos.
2. Si el cliente pide `GET /productos?categoria=Bebidas&precio_lt=1000`, ¿qué vale exactamente `req.query`?
3. ¿Por qué `precio_lt` llega como `"1000"` (string) y no como `1000` (número)?
4. ¿Qué problema puede haber si comparás directamente `p.precioBase < req.query.precio_lt`? ¿Cómo lo arreglás?
5. Si el cliente no manda ningún query param, ¿qué vale `req.query`?

---

## Qué viene después

**Punto 6 del recorrido: "Path variables → `req.params`"** — la segunda forma de recibir datos. Ahora en lugar de ir después del `?`, los datos van *dentro* del path mismo, como parte de la URL. Clásico caso: `/productos/3`.

---

**FIN DEL PUNTO 5**
