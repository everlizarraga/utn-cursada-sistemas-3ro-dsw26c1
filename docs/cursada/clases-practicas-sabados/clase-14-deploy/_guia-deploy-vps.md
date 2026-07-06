# 🚀 Guía de deploy — VPS Oracle Cloud

**Cátedra Desarrollo de Software · UTN FRBA**

Esta guía cubre el setup completo de la VPS desde cero: sistema, Docker, Portainer, Nginx Proxy Manager y el deploy de la aplicación del TP.

---

## 1. Actualización del sistema

Antes de instalar cualquier cosa, actualizamos los paquetes del sistema.

```bash
sudo apt update
sudo apt upgrade
```

**¿Por qué?** `apt update` descarga la lista de paquetes disponibles. `apt upgrade` instala las versiones más recientes. Hacerlo primero evita conflictos de dependencias en los pasos siguientes.

---

## 2. Instalación de Docker y Docker Compose

**Instalar Docker**

```bash
curl -fsSL https://get.docker.com | sh
```

Este script oficial de Docker detecta la distro automáticamente e instala el engine. Es el método recomendado para Ubuntu.

**Agregar el usuario al grupo docker**

```bash
sudo usermod -aG docker $USER && newgrp docker
```

**¿Por qué?** Sin esto, cada comando `docker` requiere `sudo`. Al agregar el usuario al grupo `docker`, podemos usarlo directamente. `newgrp docker` aplica el cambio sin cerrar la sesión.

**Instalar el plugin de Docker Compose**

```bash
sudo apt-get install docker-compose-plugin
```

**Verificar la instalación**

```bash
docker version && docker compose version
```

Ambos comandos deben responder con sus versiones sin errores.

---

## 3. Configuración del firewall

Usamos `ufw` (Uncomplicated Firewall) para controlar qué puertos están expuestos a internet.

```bash
sudo apt install ufw -y
```

**Abrir los puertos necesarios**

```bash
# SSH — para conectarnos a la VPS
sudo ufw allow 22/tcp

# Portainer — panel de gestión de Docker
sudo ufw allow 9443/tcp

# Nginx Proxy Manager — tráfico HTTP, HTTPS y panel de admin
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw allow 81/tcp
```

**Activar el firewall y verificar**

```bash
sudo ufw enable
sudo ufw status
```

**Importante:** el puerto 22 (SSH) debe estar abierto **antes** de activar `ufw`. Si lo cerrás sin querer, perdés acceso a la VPS.

**Resumen de puertos abiertos**

| Puerto | Protocolo | Servicio |
|---|---|---|
| 22 | TCP | SSH |
| 80 | TCP | HTTP (Nginx Proxy Manager) |
| 443 | TCP | HTTPS (Nginx Proxy Manager) |
| 81 | TCP | Panel admin de NPM |
| 9443 | TCP | Panel de Portainer |

**Nota sobre Oracle Cloud:** además de `ufw`, Oracle tiene su propio firewall llamado **Security List** en la VCN. Ambos tienen que tener los puertos abiertos. Si el firewall del OS permite el tráfico pero el Security List de Oracle no, el puerto igualmente no va a ser accesible desde internet.

---

## 4. Instalación de Portainer

Portainer es la UI web para gestionar Docker. Se instala como un contenedor.

```bash
# Crear el volumen de datos persistentes
docker volume create portainer_data

# Levantar el contenedor de Portainer
sudo docker run -d \
  --name portainer \
  --restart=always \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:latest
```

**Flags importantes:**

- `--restart=always` — el contenedor arranca automáticamente si la VPS se reinicia
- `-v /var/run/docker.sock` — le da acceso al socket de Docker para que pueda gestionar otros contenedores
- `-v portainer_data:/data` — los datos de configuración de Portainer persisten en el volumen

**Obtener el token de setup inicial**

```bash
sudo docker logs portainer 2>&1 | grep "setup_token=" | awk -F'=' '{print $2}' | awk '{print $1}'
```

Este comando extrae el token del primer login desde los logs del contenedor. Copiarlo — lo vamos a necesitar para entrar a Portainer por primera vez.

**Acceder a Portainer**

Abrir el browser en `https://TU-IP:9443` y usar el token para completar el setup inicial.

---

## 5. Configuración de Nginx Proxy Manager

NPM actúa como reverse proxy: recibe todo el tráfico de internet en los puertos 80 y 443, y lo redirige al contenedor correcto según el dominio.

**Crear la red compartida**

Antes de levantar NPM, creamos la red Docker que van a compartir todos los servicios:

```bash
docker network create proxy-net
```

Esta red se declara como `external: true` en los composes — significa que existe fuera del compose y es compartida entre múltiples stacks.

**Stack de Nginx Proxy Manager**

En Portainer, ir a **Stacks → Add Stack** y pegar el siguiente compose:

```yaml
services:
  npm:
    image: jc21/nginx-proxy-manager:latest
    container_name: nginx-proxy-manager
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
      - "81:81"
    volumes:
      - npm_data:/data
      - npm_letsencrypt:/etc/letsencrypt
    networks:
      - proxy-net

networks:
  proxy-net:
    external: true

volumes:
  npm_data:
  npm_letsencrypt:
```

**Credenciales iniciales**

| Campo | Valor |
|---|---|
| Email | `admin@example.com` |
| Password | `changeme` |

Cambiar las credenciales al primer login — NPM lo pide obligatoriamente antes de continuar.

**Acceder al panel de NPM**

Abrir `http://TU-IP:81` e iniciar sesión con las credenciales de arriba.

**Configurar un Proxy Host (para cada servicio)**

1. Ir a **Proxy Hosts → Add Proxy Host**
2. Completar:
   - **Domain Names:** el subdominio de DuckDNS (ej: `api.mi-app.duckdns.org`)
   - **Forward Hostname:** el nombre del servicio en el compose (ej: `server`)
   - **Forward Port:** el puerto interno de la app (ej: `3000`)
3. En la pestaña **SSL → Request a new SSL Certificate**
4. Tildar **Force SSL** y **HTTP/2 Support**
5. Ingresar un email para Let's Encrypt y guardar

**Clave:** el Forward Hostname **no es `localhost`** — es el nombre del servicio definido en el `docker-compose.yml`. NPM resuelve ese nombre a través de la red interna `proxy-net`.

---

## 6. Deploy del TP

**Stack de la aplicación**

En Portainer, crear un nuevo Stack con el siguiente compose:

```yaml
services:
  server:
    image: barla/megasuper-server:latest
    container_name: megasuper-server
    restart: unless-stopped
    environment:
      - NODE_ENV=production
      - PORT=3000
    networks:
      - proxy-net
  client:
    image: barla/megasuper-client:latest
    container_name: megasuper-client
    restart: unless-stopped
    environment:
      - REACT_APP_API_URL=https://api.tudominio.com
    networks:
      - proxy-net

networks:
  proxy-net:
    external: true
```

**Puntos importantes del compose:**

- Ningún servicio tiene `ports:` — no exponen puertos directamente al host. El único punto de entrada es NPM.
- Ambos están en `proxy-net` — la misma red que NPM, así el proxy puede alcanzarlos por nombre.
- `REACT_APP_API_URL` debe apuntar al dominio real del servidor, no a `localhost`.

**Proxy Hosts a configurar en NPM**

| Dominio | Forward Hostname | Forward Port |
|---|---|---|
| `api.mi-app.duckdns.org` | `server` | 3000 |
| `mi-app.duckdns.org` | `client` | 80 |

---

## 7. Arquitectura final

```
Internet
 │
 ▼ :80 / :443
Nginx Proxy Manager (proxy-net)
 │
 ├── api.mi-app.duckdns.org ──► server:3000 (Node/Express)
 │
 └── mi-app.duckdns.org ──► client:80 (React)
```

- **Portainer UI:** `https://IP:9443`
- **NPM admin:** `http://IP:81` ← cerrar este puerto después del setup

---

## 8. Post-setup — buenas prácticas

**Cerrar el puerto 81 de NPM**

Una vez configurado NPM, el panel de administración no debería quedar expuesto a internet:

```bash
sudo ufw delete allow 81/tcp
sudo ufw status
```

Para volver a acceder al panel en el futuro, abrir el puerto temporalmente, hacer los cambios, y cerrarlo de nuevo.

**Cerrar el puerto 9443 de Portainer**

Lo mismo aplica para Portainer. Una vez que terminaste la configuración inicial, cerrá el puerto:

```bash
sudo ufw delete allow 9443/tcp
sudo ufw status
```

Para acceder de nuevo, la forma más segura es abrir un túnel SSH en lugar de exponer el puerto a internet:

```bash
ssh -L 9443:localhost:9443 ubuntu@TU-IP
```

Esto redirige el puerto 9443 de la VPS a tu máquina local — podés acceder en `https://localhost:9443` sin que el puerto esté abierto públicamente.

**Verificar que los contenedores están corriendo**

```bash
docker ps
```

Todos deben mostrar status `Up`. Si alguno dice `Exited`, revisar los logs:

```bash
docker logs <nombre-del-contenedor>
```

**Renovación de certificados SSL**

Let's Encrypt emite certificados válidos por 90 días. NPM los renueva automáticamente — no hace falta hacer nada.

---

**FIN — Guía de deploy VPS Oracle Cloud · Cátedra Desarrollo de Software · UTN FRBA**
