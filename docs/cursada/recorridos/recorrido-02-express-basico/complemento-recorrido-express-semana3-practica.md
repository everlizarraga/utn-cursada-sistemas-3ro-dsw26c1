# Complemento del Recorrido Express — Semana 3 Práctica

> **Sobre este documento:** Consolidación de todas las idas y vueltas que tuvimos durante el recorrido Express de 9 archivos (más los 2 archivos del punto 10 con código canónico). Incluye:
>
> 1. **Dudas puntuales que surgieron en chat** con respuestas destiladas.
> 2. **Respuestas a los checkpoints** de cada uno de los 9 archivos del recorrido.
>
> Formato: para preguntas conceptuales directas, respuesta afilada estilo parcial. Para preguntas con matiz, primero la respuesta directa y después el desarrollo. Pensalo como *el archivo que te llevás al parcial* — denso pero organizado.

---

# PARTE 1 — DUDAS RESUELTAS EN CHAT

## 1.1 Modos de instalación con npm

**Pregunta:** Cuando hago `npm install express`, ¿lo estoy instalando como dev o no? ¿Existen dos modos o más?

**Respuesta directa:** Por default se instala como dependencia normal (de producción). Hay tres modos principales: dependencia normal, dependencia de desarrollo, y global.

**Desarrollo:** Los tres modos son:

- **Normal (default):** `npm install X` → agrega a `dependencies`. Son paquetes que tu app necesita para funcionar. Ejemplo: Express, Zod.
- **Desarrollo:** `npm install --save-dev X` o `npm install -D X` → agrega a `devDependencies`. Solo se usan mientras desarrollás. Ejemplo: nodemon, Jest, ESLint.
- **Global:** `npm install -g X` → instala en toda la máquina, no en un proyecto. Ejemplo: `create-react-app`. No se usa en la materia.

La distinción existe porque en producción se corre `npm install --production` (o `--omit=dev`), que ignora las devDependencies y hace el deploy más liviano.

La regla práctica: *"¿Mi app en producción necesita este paquete para funcionar?"* Sí → dependency normal. No → devDependency.

El flag `--save` sin `-dev` es lo mismo que `npm install X` a secas (antes de npm 5 había que ponerlo explícito; hoy es el comportamiento por default).

---

## 1.2 Qué hace `next()` realmente

**Pregunta:** En un middleware, `next()` ¿continúa con la siguiente instrucción de abajo, o redirecciona a otro callback?

**Respuesta directa:** `next()` no ejecuta código propio: le avisa a Express que pase al siguiente middleware o handler de la cadena registrada. Tu función JavaScript sigue corriendo normalmente después de llamarlo, a menos que uses `return`.

**Desarrollo:** Cuando llamás a `next()`, pasan dos cosas:

1. Express anota mentalmente: *"este middleware me dio el OK, voy a ejecutar el próximo eslabón"*. Pero **no lo ejecuta todavía**.
2. Tu función JavaScript **sigue corriendo** normalmente — `next()` es una función común, no un `return`.

Si tu código es:

```js
app.use((req, res, next) => {
  console.log('A');
  next();
  console.log('B');   // ← esto SE ejecuta
});
```

Se imprime primero `A`, después `B`, y recién después Express ejecuta el siguiente middleware.

Para cortar la función propia, usás `return next()` (convención fuerte en la industria). Y la regla de oro: un middleware hace **una** de dos cosas: o llama a `next()` para seguir, o responde con `res.json()` / `send()` / `end()` para cortar. Nunca las dos, porque el handler siguiente intentaría responder de nuevo y Express tira "Cannot set headers after they are sent".

---

## 1.3 Qué es POC

**Pregunta:** ¿Qué significa POC? Lo vi en la descripción de la entrega 1 del TP.

**Respuesta directa:** POC = **Proof of Concept** (prueba de concepto). Es una versión mínima hecha para demostrar que una idea es viable, sin preocuparse por pulirla ni completarla.

**Desarrollo:** Una POC responde a la pregunta binaria *"¿Esto se puede hacer?"*. No importa si queda lindo ni escalable; importa que funcione lo suficiente para probar que no hay un bloqueante técnico escondido.

La entrega 1 del TP MegaSuper es exactamente una POC: una funcionalidad andando, sin base de datos (memoria), sin frontend (Postman), solo el esqueleto backend. Si pasa, se avanza a la entrega 2 con persistencia real.

Términos parecidos que se suelen mezclar:

- **POC:** interna, técnica, demuestra que se puede.
- **MVP (Minimum Viable Product):** versión mínima para que un usuario real la use y validar que resuelve un problema.
- **Prototype:** maqueta visual/funcional para mostrar cómo se vería.

Los profes llamaron a la entrega 1 "MVP Backend", lo que es un poco impreciso semánticamente (técnicamente es una POC), pero en la industria ambos términos se usan indistintamente en este nivel. No te calientes con la distinción.

---

# PARTE 2 — RESPUESTAS A LOS CHECKPOINTS

## Punto 1 — Qué es Express y por qué existe

### 2.1.1 ¿Express reemplaza a Node o corre sobre Node?

Corre sobre Node. Express usa el módulo `http` nativo de Node por debajo; no lo reemplaza, lo envuelve.

---

### 2.1.2 ¿Qué diferencia hay entre una biblioteca y un framework?

**Respuesta directa:** En una biblioteca vos tenés el control y llamás sus funciones cuando las necesitás; en un framework, el framework tiene el control y te llama a vos cuando corresponde. A eso se le dice *inversión de control*.

**Desarrollo:** Con Lodash (biblioteca), vos decidís cuándo llamar a `_.map()`. Con Express (framework), vos registrás `app.get('/productos', handler)` y Express decide cuándo ejecutar tu handler — concretamente, cuando llegue una petición GET a `/productos`. Vos no controlás el loop principal del servidor; Express sí. Por eso es framework.

---

### 2.1.3 ¿Cómo le explicarías qué hace Express a un compañero en una oración?

Express es un framework para Node.js que te ahorra escribir a mano todo el código repetitivo de un servidor web (parsear URLs, leer bodies, manejar métodos HTTP, responder JSON) y te deja enfocarte en la lógica de tu app.

---

### 2.1.4 ¿Por qué es un problema hacer un servidor solo con el módulo `http` de Node si tu app va a tener muchas rutas?

**Respuesta directa:** Porque terminás con un `if/else if` gigante para matchear cada URL y método a mano, parseando paths y bodies manualmente. Cada ruta nueva agrega más código repetitivo propenso a errores.

**Desarrollo:** Con `http` pelado, tenés que comparar `req.method` y `req.url` con ifs, parsear path variables con `split('/')`, leer el body como stream de chunks con eventos, hacer `JSON.parse` a mano, setear headers en cada respuesta, y manejar el 404 default. Express abstrae todo eso en una sintaxis declarativa (`app.get('/ruta', handler)`) y maneja los detalles por vos.

---

## Punto 2 — El servidor más mínimo posible

### 2.2.1 ¿Qué es un puerto? Analogía sin usar la palabra "puerto".

Un puerto es un número que identifica un programa específico dentro de tu computadora, para que sepan dónde mandarle mensajes. Analogía: la IP es la dirección del edificio, el puerto es el número de oficina. Varios programas pueden convivir en la misma máquina porque cada uno atiende en su propio número.

---

### 2.2.2 ¿Qué hace exactamente `const app = express()`? ¿El servidor ya está corriendo ahí?

**Respuesta directa:** Crea el objeto aplicación Express al que le vas a registrar rutas y middlewares. El servidor **no** está corriendo todavía — solo existe la configuración.

**Desarrollo:** Llamar a `express()` te devuelve un objeto que es como un "plano" del servidor: acepta registros de rutas (`app.get`, `app.post`), middlewares (`app.use`), etc. Pero hasta que no llames a `app.listen(puerto)`, no escucha nada. Es como tener un motor armado pero apagado.

---

### 2.2.3 ¿Cuál es la diferencia entre crear la app y levantarla?

Crear (`express()`) arma el objeto en memoria con toda su configuración. Levantar (`app.listen(puerto, ...)`) es cuando el proceso empieza a escuchar conexiones de red en ese puerto.

---

### 2.2.4 Si arrancás el servidor sin definir ninguna ruta y entrás al navegador, ¿qué ves? ¿Por qué no es un error de Express?

**Respuesta directa:** Ves `Cannot GET /`. No es un error: es Express respondiendo 404 a una ruta que no registraste.

**Desarrollo:** Express arranca vacío. Cuando llega una petición, busca entre las rutas registradas la primera que matchee. Si no encuentra ninguna, responde 404 automáticamente. El mensaje `Cannot GET /` es literalmente la respuesta 404 para un GET a la raíz. Confirma que el servidor está vivo y funcionando.

---

### 2.2.5 ¿Qué hace la flag `--watch` en el script `dev`?

Reinicia automáticamente el servidor cada vez que cambia un archivo del proyecto, para no tener que matar y rearrancar el proceso a mano. Es una flag nativa de Node moderno (equivalente a lo que hace la herramienta externa `nodemon`).

---

## Punto 3 — La primera ruta: `app.get`, `req` y `res`

### 2.3.1 ¿Cuáles son los dos argumentos de un handler en Express?

`req` (request: la petición que llegó, con todos sus datos) y `res` (response: el objeto para construir y enviar la respuesta).

---

### 2.3.2 ¿Quién llama a la función handler? ¿Vos o Express?

Express. Vos la registrás con `app.get('/ruta', handler)`, pero es Express quien decide cuándo ejecutarla (cuando llega una petición que matchea).

---

### 2.3.3 ¿Qué diferencia hay entre `res.status(404)` y `res.status(404).json({...})`? ¿Por qué es importante?

**Respuesta directa:** `res.status(404)` solo setea el código que se usará cuando la respuesta se envíe. `res.status(404).json({...})` setea el código **y** envía la respuesta. Sin el `.json()`, `.send()` o `.end()`, la respuesta queda abierta y el cliente espera indefinidamente hasta tirar timeout.

**Desarrollo:** Este es uno de los bugs más frecuentes (y está en el código real del MegaSuper). `status` configura; `json`/`send`/`end` envían. Siempre tenés que cerrar la respuesta con uno de los tres. Patrón seguro:

```js
return res.status(404).json({ error: "no encontrado" });
```

El `return` es redundante respecto a cerrar la respuesta, pero necesario para cortar la función JavaScript (ver pregunta 2.3.4).

---

### 2.3.4 Si no ponés `return` después de responder, ¿qué pasa?

**Respuesta directa:** La función JavaScript sigue ejecutándose, intenta llegar al final del handler, e intenta mandar otra respuesta. Express tira "Cannot set headers after they are sent to the client".

**Desarrollo:** `res.json()` envía la respuesta HTTP, pero **no** detiene la función. Si tu handler tiene más código después, se sigue ejecutando. Si ese código llega a otro `res.json()` o `res.send()`, Express detecta que ya mandaste una respuesta y explota. Regla: siempre `return` después de cualquier respuesta dentro de un `if`.

---

### 2.3.5 ¿En qué orden evalúa Express las rutas cuando llega una petición?

En el orden en que fueron registradas. La primera ruta que matchea se ejecuta; las demás se ignoran. Si ninguna matchea, Express responde 404 automático.

---

## Punto 4 — Middleware y `express.json()`

### 2.4.1 ¿Qué es un middleware en tus palabras?

Una función que se ejecuta entre que llega una petición y que se ejecuta el handler de la ruta. Puede leer o modificar `req` y `res`, y elige entre dos caminos: llamar a `next()` para pasar al siguiente eslabón de la cadena, o cortar respondiendo directamente.

---

### 2.4.2 ¿Para qué sirve el tercer parámetro `next`?

**Respuesta directa:** `next` es la función que le avisa a Express que pase al siguiente middleware o handler de la cadena. Sin llamarla, la petición se queda colgada en ese middleware.

**Desarrollo:** Ver pregunta 1.2 de este complemento para el detalle completo. En resumen: `next()` no ejecuta nada propio; le da el OK a Express. Tu función JavaScript sigue corriendo después de llamarlo.

---

### 2.4.3 ¿Qué pasa si un middleware no llama a `next()` ni responde?

La petición se queda colgada. El cliente espera hasta que su timeout lo rescate. Peor bug silencioso posible.

---

### 2.4.4 Si omitís `app.use(express.json())` y hacés un POST con body JSON, ¿qué pasa?

**Respuesta directa:** `req.body` llega como `undefined`. El body nunca se parsea, así que no hay objeto que leer.

**Desarrollo:** El body llega al servidor como texto crudo. `express.json()` es el middleware que lee ese texto, hace `JSON.parse`, y guarda el resultado en `req.body`. Sin ese middleware, nadie hace la conversión — y cualquier intento de leer `req.body.campo` tira error porque `req.body` es undefined.

---

### 2.4.5 ¿Por qué `app.use(express.json())` se registra antes de las rutas?

Porque los middlewares se ejecutan en el orden en que fueron registrados. Si lo ponés después de las rutas, cuando llegue una petición Express pasa por las rutas primero y `req.body` todavía está sin parsear. Regla: middlewares globales arriba, rutas después.

---

## Punto 5 — Query params → `req.query`

### 2.5.1 ¿Dónde van los query params en una URL? Dos ejemplos.

Después del `?`, en formato `clave=valor` separados por `&`.

- `GET /productos?categoria=Bebidas`
- `GET /productos?precio_lt=1000&categoria=Alimentos`

---

### 2.5.2 Si el cliente pide `GET /productos?categoria=Bebidas&precio_lt=1000`, ¿qué vale `req.query`?

```js
{
  categoria: "Bebidas",
  precio_lt: "1000"
}
```

Objeto con las claves-valor, todos como strings.

---

### 2.5.3 ¿Por qué `precio_lt` llega como string y no como número?

**Respuesta directa:** Porque la URL es texto plano. No hay forma de distinguir un "1000 número" de un "1000 texto" desde la URL, así que todo llega como string.

**Desarrollo:** HTTP no tiene concepto de tipos: las URLs son strings de principio a fin. Express te parsea los pares clave-valor, pero los valores mantienen su tipo string original. Si necesitás usar un query param como número, tenés que convertirlo explícitamente con `Number(x)`.

---

### 2.5.4 ¿Qué problema hay al comparar `p.precioBase < req.query.precio_lt`? ¿Cómo se arregla?

**Respuesta directa:** JavaScript hace comparación lexicográfica si uno de los operandos es string, dando resultados impredecibles. Se arregla convirtiendo explícitamente: `Number(req.query.precio_lt)`.

**Desarrollo:** Con `p.precioBase = 1000` (número) y `req.query.precio_lt = "500"` (string), `1000 < "500"` puede dar resultados raros según el valor exacto. A veces funciona por casualidad, a veces no. Ejemplos:

- `1000 < "500"` → `false` (JS convierte a número: `1000 < 500`)
- `"1000" < 500` → `false` (también por conversión)
- `"abc" < 100` → `false` (NaN en comparación)

Siempre convertí explícitamente los query params que vas a usar como números.

---

### 2.5.5 Si el cliente no manda ningún query param, ¿qué vale `req.query`?

Un objeto vacío `{}`. Cualquier propiedad que accedas da `undefined`.

---

## Punto 6 — Path variables → `req.params`

### 2.6.1 Diferencia entre path variable y query param. ¿Cuándo usar cada uno?

**Respuesta directa:** Path variable identifica un recurso específico (`/productos/3`). Query param modifica una búsqueda (`/productos?categoria=X`). Path para identidad, query para filtros.

**Desarrollo:** Las path variables son parte de la URL estructural: *qué recurso querés*. Los query params son modificadores opcionales: *cómo lo querés filtrar, ordenar o paginar*. Ejemplos:

- Traer el producto 7 → `GET /productos/7` (path variable)
- Traer productos baratos → `GET /productos?precio_lt=1000` (query param)
- Traer el producto 7 en formato XML → `GET /productos/7?formato=xml` (ambas)

---

### 2.6.2 Si definís `app.get('/usuarios/:userId', ...)` y el cliente pide `GET /usuarios/42`, ¿qué vale `req.params`?

```js
{ userId: "42" }
```

String, como todos los valores de URL.

---

### 2.6.3 ¿Por qué conviene convertir las path variables a número? ¿En qué formato llegan?

Llegan como string (mismo motivo que los query params: la URL es texto). Si vas a compararlas con ids numéricos o hacer operaciones matemáticas, conviene `Number(req.params.id)` para evitar bugs sutiles.

---

### 2.6.4 Si el cliente pide `GET /productos` pero solo tenés definida `GET /productos/:id`, ¿qué pasa?

404. Express es estricto con la estructura del path: `/productos/:id` requiere un segmento después de `/productos`. Si querés manejar ambos casos, necesitás registrar las dos rutas por separado.

---

### 2.6.5 ¿Cómo diseñarías la ruta para "la dirección 3 del usuario 5"?

Recurso anidado: `GET /usuarios/5/direcciones/3`. En el handler:

```js
app.get('/usuarios/:userId/direcciones/:direccionId', (req, res) => {
  const { userId, direccionId } = req.params;
  // ...
});
```

---

## Punto 7 — POST con body → `req.body`

### 2.7.1 ¿Qué métodos llevan body y cuáles no?

**Con body:** POST, PUT, PATCH (mandan datos para crear o modificar).
**Sin body:** GET y DELETE (toda su info va en path + query).

---

### 2.7.2 Si te olvidás de `app.use(express.json())`, ¿qué vale `req.body`?

**Respuesta directa:** `undefined`, porque nadie parsea el body JSON crudo.

**Desarrollo:** El body llega al servidor como un string crudo (o un stream de chunks, más técnicamente). `express.json()` es el middleware que lo lee, hace `JSON.parse`, y pone el resultado en `req.body`. Sin ese middleware, nunca se ejecuta ese proceso y `req.body` queda sin definir.

---

### 2.7.3 Diferencia entre body malformado (JSON inválido) y body con campos faltantes. ¿Quién maneja cada uno?

**Respuesta directa:** JSON inválido lo maneja automáticamente `express.json()` (responde 400 antes de tu handler). Campos faltantes o incorrectos los manejás vos, con validación a mano o con Zod.

**Desarrollo:** Si el cliente manda `{nombre: "X", precio` (se olvidó una coma), es un error **sintáctico**: el middleware intenta parsearlo, falla, y corta la cadena respondiendo 400. Tu handler ni se entera. Si el cliente manda `{"hola": "chau"}` (JSON válido pero sin los campos que esperabas), el middleware lo parsea feliz y te lo deja en `req.body`. Detectar que el contenido no cumple con el esquema esperado es responsabilidad tuya.

---

### 2.7.4 En un `PUT /productos/7` con body `{nombre: "X"}`, ¿qué parte accedés con `req.params.id` y cuál con `req.body.nombre`?

- `req.params.id` → `"7"` (identificación del recurso, viene del path).
- `req.body.nombre` → `"X"` (dato a actualizar, viene del body).

---

### 2.7.5 ¿Por qué validar a mano se vuelve insostenible rápidamente?

**Respuesta directa:** Porque cada campo requiere varios ifs (existencia, tipo, formato, rangos), y el código crece geométricamente con el número de campos y reglas.

**Desarrollo:** Un producto con 4 campos y reglas básicas ya son 10+ líneas de validación. Un producto con 10 campos y reglas más exigentes son 30+ líneas. Y cada nueva regla o campo requiere editar ese bloque. Es propenso a errores: te olvidás de validar un caso, o copiás y olvidás adaptar el nombre del campo. Zod resuelve todo eso con 4-5 líneas declarativas.

---

## Punto 8 — Zod

### 2.8.1 ¿Para qué sirve Zod? ¿Qué problema resuelve?

**Respuesta directa:** Zod permite declarar el esquema de un objeto (qué campos, qué tipos, qué restricciones) y valida inputs contra él automáticamente. Reemplaza la validación a mano con ifs, que es repetitiva y propensa a errores.

**Desarrollo:** La alternativa a Zod es escribir chequeos uno por uno para cada campo (existencia, tipo, longitud, rangos, valores válidos). Zod te deja hacer lo mismo en 4 líneas declarativas que describen *qué esperás* y hacen por vos las comparaciones. Además te da errores detallados automáticos que podés devolver directo al cliente.

---

### 2.8.2 Diferencia entre `parse` y `safeParse`. ¿Cuál usamos y por qué?

**Respuesta directa:** `parse` tira excepción si la validación falla (requiere `try/catch`). `safeParse` devuelve un objeto `{ success, data | error }` y nunca lanza excepción. Usamos `safeParse` porque el flujo con if es más limpio que con try/catch.

**Desarrollo:** En una API, una validación fallida no es realmente "excepcional" — es un caso esperado (el cliente puede mandar datos inválidos en cualquier momento). Usar excepciones para el flujo normal es incómodo e impropio. `safeParse` trata la falla como un resultado, no como una excepción, y el código queda más natural:

```js
const result = schema.safeParse(req.body);
if (!result.success) return res.status(400).json(result.error.issues);
const datos = result.data;
```

---

### 2.8.3 Cuando `safeParse` falla, ¿qué forma tiene el objeto que devuelve?

```js
{
  success: false,
  error: { /* objeto con info del error, incluye un array `issues` */ }
}
```

El campo `error.issues` es un array con todos los problemas encontrados (no solo el primero). Cada issue tiene `path`, `message`, `code`, etc.

---

### 2.8.4 Después de validar con Zod, ¿por qué usar `resultado.data` y no `req.body`?

**Respuesta directa:** Porque `resultado.data` contiene los datos validados y coercionados con los tipos correctos, mientras que `req.body` es el input crudo sin validar.

**Desarrollo:** Para los inputs simples del MegaSuper la diferencia no es enorme, pero conceptualmente `result.data` es el "dato confiable" y `req.body` es el "dato crudo". Además, en casos con `.transform()` o coerción automática, `result.data` puede tener valores distintos a `req.body` (por ejemplo, un string convertido a número). Como regla de estilo: después de validar, siempre usar la salida validada, no el input original.

---

### 2.8.5 ¿Qué valida Zod y qué no? Un ejemplo concreto de cada uno.

**Respuesta directa:** Zod valida estructura y tipos (reglas de formato). No valida reglas de negocio (que dependen del estado actual de la app).

**Desarrollo:**
- **Ejemplo que Zod SÍ valida:** `nombre` debe ser un string de 3 a 10 caracteres. Esto depende solo del input, no del estado de la app.
- **Ejemplo que Zod NO valida:** "no debe existir ya un producto con el mismo nombre". Esto depende de consultar el array actual de productos — es regla de negocio y la tenés que chequear vos después.

Código:

```js
// Paso 1: Zod (formato) → 400 si falla
const result = schema.safeParse(req.body);
if (!result.success) return res.status(400).json(result.error.issues);

// Paso 2: reglas de negocio → 409 si falla
if (productos.find(p => p.nombre === result.data.nombre)) {
  return res.status(409).json({ error: "ya existe" });
}
```

Cada tipo de error tiene su código HTTP distinto: **400 para formato**, **409 para conflicto de negocio**.

---

## Punto 9 — MegaSuper completo (checkpoint final del recorrido)

### 2.9.1 ¿Qué es Express y qué te ahorra comparado con Node puro?

Express es un framework sobre Node que te ahorra escribir a mano parseo de URLs, lectura de bodies, manejo de métodos HTTP y respuestas. Convierte un `if` gigante de rutas en una API declarativa (`app.get`, `app.post`, etc.) y reduce el código a una fracción.

---

### 2.9.2 Explicá cada línea del setup mínimo.

- `const app = express()` → crea el objeto aplicación, todavía sin correr nada.
- `app.use(express.json())` → registra el middleware que parsea bodies JSON y los deja en `req.body`.
- `app.listen(3000, ...)` → pone el servidor a escuchar en el puerto 3000 y ejecuta el callback cuando terminó de arrancar.

---

### 2.9.3 Si definís `app.get('/productos/:id', (req, res) => {...})`:

- **`req.params.id`** → el valor del segmento después de `/productos/` (como string).
- **`req.query.filtro`** si piden `/productos/3?filtro=X` → `"X"` (el valor del query param, como string).
- **`req.body`** si es un GET sin body → objeto vacío o `undefined` (GET no lleva body).

---

### 2.9.4 ¿Por qué siempre `return` después de responder en un `if`?

**Respuesta directa:** Porque `res.json()` envía la respuesta pero no detiene la función JavaScript. Sin `return`, el código sigue ejecutándose e intenta mandar otra respuesta, explotando con "Cannot set headers after they are sent".

**Desarrollo:** Es el bug más frecuente en Express. `res.json()` es una función como cualquier otra: manda la respuesta HTTP y devuelve. La función que la contiene sigue corriendo línea por línea hasta terminar. Si hay más código abajo que también intenta responder (típicamente en el flujo "feliz" del handler), Express detecta la doble respuesta y lanza el error.

---

### 2.9.5 Diferencia entre `res.status(404)` y `res.status(404).json({})`.

`res.status(404)` solo configura el código. `res.status(404).json({})` configura el código **y** envía la respuesta. Sin el `.json()` (o `.send()` o `.end()`), la respuesta queda abierta indefinidamente.

---

### 2.9.6 ¿Para qué sirve Zod y qué devuelve `safeParse` cuando falla?

Zod valida la estructura y tipos de un objeto contra un esquema declarado. `safeParse` al fallar devuelve `{ success: false, error }`, donde `error.issues` es un array con todos los problemas detectados.

---

### 2.9.7 ¿Por qué `express.json()` va antes de las rutas?

Porque los middlewares se ejecutan en orden de registro. Si lo ponés después de las rutas, cuando llegue una petición que matchea con una ruta, esa se ejecuta primero con `req.body` sin parsear. Siempre el `app.use(express.json())` va arriba.

---

### 2.9.8 Si un cliente manda un POST con body que pasa Zod pero el nombre ya existe:

- **Código:** 409 Conflict.
- **Por qué no lo maneja Zod:** porque es regla de negocio (depende del estado actual del array), no de formato. Zod valida la estructura del input, no la coherencia con los datos existentes.

---

### 2.9.9 ¿Por qué el PUT del MegaSuper está mejor escrito que el POST?

**Respuesta directa:** Porque cada `if` de validación tiene su `return` correspondiente después de responder, cortando el flujo correctamente. El POST del repo se olvidó de poner `return` en dos lugares (tras el 400 y tras el 409), provocando los bugs 3 y 4.

**Desarrollo:** El PUT fue subido por Juani después de clase con más cuidado. El POST lo escribieron en vivo durante la clase y cuando se apuraron al final no revisaron los returns. Patrón correcto que aplica el PUT:

```js
if (algoMalo) {
  res.status(X).json({...});
  return;
}
```

O la forma más compacta:

```js
if (algoMalo) {
  return res.status(X).json({...});
}
```

---

### 2.9.10 Los 4 bugs del repo (repaso).

1. **GET `/productos`** → comparación string vs number en el filtro de precio. Arreglo: `Number(precioMenorQue)`.
2. **GET `/productos/:id`** → `res.status(404); return;` sin cerrar la respuesta. Arreglo: `return res.status(404).json({...})`.
3. **POST `/productos`** → falta `return` después del 400. Arreglo: agregar return.
4. **POST `/productos`** → falta `return` después del 409. Arreglo: agregar return.

Patrón común de 2, 3 y 4: olvidarse del `return` o de cerrar la respuesta.

---

# PARTE 3 — REGLAS DE ORO PARA EL PARCIAL

Resumen de principios que concentran la mayor parte del contenido práctico del recorrido.

## 3.1 Patrón seguro de chequeos en cadena

En cualquier handler con múltiples validaciones:

```js
app.post('/ruta', (req, res) => {
  // 1. Validar formato con Zod
  const result = schema.safeParse(req.body);
  if (!result.success) {
    return res.status(400).json(result.error.issues);
  }

  // 2. Validar path variables si aplica
  if (idInvalido) {
    return res.status(400).json({ error: "id inválido" });
  }

  // 3. Buscar recurso si aplica
  if (!recursoEncontrado) {
    return res.status(404).json({ error: "no encontrado" });
  }

  // 4. Reglas de negocio (duplicados, conflictos)
  if (conflictoNegocio) {
    return res.status(409).json({ error: "conflicto" });
  }

  // 5. Ejecutar la operación
  // ...

  // 6. Responder con el código apropiado
  res.status(201).json(resultado);
});
```

**Cada `if` de error:** `return res.status(X).json({...})`. Siempre.

---

## 3.2 Tabla de códigos HTTP que vas a usar

| Código | Nombre | Cuándo |
|---|---|---|
| 200 | OK | GET/PUT/PATCH exitoso, o default genérico |
| 201 | Created | POST exitoso (recurso creado) |
| 204 | No Content | DELETE exitoso (sin body) |
| 400 | Bad Request | Input malformado, falla de Zod, id inválido |
| 404 | Not Found | El recurso identificado no existe |
| 409 | Conflict | Conflicto con regla de negocio (ej: nombre duplicado) |

---

## 3.3 Cómo se reciben los datos del cliente

| Forma | Dónde va | Cómo se lee | Cuándo usar |
|---|---|---|---|
| Path variable | `/productos/:id` | `req.params.id` | Identificar recurso |
| Query param | `?precio_lt=1000` | `req.query.precio_lt` | Filtros, ordenamiento, paginación |
| Body | Cuerpo de la petición | `req.body` | Crear/modificar datos |

**Recordatorio crítico:** los valores de `req.params` y `req.query` **siempre son strings**. Si los vas a usar como números, convertir con `Number(x)`.

---

## 3.4 Orden típico de un archivo Express

1. Imports.
2. Constantes (paths, puertos, errores).
3. `app = express()` + middlewares globales (`app.use(express.json())`).
4. Esquemas de Zod.
5. Datos iniciales / conexiones.
6. Definiciones de rutas.
7. `app.listen()`.

---

## 3.5 Diferencias conceptuales importantes

- **Biblioteca vs Framework:** en biblioteca vos llamás; en framework el framework te llama (inversión de control).
- **POC vs MVP:** POC es interna, prueba viabilidad técnica; MVP es mínima pero pensada para usuarios reales.
- **400 vs 404:** 400 es "me mandaste algo mal formado"; 404 es "lo que me pediste no existe".
- **404 vs lista vacía:** si un filtro no matchea nada, se devuelve `200` con `[]`, no 404. 404 es para recurso inexistente, no para búsqueda vacía.
- **403 vs 404:** 403 es "no tenés permiso"; 404 es "no existe" (a veces se usa 404 en lugar de 403 para no revelar que el recurso existe).
- **PUT vs PATCH:** PUT reemplaza el recurso completo; PATCH modifica solo los campos enviados.

---

## 3.6 Checklist antes de entregar código

Antes de subir un endpoint al TP, chequeá mentalmente:

- [ ] Todos los `if` de error tienen `return`.
- [ ] Todas las respuestas cierran con `.json()`, `.send()` o `.end()`.
- [ ] Los `req.query` / `req.params` que se usan como números están convertidos con `Number()`.
- [ ] Hay validación de formato (Zod) donde se recibe un body.
- [ ] Los códigos HTTP corresponden al caso (400 formato, 404 no existe, 409 conflicto).
- [ ] `app.use(express.json())` está antes de las rutas.
- [ ] Los paths están versionados (`/v1/...`).

---

**FIN DEL COMPLEMENTO SEMANA 3 PRÁCTICA**
