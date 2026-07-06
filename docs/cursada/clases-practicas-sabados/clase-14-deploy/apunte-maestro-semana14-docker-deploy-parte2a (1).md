# 🐳 Docker y Despliegue — Parte 2a: Dockerizar el backend

**Apunte maestro · Desarrollo de Software · UTN FRBA**

---

## 🧭 ¿Dónde estamos parados?

En la Parte 1 aprendiste qué es Docker y usaste imágenes que **otros** ya habían hecho (nginx, postgres). Levantaste contenedores, los inspeccionaste y los tiraste.

Ahora damos el salto: en vez de usar imágenes ajenas, vamos a **construir la imagen de tu propia aplicación**, el TP MegaSuper. Es decir, vamos a empaquetar *tu* código en un contenedor.

Esta Parte 2 se divide en dos archivos:
- **2a (este):** el backend. Es el más simple, ideal para entender cómo se escribe y se lee un Dockerfile de verdad.
- **2b (el siguiente):** el frontend. Trae dos conceptos más difíciles (build multi-etapa y cómo el frontend encuentra al backend en producción).

**Al terminar 2a vas a poder:** leer y entender el Dockerfile de un backend Node/Express línea por línea, saber qué es el `.dockerignore` y por qué importa, y construir la imagen de tu API en tu máquina.

---

## 1. 🔴 El panorama: por qué tu TP necesita DOS Dockerfiles

Antes de tocar código, entendamos la forma de tu aplicación. MegaSuper no es un solo programa: son **dos aplicaciones separadas** que trabajan juntas.

- **El backend (servidor / API):** un programa hecho con **Express** (un framework de Node.js). No tiene interfaz visual. Su trabajo es responder pedidos de datos: alguien le pide "dame la lista de productos" y él devuelve esos datos en formato **JSON** (texto estructurado que las máquinas entienden). Corre en el puerto 3000.
- **El frontend (cliente):** una aplicación hecha con **React**. Es lo que el usuario ve y toca en el navegador: la web con los productos, el carrito, etc. Cuando necesita datos, se los pide al backend.

Cómo se hablan:

```
   NAVEGADOR DEL USUARIO
   ┌─────────────────────┐
   │  Frontend (React)   │   "dame los productos"
   │  lo que se ve       │  ──────────────────────►  ┌──────────────────┐
   │                     │                            │ Backend (Express)│
   │                     │  ◄──────────────────────   │  la API          │
   └─────────────────────┘   responde con JSON        └──────────────────┘
                                                       puerto 3000
```

Como son **dos aplicaciones distintas, con necesidades distintas** (una necesita Node para correr; la otra necesita ser servida como una web), cada una lleva:
- su propio **Dockerfile** (su receta de construcción),
- que produce su propia **imagen**,
- que se levanta como su propio **contenedor**.

> **🧠 Idea clave.** No metemos todo en un solo contenedor gigante. La práctica correcta es **un contenedor por responsabilidad**: uno para la API, otro para la web. Se pueden desarrollar, actualizar y reiniciar por separado. Esto se llama arquitectura de contenedores desacoplados, y es una buena práctica central.

En este archivo (2a) nos ocupamos del backend. El frontend es todo el archivo 2b.

---

## 2. 🔴 Recordatorio: qué es un Dockerfile y cómo se lee

Vimos en la Parte 1 que un **Dockerfile** es un archivo de texto (se llama literalmente `Dockerfile`, sin extensión) con las **instrucciones para construir una imagen**.

Dos reglas para leerlo:

1. **Se lee de arriba hacia abajo.** Docker ejecuta las instrucciones en orden, una por una, como una receta.
2. **Cada instrucción crea una "capa" (layer).** Esto merece una explicación aparte porque es la razón de por qué las líneas están ordenadas como están.

### 2.1 🔴 Capas y caché (el concepto que explica todo el orden)

Cada instrucción del Dockerfile genera una **capa**: una especie de "foto" del estado de la imagen hasta ese punto. La imagen final es el apilado de todas las capas.

Lo importante: **Docker guarda las capas en una memoria caché**. Si construís la imagen de nuevo y una capa no cambió respecto de la vez anterior, Docker **reutiliza la capa cacheada** en vez de rehacerla. Pero apenas una capa cambia, esa capa y **todas las que vienen después** se tienen que rehacer.

> **🧠 Analogía.** Pensá en armar un mueble siguiendo pasos numerados. Si te equivocás y tenés que rehacer el paso 5, todos los pasos del 1 al 4 ya están hechos y no los tocás — pero el 5, 6, 7… los rehacés. Docker es igual: reutiliza todo lo de antes del cambio, rehace desde el cambio en adelante.

¿Por qué te importa esto? Porque instalar dependencias (`npm install`) es **lento**, y copiar tu código es **rápido**. Vos cambiás tu código todo el tiempo, pero tus dependencias casi nunca. Entonces, si ponés la instalación de dependencias **antes** de copiar el código, Docker puede cachear la capa pesada de las dependencias y no rehacerla cada vez que tocás una línea de tu código. Este truco de ordenar las instrucciones para aprovechar la caché lo vas a ver aplicado en un segundo.

Visto como una pila (cada instrucción es una capa, y se apilan de abajo hacia arriba). Imaginá que ya construiste la imagen una vez y ahora **solo cambiaste una línea de tu código**:

```
   INSTRUCCIÓN DEL DOCKERFILE          CAPA           ¿Qué pasa al reconstruir?
                                                        (si solo tocaste tu código)

   COPY server/ ./server/       ►  [ tu código ]  ◄──┐  🔁 SE REHACE
                                                      │     (la capa cambió)
  ─────────────────────────────────────────────────  │  ← acá está el cambio
   RUN npm ci --omit=dev        ►  [ dependencias]    │  ✅ CACHED (se reutiliza)
                                                      │
   COPY package*.json ./        ►  [ manifiestos ]    │  ✅ CACHED (se reutiliza)
                                                      │
   WORKDIR /app                 ►  [ workdir     ]    │  ✅ CACHED (se reutiliza)
                                                      │
   FROM node:20-alpine          ►  [ imagen base ]  ◄─┘  ✅ CACHED (se reutiliza)

                                   ▲                     ▲
                          la pila de capas         de la línea del cambio
                          = la imagen final        hacia ARRIBA se rehace;
                                                   hacia ABAJO se reutiliza
```

La lectura clave: como `COPY server/` (tu código) está **arriba** de `RUN npm ci` (las dependencias), tocar tu código **no** invalida la capa cara de las dependencias. Solo se rehace la capa liviana de tu código. Si estuviera al revés (código primero, dependencias después), cada cambio de código te obligaría a reinstalar todo — lento e innecesario. **Por eso el orden importa.**

---

## 3. 🔴 El Dockerfile del backend, línea por línea

Este es el archivo `Dockerfile` que está en la **raíz** de tu proyecto. Lo vemos completo y después lo desarmamos:

```dockerfile
# Imagen base: node:20-alpine
FROM node:20-alpine

# Directorio de trabajo dentro del contenedor
WORKDIR /app

# Copiar los manifiestos primero (para aprovechar la caché de capas)
COPY package*.json ./

# Instalar solo dependencias de producción
RUN npm ci --omit=dev

# Copiar únicamente el código del servidor
COPY server/ ./server/

# Informar el puerto que usa la app
EXPOSE 3000

# Comando que se ejecuta al arrancar el contenedor
CMD ["node", "./server/server.js"]
```

Ahora cada instrucción:

### `FROM node:20-alpine`

**`FROM` define la imagen base**: de qué punto de partida arranca tu imagen. Nunca partís de la nada; partís de una imagen que ya trae algo útil.

Acá partimos de `node:20-alpine`, una imagen oficial que ya trae **Node.js versión 20** instalado. Los dos puntos separan el nombre (`node`) de la etiqueta de versión (`20-alpine`).

**¿Qué es "alpine"?** Es una variante de la imagen basada en Alpine Linux, una distribución de Linux **minúscula** (unos pocos megabytes). Se usa muchísimo en Docker porque hace las imágenes mucho más chicas y livianas. Regla general: si existe la variante `alpine`, se prefiere.

### `WORKDIR /app`

**`WORKDIR` establece el directorio de trabajo** dentro del contenedor. Es como hacer `cd /app`: a partir de acá, todos los comandos se ejecutan parados en esa carpeta. Si `/app` no existe, la crea.

Es una convención muy común poner el código de la app en `/app` dentro del contenedor.

### `COPY package*.json ./`

**`COPY` copia archivos desde tu máquina hacia adentro de la imagen.** Toma dos argumentos: qué copiar (origen, en tu máquina) y a dónde (destino, dentro de la imagen).

- Origen: `package*.json` — el asterisco es un comodín, así que agarra tanto `package.json` como `package-lock.json`.
- Destino: `./` — la carpeta de trabajo actual (o sea `/app`, por el `WORKDIR` de arriba).

**¿Por qué copiamos solo estos dos archivos primero, y no todo el código?** Acá está el truco de la caché que explicamos en la sección 2.1. Estos archivos definen las dependencias. Los copiamos primero, para que la instalación (el paso lento que viene ahora) quede en una capa que Docker pueda cachear. Mientras vos no cambies las dependencias, esa capa se reutiliza aunque cambies tu código.

### `RUN npm ci --omit=dev`

**`RUN` ejecuta un comando durante la construcción de la imagen.** Lo que corra acá queda "horneado" dentro de la imagen. Acá corremos la instalación de dependencias.

Dos detalles del comando:

- **`npm ci`** en vez de `npm install`. `npm ci` (de *clean install*) instala exactamente las versiones que dice el `package-lock.json`, de forma más rápida y **reproducible**. Es la variante recomendada para entornos automatizados como este, justamente porque garantiza que siempre se instale lo mismo.
- **`--omit=dev`** significa "omití las dependencias de desarrollo". Un proyecto tiene dos tipos de dependencias: las de producción (las que la app necesita para funcionar) y las de desarrollo (herramientas que solo usás mientras programás, como los tests). En producción no necesitás las de desarrollo, así que las salteamos para que la imagen quede más chica y liviana.

### `COPY server/ ./server/`

Ahora sí copiamos el código, pero **solo la carpeta `server/`** (que es donde vive el backend). Esta es la parte que cambia seguido, por eso va **después** de la instalación: así, cuando editás tu código, Docker rehace solo desde acá y reutiliza la capa cacheada de las dependencias.

Fijate el detalle fino del orden, que es exactamente lo que anticipamos: manifiestos → instalar → código. Ese orden no es casualidad, es optimización de caché.

### `EXPOSE 3000`

**`EXPOSE` declara que la aplicación usa el puerto 3000.** Es principalmente **informativo/documentativo**: le avisa a quien lea el Dockerfile (y a algunas herramientas) que este contenedor escucha en el 3000. Por sí sola, esta línea **no abre ni publica** el puerto hacia afuera — eso se hace con el `-p` al correr el contenedor (¿te acordás del port mapping de la Parte 1?). Es una buena práctica ponerla igual, para dejar claro qué puerto usa la app.

### `CMD ["node", "./server/server.js"]`

**`CMD` define el comando que se ejecuta cuando el contenedor arranca.** Es el "punto de entrada", lo que le da vida al contenedor. Acá le decimos: "cuando arranques, corré `node ./server/server.js`", que es lo que levanta el servidor Express.

> **⚠️ Diferencia RUN vs CMD (fácil de confundir).** `RUN` se ejecuta **al construir la imagen** (una vez, y su resultado queda grabado). `CMD` se ejecuta **al arrancar el contenedor** (cada vez que lo levantás). `RUN npm ci` instala las dependencias durante el build; `CMD node ...` arranca la app cuando corrés el contenedor.

---

## 4. 🔴 El `.dockerignore`

Cuando hacés `COPY . .` (copiar todo) o incluso copias parciales, Docker necesita saber qué archivos **ignorar**. Para eso existe el archivo **`.dockerignore`**.

> **🧠 Si conocés `.gitignore`, es idéntico pero para Docker.** Así como `.gitignore` le dice a Git qué archivos no versionar, `.dockerignore` le dice a Docker qué archivos **no meter dentro de la imagen** al construirla.

Este es el `.dockerignore` de la raíz de tu proyecto (te muestro las partes que importan):

```dockerignore
# Dependencias — se instalan dentro del contenedor, no se copian
node_modules

# Control de versiones
.git
.gitignore

# Variables de entorno — NUNCA deben entrar a la imagen
.env
.env.*
server/.env

# Carpeta del cliente React — tiene su propio Dockerfile
client/

# Tests y Postman — no hacen falta en producción
tests/
postman/

# Documentación y artefactos de build
README.md
build/
```

¿Por qué importa cada grupo? Hay tres razones de peso:

1. **Tamaño.** `node_modules` puede pesar cientos de megabytes. No tiene sentido copiarla, porque las dependencias ya se instalan adentro con `npm ci`. Ignorarla hace la imagen mucho más liviana y el build más rápido.
2. **🔴 Seguridad.** Fijate la línea de los `.env`. Los archivos `.env` guardan **secretos** (contraseñas, claves de API). Si copiás un `.env` dentro de la imagen y esa imagen la subís a Docker Hub, **estarías publicando tus secretos al mundo**. Por eso se ignoran siempre. Esto es una regla de oro de seguridad.
3. **Limpieza.** Tests, documentación y la carpeta del cliente no hacen falta en la imagen del backend (el cliente tiene su propio Dockerfile). Menos cosas = imagen más limpia y chica.

> **📝 Para el parcial, si te preguntan: "¿Para qué sirve el `.dockerignore`?"**
> Sirve para excluir archivos y carpetas del contexto de construcción de la imagen. Se usa para reducir el tamaño de la imagen (ignorando `node_modules`, por ejemplo), acelerar el build, y sobre todo por seguridad: evita que archivos sensibles como los `.env` (que contienen secretos) terminen dentro de la imagen y se filtren.

---

## 5. 🟡 Dos detalles del código del servidor que conviene entender

No hace falta que sepas todo el backend de memoria, pero hay dos cositas del archivo `server.js` que se conectan directamente con Docker y con el despliegue.

### 5.1 El servidor escucha en `0.0.0.0`

En el código, el servidor arranca así:

```javascript
const host = '0.0.0.0'
app.listen(port, host, () => { ... })
```

Ese `0.0.0.0` es importante en contenedores. Significa *"escuchá pedidos que lleguen por cualquier interfaz de red"*.

> **⚠️ El error clásico.** Si en su lugar dijera `localhost` (o `127.0.0.1`), el servidor solo aceptaría pedidos que vengan de **adentro del mismo contenedor**, y sería **inalcanzable desde afuera**. Como el contenedor es una máquina aislada (¿te acordás?), "afuera" incluye a tu propia PC y al port mapping. Por eso, en un contenedor, un servidor **siempre** tiene que escuchar en `0.0.0.0`, no en `localhost`. Es un tropiezo muy común: la app "anda" pero no responde, y la causa es esta.

### 5.2 La base de datos vive en memoria y se auto-carga

Cuando el servidor arranca, hace una carga inicial de datos (un *seed*): se llena solito con la lista de productos. Pero esos datos viven **en la memoria RAM del contenedor**, no en una base de datos externa.

Esto tiene una consecuencia práctica importante para más adelante: **el TP no necesita un contenedor de base de datos aparte**. Los productos se generan al arrancar y viven mientras el contenedor esté vivo. Por eso, cuando lleguemos al despliegue, vas a ver que solo desplegamos dos contenedores (backend y frontend), sin uno de base de datos.

> **🧠 Al margen.** En una app real de producción sí tendrías una base de datos de verdad (en su propio contenedor, con su volumen para persistir — como vimos en la Parte 1). Acá se simplifica con datos en memoria porque el foco del TP es el despliegue, no la persistencia. Es bueno que sepas que en tu vida profesional esto sería distinto.

---

## 6. Construir la imagen del backend

Con todo esto entendido, construir la imagen es un solo comando. Parado en la **raíz** del proyecto (donde está el `Dockerfile`), corré:

```bash
docker build -t megasuper-server .
```

Desglose:

```bash
docker build              # "construí una imagen a partir de un Dockerfile"
   -t megasuper-server    # -t = tag: el nombre que le ponés a la imagen
   .                      # el "contexto de build": la carpeta actual
                          #   (Docker busca el Dockerfile acá y desde acá
                          #    resuelve los COPY)
```

Vas a ver cómo Docker ejecuta cada instrucción del Dockerfile en orden (`FROM`, `WORKDIR`, `COPY`, `RUN`…). La primera vez tarda más (baja la imagen base de Node, instala dependencias). Si volvés a construir sin cambiar nada, vas a notar que dice `CACHED` en varios pasos: esa es la caché de capas trabajando a tu favor.

Cuando termina, tenés tu imagen. Comprobalo con:

```bash
docker images
```

Deberías ver `megasuper-server` en la lista.

Y para probar que funciona, levantala como un contenedor (igual que hacías con nginx en la Parte 1):

```bash
docker run -d -p 3000:3000 --name test-server megasuper-server
```

Ahora entrá en el navegador a `http://localhost:3000/productos` — deberías ver los productos en JSON (texto). ¡Esa es tu API corriendo dentro de un contenedor que construiste vos! Cuando termines de probar: `docker stop test-server` y `docker rm test-server`.

---

## ✅ Checkpoint (backend)

1. ¿Por qué tu TP necesita dos Dockerfiles en lugar de uno solo? ¿Qué ventaja tiene?
2. Explicá qué es una "capa" en Docker y cómo funciona la caché de capas.
3. ¿Por qué se copia `package*.json` **antes** que el código del servidor? ¿Qué pasaría si lo hiciéramos al revés?
4. ¿Cuál es la diferencia entre `RUN` y `CMD`?
5. ¿Qué hace `EXPOSE 3000`? ¿Abre el puerto hacia afuera por sí solo?
6. Nombrá las tres razones por las que el `.dockerignore` es importante. ¿Cuál tiene que ver con seguridad?
7. ¿Por qué el servidor debe escuchar en `0.0.0.0` y no en `localhost` dentro de un contenedor?
8. En `docker build -t megasuper-server .`, ¿qué significan `-t megasuper-server` y el `.` del final?

---

## 🗺️ Lo que viene

En la **Parte 2b** dockerizamos el frontend de React. Ahí aparecen los dos conceptos más interesantes de todo este bloque: el **build multi-etapa** (construir con una herramienta y servir con otra) y el **truco para que el frontend sepa la dirección del backend en producción** sin tener que reconstruir la imagen. Además, agregamos una mejora de buenas prácticas que al repo le faltaba.

---

**FIN — Parte 2a: Dockerizar el backend**
