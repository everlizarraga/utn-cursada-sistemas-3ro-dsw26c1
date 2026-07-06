# Complemento — Semana 4 Práctica

> **Sobre este documento:** Complemento oficial del apunte maestro de la semana 4 práctica (arquitectura por capas). Tiene dos partes:
>
> - **Parte A — Aclaraciones destiladas:** las tres aclaraciones que surgieron durante el chat al revisar el material (dotenv, routers, dependencia), en versión ultra-comprimida. Las versiones extendidas y desarrolladas están en `complemento-recorrido-capas-semana4-practica.md` (Parte A), que se generó durante la revisión del recorrido. Acá quedan resumidas para que este archivo se pare por sí solo.
> - **Parte B — Respuestas a los checkpoints del apunte maestro:** las 10 preguntas de la Parte 1 más las 18 preguntas de la Parte 2, todas en formato examen.

---

# PARTE A — ACLARACIONES DESTILADAS (versión comprimida)

> Las versiones extendidas, con todos los matices y ejemplos completos, están en el complemento del recorrido. Estas son las versiones ultra-breves para tener "el qué" disponible directo desde este archivo.

---

## A.1 — `process.env` y `dotenv`

**`process` es un objeto global de Node.js** que existe en cualquier archivo de tu código por el solo hecho de correr bajo Node. Su propiedad `process.env` contiene **las variables de entorno del proceso actual**, que son una copia aislada de las variables del sistema operativo. Modificar `process.env` no afecta al SO y viceversa.

**`dotenv`** es una librería que no se instancia ni tiene métodos encadenables. Su uso se reduce a una función: `dotenv.config()` lee un archivo `.env` desde el **directorio de trabajo actual** (`process.cwd()`, es decir, desde donde se ejecutó `node`) y carga sus variables en `process.env`. Las variables existen solo durante la ejecución del proceso; no persisten en el SO.

**Por qué el repo lo tiene en `app.js`:** porque cuando `server.js` hace `import app from "./app.js"`, Node ejecuta todo `app.js` primero, lo que incluye la llamada a `dotenv.config()`. Para cuando `server.js` lee `process.env.PORT`, las variables ya están cargadas. Funciona, pero es frágil: depende del orden implícito de imports. El patrón más robusto sería llamar `dotenv.config()` como primera línea del entry point.

> **Para el parcial, si te preguntan:**
> *¿Qué es `process.env` y de dónde viene?*
> Es un objeto global de Node.js que contiene las variables de entorno del proceso actual. Cuando el SO arranca un programa, le entrega una copia de sus variables; Node las expone a través de `process.env`. Son strings, aisladas por proceso, y modificarlas no afecta al SO.

---

## A.2 — Routers en Express

**Un router** es algo que recibe requests y decide qué función ejecutar. En Express, `app` ya es un router (con extras), pero `express.Router()` te crea **un router suelto, separado de `app`**, con los mismos métodos (`.get`, `.post`, `.use`, etc.) pero sin escuchar en ningún puerto. Es una mini-tabla de rutas que tiene que ser "montada" para que reciba requests.

**Montar** significa conectar un router a otro (o a `app`) bajo un prefijo de URL: `algoMayor.use('/prefijo', routerMenor)`. Después del montaje, las rutas del menor quedan accesibles con el prefijo antepuesto. El router montado **no sabe** que tiene un prefijo encima — adentro suyo sus rutas siguen siendo relativas.

**En el MegaSuper hay dos niveles** de routers en cascada:

```
app.use(router)                               ← app monta el maestro sin prefijo
  router.use('/productos', productoRouter)    ← maestro monta productos bajo /productos
    productoRouter.route('/:id').get(...)     ← productoRouter define /:id relativo
```

URL final: `/productos/:id` (la concatenación la hace Express al rutear).

**Dos variables llamadas `router`:** son dos routers distintos en dos archivos distintos. El nombre es local a cada archivo, igual que cualquier variable en un scope.

**`router.route('/path')`** no es un método especial: es sintaxis compacta para encadenar verbos del mismo path. Equivale a llamadas individuales.

> **Para el parcial, si te preguntan:**
> *¿Para qué sirve `express.Router()` y qué significa montar un router?*
> Crea un router separado de `app`, que funciona como mini-tabla de rutas sin puerto. Se monta con `.use('/prefijo', router)` en `app` o en otro router; las rutas del montado quedan accesibles con el prefijo antepuesto. Permite organizar las rutas por recurso en archivos separados y escalar sin tocar `app`.

---

## A.3 — "Dependencia" vs "Inyección de dependencias"

**Dependencia** es la **relación de necesidad** entre dos componentes: si A llama a métodos de B para hacer su trabajo, A depende de B y B es una dependencia de A. La dependencia existe siempre que haya uso, independientemente de cómo se obtenga la referencia.

**Inyección de dependencias** es una **forma específica de manejar** esas dependencias: el objeto no las crea internamente sino que **las recibe desde afuera** (típicamente por constructor o argumento). El default razonable (`= new ProductoService()`) permite uso normal sin configurar y reemplazo desde afuera para testeo.

La inyección **no elimina** la dependencia: A sigue dependiendo de B. Lo que cambia es que A no está casado con una clase concreta — acepta cualquier objeto que cumpla la interfaz esperada. Eso reduce acoplamiento y facilita testeo (inyectando mocks).

En el MegaSuper, las flechas hacia abajo del diagrama de capas (Controller → Service → Repository/Domain) **son dependencias**. La arquitectura por capas es literalmente un diseño que ordena cómo fluyen.

> **Para el parcial, si te preguntan:**
> *¿Cuál es la diferencia entre tener una dependencia y aplicar inyección de dependencias?*
> Tener una dependencia es la relación: A necesita a B. La inyección de dependencias es un patrón específico para manejar esa relación, donde el objeto recibe sus dependencias desde afuera en vez de crearlas internamente. La inyección no elimina la dependencia, pero permite reemplazarla, reduciendo el acoplamiento y facilitando el testeo.

---

# PARTE B — RESPUESTAS A LOS CHECKPOINTS DEL APUNTE MAESTRO

---

## B.1 — Checkpoint Parte 1: Conceptos

**1. ¿Qué significa que las entidades no deben orquestar casos de uso? Dá un ejemplo donde se viole esa regla y cómo se corrige.**

Significa que las entidades del Domain modelan conceptos del negocio con sus reglas propias, pero no son responsables de coordinar flujos que involucran a múltiples actores. Ejemplo de violación: `class Huesped { crearReserva(alojamiento, fechas) { ... } }`. Se corrige sacando la orquestación a un Service: `class ReservaService { crearReserva(huesped, alojamiento, fechas) { ... } }`, y dejando en `Huesped` solo lo que es propio de un huésped.

**2. ¿Cuál es la regla de oro de la arquitectura por capas?**

Las capas superiores usan servicios de las inferiores, pero nunca al revés ni saltando niveles. Toda decisión de diseño de esta arquitectura es consecuencia de esta regla.

**3. Mencioná las 4 capas y la responsabilidad de cada una en una frase.**

Controller: traduce HTTP a llamadas al sistema y errores a status codes. Service: orquesta casos de uso y valida reglas de negocio. Repository: encapsula el acceso al medio persistente. Domain: define las entidades del negocio con sus reglas propias.

**4. ¿Qué personaje de la analogía del café corresponde a cada capa? ¿Por qué el mesero no entra al almacén?**

Mesero → Controller, Barista → Service, Mozos → Repository, Ingredientes → Domain. El mesero no entra al almacén porque las capas tienen una jerarquía estricta de comunicación: si el cliente pregunta por algo del almacén, el mesero le pregunta al barista, el barista al mozo, el mozo va y vuelve. Saltarse al barista significaría asumir su responsabilidad de orquestar el pedido.

**5. ¿Por qué hay un Controller, un Service y un Repository por cada recurso, en lugar de uno solo?**

Porque cada recurso de negocio tiene sus propias reglas, validaciones y operaciones específicas. Un solo Service para todo el sistema concentraría lógica heterogénea y violaría alta cohesión. Cada recurso tiene su propio "set de capas" que comparte la estructura del patrón pero con lógica distinta.

**6. ¿Qué es el bajo acoplamiento y la alta cohesión? ¿Cómo los logra esta arquitectura?**

Bajo acoplamiento: cada capa depende solo de la inferior inmediata, sin dependencias cruzadas. Alta cohesión: cada capa tiene un propósito único y todo lo que vive adentro está relacionado con ese propósito. La arquitectura los logra dándole a cada capa una responsabilidad única y forzando que las dependencias fluyan en una sola dirección.

**7. ¿Qué cualidades de diseño aporta separar en capas? Mencioná al menos cuatro.**

Bajo acoplamiento, alta cohesión, simplicidad (KISS/YAGNI/DRY: responsabilidades claras evitan duplicación), robustez (entidades autocontenidas, defensa en profundidad), y flexibilidad (se puede cambiar la base de datos o el framework con impacto local, y agregar características sin tocar el resto).

**8. ¿Qué problema resuelve la paginación? ¿Cuál es la fórmula del offset?**

Resuelve el problema de APIs con grandes volúmenes de datos: enviar todo en una sola consulta es lento, consume ancho de banda y degrada la experiencia. La paginación divide los datos en porciones limitadas (páginas) que se piden de a una. Fórmula del offset: `offset = (page - 1) * limit`. Es cuántos elementos se saltan antes de empezar a tomar la página actual.

**9. ¿En qué capa se implementa la paginación y por qué?**

En el Repository. Porque la paginación es una operación de acceso a datos: en bases de datos reales (Mongoose, SQL) se delega al motor con `.skip().limit()` o `LIMIT/OFFSET`. Implementándola en el Repository, la interfaz pública del Service queda estable: al migrar de memoria a una DB, solo cambia la implementación interna del Repository sin afectar al resto del sistema.

**10. Si migrás de memoria a MongoDB, ¿qué capas cambian y cuáles no?**

Cambia solo el Repository: la implementación interna pasa de manipular un diccionario y un contador a hacer queries con Mongoose. No cambian Controller, Service ni Domain, porque siguen llamando a la misma interfaz pública del Repository (`guardar`, `obtenerPorId`, etc.). Esa estabilidad de interfaz es justamente lo que la arquitectura por capas protege.

---

## B.2 — Checkpoint Parte 2: Implementación

**1. ¿Qué responsabilidad tiene `server.js` y qué tiene `app.js`? ¿Por qué se separan?**

`server.js` arranca el servidor: lee el puerto, llama a `app.listen()`. `app.js` crea y configura la app Express (middleware, router) y la exporta sin arrancarla. Se separan para poder testear la app sin levantar un servidor real: herramientas como `supertest` importan la app configurada y simulan requests sin abrir un puerto.

**2. ¿Qué es un router en Express? ¿Qué significa "montar" un router?**

Un router (`express.Router()`) es un objeto que funciona como mini-tabla de rutas: tiene los mismos métodos que `app` pero no escucha en ningún puerto. Montar significa conectar un router a `app` o a otro router bajo un prefijo de URL usando `.use('/prefijo', router)`. Después del montaje, las rutas del router montado quedan accesibles con el prefijo antepuesto; el router montado no sabe que tiene un prefijo encima.

**3. Explicá la inyección de dependencias del constructor del Controller. ¿Qué ventaja aporta el default?**

El constructor `constructor({ productoService = new ProductoService() } = {})` recibe un objeto opcional con un `productoService`. Si no se pasa nada, el `= {}` aplica un objeto vacío como default; al destructurar, `productoService` no aparece y cae al default `new ProductoService()`. La ventaja del default es que permite uso normal sin configurar (en producción) y reemplazo explícito desde afuera (en tests con mocks), sin modificar el código del Controller.

**4. ¿Cuál es el patrón canónico de un método de endpoint (los 4 pasos)?**

(1) Extraer y validar la request usando auxiliares; (2) delegar al Service llamando al método correspondiente; (3) armar la response con `res.status(...).json({status, data})`; (4) si algo lanzó error, cacharlo en el `try/catch` y delegar a `manejarError` para mapear a HTTP.

**5. ¿Por qué los auxiliares `extraerPaginacion` y `extraerFiltros` viven en el Controller y no en el Service?**

Porque parsear query strings depende de HTTP. El Controller traduce datos del transporte a parámetros del Service, que espera valores ya parseados (número, no string). Si el Service tuviera que parsear, conocería detalles del protocolo y perdería independencia.

**6. ¿Qué cambió respecto a clase 3 sobre cómo validar los datos? ¿Por qué?**

En clase 3 se validaba con Zod (`schema.safeParse(body)`). En clase 4 las validaciones se hacen a mano con funciones que tiran errores personalizados de la jerarquía `AppError`. El cambio no es porque Zod esté mal, sino para permitir distinguir entre `BadRequestError` (forma mala → 400) y `UnprocessableEntityError` (regla violada → 422), integrarse con el sistema de errores, y no sumar dependencia.

**7. ¿Para qué sirve el parámetro `idActual` en `validarNombreDisponible`?**

Para no acusar al propio producto de duplicado al actualizarlo. Cuando se actualiza el producto con id=5, el método busca el nombre en el Repository y, si encuentra uno, compara su id contra `idActual`: si son iguales, es el mismo producto y no hay conflicto. Solo se tira `ConflictError` si el id encontrado es distinto.

**8. Si una validación está en Service y también en Domain, ¿está mal? Justificá.**

No, es defensa en profundidad. El Service valida antes de instanciar para fail-fast con mensajes específicos del caso de uso y aplicar políticas de negocio actuales. El Domain valida en el constructor para garantizar que ninguna entidad exista en estado inválido, aunque alguien instancie sin pasar por el Service (test, script, otro contexto). La duplicación parcial es el costo de tener garantías en ambas capas.

**9. ¿Qué ventaja tiene un diccionario con `nextId` sobre un array con índices?**

Los ids son estables: borrar un elemento no afecta los ids de los demás. Con un array, `splice` corre los índices al borrar, rompiendo el contrato de identificación. Además, el acceso por id en un diccionario es directo (`productos[id]`) sin iteración.

**10. ¿Por qué `obtenerPorId` del Repository devuelve `null` y no tira error?**

Porque el Repository es bajo nivel y reporta datos: `null` significa "no existe" como dato, no como error. Esa semántica permite que el Repository sea usable en contextos donde no encontrar algo es válido (chequear antes de crear). El Service, que tiene contexto del caso de uso, decide si "no existir" es un error y tira `NotFoundError`.

**11. Explicá `producto.id ?? this.nextId++` paso por paso.**

El operador `??` (nullish coalescing) evalúa la izquierda: si `producto.id` es `null` o `undefined`, usa el lado derecho (`this.nextId++`); si tiene valor, lo usa. El `++` es post-incremento: devuelve el valor actual de `nextId` y luego incrementa. En un producto nuevo (sin id), se asigna el `nextId` actual y el contador avanza. En un update (producto con id existente), se mantiene el id y `nextId` no cambia.

**12. ¿Qué significa que una entidad del Domain sea "autocontenida y validada"?**

Que tiene toda la información y los métodos para garantizar su integridad sin depender de contexto externo. Sus reglas básicas se aplican en el constructor: si los datos no cumplen, el constructor tira error y la instancia no se crea. Cualquier instancia que existe cumple las reglas básicas del modelo.

**13. ¿Cómo se aplica polimorfismo en la familia de Descuentos? ¿Qué es duck typing?**

Las clases `DescuentoFijo`, `DescuentoPorcentual` y `DescuentoPorCantidad` implementan el mismo método `valorDescontado(producto)` con cálculos distintos. El `Producto` los trata uniformemente: itera la lista de descuentos y llama a `valorDescontado` sin saber el tipo concreto. Duck typing es el principio "si tiene el método, sirve": en `agregarDescuento` se valida `typeof nuevoDescuento.valorDescontado === "function"` en lugar de `instanceof Descuento`, lo que permite agregar nuevos tipos sin heredar de una clase base.

**14. ¿Qué hace `AppError` que `Error` nativo no hace?**

Agrega una propiedad `timestamp` con el momento en que se creó el error (`new Date().toISOString()`). El `Error` nativo no incluye timestamp. Esa propiedad se incluye en la response de error para logs, debugging y auditoría, permitiendo al cliente reportar incidentes con una marca temporal precisa.

**15. Si un `ConflictError` se tira en el Service, ¿quién lo cacha y a qué HTTP se traduce?**

Lo cacha el `try/catch` del método del Controller donde el Service fue llamado. El Controller delega a `manejarError`, que con `instanceof ConflictError` lo mapea a `res.status(409).json({status: "fail", message, timestamp})`. Las capas inferiores no saben de HTTP — solo el Controller hace la traducción.

**16. ¿Cuál es la única capa que conoce HTTP?**

El Controller. Es la única capa que toca `req`, `res`, status codes, y mapea errores semánticos del sistema a códigos HTTP. Service, Repository y Domain no saben que existe HTTP — pueden usarse en otros contextos (CLI, scripts, tests) sin cambios.

**17. Si llega un POST con body `"hola"` (un string en vez de un objeto), ¿qué error tira, dónde se detecta, y con qué HTTP responde?**

Se detecta en el Controller, en el método `extraerYValidarBodyProducto`: el chequeo `typeof datosProducto !== "object" || Array.isArray(...)` falla y se tira `BadRequestError("El cuerpo de la request es inválido")`. El `catch` del Controller delega a `manejarError`, que lo mapea a HTTP 400 Bad Request.

**18. Si llega un POST con body válido pero con un nombre que ya existe, ¿qué error tira, dónde se detecta, y con qué HTTP responde?**

Se detecta en el Service, en `validarNombreDisponible`: el Repository devuelve un producto existente con ese nombre y, al comparar con `idActual = null`, la condición `existeProductoConMismoNombre` es verdadera, lo que tira `ConflictError("Ya existe un producto con el mismo nombre")`. El error se propaga hasta el `catch` del Controller, que lo mapea a HTTP 409 Conflict.

---

**FIN DEL COMPLEMENTO — SEMANA 4 PRÁCTICA**
