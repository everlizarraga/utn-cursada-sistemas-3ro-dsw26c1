# Complemento del Recorrido — Capas (Semana 4 práctica)

> **Sobre este documento:** Complemento del recorrido pedagógico de 7 puntos sobre arquitectura por capas. Tiene dos partes:
>
> - **Parte A — Aclaraciones destiladas:** los temas donde durante la revisión del recorrido surgieron dudas que requirieron explicaciones extra. Cada aclaración está reescrita de forma directa, como si el chat nunca hubiera existido. El "yo del futuro" lee este archivo y entiende esos temas en 2 minutos sin reconstruir conversaciones.
> - **Parte B — Respuestas a los checkpoints:** las preguntas de los 7 checkpoints del recorrido respondidas en formato examen. Concisas, precisas, con terminología correcta.

---

# PARTE A — ACLARACIONES DESTILADAS

---

## A.1 — `process`, `process.env` y `dotenv`: tres cosas distintas que se usan juntas

Cuando ves en `server.js`:

```js
const port = process.env.PORT || 3000
```

…y en `app.js`:

```js
import dotenv from "dotenv"
dotenv.config()
```

…hay tres conceptos mezclados que conviene separar.

### `process` es un objeto global de Node.js

`process` no se importa, no se declara, no se instancia. Está disponible en cualquier archivo de tu código por el solo hecho de estar corriendo bajo Node. Es el objeto que representa al proceso Node actual.

A través de `process` accedés a información del entorno de ejecución: argumentos de línea de comandos (`process.argv`), directorio actual (`process.cwd()`), señales para terminar el proceso, y entre otras cosas, **las variables de entorno del proceso** (`process.env`).

### `process.env` son las variables de entorno del proceso

Las variables de entorno son un concepto del **sistema operativo**, no de Node. Existen desde mucho antes de Node.js. Son pares clave-valor que el SO mantiene para cada proceso.

Cuando arrancás un programa, el SO le entrega una **copia** de sus variables de entorno actuales. A partir de ahí, el programa tiene su **propia tabla** de variables, separada del SO. Si el programa modifica las suyas, el SO no se entera. Si el SO cambia las suyas, el programa no se entera.

Node simplemente expone esa tabla del proceso a través de `process.env`. Por ejemplo, ejecutar:

```bash
PORT=4000 node -e "console.log(process.env.PORT)"
```

…imprime `"4000"`. No hay magia: Node está leyendo la variable que le pasaste al proceso.

**Detalle clave:** todos los valores de `process.env` son **strings**. Aun cuando la variable representa un número, llega como string y hay que convertirlo si se necesita como número.

### `dotenv` es una función con efecto secundario

`dotenv` es una librería que resuelve un problema práctico: es incómodo exportar variables manualmente cada vez que arrancás el servidor. Especialmente con muchas (puerto, URL de DB, secret de JWT, claves de API).

La idea: **poné las variables en un archivo `.env`, y dotenv las carga al `process.env` por vos al arrancar.**

`dotenv` **no es un objeto configurable**. No tiene métodos encadenables, no se instancia. Es una **función con efecto secundario**: leés un archivo y se modifica `process.env`. Después de ejecutarse, dotenv ya cumplió su función — podrías desinstalarlo y el resto del código sigue funcionando, porque las variables ya están en `process.env`.

Conceptualmente lo que hace `dotenv.config()` es:

```js
// Pseudo-código
const contenido = fs.readFileSync('.env', 'utf8');
for (const linea of contenido.split('\n')) {
    const [clave, valor] = linea.split('=');
    if (!process.env[clave]) {        // no pisa las que ya existen
        process.env[clave] = valor;
    }
}
```

### Dónde busca el archivo `.env`

Por defecto, `dotenv.config()` busca un archivo llamado **exactamente `.env`** (con punto al principio, sin extensión) en el **directorio de trabajo actual** (`process.cwd()`). El directorio de trabajo es **desde donde se ejecutó `node`**, no donde está el archivo que llama a `dotenv.config()`.

En el MegaSuper, `npm start` corre `node ./server/server.js` desde la raíz del proyecto. Por lo tanto `process.cwd()` es la raíz, y dotenv busca `.env` en la raíz, **no en `server/`**.

Si se quiere un path distinto:

```js
dotenv.config({ path: './server/.env' });
```

### Las variables NO persisten en el sistema operativo

Cuando dotenv carga las variables, las pone en el `process.env` **del proceso Node actual**, que es una tabla aislada del SO. Cuando el proceso muere (Ctrl+C, crash, lo que sea), esa tabla se va con él. La próxima ejecución arranca con un `process.env` fresco y dotenv vuelve a leer el `.env`.

Tu computadora nunca se entera. Abrir una terminal nueva y hacer `echo $PORT` devuelve vacío aunque hayas corrido el servidor mil veces.

Esto es por diseño: si dotenv modificara el SO, cada proyecto contaminaría el sistema con sus variables, los valores sensibles quedarían dando vueltas, y proyectos distintos se pisarían entre sí.

### Por qué `dotenv.config()` está en `app.js` y no en `server.js`

En el repo de Valen, `dotenv.config()` está en `app.js`. Pero `server.js` es el que lee `process.env.PORT`. ¿Cómo funciona?

Porque cuando `server.js` hace `import app from "./app.js"`, Node ejecuta todo `app.js` antes de continuar. Y dentro de `app.js`, una de las cosas que se ejecuta es `dotenv.config()`. Para cuando `server.js` lee `process.env.PORT`, las variables ya fueron cargadas.

Funciona, pero es **frágil**. Depende del orden implícito de imports. La forma más robusta sería poner `dotenv.config()` como la primera línea del entry point (`server.js`), antes de cualquier otro import. Es un detalle del repo que no es incorrecto pero tampoco ejemplar.

### Para el parcial, si te preguntan

**¿Qué es `process.env` y de dónde viene?**

`process.env` es un objeto global de Node.js que contiene las variables de entorno del proceso actual. Cuando el sistema operativo arranca un programa, le entrega una copia de sus variables de entorno; Node las expone a través de `process.env`. Son strings, son aislados por proceso, y modificarlos no afecta al sistema operativo.

**¿Qué hace `dotenv` exactamente?**

`dotenv` es una librería con una función principal, `config()`, que lee un archivo `.env` desde el directorio de trabajo actual y carga sus variables en `process.env`. No es un objeto configurable: es una función con efecto secundario que se ejecuta una vez al inicio. Las variables cargadas existen solo durante la ejecución del proceso; no se persisten en el SO.

**¿Por qué un archivo `.env` siempre va al `.gitignore`?**

Porque las variables de entorno son específicas del entorno donde corre el servidor (tu máquina, producción, CI), no parte del código. Cada entorno tiene su propio `.env` con sus propios valores, muchas veces sensibles (claves, passwords). Subirlo al repo expondría esos valores y haría que distintos entornos compartan configuración que no debería compartirse.

---

## A.2 — Routers en Express: qué son, cómo se montan, por qué son útiles

Esta es la parte que más necesita aterrizarse, porque "router" se usa como si fuera obvio.

### Un router en general

Olvidate de Express un momento. **Un router es algo que recibe algo que entra y decide a dónde mandarlo.** La palabra viene de "route" (ruta): un router enruta. Tu router de internet en casa recibe paquetes y decide a qué dispositivo mandarlos. Un router en un edificio recibe correo y decide a qué departamento entregarlo.

**En un servidor web, un router recibe requests HTTP y decide qué función ejecutar según la URL y el método.**

En clase 3, ¿quién hacía ese trabajo? Lo hacía `app`. Cuando escribías:

```js
app.get('/productos', handler1);
app.post('/productos', handler2);
app.get('/productos/:id', handler3);
```

…Express estaba construyendo internamente una tabla mental:

```
GET  /productos      → handler1
POST /productos      → handler2
GET  /productos/:id  → handler3
```

Y cuando llegaba una request, `app` consultaba esa tabla y ejecutaba el handler correspondiente. **`app` ya estaba haciendo el trabajo de enrutamiento.**

### `express.Router()`: una mini-app sin puerto

`express.Router()` te crea **un router nuevo, vacío, separado de `app`**. Es como un cuaderno de rutas en blanco que todavía no está conectado a nada.

Ese router sabe las mismas tres cosas que `app`:
- Tiene `.get(ruta, handler)`, `.post(...)`, `.put(...)`, `.delete(...)`.
- Tiene `.use(...)` para registrar middleware o montar sub-routers.

Es **casi una mini-app, pero no escucha en ningún puerto**. Es una tabla de rutas suelta. Por sí sola no hace nada — tiene que ser "montada" en algún lado para que las requests le lleguen.

### "Montar" un router

Este es el concepto clave: **montar significa conectar un router a otro (o a `app`) bajo un prefijo de URL**. Después del montaje, las rutas del router montado quedan accesibles con el prefijo antepuesto.

Ejemplo:

```js
const miniRouter = express.Router();
miniRouter.get('/', handler1);
miniRouter.get('/detalle', handler2);

app.use('/productos', miniRouter);
```

Después del montaje, las rutas accesibles desde fuera son:

```
GET /productos          → handler1     (/ del miniRouter + /productos del montaje)
GET /productos/detalle  → handler2     (/detalle + /productos)
```

**El prefijo se suma.** El miniRouter no sabe que está montado bajo `/productos`. Adentro suyo las rutas son `/` y `/detalle`. La operación de montaje les antepone el prefijo.

Esto te permite mover el mismo miniRouter a otro prefijo sin tocarlo:

```js
app.use('/v1/productos', miniRouter);   // ahora es /v1/productos/detalle
app.use('/v2/productos', miniRouter);   // ahora también /v2/productos/detalle
```

### `router.use(...)` funciona igual que `app.use(...)`

Tu intuición está correcta. `router.use()` se comporta exactamente igual que `app.use()`:

- Si le pasás una función → es middleware para ese router.
- Si le pasás otro router → es un sub-router montado en la raíz de ese router.
- Si le pasás un prefijo + algo → monta ese algo bajo ese prefijo.

### El diseño en cascada del MegaSuper

En el repo hay **dos niveles de routers montados**, vistos de adentro hacia afuera:

#### Nivel 1: `productoRoutes.js` (router de recurso)

```js
const router = express.Router();
router.route('/').get(...).post(...);
router.route('/:id').get(...).put(...).delete(...);
export default router;
```

Este router tiene 5 rutas, todas comenzando con `/`. Es el más interno. Por sí solo no está conectado a nada.

#### Nivel 2: `router.js` (router maestro)

```js
const router = express.Router();
router.use('/productos', productoRouter);
export default router;
```

Hace una sola cosa: **monta `productoRouter` bajo el prefijo `/productos`**. Si llegan a este router maestro requests `GET /productos/5`, se queda con `/5` y se lo pasa al productoRouter para que resuelva.

Cuando agregues recursos nuevos, sumás líneas:

```js
router.use('/productos', productoRouter);
router.use('/usuarios', usuarioRouter);
router.use('/pedidos', pedidoRouter);
```

#### Nivel 3: `app.js`

```js
app.use(router);
```

Monta el router maestro **sin prefijo**. Las rutas del maestro quedan accesibles desde la raíz.

#### Trazado completo de una request

Llega `GET /productos/5`:

```
app recibe GET /productos/5
  → ejecuta middleware globales (express.json, cors)
  → llega a app.use(router) sin prefijo
  → pasa toda la URL al router maestro

router maestro recibe GET /productos/5
  → matchea con el sub-router montado bajo /productos
  → pela el prefijo, queda /5
  → pasa /5 al productoRouter

productoRouter recibe GET /5
  → matchea con /:id (id = 5)
  → ejecuta productoController.findById(req, res)
```

Cada router solo ve su porción de URL. El maestro pela `/productos`, el hijo recibe lo que queda.

### Por qué hay dos variables llamadas `router`

Porque **son dos archivos distintos y son dos routers distintos**. El nombre `router` es local a cada archivo, igual que cualquier variable en una función. Podrían tener nombres diferentes (`routerMaestro`, `routerDeProductos`), pero los llamaron `router` a los dos porque en cada archivo es "el router de este archivo". Lo que los diferencia es el contexto, no el nombre.

### `router.route('/path')`: solo sintaxis compacta

`router.route('/algo')` no registra nada por sí solo. Te devuelve un objeto sobre el cual encadenás los verbos HTTP. Es equivalente a registrarlos uno por uno:

```js
// Forma larga
router.get('/:id', handlerGet);
router.put('/:id', handlerPut);
router.delete('/:id', handlerDelete);

// Forma compacta equivalente
router.route('/:id')
    .get(handlerGet)
    .put(handlerPut)
    .delete(handlerDelete);
```

Hacen exactamente lo mismo. La compacta agrupa visualmente las operaciones del mismo path. No aporta funcionalidad nueva.

### Para el parcial, si te preguntan

**¿Qué es un router en Express y para qué sirve?**

Un router (`express.Router()`) es un objeto que funciona como mini-tabla de rutas: tiene los mismos métodos que `app` (`.get`, `.post`, `.use`, etc.) pero no escucha en ningún puerto. Por sí solo no hace nada — tiene que ser "montado" en `app` o en otro router para que reciba requests. Sirve para organizar las rutas en archivos separados, escalar el sistema sumando recursos sin tocar `app`, y aplicar middleware o prefijos a un grupo de rutas.

**¿Qué significa "montar" un router?**

Conectar un router a otro (o a `app`) bajo un prefijo de URL, usando `algo.use('/prefijo', router)`. Después del montaje, las rutas del router montado quedan accesibles con el prefijo antepuesto. El router montado no sabe que tiene un prefijo: adentro suyo sus rutas siguen siendo relativas (`/`, `/:id`, etc.); el prefijo lo agrega la operación de montaje.

**¿Qué diferencia hay entre `router.get(...)` y `router.route('/path').get(...)`?**

Ninguna funcional. `router.route('/path')` devuelve un objeto sobre el que se encadenan los verbos del mismo path. Es solo sintaxis compacta para agrupar visualmente rutas que comparten path. Por detrás registra exactamente lo mismo que las llamadas individuales.

---

## A.3 — Qué es una "dependencia" (vs inyección de dependencias)

La palabra "dependencia" se usa en arquitectura por capas como si fuera obvia, pero conviene aterrizarla.

### Definición simple

**Una dependencia de un objeto es otro objeto que el primero necesita para hacer su trabajo.** Si A llama a métodos de B para cumplir su función, A **depende de** B; B es **una dependencia de** A.

Fuera de código: tu auto depende de nafta. Sin nafta, no anda. La nafta es una dependencia del auto.

### En el MegaSuper

```js
export class ProductoController {
    constructor({ productoService = new ProductoService() } = {}) {
        this.productoService = productoService;
    }

    create = async (req, res) => {
        const datosProducto = this.extraerYValidarBodyProducto(req.body);
        const productoCreado = this.productoService.crear(datosProducto);  // ← lo usa
        return res.status(201).json({ status: "success", data: productoCreado });
    }
}
```

El Controller **necesita** llamar a `this.productoService.crear(...)`. Si no hay un Service al lado, esa línea explota. Por eso decimos: **`ProductoService` es una dependencia de `ProductoController`**.

Lo mismo abajo:
- Service depende de Repository (`this.productoRepository.guardar(...)`) y de Domain (`new Producto(...)`).
- Repository depende del Domain (para validar instancias con `instanceof Producto`).
- Domain no depende de nadie excepto del sistema de errores.

Esas son **las flechas hacia abajo** del diagrama de capas. Cada flecha es una dependencia.

### Tipos de cosas que pueden ser dependencias

En este proyecto las dependencias son instancias de clases propias. Pero el concepto es general. Una dependencia puede ser:

- Un objeto de una clase tuya (`productoService`).
- Una función utilitaria (un logger).
- Una librería externa (cuando `app.js` depende de `express`).
- Un recurso del sistema (una conexión a base de datos).
- Datos de configuración.

Cualquier cosa que el código necesite tener "al alcance" para trabajar.

### Dependencia ≠ inyección de dependencias

Estas dos palabras se confunden y son distintas:

- **Dependencia** = la **relación** de "necesitar algo". Existe siempre, la inyectes o no. Si tu código usa otra cosa, depende de ella.
- **Inyección de dependencias** = una **forma específica de manejar** esas dependencias. Consiste en recibirlas desde afuera (por constructor, por argumento) en vez de crearlas adentro.

Versión sin inyección:

```js
// El Controller crea su Service adentro
constructor() {
    this.productoService = new ProductoService();
}
```

Versión con inyección:

```js
// El Controller recibe el Service desde afuera (con default razonable)
constructor({ productoService = new ProductoService() } = {}) {
    this.productoService = productoService;
}
```

**En las dos versiones el Controller depende del Service.** La dependencia existe igual. Lo que cambia es cómo la obtiene.

La versión sin inyección está acoplada duro: no podés reemplazar el Service desde afuera (para tests, configuraciones especiales, etc.). La versión con inyección permite reemplazarlo, lo que reduce el acoplamiento y facilita el testeo.

### Para el parcial, si te preguntan

**¿Qué es una dependencia en programación?**

Es otro objeto, función o recurso que un objeto necesita para hacer su trabajo. Si A llama a métodos de B, entonces A depende de B. La dependencia es una relación que existe siempre que un código use otro, independientemente de cómo se obtenga la referencia.

**¿Cuál es la diferencia entre tener una dependencia y aplicar inyección de dependencias?**

Tener una dependencia es la relación: A necesita a B. La inyección de dependencias es un patrón específico para manejar esa relación, donde el objeto recibe sus dependencias desde afuera (por ejemplo, por constructor) en vez de crearlas internamente. La inyección no elimina la dependencia, pero permite reemplazarla, reduciendo el acoplamiento y facilitando el testeo.

---

# PARTE B — RESPUESTAS A LOS CHECKPOINTS

A continuación, las respuestas a los 7 checkpoints del recorrido en formato examen: concisas, precisas, con terminología correcta. Son el modelo de cómo respondería en un parcial.

---

## B.1 — Punto 1: Por qué separar en capas

**1. ¿Por qué un `index.js` de 3000 líneas es difícil de mantener? Nombrá al menos tres razones.**

Primero, no se sabe dónde tocar: las distintas responsabilidades (parseo, validación, lógica, persistencia) están mezcladas y no hay un "lugar" claro para cada cosa. Segundo, cualquier cambio puede romper otras partes porque todo está acoplado. Tercero, no se puede probar nada aisladamente: para testear una función matemática hay que levantar un servidor entero. Cuarto, el equipo se pisa al tocar el mismo archivo. Quinto, no se puede reemplazar componentes (por ejemplo, cambiar de memoria a base de datos) sin reescribir todo.

**2. ¿Qué significa "alta cohesión" y "bajo acoplamiento"? ¿Cómo los logra la arquitectura por capas?**

Alta cohesión significa que las cosas que viven juntas en un mismo módulo están todas relacionadas con el mismo propósito; cada capa hace una sola cosa y todo lo que hay adentro se trata de esa cosa. Bajo acoplamiento significa que una capa depende de otras lo mínimo posible; cada capa solo depende de la inferior inmediata, no hay dependencias cruzadas. La arquitectura por capas las logra dándole a cada capa una responsabilidad única (Controller, Service, Repository, Domain) y forzando que las dependencias fluyan en una sola dirección.

**3. ¿Cuáles son las cuatro capas que vamos a ver en el MegaSuper de clase 4?**

Controller (frontera HTTP, parseo de request, manejo de response y status codes), Service (orquestación de casos de uso, validación de reglas de negocio), Repository (encapsulamiento del acceso al medio persistente) y Domain (entidades del negocio con sus reglas y lógica pura).

**4. ¿Qué personaje de la analogía del café corresponde a cada capa?**

El mesero corresponde al Controller (recibe los pedidos del cliente, expone el menú, delega al barista, devuelve el café). El barista corresponde al Service (orquesta los pasos para preparar cada pedido, sabe el orden de los ingredientes). Los mozos corresponden al Repository (van y vuelven al almacén con lo que el barista necesita). Los ingredientes corresponden al Domain (las entidades del negocio, con sus reglas propias).

**5. ¿Por qué el Controller no puede hablar directo con el Repository?**

Porque rompería el modelo de capas. El Controller, al llamar al Repository directamente, asume responsabilidades del Service (orquestar el caso de uso y aplicar reglas de negocio), genera acoplamiento cruzado, y se saltea las validaciones que el Service haría. Las capas tienen que respetar la jerarquía estricta para que el sistema sea predecible y mantenible.

**6. ¿Qué quiere decir "las entidades no deben orquestar casos de uso"? Ejemplificá con Huésped.**

Las entidades modelan conceptos del negocio con sus datos y reglas propias, pero no son responsables de coordinar flujos que involucran a múltiples actores. Por ejemplo, `Huesped` no debe tener un método `crearReserva()` porque crear una reserva involucra al alojamiento, las fechas, las validaciones de disponibilidad y el pago — eso es un flujo orquestado, y los flujos viven en la capa Service. La entidad Huésped solo conoce sus datos (nombre, email) y su comportamiento propio.

**7. Si cambio la base de datos de memoria a Mongo, ¿qué capa cambia? ¿Las demás se enteran?**

Cambia la implementación interna del Repository. Las demás capas (Controller, Service, Domain) no se enteran, porque siguen llamando a los mismos métodos del Repository (`guardar`, `obtenerPorId`, etc.) con la misma firma. La interfaz pública del Repository es estable; solo cambia cómo lo hace por dentro (de manipular un diccionario en memoria a hacer queries con Mongoose).

**8. Si cambio el framework de Express a Fastify, ¿qué capa cambia? ¿El Domain se entera?**

Cambian la configuración del servidor (`server.js`, `app.js`, los routers) y posiblemente el Controller, porque es la capa que conoce los objetos `req` y `res` de Express. El Service, el Repository y el Domain no cambian, porque no dependen de Express: el Service espera datos parseados, el Repository persiste objetos, el Domain modela entidades. El Domain es la capa más estable de todas.

---

## B.2 — Punto 2: De monolítico a estructura de archivos

**1. ¿Qué responsabilidad tiene `server.js` y qué responsabilidad tiene `app.js`?**

`server.js` arranca el servidor: lee el puerto, llama a `app.listen()` para empezar a escuchar requests. `app.js` crea y configura la aplicación Express: registra middleware globales (`express.json()`, `cors()`), monta el router, y exporta la app configurada. La configuración vive en `app.js`; la puesta en marcha vive en `server.js`.

**2. ¿Por qué se separan en dos archivos si se podrían combinar?**

Para poder testear la app sin levantar un servidor real. Herramientas como `supertest` necesitan importar la app configurada pero sin que esté escuchando en un puerto. Si todo estuviera en un archivo, no se podría importar la app sin que automáticamente arranque el servidor.

**3. ¿Qué hace `dotenv`? ¿Cuándo se usa?**

`dotenv` es una librería que lee un archivo `.env` desde el directorio de trabajo actual y carga sus variables en `process.env`. Se llama una vez al inicio con `dotenv.config()`. Se usa para configurar el servidor sin hardcodear valores en el código (puerto, URLs de DB, claves de API, etc.).

**4. ¿Para qué sirve `cors()`?**

Es middleware que agrega los headers necesarios para permitir que clientes de otros orígenes (por ejemplo, un frontend en otro puerto o dominio) hagan pedidos al servidor. Sin CORS, el navegador bloquea esos pedidos por la política Same-Origin del estándar web.

**5. Si llega un pedido `GET /productos/7`, ¿qué archivos se ejecutan y en qué orden?**

`server.js` (escucha en el puerto), `app.js` (procesa middleware: `express.json()`, `cors()`, y luego pasa al router maestro), `routes/router.js` (matchea con `/productos` y delega a `productoRouter`), `routes/productoRoutes.js` (matchea con `GET /:id` e invoca `productoController.findById`), y luego entra a la lógica del Controller.

**6. ¿Qué pasa si hago `.get(productoController.findAll)` sin envolver en arrow function? ¿Por qué?**

Si el método estuviera definido como método tradicional de clase (`findAll(req, res) { ... }`), pasarlo como referencia suelta perdería el `this`, porque cuando Express lo invoque, el `this` sería `undefined` y al hacer `this.productoService` daría error. En el repo de Valen los métodos están definidos como **class fields con arrow function** (`findAll = async (req, res) => {...}`), que sí capturan el `this` de la instancia, por lo que funcionarían incluso sin envolver. La forma envuelta con arrow function externa es robusta independientemente de cómo estén definidos los métodos, por eso es el patrón más seguro.

**7. ¿Cómo sumarías un recurso nuevo llamado "pedidos" a este sistema? Describí los archivos que crearías y la línea que agregarías.**

Crearía `pedidoRoutes.js` (rutas del recurso pedido), `PedidoController.js`, `PedidoService.js`, `PedidoRepository.js`, y las entidades correspondientes en `domain/`. En el `router.js` maestro agregaría una sola línea: `router.use('/pedidos', pedidoRouter)`. No se toca `app.js` ni `server.js`.

**8. ¿Qué ventaja concreta da `process.env.PORT || 3000` sobre `const port = 3000`?**

Permite cambiar el puerto sin tocar el código, simplemente seteando la variable de entorno `PORT` o agregándola al archivo `.env`. Esto es importante en producción, donde el puerto suele venir dado por el entorno (por ejemplo, plataformas como Heroku asignan el puerto dinámicamente). El `|| 3000` da un default razonable para desarrollo local.

---

## B.3 — Punto 3: La capa Controller

**1. Nombrá al menos cuatro responsabilidades del Controller.**

Leer la request (body, params, query), hacer validaciones superficiales (forma, tipos básicos, campos faltantes), delegar al Service llamando al método correspondiente, armar la response eligiendo el status code y el cuerpo, y traducir errores semánticos del sistema a códigos HTTP.

**2. ¿Qué NO hace el Controller? Nombrá tres cosas.**

No tiene lógica de negocio (no decide si un precio es válido, no chequea duplicados). No accede a los datos directamente (no toca arrays ni hace queries). No conoce las reglas propias de las entidades del Domain (esas viven en las clases del Domain).

**3. Explicá en tus palabras qué hace `constructor({ productoService = new ProductoService() } = {})`.**

Recibe un parámetro opcional que es un objeto con una propiedad `productoService`. Si no se pasa nada al instanciar, el `= {}` aplica un objeto vacío como default; al destructurar el objeto vacío no encuentra `productoService`, y el `= new ProductoService()` aplica como default. Si al instanciar se pasa explícitamente un service (por ejemplo en un test), usa ese. Permite uso normal sin configurar y reemplazo desde afuera para testeo.

**4. ¿Qué ventaja da usar defaults en el constructor en vez de crear `new ProductoService()` adentro?**

Permite reemplazar la dependencia desde afuera (para tests con mocks, configuraciones especiales, o variantes de la dependencia). Reduce el acoplamiento del Controller a una clase específica. Si el Service se creara adentro, no habría forma de reemplazarlo sin modificar el código del Controller.

**5. ¿Por qué `extraerPaginacion` está en el Controller y no en el Service?**

Porque parsear query strings es una responsabilidad ligada a HTTP. El Controller traduce datos de la request al lenguaje del Service, que espera valores ya parseados (número, no string). Si el Service tuviera que parsear, conocería formatos de transporte (HTTP), perdiendo independencia de protocolo.

**6. Si el cliente manda un POST con el body `"hola"`, ¿qué error tira, dónde se detecta, y con qué status HTTP responde?**

El método `extraerYValidarBodyProducto` del Controller detecta que el body no es un objeto válido (es un string) y tira `BadRequestError`. El `catch` del Controller delega a `manejarError`, que lo mapea a HTTP 400 Bad Request.

**7. Si el cliente manda un POST con body válido pero con un nombre que ya existe, ¿qué error tira, dónde se detecta, y con qué status HTTP responde?**

El método `validarNombreDisponible` del Service detecta que ya existe un producto con ese nombre y tira `ConflictError`. El error se propaga al `catch` del Controller, que lo mapea a HTTP 409 Conflict.

**8. Escribí el patrón canónico de los 4 pasos que tiene cualquier método de endpoint.**

```js
metodoEndpoint = async (req, res) => {
    try {
        const datosParseados = this.extraerAlgo(req.xxx);                  // 1. extraer de req
        const resultado = this.productoService.hacerAlgo(datosParseados);  // 2. delegar al service
        return res.status(CODIGO).json({ status: "success", data: resultado }); // 3. armar response
    } catch (error) {
        return this.manejarError(res, error);                              // 4. mapear error a HTTP
    }
}
```

**9. ¿Cuál es la diferencia entre un `BadRequestError` y un `UnprocessableEntityError` en términos de status HTTP y semántica?**

`BadRequestError` se mapea a HTTP 400 e indica que la request está mal formada (campos de más, tipos incorrectos, body que no es un objeto). `UnprocessableEntityError` se mapea a HTTP 422 e indica que la request está bien formada pero los datos violan una regla de negocio (precio negativo, cantidad cero, etc.). El 400 dice "no entendí tu pedido"; el 422 dice "entendí tu pedido pero las reglas no lo permiten".

**10. Si mañana cambiás Express por otro framework, ¿qué capas cambian y cuáles no?**

Cambian las que conocen Express: `server.js`, `app.js`, los routers, y posiblemente el Controller (porque maneja `req` y `res`). No cambian el Service, el Repository ni el Domain, porque ninguna de esas capas depende de Express. La separación de capas justamente protege a la lógica de negocio de cambios de infraestructura.

---

## B.4 — Punto 4: La capa Service

**1. ¿Qué significa que el Service "orquesta casos de uso"? Dá un ejemplo.**

Significa que coordina la secuencia de pasos de una operación de negocio. Por ejemplo, en `crear`: validar datos, validar nombre disponible (chequeando contra el Repository), instanciar la entidad del Domain, y persistir vía Repository. El Service decide el orden y las dependencias entre pasos.

**2. Explicá la frase "separar el cómo del cuándo".**

"El cómo" se refiere a la implementación de las operaciones propias de cada entidad (cómo se valida un producto, cómo se calcula su precio final): vive en el Domain. "El cuándo y en qué orden" se refiere a la secuencia de pasos del caso de uso (cuándo validar, cuándo instanciar, cuándo persistir): vive en el Service. Esta separación permite que el Domain sea reutilizable y el Service se enfoque en el flujo.

**3. Comparando clase 3 (Zod) con clase 4 (a mano): ¿qué ventaja tiene cada enfoque?**

Zod es más compacto, maneja casos complejos (uniones, transformaciones, refinamientos) y centraliza validaciones en un schema declarativo. Validar a mano es más verboso pero no suma una dependencia, da control fino sobre los mensajes de error, y permite distinguir entre tipos de error (BadRequest vs UnprocessableEntity) con mensajes personalizados que se integran con la jerarquía de errores del sistema.

**4. En `crear`, ¿por qué se valida ANTES de instanciar el Producto?**

Por fail-fast: validar antes evita crear un objeto que después no se va a poder usar. Si los datos están mal, se devuelve el error rápido sin gastar recursos en instanciar. Además, si el chequeo de nombre duplicado falla, se evita una creación que después no podría guardarse. Cada validación posterior asume que las anteriores pasaron.

**5. En `actualizar`, ¿para qué sirve el parámetro `idActual` en `validarNombreDisponible`?**

Para no acusar al propio producto de duplicado al actualizarlo. Cuando se actualiza el producto con id=5 sin cambiar el nombre, `validarNombreDisponible` lo encuentra al buscar y debería ignorarlo (es él mismo). Pasando `idActual=5`, la función entiende "el producto existente con id=5 soy yo, no es un conflicto". Solo grita si el nombre choca con otro producto distinto.

**6. ¿Por qué `obtenerPorId` tira error si no existe, en vez de devolver null?**

Porque desde la perspectiva del caso de uso, "obtener un producto que no existe" es un problema, no un dato. Tirar `NotFoundError` permite que el Service no devuelva `null/undefined`: o devuelve el producto, o tira error. Eso simplifica el Controller, que solo maneja el happy path o delega a `manejarError`. Devolver null obligaría al Controller a chequear y armar el 404 manualmente.

**7. ¿Qué hace `crearVarios` si uno de los productos de la lista es inválido?**

Tira error y no guarda ninguno. El método valida e instancia con `map` antes de guardar; si alguna validación falla, el `map` lanza error y se interrumpe el flujo antes de llegar a `guardarTodos`. Es una semántica de "todo o nada" — aunque sin transacción real, ya que estamos en memoria; con base de datos real se usaría una transacción para garantizar atomicidad.

**8. Explicá con tus palabras por qué hay validaciones en Service y en Domain que parecen duplicadas.**

Es defensa en profundidad. El Service valida antes de instanciar para fallar rápido y dar mensajes claros en el contexto del caso de uso. El Domain valida en el constructor como última línea: garantiza que ninguna entidad pueda existir en estado inválido, aunque alguien instancie la clase saltándose el Service (por ejemplo en un test, un script, otro servicio). La duplicación parcial es el costo de tener garantías en ambas capas.

**9. Si tuvieras que armar un `UsuarioService` para la entrega 2, ¿qué métodos tendría? ¿Qué validaciones harías?**

Métodos típicos: `crear(datos)`, `obtenerPorId(id)`, `obtenerTodos({...})`, `actualizar(id, datos)`, `eliminar(id)`, posiblemente `autenticar(email, password)`. Validaciones: forma de los datos (tipos, campos obligatorios), reglas de negocio (email único, formato de email válido, edad mínima), y validaciones que dependen del flujo (al cambiar la contraseña, validar que la actual sea correcta).

**10. ¿Qué diferencia semántica hay entre `BadRequestError` y `UnprocessableEntityError`?**

`BadRequestError` indica que la request está mal formada — el sistema no puede ni siquiera intentar procesarla. `UnprocessableEntityError` indica que la request está bien formada (sintaxis correcta, campos presentes, tipos válidos) pero el contenido viola una regla de negocio (por ejemplo, precio negativo). El primero es un problema de forma; el segundo, de contenido.

---

## B.5 — Punto 5: La capa Repository

**1. ¿Qué ventaja tiene usar un diccionario en vez de un array?**

Los ids son estables: borrar un producto no afecta los ids de los demás. Con un array y `splice`, los índices se corren al borrar, rompiendo el contrato de que un id identifica al mismo objeto siempre. Además, el acceso por id en un diccionario es directo (`productos[id]`), sin tener que recorrer el array.

**2. Explicá qué hace `producto.id ?? this.nextId++` paso por paso.**

El operador `??` (nullish coalescing) evalúa la izquierda: si `producto.id` es `null` o `undefined`, usa el lado derecho (`this.nextId++`); si tiene valor, lo usa. El `++` es post-incremento: devuelve el valor actual de `nextId` y luego lo incrementa. En un producto nuevo (sin id), se asigna el `nextId` actual y el contador avanza. En un update (producto con id), se mantiene el id existente.

**3. ¿Por qué `obtenerPorId` devuelve null y no tira error?**

Porque el Repository es bajo nivel y reporta datos: `null` significa "no existe" como dato, no como error. Esa semántica permite que el Repository sea usable en contextos donde "no existir" es válido (por ejemplo, chequear si algo está antes de crearlo). El Service, que tiene contexto del caso de uso, decide si "no existir" es un error y tira `NotFoundError`.

**4. Si vienen 20 productos y el filtro `categoria=Bebidas` deja 7, y el límite por página es 5, ¿qué devuelve `obtenerPaginados` para la página 2?**

Después de filtrar quedan 7 productos. Para la página 2: inicio = (2-1)*5 = 5, fin = 5+5 = 10. `slice(5, 10)` sobre 7 elementos devuelve los productos en posiciones 5 y 6 (los últimos 2). El método devuelve `{ productos: [esos 2], totalProductos: 7 }`.

**5. ¿Cuál es la fórmula del `inicio` (offset)?**

`inicio = (numeroPagina - 1) * limitePorPagina`. Para página 1 con límite 10: inicio = 0. Para página 3 con límite 5: inicio = 10. El offset representa cuántos elementos se "saltan" antes de empezar a tomar la porción de la página actual.

**6. ¿Por qué `obtenerPaginados` devuelve `totalProductos` si ya tenemos la lista en `productos`?**

Porque `productos` es solo la página actual (después del slice), no el total. El cliente necesita saber cuántos productos hay en total (con los filtros aplicados) para calcular cuántas páginas existen, mostrar contadores, o decidir si hay más páginas. El total no se puede inferir mirando solo la página.

**7. Si migrás de memoria a MongoDB, ¿qué capa cambia? ¿Y qué capas NO cambian?**

Cambia solo el Repository: la implementación interna pasa de manipular un diccionario y un contador a hacer queries con Mongoose (`Model.find().skip().limit()`). No cambian Controller, Service ni Domain, porque siguen llamando a la misma interfaz pública del Repository.

**8. ¿Qué validaciones hace el Repository y por qué son distintas de las del Service?**

El Repository hace validaciones defensivas mínimas: que el producto sea instancia de `Producto`, que el id sea un entero positivo, que el nombre sea string no vacío. No valida reglas de negocio (precio positivo, longitud mínima de nombre) porque eso es responsabilidad del Service y el Domain. Sus validaciones protegen la integridad del almacenamiento, no las reglas del negocio.

**9. Si el nombre viene con espacios (`"  Cocacola  "`), ¿qué hace `obtenerPorNombre` al compararlo?**

Lo normaliza haciendo `trim().toLowerCase()`, y compara también el nombre de cada producto con la misma normalización. Así `"  Cocacola  "`, `"COCACOLA"` y `"cocacola"` se consideran el mismo nombre. Esto evita falsos negativos en la búsqueda y hace que la validación de unicidad sea consistente.

**10. En `actualizar` del Service, ¿cómo sabe el Repository que tiene que pisar un producto existente en vez de crear uno nuevo?**

Porque el Service le pasa una instancia de `Producto` con el `id` del existente ya asignado. El método `guardar` del Repository hace `id = producto.id ?? this.nextId++`: si el producto ya tiene id, usa ese; si no, genera uno nuevo. Cuando el id ya está, `this.productos[id] = producto` pisa el existente en el diccionario.

---

## B.6 — Punto 6: La capa Domain

**1. ¿Qué hace que una entidad del Domain sea "autocontenida y validada"?**

Que tiene toda la información y los métodos para garantizar su integridad sin depender de contexto externo. Sus reglas básicas viven en el constructor; al instanciarla, las validaciones se ejecutan, y si fallan el objeto no se crea. Así, cualquier instancia de la clase cumple las reglas mínimas del modelo, sin importar quién la crea.

**2. ¿Por qué el constructor valida antes de asignar los atributos?**

Porque si alguna validación falla, no debe quedar un objeto a medio armar. Validar primero garantiza que o se construye una instancia válida, o se tira error. Si se asignaran atributos antes de validar, una validación tardía podría dejar un objeto inconsistente accesible aunque después se tire error.

**3. ¿Qué sucede si las validaciones del Domain fallan? ¿Se crea el objeto?**

No. La validación tira error (típicamente `UnprocessableEntityError`), lo que interrumpe el constructor. El `new` nunca llega a devolver una instancia. El error se propaga al caller (típicamente el Service), que lo deja subir hasta el Controller.

**4. Explicá cómo `precioFinal()` usa los descuentos. ¿Qué pasaría si un descuento devuelve `NaN`?**

Calcula el precio base (`precio * cantidad`) y aplica los descuentos uno por uno con `reduce`, restando cada `valorDescontado(producto)` del subtotal acumulado. Antes de restar, valida que el valor del descuento sea finito y no negativo; si es `NaN` o negativo, tira `UnprocessableEntityError`. Al final aplica `Math.max(0, precioFinal)` para que el resultado nunca sea negativo aunque los descuentos superen al precio.

**5. ¿Por qué las validaciones del Domain son más laxas que las del Service?**

Porque el Domain valida las reglas **esenciales** del modelo (nombre debe ser string no vacío para que la entidad tenga sentido), mientras que el Service valida las **políticas** del negocio actual (nombre con al menos 3 caracteres). Las políticas pueden cambiar sin que cambie el concepto fundamental de la entidad. Si mañana se cambia "mínimo 3 caracteres" a "mínimo 5", solo se modifica el Service.

**6. ¿Qué es el polimorfismo? ¿Cómo se aplica a los descuentos?**

Polimorfismo es la capacidad de distintas clases de responder al mismo mensaje (método) de manera diferente. En los descuentos, todas las clases (`DescuentoFijo`, `DescuentoPorcentual`, `DescuentoPorCantidad`) implementan `valorDescontado(producto)`, pero cada una calcula el valor de forma distinta. El `Producto` puede tratarlos uniformemente porque sabe que todos responden al mismo mensaje.

**7. ¿Qué es "duck typing" y cómo se usa en `agregarDescuento`?**

Duck typing es el principio "si camina como pato y hace cuac como pato, es un pato": se chequea que un objeto tenga las capacidades necesarias en vez de chequear su tipo concreto. En `agregarDescuento` se valida `typeof nuevoDescuento.valorDescontado === "function"` en lugar de `instanceof Descuento`. Esto permite agregar nuevos tipos de descuento sin necesidad de heredar de una clase base.

**8. Nombrá los dos bugs de `DescuentoPorCantidad`. Arreglá cada uno con una línea de código.**

Bug 1: usa `cantidad` sin prefijo en lugar de `producto.cantidad` — tira `ReferenceError`. Arreglo: cambiar `cantidad / this.cantidadComprada` por `producto.cantidad / this.cantidadComprada`. Bug 2: el método devuelve lo que el cliente paga en vez de lo que se descuenta — incoherente con el nombre `valorDescontado` y con el `reduce` de `precioFinal` que resta. Arreglo: calcular `unidadesGratis = producto.cantidad - unidadesPagadas` y devolver `unidadesGratis * producto.precio`.

**9. ¿Por qué el Domain no importa Express, bases de datos ni el Repository?**

Para ser independiente de la infraestructura. El Domain modela el negocio: una entidad `Producto` significa lo mismo en una API REST, en una CLI, en un script de migración o en un test unitario. Si dependiera de Express o de una DB, no se podría reutilizar fuera de ese contexto, y un cambio de framework o de DB rompería el modelo.

**10. Si querés agregar un `DescuentoDobleJueves` (doble descuento los jueves), ¿dónde lo implementás? ¿Qué tiene que cumplir para funcionar con `Producto`?**

Lo implementás en `domain/Descuento.js` como una clase nueva, sin heredar de nada. Solo tiene que cumplir el contrato implícito: tener un método `valorDescontado(producto)` que devuelva un número finito no negativo. Por duck typing, el `Producto` lo aceptará y lo usará igual que a los demás.

---

## B.7 — Punto 7: Errores + flujo end-to-end

### Conceptuales

**1. Nombrá las 4 capas y la responsabilidad de cada una en una frase.**

Controller: traduce HTTP a llamadas al Service y errores a status codes. Service: orquesta los casos de uso y valida reglas de negocio. Repository: encapsula el acceso al medio persistente. Domain: define las entidades del negocio y sus reglas propias.

**2. ¿Qué personaje de la analogía del café corresponde a cada capa?**

Mesero → Controller. Barista → Service. Mozos → Repository. Ingredientes → Domain.

**3. ¿Qué significa "bajo acoplamiento y alta cohesión"?**

Bajo acoplamiento: cada capa depende solo de la inferior inmediata, sin dependencias cruzadas. Alta cohesión: cada capa tiene un único propósito y todo lo que vive adentro está relacionado con ese propósito.

**4. ¿Por qué las capas superiores no deben saltear niveles?**

Porque rompe el modelo: genera acoplamiento cruzado, duplica responsabilidades (el Controller termina haciendo lo del Service), y se saltea las validaciones que la capa intermedia haría. Hace al sistema impredecible y frágil.

**5. ¿Por qué las entidades no deben orquestar casos de uso?**

Porque orquestar implica conocer flujos que involucran a varias entidades y a infraestructura (validaciones, persistencia). Las entidades deben enfocarse en su comportamiento propio. La orquestación es responsabilidad del Service.

### Estructurales

**6. ¿Qué responsabilidad tiene `server.js` y qué tiene `app.js`?**

`server.js` arranca el servidor (`app.listen()`). `app.js` configura la app Express (middleware, router) y la exporta. La separación permite testear la app sin levantarla.

**7. ¿Para qué sirve `express.Router()` y cómo se usa en este proyecto?**

`express.Router()` crea un router separado de `app`, que es como una mini-tabla de rutas sin puerto. En el proyecto se usan dos: el router maestro (`router.js`), que monta los recursos bajo sus prefijos, y el router de productos (`productoRoutes.js`), que define las rutas específicas del recurso. Se "montan" con `.use(prefijo, router)`.

**8. ¿Qué diferencia hay entre el router maestro y `productoRoutes.js`?**

El router maestro orquesta el montaje de los routers de cada recurso bajo sus prefijos (`/productos`, futuros `/usuarios`, etc.). `productoRoutes.js` es el router de un recurso específico, que define qué método del Controller se ejecuta para cada combinación de path y verbo HTTP dentro de `/productos`.

### Del Controller

**9. ¿Cuáles son las responsabilidades del Controller? ¿Cuáles NO?**

Sí: leer la request, validaciones superficiales (forma, tipos), delegar al Service, armar la response, mapear errores a HTTP. No: lógica de negocio, acceso a datos, reglas propias de las entidades.

**10. Explicá qué hace `constructor({ productoService = new ProductoService() } = {})`.**

Recibe un objeto opcional con un Service. Si no se pasa, el `= {}` aplica un objeto vacío como default; al destructurar, `productoService` no aparece y cae al default `new ProductoService()`. Si se pasa explícitamente, usa ese. Permite uso normal sin configurar y reemplazo desde afuera para testeo.

**11. ¿Por qué `extraerPaginacion` va en el Controller y no en el Service?**

Porque parsear query strings depende de HTTP. El Controller traduce datos de transporte a parámetros del Service, que espera valores ya parseados. Si el Service tuviera que parsear, conocería detalles del protocolo.

**12. ¿Cuál es el patrón canónico de un método de endpoint (los 4 pasos)?**

(1) Extraer y validar la request con auxiliares; (2) delegar al Service llamando al método correspondiente; (3) armar la response con status code y body; (4) si algo lanzó error, cacharlo en el `try/catch` y mapear a HTTP con `manejarError`.

### Del Service

**13. ¿Qué significa "orquestar casos de uso"?**

Coordinar la secuencia de pasos de una operación de negocio: validar, llamar al Repository para datos, instanciar entidades del Domain, persistir resultados, manejar errores. El Service decide qué se hace, en qué orden, y qué se devuelve.

**14. ¿Por qué en clase 4 se abandonó Zod por validaciones a mano? ¿Cuál es mejor?**

Para no sumar dependencia, controlar mensajes de error finos, y distinguir entre `BadRequestError` y `UnprocessableEntityError` con semántica propia. Ninguna es mejor en abstracto: Zod es más compacto y declarativo; las validaciones a mano dan más control y se integran con la jerarquía de errores. La cátedra eligió a mano por enfoque pedagógico y para no agregar otra biblioteca.

**15. ¿Para qué sirve el parámetro `idActual` en `validarNombreDisponible`?**

Para que en una operación de actualización, el producto existente con el id del que se está actualizando no sea considerado duplicado de sí mismo. La validación solo lanza error si el producto encontrado tiene un id distinto a `idActual`.

**16. Si una validación está en Service y también en Domain, ¿está mal?**

No. Es defensa en profundidad: el Service valida antes para fail-fast con mensajes específicos del caso de uso; el Domain valida en el constructor para garantizar que ninguna entidad exista en estado inválido aunque alguien instancie sin pasar por el Service. La duplicación parcial es el costo de tener garantías en ambas capas.

### Del Repository

**17. ¿Qué ventaja tiene usar un diccionario con `nextId` en vez de un array?**

Los ids son estables: borrar un elemento no afecta los ids de los demás. Con un array, `splice` corre los índices, rompiendo el contrato de identificación. Además, el acceso por id es directo (`productos[id]`), sin iteración.

**18. Explicá `producto.id ?? this.nextId++`.**

Si `producto.id` es `null` o `undefined`, usa `this.nextId` (post-incremento: devuelve el valor actual y luego incrementa). Si tiene valor, lo usa. Permite que `guardar` sirva tanto para crear (sin id) como para actualizar (con id existente).

**19. ¿Por qué la paginación se implementa en el Repository?**

Porque la paginación es una operación del medio persistente. En memoria se hace con `slice`; en MongoDB se hace con `.skip().limit()`; en SQL con `LIMIT/OFFSET`. Implementándola en el Repository, la interfaz del Service queda estable: al migrar de medio, solo cambia la implementación interna del Repository.

**20. ¿Cuál es la fórmula del offset (inicio) en paginación?**

`inicio = (numeroPagina - 1) * limitePorPagina`. Es cuántos elementos se saltan antes de empezar a tomar la página actual.

### Del Domain

**21. ¿Qué significa que una entidad sea "autocontenida y validada"?**

Que tiene toda la información y los métodos para garantizar su integridad sin depender de contexto externo, y que sus reglas básicas se aplican en el constructor: cualquier instancia que exista cumple las reglas del modelo.

**22. ¿Cuándo se disparan las validaciones del Domain?**

En el constructor, al instanciar la clase con `new`. Si las validaciones fallan, se tira error y la instancia nunca se crea.

**23. ¿Cómo se aplica polimorfismo en la familia de Descuentos?**

Las clases `DescuentoFijo`, `DescuentoPorcentual` y `DescuentoPorCantidad` implementan el mismo método `valorDescontado(producto)` con cálculos distintos. El `Producto` los trata uniformemente: itera la lista de descuentos y llama a `valorDescontado` sin saber el tipo concreto.

**24. ¿Cuáles son los dos bugs de `DescuentoPorCantidad`?**

Bug 1: usa `cantidad` sin prefijo en lugar de `producto.cantidad`; tira `ReferenceError` al ejecutarse. Bug 2: devuelve `unidadesPagadas * producto.precio` (lo que se paga) cuando debería devolver `(producto.cantidad - unidadesPagadas) * producto.precio` (lo que se descuenta).

### De errores + flujo

**25. Nombrá las 4 subclases de `AppError` y a qué código HTTP se mapea cada una.**

`BadRequestError` → 400. `NotFoundError` → 404. `ConflictError` → 409. `UnprocessableEntityError` → 422. Cualquier otro `AppError` cae a 422 como fallback; cualquier error que no sea `AppError` cae a 500.

**26. ¿Qué hace `AppError` que `Error` no hace?**

Agrega una propiedad `timestamp` con el momento en que se creó el error (`new Date().toISOString()`). El `Error` nativo no incluye timestamp. Esa propiedad se incluye en la response para logs, debugging y auditoría.

**27. Si un `ConflictError` se tira en el Service, ¿quién lo cacha y a qué HTTP se traduce?**

Lo cacha el `try/catch` del método del Controller donde el Service fue llamado. El Controller delega a `manejarError`, que con `instanceof ConflictError` lo mapea a `res.status(409).json({...})`.

**28. ¿Dónde se detecta un `?page=0` y con qué código responde?**

En el Controller: `extraerPaginacion` parsea el valor, `validarEnteroPositivo` detecta que `0` no cumple (`numero <= 0`) y tira `BadRequestError`. El `catch` del Controller lo mapea a HTTP 400.

**29. ¿Dónde se detecta un nombre duplicado y con qué código responde?**

En el Service: `validarNombreDisponible` consulta al Repository, detecta que existe un producto con ese nombre y tira `ConflictError`. El error se propaga al Controller, que lo mapea a HTTP 409.

**30. ¿Cuál es la única capa que conoce HTTP?**

El Controller. Es la única capa que toca `req`, `res`, status codes, y mapea errores semánticos del sistema a códigos HTTP. Service, Repository y Domain no saben que existe HTTP.

---

**FIN DEL COMPLEMENTO — RECORRIDO CAPAS SEMANA 4 PRÁCTICA**
