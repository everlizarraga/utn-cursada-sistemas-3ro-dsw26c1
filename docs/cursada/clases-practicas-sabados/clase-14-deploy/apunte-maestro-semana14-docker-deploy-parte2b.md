# 🐳 Docker y Despliegue — Parte 2b: Dockerizar el frontend

**Apunte maestro · Desarrollo de Software · UTN FRBA**

---

## 🧭 ¿Dónde estamos parados?

En la 2a dockerizaste el backend: un Dockerfile derecho, de arriba a abajo, que empaqueta tu API de Express.

El frontend es más interesante, porque una app de React no se "corre" en producción como el backend. Tiene una vuelta de tuerca que vamos a desarmar con calma. Acá aparecen los dos conceptos más lindos de todo el bloque:

1. El **build multi-etapa**: usar una herramienta para *construir* y otra distinta para *servir*.
2. El mecanismo para que el frontend **sepa la dirección del backend en producción** sin reconstruir la imagen.

Y de paso agregamos una mejora de buenas prácticas que al proyecto le faltaba.

**Al terminar 2b vas a poder:** entender qué es un build multi-etapa y por qué se usa, explicar cómo el frontend encuentra al backend en producción, y construir la imagen del cliente.

---

## 1. 🔴 El problema: una app de React no se sirve "corriendo"

Empecemos por entender por qué el frontend no es como el backend.

Cuando desarrollás React en tu máquina, usás el comando `npm start`. Eso levanta un **servidor de desarrollo**: una herramienta pensada para programar cómodo, con recarga automática cuando guardás cambios. Pero ese servidor de desarrollo es **pesado, lento y no seguro para producción**. Nadie pone eso en internet.

En producción, una app de React se **"buildea"** (se construye). El comando `npm run build` toma todo tu código de React (los componentes, el JSX, todo) y lo **transforma en archivos estáticos**: unos pocos archivos de HTML, CSS y JavaScript "planos", optimizados y minimizados, que van a parar a una carpeta llamada `build/`.

> **📖 ¿Qué son "archivos estáticos"?** Son archivos que no cambian y que el navegador entiende directamente: HTML, CSS, JavaScript, imágenes. No necesitan que un programa los "ejecute" del lado del servidor — solo hay que **entregárselos** al navegador, y el navegador hace el resto.

Y acá está el detalle: esos archivos estáticos **no pueden servirse solos**. Alguien tiene que entregárselos al navegador cuando el usuario entra a la web. Ese "alguien" es un **servidor web**. ¿Y qué servidor web ligero y famoso conocés de la Parte 1? Exacto: **nginx**.

Entonces, para tener el frontend en producción necesitamos **dos ambientes distintos**:
- Uno **con Node.js**, para correr `npm run build` y generar los archivos estáticos.
- Uno **con un servidor web (nginx)**, para servir esos archivos al navegador.

¿Cómo metemos dos ambientes distintos en un solo Dockerfile? Con un **build multi-etapa**.

---

## 2. 🔴 Build multi-etapa (multi-stage build)

Un **build multi-etapa** es un Dockerfile que tiene **varias etapas (stages)**, cada una partiendo de su propia imagen base. La gracia es que **el resultado de una etapa se puede pasar a la siguiente**, y al final **solo la última etapa forma la imagen final**. Todo lo de las etapas intermedias se descarta.

Para el frontend usamos dos etapas:

- **Etapa 1 — BUILD:** parte de `node:20-alpine` (tiene Node). Instala dependencias, copia el código y corre `npm run build`. Resultado: la carpeta `build/` con los archivos estáticos.
- **Etapa 2 — SERVE:** parte de `nginx:alpine` (tiene nginx). **Copia únicamente la carpeta `build/` de la etapa anterior** y la sirve. No tiene Node, no tiene tu código fuente, no tiene las dependencias. Solo nginx + los archivos estáticos.

> **🧠 Analogía.** Es como una cocina profesional. En la **etapa de cocina** (build) tenés todo el desorden: ingredientes, ollas, cuchillos, harina por todos lados (Node, dependencias, código fuente). Cuando el plato está listo, sale solo **el plato terminado** a la **etapa de sala** (serve): al comensal le llega el plato limpio, sin la cocina atrás. La imagen final es solo "la sala": chiquita y prolija.

**¿Por qué es tan importante esto?** Por el tamaño y la seguridad de la imagen final:
- Una imagen con Node + todas las dependencias + tu código fuente pesa **cientos de megabytes**.
- La imagen final multi-etapa es **solo nginx alpine + unos archivos estáticos**: unas pocas decenas de megabytes.
- Además, tu **código fuente no viaja** a producción: solo van los archivos ya compilados. Más liviano y más seguro.

---

## 3. 🔴 El Dockerfile del frontend, línea por línea

Este es el `Dockerfile` que está en la carpeta `client/`. Fijate las dos etapas separadas:

```dockerfile
# ─────────────────────────────────────────────
# Etapa 1 — BUILD: compila React a archivos estáticos
# ─────────────────────────────────────────────
FROM node:20-alpine AS build

WORKDIR /app

# Copiar manifiestos primero (caché de capas, igual que en el backend)
COPY package*.json ./

# Instalar TODAS las dependencias (incluidas las de desarrollo,
# que hacen falta para poder buildear)
RUN npm install

# Copiar el resto del código fuente
COPY . .

# Compilar: genera la carpeta build/ con los estáticos
RUN npm run build

# ─────────────────────────────────────────────
# Etapa 2 — SERVE: sirve los estáticos con nginx
# ─────────────────────────────────────────────
FROM nginx:alpine

# Copiar SOLO el resultado del build de la etapa anterior
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Ahora las líneas nuevas o distintas respecto del backend:

### `FROM node:20-alpine AS build`

Igual que antes, partimos de Node. Lo nuevo es **`AS build`**: le ponemos un **nombre a esta etapa** ("build"). Ese nombre lo vamos a usar después para referirnos a ella y sacar sus archivos.

### `RUN npm install` (acá sí, todas las dependencias)

Ojo: acá usamos `npm install` sin `--omit=dev`, o sea instalamos **también las dependencias de desarrollo**. ¿Por qué, si en el backend las omitíamos? Porque la herramienta que hace el build de React (`react-scripts`) **es** una dependencia de desarrollo. Para poder *construir*, la necesitamos. Pero como esto pasa en la etapa 1, que se descarta al final, esas dependencias pesadas **no llegan a la imagen final**. Lo mejor de los dos mundos.

### `RUN npm run build`

Este es el comando que hace la magia: transforma tu React en la carpeta `build/` de archivos estáticos, dentro de `/app/build`.

### `FROM nginx:alpine` (empieza la etapa 2)

Un segundo `FROM` en el mismo archivo **abre una nueva etapa**. A partir de acá arrancamos "de cero" desde la imagen de nginx. Todo lo de la etapa `build` (Node, dependencias, código) **queda atrás** y no forma parte de esta imagen final… salvo lo que copiemos explícitamente.

### `COPY --from=build /app/build /usr/share/nginx/html`

Esta es la línea estrella. **`COPY --from=build`** significa "copiá desde la etapa llamada `build`" (en vez de copiar desde tu máquina).

- Origen: `/app/build` — la carpeta de estáticos que generó la etapa 1.
- Destino: `/usr/share/nginx/html` — la carpeta desde donde nginx sirve las webs por defecto.

O sea: agarramos el plato terminado de la cocina (etapa build) y lo dejamos servido en la sala (nginx). Es el puente entre las dos etapas.

### `CMD ["nginx", "-g", "daemon off;"]`

Arranca nginx. El `daemon off;` es un detalle técnico: le dice a nginx que corra "en primer plano" en vez de irse al fondo. Los contenedores necesitan que su proceso principal quede en primer plano, o Docker cree que el contenedor terminó y lo apaga. No hace falta que lo memorices, solo saber que es lo correcto para nginx en Docker.

Un diagrama de las dos etapas:

```
   ETAPA 1: BUILD (node:20-alpine)          ETAPA 2: SERVE (nginx:alpine)
   ┌──────────────────────────────┐         ┌──────────────────────────────┐
   │  Node + todas las deps        │         │  nginx                       │
   │  + código fuente React        │         │  + carpeta build/ (estáticos)│
   │                               │  build/ │                              │
   │  npm run build  ──────────────┼────────►│  COPY --from=build           │
   │  genera build/                │         │                              │
   └──────────────────────────────┘         └──────────────────────────────┘
        SE DESCARTA (pesada)                    IMAGEN FINAL (liviana)
```

> **📝 Para el parcial, si te preguntan: "¿Qué es un build multi-etapa y para qué sirve?"**
> Es un Dockerfile con varias etapas, cada una con su propia imagen base, donde solo la última forma la imagen final. Sirve para separar el ambiente de construcción del de ejecución: por ejemplo, se usa una etapa con Node para compilar una app de React, y otra con nginx para servir el resultado. Así la imagen final queda liviana (no incluye herramientas de build ni el código fuente, solo los archivos estáticos) y más segura.

---

## 4. 🔴 El problema de la URL del backend (build-time vs runtime)

Este es el concepto más fino de toda la clase, y también el más útil de entender de verdad. Prestale atención porque es la clase de detalle que separa a quien "hace que ande" de quien "entiende por qué anda".

### 4.1 El planteo

El frontend, para pedir datos, necesita saber **la dirección del backend**. Pero esa dirección **cambia según dónde corra la app**:

- En tu máquina (desarrollo): el backend está en `http://localhost:3000`.
- En internet (producción): el backend está en algo como `https://api.tudominio.com`.

Son direcciones distintas. ¿Cómo hace el frontend para usar la correcta en cada lado?

### 4.2 Por qué la solución "obvia" no sirve

En React (Create React App), lo normal sería usar una variable de entorno tipo `REACT_APP_API_URL`. Pero hay una trampa: **esas variables se "hornean" en el momento del build**. Cuando corrés `npm run build`, el valor de la variable queda **congelado dentro de los archivos estáticos**.

¿Ves el problema? Si el valor queda congelado al buildear, entonces para cambiar la URL del backend tendrías que **reconstruir toda la imagen**. Eso rompe una regla de oro del despliegue:

> **🔴 Regla de oro: "buildear una vez, desplegar en cualquier lado" (build once, deploy anywhere).** Querés construir la imagen **una sola vez** y poder usar esa misma imagen en desarrollo, en pruebas, en producción — cambiando solo la configuración, sin reconstruir. Si tenés que rebuildar para cambiar una URL, algo está mal.

### 4.3 La solución: inyectar la variable en runtime

La solución que usa tu proyecto es elegante: en vez de congelar la URL en el build, se **inyecta cuando el contenedor arranca** (en *runtime*). Así, la misma imagen puede recibir una URL distinta según dónde se levante.

El mecanismo tiene cuatro piezas que trabajan en cadena. Vamos una por una y después las juntamos.

**Pieza 1 — `public/env-config.js`** (un archivo que define un valor global en el navegador):

```javascript
window._env_ = {
  REACT_APP_API_URL: 'http://localhost:3000'
}
```

Esto crea una variable global `window._env_` accesible desde cualquier parte del código en el navegador. El valor que ves acá es solo el **valor por defecto para desarrollo local**. En producción va a ser reemplazado (ya vas a ver por quién).

**Pieza 2 — `public/index.html`** (carga ese archivo antes que la app):

```html
<script src="%PUBLIC_URL%/env-config.js"></script>
```

Esta línea, que está en el `<head>`, hace que el navegador cargue `env-config.js` **antes** de que arranque la app de React. Así, cuando React empieza a correr, `window._env_` ya existe y tiene un valor.

**Pieza 3 — el código que lee la URL** (`src/service/productsService.js`):

```javascript
const getApiUrl = () =>
  window._env_?.REACT_APP_API_URL ||   // 1º: el valor inyectado en runtime
  process.env.REACT_APP_API_URL ||     // 2º: valor de build-time (por si acaso)
  'http://localhost:3000'              // 3º: último recurso, valor fijo
```

Cuando el frontend necesita la URL del backend, llama a `getApiUrl()`. Fijate que **primero** intenta leer `window._env_` (el valor de runtime). Solo si no existe, cae a las otras opciones. O sea: manda el valor inyectado en runtime.

**Pieza 4 — `env.sh`** (el script que reescribe el valor al arrancar el contenedor):

```sh
#!/bin/sh
# Reescribe env-config.js con el valor ACTUAL de REACT_APP_API_URL
cat > /usr/share/nginx/html/env-config.js << EOF
window._env_ = {
  REACT_APP_API_URL: '${REACT_APP_API_URL:-http://localhost:3000}'
};
EOF
```

Este script toma la variable de entorno `REACT_APP_API_URL` (la que le pasás al contenedor cuando lo levantás) y **regenera el archivo `env-config.js`** con ese valor. Es el que reemplaza el valor por defecto por el real.

### 4.4 Cómo se conecta todo

¿Y quién ejecuta ese `env.sh` cuando el contenedor arranca? Acá viene el broche. En el Dockerfile del frontend, la versión completa incluye estas líneas en la etapa de nginx:

```dockerfile
# Copiar el script a una carpeta especial de nginx
COPY env.sh /docker-entrypoint.d/40-env-config.sh
RUN chmod +x /docker-entrypoint.d/40-env-config.sh
```

La imagen oficial de nginx tiene una convención: **ejecuta automáticamente todos los scripts que estén en la carpeta `/docker-entrypoint.d/` antes de arrancar nginx**. Al dejar nuestro `env.sh` ahí (con permiso de ejecución, que es lo que hace el `chmod +x`), logramos que **cada vez que el contenedor arranca**, se regenere `env-config.js` con la URL correcta.

El flujo completo, de punta a punta:

```
  Levantás el contenedor pasándole  REACT_APP_API_URL=https://api.tudominio.com
                │
                ▼
  nginx, antes de arrancar, ejecuta env.sh  (por la convención /docker-entrypoint.d/)
                │
                ▼
  env.sh reescribe env-config.js  →  window._env_ = { REACT_APP_API_URL: 'https://api.tudominio.com' }
                │
                ▼
  index.html carga env-config.js  →  window._env_ ya tiene la URL real
                │
                ▼
  El código llama getApiUrl()  →  lee window._env_  →  le pega al backend correcto ✅
```

El resultado: **construís la imagen una sola vez**, y al desplegar solo le cambiás la variable de entorno. La misma imagen sirve para local y para producción. Regla de oro cumplida. 🎯

> **🧠 Por qué te insisto con esto.** Este patrón (inyectar configuración en runtime en vez de hornearla en el build) es una **buena práctica profesional real**, no un truco de la materia. Lo vas a ver una y otra vez en tu carrera. Entenderlo bien ahora te ahorra confusión más adelante.

---

## 5. 🟢 La mejora que agregamos: `nginx.conf` para el ruteo del SPA

Acá viene una mejora de buenas prácticas que al proyecto original **le faltaba**, y que conviene que sepas por si te pasa en tu vida profesional.

### 5.1 El problema

Tu app de React usa **React Router** para navegar entre pantallas (`/`, `/checkout`, `/productos/:id`). Este tipo de app se llama **SPA** (*Single Page Application*): en realidad hay una sola página HTML, y el JavaScript de React "simula" las distintas rutas del lado del navegador.

El problema aparece con nginx en su configuración por defecto:
- Si entrás al inicio y navegás **haciendo clic** dentro de la app → **funciona**, porque React Router intercepta los clics del lado del cliente.
- Pero si entrás **directo** a `https://tu-app.com/checkout`, o simplemente **apretás F5** (recargar) estando en esa pantalla → **nginx devuelve error 404**. ¿Por qué? Porque nginx busca un archivo físico llamado `checkout` en su carpeta, no lo encuentra (no existe, es una ruta "virtual" de React), y responde "no encontrado".

Es un bug clásico y silencioso: la app parece andar bien hasta que alguien recarga en una subpágina.

### 5.2 La solución

Se agrega un archivo de configuración de nginx que le dice: *"si no encontrás el archivo que te piden, no tires 404: devolvé siempre `index.html` y dejá que React Router se encargue"*.

El archivo `nginx.conf` (que agregamos en `client/`):

```nginx
server {
  listen 80;

  location / {
    root   /usr/share/nginx/html;
    index  index.html;
    # Si el archivo pedido no existe, servir index.html
    # (deja que React Router maneje la ruta)
    try_files $uri $uri/ /index.html;
  }
}
```

La línea clave es **`try_files $uri $uri/ /index.html;`**: "intentá servir el archivo pedido; si no existe, intentá como carpeta; si tampoco, serví `index.html`". Con eso, cualquier ruta cae en `index.html`, React arranca, y React Router muestra la pantalla correcta.

Y en el Dockerfile del frontend se agrega una línea en la etapa de nginx para copiar esa config:

```dockerfile
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

> **🟢 Nota importante.** Esto **no venía en el repo original**. Lo agregamos como buena práctica. Riesgo bajísimo, y te evita el 404 al recargar. Si en tu entrega dejás la versión sin esto, la app funciona mientras solo navegues con clics desde el inicio — pero si el profe (o vos) recarga en `/checkout`, se rompe. Mejor tenerlo.

---

## 6. Construir la imagen del frontend

Igual que el backend, un comando. El Dockerfile del cliente está en `client/`, así que el contexto de build es esa carpeta:

```bash
docker build -t megasuper-client ./client
```

(El `./client` del final le dice a Docker que construya usando esa carpeta como contexto — ahí están el Dockerfile del cliente, su código y su `env.sh`.)

Para probarlo, levantalo pasándole la URL del backend por variable de entorno (`-e`, como vimos en la Parte 1):

```bash
docker run -d -p 8080:80 -e REACT_APP_API_URL=http://localhost:3000 --name test-client megasuper-client
```

Si además tenés corriendo el backend (el `test-server` de la Parte 2a), al entrar a `http://localhost:8080` deberías ver la web con los productos cargados desde tu API. Fijate cómo el `-e REACT_APP_API_URL=...` es exactamente la variable que el `env.sh` va a inyectar. Cuando termines: `docker stop test-client` y `docker rm test-client`.

> **🗒️ Aclaración.** Levantar los dos contenedores a mano y por separado sirve para probar, pero es incómodo. En la Parte 4 los vamos a levantar **juntos y coordinados** con docker-compose, que es la forma correcta para el despliegue. Por ahora, con haber construido las dos imágenes y visto que funcionan, vamos bárbaro.

---

## ✅ Checkpoint (frontend)

1. ¿Por qué una app de React no se sirve en producción con `npm start`? ¿Qué hace `npm run build`?
2. Explicá qué es un build multi-etapa y por qué se usa en el frontend (mencioná las dos etapas y qué hace cada una).
3. ¿Qué hace la línea `COPY --from=build /app/build /usr/share/nginx/html`?
4. ¿Por qué en el frontend instalamos **todas** las dependencias (`npm install`) y no solo las de producción, y por qué eso igual no engorda la imagen final?
5. Explicá el problema de "build-time vs runtime" con la variable `REACT_APP_API_URL`. ¿Por qué congelarla en el build es un problema?
6. Describí, en cadena, cómo hace el frontend para conocer la URL correcta del backend en producción (las 4 piezas).
7. ¿Qué es la regla "build once, deploy anywhere" y cómo la cumple el mecanismo de inyección en runtime?
8. ¿Qué problema resuelve agregar el `nginx.conf` con `try_files ... /index.html`? ¿Cuándo se manifiesta el bug si no está?

---

## 🗺️ Lo que viene

Con las Partes 2a y 2b, tu TP ya está **dockerizado**: tenés la imagen del backend y la del frontend, y entendés cómo se construyen. Hasta acá, todo en tu máquina.

En la **Parte 3** cambiamos de tema: dejamos Docker por un rato y aprendemos la **infraestructura de internet** que hace falta para el despliegue. Qué es un servidor en la nube (VPS), cómo funcionan los dominios y el DNS (la "guía telefónica" de internet), y qué es un *reverse proxy* (la pieza que recibe todo el tráfico y lo manda al contenedor correcto). Son los conceptos que después, en la Parte 4, vas a poner en práctica para dejar tu TP en internet.

---

**FIN — Parte 2b: Dockerizar el frontend**
