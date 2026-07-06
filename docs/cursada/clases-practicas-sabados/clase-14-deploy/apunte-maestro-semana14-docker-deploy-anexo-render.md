# 🚀 Anexo — Desplegar tu TP en Render (camino para la entrega)

**Apunte maestro · Docker y Despliegue · UTN FRBA**

---

## 🧭 Qué es esto y por qué existe

Las Partes 1 a 4 te enseñaron a desplegar "a mano" en una VPS de Oracle (el método que se vio el sábado). Este **anexo es distinto**: es el camino **práctico y corto para entregar el TP**, usando **Render**, que es la plataforma que tus correctores recomiendan.

> **🔴 Por qué Render y no otra cosa.** El enunciado del TP sugiere Render para el back y Netlify para el front, pero **Netlify no sirve** para ustedes porque exige repositorios públicos, y los del TP son **privados** (GitHub Classroom). **Render sí despliega repos privados.** Otra alternativa, Railway, **dejó de tener plan gratis real** (hoy es de pago para tener algo prendido las 24 h). Por eso Render es la opción gratis y viable.

**Qué es Render (en una frase):** una plataforma en la nube (PaaS) que **toma tu repositorio de GitHub, construye tu app y la deja online**, con HTTPS incluido. Vos no tocás servidores, ni SSH, ni firewall, ni certificados: eso lo maneja Render. Es el camino "fácil" comparado con el de Oracle.

> **🧠 Lo bueno: reusás lo que ya hiciste.** Render puede desplegar **directo desde tu Dockerfile**. O sea, el trabajo de dockerizar de la Parte 2 no se tira: Render agarra tu `Dockerfile` del backend y lo construye igual. Todo lo que aprendiste sigue aplicando.

**Cómo se conecta con lo que pide la Entrega 4:**

| Lo que pide el TP | Cómo lo cubrís con Render |
|---|---|
| Despliegue en la nube (back + front) | Un servicio para el back + uno para el front |
| Documentación del despliegue | Esta guía te sirve de base (ver sección 6) |
| Desplegar cada nueva release | Con Render, un `git push` re-deploya solo |

---

## 1. 🔴 Preparativos

### 1.1 Crear la cuenta y conectar GitHub

1. Entrá a **https://render.com** y registrate. Lo más cómodo es **"Sign up with GitHub"**, así queda conectado de una.
2. Autorizá a Render a acceder a tus repositorios. Cuando te pregunte a qué repos, dale acceso al **repo de tu TP** (el privado de GitHub Classroom).

> **🔴 Este es el punto clave que Netlify no te deja hacer.** Al conectar tu cuenta de GitHub, Render puede desplegar tus repos privados sin problema. No necesitás hacerlo público.

### 1.2 Un ajuste previo en el código (por el front)

Antes de desplegar, un cambio de una línea en **tu PC**, en la carpeta del proyecto. Tiene que ver con cómo el front encuentra la URL del back (¿te acordás de `window._env_` de la Parte 2b?).

Abrí `client/public/env-config.js` y dejá el valor **vacío**:

```javascript
// Antes:  REACT_APP_API_URL: 'http://localhost:3000'
// Ahora:
window._env_ = {
  REACT_APP_API_URL: ''
}
```

**¿Por qué?** Recordá el orden de prioridad del código: primero mira `window._env_`, y si está vacío, cae a la variable que Render inyecta al construir. Si dejamos `'http://localhost:3000'` ahí, el front intentaría hablar con tu propia máquina en producción (y fallaría). Dejándolo vacío, usa la URL correcta que le vamos a dar a Render. Guardá y hacé `git push` de este cambio.

---

## 2. 🔴 Desplegar el backend

El back lo desplegamos como **Web Service** desde tu Dockerfile.

1. En el dashboard de Render: **New +** → **Web Service**.
2. Elegí **Build and deploy from a Git repository** → seleccioná el repo de tu TP → **Connect**.
3. Completá el formulario:
   - **Name:** algo como `megasuper-api` (será parte de la URL: `megasuper-api.onrender.com`).
   - **Language / Runtime:** elegí **Docker**. Render va a detectar el `Dockerfile` de la raíz y construir con él.
   - **Root Directory:** dejalo **vacío** (el Dockerfile del back está en la raíz del repo).
   - **Branch:** la rama donde está tu código (`main` o la que uses).
   - **Instance Type:** **Free**.
4. En la sección **Environment / Advanced**, agregá las variables de entorno:
   - `NODE_ENV` = `production`
   - *(No pongas `PORT` a mano: Render lo asigna solo y tu server ya lo lee con `process.env.PORT`.)*
5. Clic en **Create Web Service**. Render construye la imagen y la despliega (tarda unos minutos la primera vez; podés ver el progreso en la pestaña **Logs**).

> **✅ Deberías ver:** cuando termina, el estado pasa a **Live** y arriba aparece la URL, tipo `https://megasuper-api.onrender.com`. **Copiala.** Para probar, entrá a `https://megasuper-api.onrender.com/productos` y deberías ver el JSON de productos.

> **🧠 Por qué funciona sin cambios.** Tu server ya escuchaba en `0.0.0.0` y leía `process.env.PORT` (Parte 2a). Render le pasa su propio puerto por esa variable y tu server lo respeta. Y como los datos son en memoria y se auto-cargan al arrancar (el *seed*), no necesitás base de datos externa. Todo encaja.

---

## 3. 🔴 Desplegar el frontend

Para el front, el camino más simple y **sin costo ni demoras de arranque** es publicarlo como **Static Site** (sitio estático servido desde la red de Render). Recordá de la Parte 2b que una app de React se "buildea" a archivos estáticos — Render los sirve directamente.

1. En el dashboard: **New +** → **Static Site**.
2. Seleccioná el mismo repo de tu TP → **Connect**.
3. Completá:
   - **Name:** algo como `megasuper-front`.
   - **Root Directory:** `client` (porque el frontend vive en esa carpeta).
   - **Build Command:** `npm install && npm run build`
   - **Publish Directory:** `build` (la carpeta que genera el build de React).
4. En **Environment**, agregá la variable con la URL del back que copiaste antes:
   - `REACT_APP_API_URL` = `https://megasuper-api.onrender.com` *(tu URL real del back, con https)*
5. Clic en **Create Static Site**.

### 3.1 🔴 El ajuste del ruteo (para que no dé 404)

Igual que en la Parte 2b con nginx, el front usa React Router, así que hay que decirle a Render que mande todas las rutas a `index.html` (si no, recargar en `/checkout` da 404).

En tu Static Site → **Settings** → **Redirects/Rewrites** → agregá una regla:

| Source | Destination | Action |
|---|---|---|
| `/*` | `/index.html` | Rewrite |

> **✅ Deberías ver:** el front queda en una URL tipo `https://megasuper-front.onrender.com`, con HTTPS, cargando los productos que le pide a tu backend. Probá recargar (F5) en una subpágina: gracias a la regla de arriba, no debería tirar 404.

---

## 4. 🔴 Conectar los dos y verificar

Con el back y el front arriba, chequeá que se hablen bien.

- Entrá a la URL del front. Debería mostrar los productos (que vienen del back).
- Si el front carga pero **no aparecen los productos**, casi siempre es una de dos cosas:
  1. **La variable `REACT_APP_API_URL`** no quedó bien seteada o no apunta a la URL real del back con `https`. Corregila en el front (Settings → Environment) y volvé a desplegar (**Manual Deploy** → **Clear build cache & deploy**).
  2. **CORS.** Como el front y el back están en dominios distintos, el back tiene que permitir pedidos desde el front. Tu backend usa el paquete `cors`; si está abierto (`app.use(cors())`) ya funciona. Si estuviera restringido, agregá la URL del front a los orígenes permitidos.

> **⚠️ El "cold start" del plan free — importante para la defensa.** Los servicios free de Render **se duermen tras 15 minutos sin uso**, y el primer pedido después tarda **~30 a 60 segundos** en despertar. No es un bug. Para tu defensa del TP: **entrá a la URL unos minutos antes** para que el back ya esté despierto, o avisá que la primera carga tarda. Si no, parece que está roto y no lo está.

---

## 5. 🅱️ Alternativa: si te exigen que el front TAMBIÉN sea Docker

El camino de arriba deja el **back dockerizado** (desde tu Dockerfile) y el **front como estático**. Eso cumple "despliegue en la nube (back + front)". Pero **si tus docentes te piden que el front también use Docker**, se puede:

1. En vez de Static Site, creá el front como **Web Service** → **Docker** → **Root Directory:** `client` (usa tu `client/Dockerfile`).
2. Ahí no hace falta el ajuste de `env-config.js` vacío de la sección 1.2: dejás que el `env.sh` inyecte la variable en runtime (como en la Parte 2b). Seteás `REACT_APP_API_URL` en las env vars de Render.
3. Detalle técnico: como tu nginx escucha en el puerto 80 y Render asigna otro puerto por la variable `PORT`, hay que hacer que nginx escuche en `$PORT`. La forma limpia es convertir tu `nginx.conf` en una *plantilla* que Render/nginx sustituyan al arrancar. **Este camino es más fiddly**, por eso el recomendado es el Static Site.

> **🧠 Mi recomendación honesta.** Salvo que te lo exijan explícitamente, andá con **back Docker + front Static Site** (la sección 3). Es más simple, gratis, y el front estático **no se duerme** (no tiene cold start), así que tu demo carga al toque. Confirmá con tus docentes si les alcanza con eso — el enunciado permite alternativas "en común acuerdo con el equipo docente".

---

## 6. 🔴 El entregable de documentación (punto 3 de la Entrega)

La Entrega 4 pide **documentar el despliegue**: los pasos para desplegar la primera vez y para cada nueva release. Esta guía te sirve de molde. En tu documento incluí:

- **Primer despliegue:** los pasos de las secciones 2 y 3 (crear los dos servicios en Render, con las configuraciones y variables de entorno que usaste). Poné tus URLs reales.
- **Cada nueva release:** acá está lo lindo de Render — **con hacer `git push` a la rama conectada, Render reconstruye y redespliega solo.** Ese es tu proceso de release: "pusheamos a `main` y Render auto-deploya". Simple y real.
- **Variables de entorno usadas:** listá `NODE_ENV`, `REACT_APP_API_URL`, etc., y qué hace cada una.

> **🧠 Ojo con esto.** El documento del TP tiene que describir **el método que vos elegiste** (Render), no el de Oracle. Los apuntes de las Partes 1-4 te sirven para *entender* y para la defensa oral, pero la documentación que entregás es de este anexo.

---

## ✅ Verificación final

1. `https://tu-api.onrender.com/productos` → devuelve el JSON de productos.
2. `https://tu-front.onrender.com` → carga la app con los productos, con candado 🔒 (HTTPS).
3. Recargar (F5) en una subruta del front → no da 404.
4. Un `git push` a la rama conectada → Render arranca un nuevo deploy solo (miralo en la pestaña Events/Logs).
5. Tenés listos los otros dos entregables de la Entrega 4: **1 test de integración** (Jest, en el back) y **1 test E2E** (Cypress, en el front).

Si eso da bien, tu TP está desplegado en la nube, con HTTPS, de la forma que tus correctores esperan. 🚀

---

## 🗺️ Nota de cierre

Tenés ahora **dos caminos** para el mismo objetivo: el de Oracle/VPS (Partes 1-4, más completo y didáctico, ideal para entender a fondo y para la defensa) y el de Render (este anexo, más corto, para la entrega real). No compiten: estudiás con uno y entregás con el otro.

Antes de dar por cerrada la entrega, **confirmá con tus docentes por Discord** dos cosas: (1) que aceptan Render (lo recomiendan, pero mejor asegurarte) y (2) si les alcanza con el back dockerizado + front estático, o quieren ambos con Docker. Con eso despejado, vas tranquilo.

---

**FIN — Anexo: Desplegar tu TP en Render**
