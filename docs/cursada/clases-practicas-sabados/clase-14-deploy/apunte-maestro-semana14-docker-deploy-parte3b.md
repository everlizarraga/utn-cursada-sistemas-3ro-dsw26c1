# 🐳 Docker y Despliegue — Parte 3b: El ruteo del tráfico (reverse proxy)

**Apunte maestro · Desarrollo de Software · UTN FRBA**

---

## 🧭 ¿Dónde estamos parados?

En 3a resolviste dos cosas: *dónde* vive tu app (la **VPS**) y *cómo se llama* (el **dominio**, traducido por el **DNS** a la IP de tu VPS).

Pero queda un hueco. Dentro de tu VPS no hay un solo contenedor: hay varios (el frontend, el backend, y herramientas de gestión). Cuando un pedido de internet llega a tu VPS, **¿cómo sabe a cuál de todos esos contenedores tiene que ir?** Resolver eso es el corazón de esta parte.

**Al terminar 3b vas a poder:** explicar qué es un reverse proxy y por qué lo necesitás, entender cómo se agrega seguridad HTTPS, saber cómo los contenedores se encuentran entre sí, y leer el diagrama completo de la arquitectura de tu despliegue.

---

## 1. 🔴 El problema: muchos contenedores, una sola entrada

Recordá cómo funcionaban los puertos (Parte 1): para acceder a un contenedor desde afuera, hacías un *port mapping* y entrabas por ese puerto (ej: `localhost:8080`).

Ahora imaginá hacer eso en producción, con varios contenedores. Tendrías que abrir un puerto distinto a internet para cada uno:

```
   ❌ LA FORMA MALA (un puerto abierto por contenedor)

   mi-app.duckdns.org:80    →  frontend
   mi-app.duckdns.org:3000  →  backend
   mi-app.duckdns.org:9443  →  gestión
   ...
```

Esto es un desastre por tres razones:

1. **Feo e inusable.** Nadie quiere escribir `mi-app.duckdns.org:3000` con el puerto colgando. Los usuarios esperan `api.mi-app.com`, limpio.
2. **🔴 Inseguro.** Cada puerto abierto a internet es una puerta más por la que te pueden atacar. Cuantas más puertas abiertas, más superficie de ataque. La buena práctica es abrir **la menor cantidad de puertos posible**.
3. **No escala.** Manejar a mano un puerto por servicio se vuelve inmanejable apenas crecés.

Lo que querés es **una sola puerta de entrada** que reciba todo y reparta internamente. Esa puerta es el **reverse proxy**.

---

## 2. 🔴 El reverse proxy: el portero del edificio

Un **reverse proxy** es una pieza que se pone **adelante de tus contenedores** y actúa como **único punto de entrada**: recibe *todo* el tráfico que llega de internet (por los puertos estándar de la web: **80** para HTTP y **443** para HTTPS) y, según **qué dominio** pidió el usuario, lo **redirige al contenedor correcto** por dentro.

```
                          INTERNET
                             │
                    (todo entra por :80 / :443)
                             ▼
              ┌──────────────────────────────┐
              │       REVERSE PROXY          │   ◄── única puerta de entrada
              │   "¿qué dominio pediste?"     │
              └──────────────────────────────┘
                     │                  │
         mi-app...   │                  │  api.mi-app...
         (frontend)  ▼                  ▼  (backend)
              ┌──────────────┐   ┌──────────────┐
              │   CLIENTE    │   │   SERVER     │
              │   :80        │   │   :3000      │
              └──────────────┘   └──────────────┘
              (puertos internos, NO expuestos a internet)
```

Fijate lo elegante: desde afuera **solo están abiertos el 80 y el 443**. Todos tus contenedores quedan escondidos detrás del proxy, sin puertos propios expuestos. El proxy decide a dónde va cada pedido mirando el dominio: `mi-app...` va al cliente, `api.mi-app...` va al server. Limpio y seguro.

> **🧠 Analogía.** El reverse proxy es el **portero/recepcionista de un edificio de oficinas**. Todo el que llega entra por una sola puerta principal. Le dice al portero a quién viene a ver ("vengo por la empresa X"), y el portero lo manda al piso correcto. Los visitantes nunca entran directo por las ventanas de cada oficina — todos pasan por recepción.

> **📖 ¿Por qué "reverse" (inverso)?** Hay dos tipos de proxy. Un proxy "normal" (*forward*) se pone delante de los **clientes** (los protege/representa a ellos cuando salen a internet). El *reverse* se pone del otro lado: delante de los **servidores** (los protege y representa a ellos cuando reciben visitas). De ahí lo de "inverso". Para el TP te alcanza con quedarte con la idea del portero.

### 2.1 Un detalle: ¿por qué no servir React desde el propio Express?

Quizás te preguntes: si ya tengo el backend con Express, ¿por qué no le hago servir también el frontend y listo, un solo contenedor?

Se podría, pero **no es la buena práctica**. Separar los roles tiene ventajas:
- **nginx sirve archivos estáticos mucho mejor y más rápido** que Node/Express (para eso está hecho).
- **Cada pieza se actualiza y escala por separado** (podés cambiar el frontend sin tocar el backend).
- El patrón de reverse proxy + contenedores separados es lo que vas a ver en entornos profesionales reales.

Por eso mantenemos frontend y backend en contenedores separados, y el reverse proxy adelante orquestando.

---

## 3. 🔴 nginx + Nginx Proxy Manager (la herramienta concreta)

El reverse proxy no es un concepto abstracto: es un programa. Y el programa que vamos a usar es **nginx** — sí, el mismo nginx que ya conocés de la Parte 1. Resulta que nginx hace **doble función**: es un servidor web (sirve páginas) *y* puede ser un reverse proxy (rutea tráfico). Es una de las herramientas más usadas del mundo para esto.

Configurar nginx a mano se hace escribiendo archivos de configuración, que puede ser engorroso. Para hacerlo fácil, usamos **Nginx Proxy Manager** (lo vas a ver abreviado como **NPM** — ojo, no confundir con el `npm` de Node, no tienen nada que ver).

**Nginx Proxy Manager es una interfaz gráfica (una web) que configura nginx por vos.** En lugar de editar archivos, entrás a un panel y creás reglas con clics.

Cada regla se llama **Proxy Host**, y básicamente dice: *"cuando llegue un pedido para el dominio X, mandalo al contenedor Y en el puerto Z"*:

```
   PROXY HOST (una regla en Nginx Proxy Manager)

   Dominio pedido          →   Contenedor destino  :  Puerto interno
   ────────────────────────────────────────────────────────────────
   mi-app.duckdns.org      →   cliente             :  80
   api.mi-app.duckdns.org  →   server              :  3000
```

En la Parte 4 vas a crear exactamente estas reglas. Por ahora, entendé el concepto: cada Proxy Host es una fila de esa tabla de ruteo.

---

## 4. 🔴 HTTPS: el candado de seguridad

El reverse proxy tiene un segundo trabajo clave además de rutear: **agregar seguridad**. Entendamos qué significa eso.

### 4.1 HTTP vs HTTPS

- **HTTP** (puerto 80) es el protocolo web básico, pero **manda los datos en texto plano**: si alguien "escucha" la conexión en el medio, ve todo (contraseñas, datos, lo que sea).
- **HTTPS** (puerto 443) es HTTP **con una capa de encriptación** (la "S" es de *Secure*). Los datos viajan cifrados: aunque alguien los intercepte, no puede leerlos. Es el candadito 🔒 que ves en el navegador.

Hoy HTTPS es el estándar obligatorio. Sin él, los navegadores muestran advertencias de "sitio no seguro".

### 4.2 ¿Qué hace falta para tener HTTPS? Un certificado

Para que una web funcione con HTTPS necesita un **certificado SSL/TLS**: un archivo que cumple dos funciones:
1. **Prueba la identidad** del sitio (confirma que `mi-app.duckdns.org` es realmente quien dice ser).
2. **Habilita la encriptación** de la conexión.

Los certificados los emite una autoridad de confianza. Antes había que pagarlos; hoy existe **Let's Encrypt**, una autoridad **gratuita y automática** que emite certificados válidos para cualquiera.

> **🟢 Buena noticia.** Nginx Proxy Manager se integra con Let's Encrypt: con un par de clics, te consigue el certificado y activa HTTPS en tu dominio, sin que toques nada técnico. Y los renueva solo (los certificados de Let's Encrypt duran 90 días; NPM los renueva automáticamente antes de que venzan).

```
   SIN certificado                   CON certificado (Let's Encrypt vía NPM)
   ┌──────────────────┐              ┌──────────────────┐
   │ http://mi-app... │              │ https://mi-app...│  🔒
   │ ⚠️ No seguro     │    ────►      │ ✅ Conexión      │
   │ datos en texto   │              │    encriptada    │
   │ plano            │              │                  │
   └──────────────────┘              └──────────────────┘
```

> **📝 Para el parcial, si te preguntan: "¿Qué es un reverse proxy y para qué sirve?"**
> Es un servidor que se ubica delante de uno o más servidores de aplicación y actúa como único punto de entrada del tráfico. Recibe todos los pedidos de internet (por los puertos 80 y 443) y los redirige al servicio interno correcto según el dominio solicitado. Aporta seguridad (expone menos puertos, centraliza la gestión de certificados HTTPS) y orden (URLs limpias, sin puertos a la vista). Una herramienta típica es nginx.

---

## 5. 🔴 ¿Cómo se encuentran los contenedores entre sí? La red interna

Un detalle que quizás notaste: en las reglas del Proxy Host, el destino es un **nombre de contenedor** (`server`, `cliente`), no una IP. ¿Cómo sabe el proxy qué es "server"?

La respuesta son las **redes de Docker**. Docker te deja crear una **red interna** y conectar contenedores a ella. La magia: **los contenedores que están en la misma red se encuentran entre sí usando su nombre como si fuera una dirección.** Docker tiene un mini-DNS interno que traduce el nombre del contenedor a su IP interna.

```
   RED INTERNA DE DOCKER  (ej: "proxy-net")
   ┌────────────────────────────────────────────────────────┐
   │                                                        │
   │   ┌────────────────┐                                   │
   │   │ REVERSE PROXY  │  "quiero hablar con 'server'"     │
   │   │    (NPM)       │ ─────────────────────────┐        │
   │   └────────────────┘                          │        │
   │                                               ▼        │
   │   ┌────────────────┐              ┌────────────────┐   │
   │   │   cliente      │              │    server      │   │
   │   │   :80          │              │    :3000       │   │
   │   └────────────────┘              └────────────────┘   │
   │        Docker resuelve el nombre "server" a su IP      │
   │        interna automáticamente (mini-DNS interno)      │
   └────────────────────────────────────────────────────────┘
```

Por eso, en el TP vas a crear una red compartida (en la guía se llama **`proxy-net`**) y vas a conectar a ella tanto al reverse proxy como a tus contenedores de app. Así, NPM puede rutear a `server:3000` por nombre, sin importar qué IP interna le tocó a cada contenedor.

> **⚠️ Detalle fino.** Esto de encontrarse por nombre funciona en **redes que vos creás** (redes "de usuario"), no en la red por defecto de Docker. Por eso el paso de *crear* la red `proxy-net` no es opcional: es lo que habilita que los contenedores se llamen por nombre. Lo hacés en la Parte 4.

---

## 6. 🟡 Portainer: el tablero de control

Nos falta una herramienta más. Administrar Docker en una VPS remota tipeando comandos por SSH (levantar, parar, ver logs, revisar contenedores) se vuelve tedioso. **Portainer** resuelve eso: es una **interfaz gráfica (web) para gestionar Docker** desde el navegador.

Con Portainer podés, con clics en vez de comandos:
- ver todos tus contenedores, imágenes, volúmenes y redes,
- levantar y parar contenedores,
- ver logs,
- desplegar grupos de contenedores (que en Portainer se llaman **Stacks** — son, básicamente, un `docker-compose` que pegás y ejecutás desde la web).

Además, Portainer ayuda con la resiliencia: si configurás un contenedor con política de reinicio (`restart: always`), **se vuelve a levantar solo** si se cae o si reiniciás la VPS.

> **🧠 Dónde encaja.** Portainer es una herramienta de **administración**, no está en el camino del tráfico de tus usuarios. Es el tablero desde el que **vos** manejás todo; el usuario final ni se entera de que existe. Pensalo como la sala de máquinas: vos entrás a operar, los visitantes no.

---

## 7. 🔴 El panorama completo: todo junto

Llegó el momento de juntar todas las piezas de las Partes 3a y 3b en un solo diagrama. Este es el mapa mental de tu despliegue completo. Si entendés este dibujo, entendés la arquitectura:

```
                              🌐 INTERNET
                                   │
              el usuario escribe  mi-app.duckdns.org
                                   │
                                   ▼
                             ┌───────────┐
                             │    DNS    │   traduce el nombre → IP de tu VPS
                             │ (DuckDNS) │
                             └───────────┘
                                   │
                          el tráfico llega a la IP
                          por los puertos 80 / 443
                                   │
   ╔═══════════════════════════════▼═══════════════════════════════════════╗
   ║  🖥️  TU VPS  (Oracle Cloud, Linux, prendida 24/7)                      ║
   ║                                                                        ║
   ║    ┌──────────────────────────────────────┐                          ║
   ║    │   REVERSE PROXY — Nginx Proxy Manager  │  ◄─ única entrada        ║
   ║    │   escucha :80 y :443  ·  candado HTTPS  │     (Let's Encrypt)     ║
   ║    └──────────────────────────────────────┘                          ║
   ║                    │  rutea por dominio                                ║
   ║        ┌───────────┴───────────┐    (todos en la red "proxy-net",     ║
   ║        │                       │     se hablan por nombre)             ║
   ║        ▼                       ▼                                       ║
   ║  ┌──────────────┐       ┌──────────────┐                              ║
   ║  │   CLIENTE    │       │    SERVER    │                              ║
   ║  │ React+nginx  │       │   Express    │                              ║
   ║  │    :80       │       │    :3000     │                              ║
   ║  └──────────────┘       └──────────────┘                              ║
   ║   (contenedores sin puertos expuestos a internet)                     ║
   ║                                                                        ║
   ║    ┌──────────────┐                                                    ║
   ║    │  PORTAINER   │  ◄─ tablero de administración (lo usás vos,        ║
   ║    │  gestión     │     no está en el camino del usuario final)        ║
   ║    └──────────────┘                                                    ║
   ╚════════════════════════════════════════════════════════════════════════╝
```

Recorré el camino de un pedido de punta a punta:
1. El usuario escribe `mi-app.duckdns.org`.
2. El **DNS** traduce ese nombre a la **IP** de tu VPS.
3. El pedido llega a la VPS por el puerto **443** (HTTPS).
4. El **reverse proxy (NPM)** lo recibe, ve que el dominio es el del frontend, y lo manda al contenedor **cliente** por la red interna.
5. El cliente (React) carga en el navegador. Cuando necesita datos, le pide al backend en `api.mi-app.duckdns.org`, que pasa otra vez por el proxy y va al contenedor **server**.
6. **Portainer** queda al costado: es donde vos administrás todo, invisible para el usuario.

---

## ✅ Checkpoint (reverse proxy + arquitectura)

1. ¿Por qué es mala idea abrir un puerto a internet por cada contenedor? Dá las tres razones.
2. ¿Qué es un reverse proxy y cuál es su función principal? Explicalo con la analogía del portero.
3. ¿Por qué se llama "reverse" (inverso)?
4. ¿Por qué no servimos el frontend de React directamente desde el backend Express?
5. ¿Qué es un Proxy Host en Nginx Proxy Manager? ¿Qué tres datos define?
6. ¿Cuál es la diferencia entre HTTP y HTTPS? ¿Qué es un certificado SSL/TLS y qué es Let's Encrypt?
7. ¿Cómo hacen los contenedores para encontrarse entre sí por nombre? ¿Por qué hay que crear una red propia?
8. ¿Qué es Portainer y por qué se dice que "no está en el camino del tráfico" del usuario final?
9. Explicá con tus palabras el recorrido completo de un pedido, desde que el usuario escribe el dominio hasta que ve los datos.

---

## 🗺️ Lo que viene

Con las Partes 1, 2 y 3 tenés **todo el modelo mental**: sabés qué es Docker, dockerizaste tu app, y entendés la infraestructura (VPS, DNS, reverse proxy, red interna, Portainer).

La **Parte 4** es el **playbook ejecutable**: el paso a paso real para desplegar tu TP en internet. Crear la VPS en Oracle, conectarte por SSH, instalar Docker allá, configurar el firewall, levantar Portainer y Nginx Proxy Manager, apuntar el dominio con DuckDNS, crear los Proxy Hosts, sacar los certificados HTTPS, endurecer la seguridad y, finalmente, desplegar MegaSuper. Ahí ponés las manos y todo lo conceptual de las partes anteriores cobra sentido práctico.

---

**FIN — Parte 3b: El ruteo del tráfico (reverse proxy)**
