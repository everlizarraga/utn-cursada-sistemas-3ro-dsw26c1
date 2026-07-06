# 📝 Apunte Resumen — Docker y Despliegue (Semana 14 Práctica)

> **Propósito:** repaso de repetición espaciada. Condensa **todos** los puntos del apunte maestro del bloque (Partes 1 a 4, método Oracle/VPS) sin omisiones, para refrescar sin re-leer el maestro. El anexo de Render (camino del TP) queda aparte.
>
> **Marcas:** 🔴 central · 🟡 importante · 🟢 de pasada | 🎯 esencial para aplicar · 📘 contexto para preguntas teóricas.

---

# PARTE 1 — Docker: fundamentos

## 1. El problema 🔴📘

Una app depende de su **entorno** (versión del lenguaje, dependencias, SO, config). Como cada máquina tiene un entorno distinto, aparece el *"funciona en mi máquina"*. Docker empaqueta el código **junto con su entorno** en algo portable: si el contenedor corre en un lado, corre en todos.

## 2. Qué es Docker 🔴📘

Herramienta que empaqueta tu app con todo lo que necesita en una caja **aislada y portable** (contenedor). Analogía: contenedor de barco (caja estándar, se maneja igual por fuera sin importar qué hay adentro). Aislada = tiene su propio mini-entorno, no ensucia tu máquina.

## 3. Contenedor vs Máquina Virtual 🔴📘

**Kernel** = núcleo del SO que habla con el hardware. La **VM** replica un SO completo *con su propio kernel* (pesada, arranca lento). El **contenedor** *comparte el kernel del host* y trae solo lo mínimo (liviano, arranca casi instantáneo). Ambos aíslan; el contenedor con mucho menos overhead.

| | Contenedor | Máquina Virtual |
|---|---|---|
| Kernel | Compartido (del host) | Propio (uno por VM) |
| Tamaño | MB | GB |
| Arranque | Casi instantáneo | Segundos/minutos |

> **📝 Para el parcial, si te preguntan: diferencia contenedor vs VM.** Una máquina virtual virtualiza el hardware y corre un sistema operativo completo con su propio kernel, lo que la hace pesada y lenta de arrancar. Un contenedor comparte el kernel del sistema operativo anfitrión y solo empaqueta la aplicación con sus dependencias, lo que lo hace liviano y de arranque casi instantáneo. Ambos aíslan la aplicación, pero el contenedor lo hace con mucho menos overhead.

## 4. Instalar Docker en Windows 🔴🎯

Docker es nativo de Linux; en Windows corre sobre **WSL 2** (un Linux liviano dentro de Windows). Pasos: verificar **virtualización** habilitada (Administrador de tareas → Rendimiento → CPU) → `wsl --install` en PowerShell admin + reiniciar → instalar **Docker Desktop** desde docker.com con *"Use WSL 2"* tildado → verificar con `docker --version` y `docker run hello-world`.

## 5. Vocabulario 🔴

| Concepto | Qué es |
|---|---|
| **Imagen** | Plantilla inmutable (el molde / la clase) |
| **Contenedor** | Instancia viva de una imagen (el objeto) |
| **Registry / Docker Hub** | Dónde se guardan/comparten imágenes ("GitHub de imágenes") |
| **Puerto** | Canal numerado de un servicio en una máquina |
| **Port mapping** | Puente `hostPort:containerPort` |
| **Volumen** | Disco persistente que sobrevive al contenedor |
| **Dockerfile** | Instrucciones para construir una imagen (la receta) |
| **docker-compose** | Levanta varios contenedores coordinados |

Imagen : contenedor :: clase : objeto (de una imagen salen muchos contenedores).

## 6. Ciclo de vida 🔴

```
   DOCKER HUB  ──pull──►                    ◄──push──  (subir tu imagen)
                    │
   DOCKERFILE ──build──► IMAGEN ──run──► CONTENEDOR ──-v──► VOLUMEN
   (receta)            (molde,        (vivo,           (persistente)
                       inmutable)     efímero)
```

## 7. Comandos esenciales 🔴🎯

```bash
docker run -d -p 8080:80 --name X imagen   # crear+arrancar en segundo plano (-d), con port mapping
docker ps            # contenedores corriendo   |   docker ps -a  # todos (incl. apagados)
docker logs X        # logs (mensajes)           |   docker logs -f X  # en vivo
docker exec -it X sh # entrar a una terminal dentro del contenedor
docker stop X        # apagar                    |   docker rm X   # eliminar (no queda rastro)
docker images        # imágenes descargadas
```

Ejemplo de base de datos con variables de entorno (`-e`): `docker run -d -e POSTGRES_PASSWORD=clave -e POSTGRES_DB=demo --name mi-db postgres:16-alpine`.

## 8. Volúmenes 🟡🎯

El contenedor es **efímero** (al borrarlo se pierde lo de adentro). El **volumen** = disco manejado por Docker que **sobrevive** al contenedor. Se crea con `docker volume create datos` y se enchufa con `-v datos:/ruta/en/contenedor`. Separación clave: app en el contenedor (reemplazable), datos en el volumen (persistente).

---

# PARTE 2 — Dockerizar el TP

## 9. Dos Dockerfiles + capas y caché 🔴📘

El TP son **dos apps** (backend Express que responde JSON en :3000, frontend React que consume). Cada una lleva su Dockerfile → su imagen → su contenedor (**un contenedor por responsabilidad**).

El Dockerfile se lee de arriba a abajo; **cada instrucción es una capa** y Docker **cachea** las capas: si una cambia, se rehacen esa y las de abajo (arriba se reutilizan). Como instalar dependencias es lento y el código cambia seguido, se copian los manifiestos e instala **antes** de copiar el código.

```
   COPY server/ ./server/   [ código ]      🔁 SE REHACE (cambia seguido)
   ─────────────────────────────────  ← línea del cambio
   RUN npm ci               [ deps ]        ✅ CACHED
   COPY package*.json ./    [ manifiestos ] ✅ CACHED
   FROM node:20-alpine      [ base ]        ✅ CACHED
```

## 10. Dockerfile del backend 🔴🎯

```dockerfile
FROM node:20-alpine        # imagen base con Node 20 (alpine = Linux mínimo)
WORKDIR /app               # directorio de trabajo dentro del contenedor
COPY package*.json ./      # manifiestos primero (para cachear la instalación)
RUN npm ci --omit=dev      # instala solo dependencias de producción (reproducible)
COPY server/ ./server/     # copia el código del back (va después: cambia seguido)
EXPOSE 3000                # informativo: declara el puerto (NO lo publica solo)
CMD ["node","./server/server.js"]  # comando al arrancar el contenedor
```

**RUN vs CMD:** `RUN` corre **al construir** la imagen (su resultado queda grabado); `CMD` corre **al arrancar** el contenedor.

## 11. `.dockerignore` 🔴🎯📘

Como `.gitignore` pero para Docker: excluye archivos del build. Ignora `node_modules` (se instala adentro), `.git`, tests, y **sobre todo los `.env`** (secretos).

> **📝 Para el parcial, si te preguntan: ¿para qué sirve el `.dockerignore`?** Sirve para excluir archivos y carpetas del contexto de construcción de la imagen. Se usa para reducir el tamaño de la imagen (ignorando node_modules), acelerar el build, y sobre todo por seguridad: evita que archivos sensibles como los .env (que contienen secretos) terminen dentro de la imagen y se filtren.

## 12. Detalles del server 🟡📘

Escucha en **`0.0.0.0`** (no `localhost`, o sería inalcanzable desde afuera del contenedor). Los datos son **en memoria** y se **auto-cargan** al arrancar (seed) → el TP **no necesita contenedor de base de datos**.

## 13. React en producción + build multi-etapa 🔴📘

React no se sirve "corriendo" (`npm start` es solo para dev). En producción se **buildea** a archivos estáticos (`npm run build` → carpeta `build/`), que necesitan un **servidor web** (nginx) para servirse. Un **build multi-etapa** usa dos ambientes en un Dockerfile: etapa 1 con Node (buildea), etapa 2 con nginx (sirve). Solo la última forma la imagen final → chica y sin código fuente.

> **📝 Para el parcial, si te preguntan: ¿qué es un build multi-etapa y para qué sirve?** Es un Dockerfile con varias etapas, cada una con su propia imagen base, donde solo la última forma la imagen final. Sirve para separar el ambiente de construcción del de ejecución: por ejemplo, se usa una etapa con Node para compilar una app de React, y otra con nginx para servir el resultado. Así la imagen final queda liviana (no incluye herramientas de build ni el código fuente, solo los archivos estáticos) y más segura.

## 14. Dockerfile del frontend (multi-etapa) 🔴🎯

```dockerfile
# Etapa 1 — BUILD (compila React a estáticos)
FROM node:20-alpine AS build     # etapa con nombre "build"
WORKDIR /app
COPY package*.json ./
RUN npm install                  # TODAS las deps (react-scripts es devDep, hace falta para buildear)
COPY . .
RUN npm run build                # genera /app/build

# Etapa 2 — SERVE (sirve los estáticos con nginx)
FROM nginx:alpine
COPY --from=build /app/build /usr/share/nginx/html   # trae solo el build de la etapa 1
EXPOSE 80
CMD ["nginx","-g","daemon off;"]  # daemon off = primer plano (necesario en contenedores)
```

## 15. build-time vs runtime: la URL del back 🔴📘🎯

El front necesita la URL del back, que cambia (local `http://localhost:3000` vs prod `https://api...`). En CRA las `REACT_APP_*` se **hornean en el build** → cambiar la URL exigiría rebuildar. Regla de oro: **"build once, deploy anywhere"**. Solución: inyectar la variable en **runtime**. Cuatro piezas:

```javascript
// 1. public/env-config.js → variable global (valor por defecto local)
window._env_ = { REACT_APP_API_URL: 'http://localhost:3000' }
// 2. index.html carga env-config.js ANTES del bundle:  <script src="%PUBLIC_URL%/env-config.js"></script>
// 3. el código lee runtime primero:
const getApiUrl = () => window._env_?.REACT_APP_API_URL || process.env.REACT_APP_API_URL || 'http://localhost:3000'
// 4. env.sh (copiado a /docker-entrypoint.d/, nginx lo corre al arrancar) regenera env-config.js con el valor real
```

Resultado: misma imagen, la URL se setea al desplegar cambiando solo la variable de entorno.

## 16. `nginx.conf` para el SPA 🟢🎯

React Router (SPA) + nginx default → recargar en `/checkout` da **404**. Fix: `try_files $uri $uri/ /index.html;` (toda ruta cae en index.html y React Router se encarga). Se copia con `COPY nginx.conf /etc/nginx/conf.d/default.conf`. No venía en el repo original.

## 17. Construir las imágenes 🔴🎯

```bash
docker build -t megasuper-server .          # -t = nombre; . = contexto (busca el Dockerfile ahí)
docker build -t megasuper-client ./client
```

---

# PARTE 3 — Infraestructura de internet

## 18. Panorama 🔴📘

Para estar en internet hacen falta dos cosas: un **host** (máquina prendida 24/7 = la VPS) y un **dominio** (nombre que apunta a ella = DNS). Más una tercera que ordena: el **reverse proxy**.

## 19. VPS 🔴📘

Un **servidor** es una máquina dedicada a responderles a otros. Una **VPS** sale de: datacenter → servidor físico → **hypervisor** que lo parte en máquinas virtuales → cada VM alquilada es una VPS. Es una VM en un datacenter, prendida 24/7, que administrás por SSH. (Para el TP: Oracle Cloud, plan gratis).

> **📝 Para el parcial, si te preguntan: ¿qué es una VPS?** Es un servidor privado virtual: una máquina virtual, alojada en el datacenter de un proveedor y alquilada al usuario, que funciona como una computadora dedicada (normalmente Linux) prendida las 24 horas y conectada a internet. Se administra de forma remota, típicamente por SSH, y sirve para alojar aplicaciones que deben estar siempre disponibles.

## 20. SSH + claves 🔴📘🎯

**SSH** = controlar la terminal de una máquina remota de forma segura (encriptada). Usa un **par de claves**: la **pública** vive en el server (la cerradura), la **privada** la guardás vos y nunca se comparte (la llave). Conexión: `ssh -i clave-privada.key ubuntu@IP`.

## 21. IP, dominio y DNS 🔴📘

Toda máquina en internet tiene una **IP** (ej. `140.238.1.2`), pero nadie recuerda números → usamos **dominios**. El **DNS** traduce dominio → IP (la "guía telefónica de internet"). Registros: **A** (nombre→IPv4, el que usamos), CNAME (nombre→nombre), MX (correo). **DuckDNS** da subdominios gratis apuntados a tu IP.

> **📝 Para el parcial, si te preguntan: ¿qué es el DNS?** Es el sistema que traduce nombres de dominio legibles (como mi-app.com) a las direcciones IP numéricas que las máquinas usan para comunicarse. Funciona como una guía telefónica de internet: el usuario recuerda el nombre, y el DNS lo resuelve a la IP correspondiente. El registro más básico es el de tipo A, que asocia un nombre a una dirección IPv4.

## 22. Reverse proxy 🔴📘

Abrir un puerto a internet por cada contenedor es feo, **inseguro** (más superficie de ataque) y no escala. El **reverse proxy** es el "portero": único punto de entrada (puertos **80/443**) que rutea cada pedido al contenedor correcto **según el dominio**. Se llama "reverse" porque va delante de los servidores (no de los clientes).

> **📝 Para el parcial, si te preguntan: ¿qué es un reverse proxy y para qué sirve?** Es un servidor que se ubica delante de uno o más servidores de aplicación y actúa como único punto de entrada del tráfico. Recibe todos los pedidos de internet (por los puertos 80 y 443) y los redirige al servicio interno correcto según el dominio solicitado. Aporta seguridad (expone menos puertos, centraliza la gestión de certificados HTTPS) y orden (URLs limpias, sin puertos a la vista). Una herramienta típica es nginx.

## 23. nginx + Nginx Proxy Manager 🔴🎯

**nginx** hace doble función: servidor web y reverse proxy. **Nginx Proxy Manager (NPM)** = interfaz gráfica que configura nginx con clics. Cada regla es un **Proxy Host**: `dominio → contenedor:puerto` (ej. `api.mi-app... → server:3000`; `mi-app... → client:80`).

## 24. HTTPS 🔴📘

**HTTP** (80) manda en texto plano; **HTTPS** (443) va encriptado (candado 🔒). Necesita un **certificado SSL/TLS** (prueba identidad + habilita cifrado). **Let's Encrypt** los emite gratis y automáticos; NPM los saca con clics y los renueva solo (duran 90 días).

## 25. Red interna de Docker 🔴🎯📘

Los contenedores en la **misma red de Docker** se encuentran por **nombre** (Docker tiene un mini-DNS interno). Por eso el Forward Hostname del proxy es `server`/`client`, no una IP ni `localhost`. Hay que **crear** una red propia (`proxy-net`) — la resolución por nombre no anda en la red por defecto — y conectar a ella el NPM y los contenedores de la app.

## 26. Portainer 🟡🎯

Interfaz web para gestionar Docker (contenedores, imágenes, volúmenes, redes, **stacks** = compose desde la web). Con `restart: always` reinicia contenedores caídos. Es administración: no está en el camino del tráfico del usuario.

## 27. Arquitectura completa 🔴

```
Usuario → DNS (traduce dominio→IP) → llega a la VPS por :80/:443
  VPS:  REVERSE PROXY (NPM, HTTPS Let's Encrypt) ──rutea por dominio, red proxy-net──►
        ├─ CLIENTE (React+nginx :80)
        └─ SERVER  (Express :3000)      [contenedores sin puertos expuestos]
        PORTAINER = administración (fuera del camino del usuario)
```

---

# PARTE 4 — Desplegar (playbook) 🎯

## 28. Crear la VPS en Oracle 🔴🎯

Cuenta en Oracle (región **permanente**, pide tarjeta solo para verificar) → crear instancia: **Ubuntu 24.04** + shape **Ampere ARM `A1.Flex` (2 CPU/12 GB, recomendada)** o **AMD `E2.1.Micro` (x86, 1 GB)** → red con **IP pública asignada** → **clave SSH** (guardar la privada) → conectar: `ssh -i clave.key ubuntu@IP`. En Windows, si dice "permissions too open": Propiedades → Seguridad → deshabilitar herencia → dejar solo tu usuario.

> **🔴 Anotá la arquitectura elegida (ARM o x86): define el build del paso 34.**

## 29. Preparar la VPS 🔴🎯

```bash
sudo apt update && sudo apt upgrade                     # actualizar sistema
curl -fsSL https://get.docker.com | sh                  # instalar Docker
sudo usermod -aG docker $USER && newgrp docker          # usar docker sin sudo
sudo apt-get install docker-compose-plugin              # instalar Compose
```

**Firewall en dos capas** (hay que abrir en ambas): **UFW** (dentro de Ubuntu) + **Security List de Oracle** (en el panel web). Puertos: **22** (SSH — abrir SIEMPRE antes de `ufw enable`), 80, 443, 81 (NPM), 9443 (Portainer).

```bash
sudo apt install ufw -y
sudo ufw allow 22/tcp && sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
sudo ufw allow 81/tcp && sudo ufw allow 9443/tcp
sudo ufw enable && sudo ufw status
```

## 30. Portainer 🔴🎯

```bash
docker volume create portainer_data
sudo docker run -d --name portainer --restart=always -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock -v portainer_data:/data \
  portainer/portainer-ce:latest
sudo docker logs portainer 2>&1 | grep "setup_token="   # token de primer acceso
```

Entrar a `https://IP:9443`, crear admin (≥12 caracteres). ⚠️ Ventana de ~5 min para el setup, o `docker restart portainer`.

## 31. Red compartida 🔴🎯

```bash
docker network create proxy-net
```

## 32. Nginx Proxy Manager (stack en Portainer) 🔴🎯

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports: ["80:80","443:443","81:81"]
    volumes: [npm_data:/data, npm_letsencrypt:/etc/letsencrypt]
    networks: [proxy-net]
networks:
  proxy-net: { external: true }
volumes: { npm_data: , npm_letsencrypt: }
```

Entrar a `http://IP:81` con `admin@example.com` / `changeme` → cambiar credenciales.

## 33. DuckDNS 🔴🎯

En duckdns.org crear el/los subdominio(s) y cargar la **IP de la VPS** con **update ip** (ese click es el que hace el registro A). Planificá dos: uno para el front, otro para la API.

## 34. Construir y subir las imágenes (¡arquitectura!) 🔴🎯

Una imagen se construye para la arquitectura **donde va a correr**; si no coincide → `exec format error`. Tu PC es x86; si la VPS es **ARM**, hay que construir para ARM. Solución universal (sirve para las dos): **buildx multi-arquitectura**.

```bash
docker login   # (en tu PC, con tu usuario de Docker Hub)
docker buildx build --platform linux/amd64,linux/arm64 -t TU-USUARIO/megasuper-server:latest --push .
docker buildx build --platform linux/amd64,linux/arm64 -t TU-USUARIO/megasuper-client:latest --push ./client
```

Atajo **solo AMD** (misma arquitectura que tu PC): `docker build` + `docker push` normales, sin buildx. Y en AMD (1 GB RAM) conviene un **swap**: `fallocate -l 2G /swapfile` → `chmod 600` → `mkswap` → `swapon` → agregar a `/etc/fstab`.

## 35. Desplegar la app (stack en Portainer) 🔴🎯

```yaml
services:
  server:
    image: TU-USUARIO/megasuper-server:latest
    container_name: megasuper-server
    restart: unless-stopped
    environment: [NODE_ENV=production, PORT=3000]
    networks: [proxy-net]
  client:
    image: TU-USUARIO/megasuper-client:latest
    container_name: megasuper-client
    restart: unless-stopped
    environment: [REACT_APP_API_URL=https://PONER-DOMINIO-API]   # se ajusta en el paso 38
    networks: [proxy-net]
networks:
  proxy-net: { external: true }
```

**Sin `ports:`** (entra todo por el reverse proxy); ambos en `proxy-net`.

## 36. Proxy Hosts en NPM 🔴🎯

| Dominio | Forward Hostname | Forward Port |
|---|---|---|
| `mi-app.duckdns.org` | `client` | 80 |
| `api-mi-app.duckdns.org` | `server` | 3000 |

Forward Hostname = nombre del servicio (por `proxy-net`), **no `localhost`**.

## 37. Certificados SSL 🔴🎯

En cada Proxy Host: SSL → **Request a new SSL Certificate** → **Force SSL** + HTTP/2 → email → Save. Let's Encrypt valida por el puerto 80 (por eso está abierto) y NPM renueva solo.

## 38. Arreglar la env del front 🔴🎯

En Portainer → stack `megasuper` → Editor: poner `REACT_APP_API_URL=https://api-mi-app.duckdns.org` (dominio real, con https) → **Update the stack** (recrea el contenedor → `env.sh` regenera `env-config.js`) → en el navegador **`Ctrl+Shift+R`** (saltea la caché). Funciona sin rebuildar la imagen: "build once, deploy anywhere".

## 39. Endurecer seguridad 🔴🎯

Cerrar los puertos que ya no hacen falta abiertos (81 y 9443), en UFW **y** en Oracle:

```bash
sudo ufw delete allow 81/tcp && sudo ufw delete allow 9443/tcp && sudo ufw status
```

Quedan solo 22, 80, 443. Para entrar a Portainer/NPM después: **túnel SSH** `ssh -i clave.key -L 9443:localhost:9443 ubuntu@IP` → `https://localhost:9443`.

## 40. Verificación final 🎯

`docker ps` (todos **Up**) · `https://mi-app.duckdns.org` (candado + productos) · recargar en subruta (no 404, gracias al `nginx.conf`) · `https://api-mi-app.duckdns.org/productos` (JSON).

---

> **Nota:** para la **entrega del TP**, el camino recomendado por los correctores es **Render** (ver anexo aparte) — más simple que Oracle, y también dockerizado. Estos apuntes son para **entender** el despliegue a fondo y para la defensa.

---

**FIN DEL APUNTE RESUMEN — DOCKER Y DESPLIEGUE**
