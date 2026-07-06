# 🐳 Docker y Despliegue — Parte 4c: Desplegar tu TP

**Apunte maestro · Desarrollo de Software · UTN FRBA**

---

## 🧭 ¿Dónde estamos parados?

Última parte. Tenés la infraestructura completa (VPS, Docker, firewall, Portainer, Nginx Proxy Manager y el dominio apuntando, todo de la 4b). Ahora **ponemos tu TP arriba** y lo dejamos accesible al mundo.

El recorrido de esta 4c: subir tus imágenes a Docker Hub, desplegar la app, conectarla al dominio, sacar los certificados HTTPS, arreglar la conexión front–back, cerrar los puertos de más y verificar. Al final: **tu TP en internet.** 🎉

> **🗒️ Dónde se hace cada cosa.** Algunos pasos son en **tu PC** (construir y subir imágenes, que es donde está tu código y Docker Desktop) y otros en la **VPS / Portainer** (desplegar). Te aviso en cada uno dónde estás parado.

> **🔀 Las dos rutas (ARM / AMD).** El camino principal de abajo sirve para las dos opciones de VPS. Solo hay **dos recuadros marcados "🅱️ Solo si elegiste AMD"** con los pasos extra de esa ruta. Si elegiste **ARM** (la recomendada), ignorá esos recuadros y seguí la línea principal de corrido.

> **🅱️ Solo si elegiste AMD (x86) — preparar memoria swap.** Tu VPS AMD tiene solo 1 GB de RAM, justo para todo lo que va a correr. Para darle un colchón y que ningún contenedor se muera por falta de memoria, creale un archivo de *swap* (memoria de respaldo en disco). Por **SSH** (dentro de la VPS), corré:
> ```bash
> sudo fallocate -l 2G /swapfile        # crea un archivo de 2 GB
> sudo chmod 600 /swapfile              # permisos correctos
> sudo mkswap /swapfile                 # lo marca como swap
> sudo swapon /swapfile                 # lo activa
> echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab   # que persista al reiniciar
> ```
> Verificá con `free -h`: deberías ver ~2 GB en la fila "Swap". Con esto tu VPS AMD queda con aire suficiente. (Si elegiste ARM, saltea todo este recuadro.)

---

## 0. 🟢 Paso previo: agregar el `nginx.conf` del frontend

Antes de construir, agregá la mejora de buenas prácticas que vimos en la Parte 2b (el fix del 404 al recargar en subrutas como `/checkout`). Es en **tu PC**, en la carpeta del proyecto.

1. Creá un archivo nuevo llamado `nginx.conf` **dentro de la carpeta `client/`**, con este contenido:

```nginx
server {
  listen 80;

  location / {
    root   /usr/share/nginx/html;
    index  index.html;
    # Si la ruta pedida no existe como archivo, servir index.html
    # (deja que React Router maneje la navegación)
    try_files $uri $uri/ /index.html;
  }
}
```

2. Editá el archivo `client/Dockerfile` y agregá esta línea en la **etapa de nginx** (después del `COPY --from=build ...`):

```dockerfile
COPY nginx.conf /etc/nginx/conf.d/default.conf
```

Con eso, la imagen del frontend va a rutear bien todas las pantallas. Listo, ahora sí a construir.

---

## 1. 🔴 Crear la cuenta de Docker Hub y loguearte

Recordá (Parte 1) que Docker Hub es el "GitHub de imágenes". Vas a subir ahí tus dos imágenes para después bajarlas en la VPS.

1. Creá una cuenta gratis en **https://hub.docker.com** y anotá tu **nombre de usuario** (lo vas a usar en el nombre de las imágenes).
2. En **tu PC**, con Docker Desktop abierto, abrí PowerShell y logueate:

```powershell
docker login
```

Ingresá tu usuario y contraseña de Docker Hub (o un *access token* si tenés la verificación en dos pasos activada).

**✅ Deberías ver:** `Login Succeeded`.

---

## 2. 🔴 Construir y subir las imágenes a Docker Hub

Acá está el concepto que te vengo anticipando desde la 4a. Prestá atención porque es la trampa que hace renegar a todo el mundo la primera vez.

### 2.1 El problema de la arquitectura

Una imagen de Docker se construye para una **arquitectura de procesador** específica, y hay dos mundos que no son compatibles entre sí: **x86/AMD64** (tu PC) y **ARM/arm64**. La regla es simple:

> **🔴 Regla.** Una imagen se tiene que construir para la arquitectura de **donde va a correr**. Si construís para una y la corrés en la otra, no arranca: te tira un error críptico tipo `exec format error`.

Esto te afecta distinto según qué VPS elegiste en la 4a:

```
   TU PC (Windows) = x86 / AMD64
        │
        ├──► VPS ARM (Opción A):  x86 ≠ ARM  →  hay que construir para ARM
        │                                        (si no: ❌ exec format error)
        │
        └──► VPS AMD (Opción B):  x86 = x86  →  coinciden, no hay problema
```

- Si tu VPS es **ARM**, tu PC (x86) no puede construir "normal" una imagen que corra ahí: hay que construirla **para ARM**.
- Si tu VPS es **AMD (x86)**, coincide con tu PC, así que no hay ningún enredo de arquitectura.

### 2.2 La solución universal: `docker buildx` multi-arquitectura

La forma que **sirve para las dos opciones** (y la recomendada) es usar **`buildx`**, una herramienta que trae Docker Desktop y que construye para **varias arquitecturas a la vez**, aunque tu PC sea de una sola. Construimos para x86 **y** ARM en una pasada y subimos directo a Docker Hub. Así tus imágenes andan en cualquier VPS, elijas la que elijas.

En **tu PC**, parado en la **raíz del proyecto** (donde está el `Dockerfile` del backend), corré:

```powershell
docker buildx build --platform linux/amd64,linux/arm64 -t TU-USUARIO/megasuper-server:latest --push .
```

Y para el frontend (contexto `./client`):

```powershell
docker buildx build --platform linux/amd64,linux/arm64 -t TU-USUARIO/megasuper-client:latest --push ./client
```

Reemplazá **`TU-USUARIO`** por tu usuario real de Docker Hub. Desglose:

```
docker buildx build
   --platform linux/amd64,linux/arm64   # construir para AMBAS arquitecturas
   -t TU-USUARIO/megasuper-server:latest # nombre de la imagen en Docker Hub
   --push                                # subir directo a Docker Hub al terminar
   .                                     # contexto (la carpeta actual)
```

> **⚠️ Si `buildx` se queja de que no soporta multi-plataforma**, creá un constructor una sola vez y reintentá:
> ```powershell
> docker buildx create --name multiarch --use --bootstrap
> ```
> Después volvé a correr los dos `docker buildx build ...`.

> **🧠 Por qué `--push` y no quedarnos con la imagen local.** Una imagen multi-arquitectura no se puede "guardar" en tu Docker local (que es de una sola arquitectura); se sube directo al registry, que sí sabe guardar las dos variantes juntas. Por eso va con `--push`.

> **🅱️ Atajo solo si elegiste AMD (x86).** Como tu VPS es la misma arquitectura que tu PC, no necesitás `buildx`: podés construir con el `docker build` de siempre y subir con `docker push`. Es lo más simple. En **tu PC**:
> ```powershell
> docker build -t TU-USUARIO/megasuper-server:latest .
> docker build -t TU-USUARIO/megasuper-client:latest ./client
> docker push TU-USUARIO/megasuper-server:latest
> docker push TU-USUARIO/megasuper-client:latest
> ```
> (Si elegiste **ARM**, este atajo no te sirve — la imagen saldría x86 y no arrancaría en la VPS. Usá el `buildx` de arriba.)

**✅ Deberías ver:** el proceso construye y sube las imágenes. Al terminar, si entrás a tu Docker Hub en el navegador, vas a ver los dos repositorios: `megasuper-server` y `megasuper-client`.

---

## 3. 🔴 Desplegar la app en la VPS

Volvé a **Portainer** (en el navegador, `https://TU-IP:9443`). Vamos a desplegar tu app como un nuevo Stack.

1. **Stacks** → **Add stack**. Nombre: `megasuper`.
2. Pegá este compose, **reemplazando `TU-USUARIO`** por tu usuario de Docker Hub:

```yaml
services:
  server:
    image: TU-USUARIO/megasuper-server:latest
    container_name: megasuper-server
    restart: unless-stopped
    environment:
      - NODE_ENV=production
      - PORT=3000
    networks:
      - proxy-net

  client:
    image: TU-USUARIO/megasuper-client:latest
    container_name: megasuper-client
    restart: unless-stopped
    environment:
      - REACT_APP_API_URL=https://PONER-DOMINIO-API-DESPUES
    networks:
      - proxy-net

networks:
  proxy-net:
    external: true
```

3. **Deploy the stack**.

Fijate los detalles que ya entendés:
- **Ningún servicio tiene `ports:`** — no exponen puertos a internet. La única entrada es el reverse proxy (Parte 3b). 🔒
- Ambos están en **`proxy-net`** (external), así el NPM los alcanza por nombre.
- El `REACT_APP_API_URL` tiene un valor **provisorio** — lo vamos a arreglar en el paso 6, cuando ya tengamos el dominio de la API con HTTPS. Por ahora dejalo así.

**✅ Deberías ver:** en Portainer, el stack `megasuper` con dos contenedores (`megasuper-server` y `megasuper-client`) en estado **running**. Si alguno queda en rojo/exited, mirá sus logs (Portainer → contenedor → Logs) — ahí está el error.

> **⚠️ Si el server dice "exec format error"** en los logs: construiste la imagen para la arquitectura equivocada (típico si tu VPS es ARM y subiste una imagen x86). Volvé al paso 2 y usá el `buildx` multi-arquitectura, que incluye `linux/arm64`.

---

## 4. 🔴 Conectar los dominios (Proxy Hosts en NPM)

Tus contenedores corren pero todavía no son accesibles: falta decirle al reverse proxy qué dominio va a cada uno. Andá al panel de **Nginx Proxy Manager** (`http://TU-IP:81`).

Vas a crear **dos Proxy Hosts** (recordá: un Proxy Host es una regla "dominio → contenedor:puerto", Parte 3b).

**Proxy Host del frontend:**
1. **Proxy Hosts** → **Add Proxy Host**.
2. **Domain Names:** tu dominio del front (ej: `mi-tp-dsw.duckdns.org`).
3. **Forward Hostname:** `client` (el nombre del servicio del frontend en tu compose).
4. **Forward Port:** `80` (el puerto interno de nginx en el contenedor del cliente).
5. Guardá (Save).

**Proxy Host del backend/API:**
1. **Add Proxy Host** otra vez.
2. **Domain Names:** tu dominio de la API (ej: `api-mi-tp-dsw.duckdns.org`).
3. **Forward Hostname:** `server`.
4. **Forward Port:** `3000`.
5. Guardá.

Resumen de lo que configurás:

| Dominio | Forward Hostname | Forward Port |
|---|---|---|
| `mi-tp-dsw.duckdns.org` | `client` | 80 |
| `api-mi-tp-dsw.duckdns.org` | `server` | 3000 |

> **🔴 El Forward Hostname NO es `localhost`.** Es el **nombre del servicio** (`client` / `server`), que Docker resuelve por la red `proxy-net` (Parte 3b). Si ponés `localhost`, NPM se buscaría a sí mismo y no encontraría nada.

**✅ Deberías ver:** entrando a `http://mi-tp-dsw.duckdns.org` (por ahora sin la `s`), ya carga tu frontend. Todavía sin candado y sin datos, pero carga. Eso confirma que el ruteo funciona.

---

## 5. 🔴 Sacar los certificados HTTPS

Ahora el candado 🔒 (Parte 3b). Para cada Proxy Host, pedimos un certificado gratis de Let's Encrypt.

1. En NPM, editá el Proxy Host del frontend (clic en los tres puntos → **Edit**).
2. Pestaña **SSL** → en el desplegable elegí **Request a new SSL Certificate**.
3. Tildá **Force SSL** (fuerza que todo vaya por HTTPS) y **HTTP/2 Support**.
4. Aceptá los términos de Let's Encrypt, ingresá un email, y **Save**.
5. Esperá unos segundos: NPM contacta a Let's Encrypt, valida que el dominio apunta a tu VPS, y emite el certificado.
6. **Repetí lo mismo** para el Proxy Host de la API.

> **🧠 Cómo funciona la validación.** Let's Encrypt confirma que el dominio es tuyo pidiéndote una prueba por el puerto 80 (por eso lo abrimos). Como tu DuckDNS ya apunta a la VPS y el 80 está abierto, la validación pasa sola. Y NPM renueva los certificados automáticamente antes de que venzan (duran 90 días). No tenés que hacer nada más nunca.

**✅ Deberías ver:** al entrar a `https://mi-tp-dsw.duckdns.org` (¡ahora con `s`!), aparece el candado de seguridad y desaparece la advertencia de "no seguro".

---

## 6. 🔴 Arreglar la conexión front–back (la variable de entorno)

Si ahora entrás al frontend, probablemente **cargue pero sin productos**. ¿Por qué? Porque el front todavía apunta al valor provisorio de la API que pusimos en el paso 3. Hay que darle el dominio real de la API.

Acá se cierra el círculo con lo que estudiaste en la Parte 2b (la inyección de la variable en runtime). Vamos a cambiar el valor y el contenedor la va a re-inyectar al reiniciarse.

1. En **Portainer** → **Stacks** → `megasuper` → **Editor**.
2. Cambiá el valor provisorio por el **dominio real de tu API, con https**:

```yaml
    environment:
      - REACT_APP_API_URL=https://api-mi-tp-dsw.duckdns.org
```

3. Clic en **Update the stack**. Esto recrea el contenedor del cliente. Al arrancar de nuevo, el script `env.sh` (¿lo recordás?) regenera el archivo con el valor nuevo.
4. En tu navegador, hacé un **refuerzo de recarga** para saltear la caché: **`Ctrl + Shift + R`** (o `Shift + F5`).

> **🧠 Por qué funciona sin reconstruir la imagen.** Este es exactamente el pago de haber usado inyección en runtime (Parte 2b): cambiaste la config, **no la imagen**. La misma imagen que construiste sirve para cualquier dominio; solo le cambiás la variable. "Build once, deploy anywhere" en acción. 🎯

> **⚠️ El `Ctrl+Shift+R` no es opcional.** El navegador cachea el `env-config.js` viejo. Si hacés una recarga normal, podés seguir viendo el valor anterior y pensar que no funcionó. La recarga forzada trae el archivo nuevo.

**✅ Deberías ver:** el frontend ahora carga los productos desde tu API. **¡Tu app funciona de punta a punta en internet!** 🎉

---

## 7. 🔴 Endurecer la seguridad (cerrar puertos de más)

Tu app ya anda por el puerto 443 (HTTPS) a través del reverse proxy. Los puertos 81 (panel de NPM) y 9443 (Portainer) **ya no hacen falta abiertos a internet** — y cada puerto abierto es una puerta más para un atacante (Parte 3b). Los cerramos.

Por **SSH** (en la VPS), cerralos en UFW:

```bash
sudo ufw delete allow 81/tcp
sudo ufw delete allow 9443/tcp
sudo ufw status
```

Y cerrá esos mismos puertos en el **firewall de Oracle** (Security List, como en la 4b pero borrando las reglas del 81 y 9443).

**✅ Deberías ver:** con `sudo ufw status`, quedan abiertos solo **22, 80 y 443**. Menos puertas, más seguro.

> **🧠 ¿Y si después necesito entrar a Portainer o NPM?** Con los puertos cerrados no entrás directo — pero esa es la idea. Para acceder de forma segura sin reabrir el puerto a todo internet, se usa un **túnel SSH**. Por ejemplo, para Portainer:
> ```powershell
> ssh -i "tu-clave.key" -L 9443:localhost:9443 ubuntu@TU-IP
> ```
> Mientras esa conexión SSH esté abierta, entrás en `https://localhost:9443` **desde tu PC**, y el tráfico viaja por el túnel cifrado. Cerrás el SSH y el acceso se cierra. Es la forma profesional: administrás vos, sin exponer el panel al mundo.

---

## 8. ✅ Verificación final

Repaso de que todo esté en orden:

1. Por SSH: `docker ps` → deberías ver los contenedores (server, client, nginx-proxy-manager, portainer) todos en estado **Up**.
2. En el navegador: `https://mi-tp-dsw.duckdns.org` → carga tu app, con candado 🔒 y con los productos.
3. Probá **recargar (F5) estando en una subruta** (ej. entrá a un producto o al checkout y recargá): gracias al `nginx.conf` del paso 0, no debería tirar 404.
4. La API responde: `https://api-mi-tp-dsw.duckdns.org/productos` → devuelve el JSON de productos.

Si todo eso da bien: **tu TP está desplegado en internet, con HTTPS, corriendo 24/7 en tu VPS.** Felicitaciones — hiciste un despliegue completo de verdad. 🚀

---

## ✅ Checkpoint (desplegar el TP)

1. ¿Por qué una imagen tiene que construirse para la arquitectura de la VPS donde va a correr? ¿En qué caso (ARM o AMD) tu PC x86 necesita `buildx`, y qué error da si te equivocás?
2. ¿Qué hace `docker buildx build --platform linux/amd64,linux/arm64 ... --push`? ¿Por qué `--push` en vez de guardar local?
3. En el compose de la app, ¿por qué los servicios **no** tienen `ports:`? ¿Por dónde entra entonces el tráfico?
4. ¿Qué tres datos definís en un Proxy Host? ¿Por qué el Forward Hostname es `client`/`server` y no `localhost`?
5. ¿Cómo valida Let's Encrypt que el dominio es tuyo, y por qué por eso necesitábamos el puerto 80 abierto?
6. Explicá por qué cambiar `REACT_APP_API_URL` y actualizar el stack funciona **sin reconstruir la imagen** (conectalo con la Parte 2b).
7. ¿Por qué hay que hacer `Ctrl+Shift+R` después de cambiar la variable?
8. ¿Por qué cerramos los puertos 81 y 9443 al final, y cómo accedés a esos paneles después de cerrarlos?

---

## 🏁 Cierre del bloque

Con esto completaste **todo el camino**: desde no tener Docker instalado hasta un despliegue profesional en internet. Repasá lo que ahora sabés hacer:

- **Parte 1:** entender Docker y usar contenedores.
- **Parte 2:** dockerizar una app real (backend y frontend, con build multi-etapa e inyección de config en runtime).
- **Parte 3:** la infraestructura de internet (VPS, DNS, reverse proxy).
- **Parte 4:** desplegar de punta a punta, con seguridad.

Es un montón, y lo recorriste entero. Si algún concepto quedó flojo, decime cuál y lo reforzamos con un **complemento** (más ejercicios y ejemplos) o una **autoevaluación** con las respuestas de los checkpoints. Y si querés, te armo un **apunte resumen** de todo el bloque para repasar rápido antes de la entrega, o un **machete** de una carilla con los comandos clave.

Quedo a la orden para lo que necesites. 💪

---

**FIN — Parte 4c: Desplegar tu TP · FIN del bloque Docker y Despliegue**
