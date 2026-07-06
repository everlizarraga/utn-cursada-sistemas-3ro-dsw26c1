# Recorrido Capas — Punto 2

## De monolítico a estructura de archivos

> **Sobre este documento:** Segundo punto del recorrido. Acá hacemos la primera cirugía sobre el `index.js` de clase 3: lo partimos en cuatro archivos (`server.js`, `app.js`, `routes/router.js`, `routes/productoRoutes.js`) sin tocar todavía nada de Controller/Service/Repository/Domain. Es la parte más fácil, pero la que fija la estructura sobre la que se apoya todo lo demás.
>
> **De dónde venís:** Del Punto 1 ya sabés por qué separar en capas. Ahora aterrizamos: ¿cómo se ve eso en archivos concretos?

---

## 1. La estructura nueva, vista de arriba

Este va a ser el árbol del proyecto al final de clase 4:

```
megasuper/
├── package.json
└── server/
    ├── server.js                ← arranca el servidor
    ├── app.js                   ← configura Express
    ├── routes/
    │   ├── router.js            ← router maestro
    │   └── productoRoutes.js    ← rutas del recurso producto
    ├── controllers/
    │   └── ProductoController.js
    ├── services/
    │   └── ProductoService.js
    ├── repositories/
    │   └── ProductoRepository.js
    ├── domain/
    │   ├── Producto.js
    │   └── Descuento.js
    └── errors/
        └── AppError.js
```

En este Punto 2 nos enfocamos **solo en el cuadro de arriba**: `server.js`, `app.js`, y las dos rutas. El resto lo cubrimos en los Puntos 3 al 7.

### Una carpeta `server/`

Notá que todo vive dentro de una carpeta `server/`. Esto se hace por una razón práctica: en muchos proyectos reales, el backend y el frontend conviven en el mismo repo. La carpeta `server/` marca explícitamente "esto es la parte del servidor". Si mañana le agregás un frontend con React, va en `client/` u otra carpeta hermana, y no se mezclan.

Para el MegaSuper de clase 4 es una convención adelantada (todavía no hay frontend), pero ya queda preparada la estructura.

---

## 2. `server.js` — el arranque 🔴

**Qué hace:** pone el servidor a escuchar en un puerto. Nada más.

```js
// server/server.js

import app from "./app.js"
import dotenv from "dotenv"

const port = process.env.PORT || 3000
const host = 'localhost'

app.listen(port, host, () => {
  console.log(`🚀 Servidor corriendo en http://${host}:${port}`);
});
```

**Análisis línea por línea:**

- **`import app from "./app.js"`** → trae la app Express desde `app.js`. No la crea acá, la importa ya configurada.
- **`import dotenv from "dotenv"`** → dotenv es una biblioteca que lee archivos `.env` y carga sus variables en `process.env`. Más sobre esto abajo.
- **`const port = process.env.PORT || 3000`** → si existe la variable de entorno `PORT`, usa ese valor; si no, cae al default 3000. Patrón típico para que el servidor sea configurable sin tocar código.
- **`const host = 'localhost'`** → en desarrollo escuchás en localhost. En producción sería `'0.0.0.0'` para aceptar conexiones desde cualquier interfaz.
- **`app.listen(port, host, callback)`** → esta es la única llamada que "prende" el servidor. El callback se ejecuta una vez, cuando termina de arrancar.

### ¿Qué es `dotenv` y por qué está acá?

En clase 3 tenías el puerto hardcoded: `const puerto = 3000;`. Funciona, pero no es flexible. Si querés que el servidor corra en otro puerto (por ejemplo porque el 3000 está ocupado), tenés que modificar el código.

`dotenv` te deja configurar esas cosas desde un archivo `.env` que no se sube al repo (va al `.gitignore`). Formato:

```
PORT=4000
```

Con eso, sin tocar código, el servidor arranca en el puerto 4000.

En el repo de clase 4 **no hay un `.env`** todavía. Por eso cae al default de 3000. Cuando vayan a la entrega 2 y agreguen una base de datos, el `.env` va a guardar la URL de conexión a la DB, claves de API, etc. Por eso Valen lo dejó ya instalado.

### ¿Por qué `server.js` es tan chico?

Porque su responsabilidad es **una sola**: arrancar el servidor. No configura middleware, no define rutas, no registra controllers. Solo escucha en un puerto.

Si mañana necesitás cambiar cómo arranca el servidor (por ejemplo, arrancar múltiples servidores en distintos puertos, o agregar HTTPS), tocás este archivo. Todo lo demás queda igual.

**Principio:** un archivo = una responsabilidad. Cuanto más chico y más enfocado, mejor.

---

## 3. `app.js` — la configuración de Express 🔴

**Qué hace:** crea la app Express, registra los middleware globales, y le pega el router. Exporta la app configurada.

```js
// server/app.js

import express from "express"
import cors from "cors"
import dotenv from "dotenv"
import router from "./routes/router.js"

dotenv.config()

const app = express()

app.use(express.json())
app.use(cors())
app.use(router)

export default app
```

**Análisis línea por línea:**

- **`import express from "express"`** → el framework, igual que en clase 3.
- **`import cors from "cors"`** → biblioteca que maneja CORS (Cross-Origin Resource Sharing). Sirve para que el servidor acepte pedidos de clientes que están en otro dominio (por ejemplo, un frontend en `localhost:5173` pidiéndole cosas al backend en `localhost:3000`). Sin CORS, el navegador bloquea esos pedidos por seguridad.
- **`dotenv.config()`** → acá es donde efectivamente se cargan las variables del `.env` a `process.env`. Esta línea tiene que correrse antes de que cualquier código lea `process.env.X`.
- **`import router from "./routes/router.js"`** → trae el router maestro que definimos en el siguiente punto.
- **`const app = express()`** → crea la instancia de Express, igual que en clase 3.
- **`app.use(express.json())`** → middleware para parsear bodies JSON. Ya lo conocés de clase 3.
- **`app.use(cors())`** → registra el middleware de CORS. Con la config por defecto, acepta pedidos de cualquier origen. En producción se configura con whitelists.
- **`app.use(router)`** → monta el router maestro en la app. A partir de acá, cualquier pedido entrante pasa por las rutas definidas en `router.js`.
- **`export default app`** → exporta la app configurada. Es lo que `server.js` importa.

### ¿Por qué separar `server.js` de `app.js`?

Podrían estar en un solo archivo. Valen los separa por esta razón práctica: **testeo**.

Cuando escribas tests (que no estamos haciendo todavía, pero llegará), vas a querer probar tus endpoints sin arrancar un servidor real. Para eso existen herramientas como `supertest`, que agarran la app Express en memoria y simulan pedidos. Esas herramientas necesitan **la app ya configurada, pero sin que esté escuchando un puerto**.

Si tuvieras todo en un archivo, no podrías importar la app sin que automáticamente arranque el servidor. Separando:

- `server.js` → arranca el servidor real.
- `app.js` → solo configura la app. Es lo que importan los tests.

Es una separación chica pero con retorno grande más adelante.

### ¿Por qué desaparece `/v1/`?

En clase 3 todas las rutas tenían el prefijo `/v1/` (versionado de API). En el repo de clase 4, Valen lo sacó. Es una decisión consciente que simplifica el código de la clase, pero vale saber que **en un sistema real de producción usarías versionado**. Si te pregunta el profe del parcial sobre versionado, la respuesta correcta es que sí, es buena práctica.

Para esta materia, seguimos lo que hizo Valen: sin `/v1/`.

---

## 4. `routes/router.js` — el router maestro 🟡

**Qué hace:** monta los routers de cada recurso bajo su path base.

```js
// server/routes/router.js

import express from "express"
import productoRouter from "./productoRoutes.js"

const router = express.Router()

// Configuración de paths bases para cada recurso
router.use('/productos', productoRouter)

export default router
```

**Análisis:**

- **`express.Router()`** → crea un router "vacío", separado de la app principal. Es como tener una mini-app con sus propias rutas, que después se monta en algún lugar.
- **`router.use('/productos', productoRouter)`** → dice "cualquier pedido que empiece con `/productos` lo maneja el `productoRouter`". Es como un "subdominio de URLs" dentro del servidor.
- **`export default router`** → exporta este router para que `app.js` lo monte con `app.use(router)`.

### Cómo se arma el path final

Si llega un pedido a `GET /productos/5`, así viaja:

1. `app.js` lo recibe (`app.use(router)`).
2. El router maestro ve que empieza con `/productos` y lo delega a `productoRouter`.
3. `productoRouter` tiene definida una ruta `/:id` que matchea con `/5`.
4. Se ejecuta el handler correspondiente.

El path final `/productos/5` es la concatenación de `/productos` (del router maestro) + `/:id` (del router de recurso). No hace falta que lo escribas completo en ningún archivo; se va armando por las capas de router.

### ¿Para qué sirve este nivel de indirección?

**Para escalar.** Hoy solo tenés `/productos`. Mañana agregás usuarios y pedidos:

```js
router.use('/productos', productoRouter)
router.use('/usuarios', usuarioRouter)
router.use('/pedidos', pedidoRouter)
```

Una línea por recurso. Cada uno tiene su propio archivo con sus propias rutas. No se pisan. Es exactamente lo que mencionó Valen en clase cuando dijo "si mañana agregás servicios o usuarios".

---

## 5. `routes/productoRoutes.js` — las rutas del recurso 🔴

**Qué hace:** define las rutas específicas del recurso producto y las asocia a los métodos del controller.

```js
// server/routes/productoRoutes.js

import express from "express"
import { ProductoController } from "../controllers/ProductoController.js"
import { ProductoService } from "../services/ProductoService.js"
import { ProductoRepository } from "../repositories/ProductoRepository.js"

const productoController = new ProductoController()

const router = express.Router()

router.route('/')
    .get((req, res) => productoController.findAll(req, res))
    .post((req, res) => productoController.create(req, res))

router.route('/seed')
    .post((req, res) => productoController.seed(req, res))

router.route('/:id')
    .get((req, res) => productoController.findById(req, res))
    .put((req, res) => productoController.update(req, res))
    .delete((req, res) => productoController.delete(req, res))

export default router
```

**Análisis:**

- **`const productoController = new ProductoController()`** → se instancia el controller. Como el controller tiene inyección de dependencias con default, esta instanciación crea también el Service y el Repository internamente. Lo vas a ver en el Punto 3 en detalle.

- **`router.route('/')`** → esto es el **punto base** del router. Como el router está montado en `/productos`, esto corresponde a `/productos` pelado.
  - `.get(...)` → `GET /productos` → listar con paginación.
  - `.post(...)` → `POST /productos` → crear uno nuevo.

- **`router.route('/seed')`** → `POST /productos/seed` → carga 10 productos de prueba. No estaba en clase 3 ni lo mostró Valen en vivo, pero está en el repo. Es útil para no tener que crear productos a mano cuando probás la paginación.

- **`router.route('/:id')`** → `/productos/:id` con path variable.
  - `.get(...)` → obtener uno por id.
  - `.put(...)` → actualizar uno completo.
  - `.delete(...)` → borrar uno.

### El patrón `router.route().verbo()`

En clase 3 escribías cada ruta así:

```js
app.get(PATH_PRODUCTOS_V1, handler);
app.post(PATH_PRODUCTOS_V1, handler);
app.get(PATH_PRODUCTOS_V1 + "/:id", handler);
app.put(PATH_PRODUCTOS_V1 + "/:id", handler);
```

Con `router.route()` lo mismo se escribe así:

```js
router.route('/').get(handler1).post(handler2);
router.route('/:id').get(handler3).put(handler4);
```

Es un chaining: `router.route('/')` devuelve un objeto sobre el que podés ir enganchando los verbos. El resultado es más compacto y agrupa visualmente las rutas que comparten el mismo path. Lo que cambia es solo la sintaxis — por detrás, Express hace lo mismo.

### ¿Por qué el handler está envuelto en una arrow function?

Mirá esto:

```js
.get((req, res) => productoController.findAll(req, res))
```

Podrías pensar: ¿no era más corto hacer directamente?

```js
.get(productoController.findAll)  // ❌ puede romper
```

El problema es que `findAll` es un método de una clase, y cuando lo pasás como referencia suelta, **pierde su `this`**. Cuando Express lo invoque, `this` va a ser `undefined` y cuando el método haga `this.productoService`, va a tirar error.

Hay dos formas de resolverlo: envolverlo en una arrow function (como hizo Valen), o hacer `.bind(productoController)` al pasarlo. Valen eligió la primera. Es más explícito y más común.

> **Nota técnica:** En el código del controller de clase 4, los métodos están definidos como **class fields con arrow function**:
> ```js
> findAll = async (req, res) => { ... }
> ```
> Las arrow functions **sí capturan el `this` de la instancia**. Así que técnicamente en este repo sí podrías pasarlos directamente. Pero la forma envuelta con arrow function como Valen la escribió funciona siempre, independientemente de cómo estén definidos los métodos. Es el patrón más robusto.

---

## 6. El flujo completo de una request en la nueva estructura 🔴

Imaginate que llega un `GET /productos?page=1&limit=5` al servidor. Así viaja:

```
1. Cliente manda request al servidor → localhost:3000
     ↓
2. server.js lo recibió (app.listen está escuchando)
     ↓
3. app.js procesa la request:
     a) express.json() parsea el body (si hubiera)
     b) cors() agrega headers de CORS
     c) router (el maestro) recibe la request
     ↓
4. router.js ve que es /productos → delega a productoRouter
     ↓
5. productoRoutes.js ve que es GET / → ejecuta:
     productoController.findAll(req, res)
     ↓
6. [acá entra la capa Controller — Punto 3]
```

Ese es el viaje de la request **solo por la parte de Express**. Todo lo que pasa del paso 6 en adelante (Controller → Service → Repository → response) lo vemos en los próximos puntos del recorrido.

Lo importante: **esto funciona exactamente igual que en clase 3**. La novedad es que está distribuido en varios archivos en vez de uno solo. Nada cambia conceptualmente — cambia la organización.

---

## 7. ¿Qué NO tocamos todavía?

Este punto 2 dejó la infraestructura de Express bien organizada, pero todavía no separamos:

- La **lógica** de cada endpoint (que hoy seguiría estando en `index.js` estilo clase 3 si no la partiéramos).
- Las **validaciones** (que hoy usaban Zod).
- Los **datos** (que hoy vivían en un array `productos`).
- Las **entidades** (que en clase 3 eran objetos literales).

Todo eso lo repartimos en Controller, Service, Repository y Domain en los próximos puntos.

**Comparación con clase 3:**

| Aspecto | Clase 3 (`index.js` monolítico) | Clase 4 (estructura nueva, por ahora) |
|---|---|---|
| Dónde se configura Express | En `index.js` | En `app.js` |
| Dónde arranca el servidor | En `index.js` | En `server.js` |
| Dónde se definen las rutas | En `index.js` | En `routes/router.js` + `routes/productoRoutes.js` |
| Dónde está el handler | Inline en cada `app.get()` | Apuntando a `productoController.metodo()` |
| Dónde está la lógica del handler | Inline en el mismo archivo | En `ProductoController.js` (próximo punto) |
| Versionado `/v1/` | Sí | No (en este repo) |
| Puerto | Hardcoded | `process.env.PORT || 3000` |
| CORS | No estaba | Agregado con `cors()` |

---

## 8. Para el parcial, si te preguntan 🟡

**¿Qué diferencia hay entre `app.js` y `server.js` en esta arquitectura?**

`app.js` crea la aplicación Express y la configura (middleware, rutas), pero no la arranca. `server.js` importa la app ya configurada y la arranca llamando a `app.listen()`. La separación permite testear la app sin levantar un servidor real.

**¿Para qué sirve `express.Router()`?**

Permite agrupar rutas relacionadas en un router separado de la app principal. Ese router se puede montar bajo un path base con `app.use('/base', router)` o `router.use('/sub', otroRouter)`. Facilita escalar el sistema cuando hay muchos recursos (productos, usuarios, pedidos), cada uno con su propio archivo de rutas.

**¿Qué hace el middleware `cors()`?**

Agrega los headers necesarios para permitir que clientes de otros orígenes (por ejemplo, un frontend en otro puerto o dominio) hagan pedidos al servidor. Sin CORS, el navegador bloquea esos pedidos por política de seguridad (Same-Origin Policy).

---

## 9. Checkpoint

Antes de pasar al Punto 3, respondete:

1. ¿Qué responsabilidad tiene `server.js` y qué responsabilidad tiene `app.js`?
2. ¿Por qué se separan en dos archivos si se podrían combinar?
3. ¿Qué hace `dotenv`? ¿Cuándo se usa?
4. ¿Para qué sirve `cors()`?
5. Si llega un pedido `GET /productos/7`, ¿qué archivos se ejecutan y en qué orden?
6. ¿Qué pasa si hago `.get(productoController.findAll)` sin envolver en arrow function? ¿Por qué?
7. ¿Cómo sumarías un recurso nuevo llamado "pedidos" a este sistema? Describí los archivos que crearías y la línea que agregarías.
8. ¿Qué ventaja concreta da `process.env.PORT || 3000` sobre `const port = 3000`?

---

## 10. Qué viene en el Punto 3

**Punto 3: La capa Controller.** Entramos al primer archivo que tiene lógica de verdad: `ProductoController.js`. Vas a ver qué significa "un controller delegador y explícito", cómo se implementa la inyección de dependencias con defaults, qué hacen los extractores (`extraerPaginacion`, `extraerFiltros`), y cómo el controller traduce errores que vienen de abajo a códigos HTTP. Es el archivo más grande del proyecto pero también el que más te va a aclarar la separación de capas.

---

**FIN DEL PUNTO 2**
