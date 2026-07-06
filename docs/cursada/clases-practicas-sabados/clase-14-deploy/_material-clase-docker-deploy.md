# 🐳 Docker y Deploy

**Contenedores · VPS · DNS · Portainer**
UTN.BA · Desarrollo de Software

> **Nota:** conversión fiel de las slides de clase a Markdown (réplica 1:1, sin agregados ni reinterpretación). Reemplaza al PDF original como material de input del proyecto. Todo el código está verbatim; los diagramas visuales están reconstruidos en ASCII.

---

## Agenda del día

1. **Docker:** el problema que resuelve
2. **VPS, DNS y redes**
3. **Dockerizar** una app Node.js
4. **Deploy** en Oracle Cloud + Portainer

---
---

# 1 · Docker

*El problema que resuelve y cómo funciona*

---

## El problema clásico

| ❌ Sin Docker | ✅ Con Docker |
|---|---|
| Dev tiene Node 20, prod tiene Node 16 | El contenedor lleva su propio runtime |
| Variables de entorno distintas | Mismo entorno en dev, staging y prod |
| Dependencias del OS diferentes | Portable entre cualquier OS con Docker |
| "Funciona en mi máquina" | "Si el contenedor corre, corre en todos lados" |

---

## Contenedores vs Máquinas Virtuales

```
       MÁQUINA VIRTUAL                          DOCKER (CONTENEDOR)

┌────────────────────────────┐             ┌────────────────────────────┐
│           App A            │             │           App A            │
├────────────────────────────┤             ├────────────────────────────┤
│          Guest OS          │             │           App B            │
├────────────────────────────┤             ├────────────────────────────┤
│         Hypervisor         │             │       Docker Engine        │
├────────────────────────────┤             ├────────────────────────────┤
│      Hardware físico       │             │Host OS (kernel compartido) │
└────────────────────────────┘             └────────────────────────────┘

Pesada (~GBs)                             Liviana (~MBs)
    Boot lento                                Inicio instantáneo
    OS completo                               Kernel compartido
```

---

## Conceptos clave de Docker

| Concepto | Qué es |
|---|---|
| **Imagen** | Plantilla inmutable. El 'molde' de tu app. Definida en un Dockerfile. |
| **Contenedor** | Instancia en ejecución de una imagen. Efímero por defecto. |
| **Dockerfile** | Archivo de instrucciones para construir una imagen paso a paso. |
| **docker-compose** | Orquesta múltiples contenedores con un único archivo YAML. |
| **Registry** | Repositorio de imágenes. Docker Hub es el más popular. |
| **Port mapping** | Expone puertos del contenedor al host. Ej: `3000:3000` |

---

## Comandos esenciales

```bash
# Construir una imagen desde el Dockerfile del directorio actual
$ docker build -t mi-app:latest .

# Correr un contenedor (puerto 3000 del host → 3000 del contenedor)
$ docker run -d -p 3000:3000 --name mi-app mi-app:latest

# Ver contenedores corriendo
$ docker ps

# Ver logs
$ docker logs -f mi-app

# Entrar al contenedor (bash interactivo)
$ docker exec -it mi-app sh

# Parar / eliminar
$ docker stop mi-app && docker rm mi-app
```

---
---

# 2 · VPS, DNS y Redes

*Dónde vive tu aplicación en internet*

---

## ¿Qué es una VPS?

**VPS = Virtual Private Server**

```
┌────────────────────────────────────────────────────────────┐
│DATACENTER FÍSICO             el edificio con los servidores│
│  ┌──────────────────────────────────────────────────────┐  │
│  │SERVIDOR FÍSICO                   CPU, RAM, disco real│  │
│  │  ┌────────────────────────────────────────────────┐  │  │
│  │  │HYPERVISOR   divide el servidor en múltiples VMs│  │  │
│  │  │  ┌──────────────────────────────────────────┐  │  │  │
│  │  │  │TU VPS   es una VM — sos root,            │  │  │  │
│  │  │  │         instalás lo que querés           │  │  │  │
│  │  │  └──────────────────────────────────────────┘  │  │  │
│  │  └────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────┘
```

☁️ **Oracle Cloud Free Tier** — https://www.oracle.com/cloud/free/

---

## ¿Qué es DNS y cómo funciona?

**DNS = Domain Name System** → *"la guía telefónica de internet"*

```
┌───────────────┐    ┌───────────────┐    ┌──────────────────┐    ┌───────────────┐
│    BROWSER    │───►│ DNS RESOLVER  │───►│ DNS AUTORITATIVO │───►│    TU VPS     │
│               │    │               │    │                  │    │               │
│ Escribe       │    │ ¿Sé la IP?    │    │ DuckDNS responde │    │ IP pública    │
│ mi-app        │    │ (caché)       │    │ con la IP        │    │ (Oracle Cloud)│
│ .duckdns.org  │    │               │    │                  │    │               │
└───────────────┘    └───────────────┘    └──────────────────┘    └───────────────┘
```

**Registros DNS más comunes:**

| Registro | Función |
|---|---|
| **A** | Apunta un dominio a una IP |
| **CNAME** | Alias de otro dominio (ej: `www → @`) |
| **MX** | Servidores de email |

---
---

# 3 · Dockerizar una App en Node.js

*Del código al contenedor*

---

## Dockerfile

```dockerfile
# ── Etapa base ───────────────────────────────────────────────
FROM node:20-alpine

# Directorio de trabajo dentro del contenedor
WORKDIR /app

# Copiar package.json primero (para cachear dependencias)
COPY package*.json ./
RUN npm ci --only=production

# Copiar el resto del código
COPY . .

# Puerto que expone la app
EXPOSE 3000

# Comando de inicio
CMD ["node", "src/index.js"]
```

---

## .dockerignore

```
# ── .dockerignore ────────────────────────────────────────────
node_modules
.git
.gitignore
*.log
.env
.env.local
README.md
coverage/
dist/

# ── Por qué importa: ─────────────────────────────────────────
# node_modules puede pesar cientos de MB
# .env contiene secretos → NUNCA en la imagen
# La imagen final es mucho más pequeña y segura
```

---

## docker-compose.yml

```yaml
version: '3.8'
services:
  app:
    build: .
    image: mi-app:latest
    container_name: mi-app
    restart: unless-stopped
    ports:
      - '3000:3000'
    environment:
      - NODE_ENV=production
      - PORT=3000
    # Las vars sensibles van en un archivo .env (no commiteado)
    volumes:
      - ./logs:/app/logs
    # Podés agregar una DB aquí:
    # db:
    #   image: postgres:16-alpine
```

---
---

# 4 · Deploy — VPS + Portainer

---

## VPS — setup inicial

```bash
# Conectarse por SSH
$ ssh -i clave_privada.pem ubuntu@<IP>

# Instalar Docker
$ curl -fsSL https://get.docker.com | sh
$ sudo usermod -aG docker $USER && newgrp docker

# Instalar Docker Compose plugin
$ sudo apt-get install docker-compose-plugin

# Verificar
$ docker version && docker compose version

# Abrir puertos:
# TCP 22 (SSH) • TCP 80 (HTTP) • TCP 443 (HTTPS)
# TCP 9000 (Portainer UI) • TCP 3000 (App)
```

---

## Portainer — UI para gestionar Docker

**¿Qué es Portainer?**

- UI web para gestionar Docker
- Ver y controlar contenedores, imágenes, volúmenes y redes
- Deploy desde docker-compose directamente en la UI
- Ver logs en tiempo real desde el browser
- Open source

**Deploy paso a paso:**

1. Abrir Portainer: `http://mi-app.duckdns.org:9000`
2. Ir a **Stacks → Add Stack**
3. Pegar el `docker-compose.yml`
4. Configurar variables de entorno
5. Click **Deploy the stack**
6. Verificar en **Containers: Status Up** ✅

---

## Troubleshooting — cuando algo no funciona

**⚠️ El contenedor no arranca (Status: Exited)**
→ `docker logs <nombre>` → leer el error → fix en el Dockerfile o la app

**⚠️ Puerto en uso ('address already in use')**
→ Cambiar el port mapping en el compose, o parar el proceso que usa el puerto

**⚠️ No puedo acceder por dominio/IP**
→ Verificar: ¿el contenedor está Up? ¿el puerto está abierto en Oracle Security List? ¿DuckDNS apunta a la IP correcta?

**⚠️ Variable de entorno faltante**
→ `docker exec -it <nombre> sh` → `printenv` → agregar la var en el compose

---
---

# 5 · Nginx — Reverse Proxy

---

## ¿Qué es Nginx?

*Nginx es un servidor web y proxy de alto rendimiento; permite manejar miles de conexiones simultáneas con pocos recursos.*

| Rol | Descripción |
|---|---|
| **Servidor web** | Sirve archivos estáticos (HTML, CSS, JS, imágenes) directamente al browser. Muy eficiente — es lo que hace por defecto cuando corrés la imagen de nginx en Docker. |
| **Reverse proxy** | Recibe requests de internet y los reenvía a otro servidor (tu app Node, un contenedor, etc.). El cliente nunca habla directamente con la app. |
| **Load balancer** | Distribuye el tráfico entre múltiples instancias de la misma app. Si una cae, el tráfico va a las otras. Esto ya es escala mayor. |

---

## ¿Por qué no servir directo desde Node?

*Si Node.js puede escuchar en el puerto 80, ¿para qué poner nginx en el medio?*

| ⚠️ Node directo en :80 | ✅ Node detrás de Nginx |
|---|---|
| Necesita correr como root para usar el puerto 80 (riesgo de seguridad) | Nginx corre como root en :80/:443, Node en puerto alto sin privilegios |
| Si la app crashea, el puerto queda libre — nadie responde | Si Node crashea, nginx puede mostrar un error amigable |
| No puede terminar TLS/HTTPS de manera eficiente | Nginx maneja TLS de forma nativa y muy eficiente |
| Difícil de escalar a múltiples apps en el mismo servidor | Múltiples apps en el mismo servidor, enrutadas por dominio |
| Sin caché de archivos estáticos | Nginx sirve archivos estáticos sin tocar Node |

---

## ¿Por qué necesitamos un reverse proxy?

| ❌ Sin reverse proxy | ✅ Con reverse proxy |
|---|---|
| `mi-app.duckdns.org:3000` ← puerto raro | `https://mi-app.duckdns.org` ← URL limpia |
| Sin HTTPS → browser muestra "No seguro" | HTTPS automático con Let's Encrypt (gratis) |
| Si tenés 2 apps, necesitás 2 puertos distintos | Múltiples apps en el mismo servidor con distintos dominios |
| No podés usar puerto 80/443 directamente desde Node | El proxy escucha en 80/443 y redirige al contenedor |

---

## ¿Cómo funciona un reverse proxy?

*El cliente siempre habla con el proxy. El proxy sabe a qué contenedor mandar cada request.*

```
                                                          app2.duckdns.org
                            ┌───────────────────────┐     ┌──────────────────────┐
 ┌────────────┐             │                       │────►│ app-backend  :3000   │
 │ INTERNET   │ :80/:443    │ NGINX PROXY MANAGER   │     └──────────────────────┘
 │ (cliente)  │────────────►│ (puerto 80 / 443)     │
 └────────────┘             │                       │     ┌──────────────────────┐
                            │                       │────►│ otra-app     :4000   │
                            └───────────┬───────────┘     └──────────────────────┘
                                        │                 app1.duckdns.org
                                        ▼
                            ┌──────────────────────────────┐
                            │ Let's Encrypt                │
                            │ (certificados SSL gratuitos) │
                            └──────────────────────────────┘
```

**Regla de ruteo:**

```
mi-app.duckdns.org  →  NPM recibe en :443  →  redirige a http://app-backend:3000
                                              (red interna Docker)
```

---

## docker-compose.yml — con Nginx Proxy Manager

```yaml
version: '3.8'
services:
  app:
    build: .                 # tu app
    container_name: mi-app
    restart: unless-stopped
    # Sin ports: NPM habla con la app por la red interna
    networks: [ proxy-net ]

  npm:
    image: jc21/nginx-proxy-manager:latest
    restart: unless-stopped
    ports:
      - '80:80'      # HTTP (redirige a HTTPS)
      - '443:443'    # HTTPS (tráfico de producción)
      - '81:81'      # UI admin (cerrar después del setup)
    volumes:
      - npm_data:/data
      - npm_certs:/etc/letsencrypt
    networks: [ proxy-net ]

networks:
  proxy-net:
    driver: bridge

volumes:
  npm_data:
  npm_certs:
```

---

## Configurar NPM — paso a paso en la UI

1. **Acceder a la UI de NPM**
   `http://mi-app.duckdns.org:81` · Usuario: `admin@example.com` / Pass: `changeme`

2. **Cambiar credenciales**
   Al primer login pedirá email y contraseña nuevos. Hacerlo antes de cualquier otra cosa.

3. **Proxy Hosts → Add Proxy Host**
   Domain Names: `mi-app.duckdns.org` · Forward Hostname: `mi-app` · Forward Port: `3000`

4. **SSL → Request a new SSL Certificate**
   Tildar *Force SSL* y *HTTP/2 Support*. Email para Let's Encrypt y guardar.

5. **Verificar**
   Abrir `https://mi-app.duckdns.org` — candado verde, sin puerto en la URL. ✅

---

**FIN — Docker y Deploy · UTN.BA · Desarrollo de Software**
