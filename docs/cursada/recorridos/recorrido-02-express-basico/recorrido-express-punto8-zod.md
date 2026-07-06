# Recorrido Express — Punto 8

## Zod — validación de bodies como adultos

> **Sobre este documento:** Octavo paso del recorrido. En el punto 7 vimos que validar a mano el body de un POST es un quilombo que crece descontroladamente. Ahora toca la solución: **Zod**, una biblioteca que te deja declarar el esquema de lo que esperás y valida por vos. Es la última pieza antes de armar el MegaSuper completo en el punto 9.

---

## 1. Qué es Zod y por qué existe

Zod es una **biblioteca de validación de esquemas** para JavaScript/TypeScript. Su idea central es:

> *"En lugar de escribir ifs para validar cada campo, declarame el esquema de lo que esperás como un objeto, y yo me encargo de verificar si los datos cumplen con eso."*

En una línea: **Zod te deja definir cómo debe verse un objeto y te dice si un input concreto cumple o no.**

No es parte de Express ni de Node. Es una biblioteca independiente. Se instala con:

```bash
npm install zod
```

Y se importa:

```js
import { z } from 'zod';
```

El `z` es el objeto principal de Zod. Todas las herramientas de validación salen de ahí.

---

## 2. El problema que resuelve (repaso del punto 7)

Validación a mano:

```js
if (!nombre || typeof nombre !== 'string') {
  return res.status(400).json({ error: 'nombre inválido' });
}
if (nombre.length < 3 || nombre.length > 10) {
  return res.status(400).json({ error: 'nombre longitud inválida' });
}
if (typeof precioBase !== 'number' || precioBase < 0) {
  return res.status(400).json({ error: 'precioBase inválido' });
}
if (!['Bebidas', 'Alimentos'].includes(categoria)) {
  return res.status(400).json({ error: 'categoria inválida' });
}
// ... seguí así por cada campo
```

Mismo chequeo con Zod:

```js
const productoSchema = z.object({
  nombre: z.string().min(3).max(10),
  precioBase: z.number().nonnegative(),
  categoria: z.enum(['Bebidas', 'Alimentos']),
});

const resultado = productoSchema.safeParse(req.body);

if (!resultado.success) {
  return res.status(400).json(resultado.error.issues);
}

const datosValidados = resultado.data;
// datosValidados tiene los datos correctos, con los tipos correctos
```

Pasaste de **muchas líneas de ifs** a **4 líneas declarativas** que dicen *qué esperás*, y después Zod hace todo el laburo por vos.

---

## 3. La idea central: declarar un esquema

Un **esquema** es una descripción de cómo tiene que verse un objeto. En Zod, se construye con funciones encadenadas.

### Un esquema simple: string

```js
const nombreSchema = z.string();
```

Eso es un esquema que dice *"esto tiene que ser un string, cualquier string"*. Podés usarlo así:

```js
nombreSchema.parse("Pepsi");      // ✓ OK, devuelve "Pepsi"
nombreSchema.parse(123);          // ✗ tira error: se esperaba string, se recibió number
```

### Con restricciones

Podés agregar reglas encadenando métodos:

```js
const nombreSchema = z.string().min(3).max(10);
```

*"String, con mínimo 3 y máximo 10 caracteres."*

```js
nombreSchema.parse("Pepsi");   // ✓ OK
nombreSchema.parse("X");       // ✗ error: mínimo 3
nombreSchema.parse("Refresco extralargo");   // ✗ error: máximo 10
```

### Otros tipos básicos

```js
z.string()                    // cualquier string
z.number()                    // cualquier número
z.boolean()                   // true o false
z.date()                      // objeto Date
z.literal("X")                // exactamente el string "X"
z.null()                      // null
z.undefined()                 // undefined
```

### Restricciones comunes para strings

```js
z.string().min(3)             // mínimo 3 caracteres
z.string().max(10)            // máximo 10 caracteres
z.string().length(5)          // exactamente 5 caracteres
z.string().email()            // formato de email
z.string().url()              // formato de URL
z.string().regex(/^[A-Z]+$/)  // cumple con una regex
```

### Restricciones comunes para números

```js
z.number().min(0)             // >= 0
z.number().max(100)           // <= 100
z.number().int()              // tiene que ser entero
z.number().positive()         // > 0
z.number().negative()         // < 0
z.number().nonnegative()      // >= 0 (≥ 0, incluye el 0)
```

### Enum (valores de una lista cerrada)

```js
const categoriaSchema = z.enum(['Bebidas', 'Alimentos', 'Limpieza']);
```

*"El valor tiene que ser exactamente uno de estos tres."*

```js
categoriaSchema.parse("Bebidas");    // ✓ OK
categoriaSchema.parse("Otro");       // ✗ error
```

---

## 4. Esquema de un objeto: `z.object`

Lo más útil en Express es validar **objetos completos** (porque los bodies son objetos). Para eso se usa `z.object`:

```js
const productoSchema = z.object({
  nombre: z.string().min(3).max(10),
  descripcion: z.string(),
  precioBase: z.number().nonnegative(),
  categoria: z.enum(['Bebidas', 'Alimentos']),
});
```

Eso lee: *"Un producto válido es un objeto que tiene estos 4 campos, cada uno con estas restricciones."*

Un objeto que cumple:

```js
{
  nombre: "Pepsi",
  descripcion: "1,5L",
  precioBase: 2500,
  categoria: "Bebidas"
}
```

Un objeto que **no** cumple (y por qué):

```js
{
  nombre: "X",                 // falla: mínimo 3 caracteres
  descripcion: "1,5L",
  precioBase: -100,            // falla: debe ser no negativo
  categoria: "Otro"            // falla: no está en el enum
}
```

Al validar este objeto, Zod te dice **todas** las cosas que fallan de una, no solo la primera.

---

## 5. Las dos formas de validar: `parse` vs `safeParse`

Zod te da dos formas de ejecutar una validación. La diferencia es cómo te comunica los errores.

### `parse` — tira excepción si falla

```js
try {
  const datos = productoSchema.parse(req.body);
  // Si llegamos acá, los datos son válidos
} catch (error) {
  // Capturamos el error
  return res.status(400).json({ error: 'Datos inválidos' });
}
```

Funciona, pero el flujo con `try/catch` es incómodo para el caso normal (validación fallida no es realmente "excepcional" en una API).

### `safeParse` — devuelve un objeto con el resultado

```js
const resultado = productoSchema.safeParse(req.body);

if (!resultado.success) {
  // La validación falló
  return res.status(400).json(resultado.error.issues);
}

// La validación pasó
const datos = resultado.data;
```

`safeParse` **nunca tira excepción**. Siempre devuelve un objeto con esta forma:

```js
// Si la validación pasó:
{ success: true, data: { /* los datos validados */ } }

// Si la validación falló:
{ success: false, error: { /* info del error */ } }
```

Esto es mucho más lindo de manejar: un simple `if (!resultado.success)` y listo.

**En la materia, siempre usamos `safeParse`**. Es la convención del profe y de la mayoría de los proyectos Express.

### Una variante que vas a ver en el repo

En el código del MegaSuper vas a ver `.error` usado como verificación booleana:

```js
const result = productoSchema.safeParse(body);
if (result.error) {
  return res.status(400).json(result.error.issues);
}
const datos = result.data;
```

Esto funciona porque cuando hay error, `result.error` existe (es un objeto), y cuando no hay error, `result.error` es `undefined`. Es equivalente a `if (!result.success)`. Son dos formas de escribir lo mismo. Las dos son correctas.

---

## 6. Anatomía de un error de Zod

Cuando `safeParse` falla, `resultado.error.issues` es un array con **todos** los problemas encontrados. Cada issue tiene esta forma:

```js
{
  code: 'too_small',
  minimum: 3,
  type: 'string',
  inclusive: true,
  path: ['nombre'],
  message: 'String must contain at least 3 character(s)'
}
```

Lo importante:
- **`path`**: qué campo falló (`['nombre']` → el campo `nombre`).
- **`message`**: mensaje legible del error.
- **`code`**: tipo de error (`too_small`, `too_big`, `invalid_type`, `invalid_enum_value`, etc.).

Cuando respondés con `res.status(400).json(resultado.error.issues)`, le mandás al cliente un array de issues. El cliente (o vos probando con Postman) puede leer qué estuvo mal.

### Ejemplo de respuesta 400

Si mandás este body:

```json
{
  "nombre": "X",
  "precioBase": -100,
  "categoria": "Otro"
}
```

La respuesta 400 te va a llegar así (simplificado):

```json
[
  {
    "code": "too_small",
    "path": ["nombre"],
    "message": "String must contain at least 3 character(s)"
  },
  {
    "code": "too_small",
    "path": ["precioBase"],
    "message": "Number must be greater than or equal to 0"
  },
  {
    "code": "invalid_enum_value",
    "path": ["categoria"],
    "message": "Invalid enum value. Expected 'Bebidas' | 'Alimentos', received 'Otro'"
  }
]
```

Todos los errores, de una, con info clara. Esto es gratis con Zod.

---

## 7. Ejemplo completo: POST con Zod

Vamos a ensamblar todo lo visto en un handler de POST:

```js
import express from 'express';
import { z } from 'zod';

const app = express();
app.use(express.json());

// 1) Defino el esquema UNA VEZ, arriba del archivo
const productoSchema = z.object({
  nombre: z.string().min(3).max(10),
  descripcion: z.string(),
  precioBase: z.number().nonnegative(),
  categoria: z.enum(['Bebidas', 'Alimentos']),
});

const productos = [];

app.post('/productos', (req, res) => {
  // 2) Valido el body contra el esquema
  const resultado = productoSchema.safeParse(req.body);

  // 3) Si falló la validación, 400 con los detalles
  if (!resultado.success) {
    return res.status(400).json(resultado.error.issues);
  }

  // 4) Si pasó, uso los datos validados (no req.body directo)
  const nuevoProducto = resultado.data;

  // 5) Sigue la lógica normal
  productos.push(nuevoProducto);
  res.status(201).json(nuevoProducto);
});

app.listen(3000);
```

Lo importante de este patrón:

- El esquema se declara **una sola vez**, arriba del archivo. Si reutilizás el esquema en otro endpoint (por ejemplo, en el PUT), no lo redefinís.
- Después de validar, **usá `resultado.data`**, no `req.body` directo. `resultado.data` contiene los datos limpios y con los tipos correctos.
- El `return` en el 400 es imprescindible (como vimos en el punto 3 del recorrido), si no seguirías ejecutando el código de abajo.

---

## 8. Qué NO valida Zod (importante)

Zod valida **el formato y los tipos**. No valida **reglas de negocio**.

Por ejemplo:
- Zod puede chequear que `nombre` sea un string de 3 a 10 caracteres.
- Zod **no puede** chequear que *"no exista ya un producto con ese nombre"*.

La primera es una regla de formato (estructural). La segunda es una regla de negocio (depende del estado actual de tu app).

**Las reglas de negocio las validás vos, después de Zod**:

```js
app.post('/productos', (req, res) => {
  // Paso 1: Zod valida formato
  const resultado = productoSchema.safeParse(req.body);
  if (!resultado.success) {
    return res.status(400).json(resultado.error.issues);
  }
  const nuevoProducto = resultado.data;

  // Paso 2: vos validás reglas de negocio
  const yaExiste = productos.find(p => p.nombre === nuevoProducto.nombre);
  if (yaExiste) {
    return res.status(409).json({ error: 'Ya existe un producto con ese nombre' });
  }

  // Paso 3: si todo ok, crear
  productos.push(nuevoProducto);
  res.status(201).json(nuevoProducto);
});
```

Esta separación conceptual importa:
- **Error 400 (Bad Request):** el cliente mandó algo mal formado → Zod lo detecta.
- **Error 409 (Conflict):** el cliente mandó algo bien formado, pero que choca con reglas de negocio → lo detectás vos.

---

## 9. Reutilizar esquemas

Un esquema de Zod es un **objeto que vive en memoria**. Podés usarlo tantas veces como quieras.

Por ejemplo, en el MegaSuper vas a querer usar el mismo `productoSchema` en el POST (crear) y en el PUT (modificar):

```js
const productoSchema = z.object({ /* ... */ });

app.post('/productos', (req, res) => {
  const resultado = productoSchema.safeParse(req.body);
  // ...
});

app.put('/productos/:id', (req, res) => {
  const resultado = productoSchema.safeParse(req.body);   // mismo esquema, reutilizado
  // ...
});
```

No duplicás la definición. Si más adelante cambia la forma de un producto (por ejemplo, agregás un campo `stock`), tocás el esquema en un solo lugar y afecta a todos los endpoints que lo usan.

---

## 10. Cosas más avanzadas de Zod (solo de referencia)

No las vas a necesitar en el TP por ahora, pero existen y son buenas de saber:

| Característica | Qué hace |
|---|---|
| `.optional()` | Hace que un campo sea opcional (`z.string().optional()`) |
| `.default(valor)` | Si el campo no viene, usa un valor por defecto |
| `.refine(fn)` | Agregás una validación custom |
| `.transform(fn)` | Transformás el valor durante el parseo |
| `z.array(schema)` | Array de elementos que cumplen un schema |
| `z.object(...).partial()` | Hace todos los campos opcionales (útil para PATCH) |
| `.pick({ campo: true })` | Selecciona solo algunos campos del esquema |
| `.omit({ campo: true })` | Excluye algunos campos |

Si alguna vez necesitás algo así, buscá en la documentación de Zod.

---

## 11. Forma mental

> **Zod es la biblioteca que te permite declarar cómo debe verse un objeto y validar inputs contra ese esquema sin escribir ifs a mano. `safeParse` es el método clave: te devuelve `{ success: true, data }` o `{ success: false, error }`. Zod valida estructura y tipos; las reglas de negocio las validás vos después.**

---

## Checkpoint rápido

Antes de avanzar al punto 9:

1. ¿Para qué sirve Zod? ¿Qué problema resuelve que la validación a mano no puede?
2. ¿Cuál es la diferencia entre `parse` y `safeParse`? ¿Cuál usamos en la materia y por qué?
3. Cuando `safeParse` falla, ¿qué forma tiene el objeto que devuelve?
4. Después de validar con Zod, ¿por qué conviene usar `resultado.data` en lugar de `req.body`?
5. ¿Qué tipo de validaciones hace Zod y qué tipo no? Dame un ejemplo concreto de cada una.

---

## Qué viene después

**Punto 9 del recorrido: "Armar el MegaSuper completo"** — última parada. Con los 8 puntos anteriores en la cabeza, vamos a leer el **código real de tu repo**, línea por línea, y cada cosa va a tener sentido. También vamos a marcar los bugs que tiene el código para que los identifiques y entiendas por qué están mal.

---

**FIN DEL PUNTO 8**
