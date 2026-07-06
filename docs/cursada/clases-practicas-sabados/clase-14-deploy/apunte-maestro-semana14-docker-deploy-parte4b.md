# 🐳 Docker y Despliegue — Parte 4b: Preparar la VPS y las herramientas

**Apunte maestro · Desarrollo de Software · UTN FRBA**

---

## 🧭 ¿Dónde estamos parados?

En la 4a creaste tu VPS y entraste por SSH. Por dentro está pelada: un Ubuntu limpio, sin nada. En esta 4b la **equipamos**: le instalamos Docker, le configuramos el firewall, y levantamos las herramientas de gestión (**Portainer** y **Nginx Proxy Manager**). Además apuntamos tu dominio con **DuckDNS**.

Al terminar 4b vas a tener toda la infraestructura lista y esperando; en la 4c ponemos tu TP arriba.

> **🔴 RECORDATORIO CLAVE.** Todos los comandos de esta parte se ejecutan **dentro de la VPS** (con el prompt `ubuntu@...:~$`). Si tu prompt dice `PS C:\>`, estás en tu PC: conectate primero por SSH (`ssh -i ... ubuntu@TU-IP`). Salvo que diga explícitamente lo contrario, **todo va en la VPS.**

---

## 1. 🔴 Actualizar el sistema

Lo primero, siempre, antes de instalar nada: poner al día los paquetes del sistema.

```bash
sudo apt update
sudo apt upgrade
```

- `sudo` significa "ejecutá esto como administrador" (necesario para tocar el sistema).
- `apt update` descarga la lista actualizada de paquetes disponibles.
- `apt upgrade` instala las versiones más nuevas de lo que ya tenés.

Si te pregunta algo (por ejemplo "¿continuar? [Y/n]"), respondé `Y` y Enter.

> **🧠 Por qué primero.** Instalar sobre un sistema desactualizado es pedir conflictos de versiones. Actualizar de entrada evita dolores de cabeza después.

**✅ Deberías ver:** líneas de descarga e instalación, y al final el prompt libre de nuevo sin errores.

---

## 2. 🔴 Instalar Docker y Docker Compose

Recordá: la VPS es una máquina Linux vacía. Igual que instalaste Docker en tu Windows (Parte 1), ahora lo instalamos en la VPS — pero con comandos de Linux.

**Instalar Docker:**

```bash
curl -fsSL https://get.docker.com | sh
```

Este es el instalador oficial de Docker: detecta que es Ubuntu e instala el motor solo. (`curl` baja el script y `| sh` lo ejecuta.)

**Poder usar Docker sin `sudo`:**

```bash
sudo usermod -aG docker $USER && newgrp docker
```

Esto agrega tu usuario al "grupo docker", para no tener que escribir `sudo` antes de cada comando `docker`. El `newgrp docker` aplica el cambio sin desconectarte.

**Instalar el plugin de Docker Compose** (la herramienta para levantar varios contenedores juntos, ¿la recordás?):

```bash
sudo apt-get install docker-compose-plugin
```

**Verificar que quedó todo:**

```bash
docker version && docker compose version
```

**✅ Deberías ver:** ambos comandos devuelven sus números de versión sin errores. Si es así, tu VPS ya tiene Docker. 🎉

---

## 3. 🔴 Configurar el firewall (dos capas)

Un **firewall** decide qué puertos están abiertos al mundo. Acá hay algo importante que entender: en Oracle tenés **dos firewalls que hay que abrir en los dos lados**.

```
   INTERNET
      │
      ▼
   ┌──────────────────────────────┐   ← 1) FIREWALL DE ORACLE (en la nube):
   │  Oracle "Security List"       │      la "Security List" de tu red virtual
   └──────────────────────────────┘
      │
      ▼
   ┌──────────────────────────────┐   ← 2) FIREWALL DEL SISTEMA (dentro de la VPS):
   │  UFW (dentro de Ubuntu)       │      el "ufw" que configurás por SSH
   └──────────────────────────────┘
      │
      ▼
   tus contenedores
```

Si un puerto está cerrado en cualquiera de los dos, no pasa. **Hay que abrirlo en ambos.** Un error clásico es abrirlo solo en uno y no entender por qué no funciona.

### 3.1 Firewall del sistema (UFW), por SSH

Instalá UFW:

```bash
sudo apt install ufw -y
```

Abrí los puertos que vamos a necesitar (te explico cada uno abajo):

```bash
sudo ufw allow 22/tcp     # SSH — para conectarte (¡este primero!)
sudo ufw allow 9443/tcp   # Portainer — panel de gestión
sudo ufw allow 80/tcp     # HTTP  — entra el tráfico web
sudo ufw allow 443/tcp    # HTTPS — tráfico web seguro
sudo ufw allow 81/tcp     # panel de Nginx Proxy Manager
```

Activá el firewall y revisá el estado:

```bash
sudo ufw enable
sudo ufw status
```

> **🔴 ¡El puerto 22 SIEMPRE antes de activar!** El 22 es el de SSH, o sea tu conexión. Si activás el firewall (`ufw enable`) sin haber abierto el 22, **te quedás afuera de tu propia VPS** y no podés volver a entrar. Por eso lo abrimos primero. Es el error más peligroso de todo el despliegue.

**Resumen de puertos (para tener a mano):**

| Puerto | Para qué |
|---|---|
| 22 | SSH (tu conexión a la VPS) |
| 80 | HTTP (tráfico web que llega al reverse proxy) |
| 443 | HTTPS (tráfico web seguro) |
| 81 | Panel de administración de Nginx Proxy Manager |
| 9443 | Panel de Portainer |

*(Los puertos 81 y 9443 los vamos a cerrar al final, en la 4c, por seguridad. Por ahora los necesitamos abiertos para configurar.)*

### 3.2 Firewall de Oracle (Security List), en el panel web

Ahora abrí los mismos puertos en el panel de Oracle (esto es en tu **navegador**, no por SSH):

1. Menú ☰ → **Networking** → **Virtual Cloud Networks**.
2. Entrá a tu VCN (la red que se creó con la instancia) → buscá **Security Lists** → entrá a la **Default Security List**.
3. Clic en **Add Ingress Rules** (agregar reglas de entrada) y creá una regla por cada puerto (80, 443, 81, 9443):
   - **Source CIDR:** `0.0.0.0/0` (significa "desde cualquier IP de internet").
   - **IP Protocol:** TCP.
   - **Destination Port Range:** el puerto (ej: `80`).
4. Guardá.

> **✅ Deberías ver:** en la lista de reglas de ingreso, tus puertos (80, 443, 81, 9443) con origen `0.0.0.0/0`. El 22 ya suele venir abierto por defecto.

---

## 4. 🔴 Instalar Portainer

Portainer (¿lo recordás de la Parte 3b?) es el tablero web para gestionar Docker con clics. Se instala como un contenedor. Volvé a la **terminal SSH** (dentro de la VPS).

Primero, un volumen para que Portainer conserve su configuración (¿volúmenes, Parte 1?):

```bash
docker volume create portainer_data
```

Ahora levantá el contenedor de Portainer:

```bash
sudo docker run -d \
  --name portainer \
  --restart=always \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:latest
```

Los flags que importan:
- `--restart=always` → si la VPS se reinicia, Portainer se vuelve a levantar solo.
- `-v /var/run/docker.sock:/var/run/docker.sock` → le da acceso a Docker para que pueda gestionar los demás contenedores (es su "poder").
- `-v portainer_data:/data` → guarda su configuración en el volumen que creaste.

**Obtener el token de primer acceso** (por seguridad, Portainer pide un token que está en sus logs):

```bash
sudo docker logs portainer 2>&1 | grep "setup_token=" | awk -F'=' '{print $2}' | awk '{print $1}'
```

Copiá el código que te devuelve.

**Entrar a Portainer:** abrí en tu navegador `https://TU-IP:9443` (con `https`, y tu IP pública).

> **⚠️ Dos avisos importantes.**
> 1. El navegador te va a mostrar una **advertencia de "sitio no seguro"** (porque todavía no hay certificado). Es normal acá: clic en "Avanzado" → "Continuar de todos modos".
> 2. Portainer tiene una **ventana de ~5 minutos** desde que arrancó para hacer el primer setup. Si tardás más, por seguridad se bloquea y hay que reiniciarlo con `docker restart portainer` y volver a sacar el token. Si te pasa, no te asustes: reiniciás y listo.

Pegá el token, y creá el **usuario administrador** (contraseña de mínimo 12 caracteres — anotala). Cuando te pregunte el entorno, elegí el **local** (Docker de esta misma máquina).

**✅ Deberías ver:** el panel de Portainer con tu entorno local, mostrando los contenedores que corren (por ahora, el propio Portainer).

---

## 5. 🔴 Crear la red interna `proxy-net`

Antes de levantar más cosas, creamos la red compartida por la que se van a encontrar los contenedores por nombre (¿la red interna de la Parte 3b?). Por SSH:

```bash
docker network create proxy-net
```

**¿Por qué ahora y a mano?** Porque tanto el Nginx Proxy Manager como tu app van a conectarse a esta misma red para poder hablarse por nombre. Como es compartida entre varios grupos de contenedores, la creamos una vez por fuera. En los archivos de configuración la vamos a referenciar como `external: true` (o sea, "esta red ya existe, no la crees vos").

**✅ Deberías ver:** con `docker network ls` aparece `proxy-net` en la lista.

---

## 6. 🔴 Instalar Nginx Proxy Manager

Nginx Proxy Manager (NPM) es tu reverse proxy con interfaz gráfica (Parte 3b). Lo vamos a levantar **desde Portainer**, como un "Stack".

> **📖 ¿Qué es un Stack en Portainer?** Es un grupo de contenedores definido con un archivo `docker-compose` que pegás y ejecutás desde la web. En vez de tipear comandos, describís los servicios en un archivo y Portainer los levanta.

1. En Portainer: menú lateral → **Stacks** → **Add stack**.
2. Ponele un nombre, por ejemplo `nginx-proxy-manager`.
3. En el editor (Web editor), pegá esto:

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

Fijate los detalles que ya entendés: expone los puertos **80, 443** (tráfico web) y **81** (su panel); se conecta a **`proxy-net`** declarada como **`external: true`** (la que creaste recién); y usa volúmenes para conservar su config y los certificados.

4. Abajo, clic en **Deploy the stack**.

**Entrar al panel de NPM:** abrí en el navegador `http://TU-IP:81` (¡este es `http`, no `https`, y puerto 81!).

**Credenciales por defecto** (las trae de fábrica):

| Campo | Valor |
|---|---|
| Email | `admin@example.com` |
| Password | `changeme` |

Al entrar por primera vez **te va a obligar a cambiarlas**. Poné tu email y una contraseña nueva (anotalos: los vas a necesitar para sacar los certificados).

**✅ Deberías ver:** el panel de Nginx Proxy Manager, con las secciones "Proxy Hosts", "SSL Certificates", etc.

---

## 7. 🔴 Apuntar tu dominio con DuckDNS

Última pieza de infraestructura: el dominio. Recordá (Parte 3a) que necesitás un nombre que apunte a la IP de tu VPS. DuckDNS te lo da gratis. Esto es en el **navegador**.

1. Entrá a **https://www.duckdns.org** e iniciá sesión (con tu cuenta de Google, GitHub, etc.).
2. En el campo de subdominios, inventá un nombre para tu app y crealo. Por ejemplo `mi-tp-dsw` → te queda `mi-tp-dsw.duckdns.org`.
3. En la fila de tu subdominio, poné en el campo **current ip** la **IP pública de tu VPS** y clic en **update ip** (actualizar IP).

> **🔴 No te olvides del "update ip".** Crear el subdominio no alcanza: tenés que **cargar la IP de tu VPS y guardar**. Ese es el paso que efectivamente hace que `mi-tp-dsw.duckdns.org` apunte a tu servidor (es el registro A del que hablamos en la Parte 3a). Si te lo salteás, el dominio no lleva a ningún lado.

**✅ Deberías ver:** el subdominio con tu IP cargada. Para comprobar, en tu PowerShell (en tu PC) podés hacer `ping mi-tp-dsw.duckdns.org` y debería responder con la IP de tu VPS.

> **🧠 Planificá tus subdominios.** Para el TP vas a usar **dos**: uno para el frontend (ej: `mi-tp-dsw.duckdns.org`) y otro para el backend/API (ej: `api-mi-tp-dsw.duckdns.org`). Podés crear los dos ahora, apuntando ambos a la misma IP de tu VPS. Los vas a conectar a cada contenedor en la 4c.

---

## ✅ Checkpoint (preparar la VPS)

1. ¿Por qué se actualiza el sistema (`apt update && upgrade`) antes de instalar cualquier otra cosa?
2. ¿Para qué sirve agregar tu usuario al grupo `docker`?
3. Explicá por qué en Oracle hay que abrir los puertos en **dos** firewalls. ¿Qué pasa si abrís solo uno?
4. ¿Por qué el puerto 22 tiene que abrirse **antes** de activar UFW?
5. ¿Qué hace el flag `--restart=always` en el contenedor de Portainer?
6. ¿Por qué creamos la red `proxy-net` a mano y la referenciamos como `external: true`?
7. ¿Qué es un "Stack" en Portainer?
8. ¿Qué hace concretamente el paso "update ip" en DuckDNS? ¿Con qué concepto de la Parte 3a se relaciona?

---

## 🗺️ Lo que viene

Ya tenés la infraestructura completa: la VPS con Docker, el firewall configurado, Portainer para gestionar, Nginx Proxy Manager como reverse proxy, y tu dominio apuntando a la VPS. Todo listo y esperando.

En la **Parte 4c** ponemos tu TP arriba de todo esto: construimos y subimos tus imágenes (acá aparece lo de la arquitectura ARM que te anticipé), desplegamos la app, la conectamos al dominio con los Proxy Hosts, le sacamos los certificados HTTPS, cerramos los puertos de más por seguridad, y verificamos que ande. Es el tramo final. 💪

---

**FIN — Parte 4b: Preparar la VPS y las herramientas**
